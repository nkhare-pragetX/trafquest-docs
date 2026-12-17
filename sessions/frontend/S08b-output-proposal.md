# S08b Output: proposal and cover email

**Branch:** `feature/fe-s08b-output-proposal` · **Depends on:** S08a · **Status:** see [README](README.md) §2

## Goal
Engineers select a proposal template, generate the proposal with progress, and read the generated proposal and the cover email before approval.

## Design
| Case | File | State |
|---|---|---|
| S08.1 | `project/Output-Proposal.dc.html` | Case of S08: Proposal: select a template, then generate |
| S08.2 | `project/Output-Email.dc.html` | Case of S08: Cover email preview |
| S08.7 | `project/Output-ProposalGenerating.dc.html` | Case of S08: Proposal generating |

## Route
`/rfps/:rfpId/output?tab=proposal|email`.

## Build
1. **Proposal tab, no proposal yet** (S08.1): "Proposal template" select with "Select a template" and the published proposal templates (S14); button "Generate proposal", disabled until a template is chosen; hint "Select a template to unlock Generate proposal." or, with a template, "Uses the study results and the fee table of this template. Takes about a minute."
2. **Generating** (S08.7), a live status region: "Generating proposal from {template}" with "{pct} percent" and a bar; five tasks, each "Done", "Working" or "Waiting": "Reading the study results and the TG sheet", "Filling the template placeholders", "Writing scope and basis of fee", "Checking fee and figures against the TG sheet", "Building the document"; button "Cancel" (toast "Generation cancelled. Nothing was saved."; back to S08.1). Poll while running.
3. **Generated**: toast "Proposal generated. Ask the AI for any change."; the status becomes "Proposal generated: approval required"; the AI panel opens (S08c). The proposal shows a title "Proposal: Traffic Impact Study, {project}", the template name, "Edit with AI" / "Hide AI chat" (S08c) and "Change template" (back to S08.1; ask before discarding edits). Sections are rendered as **safe structured content** from the API (headings and paragraphs, for example "1. Scope", "2. Fee", "3. Basis of fee", "4. Client contact"); never raw HTML injected into the page. A missing placeholder shows as "[Client contact name]" until filled in S08a.
4. **Cover email tab** (S08.2): read-only preview with "Subject" ("Proposal: Traffic Impact Study, {project}") and "Body" ("Dear {client contact name or [Client contact name]}, please find attached our proposal for the {level} Traffic Impact Study for {project}, with the trip generation sheet. We remain available for any clarification."). The design has no Copy or Send here: the cover email is downloaded after approval (S08a, "Download cover email").

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/templates?kind=proposal&status=published` | Template list |
| POST | `/rfps/{id}/output/proposal` | `{ templateId, baseVersion }` → job |
| GET | `/rfps/{id}/output/proposal` | `{ status, step, tasks, templateId, sections? }` |
| POST | `/rfps/{id}/output/proposal/cancel` | Cancel generation |
| GET | `/rfps/{id}/output/email` | Cover email preview `{ subject, body }` |

Proposal format (agreed in G6, written into B22): each section's `blocks` is a list of `{ type: 'heading' | 'paragraph', text }` and `{ type: 'table', rows: string[][] }` (first row is the header), rendered as text by our components.

**Backend contract (backend README §6):** `POST …/proposal` returns 202 `{ jobId, proposalId, statusUrl }`. Task `state` is lowercase (`done`, `working`, `waiting`); status is `none` before the first generation, then `generating`, `ready`, `failed` or `cancelled` (FRD 1.1). This screen replaces the withdrawn S07 for proposal progress (S08.7). Backend: B22.

## Mock data
Three invented templates in the shape of the design ("Level 2 TIS proposal, v5", "Master plan TMP proposal, v3", "Revision proposal (R1 and later), v2"); a generation job that completes in five polls; four invented proposal sections; an invented cover email.

## States
- Templates loading, empty ("No published proposal templates. Publish one in Admin, Templates."), error.
- Generation failed (proposal status `failed`, after up to three tries): `Alert` with the server's reason and "Try again"; the snapshot is kept and nothing is saved from the failed run (FRD 1.1 E14). The RFP stays "Flags cleared: generate proposal". Cancel (status `cancelled`) returns to S08.1 and saves nothing (AC-OP-04).

## Validation
Template required before Generate.

## Accessibility
- The generating block is `role="status"` `aria-live="polite"`; task changes are announced once each.
- The disabled Generate has its reason (the hint) as text with `aria-describedby`.
- The proposal has a proper heading structure.

## Tests
- S08.1: Generate disabled without a template with the hint; enabled after picking.
- S08.7: five tasks advance (Done / Working / Waiting); Cancel stops polling and shows the toast.
- Generated: status changes; sections render as blocks, and a block containing `<script>` text shows as text.
- S08.2: subject and body show the client contact name, or "[Client contact name]" when empty; no Send.

## Built (G6)
- The proposal is polled by the page every 2 s while generating, so its end is caught on any tab: then the toast, the status reload and the Edit with AI panel opening.
- Change template shows the picker again with "Keep this proposal" (ours) to go back. With AI edits it asks first: "Change the template?" / "A proposal generated from another template replaces this one, with its AI edits." (ours).
- A failed generation shows the server's message with "Try again", which posts the same template.
- A field save on S08a reloads the proposal and the cover email, so the client contact name replaces "[Client contact name]".

## Out of scope
Editing the proposal (S08c). Template management (S14). Approval and downloads (S08a).

## Done
- [ ] README §5 checklist
