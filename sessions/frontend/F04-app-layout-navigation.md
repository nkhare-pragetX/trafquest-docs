# F04 App layout and navigation

**Branch:** `feature/fe-f04-app-layout` · **Depends on:** F02, F03 · **Status:** see [README](README.md) §2

## Goal
Give every signed-in screen the same top bar, page frame and page header, and give admin screens their sub-navigation.

## Design
- Top bar: any signed-in screen, for example `project/Workspace.dc.html` (S02), `project/Review.dc.html` (S06), `project/AdminHome.dc.html` (S09). Text: brand "TrafQuest", nav "RFP workspace" | "Admin", "Local mode" badge, user email, "Sign out".
- Admin sub-navigation: `project/AdminHome.dc.html` and every other `Admin*.dc.html` and `RuleHistory.dc.html`.
- Page header (back link, title, meta line, actions): `Review.dc.html` ("Back to workspace"; actions "Proceed to output" with a hint under it), `Output.dc.html` and `Development.dc.html` ("Back to records"), `Progress.dc.html` ("Back to the development"), `ClosedRecord.dc.html` ("Back to workspace").

## Route
Wraps every route except `/login`. Admin routes (`/admin/*`) also get `AdminLayout`.

## Build
1. `src/components/AppLayout/`
   - Skip link "Skip to main content" as the first focusable element.
   - Top bar: brand "Traf**Quest**" ("Quest" in `--acc`) linking to `/rfps`.
   - Main nav, `aria-label="Main"`: "RFP workspace" (`/rfps` and every `/rfps/*` screen) and "Admin" (`/admin/*`). The active link gets the `.on` look and `aria-current="page"`.
   - Right side: "Local mode" badge with the text "Runs on TrafQuest servers" (tooltip **and** visually hidden text), shown only when the deployment is local; the signed-in user's email; "Sign out" button (a link in the design; a button here because it posts).
   - `<main id="main">` with the page frame (`--page-max`, `--page-pad`).
   - An empty slot at the bottom right for the chat launcher (filled by C03a).
   - User, deployment mode and sign-out come in as props from a hook. In this session the hook returns fixed mock values; F05 connects it.
2. `src/components/AdminLayout/`: sub-nav with `aria-label="Admin"`, in this order: Admin home (`/admin`), Rates (`/admin/rates`), Onboarding (`/admin/emirates`), Location exceptions (`/admin/locations`), Dictionary (`/admin/dictionary`), Templates (`/admin/templates`), Rules (`/admin/rules`), Rule history (`/admin/rules/history`), Settings (`/admin/settings`). Active item uses `aria-current="page"`.
3. `src/components/PageHeader/`: optional back link (design texts "Back to workspace", "Back to records", "Back to the development"), `<h1>`, a meta line slot (badges and facts separated by " · "), an actions slot on the right with an optional hint under the main action.
4. `useDocumentTitle(title)`: sets "{title} · TrafQuest".
5. Replace the root `<Outlet/>` in `src/app/routes.jsx` with the layouts. Keep the placeholders for screens.

## API and mock data
- None in this session. F05 supplies the current user (`GET /auth/me`) and deployment mode (`GET /settings/deployment`, see S15a).
- Mock user email: `engineer@example.test`.

## States
- The layout renders while the user is loading: the email area shows a short skeleton.

## Validation
Not applicable.

## Accessibility
- Landmarks: `header`, `nav` (labelled), `main`.
- On route change, move focus to the page `<h1>` and announce the new title (React Router does not do this).
- Nav works at 200% zoom and on narrow screens (the design wraps; no hamburger menu is needed).

## Tests
- Active nav link has `aria-current="page"` for `/rfps`, `/rfps/1/review` and `/admin/rates`.
- Admin sub-nav shows all nine links in order on `/admin/*` and is absent on `/rfps`.
- Local mode badge shows only when the mock says local.
- Skip link moves focus to `main`.
- Focus moves to the `<h1>` after navigation.

## Out of scope
- Real sign-in and sign-out (F05).
- Chat (C03a).
- Any role-based hiding: there are no user roles. Every signed-in user sees Admin.

## Done
- [ ] README §5 checklist
- [ ] `routes.jsx` uses the layouts; placeholder screens still render
