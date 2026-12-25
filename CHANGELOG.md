# Changelog

## v2.6.0 — 2026-12-25
- New: Auto search. Hunter runs up to 56 everyday searches by itself (eight lists, from grocery to electronics, plus your own words) and collects the biggest discounts. Blinkit's search cannot sort by discount, so Hunter reads the first pages of each search and ranks them itself. It stops when Blinkit refuses, and says why.
- New: scan options: one-tap presets (Grocery steals, Biggest discounts, Wider search), discount, price and sort. They are in the scan dialog and on the first screen, for Top discounts, Auto search and Deep scan.
- A typed search now ignores the price filter as well as the minimum discount, unless you choose one for it in the scan dialog.
- The scan dialog keeps its place when you tap an option.
- The search box is wider, so its hint is no longer cut off.

## v2.5.0 — 2026-12-25
- The sidebar is gone, so deals use the full width. Export, self-test and settings open in a pop-up from the new Tools button.

## v2.4.0 — 2026-12-24
- Fixed: typing a product in the search box now searches Blinkit for it. Press Enter or the new Search button. Before, the box only filtered products a scan had already loaded, so it found nothing on a fresh panel.
- Search results show every discount. The minimum-discount filter comes back when you change it or run a normal scan.
- The scan dialog's product box runs the same search, and an empty result says why (blocked, no location, no match).

## Unreleased
- Panel has its own Blinkit look: yellow header, green buttons, large rounded cards. Light and dark themes both updated; features unchanged.

## v2.1.0
- Redesigned the results panel around a compact toolbar with a live match count, more compact product cards, and a separate menu for scan settings and exports.
- Added category and aisle filters, rupee budget bands, brand, unit comparisons, and deal signals such as lowest tracked price. Unit-price sorting compares like units only.

## v2.0.1 — 2026-11-23
- Browser, Telegram and feed scans now use their configured discount minimum when deciding whether to fetch another page.
- When an empty collection falls back to keyword search, later pages continue that search instead of restarting. The bot tracks the fallback separately for each delivery area.
- Failed scans report Blinkit's HTTP status after retries. The bot no longer publishes an empty feed if every aisle failed.
- The userscript now runs on both `blinkit.com` and `www.blinkit.com`, and mobile setup consistently calls the bookmark **Blinkit Deals**.

## v2.0.0 — 2026-11-08
- Fixed (2026-11-09): install button now reads “Blinkit Deals” instead of the generic “PriceDrop Hunter”, so the dragged bookmark is named after this store instead of colliding with every other tool.
- Fixed (2026-11-09): highest-discount items are fetched again — the parser now reads prices keyed `value` / `max` / `text` instead of only `{text}`, and MRP as a plain number or string. Those shapes used to drop the item entirely (no selling price parsed), or parse to 0% off when only the MRP was oddly shaped — and a page whose tail parsed to 0% tripped the 50% discount cutoff, so paging stopped and later pages were never fetched. Same fix in the Telegram bot path (`bot/core.js` price, `bot/platform.js` normalise); covered by `fixtures/sample-high-discount.json`, section 7 of `test-results-tab.js`, and `test/bot-platform.test.js`.
- Fixed (2026-11-09): Telegram bot wiring — the bot now exits 1 (was a silent 0) when `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` are missing on a real run, so a misconfigured scheduled run fails visibly; the workflow now passes `BLINKIT_LOCATIONS` (the bot read it and the README documented it, but Actions never passed it through, so multi-pincode scans silently did nothing) plus optional `MAX_WORKERS` / `MAX_ALERTS` (defaults 2 / 40); the schedule is documented as 03:01–18:31 UTC = 08:31–00:01 IST.
- Fixed (2026-11-09): wrong info corrected — `BLINKIT_LAT` / `BLINKIT_LON` are still required even when `BLINKIT_LOCATIONS` is set (README said “instead”); a full scan takes a few minutes, not “about a minute”; the install page drag step now names the “Blinkit Deals” button (was still “PriceDrop Hunter”), the mobile bookmark is named “Blinkit Deals” (was “PriceDrop”), the stats band reads 129 subcategories & keywords (was “45+”), and the Telegram step says “Send test” (the real button label). The Testing section now states the real check counts (42 results-tab, 10 bot-platform).

- Full catalogue: 28 Blinkit collections (top 3 subcategories each) plus 8 keyword groups (was 3 collections); subcategory lists refreshable live from `POST /v1/layout/listing`.
- Blank-results fix: empty scans now report the cause (no delivery location, HTTP 403 block, rate limit, server error) with a fetched-count status line, instead of an empty grid.
- Second fetch shape: a collection that returns nothing is retried once as a keyword search (`/v1/layout/search`) for the subcategory name.
- Full `listing_widgets` request body (collection filters/properties, snippet types, totals) and exact search field types (`page_index`/`offset`/`limit` as numbers, `oos_visibility` as `"true"`).
- Discount-cutoff paging: stops once a page is short or its tail falls below 50% off (or is all sold out); default depth 2 pages per category (max 5).
- In-browser Self-test button (parser, cutoff, fallback, error messages, paging) — same checks as `node test-results-tab.js`.
- JSON export alongside CSV; `test-results-tab.js` regression test (70-item fixture → 70 cards) and `test/bot-platform.test.js` (bot fetch layer).
- Bot: full listing body and cutoff, empty-collection search fallback, and multi-pincode scanning via `BLINKIT_LOCATIONS` (results merged, deduped by id; a failing location is skipped); Atta / Chips / Baby Care collections added to `bot/config.json`.
