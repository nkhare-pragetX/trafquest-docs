# B07 Read PDF and DOCX, OCR, page images

**Branch:** `feature/be-b07-read-pdf-docx` · **Depends on:** B06b · **Status:** see [README](README.md) §2

## Goal
Stage B for PDF and DOCX: make every page readable with its text, positions, image, reading method and confidence, and write one `document_page` per page. OCR runs only on pages without usable text. Low-confidence pages are routed to the engineer, and their values are not used. Serve page images with highlight boxes to the source panel (C01).

## FRD IDs and workflow sections
- FR-IN-01..04, AC-IN-01..04 (E3); FR-ZP-04 and FQ10 (password-protected and corrupt files listed with a reason); FRD 1.1 AC-IN-07 and C4 (a password-protected document is shown as `skipped`, one that cannot be opened as `corrupted`, and each raises a blocking flag in B13a); FRD 1.1 FR-IN-03 (a low-confidence page is a flag naming the document and page); NFR-01; NFR-05 (OCR in the `eu` location, immediate-response requests).
- W §3.1, §3.2 (Document AI row), §5.1, §5.2, §16.7 (page threshold), §18.1, §18.2. README §5: FQ10, FQ13 (threshold is a setting).

## Depends on
| Session | Uses |
|---|---|
| B02a | `document_page`, `source_document`, `stored_file`, `setting` (`ocr_page_threshold`) |
| B06a | `Storage`, `store_bytes`, `source_document.format`, the document file download route (for `?copy=pdf`) |
| B06b | `register_stage` for stage B (`per_document = True`), the checkpoint, `cancel_requested_at` checks |
| B04/B20 | Current `ocr_page_threshold` value (seeded by B04, edited in B20 through `/settings/limits`) |

New dependencies (approval first): `pdfplumber`, `pypdfium2`, `google-cloud-documentai`. System packages in the worker image: LibreOffice (headless) and bubblewrap.

## Inputs and outputs
- **In:** a `source_document` with `format` `pdf` or `docx` and `read_state = not_checked`.
- **Out:** `document_page` rows; page images and tiles in storage; for DOCX a PDF copy as a `stored_file`; `source_document.page_count`, `ocr_used`, `format` (`scanned_pdf` when every page needed OCR), `read_state`, `not_read_reason`, `status`.
- **Service functions:** `read_pdf_document(ctx, document_id)` (the stage B handler for PDF and DOCX), `get_page(rfp_id, document_id, page_no)`, `OcrClient`.

## Rules

**DOCX to PDF (W §3.1, §5.1 step 1, §18.2)**
1. LibreOffice converts the DOCX: `soffice --headless --norestore --nolockcheck --convert-to pdf`, with a fresh user profile per run whose macro security is "very high" and whose links update is "never".
2. The process runs under bubblewrap: no network (`--unshare-net`), the input file read-only, one empty output folder writable, nothing else of the file system, `--die-with-parent`. Time limit `LIBREOFFICE_TIMEOUT_SECONDS` (120) and memory limit `LIBREOFFICE_MAX_MEMORY_MB` (1,024). Macros never run.
3. The PDF copy is stored (`store_bytes`) and linked through `source_document.rendition_file_id` (see Data). The original stays for download. From here a DOCX is read like a PDF, so page numbers match what Gemini and the screen see (W §5.1).
4. A timeout or a failed conversion makes the document `not_read` / `corrupt`.

**Open the PDF (FQ10, FR-ZP-04)**
5. `pypdfium2` opens it first. A password error gives `not_read` / `password_protected`; a format or file error gives `not_read` / `corrupt`. Both set `status = rejected` and a fixed `rejection_reason`. Nothing else stops the run (W §18.1). The processing screen shows `password_protected` as `skipped` and `corrupt` as `corrupted` (B06b mapping); B13a raises one blocking flag per document (`skipped_document` or `corrupted_document`), resolved by adding a readable copy or by Keep (FRD 1.1).
6. Pages over `READ_MAX_PAGES` (300) in one document are not read: the document gets `not_read` / `corrupt` with the reason "too many pages" in `rejection_reason`. Open: reported.

**Text and positions (FR-IN-01, FR-IN-04, W §5.1 step 2)**
7. `pdfplumber` reads words with positions, and tables with `find_tables()`. Each page's `blocks` follows the DB design v2 shape: `block_no`, `type` (`heading`, `paragraph`, `table`, `table_cell`, `list_item`), `section_path`, `table_ref`, `row_ref`, `col_ref`, `char_start`, `char_end`, `text`, `bbox`, `confidence`.
8. `bbox` is `[x0, top, x1, bottom]` in PDF points from the top-left corner. `width_pt` and `height_pt` are stored.
9. Headings are lines whose font size is at least `READ_HEADING_SIZE_RATIO` (1.2) times the page's median size. `section_path` is the chain of headings above a block, carried across pages (FR-IN-04 "section").
10. `text_content` is the page text in reading order, built from the blocks; `char_start` and `char_end` point into it, so B10b can find a quote and its box.

