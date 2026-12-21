# B13a Flags and the review payload

**Branch:** `feature/be-b13a-flags-review` · **Depends on:** B05, B12b · **Status:** see [README](README.md) §2

## Goal
Collect every flag raised along the run into one list, with one flag per problem, its effect in trips and a fixed order. Serve the S06 review payload (result, provisional mark and lines left out, flags, values in the C02 shape, proceed gate) and the single-value endpoint behind C01. Let the engineer keep a flag or undo a keep or fix.

## FRD IDs and workflow sections
- FR-EX-07, FR-EX-08, FR-EX-09 (AC-EX-07, AC-EX-08, AC-EX-09)
- FRD 1.1 FR-IN-06 (AC-IN-06): raise each skipped or corrupted document as a flag with its reason; the engineer adds a readable copy or keeps the flag to continue without it
- FRD 1.1 FR-QR-03 (AC-QR-03): missing information is a blocking flag; the affected line is left out and the result is provisional. FRD 1.1 E10, E14: Proceed stays locked until every flag is resolved with Fix or Keep
- FR-LV-02 (AC-LV-02), FR-CM-04 (AC-CM-04: one flag naming both classes), FR-TG-02 (AC-TG-02: PHG never governs, shown in the payload)
- E10 data note (calculation, rates version, governing period shown and later snapshotted)
- W §10.1, §10.2 (sections removed, FQ14), §10.5, §2 (no confirmations)
- README §5: FQ8, FQ9, FQ14 (resolved by FRD 1.1), BQ7, W1, W3

## Depends on
| Session | Uses |
|---|---|
| B02b | `review_item`, `field_value`, `field_value_source`, `field_value_input`, `land_use_line`, `calculation*` tables |
| B03 | Session user, `audit.record(...)` |
| B05 | `calculation` (governing period and trips, level, `in_review_band`, `swing_*`, `is_provisional`), period totals, and `calculate(..., overrides)` to work out trips with an alternative value |
| B06b | The pipeline stage G hook that calls `flags.rebuild` |
| B10a | The minimal `raise_item()` upsert into `review_item`; this session takes it over as the flag engine's single entry point |
| B10b | `score_value()` and `needs_low_flag()` (the `low_confidence` signal, also after a correction); score parts, cap and note; current bands |
| B11, B12a, B12b | Their `raise_item()` calls (table in rule 2), `section_no` set from W §10.2, `land_use_line.alt_rate_class_id` (the other class or zone variant, for trips both ways), and the line, class and quantity values |

## Inputs and outputs
- **In:** the flag signals raised by B10b to B12b and B05 for one RFP revision, current values, calculation results.
- **Out:** the merged, ordered flag list in `review_item`; `GET /rfps/{id}/review`; `GET /rfps/{id}/values/{valueId}`; keep and reopen.
- **Service functions other sessions call:** `flags.rebuild(rfp_id, revision_no)` (B06b stage G, B13b, B14, B15 reopen); `review.build_payload(rfp_id)` (B13b, B14 responses); `review.gate(rfp_id) -> Gate` (B15 proceed); `values.to_c02(field_value_ids)` (B15 output rows, B17a `/source`, B21b export).

## Rules

**1. One problem = one flag** (W §10.1, FR-EX-07). Every raiser calls `raise_item(rfp_id, revision_no, kind, reason, subject, title_args, section_no)`; this session owns it from B10a on. It upserts by subject: a new subject gets a new item, a known subject gets the reason appended (rules below).
1. A flag's subject is one of: a `field_value` (line quantity, class, jurisdiction field), a `source_document` (skipped or corrupted document, low-confidence page), a `calculation` (borderline) or an `rfp_development` (structure, adjoining plots).
2. One subject has at most one live flag (`status` not `superseded` or `cleared`). The DB already enforces this per value and reason (`ix_review_item_field_value_id_reason`); the engine enforces it per subject.
3. When a subject has several reasons, the first in this order is the flag's `reason`; the others go to `review_item.reasons` (text[]): `cross_doc_conflict`, `not_traceable`, `ocr_mismatch`, `plan_b_assumption`, `judgement_class`, `nearest_class`, `superseded_class`, `possible_duplicate`, `zone_unclear`, `location_exception`, `low_confidence`.
4. A Low value with no other reason gets its own `low_confidence` flag. A Low value that already has a flag adds `low_confidence` to it, and the payload sends `lowScore` so S06a appends " · Low confidence ({score})" (FR-EX-07).
5. `review_item.section_no` is set by the raisers (B12a, B12b) from W §10.2, as the DB check `ck_review_item_flag_has_section` requires; `raise_item` fills it for the others (5 class, 6 quantity, 8 level, 9 files). It is audit-export data only (FQ14).

