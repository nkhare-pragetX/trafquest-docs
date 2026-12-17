# B21a Workspace list, developments, revisions, closing

**Branch:** `feature/be-b21a-workspace` · **Depends on:** B06b, B13a · **Status:** see [README](README.md) §2

## Goal
Serve the RFP workspace: every RFP grouped by development, filtered by status with counts, and searchable by reference, RFP name or development. Serve one RFP's summary (S03, S05), edit its details, and close it as not quotable. Find or create developments, list a development's studies, and start a revision (a revised or resubmitted pack, with the prior TIS on or off the platform) or a re-quote of a closed RFP.

## FRD IDs and workflow sections
- FR-WS-01, FR-WS-03 (development tag), FR-WS-04 (revision part), FR-WS-06 (AC-WS-01, AC-WS-03, AC-WS-04, AC-WS-06)
- FR-AM-07 (close as not quotable; AC-AM-07 shared with B14). FR-AM-05 "keep waiting" and its reminder are removed in FRD 1.1.
- E2 data note: development tag, revision lineage, status history
- W §14.1, §14.2, §14.3, §14.4 (close), §13.5
- README §5: BQ3, BQ1 (open); FQ8, BQ6, BQ27 resolved by FRD 1.1; W12 partly answered (a revised pack is a new RFP)

## Depends on
| Session | Uses |
|---|---|
| B06a | `POST /rfps` multipart upload (this session adds the revision fields), `source_document`, `Storage` |
| B06b | `rfp_status` values and transitions, running-job check |
| B13a | Open flag count rule (B13a status mapping), `review.build_payload` not needed |
| B05 | Governing trips and level of the current calculation |
| B15 | Approved snapshot and TG sheet file (on-platform revision) |
| B03 | Session user, `audit.record(...)` |

## Inputs and outputs
- **In:** list filters, detail edits, close requests, revision requests.
- **Out:** list and summary responses; `rfp` and `development` rows; a revision or re-quote RFP linked by `revision_of_rfp_id`.
- **Service functions other sessions call:** `workspace.studies(development_id)` (B15 `studies` in `GET /output`); `developments.find_or_create(name)` (B06a `POST /rfps`).

## Rules

**1. List** (FR-WS-01, W §14.2)
1. One row per RFP. Rows are sorted by development name, then `updated_at` newest first, so the rows of a development sit together ("grouped by development").
2. Row: reference, RFP name (`project_name`), development, emirate, `status`, governing trips and period, level, open flags, revision, and the export label the RFP would get (B21b rule).
3. Governing and level come from the current revision's working (or locked) `calculation` with `is_governing_option`; with several developments, the highest governing figure and its level. `null` before any calculation.
4. Open flags = `review_item` of the current revision with kind `flag` or `missing_input` and status `open` (B13a mapping). `null` before any calculation.
5. `status` filter: one of the eight statuses `uploaded`, `processing`, `processing_failed`, `flags_to_review`, `generate_proposal`, `approval_required`, `approved`, `closed`. It is a plain `rfp.status = :status` match (no mapping).
6. `counts` returns the number per status and `all`, for the current search (S02a pills), ignoring the status filter.
7. Search `q` (trimmed, 2 to 100 characters): case-insensitive substring match on reference, RFP name or development name. Below 3 characters, only a reference prefix match (trigram needs 3).

**2. Summary** (S03, S05): identity, status, development, client, emirate (null until detected), upload date and user, calculations per development, document count, revision lineage, and `closed: { reason, by, at }` for a closed RFP.

**3. Edit details** (BQ3, BQ6). Backend only for now: no screen shows an Edit details button (BQ3).
- `reference` (1 to 20 characters, unique), `clientName` (200), `developmentName` (200): allowed while the status is not `approved` or `closed`.
- `developmentName` moves this RFP to the development with that name, found or created (rule 5). It never renames a development other RFPs share. **Open: reported.**
- Each change checks `baseVersion`, increments `lock_version` and writes `audit_entry` with old and new value.

