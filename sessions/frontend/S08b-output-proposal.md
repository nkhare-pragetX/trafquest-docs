# S08b Output: proposal and cover email

**Branch:** `feature/fe-s08b-output-proposal` · **Depends on:** S08a, C04 · **Status:** see [README](README.md) §2

## Goal
Engineers pick a proposal template, generate the proposal and review it, and get a cover email to copy into their mail client.

## Design
| Case | File | State |
|---|---|---|
| S08.1 | `project/Output-Proposal.dc.html` | Select a template, then generate |
| S08.2 | `project/Output-Email.dc.html` | Cover email preview |
| S08.7 | `project/Output-ProposalGenerating.dc.html` | Proposal generating (five tasks, Cancel) |

## Route
`/rfps/:rfpId/output?tab=proposal|email`.

## Build
1. **Proposal tab**:
   - S08.1: "Template" select (published templates from S14). "Generate" is disabled until a template is chosen, with the visible reason.
   - S08.7: progress with five tasks (copy names from the design) and "Cancel". Poll while running.
   - Generated: a read-only preview of the proposal (rendered as **safe structured content** from the API, or a PDF preview; never raw HTML injected into the page). "Download" after approval only (S08a). "Edit with AI" opens S08c.
   - Changing the template after generation asks to regenerate.
2. **Cover email tab** (S08.2): C04 with the drafted cover email. **Copy only, no send.** Out-of-date banner and Redraft when the study changed.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/templates?kind=proposal&status=published` | Template list |
| POST | `/rfps/{id}/output/proposal` | `{ templateId, baseVersion }` → job |
| GET | `/rfps/{id}/output/proposal` | `{ status, tasks, templateId, preview? }` |
| POST | `/rfps/{id}/output/proposal/cancel` | Cancel generation |
| GET | `/rfps/{id}/output/email` / PUT | Cover email draft and edits |
| POST | `/rfps/{id}/output/email/redraft` | New draft |

Preview format to agree with the backend: a list of blocks (heading, paragraph, table) rendered by our components is the safe default.

## Mock data
Two invented templates ("Standard proposal", "Short proposal"); a generation job that completes in five polls; an invented cover email.

## States
- Templates loading, empty ("No published templates. Publish one in Admin, Templates."), error.
- Generating: progress; Cancel asks to confirm; after cancel, back to S08.1.
- Generation failed: `Alert` with "Try again".

## Validation
Template required before Generate.

## Accessibility
- Progress tasks announced through one status line.
- Disabled Generate has its reason as text with `aria-describedby`.
- Proposal preview has a proper heading structure.

## Tests
- S08.1: Generate disabled without a template, enabled after picking.
- S08.7: five tasks advance; Cancel confirm stops polling.
- Preview renders blocks, and a block containing `<script>` text shows as text.
- S08.2: Copy, no Send; Redraft when out of date.

## Out of scope
Editing the proposal (S08c). Template management (S14).

## Done
- [ ] README §5 checklist