**2. Flag reasons, titles and details.** Texts in quotes are the design's (S06a, S06c, C03b mock); the others are ours and marked so. `{label}` is the value label.

| Reason | Raised by | Subject | Title | Detail | `fixField` |
|---|---|---|---|---|---|
| `low_confidence` | B10b | value | "Low confidence: {label}" | "Score {score}. Check the source, then keep or fix it." | the value's field |
| `plan_b_assumption` | B12b | quantity value | "{label} has no source: assumed at {assumption}" | "Plan B assumption, not confirmed by the client." plus " Could change the study level." when it is the swing input | quantity |
| `cross_doc_conflict` | B11 | value | "{label}: documents disagree" (ours) | "{file A} says {a}, {file B} says {b}. Calculated with {used}, the first in the rule book search order. Pick one in Source, or fix it." (ours) | the value's field |
| `not_traceable` | B11 | value | "{label}: source not found" (ours) | "The quote or cell was not found in {file}. Check the source, then keep or fix it." (ours) | the value's field |
| `ocr_mismatch` | B11 | value | "{label}: scan read differently" (ours) | "The model read {a} and OCR read {b} on page {n} of {file}. Calculated with {used}." (ours) | the value's field |
| `judgement_class` | B12b | class value | "{wording}: class {a} or {b}" (ours, design example "116 or 112") | "Judgement call in the rule book. Calculated as {a}." (ours) | class |
| `nearest_class` | B12b | class value | "{wording}: no class in the manual" (ours) | "Calculated on the nearest class, {code} {name}." (ours) | class |
| `superseded_class` | B12b | client line class | "Client class {old} replaced by {new}" (ours, design example 711 → 701) | "The client's TG table uses {old}, which the manual replaced with {new}. Calculated with {new}." (ours) | client line class |
| `possible_duplicate` | B11 | quantity value | "{label}: possible duplicate" (ours) | "Another line has the same class, plot and quantity, or a merge was unsure. Both are counted." (ours) | quantity |
| `borderline` | B05 | calculation | "Governing {period} {trips} is near the {threshold} limit" (ours) | "Within {pct} percent of {threshold} ({lower level} or {upper level}). Swing input: {swing_input_text} ({firm\|soft}). The level stays as calculated." (ours, Rule Book Step 7, FR-LV-02) | study level |
| `location_exception` | B12a | jurisdiction value | "Location exception applied: {place}" (ours) | "{place} follows {emirate or zone} by {exception or rule ID v}." (ours, FR-JD-04) | emirate or rate zone |
| `zone_unclear` | B12a | rate zone value | "Rate zone not certain: {zone}" (ours) | W1 case: "No document lists the Al Ain CBD areas. Calculated on Al Ain non-CBD rates." (ours) | rate zone |
| `structure_unclear` | B12a | development | "TIS or master plan not certain" (ours) | "Signals point both ways: {signals}. Calculated as {choice}." (ours) | grouping |
| `adjoining_plots` | B12a | development | "Adjoining plots treated as one development" (ours) | "Plots {a} and {b} are calculated as one TIS." (ours) | grouping |
| `skipped_document`, `corrupted_document`, `low_confidence_page` | B07, B08 (signal); texts B14 | document | B14 (S06c: "Document skipped: {file}", "Document corrupted: {file} (in {zip})") | B14 | none |
| `missing_input` kind (`no_gfa_or_units`, `bua_without_parking`, `marina_without_berths`, `dubai_hotel_rooms_only`, `no_default_manual`, `missing_value`) | B12b, B12a; texts B14 | value or development | B14 (S06c: "Missing: {item}") | B14 | the missing field |

W3: podium retail is a `judgement_class` flag on class 112 with the effect worked out on 116 (Dubai) or 115 (Abu Dhabi). W1: `zone_unclear` only for classes 114, 115, 123, 235, 311, 312, 313, 321, 322, with the effect on Al Ain CBD rates. In both cases the other class or zone row is `land_use_line.alt_rate_class_id`.

