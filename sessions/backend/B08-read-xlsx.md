# B08 Read XLSX

**Branch:** `feature/be-b08-read-xlsx` · **Depends on:** B06b · **Status:** see [README](README.md) §2

## Goal
Stage B for workbooks: read each visible sheet with calculated values, carry merged header text across its columns, and store the sheet as a text grid that keeps cell addresses (`C7: 600`), so Gemini returns the address with each value. List hidden sheets, sheets without a table and password-protected workbooks as not read. Give B10b functions that read a cell again and give its row text, so it can check an extracted value.

## FRD IDs and workflow sections
- FR-XL-01..05, AC-XL-01..05 (CR-02); FR-IN-04 (provenance: sheet and cell); FR-ZP-04 (never skip silently); FRD 1.1 AC-IN-07 and C4 (a document not read is shown as `skipped` or `corrupted` and raises a blocking flag in B13a).
- W §3.1 (XLSX row), §5.3, §18.2. README §5: FQ10.

## Depends on
| Session | Uses |
|---|---|
| B02a | `document_page`, `source_document` |
| B06a | `Storage`, `store_bytes`; stage A has already set `not_read` / `protected_workbook` for an encrypted workbook |
| B06b | `register_stage` for stage B (`per_document = True`, format `xlsx`), checkpoint |
| B07 | The LibreOffice sandbox runner (bubblewrap, no network, time and memory limits) and `source_document.rendition_file_id` |

New dependency (approval first): `openpyxl` (also used by B04 and B15).

## Inputs and outputs
- **In:** a `source_document` with `format = xlsx` and `read_state = not_checked`.
- **Out:** one `document_page` row per sheet; `source_document.page_count`, `read_state`, `not_read_reason`, `status`; a recalculated copy when needed.
- **Service functions:** `read_workbook(ctx, document_id)` (stage B handler), `read_cell(session, document_id, sheet_name, cell_ref) -> CellValue | None` and `row_text(session, document_id, sheet_name, cell_ref) -> str | None` (used by B10b, which does the comparison).

## Rules

**How sheets map to `document_page`** (decision for this session)
1. One `document_page` row per sheet, in workbook order, hidden sheets included. `page_no` = the sheet's position, starting at 1. The new column `sheet_name` holds the sheet name. So a page number for a workbook means "sheet n", and `field_value_source.document_page_id` can point at the sheet row while `sheet_name` and `cell_ref` give the exact cell (README §4 item 2).
2. Read sheets: `extraction_method = native`, `ocr_confidence` null, `needs_review` false, `text_content` = the grid (rule 9), `blocks` = one `table_cell` block per non-empty cell, `image_storage_key`, `width_pt`, `height_pt` null.
3. Sheets not read: `text_content` and `blocks` null, the new column `not_read_reason` = `hidden_sheet` or `no_table`. This lists them for the engineer without a separate table (FR-XL-04).

**Open (W §18.2, FQ10)**
4. An encrypted workbook was already set to `not_read` / `protected_workbook` by stage A (B06a rule 18) and is skipped here. Sheet and structure protection without a password to open does not hide values, so those workbooks are read. Open: reported.
5. openpyxl opens the file twice, never running anything: `data_only=False` to find formula cells, `data_only=True` for the stored values. A file openpyxl cannot open is `not_read` / `corrupt`.

**Calculated values (FR-XL-02, W §5.3 step 1)**
6. If any formula cell has no stored result, the workbook is recalculated with LibreOffice in the B07 sandbox (`--convert-to xlsx` with "recalculate on load: always"). The copy is stored and linked through `source_document.rendition_file_id`, and the values are read from it. The original stays for download. A failed recalculation leaves those cells empty and adds "Some formulas had no calculated value." to the sheet's `review_reason`.

**Merged cells (FR-XL-02, W §5.3 step 2)**
7. For every merged range whose top-left value is text, that text is copied to every cell of the range, and each copy records `merged_from` (the top-left address). Numbers in a merged range stay only in the top-left cell, so a value is never counted twice.

**Which sheets are read (FR-XL-04, W §5.3 step 5)**
8. A sheet is read when its state is `visible` and it has a table: at least 2 rows with at least 2 non-empty cells each. `hidden` and `veryHidden` sheets are `hidden_sheet`. Chart sheets and sheets without a table are `no_table`. Charts and images inside a read sheet are not read; their count goes into `review_reason`, for example "2 charts and 1 image are not read." (CR-02 open question).

