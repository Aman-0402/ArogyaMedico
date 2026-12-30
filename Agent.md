# Agent.md

Rules and notes for any agent working in this repository. Read this first and keep it up to date.

## What this is

Arogya Medico is a frontend-only sample website for chemists and medical stores in Uttar Pradesh, shown to shop owners to sell them a website. One made-up chemist in Lucknow is built four ways, one look for each price plan (Starter, Basic, Business, Premium), so the owner sees what each plan buys. React 19, TypeScript, Vite 8. English only. No backend. Part of the freelance portfolio (`Aman-0402/freelancer`) and the leads dashboard (`Aman-0402/business`).

## Rules

- **Commit and push after every change.** Conventional commits (`feat:`, `fix:`, `content:`, `style:`, `chore:`). No Co-Authored-By trailer.
- Keep `noindex` on every page. No real business names, prices, photos or people. No invented reviews. No online payment. Pictures are drawn in code.
- Never list or take orders for Schedule H1, narcotic, psychotropic or Schedule X medicines. Schedule H items are marked Prescription needed.
- No cure promises, no results claims, no before-and-after. The site is general information, not medical advice.
- Content width at most 1450px. Very good at 390px with a menu button. No sideways scroll from 320 to 2560px. Respect `prefers-reduced-motion`. Phones get no 3D.
- The four plans must keep different looks. Starter: white notice sheet, Atkinson Hyperlegible, one green. Basic: mint and teal, Figtree, coral action. Business: graphite, IBM Plex Sans, signal green. Premium: night blue, Bricolage Grotesque and Hanken Grotesk, coral, 3D pills.
- Every source file keeps the `/*! ... */` copyright block (an HTML comment in html). Put it on every new file.
- Format with `npx prettier --no-semi --single-quote --print-width 140` only on files you changed.
- A visually hidden element (`.sr`) inside a `.scroll` table wrapper needs the wrapper to be `position: relative`, or it escapes the clip and widens the page on phones.
- Run `npm test`, `npm run check`, `npm run build` before each push. Preview needs `npx vite preview --base /ArogyaMedico/`.

## Map

| Path | What |
|---|---|
| `index.html`, `src/chooser/` | The page that shows the four plans side by side |
| `starter/`, `src/starter/` | Starter plan, five pages: home, medicines, licence, visit, notice |
| `basic/`, `src/basic/` | Basic plan, 12 pages. Hash routes. Uses the shared page kit |
| `business/`, `src/business/` | Business plan, 19 pages plus the dashboard at `#/admin` (tabs are routes, `#/admin/<tab>`). `db.ts` keeps stock, orders, suppliers and reminders in `localStorage` (key `arogya-business-db-v1`). `Overview.tsx` is the Today page with charts and the phone preview, `HowItWorks.tsx` has the diagrams |
| `premium/`, `src/premium/` | Premium plan, 23 pages plus the group dashboard at `#/dashboard`. `group.ts` is the browser-stored group data, `shop.tsx` the order, sign-in (sample code 123456) and tracking pages, `Pills3D.tsx` is lazy and wide screens only |
| `src/shared/data.js` | The made-up shop, licence, pharmacist, rules, stock list (40 items), branches and the four plans |
| `src/shared/logic.js` | Open status, weekly-update check, expiry, search, alternatives, prices, order message. Tested in `test/logic.test.mjs` |
| `src/shared/ui.tsx` | `useNow`, `useRoute`, `QrCode`, `Avatar`, `store`, `use3D` |
| `src/shared/sitemap.js` | The one list of pages for each plan (`SITEMAP`), the dashboard page (`DASHBOARD`) and the menus (`NAV`). Plan cards, the plan guide, footers and tests read it, so page counts cannot drift. Starter 5, Basic 12, Business 19 + dashboard, Premium 23 + group dashboard |
| `src/shared/pages.tsx`, `Nav.tsx`, `pages.css`, `content.js` | The pages the looks share (prescription, delivery, services, tips, refill, questions, about, rules, contact, care, club, privacy, returns) and the grouped menu. Each look sets its own colour tokens (`--surface --accent --accent-ink --accent-l --r --warn --bad`, and `--nav-*` on `.head`) |
| `src/shared/dash/` | Dashboard kit: SVG charts, seeded fake data (same per day), `PhoneFrame`, `Flow` diagrams, `dash.css` (`--d-*` tokens) |
| `src/shared/PlanGuide.tsx` | The "What this plan includes" page and the ribbon on top of every look |

## What the Uttar Pradesh rule asks (December 2026, secondary sources)

FSDA directive for every retail pharmacy, said to apply from 1 November 2026: a public website with the pharmacy name and drug licence number, the licence holder's name and address, the premises address, the pharmacist's name, registration number and photograph, and stock information updated weekly. The website address (and a QR code) is shown at the billing counter. Hospital pharmacies also list manufacturer, brand and generic name, purchase price (PTR) and patient price (PTC). Other rules: record the identity of everyone who supplies medicines and keep invoices with batch and expiry; show the PvPI side-effect code at the counter. The primary order was not read. Check it before a real client goes live.

## Making a real shop's site from this

1. Replace everything in `src/shared/data.js` with the shop's real details, licence numbers and pharmacist. Remove "(sample)" labels.
2. Replace the drawn pharmacist (`Avatar`) with the pharmacist's own photo.
3. Update `base` in `vite.config.ts`, the `og:url` and `og:image` links, and the workflow if the repository name changes.
4. Remove `noindex`. Add the shop's real stock list and keep the weekly date honest (the samples show the latest Monday).
5. For Business, replace the browser-stored data layer (`src/business/db.ts`) with a real backend before real orders are taken.

## Progress

- 2026-12-30: first version. Chooser page and the four plan sites, all following the UP pharmacy website rule. Business has a working dashboard on browser-stored data (stock, orders, expiry, supplier record, refill reminders, weekly update warning). Premium has three branches with their own licences, a PTR, PTC and MRP price table, a generic alternative finder and a 3D pills hero. 16 tests. Checked in Chrome at 1280px and 390px, and 320px for Starter.

- 2026-12-30: plans re-cut on the owner's request. Starter 5 pages, Basic 12, Business 19 + a dashboard with charts, a phone preview and how-it-works diagrams, Premium 23 + a group dashboard. Plan guide on every look. 1450px content width (112.5% root font from 1800px). Chooser table now reads from the sitemap. Four-repo split (one repo per plan) is planned and waits for the owner to pick names.

## Copyright header

Every source file starts with the copyright notice from LICENSE (`/*! ... */` in ts, tsx, js, mjs and css; an HTML comment in html). Put the same notice at the top of every new file and never remove it.