**3. Effect in trips** (W §10.1). Where an alternative exists, the engine calls B05 `calculate(..., overrides)` with it and stores the result on the flag: the other value, the governing figure with it, the difference and whether the level changes. Alternatives: the other conflict option or OCR reading; the other class of a judgement call; the CBD rate (W1); the 116/115 class (W3); the next level across the threshold (borderline uses `swing_delta`). No AI is involved. Plan B, low-confidence, missing and document flags have no alternative, so `effect` is null.

**4. Order.** Computed from the flag's content, never from its state, so a card does not move when it is kept:
1. `kind = missing` (blocking), `no_default_manual` first, then by line number.
2. `skipped_document` and `corrupted_document` (blocking), then `low_confidence_page`.
3. `borderline`.
4. Flags whose effect changes the level.
5. Other flags with an effect, by the size of `deltaTrips`, largest first.
6. Flags with no effect, by the reason order in rule 1.3, then line number.

`number` is the 1-based position (S06b "flag {i} of {n}").

**5. Rebuild** (`flags.rebuild`). Runs after every calculation (stage G and each B13b recalculation), in one transaction:
- A flag whose subject and reason still apply keeps its status.
- A flag whose cause is gone: `open` → `cleared`; kept and fixed flags stay as history.
- A kept flag whose value was replaced by a new document value (late document, W §7.7) → `superseded`, and a new open flag is raised. A rebuild never reopens a fixed flag on its own; a correction reopens the affected flags through B13b (FRD 1.1 FR-CL-04).
- A `skipped_document` or `corrupted_document` flag closes when a readable copy of that document is added on the development page and read (FRD 1.1 FR-IN-06): `open` → `replaced`, `closedBy` the user who added it. The added document re-runs the calculation (B06b).
- On a new revision (B15 reopen), flags are copied to the new `revision_no` with their status.
- Provisional result (FRD 1.1 FR-QR-03): `result.provisional` is `calculation.is_provisional` of the shown calculation (set by B05 when a line was left out because of an open `missing_input` item). `result.leftOut` lists one entry per open `missing_input` item with a line subject: `{ lineId, label, reason }`. With no open `missing_input` item, `provisional = false` and `leftOut = []`. A `no_default_manual` development has no calculation: `totals`, `governing` and `level` are null and `provisional` is false.

**6. Status mapping** (`review_item.status` → payload `state`):

| `review_item.status` | `state` |
|---|---|
| `open` | `open` |
| `acknowledged`, `kept_with_fee_clause`, `closed` | `kept` |
| `resolved`, `matched`, `confirmed_by_client`, `replaced` | `fixed` |
| `superseded`, `cleared` | not returned |

Items of kind `assumption` are returned in `assumption` (B14). Open items of kind `recalc` (raised by B18 rate publish, B19 go-live and other reference-data changes; never on an approved RFP) are returned as `outOfDate: { reason, since }` with the newest item's text, for example "Out of date: the Dubai rate table changed after this calculation. Recalculate before you proceed." (ours, after S08.4). Neither kind is in `flags`. A recalculation of the RFP (B13b change, `POST /rfps/{id}/processing`, or B15 reopen) sets them `cleared`.

**7. Keep and reopen** (FR-EX-09, S06a)
- Keep: `open` → `acknowledged`, with `resolved_by` and `resolved_at`. On a `skipped_document` or `corrupted_document` flag this means "continue without it", recorded with the user (FRD 1.1 FR-IN-06). A `missing_input` flag (`kind = missing`) cannot be kept: there is no assumed value to keep (FRD 1.1 FR-QR-03). It is resolved only with Fix (B13b), or by onboarding or Close for `no_default_manual`. The payload sends `canKeep: false` on it.
- `blocking` is true for `missing_input` flags and for `skipped_document` and `corrupted_document` flags. It drives the order and the card style; every open flag, blocking or not, keeps Proceed locked (rule 8).
- Reopen (Undo): `kept` or `fixed` → `open`, and the resolution fields are cleared. Reopening a fixed flag does **not** undo the correction (S06b question 5). The corrected value stays.
- Keep on a kept flag and reopen on an open flag are no-ops that return 200.
- Each write increments `rfp.lock_version` (BQ7) and writes `audit_entry` (`acknowledge` or `reopen`).

**8. Gate** (`review.gate`, used by `canProceed` and by B15, FR-OP-01). Proceed stays locked until every flag is resolved with Fix or Keep (FRD 1.1 E10, E14). B15 re-checks the gate on Proceed and a refusal names the failing item (`flagId` = the first open flag in order). There is no separate confirmation of the governing figure (E10). Blockers, in this order:

