# B06a Storage, upload, ZIP, documents

**Branch:** `feature/be-b06a-storage-upload` · **Depends on:** B02a, B03 · **Status:** see [README](README.md) §2

## Goal
Store every uploaded file through one `Storage` interface (cloud or local), create the RFP and its documents with status `uploaded`, and serve the document list and files through the server only. This session also owns the stage A code: type checks by content and safe ZIP unpacking. B06b decides when stage A runs.

## FRD IDs and workflow sections
- FR-WS-02, AC-WS-02 (accepted types; any other type uploaded on its own is refused with one message, FRD 1.1); FR-WS-03, AC-WS-03 (RFP created on upload, tagged to a development); FR-WS-04, AC-WS-04 (late document: waits before any calculation, re-runs the calculation after one, FRD 1.1; the revision part is B21a).
- FR-ZP-01..06, AC-ZP-01..06 (CR-01); FR-XL-01, AC-XL-01 (CR-02 intake).
- FR-IN-01 (access-restricted storage); NFR-05 (documents team restricted); NFR-10 (one storage interface).
- W §3.1, §4, §18.2. README §5: BQ1, BQ2, BQ3, BQ4, FQ10, W5, W6.

## Depends on
| Session | Uses |
|---|---|
| B02a | `stored_file`, `rfp`, `source_document` (with `folder_path`, `format`, `sha256_duplicate_of_id`, `read_state`, `not_read_reason`, `uploaded` status), `development`, `audit_entry` |
| B03 | Session dependency (`current_user`), `audit.record(...)` |
| B04, B20 | The `accepted_file_types` setting (seeded by B04) through `settings.current` (B20; a direct read of the current row until B20 lands) |
| B06b (later) | `schedule_intake(rfp_id)` is called after commit; `start_processing(...)` is called for a document added after a calculation (rule 12). Until B06b exists both calls are no-ops and stage A runs in tests directly |
| B21a | `POST /rfps` revision fields (`revisionOf`, `priorStudyId`, file `priorTis`) are passed to B21a's service; this session builds the endpoint |

New dependencies (approval first): `python-multipart`, `google-cloud-storage`.

## Inputs and outputs
- **In:** multipart uploads (files plus `developmentId`), document actions from S03, downloads from S03 and C01.
- **Out:** `stored_file` per stored object; one `rfp` (status `uploaded`, BQ1); one `source_document` per uploaded file and, after stage A, per file inside a ZIP; `audit_entry` rows; storage objects under `files/`.
- **Service functions for other sessions:** `get_storage()`, `storage.put/open/delete/exists/iter_keys`, `store_bytes(...) -> StoredFile` (B07 page images and PDF copies, B15 outputs, B21b exports), `detect_format(head, reader)`, `run_intake(session, rfp_id, document_ids)` (stage A, called by B06b).

## Rules

**Storage (NFR-10, W6, W §3.3)**
1. `Storage` protocol in `app/integrations/storage/`: `put(key, stream, content_type) -> int` (streams, returns bytes), `open(key) -> BinaryIO` (seekable), `delete(key)`, `exists(key)`, `iter_keys(prefix, older_than)`. The backend is chosen by `STORAGE_BACKEND` at installation and written to `stored_file.storage_backend` (`object_store` or `local_fs`).
2. `object_store`: one private Cloud Storage bucket in the EU region (`STORAGE_BUCKET`), uniform bucket-level access, public access prevention enforced, object versioning on (W §18.5 step 6). Access by the service account; no signed URLs (BQ4 leaves them for later).
3. `local_fs`: a root folder (`STORAGE_LOCAL_ROOT`). Keys are checked: no absolute path, no `..`, no backslash; the resolved path must stay under the root.
4. Keys never contain a user file name: `files/{stored_file_id}`. The name is kept in `stored_file.original_filename` and `source_document.display_name`.
5. `stored_file.sha256` is computed while streaming, on the bytes as stored. It is used for integrity and for duplicates inside one RFP (rule 19). Files are not shared across RFPs.

