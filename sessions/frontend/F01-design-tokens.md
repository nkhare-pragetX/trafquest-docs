# F01 Design tokens and base styles

**Branch:** `feature/fe-f01-design-tokens` · **Depends on:** project setup · **Status:** see [README](README.md) §2

## Goal
Every colour, font, radius and control size in the app comes from one token file that matches the design. Fonts are served from our own origin.

## Design
- Any screen file. The token values are in the `theme()` function of each screen file (for example `project/Review.dc.html`) and written out on the `.app` element's `style` in the component boards (`C01-SourcePanel.dc.html`, `C02-SourceLine.dc.html`, `C03-ChatAndRules.dc.html`). Use the **Mockup** theme only.
- Shared classes in each file's `<style>` to mirror: `.app`, `.top`, `.nav`, `.subnav`, `.wrap`, `.card`, `.btn`, `.pill`, `.badge`, `.alert`, `.note`, `.lbl`, `.chk`, `.t` (table), `.tbox`, `.drop`, `.toast`, `.modal`, `.drawer`; component classes `.srcl` (C02), `.cb` and `.parts` (C06), `.chatfab`, `.chatpop`, `.slash`, `.teachcol`, `.cf` (C03, C05).

## Route
None.

## Build
1. `src/styles/tokens.css`, with `:root` custom properties copied from the design:

   | Token | Value | Token | Value |
   |---|---|---|---|
   | `--bg` | `#F4F6F9` | `--warn` | `#7A4E00` |
   | `--surf` | `#FFFFFF` | `--warnBg` | `#FCEFD0` |
   | `--surf2` | `#F7F9FB` | `--bad` | `#9E2B1C` |
   | `--ink` | `#15212C` | `--badBg` | `#FBE6E2` |
   | `--mute` | `#52606D` | `--ok` | `#1D6338` |
   | `--line` | `#D8DEE5` | `--okBg` | `#E1F1E7` |
   | `--line2` | `#E8ECF0` | `--info` | `#174C99` |
   | `--acc` | `#1F63C6` | `--infoBg` | `#E5EEFB` |
   | `--accInk` | `#FFFFFF` | `--font` | `'IBM Plex Sans', system-ui, sans-serif` |
   | `--accWash` | `#E5EEFB` | `--mono` | `'IBM Plex Mono', ui-monospace, monospace` |
   | `--accDeep` | `#174C99` | `--backdrop` | `rgba(21, 33, 44, 0.45)` |

   Also add:
   - Radii: `--r-sm 8px` (inputs, nav links, source lines), `--r-md 10px` (alerts, notes, toast), `--r-lg 12px` (cards, drop zone, chat bubbles), `--r-pill 999px` (pills, badges, chat launcher). Buttons use 9px and the chat popup 14px in the design; round them or keep them, and write the choice down.
   - Control heights: `--control 44px` (buttons, inputs), `--control-sm 36px` (`.btn.sm`, source lines, pills inside the chat). Pills are 40px in the design.
   - Sizes from the design: chat popup 400 × 600 (840 wide in teach mode), drawer 460px, chat launcher 48px high.
   - Layout: `--page-max 1360px`, `--page-pad 24px`.
   - Focus: `--focus` = `2px solid var(--acc)`, with a 2px offset. The design has no focus style, so this is ours.
2. Fonts: IBM Plex Sans (400, 500, 600, 700) and IBM Plex Mono (400, 500, 600), woff2, **self-hosted**. The CSP is `font-src 'self'`, so the design's Google Fonts link must not be copied. Two options; ask the user which one before adding anything:
   - `@fontsource/ibm-plex-sans` and `@fontsource/ibm-plex-mono`. These are new dependencies and need approval.
   - woff2 files from the IBM Plex release in `src/assets/fonts/`, plus its OFL licence file.
3. `src/styles/index.css`: import the tokens and fonts. Base rules from `.app`: body background `--bg`, colour `--ink`, font `--font` 14px/1.45. Links `--acc`, hover `--accDeep`. `.mono` helper. `:focus-visible` uses `--focus`. `prefers-reduced-motion` turns transitions off.
4. Keep the existing reset. Do not add a CSS framework.

## API and mock data
None.

## States
Not applicable.

## Validation
Not applicable.

## Accessibility
- Check contrast (WCAG AA, 4.5:1 for text) for `--mute` on `--surf` and `--surf2`, and for each badge pair (`--warn`/`--warnBg`, `--bad`/`--badBg`, `--ok`/`--okBg`, `--info`/`--infoBg`). Record the ratios in the PR.
- The focus ring must be visible on every background token.

## Tests
- A test imports `tokens.css?raw` and checks that every token in the table above is defined.
- The build output contains the font files and makes no request to `fonts.googleapis.com` (search `dist/`).

## Decisions (made in the F01 PR)
- **Fonts:** `@fontsource/ibm-plex-sans` and `@fontsource/ibm-plex-mono` (approved 16 December 2026), imported per weight in `src/styles/index.css`.
- **Radii:** buttons and the chat popup keep the design values as `--r-btn 9px` and `--r-popup 14px`; pills keep 40px as `--pill-h`.
- **Token test:** Vitest blanks CSS imports, `?raw` included, so the test reads `tokens.css` with `fs`.
- **Focus ring:** `--acc` is at least 4.79:1 on every background token, but it cannot be seen on a solid `--acc` button. F02 must give primary buttons their own focus style.

## Out of scope
- The design's **Wireframe** theme (`.wf`, Balsamiq font): it is a design tool view, not a product feature.
- Dark mode.
- Components (F02).

## Done
- [ ] README §5 checklist
- [x] Font choice approved by the user and written into this file
- [ ] Contrast ratios recorded in the PR