| Code | Text (shown after "The server gate did not pass: ") |
|---|---|
| `wrong_status` | "this RFP is not in review." (status is not `flags_to_review`) |
| `recalculating` | "the RFP is still recalculating. Try again in a moment." |
| `missing_input` | "{n} missing values must be given with Fix before output." |
| `open_flags` | "{open} of {total} flags left to review." (every open flag, skipped and corrupted documents included) |
| `out_of_date` | "reference data changed after this calculation. Recalculate before you proceed." |
| `missing_rate` | "class {code} has no rate row. Add the rate in Admin, Rates, then proceed." (S06.9) |

`missing_rate` is true when a line's class has no `coefficient` row for the zone in the RFP's rate version.

## Data
**Reads:** `rfp`, `rfp_development`, `land_use_line`, `client_tg_line`, `field_value`, `field_value_source`, `field_value_input`, `source_document`, `calculation`, `calculation_period_total`, `coefficient`, `app_user`, `setting` (confidence bands, review band).
**Writes:** `review_item` (`kind`, `reason`, `reasons`, `title`, `detail`, `section_no`, `status`, `resolved_by`, `resolved_at`, `field_value_id`, `calculation_id`, `rfp_development_id`, `field_key`), `rfp.lock_version`, `audit_entry`.

**Migration `b13a_review_item_document_and_effect`:**
| Change | Detail |
|---|---|
| `review_item.source_document_id` | `uuid NULL`, FK `source_document.id` ON DELETE RESTRICT |
| `review_item.effect` | `jsonb NULL`: `{ otherValue, governingTrips, deltaTrips, levelChanges }` |
| `review_item.sort_key` | `integer NULL`: the position from rule 4, written by the rebuild |
| index `ix_review_item_source_document_id_reason` | unique partial on `(source_document_id, reason)` `WHERE status NOT IN ('superseded','cleared') AND source_document_id IS NOT NULL` |
| enum `review_reason` | add `location_exception` (W §10.1 lists it; v2 and README §4 do not) |

Downgrade: drop the index and the three columns. The enum is rebuilt without `location_exception`, after rows with it are set to `other`.

The flag list uses `ix_review_item_rfp_id_revision_no_kind_status`. No seed data.

## API

**`GET /rfps/{id}/review`** → 200. Used by S06a, S06b, S06c, S06d. Every field:
```json
{
  "rfpId": "uuid", "version": 12, "revision": 0,
  "reopenedFrom": null,
  "header": { "name": "Example Tower", "reference": "RFP-0000-151", "development": "Example Harbour",
              "plot": "0000000", "emirate": "Dubai", "authority": "RTA", "manual": "Dubai manual",
              "status": "flags_to_review" },
  "result": {
    "level": "Level 2", "levelLabel": "Level 2 TIS", "bandsText": "Dubai manual, RTA bands",
    "levelText": "Level 2 stays",
    "totals": { "am": 312, "lt": 401, "pm": 527, "phg": 540 },
    "governing": { "period": "pm", "trips": 527 },
    "ratesVersion": { "id": "uuid", "versionNo": 1 },
    "provisional": false,
    "leftOut": [],
    "developments": []
  },
  "counts": { "total": 6, "reviewed": 1, "open": 5 },
  "canProceed": false,
  "blockers": [{ "code": "open_flags", "text": "5 of 6 flags left to review.", "flagId": null }],
  "recalculating": false,
  "outOfDate": null,
  "flags": [{
    "id": "uuid", "number": 2, "kind": "flag", "reason": "plan_b_assumption", "alsoReasons": ["low_confidence"],
    "blocking": false, "canKeep": true, "title": "Retail GFA has no source: assumed at 5 percent",
    "detail": "Plan B assumption, not confirmed by the client. Could change the study level.",
    "valueId": "uuid", "lowScore": 30, "state": "open", "how": null,
    "effect": null,
    "fixField": { "fieldId": "line:uuid:quantity", "label": "Podium retail GFA" },
    "closedBy": null
  }],
  "values": [ "C02 value, see below" ],
  "correctableFields": [{ "fieldId": "line:uuid:quantity", "label": "Podium retail GFA", "type": "number", "unit": "sqm", "options": null }],
  "assumption": null
}
```
- `reopenedFrom`: `{ "revision": 0, "at": "2026-12-01T10:00:00Z", "by": "Example Engineer" }` on a reopened revision (S06.10).
- `result.provisional`: true when the totals and level leave out a line with missing information (rule 5). `result.leftOut`: `[{ "lineId": "uuid", "label": "Beach club seats", "reason": "missing_value" }]`, empty when nothing is left out. `result.totals`, `result.governing` and `result.level` are null only for a `no_default_manual` development (or no emirate found).
- `result.levelText` compares with the previous calculation: "Level 2 stays", "Level 2, was Level 1" (S06b toast).
- `result.developments`: empty for one development. With several (E7), one entry per development with `id`, `label`, `plot`, `level`, `levelLabel`, `totals`, `governing`; the top-level fields then show the development with the highest governing figure. **Open: reported** (S06a draws one Result card).
- `effect`: `{ "otherValue": "650 sqm", "governingTrips": 541, "deltaTrips": 14, "levelChanges": false }` or null.
- `canKeep`: false on `missing_input` flags (Fix only), true on every other flag.
- `how` (fixed flags): text after "Fixed: ", built from the correction, for example "Podium retail GFA corrected to 3,100 sqm in the chat." or "used 650 sqm from Area_Sheet.pdf."
- `closedBy`: `{ "name", "at" }` for kept and fixed flags (FR-EX-09: who resolved it).
- `fieldId` format: `line:{landUseLineId}:{fieldKey}`, `client_line:{clientTgLineId}:class_code`, `dev:{rfpDevelopmentId}:{fieldKey}` or `rfp:{fieldKey}`. B13b parses it. `type` is `number`, `class_code`, `emirate`, `manual`, `rate_zone`, `level`, `grouping` or `text`; `options` lists the allowed values for the list types.
- `assumption`: B14 shape (S06c).