**When OCR runs (FR-IN-02, W §5.1 step 3, §5.2)**
11. OCR runs on a page only when it has no usable text: fewer than `READ_MIN_TEXT_CHARS` (30) non-space characters, or images covering at least `READ_IMAGE_COVER_RATIO` (0.5) of the page with fewer than `READ_MIN_TEXT_CHARS` characters inside them (a scanned table on a text page). Nobody chooses (W §5.1). A normal text page never goes to OCR (W §5.2).
12. Pages that need OCR are copied into small PDFs of at most `OCR_PAGES_PER_REQUEST` (15, the Document AI online limit, W §3.2) and sent as immediate-response requests to Document AI Enterprise OCR in the `eu` location (NFR-05). A chunk over the online request size limit is split in half until it fits. At most `OCR_MAX_CONCURRENT` (4) requests at once; up to 3 retries with waits of 2, 4 and 8 seconds plus jitter on throttling or server errors (README §3). A document whose OCR still fails after the 3 retries is `corrupted` (`not_read_reason` stays the error) and raises the blocking `corrupted_document` flag in B13a; the other documents are still read (FRD 1.1 C4).
13. OCR text becomes blocks with OCR positions scaled to points. On a mixed page, native blocks are kept and OCR blocks are added only for image areas without native text. `extraction_method = ocr` when any OCR block is used, else `native` (FR-IN-02 "tagged with its method").

**Page confidence and the threshold (FR-IN-03, W §5.1 steps 5–6, §16.7)**
14. `ocr_confidence` = the mean token confidence of the page's OCR tokens × 100, rounded to 2 places. It is null for a native page; B10b uses 100 as the `ocr` part for native pages.
15. The threshold is the current `ocr_page_threshold` setting, read once at the start of the document through `settings.current(db, 'ocr_page_threshold')` (B20; a direct read of the current row until B20 lands). B04 seeds 60 (BQ12, confirmed); it can be tuned in the pilot (FRD E3). B07 does not hard-code it.
16. A page below the threshold gets `needs_review = true` and `review_reason` "Page confidence {c} is below the threshold {t} (setting v{n})." B10a does not send such pages for extraction; B13a raises a `low_confidence_page` flag naming the document and page; its values are not used until the engineer resolves it (FRD 1.1 FR-IN-03, W §5.1 step 6).

**Page images and tiles (W §5.1 step 4)**
17. `pypdfium2` renders each page at `PAGE_IMAGE_DPI` (150), long side at most 2,500 px, PNG, stored at `rfps/{rfp_id}/documents/{document_id}/pages/{page_no}.png` in `image_storage_key`.
18. A page whose long side is over 1,191 pt (larger than A3, so A2, A1 and A0 sheets) also gets tiles: rendered at `PAGE_TILE_DPI` (200), cut into squares of at most 2,048 px with 10% overlap. They are stored next to the page image and listed in `document_page.tiles` as `[{ key, bbox }]`, with `bbox` in points. B10a sends tiles of drawings to Gemini (W §6.1 pass 2).

**Writes**
19. Stage B writes all pages of a document in one transaction, deleting earlier rows of that document first, so a retry never leaves half a document (README §3). Then `page_count`, `ocr_used`, `format` (`scanned_pdf` when every page used OCR), `read_state = read`, `status = ingested`.

## Data
**Reads and writes:** `document_page` (`source_document_id`, `page_no`, `extraction_method`, `ocr_confidence`, `needs_review`, `review_reason`, `text_content`, `image_storage_key`, `width_pt`, `height_pt`, `blocks`); `source_document` (columns above, `rendition_file_id`); `stored_file` (PDF copy, images are objects without rows); `setting` (read); `field_value_source` (read, for highlight boxes, once B11 exists).

**Migration `b07_read_pdf`**
| Change | Detail |
|---|---|
| `source_document.rendition_file_id` | `uuid NULL`, FK `stored_file.id` `ON DELETE RESTRICT`. The PDF copy of a DOCX; B08 uses it for a recalculated workbook |
| `document_page.tiles` | `jsonb NULL`; check `ck_document_page_tiles_array`: `tiles IS NULL OR jsonb_typeof(tiles) = 'array'` |
| Downgrade | Drop the check and both columns |

Indexes used: `uq_document_page_source_document_id_page_no` (page lookup), `ix_document_page_source_document_id` (partial on `needs_review`, for B13a).

No seed data. `ocr_page_threshold` is seeded by B04.