**Text grid (FR-XL-03, W §5.3 step 3)**
9. One line per non-empty cell, in row then column order, rows separated by a blank line: `{address}: {value}`. Example (invented): `A6: Retail (Ground Floor)` · `C6: 600`. Copied header cells are written like any other cell.
10. Values: numbers as plain decimal text from the cell value without thousands separators or rounding; dates as ISO 8601; booleans as `TRUE`/`FALSE`; text trimmed, inner new lines replaced by a space. Cell formatting (currency, percent) is ignored: the stored value is used, and a percent cell is written as its fraction.
11. A sheet with more than `XLSX_MAX_CELLS_PER_SHEET` (20,000) non-empty cells is read up to that limit; the page gets `needs_review = true` and `review_reason` "Only the first {n} cells of this sheet were read." Open: reported.
12. `blocks` per cell: `type = table_cell`, `table_ref` = sheet name, `row_ref`, `col_ref`, `char_start` and `char_end` into `text_content`, `text`, `merged_from` when copied. `bbox` is null.

**Document result**
13. The workbook is `read` (`status = ingested`) when at least one sheet is read. Otherwise `not_read` with `hidden_sheet` if every sheet is hidden, else `no_table`, and `status = rejected`. `page_count` = number of sheets. The processing screen shows a `not_read` workbook as `corrupted` when the reason is `corrupt` and as `skipped` otherwise (`protected_workbook`, `hidden_sheet`, `no_table`; B06b mapping). B13a raises one blocking flag for it (`skipped_document` or `corrupted_document`), resolved by adding a readable copy or by Keep (FRD 1.1). Sheets not read inside a read workbook raise no document flag; they are listed (FR-XL-04). B06b shows "Read: {n} sheets" with n = sheets read.
14. Stage B writes all sheet rows of a document in one transaction, replacing earlier rows of that document (README §3).

**Re-read cell check for B10b (W §5.3 step 4)**
15. `read_cell` returns the calculated value of the cell (`CellValue`: `value` as `Decimal`, text, date or boolean, `text` as written in the grid, `merged_from`), read from the stored `blocks` of the sheet row; the blocks were taken from the same file in this stage, so no second file read is needed. It returns None for a missing sheet, a hidden sheet or an empty cell.
16. `row_text` returns the grid lines of the cell's row (`A6: Retail (Ground Floor) | C6: 600`), which B10b searches for the quote. B10b compares the values and sets `cell_mismatch` (B10b rule 5).

## Data
**Reads and writes:** `document_page` (`source_document_id`, `page_no`, `sheet_name`, `not_read_reason`, `extraction_method`, `needs_review`, `review_reason`, `text_content`, `blocks`); `source_document` (`page_count`, `read_state`, `not_read_reason`, `status`, `rejection_reason`, `rendition_file_id`); `stored_file` (recalculated copy).