**C02 value** (in `values` and from `GET /values/{valueId}`):
```json
{
  "id": "uuid", "label": "Medical centre GFA", "value": "600 sqm", "kind": "conflict",
  "confidence": { "score": 55, "band": "low", "parts": { "ocr": 100, "model": 90, "grounding": 95, "agreement": 30 },
                  "note": "Two documents disagree. Capped until you pick one." },
  "stated": null,
  "derived": null,
  "conflict": { "chosenIndex": null, "options": [
    { "documentId": "uuid", "fileName": "Area_Sheet.pdf", "folderPath": null, "page": 2, "pageCount": 3,
      "sheetName": null, "cellRef": null, "section": "Area schedule", "quote": "Medical centre 600 sqm",
      "modelReading": "600 sqm", "value": "600 sqm" } ] },
  "none": null,
  "setByRule": null,
  "changedBy": null
}
```
- `stated`: `{ documentId, fileName, folderPath, page, pageCount, sheetName, cellRef, section, quote, modelReading, basis }`. For XLSX, `page` and `pageCount` are null and `sheetName`/`cellRef` are set (CR-02). `folderPath` is set for files from a ZIP (CR-01). `basis` is "Stated", "Derived" or "Assumed".
- `derived`: `{ explanation, inputIds }`. Every input is also in `values`.
- `none`: `{ short, text }`, for example `{ "short": "assumed", "text": "Assumed at 5 percent of tower GFA (GFA ladder rung 4): ..." }` (W §10.5: rung and reason).
- `changedBy`: `{ userName, at, note, previousValue }` when an engineer set the value (W §10.5).
- `confidence` is null for engineer-set values (they are not scored).
- Flags with no value subject (borderline, skipped or corrupted document, structure) get a value built from the flag, with `id` = the flag ID: kind `none` for files and structure, kind `derived` for borderline (the governing figure, `inputIds` = the swing input).

`kind` = `field_value.value_kind`. Additions to the C02 shape: `folderPath`, `sheetName`, `cellRef`, `confidence.band`, `changedBy` (all optional).

**`GET /rfps/{id}/values/{valueId}`** → 200 one C02 value (a current or past `field_value` of this RFP, or a flag ID as above), 404. Used by C01. Matches.

**`POST /rfps/{id}/flags/{flagId}/keep`** `{ "baseVersion": 12 }` → 200 `{ "review": {...}, "nextFlagId": "uuid" | null }`. 404, 409 `VERSION_CONFLICT`, 409 `WRONG_STATUS`, 422 `VALIDATION_ERROR`. Used by S06a, S06c.

