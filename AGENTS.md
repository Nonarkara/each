# EACH — agent rules

## What this project is

EACH = ERP + ACT + CRM + HR. A unified startup/SME management tool. Phase 0 is a Vite/React scaffold with localStorage. Phase 2 targets Frappe backend.

## Build commands

```bash
npm run dev
npm run build
npm run preview
npm run check:design      # the design contract
npm run check:spatial     # the MSH gate — the law's own instrument, over every route and width
npm run check:spatial:false  # proves the gate bites
```

## The MSH gate is the law, not a suggestion

`docs/msh-law.md` is Dr Non's spatial law, vendored verbatim.
`scripts/spatial/` is the instrument that enforces it, vendored byte for byte
(`npm run check:instrument` proves it). A page that invents a reason to
occupy space fails the build, and a deliberate hole must be written down in
`design/spatial-baseline.json` with a reason that says why — "the grid put it
there" is not a reason.

- The gate measures the **built** site, every route, at every width the CSS
  changes at. A route is addressed by query: `/?demo=1&module=erp`.
- **Never edit the vendored instrument.** Fix the page, or write the reason.
- The falsifier proves the gate is not a rule that always passes; if it
  fails, the gate is broken, not the site.

## Anti-regression — do not touch without approval

1. **Never collapse a file by more than 30%** in one edit.
2. **Never delete interactive surfaces** — module nav, cockpit vitals, onboarding flow (when ported), kanban (when ported).
3. **Never introduce rounded corners, gradients, drop shadows, or a second accent colour.** One amber (`#f59e0b`). `border-radius: 0` site-wide.
4. **Never use banned template fonts:** Roboto, Inter, Poppins, Montserrat, Open Sans, Lato as primary UI fonts. Use Jost (display) + Source Sans 3 (body) + IBM Plex Sans Thai (Thai) + JetBrains Mono (data).
5. **Never replace earned CRM2 logic with placeholder cards** when porting — port the real calc/kanban/roster, do not stub forever.
6. **Never commit `.env` or secrets.**
7. **Never let the UI claim a save it did not make.** The storage label comes from `backendStatusLabel(status, kind)` and must match the real backend state.
8. **Never write a paragraph that explains the page.** A founder can see the page. Prose is where a label, a number or a control belongs. `npm run check:design` fails any `<p>` over 200 characters in `src/modules` (the dossier is exempt — it is an exported document).
9. **Never invent a number to fill a cell.** No benchmark medians, no fake objectives, no decorative figures. An empty section beats a false one.
10. **Never type the baht sign `฿`.** The loaded fonts have no glyph for it and it renders as tofu. Amounts come from `money()`.

## Design rules (project-specific)

- **Mobile-first** — base styles for ≤480px; scale up with `@media (min-width: …)`.
- **Three text sizes per page:** display 32px, body 14px, micro 11px.
- **Tap targets ≥ 44×44px.**
- **Hairline grids:** `gap: 1px; background: var(--color-hairline)` with white/panel cells.
- **One bold move per surface** — runway hero in ERP, not four competing heroes.
- **No orphan, far-edge elements.** Every line of text sits next to the thing it describes. A label alone at the bottom of a page, or two facts pushed to opposite edges with a void between them, is a spatial hallucination.
- **Palette by role, not by hue:** `paper`, `panel`, `ink`, `ink-2`, `rule`, `hairline`, `amber`. Seven tokens, no more. Amber is a surface and an edge — never body text on a light ground (1.97:1).

## Architecture rules

- `src/lib/store.ts` is the **data shim**. Phase 2 swaps it for Frappe REST without changing UI components.
- Module code lives in `src/modules/{erp,act,crm,hr}/`.
- ACT is first-class — do not fold accounting-only features back into ERP.
- `server/` is the **account service**: accounts, server-side sessions, per-account workspace, one origin with the app. It speaks the Frappe method contract (`each_backend.api.get_state` / `put_state` / `session_info` / `health`), so the Frappe app replaces it by pointing `VITE_FRAPPE_URL` at a Frappe site. The UI never talks to the service directly — only through `src/services/account.ts` and `src/services/workspaceSync.ts`.

## Backend decision (locked)

Frappe ecosystem: ERPNext + Frappe HR + Frappe CRM. Not EspoCRM. Not Frappe Books as backend.

## Porting from CRM2

Source: `/Users/nonarkara/Projects/CRM2/js/`

| CRM2 file | EACH target |
|-----------|-------------|
| `data.js` | `src/lib/store.ts` + API shim |
| `onboarding.js` | `src/modules/onboarding/` |
| `erp.js` | `src/modules/erp/` |
| `hr.js` | `src/modules/hr/` |
| `crm.js` | `src/modules/crm/` |
| `app.js` | `src/components/Shell.tsx` + routing |
| `css/axiom.css` | `src/index.css` + Tailwind tokens (rebrand amber, drop blue/red dual accent) |

## Commit subjects

Use `feat:`, `fix:`, `remove:`, `breaking:` prefixes. Destructive diffs must not hide behind `refactor:` or `cleanup:`.

<!-- non-slop:start -->
## Design quality: Non-Slop
Before any UI, page, dashboard, deck or visual work, read `.non-slop/AGENTS.md` and follow it.
`STYLE.md` lists this repo's deliberate choices: it wins over every generic rule, and nothing listed there is stripped.
Check with `node .non-slop/bin/non-slop.mjs scan .` (and `render <url>` when Playwright is installed). A different agent or person reviews; never self-review.
<!-- non-slop:end -->
