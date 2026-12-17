# S13 Land-use dictionary

**Branch:** `feature/fe-s13-dictionary` · **Depends on:** S09 · **Status:** see [README](README.md) §2

## Goal
Users manage how RFP wording maps to classes, plus exclusion rules, used in Step 3 (land-use matching). A save that conflicts with an active taught rule is blocked.

## Design
| Case | File | State |
|---|---|---|
| S13 | `project/AdminDictionary.dc.html` | Dictionary table, taught rules, add form |
| S13.1 | `project/AdminDictionary-Blocked.dc.html` | Save blocked by a taught rule |

## Route
`/admin/dictionary`.

## Build
`src/pages/admin/dictionary/DictionaryPage.jsx`. `<h1>` "Land-use dictionary" and the intro "How RFP wording maps to classes, plus exclusion rules. A save that conflicts with an active taught rule is blocked until it is resolved in Rules."
1. **Dictionary table**: "RFP wording | Maps to | Kind". Maps to is "{code} {class name}" or "Excluded"; Kind is "Wording" or "Exclusion".
2. **Taught rules**: `<h2>` "Taught rules that also apply here" and "Taught in the chat with /teach. Read-only here so the two lists cannot disagree; change them in Rules." Table "RFP wording | Maps to | Rule | (links)", Rule as a tag "Taught rule R-{id} v{n}", links "Edit in Rules" (S16) and "History" (S17 at that rule).
3. **Add form**: "Wording" (placeholder "serviced residences sold to owners"), "Kind" select ("Wording", "Exclusion"), "Class" (placeholder "701"; not needed for an Exclusion, which maps to "Excluded"), "Save".
   - Missing input: "Enter the wording and class."
   - Success: the row is added; toast "Saved. Affected RFPs marked for recalculation."
   - S13.1 blocked: alert "Save blocked: "{wording}" to {class} conflicts with active rule {rule ID} ({rule text})." followed by the link "Resolve in Rules" (S16). The form keeps its values.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/dictionary` | Entries `{ id, wording, kind, classCode?, className? }` |
| POST | `/dictionary` | Save `{ wording, kind, classCode? }`; 409 `RULE_CONFLICT` with `{ ruleId, ruleText }` |
| GET | `/rules?affects=wording&status=active` | Taught rules, read-only |

**Backend contract (backend README §6):** Needs a manual select: `manualId` on GET and POST (wording maps per manual, W §16.4). The 409 details carry `ruleId`, `ruleVersion`, `ruleText`. The taught-rule filter is `affects=wording_to_class`. Edit and retire are `PATCH /dictionary/{id}` (no screen yet, FQ13). Backend: B19.

## Mock data
Invented: a few entries (one Wording, one Exclusion), two taught rules (one wording-to-class, one that blocks a "serviced …" wording mapped to another class, for S13.1).

## States
Loading, empty ("No dictionary entries yet."), error; save busy; S13.1 blocked message.

## Validation
Wording required (trimmed, unique); class required when Kind is Wording; server 422 on fields.

## Accessibility
- The blocked message is `role="alert"` with the link to Rules; focus moves to it.
- Tables have headers.

## Tests
Add a Wording entry and an Exclusion entry (no class needed); missing class shows "Enter the wording and class."; S13.1 blocked shows the rule and "Resolve in Rules"; taught rules have no edit actions, only the two links.

## Built (G8)
- A "Manual" select (published manuals from `GET /manuals`, first one by default) sends `manualId` on GET and POST.
- The Class field is hidden for an Exclusion. Missing wording or class: "Enter the wording and class." under the empty field. A wording already in the manual's list is refused before saving (""{wording}" is already in the list.", the backend text); other 422 field errors show under their field.
- S13.1: `{class}` is the class code, or "Excluded" for an exclusion; the rule is named by `details[0].ruleId` and `ruleText`. The form keeps its values and focus moves to the alert.
- Taught-rule columns show the rule's `when` and `then`; `affects=wording_to_class`.

## Out of scope
Changing taught rules (S16). Editing or deleting dictionary entries (not in the design).

## Done
- [ ] README §5 checklist
