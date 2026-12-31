# Agent.md

Rules and notes for any agent working in this repository. Read this first and keep it up to date.

## What this is

The plan chooser for Arogya Medico, a frontend-only sample website for chemists and medical stores in Uttar Pradesh, shown to shop owners to sell them a website. One made-up chemist in Lucknow is built four ways, one repository and one site for each price plan. This repository only holds the page that compares them, and forwards the old addresses. React 19, TypeScript, Vite 8. English only. No backend. Part of the freelance portfolio (`Aman-0402/freelancer`) and the leads dashboard (`Aman-0402/business`).

- **Live:** https://aman-0402.github.io/ArogyaMedico/
- **The plans:** `ArogyaMedico-Starter` (5 pages, ₹5,000), `ArogyaMedico-Basic` (12 pages, ₹12,000), `ArogyaMedico-Business` (19 pages and a dashboard, ₹22,000), `ArogyaMedico-Premium` (23 pages and a group dashboard, ₹35,000 and up). Each is at `https://aman-0402.github.io/<repo>/`.

## Rules

- **Commit and push after every change.** Conventional commits (`feat:`, `fix:`, `content:`, `style:`, `chore:`). No Co-Authored-By trailer.
- Keep `noindex` on every page. No real business names, prices, photos or people. No invented reviews. No online payment.
- Content width at most 1450px. Very good at 390px. No sideways scroll from 320 to 2560px. Respect `prefers-reduced-motion`.
- Every source file keeps the `/*! ... */` copyright block (an HTML comment in html). Put it on every new file.
- Format with `npx prettier --no-semi --single-quote --print-width 140` only on files you changed.
- Run `npm test`, `npm run check`, `npm run build` before each push. Preview needs `npx vite preview --base /ArogyaMedico/`.
- `src/shared/data.js`, `sitemap.js` and `logic.js` are copies of the files in the four plan repositories. A price, page count or plan text change must be made in all five, then the freelancer repo's `packages.ts` and the `business` repo's messages must match.
- The footer ends with the domain line: "On a real site you buy your own domain, in your own name and with your own ID, for the years you choose. The domain, its renewals and any legal matter about it are yours, not ours." (same meaning as `DOMAIN_NOTE` in the freelancer repo's `src/content/packages.ts`; owner's words, 2026-12-31). Keep it in the footer of every page and in any new demo built from this one.

## Map

| Path | What |
|---|---|
| `index.html`, `src/chooser/` | The page that shows the four plans side by side, with the comparison table (page counts come from `sitemap.js`) |
| `public/starter/`, `basic/`, `business/`, `premium/` | One small page each: forwards the old address (and any `#/route`) to the plan's own site |
| `src/chooser/Bar.tsx`, `bar.css` | The phone bottom bar: parts of the page, Start and a More sheet with the four plans |
| `src/shared/data.js` | The made-up shop, plans (`LOOKS`, each with its own site `url`), `CHOOSER_URL` and the plan guide text |
| `src/shared/sitemap.js` | The one list of pages for each plan, the dashboard page and the menus |
| `src/shared/logic.js` | Shop logic, tested in `test/logic.test.mjs` (the tests also check the page counts, menus and plan links) |
| `vite.config.ts`, `recover.ts` | Base `/ArogyaMedico/`, the content security policy tag, font preloads, reload-once on stale files |

## Progress

- 2026-12-30: first version, four looks in one repository.
- 2026-12-30: plans re-cut (5, 12, 19 and 23 pages, dashboards on Business and Premium), then each plan moved into its own repository and site. This repository became the chooser; the old plan addresses forward.
- 2026-12-31: plan cards on the chooser start with a Pexels stock photo (`public/photos/plan-<id>.webp`, 800x500, credits in `PHOTOS.md`). Rule for all five repos: photos are free-licence Pexels stand-ins, cropped and resized to webp, credited in `PHOTOS.md`, with no brand name or logo readable (check name badges and shop signs at 2x), people matched to the sample names, and the footer says the photos are stock images.
- 2026-12-31: each plan card opens its site as a whole (`kit-card` and `stretch`), and the 3D row of the comparison table says what the samples show: Business has no 3D on its home page any more (the owner found it unnecessary for a pharmacy).
- 2026-12-31: leaving for a plan site now feels like opening a new page. The chooser has no routes of its own, so there is no `PageFlow` here. Clicking a plan's Open button (`a.open`, plain left click only) closes a curtain over the page (`.curtain`, the opening screen's ink colour, a transform from the top of the screen, 260 ms, so it works wherever the page is scrolled) and loads the site 270 ms later. Reduced motion, a new-tab click (middle, Ctrl, Cmd, Shift, Alt) and print skip it and follow the link at once. The curtain is `visibility: hidden` until used, so it costs nothing at load. A `pageshow` handler lowers it again when Back restores this page from the back-forward cache. Reaching for a plan button (pointer, focus or touch) adds a `<link rel="prefetch">` for that plan's address, once, for the same site only (all four plan sites share this origin on Pages), so the site is usually in the cache before the click finishes. The four plan sites' own links back to this page are plain links with no transition yet. Checks: tsc, 21 tests, build; curtain checked on a phone (scrolled 521 px), a desktop and with reduced motion, and after Back.
- 2026-12-31: the phone bottom bar, drawn like the one on the four plan sites. `src/chooser/Bar.tsx` and `bar.css` are this page's own version (the plan sites share `tabbar.tsx`, which is built for hash routes and shop contact tiles, so it is not copied here). On a phone (58rem and narrower) a strip fixed to the bottom has Plans, Rules and Compare, which scroll to `#plans`, `#rule` and `#cmp` and light up as you scroll (an `IntersectionObserver` on a band across the middle of the screen; the last part stays lit across a gap), then Start (the accent tab, to the portfolio's Arogya Medico start page where a client picks features) and More. More opens a bottom sheet: the four plans with their prices (each opens its site through the same curtain as the cards), "Pick the features you want" and the portfolio. A tab click scrolls with `scrollIntoView` (smooth unless reduced motion), moves focus to the part and uses `history.replaceState`, so the Back button still leaves the page. Sheet: focus goes to Close, Tab stays inside, Escape, the scrim or a move to a wide screen closes it, focus returns to More, and Back from a plan site (bfcache) closes it. Nothing shows on a wide screen, where the four cards fit, and the bar is hidden in print. The three parts got `id` and `tabIndex={-1}` in `App.tsx`. Checks: tsc, 21 tests, build; no sideways scroll 320 to 2560; five tabs of 44px or more with no clipped label at 320; bar bottom equals the viewport bottom; current part follows the scroll; tab click lands the part at the top with history unchanged; sheet focus, Tab trap, Escape, scrim, plan hrefs, curtain after a plan link; contrast 6.57:1 or more; Playwright WebKit on an iPhone profile; 1440 and 1920 pages pixel-identical to the build before. Main chunk 239 to 244 KB.

## Copyright header

Every source file starts with the copyright notice from LICENSE (`/*! ... */` in ts, tsx, js, mjs and css; an HTML comment in html). Put the same notice at the top of every new file and never remove it.