## API
**`GET /rfps/{id}/documents/{documentId}/pages/{page}[?valueId=]`** → 200:
```
{ documentId, fileName, folderPath, page, pageCount, widthPt, heightPt,
  method: 'native' | 'ocr', confidence: number | null, needsReview, reviewReason | null,
  imageUrl: "/api/v1/rfps/{id}/documents/{documentId}/pages/{page}?format=png",
  boxes: [{ x0, y0, x1, y1 }] }
```
- `boxes` are fractions of the page (0–1) for an overlay. With `valueId`, they are the boxes of that value's `field_value_source` rows on this page (block `bbox`, B11); without it, `[]`.
- `?format=png` on the same path returns the image (`image/png`, `Cache-Control: private, max-age=3600`). The session cookie is sent with `<img>`, so no token is in the URL.
- Codes 200, 401, 404 (no such RFP, document or page; an XLSX or a document not read has no page images: "This document has no page images."). Not paged.
- C01: matches ("page image plus highlight boxes"). C01 must add the API origin to `img-src` if it differs (C01 already notes this).

## Background jobs
None of its own. Stage B inside B06b's `extraction` run: per document, checkpoint per document in `stage_checkpoint.read.docs`. Progress: B06b shows "OCR on scanned pages" while OCR runs for that document. OCR and LibreOffice errors are retried as above; a document that still fails is shown as `corrupted` and raises a blocking `corrupted_document` flag (B13a), and the run goes on.

## Errors
| `AppError` subclass | HTTP | Code | Message |
|---|---|---|---|
| `NotFound` | 404 | `NOT_FOUND` | "This page does not exist." |
| `NoPageImages` | 404 | `NOT_FOUND` | "This document has no page images." |

Document reasons written for the engineer (`rejection_reason`): "The file is password protected." · "The file cannot be opened." · "The file has more than {n} pages." · "The Word file could not be converted." S04 and S06 use their own texts from `not_read_reason` (B06b, B13a).

## Security and audit
- Session required; page lookups join `source_document` on `rfp_id` from the path.
- Office files are converted only in the sandbox without network; macros never run (W §18.2).
- OCR: `eu` endpoint, online requests only (no batch buckets), service account of TrafQuest's project (NFR-05). Document AI keeps no data for online requests.
- Audit: stage B is a system action. One `update` row per document on `source_document.read_state` (`old_value` `not_checked`, `new_value` `read` or `not_read:{reason}`), with the run's user.
- Never logged: page text, OCR text, quotes, file names. Logs carry IDs, page counts, methods and confidence numbers.

## Scale and performance
- About 80 pages per RFP (DB design v2), 15 to 36 typical (W §18.3). NFR-01: 50 pages in stage B within about 3 minutes.
- Native page: about 0.2 s for text and 0.3 s for the image. OCR: 15 pages per request, 4 in parallel; 50 scanned pages need 4 requests. DOCX conversion: under 20 s.
- Page lookup is one query on `uq_document_page_source_document_id_page_no`; the image is streamed from storage.
- OCR cost is about $1.50 per 1,000 pages (W §18.3); OCR page counts per RFP go to `background_job.progress.ocrPages` and a metric, not `llm_call` (no OCR purpose in `llm_purpose`).

## Observability
- Logs: `read.document` (`document_id`, `pages`, `native_pages`, `ocr_pages`, `low_pages`, `seconds`), `read.not_read` (`document_id`, `reason`), `ocr.request` (`pages`, `latency_ms`, `attempt`, `status`), `libreoffice.convert` (`seconds`, `exit_code`). All with `background_job_id` and `request_id`.
- Metrics: `pages_read_total{method}`, `ocr_pages_total`, `ocr_request_seconds`, `ocr_failures_total{code}`, `low_confidence_pages_total`, `libreoffice_seconds`.

## Tests
- **Unit:** usable-text rule (empty page, text page, page with a large image and little text); heading and `section_path` detection; block offsets match `text_content`; points-to-fraction box maths; tile grid for A1 and A0 sizes; confidence mean and threshold comparison; mixed-page merge.
- **Integration:** stage B on invented PDFs with `FakeOcrClient`; rerun replaces rows; encrypted and broken PDFs become `not_read` with the right reason; DOCX conversion in the worker image (marked `libreoffice`, run in CI's container job); page endpoint scoping (other RFP's document gives 404) and `?format=png`.
- **Acceptance:**

| AC | Test |
|---|---|
| AC-IN-01 | `test_ac_in_01_store_and_extract_structure`: a text PDF gives pages with heading, paragraph and table blocks, stored privately |
| AC-IN-02 | `test_ac_in_02_ocr_on_scanned_pages`: a PDF with one image-only page sends only that page to OCR; method `ocr` there, `native` elsewhere |
| AC-IN-03 | `test_ac_in_03_low_confidence_page_routed`: fake OCR confidence below the setting gives `needs_review` and a reason; the page is excluded from B10a's page list |
| AC-IN-04 | `test_ac_in_04_provenance_per_block`: every block has page, `section_path`, `bbox`, and table cells have `table_ref`, `row_ref`, `col_ref` |