**4. Close as not quotable** (W §14.4, FR-AM-07)
- Reason required, 10 to 2,000 characters (S03).
- Allowed from any status except `closed`, including `uploaded` (FRD 1.1, BQ27) and `approved` (BQ33). A closed approved RFP keeps its snapshot, approval and files, and they can still be downloaded. Refused while a job runs.
- Sets `status='closed'`, `closed_reason`, `closed_by`, `closed_at`; open `missing_input` items become `closed` with `resolution='closed_not_quotable'`; `audit_entry` `close`. The record is read-only afterwards; every write endpoint returns 409 `WRONG_STATUS` for a closed RFP.

**5. Developments** (FR-WS-03, E2 open question: a lightweight label)
- `name_normalized` = NFKC, trimmed, inner spaces collapsed, lower case. Unique (`uq_development_name_normalized`).
- `POST /developments` is find or create: an existing normalised name returns that development (200); a new one is created (201).

**6. Studies of a development** (S02b, S08a): every RFP of the development with reference, revision, status, date (approval date when approved, else last update) and level, newest first (`created_at`, BQ21); `approved=true` limits to RFPs that are `approved`, or `closed` after an approval (BQ33), which are the "prior TIS on the platform" choices.

**7. Revision and re-quote** (W §14.3, W12, FR-WS-04). Through `POST /rfps` with `revisionOf`. A revised or resubmitted client pack is always a new RFP under the same development, marked against the original (FRD 1.1, C5). Adding a document on the development page stays the same RFP (B06a).


| Case | Request | Result |
|---|---|---|
| Revised pack for an RFP still open | `revisionOf` an RFP that is not `approved` or `closed`, plus the new files | New RFP under the same development, `revision_of_rfp_id` set. No prior TIS is needed (the original has none yet). The original is not changed; the engineer may close it (rule 4). |
| Prior TIS on the platform | `revisionOf`, `priorStudyId` (an RFP of the same development that is `approved`, or `closed` after an approval), optional files | New RFP, `prior_tis_source='on_platform'`. A `source_document` `kind='prior_tis'`, `format='xlsx'`, `read_state='read'`, pointing at the prior study's approved TG sheet `stored_file`. One `fact` per prior line (existing use, class, quantity) with `sheet_name='Basis and sources'` and the row's cell, so each carried figure has that study as its source (W §14.3). No AI reads it. |
| Prior TIS not on the platform | `revisionOf` or just `developmentId`, plus the file `priorTis` (PDF) | New RFP, `prior_tis_source='off_platform'`; the PDF is a `source_document` `kind='prior_tis'`, read like any other document. Its figures are tagged existing; B12a flags the existing GFA for a check (S02b). **Open: reported** (no flag reason names it; default `other`, title "Existing GFA from the earlier TIS: check it", ours). |
| Re-quote a closed RFP | `revisionOf` a `closed` RFP, optional new files | New RFP linked by `revision_of_rfp_id`; the closed RFP's documents are added again as `uploaded` documents (same `stored_file`, no copy); the closed record stays read-only (W12). |

New RFPs start as `uploaded` (BQ1); "Calculate trips" starts processing. Each revision request writes `audit_entry` (`create`, with the link) (AC-WS-06: the engineer confirms the revision relationship).

## Data
**Reads:** `rfp`, `development`, `calculation`, `review_item`, `proposal`, `emirate`, `source_document`, `output_approval`, `generated_output`, `app_user`.
**Writes:** `rfp` (`reference`, `client_name`, `development_id`, `closed_*`, `status`, `revision_of_rfp_id`, `prior_tis_source`, `lock_version`), `development`, `source_document` and `fact` (revision cases), `review_item` (close), `audit_entry`.

**Migration `b21a_rfp_search_indexes`:**
| Index | Definition | Backs |
|---|---|---|
| `ix_rfp_reference_trgm` | GIN `(lower(reference) gin_trgm_ops)` | `q` substring on reference |
| `ix_rfp_project_name_trgm` | GIN `(lower(project_name) gin_trgm_ops)` | `q` on RFP name (S02a "matches reference, RFP name and development") |