**`POST /rfps/{id}/flags/{flagId}/reopen`** `{ "baseVersion": 12 }` → 200 `{ "review", "nextFlagId" }`. Same errors. Used by S06a.

`nextFlagId` is the first open flag after this one in order, or the first open flag, or null. No lists, so no pagination.

- `outOfDate`: `{ "reason": "Out of date: …", "since": "2026-12-10T09:00:00Z" }` or null. S06 has no banner or button for it yet; the recalculation is offered through `POST /rfps/{id}/processing` (B06b). **Open: reported.**

**Shape against the frontend:** S06a proposes `flags: [{ id, title, detail, valueId, lowScore?, state, how? }]`; this adds `number`, `kind`, `reason`, `alsoReasons`, `blocking`, `canKeep`, `effect`, `fixField`, `closedBy` (README §6 already lists `kind` and `blocking`). S06d `canProceed`, `blockers`, `revision`, `reopenedFrom` match. `result.provisional` is a boolean plus `result.leftOut[]` (FRD 1.1); S06c builds its "left out of the totals" text from `leftOut`. `assumption` matches. Keep and reopen return the review instead of an empty body.

## Background jobs
None of its own. `flags.rebuild` runs inside the pipeline job (B06b stage G) and the recalculation job (B13b), and is idempotent for the same calculation.

## Errors
| Class | Status | Code | Message |
|---|---|---|---|
| `NotFoundError` | 404 | `NOT_FOUND` | "This flag does not exist on this RFP." / "This value does not exist on this RFP." |
| `VersionConflictError` | 409 | `VERSION_CONFLICT` | "Someone else changed this RFP. It has been reloaded." |
| `WrongStatusError` | 409 | `WRONG_STATUS` | "This RFP is not in review." |
| `FlagNotKeepableError` | 422 | `VALIDATION_ERROR` | "A missing value cannot be kept. Give a value with Fix, or close the RFP as not quotable." |

Keep and reopen are allowed in `flags_to_review` only.

## Security and audit
- Signed-in session (B03). `flagId` and `valueId` must belong to the RFP in the path, or 404 (no hint that it exists elsewhere).
- Keep and reopen write `audit_entry` with `entity_table='review_item'`, the flag ID, old and new status, `user_id` from the session and `request_id`.
- Quotes, file names and values are RFP data: never logged.

## Scale and performance
- Typical RFP: 5 to 60 lines, 100 to 600 values, up to 50 flags. Target: `GET /review` p95 under 300 ms; rebuild under 2 s, plus one B05 run per alternative.
- Payload built in a fixed number of queries (no per-flag queries): values by `ix_field_value_rfp_id_field_key` (current) and `ix_field_value_land_use_line_id`; sources by `uq_field_value_source_field_value_id_option_index`; inputs by the `field_value_input` primary key; flags by `ix_review_item_rfp_id_revision_no_kind_status`; documents by `ix_source_document_rfp_id_kind`.

## Observability
- Logs: `flags.rebuilt` (rfp_id, revision_no, raised, cleared, superseded, duration_ms), `flag.kept`, `flag.reopened` (rfp_id, flag_id, reason, user_id). The request ID is on every line; the rebuild logs the job ID and the request ID that started the job.
- Metrics: `review_payload_duration_ms`, `flags_rebuild_duration_ms`, `flags_raised_total{reason}`, `flags_kept_total{reason}`, `flags_reopened_total`.

## Tests
**Unit:** reason merging (conflict + Low = one flag with `lowScore`); Low alone = one `low_confidence` flag; order rules 1 to 6 and order stable after keep; status mapping table; title and detail templates for every reason; effect for a conflict, a judgement call (W3) and W1; gate blockers in order (every open flag blocks, including a skipped document); `provisional` and `leftOut` with and without an open missing item; `canKeep` false only on missing flags; `fieldId` format.
**Integration:** rebuild on a hand-built RFP keeps kept flags, clears gone ones, supersedes a kept flag after a late document value; keep and reopen increment `lock_version` and audit; stale `baseVersion` → 409 with the current version; keep on a missing flag → 422; a skipped and a corrupted document each give one blocking flag, Keep is audited with the user, and adding a readable copy closes the flag; payload query count fixed (assert on the SQL log); a value from another RFP → 404.