- **Fixtures** (code-built): text PDFs and image-only PDFs made with pypdfium2 from invented text ("Example Harbour", plot "0000000"); an A1-size drawing page; an encrypted PDF; a truncated PDF; a DOCX built from XML parts. `FakeOcrClient` returns scripted text, boxes and confidence per page.

**OCR client interface** (`app/integrations/ocr/`): `OcrClient.process(pdf_bytes: bytes, page_numbers: list[int]) -> list[OcrPage]`, where `OcrPage` has `page_no`, `text`, `tokens: [{ text, bbox, confidence }]`, `width`, `height`. `DocumentAiOcrClient` uses `DOCUMENTAI_PROJECT`, `DOCUMENTAI_LOCATION` (`eu`), `DOCUMENTAI_PROCESSOR_ID`. `FakeOcrClient` is used in all tests.

## Out of scope
XLSX (B08). ZIP unpacking and type checks (B06a). Page sorting and extraction (B10a). Quote matching and `ocr_mismatch` (B10b). Flags for skipped and corrupted documents (`skipped_document`, `corrupted_document`) and low-confidence pages (B13a). Editing the threshold (B20).

## Done
- [ ] README §7 checklist
- [ ] Settings `LIBREOFFICE_*`, `READ_*`, `PAGE_IMAGE_DPI`, `PAGE_TILE_DPI`, `OCR_*`, `DOCUMENTAI_*` in `config.py` and `.env.example`
- [ ] Worker image has LibreOffice and bubblewrap; a test proves the conversion has no network
- [ ] Document AI processor created in `eu`; proof kept for the NFR-05 checklist

## Build notes (G4, 21 December 2026)
Decisions made while building, kept here so later sessions read the same rules:
- **OCR failure.** A document whose OCR still fails after the retries is `not_read` / `corrupt` with `status = failed` and no `rejection_reason` (the reason is the OCR error code in the `read.not_read` log). The processing screen shows it as `corrupted`, as rule 12 says.
- **No processor configured.** Without `DOCUMENTAI_PROJECT` and `DOCUMENTAI_PROCESSOR_ID`, every OCR call fails at once (`ocr_failures{code=not_configured}`), so a scanned document is `corrupted` rather than read without OCR.
- **No LibreOffice.** Where the sandbox is missing (any non-Linux host), a DOCX is `not_read` / `corrupt`, "The Word file could not be converted.", with an error log `read.libreoffice_unavailable`.
- **Scanned page with a few native characters.** When a page has fewer than `READ_MIN_TEXT_CHARS` native characters and OCR returns words, the OCR words replace them (a scanner's text layer would otherwise be read twice). A page OCR returns nothing for keeps its native text.
- **Confidence.** The page mean uses the OCR tokens kept on the page (on a mixed page, only those in image areas). A page that went to OCR but returned no tokens is `ocr` with `ocr_confidence` null and is not routed to review.
- **Threshold read.** `ocr_page_threshold` is read once per document, and only when a page needs OCR, so native-only documents never touch the setting.
- **Tables.** pdfplumber tables with fewer than 2 rows or 2 columns are read as text. `table_ref` is `p{page}t{n}`. The `table` block's text is rows on lines with cells joined by ` | `; each `table_cell` points into it. Native tables only: an OCR-only page has no table blocks.
- **Extra settings** beyond the session list: `PAGE_IMAGE_MAX_PX` (2,500), `PAGE_TILE_MAX_PX` (2,048), `OCR_MAX_REQUEST_BYTES` (20 MB), `OCR_MAX_RETRIES` (3), `DOCUMENTAI_TIMEOUT_SECONDS` (120), `LIBREOFFICE_BINARY`, `LIBREOFFICE_BWRAP_BINARY`, `LIBREOFFICE_RO_BINDS` (the read-only system folders the sandbox sees).
- **Metrics** follow the existing `tq.` names: `tq.read.pages{method}`, `tq.ocr.pages`, `tq.ocr.request.duration`, `tq.ocr.failures{code}`, `tq.read.low_confidence_pages`, `tq.libreoffice.duration`.
- **Threads.** PDFium is not thread-safe and stage B reads documents in parallel, so every PDFium call holds one process-wide lock; OCR requests still run 4 at once.
- **CI.** The `libreoffice` job installs LibreOffice and bubblewrap and runs `pytest -m libreoffice` with `TQ_REQUIRE_LIBREOFFICE=1`, where a skip fails the run. It also lifts Ubuntu 24.04's user-namespace limit for bubblewrap.
- **Not done here:** the Document AI processor in `eu` and its NFR-05 proof need the Google Cloud project (docs/deployment.md has the steps).
