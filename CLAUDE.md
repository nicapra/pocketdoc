# PocketDoc — Claude Instructions

## Architecture (as of 2026-09-05 — full redesign via Claude Design)

`index.html` is no longer a plain static page — it's a Claude Design ("DC") canvas export:

- `<script src="./support.js"></script>` loads the DC runtime that interprets the custom `<x-dc>` markup (`sc-if`, `sc-for`, `{{ binding }}` attributes, `onClick="{{ handler }}"`, etc.).
- `_ds/organic-52b62620-07d9-4248-a83f-b5d51e7086fc/` is the "Organic" design-system bundle: `styles.css` (all colors/fonts/spacing as CSS variables — `--color-*`, `--font-*`, `--space-*`, `--radius-*`, `--shadow-*`) and `_ds_bundle.js`. See that folder's `readme.md` for the full system.
- The actual page logic lives in one `<script type="text/x-dc" data-dc-script">` block near the bottom of `index.html`: a `class Component extends DCLogic` with React-style `state`/`setState`, plus plain consts for data (`SUPPLEMENTS`, `RESOURCES`, `BUY`, `MALE_ROWS_RAW`, `FEMALE_ROWS_RAW`).
- Nav is a single top bar (Labs / Supplements / Resources) with client-side routing (`this.state.route`) and a full-bleed circle-wipe transition animation between pages. Home is an interactive radial hub (concentric rings for Labs/Resources/Supplements) instead of the old card grid.
- The "Products" page/nav item was renamed **Resources** on 2026-09-10 — it's meant to hold a broader mix over time (product recs, book recs, PDF downloads, etc.), not just physical products. Internal identifiers were renamed to match: `PRODUCTS` → `RESOURCES`, `goProducts`/`isProducts`/`prodLinkColor` → `goResources`/`isResources`/`resLinkColor`, `prodRingRef`/`prodOpen`/`toggleProd` → `resRingRef`/`resOpen`/`toggleRes`, route string `'products'` → `'resources'`, SVG anchor `pn-ring-prod` → `pn-ring-res`. If you're hunting for something Resources-related in the code, search for `res`/`Resources`, not `prod`.
- The Lab Interpreter is no longer a separate top-level page — it's a collapsible "Beta" panel nested inside the Labs page.
- **`api/interpret.js` and `api/explain.js` are unchanged** — the page still calls them at `/api/interpret` and `/api/explain` with `{ fileBase64, mediaType }`.
- `logo.png` is unchanged (same file as before the redesign).

**The old SYNC-anchor system (`<!-- SYNC:key -->...<!-- /SYNC:key -->` HTML comments) no longer exists anywhere in this file.** There is no Obsidian-note sync flow anymore. To change any content, edit the relevant const/array directly in the `<script type="text/x-dc">` block.

## Where content lives now

| What | Where |
|---|---|
| Hero eyebrow ("A personal health resource") + disclaimer | Inline in the `isHome` block, near the top of the `<x-dc>` markup |
| Labs intro paragraph + "read more" expansion text | Inline in the `isLabs` block |
| Lab data (name, Labcorp code, ICD-10, "why it matters" text, frequency badges) | `MALE_ROWS_RAW` / `FEMALE_ROWS_RAW` arrays — built via the `row(num, name, code, icd, desc, freq)` and `day(label)` helpers |
| Supplements (Top Pick, Alternative, Why I chose this, Dosing, Testing, affiliate link) | `SUPPLEMENTS` array — `{ badge, badgeClass, name, topPick, topPickLink?, topPickLinkNote?, alternative?, why, dosing?, testing?, nickNote? }`. Rendered as compact rows on the Supplements page, full detail in the modal (`suppModalOpen` / `selectedSupp`). |
| Resources (products, and eventually books/PDFs/etc.) | `RESOURCES` array, grouped by `category` |
| Where to Buy (Fullscript/Amazon/TrueMed) | `BUY` array — now lives on the **Supplements** page, not Resources |
| "For Your Doctor" view | Full-screen lightbox (`docOpen`/`docPanel`, `.doc-*` CSS), alphabetical, no branding. Shows test names only by default; Labcorp # and ICD-10 sit behind a subtle "Show codes" toggle (`docCodes`) because doctors' order systems search by test name, not Labcorp number. The PDF follows the same toggle. Per-panel note in `DOC_META`, female cycle-timing hints in `DOC_TIMING`. "Save PDF" builds a one-page PDF in-browser via `buildLabPdf()` (no library). Retest mode (`retestMode`/`skipLabs`, saved in localStorage) hides checked labs from the doctor list and PDF. |
| Lab normal vs optimal ranges (shown when a lab row is expanded) | `RANGES` const, keyed by exact lab name; `opt`/`lab` can be `{ male, female }`. Optimal values come from api/interpret.js, with gaps filled from the Axe/Cole "25 Root-Cause Bloodwork Markers" guide. Keep interpret.js in sync if these change. |

## Notes

- **Nick's own copy (`why`/`dosing`/`testing`/any personal-voice text) must be pasted in exactly as given — no rephrasing, typo fixes, or "cleanup."** He explicitly does not want any trace of AI polish in his writing. Factual corrections (e.g. a misspelled brand/product name that doesn't actually exist) are fine; touching his phrasing or sentence structure is not.
- When porting future Claude Design exports into this repo: copy `index.html`, `support.js`, `logo.png`, and the whole `_ds/<bundle-id>/` folder to the same relative paths — the bundle folder name changes per export, so remove the old one if a new bundle id replaces it (check the `<link>`/`<script>` paths inside the new `index.html` first). Check the exported `github.md` (if present) for a screen map of what changed. Always diff the new export's content (supplements/labs/resources/hero copy) against what's currently live before overwriting — Design exports are sometimes built from a stale content snapshot and can silently drop or alter copy Nick wrote or approved. Go through differences with Nick piece by piece rather than assuming the export is authoritative.
- The old root-level `styles.css` and `script.js` (dead legacy files from the pre-redesign version) have been deleted. Don't recreate them — the live stylesheet is `_ds/organic-.../styles.css`.