`pg_trgm` is already enabled (v2 trigram indexes). Downgrade: drop both indexes. Other indexes used: `ix_rfp_status_updated_at` (status filter, counts, sort), `ix_rfp_reference` (prefix), `ix_development_name_normalized` (development search), `ix_rfp_development_id` (grouping, studies), `ix_calculation_rfp_id_status`, `ix_review_item_rfp_id_revision_no_kind_status`, `ix_rfp_revision_of_rfp_id`.

No seed data.

## API
**`GET /rfps?status=&q=&page=&pageSize=`** → 200. Used by S02a. Pagination `page` (default 1), `pageSize` (default 50, max 200).
```json
{
  "items": [{
    "id": "uuid", "reference": "RFP-0000-151", "name": "Example Tower",
    "development": { "id": "uuid", "name": "Example Harbour" },
    "emirate": "Dubai", "status": "flags_to_review",
    "governing": { "trips": 527, "period": "pm" }, "level": "Level 2", "openFlags": 5,
    "revision": 0, "exportLabel": "working_copy", "updatedAt": "2026-12-16T09:00:00Z"
  }],
  "total": 9, "page": 1, "pageSize": 50,
  "counts": { "all": 9, "uploaded": 1, "processing": 2, "processing_failed": 0, "flags_to_review": 1,
              "generate_proposal": 1, "approval_required": 1, "approved": 2, "closed": 1 }
}
```
`status` is one value or a comma-separated list (S02a's "Processing" pill sends `processing,processing_failed`). `counts` apply `q` but not `status`, so every pill keeps its count. `exportLabel` is `frozen_snapshot`, `working_copy` or `null` (not exportable). An unknown `status` → 422. S02a: matches; `development` is an object (S02a shows its name), and `emirate`, `revision`, `exportLabel` are additions.

**`GET /rfps/{id}`** → 200, 404. Used by S03, S05.
```json
{
  "id": "uuid", "reference": "RFP-0000-151", "name": "Example Harbour Block", "clientName": "Example Client",
  "development": { "id": "uuid", "name": "Example Harbour" }, "status": "uploaded",
  "version": 3, "revision": 0, "revisionOf": null, "priorTisSource": "none", "emirate": null,
  "uploaded": { "at": "2026-12-16T08:00:00Z", "by": "engineer@example.test" },
  "calculations": [{ "developmentLabel": "Example Harbour Block", "governing": { "trips": 527, "period": "pm" }, "level": "Level 2", "at": "..." }],
  "documentCount": 6, "closed": null
}
```
`revisionOf`: `{ id, reference }`. `closed`: `{ reason, by, at }`. S03 and S05: match.

**`PATCH /rfps/{id}`** `{ reference?, clientName?, developmentName?, baseVersion }` → 200 the summary. 404, 409 `VERSION_CONFLICT` / `WRONG_STATUS`, 422. No screen calls it for now (BQ3).

**`POST /rfps/{id}/close`** `{ reason, baseVersion }` → 200 the summary. 404, 409 `VERSION_CONFLICT` / `WRONG_STATUS` / `PIPELINE_RUNNING`, 422. S03: match.

**`GET /developments?q=&page=&pageSize=`** → `{ items: [{ id, name, rfpCount }], total, page, pageSize }`. S02b: match.

**`POST /developments`** `{ name }` (1 to 200 characters) → 201 or 200 `{ id, name }`. S02b: match.

**`GET /studies?developmentId=&approved=`** → `{ items: [{ rfpId, reference, name, revision, status, date, level }] }` (no pagination; a development has few RFPs; 404 for an unknown development). S02b, S08a: match.

**`POST /rfps`** (B06a owns the upload). This session adds the multipart fields `revisionOf` (uuid), `priorStudyId` (uuid) and the file part `priorTis`. 201 `{ id, reference }`; 404 for an unknown `revisionOf` or `priorStudyId`; 409 `WRONG_STATUS` when `revisionOf` is in another development; 422 when `priorStudyId` is not an approved RFP of the same development, or when neither it nor `priorTis` is given for a revision of an `approved` RFP. S02b: matches its "agree with the backend" row, as multipart for both cases.

## Background jobs
None. Revision setup writes rows in the request (no file is read).

## Errors
| Class | Status | Code | Message |
|---|---|---|---|
| `NotFoundError` | 404 | `NOT_FOUND` | "This RFP does not exist." (S03) / "This development does not exist." |
| `VersionConflictError` | 409 | `VERSION_CONFLICT` | "Someone else changed this RFP. It has been reloaded." |
| `WrongStatusError` | 409 | `WRONG_STATUS` | "This RFP is closed and read-only." / "A revision must be in the same development as the original." |
| `PipelineRunningError` | 409 | `PIPELINE_RUNNING` | "The RFP is being processed. Try again when it finishes." |
| `ValidationError` | 422 | `VALIDATION_ERROR` | "Enter a reason of at least 10 characters." / "This RFP number is already used." / "Pick an approved study of this development, or upload the earlier TIS." / "Enter at least 2 characters to search." |

## Security and audit
- Signed-in session; no roles, every user sees every RFP (W §2 decision 10). The user comes from the session (W §13.5).
- Audited: detail edits (old and new), close with reason, development created, revision and re-quote creation with the link, and every status change.
- `q` is bound as a parameter (no SQL built from text). Never logged: `q`, client names, reasons.

## Scale and performance
- Expected: hundreds to a few thousand RFPs over years, a few hundred developments. Targets: `GET /rfps` p95 under 300 ms at 10,000 RFPs; counts in the same request.
- The list runs two queries: the page (with lateral subqueries for governing, level and open flags, each on an index above) and one `GROUP BY status` count.

## Observability
- Logs: `workspace.listed` (status, q_length, total, duration_ms), `rfp.details_changed` (rfp_id, fields), `rfp.closed` (rfp_id), `rfp.revision_created` (rfp_id, revision_of, prior_tis_source). No `q` text.
- Metrics: `workspace_list_duration_ms`, `rfps_closed_total`, `revisions_created_total{prior_tis_source}`.

## Tests
**Unit:** the status filter accepts the eight statuses and rejects any other value; `name_normalized`; search length rules; rows ordered by development.
**Integration:** status filter and counts on nine invented RFPs (one per status, two approved); search by reference fragment, RFP name and development name; detail edit with stale version → 409; development move keeps the other RFPs; close with short reason → 422, then close → read-only (a later PATCH → 409); close an `uploaded` RFP → 200; close an `approved` RFP → 200, its downloads still work and it is still offered as a prior TIS; studies listed newest first; revision on the platform creates a `prior_tis` document and facts pointing at "Basis and sources" cells; off-platform revision stores the PDF; re-quote of a closed RFP re-adds its documents; revised pack for an open RFP → a new RFP in the same development with the link, the original unchanged.

**Acceptance:**
| AC | Test |
|---|---|
| AC-WS-01 | `test_ac_ws_01_list_grouped_with_emirate_status_trips_flags` |
| AC-WS-03 | `test_ac_ws_03_rfp_tagged_to_new_or_existing_development` |
| AC-WS-04 | `test_ac_ws_04_revision_carries_prior_tis_forward` |
| AC-WS-06 | `test_ac_ws_06_revision_link_and_development_recorded` |
| AC-AM-07 | `test_ac_am_07_close_not_quotable_recorded_with_reason` |

**Fixtures:** nine invented RFPs `RFP-0000-1xx` in developments "Example Harbour" and "Sample Gardens"; an approved invented study with a snapshot and TG sheet built by the B15 fixture; an invented one-page prior TIS PDF.

## Out of scope
Upload and documents (B06a). Processing and retry (B06b). Audit export (B21b). Missing-information flags (B14). Reading the off-platform prior TIS (B07, B10a). Deleting RFPs (not in the FRD or design).

## Done
- [ ] README §7 checklist
- [ ] Status filter tested for each of the eight statuses
- [ ] Every list filter and the search backed by a named index