**Migration `b08_read_xlsx`**
| Change | Detail |
|---|---|
| `document_page.sheet_name` | `varchar(31) NULL` (Excel's limit) |
| `document_page.not_read_reason` | Nullable, same enum type as `source_document.not_read_reason` (B02a); check `ck_document_page_not_read_sheet`: `not_read_reason IS NULL OR not_read_reason IN ('hidden_sheet','no_table')` |
| `uq_document_page_source_document_id_sheet_name` | `UNIQUE (source_document_id, sheet_name) WHERE sheet_name IS NOT NULL` (lookup by sheet in `read_cell`) |
| Downgrade | Drop the index, the check and both columns |

Indexes used: `uq_document_page_source_document_id_sheet_name` (cell check), `uq_document_page_source_document_id_page_no`.

No seed data.

## API
None. The source panel shows workbook values from the C02 shape (file, sheet, cell, B13a) and downloads the workbook through B06a's `/file`. `GET .../pages/{page}` returns 404 "This document has no page images." for a workbook (B07). Service functions for others: `read_cell`, `row_text` (B10b); the sheet rows are read by B10a.

## Background jobs
None of its own. Stage B inside B06b's run, per document, with the per-document checkpoint. LibreOffice recalculation has the B07 time limit; a crash of the stage is retried by the job, and a workbook that still fails is shown as `corrupted` and raises a blocking `corrupted_document` flag (B13a).

## Errors
None raised to the API. Reasons written to `rejection_reason`: "The workbook cannot be opened." · "No sheet with a table could be read." · "Every sheet is hidden." S04 and S06 texts come from `not_read_reason` (B06b, B13a).

## Security and audit
- No endpoint. Data stays within the RFP's document rows.
- openpyxl never evaluates formulas or runs macros; LibreOffice runs only in the sandbox without network, macros off (W §18.2). External links are not updated.
- Audit: one `update` row per document on `read_state` (as B07), with the run's user.
- Never logged: cell values, sheet names (they can hold client names), file names. Logs carry counts.

## Scale and performance
- Typical workbook: 1 to 5 sheets, under 2,000 cells; read in under 2 seconds. Recalculation adds up to 20 seconds.
- Memory: openpyxl in normal mode (needed for merged ranges) uses about 50 times the file size; workbooks over `XLSX_MAX_FILE_BYTES` (25 MB) are read in read-only mode without merged-cell copying, with a `review_reason` saying so.
- `read_cell` is one indexed row fetch; blocks are searched in memory (a dict built once per document per stage C run).

## Observability
- Logs: `xlsx.read` (`document_id`, `sheets`, `sheets_read`, `hidden`, `no_table`, `cells`, `recalculated`, `seconds`), `xlsx.not_read` (`document_id`, `reason`). With `background_job_id` and `request_id`.
- Metrics: `xlsx_sheets_total{result}`, `xlsx_recalculations_total`.

## Tests
- **Unit:** grid lines and value formats (decimal, date, percent, boolean, new lines); merged text copied with `merged_from`, merged numbers not copied; table detection; `read_cell` (number as `Decimal`, missing cell, hidden sheet, copied header) and `row_text`.
- **Integration:** stage B on invented workbooks with real openpyxl; rerun replaces rows; recalculation in the worker image (marked `libreoffice`); `read_cell` and `row_text` after stage B.
- **Acceptance:**

| AC | Test |
|---|---|
| AC-XL-01 | `test_ac_xl_01_read_alone_and_in_zip`: the same workbook alone and inside a ZIP gives the same sheet rows |
| AC-XL-02 | `test_ac_xl_02_merged_headers_and_formula_totals`: merged "GFA (sqm)" header over two columns reaches both; formula totals equal Excel's stored values; a workbook without stored results is recalculated |
| AC-XL-03 | `test_ac_xl_03_sheet_and_cell_provenance`: every block has sheet and cell; `read_cell("Areas", "C7")` returns the value (the panel itself is C01) |
| AC-XL-04 | `test_ac_xl_04_hidden_and_protected`: a hidden sheet is listed with `hidden_sheet`; an encrypted workbook is `protected_workbook` and the other documents continue |
| AC-XL-05 | `test_ac_xl_05_low_value_keeps_cell`: a workbook fact passed through B10b keeps sheet and cell for its flag (completed in B13a's suite) |

- **Fixtures** (code-built with openpyxl, invented data such as "Example Harbour" area statements): merged headers, formula totals with and without cached values, a hidden and a very hidden sheet, a chart sheet, a sheet with only a title, a large sheet over the cell limit.

## Out of scope
Type checks and encrypted-file detection (B06a). PDF and DOCX (B07). Extraction from the grid (B10a). The fact check and `not_traceable` (B10b). Flags, including `skipped_document` and `corrupted_document`, and the source panel payload (B13a). Older `.xls` files (refused alone, not read in a ZIP, B06a).

## Done
- [ ] README §7 checklist
- [ ] `XLSX_MAX_CELLS_PER_SHEET`, `XLSX_MAX_FILE_BYTES` in `config.py` and `.env.example`
- [ ] Sheet mapping to `document_page` (rules 1–3) written back to README §4 notes in this PR

## Build notes (G4, 21 December 2026)
- **Sheet mapping** (rules 1 to 3) is written back to README §4 ("Workbooks in `document_page`").
- **Blocks.** `row_ref` is the row number and `col_ref` the column letter, so `{col_ref}{row_ref}` is the cell address. Each block also stores `value_type` (`number`, `text`, `date`, `datetime`, `time`, `bool`), which `read_cell` uses to return a `Decimal`, a date or a boolean from the stored text. `char_start`/`char_end` cover the value after `{address}: `.
- **Number text.** A float is written from its shortest exact form (`0.1`, not `0.1000000000000000055`), with no exponent, trailing zeros or thousands separator; `600.0` is `600`. A date-time at midnight is written as a date.
- **Workbook not read.** Its sheet rows are still written (hidden ones listed), with `read_state = not_read`, `status = rejected` and the reason. A file openpyxl cannot open gets no rows.
- **Recalculated copy.** Stored as `{name} (recalculated).xlsx` in `rendition_file_id`; the original stays the download. A failed or missing sandbox leaves the cells empty, adds "Some formulas had no calculated value." to that sheet, and logs `xlsx.recalculation_failed`.
- **Large file** (over `XLSX_MAX_FILE_BYTES`): read-only mode, no merged copies, and the note "This workbook is large, so merged headers were not copied across their columns." Charts and images are only counted in normal mode.
- **Cell limit note** writes the number with a thousands separator: "Only the first 20,000 cells of this sheet were read."
- **S04.** "Read: {n} sheets" now counts the sheets read (B06b's view took `page_count`), and a sheet over the cell limit is not called "too unclear to use".
- **`read_cell` and `row_text`** take one indexed row fetch each; `sheet_cells(session, document_id, sheet_name)` returns the cells by address so B10b can keep the dict for its run.
- **Metrics:** `tq.xlsx.sheets{result}`, `tq.xlsx.recalculations`.
