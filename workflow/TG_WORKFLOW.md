# TrafQuest workflow: sign-in to approved TG sheet and proposal

**For:** engineers who will write and build the backend and AI sessions · **Version:** 0.3 draft · **Date:** 16 December 2026

This document covers the whole platform: sign-in, the RFP workspace, what happens to an RFP from upload to approval, chat, rules and Admin. It says which tool does each step, and how the same land use found in several files becomes **one** line on the TG sheet. Use it to split the work into session files. FRD 1.1 (`Business_documents/TrafQuest Trip-Gen FRD V2.pdf`, version 1.1, 15 December 2026) stays the source for exact requirements and acceptance criteria. In this document, "the FRD" means FRD 1.1.

Labels used here:

- **[Decided]**: from FRD 1.1, or confirmed by the product owner on 15 December 2026.
- **[Proposed]**: an engineering choice made in this document. Change it in review if you have a better one.
- **[Open]**: needs an answer. All open points are in section 20, each with the default to build until it is answered.

## Contents

1. [The workflow on one page](#1-the-workflow-on-one-page)
2. [Decisions that apply everywhere](#2-decisions-that-apply-everywhere)
3. [Tools and models](#3-tools-and-models)
4. [Stage A: intake](#4-stage-a-intake)
5. [Stage B: make every file readable](#5-stage-b-make-every-file-readable)
6. [Stage C: extract facts from each document](#6-stage-c-extract-facts-from-each-document)
7. [Stage D: merge facts into one line per land use](#7-stage-d-merge-facts-into-one-line-per-land-use)
8. [Stage E: apply the rule book](#8-stage-e-apply-the-rule-book)
9. [Stage F: calculate trips and level](#9-stage-f-calculate-trips-and-level)
10. [Stage G: flags, review and approval](#10-stage-g-flags-review-and-approval)
11. [Chat and RAG](#11-chat-and-rag)
12. [Learning without training](#12-learning-without-training)
13. [Sign-in and sessions](#13-sign-in-and-sessions)
14. [Workspace, status and emails](#14-workspace-status-and-emails)
15. [Output: TG sheet, proposal, approval and export](#15-output-tg-sheet-proposal-approval-and-export)
16. [Admin](#16-admin)
17. [Worked example](#17-worked-example)
18. [Errors, security, cost and quality](#18-errors-security-cost-and-quality)
19. [Database changes and how to split the sessions](#19-database-changes-and-how-to-split-the-sessions)
20. [Open questions](#20-open-questions)

---

## 1. The workflow on one page

### 1.1 The whole platform

```mermaid
flowchart LR
    S[Sign in] --> W[RFP workspace]
    W --> U[Upload files]
    U --> X[Read, merge,<br/>calculate]
    X -->|flags, including<br/>missing information| V[Review flags]
    V -->|Fix, client reply,<br/>document added| X
    V --> O[TG sheet, proposal,<br/>cover email]
    O --> A[Approve and<br/>download]
    W --> AD[Admin]
    AD --> RD[(Rates, dictionary,<br/>rules, templates,<br/>settings, users)]
    RD -.-> X
    C[Chat, on every screen] -.->|/teach| RD
    C -.->|/correct| V
```

| FRD module | Section here | Screens |
|---|---|---|
| E1 Sign-in | 13 | S01 |
| E2 Workspace and intake | 4, 14 | S02, S05 |
| E3 Reading files and OCR | 5 | S03 |
| E4 Extraction and merging | 6, 7 | S03, S06 |
| E5 Emirate and manual | 8.1 | S06 |
| E6, E7 TIS or master plan, several developments | 8.2 | S06 |
| E8 Class matching | 8.3 | S06 |
| E9 Quantities and Plan B | 8.4 | S06 |
| E10, E11 Calculation and study level | 9 | S06 |
| E12 Missing data and assumptions | 8.4, 14.4, 14.5 | S06 |
| E13 Chat and learning | 11, 12 | C03 |
| E14 Output and approval | 15 | S08 |
| E15 Clarifying questions | 11.4 | C03 |
| A1 Rates, emirates, locations, dictionary, templates | 16.1 to 16.5 | S09 to S14 |
| A2 Rules and history | 16.6 | S16, S17 |
| A3 Settings, users, deployment | 16.7, 16.8, 18.5 | S15 |
| CR-01 ZIP, CR-02 Excel | 4, 5.3 | S02, S03 |

### 1.2 From files to TG sheet

```mermaid
flowchart TD
    A[A. Intake<br/>PDF, DOCX, XLSX, ZIP] --> B[B. Make readable<br/>text, page images, cells, OCR]
    B --> C[C. Extract facts<br/>Gemini, one document at a time]
    C --> D[D. Merge<br/>one line per land use]
    D --> E[E. Apply the rule book<br/>manual, TIS or master plan, class, quantity]
    E --> F[F. Calculate<br/>Python only, no AI]
    F --> G[G. Flags and review<br/>missing information is a flag]
    G -->|Fix or client reply| E
    G -->|every flag resolved| H[Snapshot, TG sheet, cover email]
    H --> P[Pick template, generate proposal]
    P --> K[Engineer approves]
    G -.->|/teach| R[(Rules store)]
    R -.->|from the next RFP| E
```

| Stage | Who does it | Output |
|---|---|---|
| A. Intake | Code | Stored files, one `source_document` per file |
| B. Make readable | Code, plus OCR for scanned pages | Text, page images and cells, each with its position |
| C. Extract facts | **Gemini** | A list of facts per document, each with page or cell and quote |
| D. Merge | Code first, Gemini only for unclear pairs | Land-use lines with no duplicates, conflicts marked |
| E. Apply the rule book | Code, plus Gemini for unclear wording | Manual, rate variant, class and quantity per line |
| F. Calculate | Code | Trips per line, governing figure, study level |
| G. Review | **Engineer** | Resolved flags, then an approved TG sheet |

**The main principle:** the AI reads, code decides and calculates, the engineer approves. The AI never produces a trip number, a rate or a study level.

---

## 2. Decisions that apply everywhere

| # | Decision | Status |
|---|---|---|
| 1 | **No fine-tuning now.** No QLoRA and no training pipeline. The platform learns from rules (section 12). The SOW lists fine-tuning as a deliverable, so the scope change must be agreed with TrafQuest in writing. | [Decided] |
| 2 | **Gemini through an API** is the AI model. | [Decided] |
| 3 | **Governing trips = the highest of the weekday AM, LT and PM totals.** Not PM only, as the SOW formula says. The Peak Hour Generator (PHG) column is shown but never governs. | [Decided] |
| 4 | **No step-by-step confirmation.** The platform runs to the end, calculates and raises flags. The engineer reviews only the flags and can change anything. | [Decided] |
| 5 | **CBD follows the rule book (Step 1) and the Abu Dhabi TG sheet.** FRD 1.1 agrees: the plot's sector is checked against the final CBD list (rule book Step 1 table, ITC Circular 2024-TIS-0078), which is held and edited in Admin (section 16.4). | [Decided] |
| 6 | Where the rule book and FRD 1.1 differ on anything else, **FRD 1.1 wins** until section 20 is answered. | [Proposed] |
| 7 | Rates come only from the published rate table (loaded from the two TG sheets). The AI never supplies a rate. | [Decided] |
| 8 | A missing value stays empty. It is never invented. | [Decided] |
| 9 | **Gemini reads every file. OCR also runs on scanned pages,** because the FRD requires it (FR-IN-02). Gemini could read scans alone, but OCR stays as the second check (section 5.2). | [Decided] |
| 10 | **No roles and no emails.** Every user can do everything, and every change records who made it. | [Decided] FRD 1.1 |
| 11 | **The run never stops early.** Missing information is a blocking flag, not a status or a screen. The affected use is left out of the totals, which are marked provisional (section 8.4). | [Decided] FRD 1.1 FR-QR-03 |

**Ignore old "confirmation" wording.** FRD 1.1 has no confirmation steps and no review sections, but some text was not updated:

| Place in FRD 1.1 | What it still says | Read it as |
|---|---|---|
| E10 goal and primary flow | "confirmed quantities", "three confirmed lines" | Resolved quantities and lines |

---

## 3. Tools and models

### 3.1 Which tool reads which file

**Gemini reads every document directly**, including scans, tables, maps and drawings. The other tools do not replace it. They do two jobs Gemini cannot do reliably alone: **show the exact place** a value came from, and **check** that the number is really there.

| File | Gemini gets | What code adds, and why | A value points to |
|---|---|---|---|
| PDF with text | The PDF | Reads the text positions, to check the quote and highlight it | Page and highlight box |
| Scanned PDF | The PDF | Runs OCR, because a scan has no text to check against | Page and highlight box |
| Drawing, map, site plan (PDF) | The PDF, plus enlarged parts of big sheets | Same as above, depending on whether it has text | Page and highlight box |
| DOCX | A PDF copy of it | Makes the PDF copy, because Word has no fixed page numbers and the screen must show the page | Page of the PDF copy |
| XLSX | The cells as text, with their addresses | Reads the cells, because the FRD needs sheet and cell, and hidden sheets must be listed | Sheet and cell, for example `Areas!C7` |
| ZIP | Each file inside, as above | Unpacks it | Folder path plus the above |
| Any other type uploaded on its own | Nothing | Refused with 415: "This file type is not accepted. Upload PDF, DOCX, XLSX or ZIP files." | Not stored |
| Inside a ZIP: any other type, or password protected | Nothing | Marked `skipped` with the reason and raised as a blocking flag, never skipped silently | Not read |
| Inside a ZIP or uploaded: cannot be opened | Nothing | Marked `corrupted` and raised as a blocking flag | Not read |

Tools: `pdfplumber` for PDF text positions, LibreOffice for the DOCX to PDF copy, `openpyxl` for XLSX, Document AI for OCR.

**Why not send DOCX and XLSX as they are?** Gemini 4 can open both. But we would get a value without a dependable page or cell, and the engineer could not open its source (FR-EX-08, FR-XL-03).

### 3.2 AI services

Checked against Google's documentation on 15 December 2026. Model names and prices change often, so keep model IDs in configuration, never in code.

| Job | Service | Why |
|---|---|---|
| Extraction, merge check, wording match, chat, email and proposal text | **`gemini-4-hydrogen`** | Reads PDFs and images, returns structured JSON, supports function calling, and has the lowest price in the Gemini 4 family ($1.50 in, $7.50 out per 1M tokens; about 10% more on the EU endpoint). Offered in the EU multi-region. |
| Optional second read of hard pages | `gemini-4-carbon` | Google's strongest reasoning model ($4 in, $20 out). **Off by default**: turn it on only if tests show a gain, and after checking the logging rule below. |
| OCR for scanned pages | **Document AI Enterprise OCR**, `eu` location | Gives text independent of Gemini, so we can check Gemini's reading. Online limit is 15 pages per request, so send pages in groups or use batch. |
| Search vectors for chat | `gemini-embedding-2`, 768 dimensions | Text input limit is 8,192 tokens. |

**How to connect [Proposed].** Use the `google-genai` Python SDK against **Google Cloud (Vertex AI), `eu` multi-region**, with a service account in TrafQuest's own project. Reasons:

- NFR-05 needs Middle East or EU hosting. The plain Gemini API (AI Studio key) may store data transiently "in any country". The Cloud `global` endpoint gives no location control either.
- The Gemini 4 pages list `global`, `us` and `eu` only, with no Middle East region.
- Google's page warns that endpoints alone do not guarantee data residency. Confirm the data residency terms with Google before go-live.

An AI Studio API key is acceptable for **early development with invented documents only**. Never send client files through the free tier: Google may use that content to improve its products, and people may read it.

**Data settings to switch on before real RFPs (NFR-05):**

- Turn off all caching for the project. It is on by default.
- Do not use Google Search grounding, and do not enable request-response logging.
- Abuse logging: Google's current page exempts customers with a Google Cloud **Master Agreement**. The FRD expects an exemption request or invoiced billing, so someone must confirm which applies.
- Gemini 4 Carbon and Neon fall under stricter "Frontier" logging, up to 30 days. Hydrogen is not on that list.

### 3.3 Application stack

| Part | Choice | Status |
|---|---|---|
| API | Python, FastAPI | [Decided] SOW |
| Database | PostgreSQL, SQLAlchemy 2, Alembic, psycopg 3 | [Decided] DB design v2 |
| Vector search | `pgvector` in the same database | [Proposed] No second database to run |
| Background work | Worker process with a PostgreSQL queue (for example Procrastinate), progress in `background_job` | [Proposed] No Redis to run, works in cloud and local |
| Files | One storage interface: Cloud Storage or local folder | [Decided] NFR-10 |
| PDF rendering | `pypdfium2` | [Proposed] Permissive licence. PyMuPDF is AGPL, so avoid it without a commercial licence |
| TG sheet output | `openpyxl` filling TrafQuest's template | [Proposed] |
| Proposal output | `docxtpl` filling the DOCX template | [Proposed] |
| AI access | One `InferenceClient` interface, with Gemini as its first implementation | [Decided] NFR-10 |

Gemini cannot run offline. Local mode (NFR-10) needs another model later, so keep every AI call behind `InferenceClient`. See Q6.

---

## 4. Stage A: intake

**Input:** one or many files, or a ZIP, plus the development they belong to.
**Output:** an RFP with status `uploaded` and one `source_document` per file.
**FRD:** FRD 1.1 E2, CR-01, CR-02.

1. Check type and size in the browser and again on the server by reading the file's first bytes, not only its extension. Accepted: PDF, scanned PDF, DOCX, XLSX and ZIP. Any other type uploaded on its own is refused with 415 and one message naming the accepted formats.
2. Upload a ZIP straight to storage with a signed URL. The limit is 100 MB.
3. Unpack the ZIP in a worker. Read all subfolders and one level of nested ZIP. Keep each file's folder path. Block unsafe paths (`../`), and set limits for file count and total unpacked size.
4. Compute the SHA-256 of every file. **The same file twice is read once**: link both names to it and show "duplicate of …". A duplicate raises no flag.
5. Record every file as `read` or `not read` with a reason. The processing screen shows each document as `accepted`, `skipped` (type not accepted, or password protected) or `corrupted` (could not be opened). The counts add up to the number of documents (AC-IN-07).
6. Each skipped or corrupted document raises a blocking flag (`skipped_document`, `corrupted_document`). The engineer adds a readable copy on the development page, which closes the flag and re-runs, or chooses Keep to continue without it.
7. Processing starts only when the engineer selects **Calculate trips**. Queue the job with an idempotency key, so a double click cannot start it twice. Status becomes `processing`. The engineer may leave the processing screen; the flags page opens by itself when processing ends.

**While any RFP is processing,** rate editing and publishing are locked (FR-AD-09).

**Late document (added on the development page, same RFP):**

- Added before any calculation: it waits as uploaded until Calculate trips.
- Added after a calculation: the add request reads it and re-runs the calculation automatically. Status goes to `processing`. Stages A to C run for the new file only, then stage D again for the whole RFP (section 7.7). Only the affected fields are flagged again.

---

## 5. Stage B: make every file readable

**Output:** `document_page` rows with text blocks, positions, page image and reading method.
**FRD:** E3, CR-02.

### 5.1 PDF and DOCX

1. DOCX only: make a PDF copy. Keep the original for download. From here both are the same.
2. For each page, read the text and its positions.
3. If a page has no usable text, or a scanned table covers part of it, run OCR on that page. This is automatic. Nobody chooses.
4. Keep a page image for the source panel. For big drawings (A1, A0), also cut enlarged parts, because small labels disappear when a large sheet is scaled down.
5. Store the method (`native` or `ocr`) and the page confidence.
6. A page below the page confidence threshold raises a flag naming the document and page. Its values are **not** used until the engineer resolves the flag (FR-IN-03).

The PDF then goes to Gemini in stage C. Page numbers match, because Gemini and the screen use the same PDF.

### 5.2 Why OCR, if Gemini can read scans?

**[Decided] We keep OCR, because the FRD requires it.** It could be removed later only if TrafQuest changes FR-IN-02. Gemini does the reading. OCR is only a **second check, and only on scanned pages**. A normal PDF never goes through OCR.

| Reason | Example |
|---|---|
| **Catch a misread number** | The scan says 14,864. Gemini returns 14,364. On a scan there is no text to compare with, so without OCR nobody notices |
| **Highlight the right place** | The source panel marks the exact words. Gemini can return a box, but OCR positions come from the text itself |
| **Score the page** | The FRD needs a confidence score per page, and OCR on scanned pages (FR-IN-02, FR-IN-03) |

It costs about $0.05 for 36 pages. If Gemini and OCR disagree on a number, keep Gemini's value, lower its confidence and flag it as `ocr_mismatch` (section 6.4).

### 5.3 XLSX

1. Open with calculated values, not formulas. If a formula has no stored result, recalculate the file with LibreOffice first.
2. Copy merged header text to every column it covers.
3. Turn each visible sheet into a text grid that **keeps cell addresses**, for example `C7: 600`. Gemini must return the address with each value.
4. After extraction, read the cell again in code. If the value is different, reject the fact.
5. List hidden sheets and sheets without a table as not read. A password protected workbook is a skipped document and raises a flag (section 4). Charts and images inside workbooks are not read.

---

## 6. Stage C: extract facts from each document

**Output:** a list of **facts** per document.
**FRD:** E4. One model call sequence per document (FR-EX-02), so every fact belongs to one file.

### 6.1 Two passes

**Pass 1, sort the pages.** Gemini gets the PDF at low resolution and labels each page: area statement, area calculation drawing, unit schedule, floor plan, site plan, affection plan, location map, client TG table, brief text, letter or email, not relevant. This keeps cost down and tells pass 2 what to look for.

**Pass 2, extract.** Send relevant pages in groups of up to about 20, with the question set for that page type. Keep a table that runs over several pages in one group. Use high image resolution for drawings and scans.

### 6.2 What to read from each kind of page

| Page type | Read | Rules |
|---|---|---|
| Affection plan | Plot number, community, emirate, plot area, permissible GFA, FAR | Best source for location. Client address and letterhead never decide the emirate |
| Area statement or schedule | GFA, BUA, parking area per use | Keep GFA, BUA, net area, planning GFA and GLA as **different** measures |
| Dubai area calculation (A to E) | Each letter separately | Trip GFA = A + B + C + D. E is parking and is left out. Planning GFA (A + D) is too low: use only if nothing else exists, and flag |
| Unit schedule | Units and bedrooms by type, rooms, keys | Maid, guest and driver rooms are not bedrooms |
| Floor plan | Printed areas, units per type **on that floor**, which floors it covers | Code multiplies by the number of floors, not the AI. Counted figures are rung 3 and always flagged |
| Site plan or master plan | Plot IDs, buildings, internal roads between plots | Signals for TIS or master plan. Parking aisles and driveways are not internal roads |
| Location map | Printed names only: island, community, sector, road | Never guess a place from its shape |
| Client TG table | Client's class, quantity and trips | Starting point only, always re-checked |
| Letter, email, brief | Use, GFA, staff, opening to the public, tenant, phase, options | "Not to exceed 5%" is a limit, not a quantity |

**Never measure an area from a drawing** by scale or dimension, and never add up room areas to get GFA. Only printed figures count.

FRD 1.1 says drawing-only figures are given by the engineer with Fix (FR-QR-04). The product owner has since asked for diagrams to be read, and the rule book allows floor-plan counts. So we read PDF drawings, flag every count, and let the engineer correct it. Drawings in other file types are not accepted (section 3.1).

### 6.3 What a fact looks like

```json
{
  "fact_id": "f-0183",
  "document_id": "d-03",
  "where": { "page": 4, "sheet": null, "cell": null, "section": "Area Statement", "box": [412, 96, 431, 618] },
  "quote": "Retail (Ground Floor) 600 sqm",
  "use_wording": "Retail (Ground Floor)",
  "place": { "plot": "0000000", "building": "Tower A", "level": "GF" },
  "measure": "gfa",
  "value": 600,
  "unit": "sqm",
  "covers": "one_use",
  "state": "proposed",
  "phase": null,
  "option": null,
  "attributes": { "street_access": true, "residents_only": false }
}
```

Two fields matter most for avoiding duplicates:

- **`covers`**: `one_use`, `total_of_several`, `per_floor`, `per_unit`, `maximum_allowed`. A total is never added to its parts.
- **`state`**: `existing`, `proposed`, `approved`, `permissible`.

A fact may have no number. "Shops open to the street" has no area, but it helps decide the class.

### 6.4 Check every fact in code

1. Validate the JSON with Pydantic. Gemini ignores some schema limits, such as text length, so the schema alone is not enough.
2. Find the quote in the page text, or in the OCR text for a scan. Allow small differences in letters and spacing, but not in digits. If the same place is found and only the number differs, flag `ocr_mismatch` and show the engineer both readings. If the quote is not found at all, the fact is flagged `not_traceable`, and cannot be approved until resolved.
3. Check that the number in `value` appears in the quote.
4. Convert units in code: sq ft ÷ 10.764 = sqm. Store both the original and the converted value.
5. If the JSON is invalid, retry once with the error message. Then mark the pages for manual entry.

### 6.5 Confidence score

The score runs from 0 to 100 and has four parts (FR-EX-06): `ocr`, `model`, `grounding` (quote found) and `agreement` (other documents say the same).

- **[Proposed]** start weights: grounding 40%, agreement 20%, ocr 20%, model 20%. Tune on the 50 RFPs. The model's opinion of itself is weak evidence, so keep its weight low.
- Caps: a derived value takes its lowest input; a disputed value is capped at 55; an assumed value is capped at 30.
- Bands come from Settings. Defaults: High from 85, Medium from 60, Low below 60.

---

## 7. Stage D: merge facts into one line per land use

This is the most important stage. One land use often appears in a brief, an area table, a drawing and an email. It must become **one line with several sources**, not four lines.

**Output:** `land_use_line` rows, each field with its chosen value and all its sources.
**FRD:** FR-EX-03, FR-EX-04, E7.

```mermaid
flowchart LR
    F[All facts] --> S1[1. Remove copies<br/>and old revisions]
    S1 --> S2[2. Group facts<br/>about the same use]
    S2 --> S3[3. Separate totals<br/>from parts]
    S3 --> S4[4. Pick one value<br/>per field]
    S4 --> S5[5. Check nothing<br/>was lost or doubled]
    S5 --> L[One line per use]
```

### 7.1 Step 1: remove copies and old revisions

- Same file hash: already read once (stage A).
- Same page inside two files (for example a brief repeated in an appendix): keep one, list the other as an extra source.
- Same drawing number with several revisions: use the latest by revision or date. Mark older facts `superseded`. If the order is unclear, keep both and treat any difference as a conflict.

### 7.2 Step 2: group facts about the same use

Build a key for every fact:

```
development | plot | building | phase | option | existing or proposed | use
```

`use` is the normalised wording, so "G/F shops", "Retail (Ground Floor)" and "podium retail" can meet.

| Case | Result |
|---|---|
| Keys are the same | Same line |
| Only a missing part differs (one file does not name the building) and only one line fits | Same line |
| Different plot, phase, option or existing/proposed | **Different lines**, even with the same class |
| Two named tenants or towers with their own areas | Different lines |
| Unclear | Ask Gemini with both quotes: `same`, `part_of`, `different` or `unsure`. The answer must give a reason |
| Gemini says `unsure` | Same measure and same value: one line. Otherwise: two lines. **Always flag**, and show the trips both ways |

**Do not group by class code.** Two different uses can share one class. A staff gym and a public club can share a word but not a treatment.

### 7.3 Step 3: separate totals from parts

1. A fact with `covers = total_of_several` never becomes a line by itself when its parts are known.
2. If the total and some uses are given, the main use gets the remainder. Example from the rule book: 512,362 sq ft total minus 2,185 sq ft retail = 510,177 sq ft residential.
3. If all parts are given, check that they add up to the total. A gap above the tolerance is flagged.
4. `per_floor` and `per_unit` values are multiplied in code and stored as derived, with their inputs.

### 7.4 Step 4: pick one value per field

Each field of the line is resolved on its own. The wording may come from the brief, the GFA from the Excel file, the street access from the drawing. That is how several documents complete one land use.

Order of strength:

1. Engineer's correction on this RFP
2. Value stated by the client
3. Value derived from stated values
4. Assumed value (Plan B)

Active taught rules can say which source to prefer within levels 2 to 4. They never beat an engineer's correction.

**When two documents state the same field:**

- **Same value within tolerance:** agreed. Keep one, list both sources, raise the agreement score. **[Proposed]** tolerance: 0.5% or 1 sqm, whichever is larger. Counts (units, beds) must match exactly.
- **Different values:** conflict. Flag `cross_doc_conflict`, cap the score, show both sources. **The run does not stop.** Calculate with the first source in the rule book's search order (Step 4: area statement, then area calculation drawing, then approved TIS, then client email) and show the trips with the other value too. The engineer picks one.
- **One document clearly replaces the other** ("this supersedes our letter of…"): use the newer, mark the other `superseded`, still flag it.

Compare only the same measure. GFA against BUA is not a conflict. It is two facts.

### 7.5 Step 5: nothing lost, nothing doubled

Every fact must end with exactly one outcome:

| Outcome | Meaning |
|---|---|
| `used` | Its value is on a line |
| `supports` | Same value from another source |
| `conflict` | Different value, waiting for the engineer |
| `superseded` | Older revision |
| `total_or_part` | Used only for a check or a remainder |
| `excluded` | Residents-only amenity, or a phase not being studied |
| `rejected` | Failed the checks in section 6.4 |
| `context` | No quantity, helps with class, location or structure |

Automatic checks before stage E:

- Number of facts in = number of facts with an outcome.
- No fact is `used` on two lines.
- Two lines with the same class, plot and quantity raise a "possible duplicate" flag.
- The sum of line GFA is not more than the stated total GFA.

### 7.6 Engineer's override

A correction belongs to the **line**, not to a document. The engineer changes it once, whatever number of files mention it. The platform:

1. Adds a new value with the engineer, the reason and the time. Old values and sources are kept.
2. Recalculates from the step that owns the value (section 10.3).
3. Keeps that value on top of everything the documents say.

The engineer can also **merge two lines**, **split a line** and **exclude a line**. The current screens have only include and exclude, so merge and split need a design (Q7).

### 7.7 Late document or re-run

- A document added after a calculation is read and the calculation re-runs automatically (section 4).
- Match new facts to the existing lines with the same key. Do not create lines from zero.
- A new fact that agrees becomes an extra source. One that disagrees becomes a conflict.
- **A late document never overwrites an engineer's correction.** It raises a flag: "New document says 700. Your value is 650."
- Reopen only the flags on lines that changed.

---

## 8. Stage E: apply the rule book

Code runs these in order. Taught rules are applied inside each step.

### 8.1 Step 1: manual and rate variant

| Plot is in | Manual | Rates |
|---|---|---|
| Dubai, Sharjah | Dubai (RTA) | No variants |
| Abu Dhabi | Abu Dhabi (ITC) | By zone, see below |
| Ras Al Khaimah, including Al Marjan Island and Al Hamra | Abu Dhabi (ITC) | Always Al Ain non-CBD, with Ras Al Khaimah levels |
| Ajman, Umm Al Quwain, Fujairah | None | **Blocking flag** `no_default_manual`. No trips or level for that development (section 8.4) |

If no emirate is found at all, a blocking flag "Emirate of the plot not found" is raised, and there are no trips for that development until it is resolved (BQ16).

**Abu Dhabi zone [Decided: rule book and TG sheet]**

| Location | Zone |
|---|---|
| Abu Dhabi Island, Al Reem, Al Maryah, Saadiyat, Yas | Abu Dhabi City CBD |
| Mainland: Bani Yas, Khalifa City, Ramhan and similar | Abu Dhabi City non-CBD |
| Al Ain | Al Ain CBD or non-CBD. The TG sheet has rates for both, but no document lists which areas are CBD: **[Open]** Q1. It matters only for classes 114, 115, 123, 235, 311, 312, 313, 321 and 322. Every other class has one rate for all of Al Ain |
| Elsewhere in the emirate, such as Al Dhafra | "Others" in the TG sheet: **[Open]** Q2 |

**Do not choose the rate row by its suffix letter.** The letters mean different things in different classes: `115-B` is Abu Dhabi non-CBD, but `113-B` is Al Ain City. Load each row's zones from its class name into `coefficient.applies_to_zones` (DB design v2 has this mapping) and look up by class plus zone. Some classes, such as 121, have one row for all zones.

### 8.2 Step 2: TIS or master plan, and how many sheets

| Found | Result |
|---|---|
| One plot, only driveways and parking | Regular TIS, one sheet |
| Internal roads between plots or buildings | Master plan, one sheet with all plots summed |
| Separate plots that are not one master plan | One sheet and one level **per plot** |
| Existing plus new on one plot | One TIS, existing from the last approved TIS plus the new part |
| Several phases | Only the phase in the RFP counts |

Order of work: filter the phase, add existing, then sum plots. Internal capture is never applied. Mixed signals and adjoining plots are flagged.

### 8.3 Step 3: match each line to a class

First match wins:

1. Engineer's correction on this RFP
2. Active taught rule
3. Dictionary (Admin)
4. Fixed special cases in code: hotel by star or services, industry by GFA, mall thresholds, villa plot size, office tenancy, retail access, restaurants in Abu Dhabi
5. **Gemini** picks from a shortlist. Code sends the wording, the facts, and the 5 to 10 closest classes **with their descriptions from the TG sheet "Details" tab**. Gemini returns a code from that list and a reason. A code outside the list is rejected.
6. No class fits: nearest class, flagged

Residents-only gyms, pools and lobbies are excluded but stay visible on the sheet. Every judgement call raises one flag that names both classes.

### 8.4 Steps 4 and 5: quantity and Plan B

1. Take the unit for the matched class and zone from the rate table. The same use can need GFA in Dubai and units in Abu Dhabi.
2. Look for that measure on the line.
3. If missing, go down the rule book's GFA or units ladder. Store the rung used and the inputs.
4. An assumed value is flagged and added to the clarification email draft.

Plan B ratios (for example 50/40/10 apartment mix, 10 sqm per student) come from Settings, not code.

**Missing information never stops the run** (FRD 1.1 FR-QR-03, AC-QR-03). Each gap raises one blocking `missing_input` flag with its reason, and the run completes:

| Gap | Reason |
|---|---|
| No GFA or units at all | `no_gfa_or_units` |
| BUA given with no parking area shown | `bua_without_parking` |
| Marina with no berth count | `marina_without_berths` |
| Dubai hotel given only as rooms or keys | `dubai_hotel_rooms_only` |
| Any other value that cannot be found or derived | `missing_value` |

- The affected use is left out of the totals. The totals and the level are calculated from the remaining lines and marked **provisional**, with the left-out lines listed. When no `missing_input` flag is open, the result is no longer provisional.
- The engineer gives the value with **Fix** (an engineer entry, or a professional figure with a reason), or pastes the client's reply (section 14.4). The RFP recalculates from the owning step and the flag closes as Fixed.
- **Keep** is not offered on a missing information flag, because there is no assumed value to keep.
- Each missing value is named in the clarification email draft. The platform never sends email.

**Emirate with no default manual** (Ajman, Umm Al Quwain, Fujairah; FR-JD-05) is the one exception. It is a blocking flag, and there are **no trips or level for that development** until the engineer corrects the emirate with Fix, onboards the emirate in Admin (section 16.3), or closes the RFP as not quotable. "Emirate of the plot not found" works the same way.

Plan B assumptions still fill the value and raise `plan_b_assumption`, resolved with Keep or Fix.

### 8.5 If the client sends their own TG table

Use it as a starting point only. Match every client line to ours and show the result: same, changed, or added by us. Our class and number are always worked out again from the documents and our rates.

---

## 9. Stage F: calculate trips and level

Pure Python with `Decimal`. No AI. Same input, same result.

```
base   = quantity × conversion factor
trips  = base × rate             for AM, LT, PM and PHG
in     = trips × in share
out    = trips × out share
total  = round up (sum of all lines)      per period
governing = highest of AM, LT, PM         weekday only
```

- Keep decimals on each line. Round up only the period totals.
- Round to 6 decimals before rounding up, so a tiny computer error does not add a trip.
- If the RFP has several options, calculate each and use the highest, unless the client has chosen one.
- Save the rate-table version with every calculation.
- Lines left out for missing information are not in the totals, and the result is marked provisional (section 8.4).

**Study level.** A figure exactly on a limit goes to the **upper** level (FR-LV-01).

| Manual | Levels |
|---|---|
| Dubai, Sharjah | Under 150 circulation plan · 150 to 499 Level 1 · 500 to 1,499 Level 2 · 1,500 and over Level 3 |
| Abu Dhabi | Under 100 circulation plan · 100 to 2,499 TIS · 2,500 and over TMP |
| Ras Al Khaimah | Under 150 ACS 1 · 150 to 499 ACS 2 · 500 to 1,499 TIS 1 · 1,500 to 4,999 TIS 2 · 5,000 and over TMP |

The Abu Dhabi TG sheet prints different level names (Level 1, 2, 3). Use the table above, and fix the text in the output template.

**Weekend and parking.** Calculate and store both, using the rates in the TG sheets. Weekend trips never set the level. Parking stays off the TG sheet until TrafQuest decides (Q14).

**Near a limit (10% by default):** flag it. Name the input that would move the level, how much it must change, and whether that input is firm (stated) or soft (assumed, maximum, BUA, FAR). The level stays as calculated. Only the engineer can change it, with a reason.

---

## 10. Stage G: flags, review and approval

### 10.1 Flags

| Flag | Raised when |
|---|---|
| `cross_doc_conflict` | Documents disagree |
| `possible_duplicate` | Two lines may be the same use, or a merge was unsure |
| `not_traceable` | Quote or cell not found |
| `ocr_mismatch` | On a scan, Gemini and OCR read a different number |
| `low_confidence` | Score in the Low band |
| `plan_b_assumption` | GFA rung 4 or lower, units rung 3 or lower |
| `judgement_class` | Class is a judgement call |
| `nearest_class` | No class exists in the manual |
| `borderline` | Governing figure is near a limit |
| `location_exception`, `zone_unclear` | Exception used, or zone not certain |
| `structure_unclear`, `adjoining_plots` | TIS or master plan not certain |
| `missing_input` | Information cannot be found or derived. The use is left out of the provisional totals (section 8.4) |
| `no_default_manual` | The emirate has no default manual, or no emirate was found. No trips for that development (section 8.4) |
| `skipped_document`, `corrupted_document` | A document was skipped (type not accepted, password protected) or could not be opened (section 4) |
| `low_confidence_page` | A page is below the page confidence threshold |

One problem gives one flag. If a value has a conflict **and** a low score, add the second reason to the first flag. Each flag shows its effect in trips where possible, so the engineer can deal with the big ones first.

### 10.2 What the engineer sees and does

The flags page (S06) opens by itself when processing ends. It shows the result and the flags. There are no review sections and nothing to confirm except the flags. What the engineer can change:

| Part of the result | Can change |
|---|---|
| Emirate, manual, rate variant | Yes, with a reason |
| TIS or master plan, grouping | Yes, with a reason |
| Existing development and phases | No |
| Client's TG table compared with ours | No |
| Class per land use | Yes |
| Quantities and sources | Yes, with a note |
| Options in the RFP | No |
| Trips and study level | Level only, with a reason |

Skipped and corrupted files are flags too (section 10.1). If two people edit the same RFP, the second save is refused and the newer version is loaded.

For each line: land use, class, quantity, trips, source, and what set it. For each flag the engineer can:

- **Source**: open the page, sheet or drawing at the right place
- **Fix**: opens the chat with the flag context (RFP, development, value, source) and `/correct` prefilled. Confirming closes the flag as Fixed, and the totals and level recalculate (FR-CL-02, FR-CL-03, S06.4, S06.5). Picking one of two conflicting values is also a Fix
- **Keep**: accept the value as it is, recorded with the user. Not offered on a `missing_input` flag
- **Teach a rule**: this RFP and future ones (section 12)

Proceed to output stays locked until **every** flag is resolved with Fix or Keep. The server checks again, and a refusal names the failing item. There is no separate confirmation of the governing figure (FRD 1.1 E10).

### 10.3 What runs again after a change

| Change | Recalculate from |
|---|---|
| Emirate, manual, rate variant | Step 1 |
| TIS or master plan, grouping | Step 2 |
| Merge, split or exclude a line | Stage D checks, then Step 3 |
| Class | Step 4, because the unit may change |
| Quantity | Step 6 |
| Emirate onboarded in Admin | Step 1, for the RFPs flagged `no_default_manual` for it |

After a change, the affected flags reopen and the RFP recalculates from the owning step (FR-CL-04). Nothing is read by the AI again unless a document was added.

### 10.4 After the review

The engineer proceeds to the TG sheet, cover email, proposal and approval. See section 15.

### 10.5 Tracing a number back to its source

Every number on the TG sheet must lead back to the place it came from (NFR-04). The chain is:

```
Trips on the TG sheet
  → calculation line        quantity × factor × rate, and the rates version
    → land-use line         class and quantity, and what set each of them
      → all its facts       used, supporting, in conflict or superseded
        → exact place       file + page + highlight, or file + sheet + cell
```

| The value is | The source panel shows |
|---|---|
| Read from a PDF or DOCX | The page, with the quote highlighted |
| Read from Excel | File, sheet and cell |
| Read from a ZIP | The same, plus the folder path |
| Found in several files | Every source, with the one in use marked |
| In conflict | Both values side by side, with "Use this value" |
| Derived | The formula and each input, and each input opens its own source |
| Assumed | "No source", the Plan B rung and the reason |
| Set by a rule | Rule ID and version, with a link to its history |
| Changed by an engineer | Who, when, why, and the value before |

**The engineer can search in three places:**

- **Workspace:** find an RFP by reference or development name (frontend session S02a).
- **Chat:** ask about the documents or the results. Each answer links to its source (section 11).
- **`/source`:** pick a value and open its source directly.

The audit log export contains the same chain for every value (section 15.6).

---

## 11. Chat and RAG

Plain chat **answers only**. Data changes only through a command.

### 11.1 Two ways to find an answer

| Question | Where the answer comes from |
|---|---|
| "Why is AM 486?" "Which class is retail?" | **Database**, through read-only functions that Gemini can call: `get_lines`, `get_calculation`, `get_sources`, `get_flags`, `get_rate`, `get_rules` |
| "What does the brief say about parking?" "What does the rule book say about serviced apartments?" | **RAG**: search the text, then answer with sources |

**Never answer a number question from RAG.** Search can return an old or rejected figure. Numbers come from the current calculation.

### 11.2 RAG setup [Proposed]

- **Content:** this RFP's documents, the rule book, class descriptions from the TG sheets, and active rules.
- **Pieces:** one table, or one section of about 300 to 800 tokens. Never cut a table in half. Each piece keeps its document, page or sheet.
- **Search:** meaning (`pgvector`) plus exact words (PostgreSQL full text), because class codes and plot numbers need exact matching. Take the best 8.
- **Filter by `rfp_id` first.** Chat about one client's RFP must never show another client's text.
- **Answer:** always with sources. If nothing is found, say so.

### 11.3 Commands

| Command | What it does |
|---|---|
| `/correct` | Changes one value on this RFP. A note is required |
| `/teach` | Creates a rule for future RFPs. `/learn` does the same thing: accept it as a second name **[Proposed]**, since the FRD and screens use `/teach` |
| `/source` | Opens the source of a value |
| `/help` | Lists the commands |

`/correct` and `/source` appear only inside an RFP.

### 11.4 When the platform asks the engineer

If something is unclear (grouping, two figures, a class), the platform **does not stop**. It uses the rule-book default, raises a flag and posts one question in the RFP's chat.

- The answer is saved, so the same question is not asked again on this RFP.
- A plain answer does not change a value. The chat offers `/correct` or `/teach`, already filled in.
- Grouping is changed only on the review screen, so there is a clear record.
- If the answer is unclear, ask one narrower question and keep the default.

The FRD is not consistent here: FR-AC-03 says an answer updates the result, FR-AC-04 says a plain answer changes nothing. Follow FR-AC-04: the change happens when the engineer confirms the suggested command **[Proposed]**.

### 11.5 Where the chat appears

- On every screen except Login. It names the RFP and screen, or the Admin page, in view.
- One thread per RFP, plus one general thread per user, with an unread count.
- Replies are plain text. Buttons and links come from the server as separate data, not from the AI's text.

---

## 12. Learning without training

The model itself does not change. What changes is the information the platform gives it and the rules our code applies.

| Way to learn | Changed by | Used how |
|---|---|---|
| **Taught rule** | Engineer, `/teach` | Rules store, versioned, from the next RFP |
| **Dictionary** | Engineer, Admin | Wording to class, checked in code |
| **Settings** | Engineer, Admin | Plan B ratios, review band, confidence bands |
| **Prompts** | Developers only | Stored with a version, released only after the test set passes |

**The platform must not rewrite its own prompts from chat.** One careless sentence could change every future RFP, and nobody could trace or undo it. A rule has an author, a version, a scope and an undo.

### 12.1 From a sentence to a rule

1. Engineer types: `/learn showroom on a main road is 116 in Dubai`.
2. Code reads the active rules and open conflicts for the same step and scope.
3. Gemini drafts a structured rule. The engineer checks it in the rule builder.

```json
{
  "stage": "step_3",
  "type": "wording_to_class",
  "when": { "wording_any": ["showroom"], "attributes": { "street_access": true } },
  "then": { "class_code": "116" },
  "scope": { "manual": "dubai_rta" }
}
```

4. Code checks it:
   - Breaks a fixed rule (internal capture, PHG governing, changing a rate): **refused** with the reason.
   - Clashes with an active rule: saved as `conflict_open`. The old rule stays in use until someone decides in Admin, Rules.
   - Otherwise: the engineer confirms, and it is active from the next RFP.
5. The current RFP changes only if "Also correct this RFP now" is ticked.

### 12.2 How a rule is used

- **Exact rules** (wording to class, location to emirate, preferred source) run **in code**. Gemini cannot ignore them.
- **Softer rules** ("in this client's files, 'saleable area' means net area") are added to the extraction prompt, only for the matching step and scope.
- Every value set by a rule stores the rule ID and version.

### 12.3 Corrections

A `/correct` stays on its own RFP. It does **not** quietly change later RFPs. When the same correction is made three times, the chat suggests turning it into a rule **[Proposed]**.

Keep all corrections. They are the test data for better prompts, and the training data if fine-tuning comes back later.

---

## 13. Sign-in and sessions

**FRD:** E1, A3 · **Screens:** S01, F05 · **Tables:** `app_user`, `auth_session`, `sign_in_attempt`, `audit_entry`

There are **no roles**. Every signed-in user sees the workspace and Admin. The platform sends no email, so there is no sign-up page, invite or reset link.

```mermaid
flowchart TD
    L[Email and password] --> T{Too many<br/>failed tries?}
    T -->|yes| W[Wait message]
    T -->|no| C{Password correct and<br/>account active?}
    C -->|no| X[One message for every case:<br/>Invalid email or password]
    C -->|yes| S[Create session, set cookie]
    S --> H[RFP workspace]
    H --> R{Each request:<br/>session still valid?}
    R -->|yes| H
    R -->|no| L
```

### 13.1 Sign in

1. The server checks the number of recent failed tries for this account and IP address.
2. It finds the account by email, ignoring upper and lower case, and checks the password hash (argon2id).
3. Wrong password, unknown email, deactivated and deleted accounts all get the **same message**. The real reason goes only to `sign_in_attempt`.
4. On success it creates a random token, stores **only its hash** in `auth_session`, and sends the token in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie. The browser code never sees it.
5. The user goes to the page they first asked for, if it is inside the app. Otherwise to the RFP workspace.

Check the password even when the email is unknown, against a dummy hash. Otherwise the faster answer shows which emails exist. Block changes sent from other sites (CSRF) by checking the request origin or a token **[Proposed]**.

### 13.2 When a session ends

| Event | Result |
|---|---|
| Sign out | That session ends |
| No activity for the set time | Sign in again |
| Browser closed, "Keep me signed in" **not** ticked | Sign in again |
| "Keep me signed in" ticked | Stays signed in after a browser restart, up to the set limit |
| Password changed | Every session of that account ends on its next request |
| Account deactivated or deleted | Every session ends on its next request |

Time limits are settings. **[Open]** Q11 has the start values.

### 13.3 Forgot password

The login page says: ask a colleague to set a new password in Admin, Settings, Users. Nothing is emailed. The design screens S01.2 to S01.4 show an emailed reset link. **Do not build them**, because the FRD rules it out.

### 13.4 The first account

With no sign-up page, someone must create the first account. A command run once at installation does this **[Proposed]**. It refuses to run if an active account exists.

### 13.5 Who did what

Every write stores the signed-in user (FR-AL-05). Take the user from the session, never from the request body. Passwords and tokens never appear in logs or API answers.

---

## 14. Workspace, status and emails

**FRD:** FRD 1.1 E2, E12 · **Screens:** S02, S03, S04, S05, S06, C04 · **Tables:** `rfp`, `development`, `source_document`, `review_item`, `email_draft`, `audit_entry`

### 14.1 RFP status

```mermaid
stateDiagram-v2
    [*] --> Uploaded: files uploaded
    Uploaded --> Processing: Calculate trips
    Processing --> ProcessingFailed
    ProcessingFailed --> Processing: retry
    Processing --> FlagsToReview: calculated
    FlagsToReview --> Processing: document added
    FlagsToReview --> GenerateProposal: Proceed to output
    GenerateProposal --> ApprovalRequired: proposal generated
    ApprovalRequired --> Approved: approve
    GenerateProposal --> FlagsToReview: reopen
    ApprovalRequired --> FlagsToReview: reopen
    Approved --> FlagsToReview: reopen
    FlagsToReview --> Closed: not quotable
    Closed --> [*]
```

`rfp.status` has exactly eight values, the FRD 1.1 statuses (FR-WS-01):

| Value | Shown as |
|---|---|
| `uploaded` | Uploaded |
| `processing` | Processing |
| `processing_failed` | Processing failed |
| `flags_to_review` | Flags to review |
| `generate_proposal` | Flags cleared: generate proposal |
| `approval_required` | Proposal generated: approval required |
| `approved` | Proposal approved |
| `closed` | Closed |

- Only the server changes the status. Each change is written to the audit log.
- `processing` always ends at `flags_to_review`, even with no open flag. Proceed is then unlocked.
- Missing information has no status of its own. An RFP with an open missing information flag is `flags_to_review`.
- Close as not quotable is allowed from any status except `closed`, including `uploaded`, with a reason. The diagram shows one arrow only.
- There is no Generating status and no Generation failed status. While the TG sheet, cover email and proposal are made, the RFP stays `generate_proposal`. Progress, or a failure with Retry, shows on the Output screen (section 15.1).
- The API returns `status` only. There is no separate stage field. `GET /rfps` filters with `?status=`.

### 14.2 The list

- One row per RFP, **grouped by development**: emirate, status, governing trips, level and open flags.
- Filter by status. Search by reference or development name.
- Each row has one main action that fits its status, for example Review flags or Retry processing.

### 14.3 Ways to add work

| Action | What happens |
|---|---|
| **New RFP** | Choose files and a development, existing or new. Status becomes `uploaded`. Processing starts when the engineer selects Calculate trips (section 4) |
| **Late document** | Added on the development page. Same RFP. Before any calculation it waits for Calculate trips. After a calculation it is read and the calculation re-runs automatically (sections 4 and 7.7) |
| **Revised or resubmitted client pack** | A **new RFP under the same development**, opened as a revision. It carries forward the prior TIS and is marked against the original (AC-WS-05) |
| **Revision, earlier TIS on the platform** | Pick the earlier study. Its approved figures are carried forward, with that study as their source |
| **Revision, earlier TIS not on the platform** | Upload the earlier TIS as a document. Its figures are read like any other |
| **Re-quote a closed RFP** | Starts a new linked RFP from the closed record |

For existing plus new on one plot, the existing part comes from the last **approved** TIS. If it is missing, ask for it.

**Same RFP or a new one?** A development is a label that can hold several RFPs over time (phases, resubmissions). Reopening our own review keeps the same RFP and adds a revision (R1, R2). A revised or resubmitted pack from the client is a new RFP under the same development (FRD 1.1 E2).

### 14.4 Missing information and no reply

Missing information is a flag on the flags page, not a status or a screen (section 8.4). A flag left open keeps the RFP at `flags_to_review`. For a missing value or an assumption, the engineer can:

| The engineer can | Result |
|---|---|
| Copy the clarification email and send it from their own mail program | Status stays `flags_to_review` |
| Paste the client's reply, with or without a file | Saved as a source document. Values are matched to the open flags, the flags close with the reply as the source, and the RFP recalculates from the owning step |
| **Fix** with an engineer entry or a professional figure | A professional figure needs a reason and is recorded as one. No fee-basis clause |
| **Keep** the assumption (Plan B only, not a missing value) | Reason required. The fee-basis clause goes into the proposal automatically |
| Close as not quotable, from the development page | Reason required. Status `closed`, read-only record |

These are the no-reply actions (FR-AM-06, FR-AM-07). There is no "keep waiting" and no reminder.

When the **emirate has no manual**, the choices are: correct the emirate with Fix, onboard the emirate in Admin (section 16.3; the flagged RFPs then recalculate automatically), or close as not quotable.

### 14.5 Email drafts

| Email | Made when | Shown on |
|---|---|---|
| Clarification | The run left a value missing or used an assumption the client should confirm. One draft per RFP revision | Flags page |
| Cover email | The engineer proceeds to output | Output |

- Drafts come from the templates in Admin. Each missing or assumed value is named, with the assumed value and why. There is no separate needs-input email.
- The engineer can edit, then **Copy email**. There is no Send button.
- If the assumptions change after an edit, keep the edit, show "out of date" and offer **Redraft**. Never overwrite the engineer's text.
- If the client does not answer, the engineer chooses Keep, Fix or Close as not quotable (section 14.4).

---

## 15. Output: TG sheet, proposal, approval and export

**FRD:** FRD 1.1 E14 · **Screens:** S08 · **Tables:** `rfp_snapshot`, `generated_output`, `proposal`, `proposal_edit`, `output_approval`, `export_job`

```mermaid
flowchart LR
    P[Proceed] --> G{Server gate}
    G -->|fails| R[Back to flags,<br/>failing item named]
    G -->|passes| S[Freeze snapshot]
    S --> T[TG sheet and<br/>cover email]
    T --> Q[Pick template,<br/>generate proposal]
    Q --> E[Edit wording<br/>with AI]
    E --> F[Enter fee<br/>and study fields]
    F --> A[Approve]
    A --> D[Proposal approved,<br/>downloads open]
```

### 15.1 Proceed and snapshot

1. The server checks again: every flag resolved with Fix or Keep. A refusal names the failing item and nothing is generated.
2. It freezes a snapshot: lines, sources, rates version, rules used, totals and level. A snapshot never changes. Status becomes `generate_proposal`.
3. Proceed returns 202 and the engineer lands on Output (S08). There is no separate Generating screen. The TG sheet and cover email are made in the background, with their progress on the Output screen.
4. A failed generation (TG sheet, cover email or proposal) retries up to 3 times, then shows the error with Retry on the Output screen. The snapshot is kept and no partial file can be downloaded. The RFP stays `generate_proposal`: the failure is part of the output's generation progress, not a status.

### 15.2 TG sheet

- Filled from TrafQuest's Excel template. One sheet per TG sheet decided in section 8.2.
- Add a second sheet, **"Basis and sources"**, with one row per line: quantity, stated, derived or assumed, file, page or cell, and assumptions **[Proposed]**.
- The template has VLOOKUP formulas. Write the values from our own calculation, so the file always matches the snapshot. A test compares our result with the workbook's formulas.

### 15.3 Proposal

1. The engineer picks a template. Until then, Generate is locked.
2. The proposal is built from the template and the snapshot: scope by level, master-plan parts where needed, and one section per plot. A progress bar shows the steps. Cancel stops generation and saves nothing (AC-OP-04). A generated proposal sets the status to `approval_required`.
3. Every placeholder must match a known field. An unknown one is flagged and left empty, never guessed.
4. The fee-basis clause is added automatically when an assumption is not confirmed.
5. **Edit with AI:** the engineer asks for a change in plain words. Gemini rewrites that section, the change is highlighted, and Undo is offered.

**Protecting the numbers.** Trips, quantities, rates and the level stay as locked fields, and Gemini sees placeholders instead of values. After each edit, code checks that every placeholder is still there and no new number was added. If not, the edit is refused **[Proposed]**.

### 15.4 Approve

- The engineer fills in the study fields and the **fee**. The platform never calculates a fee.
- Approve is locked until the proposal is generated (AC-OP-07). Approval is refused while a required field is missing, if the outputs are out of date, or if someone else changed the RFP. In the last case the newer version is shown.
- After approval the status is `approved` and the three files can be downloaded. The engineer sends them to the client.

### 15.5 Changes after output

| What happens | Result |
|---|---|
| Engineer reopens the review | Status back to `flags_to_review`. Next revision (R1). Old snapshot and files stay, marked out of date |
| Rates are published and the RFP is **not** approved | Outputs marked out of date, recalculation offered |
| Rates are published and the RFP **is** approved | Nothing changes. It keeps its rates version |

### 15.6 Audit log export

- From the workspace (one RFP, or several as one ZIP) and from the Output screen. Both use the same code and give identical files.
- Each file says **frozen snapshot** (after approval) or **working copy** (before).
- Contents: every value with its source, what set it (document, rule, dictionary, assumption or engineer), who changed it, when and why.
- Not available while `processing` or `processing_failed` (FR-WS-06). Each export records who made it.

---

## 16. Admin

**FRD:** A1, A2, A3 · **Screens:** S09 to S17 · Open to every signed-in user

| Area | What it controls | Used in |
|---|---|---|
| Rates | Trip and parking rates per class | Sections 8.4 and 9 |
| Onboard an emirate | Adds a manual for a new emirate | Section 8.1 |
| Location exceptions and CBD list | Places that follow a different emirate or zone, and the CBD sectors | Section 8.1 |
| Dictionary | Client wording to class | Section 8.3 |
| Templates | TG sheet, proposal and emails | Sections 14.5 and 15 |
| Rules and history | Rules taught in chat | Section 12 |
| Settings | Review band, Plan B ratios, confidence bands | Sections 6.5, 8.4 and 9 |
| Users | Accounts and passwords | Section 13 |

Three rules apply to all of them:

- **Nothing is overwritten.** Each save makes a new version, with the user and time. An RFP keeps the versions it used.
- **Two people can edit at once.** Each save sends the version it started from. If it is old, the save is refused and the newer version is shown.
- **Clash with a taught rule:** the save is blocked and the rule is named, with a link to it.

### 16.1 Change a rate

```mermaid
flowchart LR
    E[Edit a class] --> D[(Draft)]
    N[Add a class] --> D
    I[Import workbook,<br/>accept or reject rows] --> D
    D --> V[Review: old and new values,<br/>RFPs affected]
    V -->|complete| P[Publish next version]
    V -->|rates missing| D
    P --> M[Open RFPs marked<br/>for recalculation]
```

1. Pick the manual, then the class in the tree: group, category, class. For the Abu Dhabi manual, a rate-variant selector lists the five variants: Abu Dhabi CBD, Abu Dhabi non-CBD, Al Ain CBD, Al Ain non-CBD (also used for Ras Al Khaimah) and Al Dhafra. It is not shown for the Dubai manual.
2. Edit the name, unit, parking rates, and weekday and weekend rates for AM, LT, PM and PHG. Enter the In share. **Out is calculated** as 1 minus In.
3. A different conversion factor needs a reason.
4. A new class needs a unique code. A code outside its category range gives a warning.
5. All edits stay in the draft. Publishing is blocked while a new class has empty rates or an In share is outside 0 to 1.

**Lock:** while any RFP is processing, rates cannot be edited, imported or published. The message is "Rate change is blocked till the current process is completed" (FR-AD-09). The server enforces this too, not only the screen. "Processing" means a running extraction, calculation or output job, not an RFP waiting for review. Otherwise rates could almost never be changed **[Proposed]**.

### 16.2 Import a revised workbook

The server reads the XLSX, compares it with the published rates and lists each difference. The user accepts or rejects each one. Accepted rows go to the draft, not live. The first load of both TG sheets uses the same reader.

### 16.3 Onboard an emirate

1. Pick an emirate that is not live and say whether its method matches an existing manual.
2. **Different method:** stop. It becomes a change request, because it needs code.
3. **Same method:** upload the workbook. Errors are listed by sheet, row and column, and nothing goes live.
4. If valid, go live with no code change. The RFPs flagged `no_default_manual` for this emirate recalculate automatically.

### 16.4 Location exceptions and dictionary

- **Location exceptions:** for example Al Marjan Island follows Ras Al Khaimah. A test box shows what a place resolves to. Adding one that overlaps another gives a warning. Every exception used on an RFP is flagged.
- **CBD list:** the final CBD sector list (Abu Dhabi manual, rule book Step 1 table, ITC Circular 2024-TIS-0078) is edited beside the location exceptions (S12, a required screen). A plot-number test shows the sector read and the CBD result: RT6-C32 reads sector RT6 and shows CBD; E34 02 reads sector E34 and shows non-CBD. An unreadable sector is reported as unreadable, never guessed. API: `GET` and `PUT /cbd-sectors`, `POST /cbd-sectors/test`.
- **Dictionary:** wording, class and manual. The same wording can map to different classes in different manuals.
- Both screens also list the taught rules that affect them, as read-only.

### 16.5 Templates

- Kinds: TG sheet, proposal, cover email, clarification email.
- Uploading makes a new version. The platform lists each placeholder as mapped or unknown.
- Old files stay available, because approved RFPs used them.

### 16.6 Rules and conflicts

Rules are **created** in chat (section 12) and **managed** here.

| Tab | Actions |
|---|---|
| Active | View history, edit (opens the rule builder), retire |
| Open conflicts | Keep existing, replace with new, narrow the new rule, change in chat, delete if never active |
| Retired | View history, restore |

- **Conflicts are decided only here.** Chat only reports the clash and links to it. The design shows buttons in the chat; the FRD overrides it.
- Until someone decides, the old rule stays in use. The result is posted back to the chat.
- Edit, retire and restore always make a new version. Restoring v1 of a rule at v3 makes v4, after the same checks as a new rule.
- A rule that was ever active is never deleted.
- **Rule history** shows every event, compares two versions, and lists the RFPs where each version was used.

### 16.7 Settings

| Setting | Check when saving | Effect |
|---|---|---|
| Review band (10% to start) | Allowed range | Open RFPs marked for recalculation |
| Plan B ratios | The mix must total exactly 100% | Open RFPs marked for recalculation |
| Confidence bands | Low below High | Labels change. Nothing is recalculated |
| Page (OCR) threshold | 0 to 100 | Files read from then on **[Proposed]** |
| Session and sign-in limits | Above zero | New sessions **[Proposed]** |

The last two are in the DB design but not on the settings screen, so design must add them.

**Deployment** is read-only: cloud or local, AI model and version, storage, and health checks for database, storage and AI. Never show keys.

### 16.8 Users

| Action | Rules |
|---|---|
| Create | Full name, unique email, password of at least 10 characters entered twice. Can sign in at once |
| Edit | Name, email or password. An empty password keeps the current one. This is also how a forgotten password is reset |
| Deactivate, reactivate | Takes effect on the next request |
| Delete | Asks for confirmation. The account is hidden, not erased, so old records keep the name |

The **last active account** cannot be deactivated or deleted. Check this inside the database transaction, so two people cannot remove the last two accounts at the same time.

---

## 17. Worked example

Invented RFP, real rates from the Dubai TG sheet. One plot in Dubai with three uses, described in four files.

| File | What it says |
|---|---|
| `Brief.pdf` p3 | "Mixed-use tower: apartments, offices and ground-floor shops facing the street." No areas |
| `Area_Statement.pdf` p4 (scan) | Residential 14,864 sqm · Offices 18,200 sqm · Retail 600 sqm |
| `Areas.xlsx`, `Areas!C5` | Residential 160,000 sq ft |
| `Client_email.pdf` p1 | "Retail is now about 650 sqm" |

**Merge**

| Line | Facts | Result |
|---|---|---|
| Residential | 14,864 sqm and 160,000 sq ft ÷ 10.764 = 14,864.36 sqm | Same within tolerance. **One line**, two sources |
| Offices | 18,200 sqm, no tenant named | One line, class 222 |
| Retail | "shops facing the street" + 600 sqm + 650 sqm | **One line**. The brief gives street access, so class 116. The area is a conflict: flag |

**Calculate with retail = 600 sqm** (area statement comes first in the search order)

| Line | Class | Quantity | AM | LT | PM |
|---|---|---|---|---|---|
| Residential | 701 | 14,864 | 74.320 | 74.320 | 89.184 |
| Offices | 222 | 18,200 | 377.832 | 349.440 | 321.048 |
| Retail | 116 | 600 | 32.988 | 31.140 | 41.130 |
| **Total, rounded up** | | | **486** | **455** | **452** |

- Governing = **AM 486**, so **Level 1**. A PM-only formula would have used 452.
- 486 is inside 450 to 550, so `borderline` is raised. About 270 sqm more retail, or 716 sqm more offices, reaches 500.
- With the client's 650 sqm, AM is 488. The level does not change, so the conflict is low impact.

**Why merging matters:** if the two retail figures became two lines, AM would be **521**, which is **Level 2**. The client would get the wrong study level because of one duplicate.

---

## 18. Errors, security, cost and quality

### 18.1 Errors

- Save the result of each stage. A retry starts at the failed stage, not at the beginning.
- Retry AI and OCR calls up to 3 times with growing waits. Limit how many run at once.
- One bad file does not stop the others.
- If processing fails completely, status is `processing_failed`, with a retry button.
- Process documents in parallel. Target: up to 50 pages in 10 minutes (NFR-01).

### 18.2 Security

- **Text inside a client's file is data, never an instruction.** A PDF may contain "ignore previous instructions". Keep document text separate from the prompt, give extraction calls no tools, and accept only valid JSON.
- Chat functions are read-only, and the server checks the RFP. The model does not choose which RFP it can read.
- No RFP text, passwords or keys in logs. Keys stay in a secret manager and belong to TrafQuest.
- Open uploaded Office files in a container without network access. Never run macros.
- Every API call except sign-in needs a valid session. Files are never public: downloads go through the server or a short-lived link, after the session check.

### 18.3 Cost

Estimate for a typical RFP: 5 to 6 files with 3 to 6 pages each, so **15 to 36 pages**, on `gemini-4-hydrogen` through the EU endpoint.

| Part | 15 pages | 36 pages |
|---|---|---|
| Reading, merging, class matching, emails and proposal (110,000 to 230,000 tokens in, 35,000 to 65,000 out) | $0.47 | $0.92 |
| OCR, if every page is scanned ($1.50 per 1,000 pages) | $0.02 | $0.05 |
| About 10 chat questions | $0.21 | $0.21 |
| **Total per RFP** | **$0.70** | **$1.18** |

**Plan for $2 per RFP**, to cover retries, late documents and large drawings. Token counts are assumptions. Measure them on the first real RFPs: record tokens and cost per call in `llm_call` (NFR-07).

- **Hosting is extra and monthly**, whatever the number of RFPs: roughly $150 to $250 for the database, app and worker. Confirm with the Google Cloud pricing calculator for the chosen region.
- **Testing costs more than daily use.** One full run of the 50 past RFPs is about $25 to $50, and it repeats whenever a prompt changes.
- The 10% EU surcharge comes from third-party pricing articles. Check it on Google's price list.
- Set a budget alert in the project from day one.

### 18.4 Quality checks before release

Build the test set early. It needs the 50 past RFPs and their verified trip numbers from TrafQuest.

| Measure | Target |
|---|---|
| Fields read correctly | 90% or more (NFR-03) |
| Correct source reference | 95% or more (NFR-03) |
| Same use counted twice without a flag | 0 |
| Conflicts between documents found | 100% of the prepared test cases |
| Calculation against the TG workbooks | Exact match |
| AI returns a class that is not in the manual | 0 accepted |

Run the set again whenever a prompt, model or parser changes. Save the prompt and model version with every result.

### 18.5 Installation and handover

1. Install in TrafQuest's Google Cloud project, in an EU or Middle East region. Cloud or local mode is chosen here, not inside the app.
2. Create the database, load both TG sheets, the dictionary, locations, study levels, templates and settings.
3. Create the first account (section 13.4).
4. Apply the Google data settings in section 3.2 and keep proof of each one (NFR-05).
5. Run the health checks and one made-up RFP from start to finish.
6. Turn on daily database backups and file versioning, and test a restore **[Proposed]**.
7. At handover, remove every PragetX account and key.

---

## 19. Database changes and how to split the sessions

### 19.1 Changes needed in DB design v2

The design was made from FRD v1.0. Update it before the first migration.

| Change | Why |
|---|---|
| Add a `fact` table: section 6.3 fields, outcome, line it went to | Today there is no place to prove that nothing was lost or doubled |
| `field_value_source`: add `sheet_name`, `cell_ref`; make `page_no` optional | An Excel value has no page |
| `source_document`: add `folder_path`, `format`, and "not read" with its reason | CR-01, CR-02 |
| Remove `review_section_state` | There are no review sections and no confirmations (FRD 1.1) |
| `rfp_status`: the eight FRD 1.1 values (section 14.1). `not_read_reason`: no `dwg` value; any type not accepted is `unsupported_type` | FRD 1.1 FR-WS-01, section 4 |
| Study-level bands: lower limit included, upper limit not | FR-LV-01 |
| Add `search_chunk` with a vector column | Chat search |
| Add the new flag reasons: `possible_duplicate`, `ocr_mismatch`, `zone_unclear`, `structure_unclear`, `skipped_document`, `corrupted_document` | Section 10.1 |
| Sign-in, workspace, output and Admin: check columns against sections 13 to 16 | The tables already exist in v2, but not every column was checked for this document |

### 19.2 Suggested sessions

| # | Session | Section | Depends on |
|---|---|---|---|
| B01 | Project setup, configuration, errors, CI, backups | 3.3, 18.5 | None |
| B02 | Database models and first migration | 19.1 | B01 |
| B03 | Sign-in, sessions, users, audit log | 13, 16.8 | B02 |
| B04 | Load rates from both TG sheets, zone lookup | 8.1 | B02 |
| B05 | **Calculation engine and study level** | 9 | B04 |
| B06 | Storage, upload, ZIP, job queue | 4 | B02 |
| B07 | Read PDF and DOCX, OCR | 5.1, 5.2 | B06 |
| B08 | Read XLSX | 5.3 | B06 |
| B09 | `InferenceClient`, Gemini, cost and retries | 3.2, 18 | B01 |
| B10 | Extract facts and check them | 6 | B07, B08, B09 |
| B11 | **Merge facts into lines** | 7 | B10 |
| B12 | Manual, structure, class and quantity | 8 | B04, B11 |
| B13 | Flags, review, corrections, recalculation | 10 | B05, B12 |
| B14 | Missing information, email drafts, client reply | 8.4, 14.4, 14.5 | B12 |
| B15 | Snapshot, TG sheet, cover email, approval, reopen | 15.1, 15.2, 15.4, 15.5 | B13 |
| B16 | Rules store, conflicts and history | 12, 16.6 | B02 |
| B17 | Chat, search and commands | 11 | B13, B16 |
| B18 | Admin: rates draft, publish, import, lock | 16.1, 16.2 | B04, B06 |
| B19 | Admin: onboarding, location exceptions, dictionary | 16.3, 16.4 | B16, B18 |
| B20 | Admin: templates, settings, deployment health | 16.5, 16.7 | B03, B06 |
| B21 | Workspace list, revisions, closing, audit export | 14.1 to 14.3, 15.6 | B06, B13 |
| B22 | Proposal: generate and edit with AI | 15.3 | B09, B15, B20 |
| B23 | Test set and quality report | 18.4 | Start with B10, run throughout |

- **B15 needs templates.** Load them as data first, so it does not wait for the B20 screens.
- **B05 can start early.** It needs no AI, and the TG workbooks give the expected answers.
- **B11 carries the most risk.** Test it with hand-written facts before B10 is ready.
- Frontend sessions exist in `sessions/frontend/`. Agree the API shape with them, above all the review payload (S06a) and the source shape (C02).

Each session file should contain: goal, FRD IDs, input, output, rules, API, tables, errors, tests, what is out of scope and a done checklist.

---

## 20. Open questions

**FRD 1.1 (15 December 2026) answered Q5, Q13 and part of Q12.** Their rows show the decision. The other questions stay open.

| # | Question | Build this until answered |
|---|---|---|
| Q1 | Which areas, communities or sectors of Al Ain are CBD? The TG sheet gives the rates for Al Ain CBD and non-CBD, but neither it nor the rule book lists the areas. | Use Al Ain non-CBD. Flag `zone_unclear` only when a line uses one of the nine classes in section 8.1, and show the trips with both rates |
| Q2 | Is "Others" in the Abu Dhabi TG sheet the Al Dhafra rate set? | Yes |
| Q3 | **Podium retail:** the rule book says 116 (Dubai) or 115 (Abu Dhabi); the FRD says 112. In Dubai the PM rate is 6.855 against 3.209. | FRD: 112, flagged, with trips shown both ways. Shops with their own street access are still 116 or 115 |
| Q4 | **Fast food and cafés in Abu Dhabi:** the rule book and TG sheet have class 123 (by GFA); the FRD puts every restaurant except fine dining in 122 (by seats). | FRD: 122. Flag clear fast food and drive-through |
| Q5 | Can engineers upload PNG and JPG files directly? | **Answered by FRD 1.1: no.** Only PDF, scanned PDF, DOCX, XLSX and ZIP are accepted. Any other type uploaded on its own is refused with 415; inside a ZIP it is skipped and flagged (section 4). Images inside accepted files are read |
| Q6 | Is local (offline) mode still needed? Gemini is cloud only. | Keep the interface, build cloud only |
| Q7 | Merge and split line actions are not in the screens. | Build the API, ask design for the dialog |
| Q8 | **Decided:** TrafQuest provides its own Google Cloud project and billing, and gives PragetX admin access to that project. **Still open:** do its terms meet NFR-05 for logging and location? | Develop with made-up test files. Do not send real client RFPs to Gemini until the terms are confirmed. Use named accounts, and remove all PragetX access at handover |
| Q9 | Has TrafQuest agreed in writing to leave out fine-tuning? It is in the SOW. | Do not build it |
| Q10 | Must a user change a password that a colleague set for them? | No. The DB already has `must_change_password` if the answer is yes |
| Q11 | What are the sign-in limits? The FRD gives no numbers. | Sign out after 60 minutes idle. "Keep me signed in" lasts 14 days. 5 failed tries in 15 minutes, then wait. All are settings |
| Q12 | When a client sends a revised pack, is it the same RFP or a new one? | **Partly answered by FRD 1.1:** a revised or resubmitted pack is a new RFP under the same development, opened as a revision that carries forward the prior TIS and is marked against the original (section 14.3). A document added on the development page stays the same RFP |
| Q13 | Where is the CBD list edited? | **Answered by FRD 1.1:** in Admin, beside the location exceptions, with a plot-number test (S12, section 16.4) |
| Q14 | Should the TG sheet show parking? The rates exist, but the FRD does not ask for it. | Calculate and store it, but do not print it |

**FRD 1.1 text to update:** AC-JD-03 (the example that puts Yas in non-CBD), FR-QR-04 (drawing-only figures, against reading floor-plan counts), FR-AC-03 against FR-AC-04 (does an answer change a value), and the confirmation wording in section 2.

---

## Sources

- `Business_documents/`: FRD 1.1 (`TrafQuest Trip-Gen FRD V2.pdf`, version 1.1, 15 December 2026), TG Rule Book (8 November 2026), Proposal v1.1 (August 2026)
- `Rate_sheet/`: Dubai TG sheet, AD TG sheet
- `database/TrafQuest_DB_Design_v2.xlsx`, `sessions/frontend/`
- Google documentation, read 15 December 2026:
  - [Gemini document understanding](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/multimodal/document-understanding)
  - [Gemini 4 Hydrogen](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/4-hydrogen)
  - [Pricing](https://aistudio.google.com/docs/pricing)
  - [Structured output](https://aistudio.google.com/docs/structured-output)
  - [Embeddings](https://aistudio.google.com/docs/embeddings)
  - [Data governance](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance)
  - [Abuse monitoring](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/abuse-monitoring)
  - [Locations](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/locations)
  - [Gemini API terms](https://aistudio.google.com/docs/terms)
  - [Document AI limits](https://docs.cloud.google.com/document-ai/limits)
  - [Document AI regions](https://docs.cloud.google.com/document-ai/docs/regions)