**Upload (BQ4, FQ10, W §4 steps 1–2)**
6. `POST /rfps` and `POST /rfps/{id}/documents` read the multipart body as a stream (python-multipart parser on `request.stream()`), not through `UploadFile`. Each file part is written to `Storage` as it arrives, while counting bytes and hashing.
7. Accepted formats and the size limit come from the current `accepted_file_types` setting (seeded by B04: pdf, docx, xlsx, zip, 104,857,600 bytes = 100 MiB, FQ10; read through B20's `settings.current`, not edited in Admin). A `Content-Length` above `UPLOAD_MAX_FILES` × the limit is refused before reading. Each part is stopped as soon as it passes the limit (FR-ZP-01, AC-ZP-05). At most `UPLOAD_MAX_FILES` (20) files per request.
8. Type is decided by content, not the extension (W §4 step 1). The first 8 KB of each part are buffered before the first write:

| Content | Format | Lone upload | Inside a ZIP |
|---|---|---|---|
| `%PDF-` in the first 1,024 bytes | `pdf` (B07 may change it to `scanned_pdf`) | accepted | read |
| ZIP with `[Content_Types].xml` and `word/document.xml` | `docx` | accepted | read |
| ZIP with `[Content_Types].xml` and `xl/workbook.xml` | `xlsx` | accepted | read |
| Other ZIP | `zip` | accepted | unpacked one level (rule 14) |
| OLE2 (`D0 CF 11 E0 A1 B1 1A E1`) with an `EncryptionInfo` stream | `docx` or `xlsx` from the extension | accepted, then `not_read` (rule 18) | `not_read` |
| Anything else (DWG, XLS, DOC, PNG, JPG, macro-enabled `.xlsm`/`.docm`, …) | `other` | **415**, FQ10 text | `not_read` / `unsupported_type` |

   PNG and JPG are refused (W5). A DWG is treated like any other type: there is no DWG-specific message or reason (FRD 1.1 FR-WS-02, FQ10). An XLS alone is refused like any other type (FR-WS-02 failure case); inside a ZIP it is listed as not read (CR-02). Open: reported (see report).
9. A lone ZIP gets a quick check in the request, before any row is written (FR-ZP-05, AC-ZP-05): the central directory is read back from `Storage` with a seekable reader. Refused when it cannot be read (corrupt), when every file entry is encrypted (password-protected archive), or when the declared entry count or total size passes `ZIP_MAX_FILES` or `ZIP_MAX_UNPACKED_BYTES`.
10. All or nothing: if any part is refused, the request fails, no row is written and the objects already stored are deleted. A crash between the write and the commit leaves an object with no `stored_file` row; the B06b cleanup deletes those after 24 hours.
11. On success, in one transaction: `rfp` (reference `RFP-{yyyy}-{nnnn}` from the sequence `rfp_reference_seq`, status `uploaded`, `development_id`, `created_by`), then per file a `stored_file` and a `source_document` (`kind = rfp`, `format` from rule 8, `status = uploaded`, `read_state = not_checked`, `is_late` false). B10a may change `kind` later. After commit, `schedule_intake(rfp_id)` (B06b).
12. Late document (FR-WS-04, FRD 1.1, BQ2): `POST /rfps/{id}/documents` is allowed while the RFP status is `uploaded` or `flags_to_review`. Rows get `is_late = (status <> 'uploaded')`.
    - Added before any calculation (status `uploaded`): the documents wait as `uploaded` until Calculate trips (`POST /processing`).
    - Added after a calculation (status `flags_to_review`): in the same transaction, B06b `start_processing(session, rfp, user_id=…, late=True)` creates the run and sets the status to `processing`; the job is enqueued after commit. The system reads the new documents and re-runs the calculation, re-flagging only the affected fields (B06b rule 12). Engineer corrections are never overwritten.
    - An optional `replacesDocumentId` form field links a replacement for a file that was skipped or corrupted (AC-ZP-06); without it, a not-read document in the same RFP with the same base name (without extension, case ignored) is linked. B13a closes that file's `skipped_document` or `corrupted_document` flag once the replacement is read.

**ZIP unpacking: stage A code here, run by B06b (CR-01, W §4 step 3)**
13. `run_intake` handles every document of the run whose `read_state` is `not_checked`. It is idempotent: a ZIP already unpacked (it has child rows) is skipped.
14. Every subfolder is read (FR-ZP-02). A ZIP inside the top ZIP is opened once more; a ZIP inside that is `not_read` / `unsupported_type` (FR-ZP-02, "one level of nested zip").
15. Entry names: UTF-8 when the ZIP flag says so, otherwise CP437. Refused as `not_read` / `unsupported_type`, and never written: absolute paths, drive letters, any `..` segment after normalising `\` to `/`, and symbolic links. Folder entries are not files. `__MACOSX/` entries and `.DS_Store` are system metadata, not files of the pack, so they are not listed (Open: reported).
16. Limits, checked on the bytes actually read, not the declared sizes: `ZIP_MAX_FILES` (500) entries, `ZIP_MAX_UNPACKED_BYTES` (1 GiB) in all, `ZIP_MAX_RATIO` (100) per entry. If a limit is passed during unpacking, the whole ZIP is rolled back: its children are deleted, and the ZIP becomes `not_read` / `corrupt` with the reason in `rejection_reason` (FR-ZP-05).
17. Each entry becomes a `stored_file` and a `source_document`: `archive_file_id` = the ZIP's `stored_file`, `display_name` = base name, `folder_path` = folder inside the top ZIP with a trailing `/` (nested: `Plans/Old_Pack.zip/Sheets/`), `format` from rule 8 (FR-ZP-03). Two files with the same name in different folders stay separate rows. The ZIP row itself becomes `read_state = read`, is kept as uploaded (CR-01 data note), and is hidden from S03 and S04 lists once it has children.
18. Type check of each file, without opening it fully: an encrypted OOXML file is `not_read` / `password_protected` (DOCX) or `protected_workbook` (XLSX); an encrypted ZIP entry is `not_read` / `password_protected`; a DOCX or XLSX that fails the ZIP CRC check is `not_read` / `corrupt`. Not-read files get `status = rejected`. Password-protected and corrupt PDFs are found by B07 (FQ10).
19. Duplicates (W §4 step 4): a file whose `sha256` equals that of an earlier readable file in the same RFP is `not_read` / `duplicate` with `sha256_duplicate_of_id` set. It is read once and shows "duplicate of …".
20. Count check (W §4 step 5, AC-ZP-04): files received = files read + files not read, per ZIP. `run_intake` asserts it and logs the counts.

**Documents (BQ3, W §18.2)**
21. Backend only for now: no screen shows a Remove button (BQ3). Remove only while the document `status` is `uploaded` or it was `rejected` by stage A, and the RFP status is `uploaded` or `flags_to_review` (BQ3). Removing a ZIP removes its children. The row, its `stored_file` and the object are deleted; the audit row keeps the name.
22. Downloads go through the server after the session check. The RFP is part of every lookup (`rfp_id` and `id`), so a document ID from another RFP returns 404.

## Data
**Reads and writes**
- `stored_file`: `storage_backend`, `storage_key`, `original_filename`, `mime_type`, `byte_size`, `sha256`, `created_by`.
- `rfp`: insert only here (`reference`, `development_id`, `status = 'uploaded'`, `status_changed_at`, `created_by`). Status changes belong to B06b.
- `source_document`: `rfp_id`, `stored_file_id`, `archive_file_id`, `kind`, `display_name`, `folder_path`, `format`, `status`, `read_state`, `not_read_reason`, `rejection_reason`, `sha256_duplicate_of_id`, `is_late`.
- `development` (read, to check `developmentId`).

**Migration `b06a_upload`**
| Change | Detail |
|---|---|
| Sequence `rfp_reference_seq` | `START 1`; reference = `RFP-` + year + `-` + `lpad(nextval, 4, '0')` |
| `source_document.replaces_document_id` | `uuid NULL`, FK `source_document.id` `ON DELETE SET NULL`; index `ix_source_document_replaces_document_id` |
| Downgrade | Drop the index, the column and the sequence |

Indexes used: `ix_source_document_rfp_id_kind` (document list by RFP), `ix_stored_file_sha256` (duplicates), `uq_stored_file_storage_key`.

No seed data.

## API
**`GET /uploads/accepted-types`** → 200
Built from the `accepted_file_types` setting and config: `{ extensions: ['.pdf', '.docx', '.xlsx', '.zip'], mimeTypes: [...], maxFileBytes: 104857600, maxFiles: 20, hint: "PDF, scanned PDF, DOCX, XLSX, or the whole pack as one ZIP up to 100 MB.", rejectedMessage: "This file type is not accepted. Upload PDF, DOCX, XLSX or ZIP files." }`. There is no DWG message (FRD 1.1 FR-WS-02). S02b, S03: matches (S02b proposes the endpoint without a shape).

**`POST /rfps`** (multipart: `files` repeated, `developmentId`; `revisionOf`, `priorStudyId`, `priorTis` handled by B21a) → **201** `{ id, reference, status: 'uploaded' }`. Codes 201, 401, 413, 415, 422. S02b: matches (`{ id, reference }` plus `status`). S02b's "ZIP straight to storage" row is replaced by multipart (BQ4); progress comes from the request.

**`GET /rfps/{id}/documents?page=1&pageSize=200`** → 200 `{ items, total, page, pageSize }`, ordered by `folder_path`, `display_name`. Item:
`{ id, fileName, type, size, from: { zip, folderPath } | null, note, format, readState, notReadReason, status, pageCount, isLate, duplicateOfId, canRemove }`.
- `type`: "PDF", "Scanned PDF", "DOCX", "XLSX", "ZIP", "Other". `size` in bytes. `from.zip` is the top ZIP's name.
- `note`: null for a readable file; otherwise from this table (S03 texts, ours where marked):

| State | Note |
|---|---|
| ZIP not yet unpacked | "Being opened. Its files appear here in a moment." (ours) |
| `corrupt` | "Could not be opened: it will be raised as a flag." |
| `password_protected`, `protected_workbook` | "Password protected: it will be skipped and raised as a flag. Attach an unlocked copy." |
| `unsupported_type` | "Not an accepted type: it will be skipped and raised as a flag." (ours) |
| `duplicate` | "Duplicate of {folderPath}{fileName}: read once." (ours, W §4) |

S03: shape differs: the list is wrapped in the paged envelope (README §3), and extra fields are added.

**`POST /rfps/{id}/documents`** (multipart: `files`, optional `replacesDocumentId`) → **201** `{ items: [document], jobId }`. `jobId` is the processing run started for a document added after a calculation (rule 12), else null. Codes 201, 404, 409, 413, 415, 422. S03: matches, plus `jobId`.

**`DELETE /rfps/{id}/documents/{documentId}`** → **204**. Codes 204, 404, 409. No screen calls it for now (BQ3).

**`GET /rfps/{id}/documents/{documentId}/file[?copy=pdf]`** → 200, the original bytes streamed. `Content-Type` from `stored_file.mime_type`; `Content-Disposition: inline` for PDF, `attachment` for others, with an RFC 5987 file name; `Cache-Control: private, no-store`. `?copy=pdf` returns B07's PDF copy of a DOCX (404 until it exists). S03, C01: matches (`#page={n}` works on the PDF or the copy).

## Background jobs
None run here. `run_intake` is stage A, run by B06b (`intake` job right after upload, and stage A of every processing run). It writes rows for one ZIP in one transaction and skips ZIPs already done, so it can repeat safely.

## Errors
| `AppError` subclass | HTTP | Code | Message |
|---|---|---|---|
| `FileTooLarge` | 413 | `FILE_TOO_LARGE` | "{fileName} is larger than 100 MB." |
| `ArchiveTooLarge` | 413 | `FILE_TOO_LARGE` | "{fileName} holds more than {maxFiles} files or more than {maxUnpacked} when unpacked." |
| `FileTypeRejected` | 415 | `FILE_TYPE_REJECTED` | "This file type is not accepted. Upload PDF, DOCX, XLSX or ZIP files." (FRD 1.1 FR-WS-02; `details.fileName` names the file) |
| `ArchivePasswordProtected` | 415 | `FILE_TYPE_REJECTED` | "{fileName} is password protected. Upload the zip without a password." |
| `ArchiveCorrupt` | 415 | `FILE_TYPE_REJECTED` | "{fileName} cannot be opened. Upload it again or send the files separately." |
| `NoFiles` | 422 | `VALIDATION_ERROR` | "Add files first." |
| `TooManyFiles` | 422 | `VALIDATION_ERROR` | "Upload at most {maxFiles} files at a time." |
| `DevelopmentRequired` | 422 | `VALIDATION_ERROR` | "Choose a development." |
| `DocumentsLocked` | 409 | `WRONG_STATUS` | "Documents cannot be added while the RFP is processing or after it has gone to output." |
| `DocumentAlreadyRead` | 409 | `WRONG_STATUS` | "This document has been read and cannot be removed." |
| `NotFound` | 404 | `NOT_FOUND` | "This document does not exist." |

## Security and audit
- Every route needs a session (B03). Lookups always filter by `rfp_id`. The bucket is private; nothing is served by URL from storage.
- Uploaded bytes are never executed or parsed in the API beyond magic bytes and the ZIP central directory. Office files are opened only by B07/B08 in the sandbox (W §18.2).
- `audit.record` in the same transaction: `create` on `rfp`; `create` per `source_document` (`entity_table = 'source_document'`, `entity_id`, `new_value` = file name, `rfp_id`); `delete` on removal (`old_value` = file name). `audit_entry.source_document_id` stays null on these rows, so a removal is not blocked by the foreign key. Stage A rows use the uploader as `created_by` and `user_id`.
- Never logged: file names, folder paths, file content, the multipart body.

## Scale and performance
- About 8 documents per RFP, 500 RFPs a year, 5,000 files a year (DB design v2).
- Upload memory stays flat: chunks of 1 MiB go straight to storage. A 100 MB ZIP on a 50 Mbit/s link takes about 16 seconds; the API adds only the hashing.
- The document list is one query on `ix_source_document_rfp_id_kind` joined to `stored_file`; under 50 ms for 500 rows.
- Unpacking 1 GiB locally takes under 30 seconds and runs in the worker, not the API.

## Observability
- Logs: `upload.accepted` (`rfp_id`, `file_count`, `bytes`, `formats`), `upload.rejected` (`code`, `format`, `bytes`), `intake.zip` (`document_id`, `entries`, `read`, `not_read`, `ignored`, `bytes_unpacked`), `document.removed` (`document_id`). Every line carries `request_id`; worker lines also carry `background_job_id`.
- Metrics: `upload_bytes_total`, `upload_rejected_total{code}`, `zip_entries_total{result}`, `storage_operation_seconds{op,backend}`.

## Tests
- **Unit:** magic-byte detection for each row of rule 8; path checks (`../x`, `/etc/x`, `C:\x`, `a\..\b`, symlink); CP437 and UTF-8 names; limits on real bytes with a lying header; duplicate by hash; note texts per reason; `local_fs` key checks.
- **Integration** (PostgreSQL and `local_fs` on `tmp_path`, which is the storage fake): streamed upload with a 101 MiB part stops early and leaves no rows and no objects; all-or-nothing on one bad file; document list paging; removal rules; download scoped by RFP; `object_store` against a GCS emulator is optional and marked `slow`.
- **Acceptance:**

| AC | Test |
|---|---|
| AC-WS-02 | `test_ac_ws_02_types_and_other_refused`: PDF, DOCX, XLSX, ZIP accepted; a lone DWG and a lone PNG each get 415 with the one FQ10 text; a DWG in a ZIP is `not_read`/`unsupported_type` |
| AC-WS-03 | `test_ac_ws_03_rfp_created_on_upload`: RFP with status `uploaded` under the development, audited |
| AC-WS-04 | `test_ac_ws_04_late_document`: added to an `uploaded` RFP, it waits as `uploaded` and no run starts; added to a `flags_to_review` RFP, it has `is_late`, the response carries a `jobId`, and the RFP is `processing` |
| AC-ZP-01 | `test_ac_zp_01_95mb_zip`: a 95 MiB ZIP uploads; one document per file after stage A |
| AC-ZP-02 | `test_ac_zp_02_subfolders_and_nested_zip`: two folder levels and one nested ZIP; every file has its `folder_path` |
| AC-ZP-03 | `test_ac_zp_03_four_documents`: PDF, scanned PDF, DOCX, XLSX give four documents (extraction itself is B10a) |
| AC-ZP-04 | `test_ac_zp_04_unreadable_listed`: DWG, password-protected PDF (after B07) and corrupt file listed with reasons; read + listed = entries |
| AC-ZP-05 | `test_ac_zp_05_refused_before_extraction`: 140 MiB refused with the limit; corrupt and encrypted ZIPs refused; no RFP row, no object |
| AC-ZP-06 | `test_ac_zp_06_replacement_linked`: replacement links to the not-read file (flag closing is B13a) |
| AC-XL-01 | `test_ac_xl_01_xlsx_alone_and_in_zip`: both become `xlsx` documents |

- **Fixtures** (built by code in `tests/fixtures/files.py`): tiny PDFs, DOCX and XLSX made with the standard library; ZIPs with folders, a nested ZIP, a ZIP inside that, `../` entries, a symlink, an encrypted entry, a lying-size bomb; a file starting with `AC1032`; an OLE2 file with an `EncryptionInfo` name. Large files are sparse temp files, never committed.

## Out of scope
Reading files (B07, B08). Starting processing and the status machine (B06b). Revision and re-quote fields, RFP details edit, closing (B21a). `skipped_document` and `corrupted_document` flags (B13a). The late-document run itself (B06b). Page images (B07). Signed upload URLs (BQ4, later).

## Done
- [ ] README §7 checklist
- [ ] `STORAGE_BACKEND`, `STORAGE_BUCKET`, `STORAGE_LOCAL_ROOT`, `UPLOAD_MAX_FILES`, `ZIP_MAX_FILES`, `ZIP_MAX_UNPACKED_BYTES`, `ZIP_MAX_RATIO` in `config.py` and `.env.example`
- [ ] A 100 MiB upload keeps API memory under 50 MB (measured once, noted in the PR)
- [ ] Bucket settings (private, uniform access, public access prevention, versioning) written in the deployment notes
- [ ] S03 told about the paged envelope and the ZIP row before stage A