**Acceptance:**
| AC | Test |
|---|---|
| AC-EX-07 | `test_ac_ex_07_one_flag_per_low_value` |
| AC-EX-08 | `test_ac_ex_08_value_source_page_quote_and_rule_link` |
| AC-EX-09 | `test_ac_ex_09_only_flags_listed_and_resolver_recorded` |
| AC-LV-02 | `test_ac_lv_02_borderline_names_swing_input_and_firmness` |
| AC-CM-04 | `test_ac_cm_04_judgement_call_one_flag_both_classes` |
| AC-TG-02 | `test_ac_tg_02_phg_above_pm_does_not_govern` |
| AC-IN-06 | `test_ac_in_06_skipped_and_corrupted_documents_flagged`: a skipped and a corrupted document each produce one flag with the reason; adding a readable copy re-runs the calculation and closes the flag; Keep is recorded with the user |
| AC-QR-03 | `test_ac_qr_03_payload_provisional_and_left_out`: an open missing item gives `provisional: true` and the line in `leftOut`; Fix gives `provisional: false` and `leftOut: []` |

**Fixtures:** invented RFP "Example Tower" (`RFP-0000-151`, plot "0000000") built by code with: a stated value from a PDF, an XLSX value (`Areas!C7`, folder `Pack/Schedules/`), a conflict 600 vs 650 sqm, a Plan B retail GFA, a podium retail judgement call, a superseded client class, a borderline PM 527, a password-protected file, a corrupted file, a missing beach club seat count.

## Out of scope
Corrections, conflict choice and recalculation (B13b). Missing-input and document flag texts, the assumption block and emails (B14). Reading the added copy and re-running (B06a, B06b). Proceed and snapshot (B15). Chat `/source` (B17a). The flag signals themselves (B10b to B12b, B05).

## As built (G7, 21 December 2026)
- Migration 0013 adds `review_item.source_document_id` (FK, RESTRICT), `effect` (jsonb) and `sort_key` (integer), plus a unique partial index on `(source_document_id, reason)` for live items. It also widens `ck_review_item_kind_status`: a flag may now be `resolved`, `replaced` or `cleared`, and a missing item `cleared`. `ix_review_item_field_value_id_reason` now ignores `cleared` rows. The downgrade maps flag `resolved`/`replaced` to `acknowledged` and `cleared` to `superseded`, then drops the columns. `location_exception` already existed, so the enum is unchanged.
- Raisers keep one row per subject and reason, and the rebuild groups the live rows of a subject into one card: the primary is the first reason in rule 1.3, and the others go to `reasons` and `alsoReasons`. Keep and reopen act on every member. That way a partial recalculation, where only some raisers run again, never loses a reason. A card's state is fixed if any member is fixed, else kept if any is kept, else open.
- The rebuild (`app/services/review/flags.py`) raises the flags no earlier session raised: `low_confidence` (its own card only when the value has no other live flag), `borderline` (`field_key` `level.{developmentId}`, one per development), the document flags and `low_confidence_page` (adopting the extractor's `document.{id}` items). It also clears open flags whose value is no longer current, supersedes kept flags whose value was replaced by a document value, and marks a document flag `replaced` when a copy with `replaces_document_id` is read. `register_after_rebuild` is the hook B14 uses.
- Stage G (`flags`) runs the rebuild after every calculation and clears open `recalc` marks.
- `setByRule` is `{ ruleId, version }` (C02, B16 AC-RU-07). A value set by a dictionary alias has no rule link (`null`).
- The `recalculating` blocker also covers a failed recalculation: "the recalculation failed. Try the change again."
- The borderline effect shows the other value rounded ("about" in the swing text), for example "855 sqm".
- The payload loads by set in a fixed number of queries; `test_review_query_count_does_not_grow_with_flags` compares two cold-session counts, before and after adding three more Low values.
- Tests: `tests/unit/test_review_unit.py`, `tests/integration/test_review_flags.py`, `tests/acceptance/test_ac_review_flags.py`, and the invented "Example Tower" in `tests/fixtures/review.py`. The borderline governs on PM 527 (swing input: the assumed podium retail, so `soft`), and PHG 569 is above PM without governing (AC-TG-02).

## Done
- [x] README §7 checklist
- [x] Payload shape written back to S06a "API (proposed)" and C02 if a field differs (no field differs; `setByRule` follows C02)
- [x] Every reason in rule 2 has a title test; texts in the design's wording where the design has one (the B13a-raised reasons and document texts in `test_review_unit.py`; the B11 and B12 raisers test their own)
- [x] `GET /review` query count fixed by a test
