# Dompetara feature checklist

Reviewed: 2026-10-08. Checked items are implemented; unchecked items remain. Verification notes state what has been tested.

Design requirement: mobile first, then tablet, then desktop. Every feature must remain usable at each size, verified by rendering the affected views. This rule is recorded in `AGENTS.md`.

## Already working

- [x] Phone/browser Back closes the topmost open dialog, confirmation, or sheet without changing the URL. Ordinary dismissal removes temporary history entries and preserves pending-save guards. Verified with isolated browser regressions and the real app in English/Indonesian at phone, tablet, desktop, and short viewport sizes, including nested confirmation, X/Cancel/Escape/Save cleanup, pending-save dismissal, and focus restoration.

- [x] English/Indonesian translations with unchanged URLs, browser language detection, a first-time account language prompt, and a saved language setting. Matching dictionaries and UI-copy coverage are checked automatically; both languages were rendered at phone, tablet, desktop, and short viewport sizes using an isolated local database. Apply the new preferences migration before deployment.

- [x] Google sign-in through Better Auth, with Supabase Postgres persistence. Login and persistence confirmed by the user.
- [x] Private ledger per signed-in user; authenticated server routes scope operations to that user.
- [x] Create, edit, and delete manual income and expenses.
- [x] Transaction history with selected-period income, expenses, and a clearly labeled current balance.
- [x] Named wallets for bank accounts, cash, and e-wallets such as GoPay.
- [x] Wallet opening balances and balance corrections recorded separately from income and expenses.
- [x] Same-currency and cross-currency transfers with explicit source/destination currencies and editable exchange rates. Manually entering sent and received amounts calculates the effective rate while preserving both actual amounts.
- [x] Optional source/destination service fees saved as linked Admin fees expenses; transfer edits/deletion update both atomically, and reports count fees as spending.
- [x] Shared Supabase Postgres exchange-rate cache using ECB data through Frankfurter, with a protected weekday refresh cron, ETag/304 validation, and manual fallback. Saved transfers retain their applied rate/source/date.
- [x] IDR, USD, and CAD balances kept separately; exact amounts stored as integer minor units.
- [x] Current balance defaults to an IDR equivalent across all wallets; changing the currency recalculates the combined estimate and native-currency breakdown using cached ECB rates. Native balances remain unchanged. Missing rates prevent partial totals, with retry available; stale rates are labeled.
- [x] Income and expense category management, preserving category names in transaction history.
- [x] Month/custom date selection and currency selection for summaries and reports. Transaction history includes all currencies for the selected period.
- [x] Expense category pie chart using the shadcn Chart container and Recharts, with visible category names, exact amounts, and percentages. Daily and monthly spending history charts are also available.
- [x] Version checks reject conflicting saves instead of overwriting another tab's changes.
- [x] Database migrations, public API table permissions, ledger RLS, and a runnable live database check.

## Design system preview

- [x] Category action visibility on 2026-10-11: outlined shadcn buttons and plus icons distinguish manual/suggested category creation from the modal surface. Verified i18n, TypeScript, targeted ESLint, and both-language/light-dark editor renders at 320×568, 390×844, 568×320, 768×1024, and 1440×900, including 44px targets, keyboard activation, new-category input focus, and return to existing categories.

- [x] Monochrome foundation on 2026-10-11: grayscale neutrals, pure black dark canvas, near-black cards/sidebar, charcoal secondary and elevated surfaces, separate selection and brand-accent roles, and explicit chart roles. Expanded the style guide with selection/elevation specimens and the complete role table; updated English/Indonesian guidance and development documentation. Verified contrast, shade ordering, i18n, TypeScript, targeted ESLint, and both-language style-guide renders at phone, tablet, desktop, and short viewport sizes, with keyboard focus and no browser console errors. Full theme browser checks also passed for both languages/themes across pages and editors, including system changes, saved preferences, reload, and cross-tab synchronization.

- [x] Development-only `/style-guide` with shared light/dark semantic palettes, Geist typography, spacing, accessibility guidance, and existing shadcn control specimens.
- [x] English and Indonesian translations using the existing locale flow.
- [x] Six fixed 100–900 shade scales with 54 swatches, base-shade labels, HEX/HSL references, and shared light/dark role mappings. Verified shade ordering, luminance progression, HSL conversion, selected role contrast, translated labels, and renders in both languages at phone, tablet, desktop, and short viewport sizes on 2026-10-09.
- [x] Replaced the repeated theme role lists with one nine-row light/dark mapping table. Kept all internal roles. Verified translations, palette tests, TypeScript, targeted lint, accessible table headers, and both-language Chromium renders without horizontal overflow at phone, tablet, desktop, and short viewport sizes on 2026-10-09.
- [x] Refined the proposal against the supplied Refactoring UI color, hierarchy, and spacing chapters: richer dark accents, deep brand green with white button text, a fixed hover shade, explicit hierarchy guidance, and grouped label/input spacing. Rechecked contrast (including hover), i18n, TypeScript, targeted lint, and both languages at phone, tablet, desktop, and short viewport sizes on 2026-10-09.
- [x] Verified on 2026-10-09: `pnpm test:i18n`, `pnpm test:design-system`, TypeScript, targeted ESLint, and diff whitespace checks. Contrast checks cover text, semantic colors, input boundaries, and focus indicators; route and metadata guards are exercised in development, production, and test environments with framework dependencies stubbed.
- [x] Chromium render checks in both languages at 320×568, 390×844, 768×1024, 1440×900, and 568×320; no page-wide horizontal overflow. Checked 44px enabled control targets, 16px input text, long input content, keyboard focus, and browser errors.
- [x] Applied the palette throughout the app, shadcn controls, charts, sign-in, and icon gallery; added the header toggle and Light, Dark, and System preferences saved per browser/device.
- [x] Theme verification on 2026-10-09: `pnpm test`, `pnpm test:theme:browser`, i18n, TypeScript, full ESLint, and production build passed. Both themes and languages fit all five viewports across pages and editors, with long fixture content, keyboard toggle, system changes, saved preferences, reload, cross-tab sync, and readable chart axis labels.
- [x] Production build and HTTP verification on 2026-10-09: `/style-guide` returns 404; persisted dark appearance is applied before hydration.
- [x] Theme toggle shows the current sun/moon state and animates switching with a brief gold/blue glow; reduced motion uses a color pulse. Verified initial stillness, color reset, keyboard interaction, translations, responsive targets, TypeScript, lint, and dedicated browser checks on 2026-10-09.
- [x] Balanced the icon animation at 1.35s total, with movement settling before a smooth color fade, with an explicit foreground endpoint for both icons. Browser regression checks verify an intermediate color before settling in both themes/locales and reduced-motion mode on 2026-10-09.
- [x] Dark canvas, cards, tables, borders, and secondary surfaces use darker charcoal neutrals with less green tint. Rechecked contrast, shade ordering, and both-language Chromium layouts across all five viewport sizes on 2026-10-09.
- [x] Stabilized the theme toggle’s initial disabled markup inside workspace tabs using Base UI’s `focusableWhenDisabled`. Verified server markup and 24 Transactions reloads across both themes/languages at phone and desktop sizes without hydration warnings; added reload coverage to the browser suite. Toggle animation checks, i18n, TypeScript, targeted ESLint, and production build passed on 2026-10-09.
- [ ] Safari and real-device rendering.

## Remaining original requirements

### 0. Mobile-first layout

- [x] Start with a usable single-column phone layout, adding tablet and desktop layouts as space allows.
- [x] Give transaction history a readable phone layout with amounts and actions visible, without squeezed table columns or page-wide horizontal scrolling.
- [x] Keep navigation usable on narrow phones without clipping or overflow: floating shadcn Tabs below 768px switch sections directly, with bottom padding for the bar and safe area. Tablet uses a left-side Sheet; desktop has an expanded sidebar that collapses to an icon rail.
- [x] Adapt summary cards, wallet cards, and transaction history to tablet space. Navigation uses a Sheet from 768px to 1199px and a desktop sidebar at 1200px and above.
- [x] Keep action buttons, filters, dialog close buttons, and category removal controls comfortably tappable; target at least 44 × 44 CSS pixels for primary touch controls.
- [x] Keep forms readable on phones, with appropriate input sizes and dialogs that scroll while keeping actions reachable.
- [x] Verify short viewports and landscape, including scrolling to dialog actions, saving edits, Escape dismissal, outside-click dismissal, and restored focus.
- [ ] Verify text enlargement, Safari, and the on-screen keyboard on real devices.
- [x] Verify every tab, sign-in, and all editors at 320px and 390px phone widths, 768px tablet width, and 1024px/1440px desktop widths.
- [x] Apply mobile-first checks to receipt upload and review at eight viewport sizes, including short landscape and long item names. Saved insights still require their own checks.

Before the layout fix, a rendered audit on 2026-10-01 used local Chromium with a temporary account and persisted sample ledger, removed afterward:

| Size | Findings |
| --- | --- |
| Phone, 320px | Transactions expanded the page to 474px; navigation overflowed, and other tabs expanded to 343–345px. |
| Phone, 390px | Transactions expanded the page to 474px; titles wrapped into one-letter-wide columns. Wallet, report, and settings fit the page width. |
| Tablet, 768px | No page overflow, but the desktop sidebar left transactions cramped and summary amounts broke across lines. |
| Desktop, 1024px/1440px | No page overflow in the tested tabs and editors; the 1440px transaction layout was readable. |

Before the fix, transaction Edit was approximately 19 × 17px, category removal 14 × 14px, and dialog Close 24 × 24px.

After the fix, `pnpm test:responsive` passed at 320×568, 390×844, 768×1024, 844×390, 1024×768, 1200×800, and 1440×900. All tabs and editors fit without horizontal overflow, controls met the 44px target, and form inputs used at least 16px text. Long wallet/category/transaction names and large amounts were included. Dialog saves and dismissal worked; no JavaScript page errors occurred. Temporary test data was deleted afterward. Real-device keyboard, text enlargement, and Safari checks remain unverified.

### 1. Reports and date ranges

- [x] Add an expense category pie chart with amounts, percentages, and an accessible legend.
- [x] Add a spending history graph with daily totals within a period and monthly totals across history.
- [x] Add custom start/end date filters alongside the existing month filter.
- [x] Use the same selected period for transaction history, income/expense totals, category breakdown, and daily charts. Monthly history is explicitly labeled All history.
- [x] Keep currencies separate and exclude transfers, opening balances, and corrections from spending charts. Linked service fees count as expenses.
- [x] Label current balance clearly when a historical period is selected. It includes all recorded transactions; a separate period-end balance is deferred.
- [x] Handle empty periods, single-category periods, and month/date boundaries correctly.

Balance and boundary verification (2026-10-01): `pnpm test` covers fixed UTC instants in UTC, Asia/Jakarta, and America/New_York, 23/25-hour DST days, inclusive midnight endpoints, leap years, and years 0001/9999. Report browser checks passed at all seven sizes with same-day ranges, zero totals in empty periods, and current balances preserved across historical selections. Lint, TypeScript, and the production build passed.

Spending history verification (2026-10-01): domain checks cover sorted daily/monthly totals, fee inclusion, excluded transfers/corrections, and currency isolation. `RESPONSIVE_SCOPE=reports pnpm test:responsive` passed at all seven sizes, including exact visible amounts, single-day/month data, empty periods, custom ranges, and the independent all-history chart. Zero-spending buckets are omitted with an explicit caption. Lint and TypeScript passed.

Date range verification (2026-10-01): production `pnpm test:responsive` passed at all seven sizes, including custom ranges across months, matching totals/category breakdown/history, invalid-range preservation, and existing editor/transfer persistence checks. Report domain checks passed in Asia/Jakarta and America/New_York; lint, TypeScript, production build, and live database checks passed. Dates retain device-timezone behavior.

Pie chart verification: `pnpm test:responsive` passed against both development and production servers at all seven viewport sizes listed above. Checks cover the chart's accessible name, visible semantic category breakdown, exact amounts, tiny nonzero percentages, long labels, month/currency filtering, excluded transfers/corrections, and single/empty periods. The pie has no animation or hover-only information. Lint, TypeScript, ledger checks, and the production build passed. Real-device screen-reader and Safari verification remains outstanding.

### 2. Screenshot and receipt import

- [x] Implement upfront OCR (`glm-ocr` plus text-only `glm-4.6v-flash` structuring) or direct AI (`glm-4.6v-flash`) selection using server API calls.
- [x] Keep credentials out of browser responses and logs; document `ZAI_API_KEY` setup and show a useful error when it is missing.
- [x] Accept JPEG/PNG uploads with browser resizing and server-side decoded file type, pixel count and size validation.
- [x] Validate extracted merchant, date/time, currency, items, quantities, prices, discounts, tax/fees and total using Zod; missing values stay null.
- [x] Suggest an existing expense category with a reason, or a new category that the user can rename and confirm. Save new categories atomically with the reviewed expense, reusing equivalent existing names. Category suggestions remain editable.
- [x] Detect the visible payment source and preselect a unique matching wallet in the charged currency; keep selection editable and require manual choice for unknown or ambiguous accounts.
- [x] Use the displayed bank debit in its charged currency, including IDR fractions; do not reconstruct foreign prices or debit a USD wallet for a converted IDR payment.
- [x] Allow notes on receipt and ordinary transactions using the existing description field; preserve notes in edits and exports for future AI summaries.
- [x] Add categories directly inside manual income/expense and receipt-review modals. Create the category with the saved transaction, reuse existing names case-insensitively, and preserve the existing selection when switching back. Receipt extraction can suggest a new category for the user to confirm or rename.
- [x] Show an editable review with the original image; flag missing or uncertain values before saving.
- [x] Offer total-only saving or structured receipt items linked to one saved expense.
- [x] Reconcile exact item totals and signed adjustments with the final charge; require normalized decimal amounts before existing money validation.
- [x] Save one confirmed expense without counting its items as additional wallet charges.
- [x] Require explicit spending confirmation for payment screenshots; direct users to a transfer for their own wallet movements.
- [x] Prevent duplicate saves using durable import IDs and image fingerprints, including retries after deletion. Different photos of the same receipt are not guaranteed duplicates.
- [x] Preserve review drafts after failed saves or version conflicts; use the existing explicit reload/review/retry flow.
- [x] Preserve receipt details when editing, deleting and exporting transactions.
- [x] Verify live account access to GLM-OCR and GLM-4.6V-Flash with the supplied receipt samples.
- [ ] Improve extraction accuracy on wrapped/blurry item rows and category suggestions; live checks expose errors that still require review.

Receipt import verification (2026-10-02): lint, TypeScript, domain/provider tests, production build, live database checks, and the complete production responsive suite passed at all eight viewport sizes. Browser checks cover upfront OCR/AI selection, missing-key errors, editable review, exact item/adjustment reconciliation, one wallet charge, payment confirmation, conflict recovery with drafts retained, duplicate retry protection, reload persistence, and deletion. Phone, short-landscape, tablet, and desktop screenshots were inspected. Provider calls were mocked; live extraction accuracy remains pending the API key. Temporary test accounts were removed, including the stale synthetic account left by the interrupted run.

Category and note verification (2026-10-02): lint, TypeScript, domain/provider checks and production build passed. Targeted production browser checks passed at all eight sizes for existing-category suggestions, confirmed new-category creation, receipt notes, note persistence after reload, and ordinary transaction notes. Domain checks cover case-insensitive category reuse, atomic creation/retry behavior, failed-save isolation and exported notes. Model output was mocked; live suggestion quality still awaits the API key.

Inline category verification (2026-10-03): category and note spacing corrected; manual income/expense and receipt review share one category control with an Add category action. Lint, TypeScript, domain/provider tests and production build passed. Targeted browser checks passed at eight viewport sizes, covering long names, short screens, cancellation without writes, preservation of the existing selection, income/expense category creation, notes and reload persistence, plus receipt suggestions and confirmation. Phone, tablet and desktop screenshots were inspected; temporary test data was removed. Extraction was mocked for UI verification. Deployed to production and verified the new modal controls with the signed-in account, cancelling without saving.

Live provider verification (2026-10-02): both services accepted the configured key. Tested all five supplied images through OCR and direct AI, then repeated selected calls after fixes. Correct final amounts were observed for Solaria (IDR 191,000), Dapur Solo (137,445), Bosscha (187,000), Bebek (103,500), and GoPay (102,000). Fixed the OCR data-URI upload contract, normalized unambiguous grouped amount strings and printed seconds through Zod, and excluded subtotal/pre-rounding summary rows from provider adjustments. OCR Dapur Solo and Bosscha item details reconciled; direct AI Bosscha reconciled after normalization. Solaria and blurry Bebek item details were inaccurate and blocked by reconciliation. GoPay OCR was classified as payment with no items. Direct AI GoPay also returned an invalid schema response that validation rejected. Some calls returned provider 429 overload errors, and category suggestions sometimes forced restaurant meals into Shopping when dining was absent. Accurate totals do not establish accurate receipt numbers, items, dates or categories. These were direct calls through the server extraction function, without ledger writes or layout checks.

Additional screenshot cases (2026-10-03): all seven original PNGs and local expected amounts are preserved in gitignored `tests/receipt-images/`. Added a reusable optional live-check command plus mocked provider checks for BCA matching, invented IDs, currency mismatch, and the fractional IDR OpenAI debit. Repeated live OCR and AI checks both returned Shopee IDR 81,200 and BCA, and OpenAI IDR 202,177.34 with manual wallet choice and pending warnings. Shopee extraction still inferred unsupported date/time and was inconsistent on hidden discounts; review remains essential. No live calls saved ledger entries. Lint, TypeScript, domain/provider checks and production build passed. Targeted receipt browser checks passed at all eight sizes, including BCA preselection, manual override, and saving exactly 20217734 minor units in IDR from the selected bank wallet; screenshots were inspected at phone, tablet and desktop sizes. Temporary test accounts were removed.

Shopee timeline verification (2026-10-03): replaced the ignored Shopee original with the expanded screenshot. Extraction now prefers the payment phase (Waktu Pembayaran) and leaves an order timeline date/time unknown if the payment timestamp cannot be read. Live OCR and direct AI both returned 2026-09-28 at 13:26, IDR 81,200 and BCA. The live check now asserts the expected payment date/time; lint, TypeScript and mocked provider checks passed. Direct AI item details still needed correction. No UI changes or layout tests were needed.

### 3. Saved daily AI spending insights

- [ ] Analyze month-to-date spending by category, highlighting the largest expenses and practical opportunities to reduce or postpone spending.
- [ ] Base advice and savings estimates on recorded amounts; explain when there is insufficient history.
- [ ] Save each day's analysis with its date, covered period, currency, source totals, generation time, and model identity.
- [ ] Show saved analyses and their history in the report area.
- [ ] Define when an analysis is generated: on demand, first visit of the day, or an automatic daily schedule.
- [ ] Avoid duplicate daily records and repeated charges for unchanged inputs; show when a saved analysis is stale after ledger edits.
- [ ] Scope saved analyses to the authenticated user and use the same timezone rules as reports.

## Design components

Replaced the native/custom controls on 2026-10-01 using the existing shadcn Base UI preset. The green palette and mobile-first layouts remain, with shared 44px controls, 16px form text, readable muted text, and reduced-motion support. UI primitives export one component per file; unused generated primitives were removed.

| UI element | Current component and feature location |
| --- | --- |
| Wallet, source/destination wallet, currency, category, and category type | shadcn Select composed by `ledger/components/shared/ledger-select.tsx`; form values retain their field names and required validation. Long option labels wrap inside the popup. |
| Period / month / custom dates | shadcn Select, Popover, Button, Input, and Label composed by `ledger/components/filters/period-picker.tsx` and `month-picker.tsx`. Choose a month or apply inclusive start/end dates; invalid ranges preserve the last applied period. |
| Transaction date and time | shadcn Calendar + Popover and a time Input in `ledger/components/editor/date-time-field.tsx`; local date/time semantics are retained. |
| Wallet/category names, title, amounts, balances, description, and labels | shadcn Input, Textarea, and Label in `wallet-fields.tsx`, `entry-fields.tsx`, and `categories-settings.tsx`. Transfer help text is associated with its input separately from the label. |
| Wallet and transaction editors | shadcn Dialog in `ledger/components/editor/editor-form.tsx`; scrollable body, sticky heading/actions, Escape/outside dismissal, pending guards, and restored focus. |
| Transaction/category removal | shadcn AlertDialog composed by `ledger/components/shared/confirmation-dialog.tsx`; cancel preserves data, errors remain visible, and the dialog closes after a successful save. Browser `confirm()` calls are removed. |
| Income / expense / transfer switch | shadcn Tabs in `ledger/components/editor/entry-fields.tsx`. |
| Income and expense category pills | Rounded shadcn Badge with a 44px remove Button in `ledger/components/settings/categories-settings.tsx`. |
| All actions, including Google sign-in, sign-out, balance corrections, and add-wallet tile | shadcn Button throughout ledger views and `auth/sign-in-form.tsx`. |
| Summary, wallet, report, transaction, and settings panels | shadcn Card in the respective views; preserve single-column phone and wider-screen grids. |
| Converted current balance | shadcn Card, Skeleton, Alert, and retry Button in `ledger/components/shared/current-balance-card.tsx`; native totals and selected-currency equivalents remain visible with the cached reference date. Income/expense summaries retain their original currency filter. |
| Transaction history | shadcn Table primitives, with explicit table semantics and the existing readable phone row layout. Table styles are scoped so Calendar is unaffected. |
| Transaction kind markers, transaction count, and private-ledger status | shadcn Badge. |
| Workspace routes | Server-rendered `/transactions`, `/wallet`, `/report`, and `/settings`; `/` redirects to transactions. Next.js links keep the shared shell mounted, preserve refresh/history navigation, and animate page content with reduced-motion support. Initial ledger data is read on the server; subsequent saves update the shared client state. Device timezone is saved for later server renders. |
| Transaction pagination | shadcn Pagination and Button with Next.js links render 20 rows per page. `?page=` survives refresh and browser history; invalid or out-of-range values are safely clamped, and changing the period resets to page one. Equal timestamps are ordered consistently across edits. |
| Workspace navigation | Floating shadcn Tabs below 768px: History (Transactions), Wallet, Report, and Settings switch directly and return to the section top. The compact 56px bar shows an icon beside only the active label; icons animate between zero and full width, and the Base UI indicator slides with CSS transitions. Both respect reduced motion. Bottom padding reserves 80px plus the safe area. shadcn SidebarProvider, Sidebar, Header/Content/Footer, and SidebarTrigger provide a left-side Sheet on tablet and a desktop sidebar that collapses to a 72px icon rail, with its expand/collapse toggle inside the header. Tabs use horizontal keyboard navigation on phones and vertical navigation at wider sizes. Selecting a tablet section closes the Sheet and restores focus to the menu button. |
| Profile initial and divider | shadcn Avatar/Fallback and Separator in `ledger/components/navigation/sidebar.tsx`. |
| Errors, loading, pending, and empty states | shadcn Alert, Skeleton, Spinner, and Empty in ledger views and sign-in. |
| Expense pie and spending history | shadcn Chart container and Recharts; category, daily, and monthly amount lists and captions remain accessible without hover. Monthly history is labeled All history. |
| Ledger exports | shadcn Card, Button, Spinner, and Alert in `ledger/components/settings/export-settings.tsx`; download a complete JSON backup or CSV transaction history from the latest authenticated ledger. |

Remaining custom markup is intentional: responsive page/sidebar layout, branding, headings, help text, privacy notes, footer, ordinary borders, and the semantic chart breakdown. The month picker is a feature composition of shadcn primitives. Time and number fields use browser input behavior inside shadcn Input. There are no visible raw buttons, selects, text inputs, textareas, native editor dialogs, or browser confirmation calls in feature views; hidden form values remain plain HTML.

Verification: `pnpm test:responsive` passed against development and production servers at all seven viewport sizes listed above. It checks open selects, month picker, Calendar, and AlertDialogs as well as all tabs and editors. It covers compact desktop navigation, keyboard selection, date navigation, focus restoration, required transfer wallets, category saves/removals, transaction edits, and cross-currency transfer saves. Transfer checks cover source/destination fees, fee spending reports, atomic edits/deletion, cached/manual rate snapshots, missing-cache fallback, and CAD 159.33 → IDR 2,000,000 with exact amounts preserved through edits and reloads. Ordinary transfer operations leave the shared rate cache unchanged. Lint, TypeScript, domain/database checks, and the production build passed. The linked Supabase migration, protected refresh function, named weekday cron, initial cache, and a real conditional HTTP 304 refresh were verified; unauthorized refresh requests were rejected. Test accounts and ledgers are removed afterward. Real-device keyboard, screen-reader, Safari, and text-enlargement checks remain outstanding.

Export verification (2026-10-01): `pnpm test` passed for complete JSON snapshots, exact minor-unit amounts, transfer/rate/fee preservation, empty ledgers, quoted multiline CSV, and formula-like text escaping. The final production `pnpm test:responsive` passed at all seven sizes with actual JSON/CSV downloads, latest-data refetches, failure/retry handling without partial downloads, authenticated reads, and unchanged ledger data/version after export. Existing transaction edits and transfer/fee saves, reloads, and deletions also passed. Lint, TypeScript, and production build passed; live database checks passed during this work. Temporary test accounts and ledgers were removed. Real-device Safari, keyboard, text-enlargement, and screen-reader checks remain outstanding.

Sidebar verification (2026-10-01): navigation/report checks passed against development and the complete `pnpm test:responsive` passed against production at all seven viewport sizes. Checks cover the mobile Sheet, vertical keyboard navigation, focus trapping/restoration, section selection, Escape/close-button/outside dismissal, resizing across the desktop breakpoint, and desktop collapse reclaiming workspace width. Existing editors, exports, persistence, and transfer/fee flows passed. Phone, tablet, short landscape, and expanded/collapsed desktop screenshots were inspected. Lint, TypeScript, domain checks, and production build passed; temporary test accounts and ledgers were removed. Real-device Safari, keyboard, text-enlargement, and screen-reader checks remain outstanding.

Floating navigation verification (2026-10-01): the full production `pnpm test:responsive` passed at 320×568, 390×844, 568×320, 768×1024, 844×390, 1024×768, 1200×800, and 1440×900 with compact direct phone navigation, scroll-to-top behavior, and final content/footer clearing the bar in every section. Existing editors, exports, persistence, and transfer/fee flows passed. After adding icon width animations, the production navigation/report checks passed again at all eight sizes, verifying collapsed inactive icons, expanded active icons, indicator alignment, reduced motion, tablet Sheet behavior, and desktop collapse. Phone, short landscape, tablet, and desktop screenshots were inspected. Lint, TypeScript, domain checks, and production build passed. Temporary accounts and ledgers were removed. Real-device Safari and screen-reader checks remain outstanding.

Desktop icon rail verification (2026-10-01): production navigation/report checks passed at all eight sizes. Desktop collapse keeps all four section buttons accessible in a 72px rail; the internal toggle expands with the keyboard and restores labels/profile details. Expanded and collapsed desktop screenshots were inspected, and phone navigation and tablet Sheet checks passed. Lint, TypeScript, and production build passed. Temporary test accounts and ledgers were removed.

Converted balance verification (2026-10-01): lint, TypeScript, all domain tests, production build, and the full production `pnpm test:responsive` passed. Checks cover all eight sizes and all three target currencies, exact native totals and converted equivalents, missing-rate retry, stale-rate labels, unchanged ledger/version and shared cache, and balances independent of report dates. Domain checks also cover negative/zero balances, rounding to zero, mixed reference dates, invalid rates, and overflow. Existing editors, exports, transfers, linked fees, reloads, and sidebar navigation passed. Phone and desktop screenshots were inspected; temporary test accounts and ledgers were removed. Real-device Safari and screen-reader checks remain outstanding.

Routing and pagination verification (2026-10-01): lint, TypeScript, domain checks, production build, and the complete production responsive suite passed at all eight sizes. Authenticated HTML and JavaScript-disabled browsers render all four pages. Checks cover the default redirect, persistent navigation during soft route changes, refresh, Back/Forward, 20-row limits, page URLs, edits without timestamp/order drift, last-page controls, and period resets. Existing balances, reports, exports, editors, transfers, and linked fees passed. Phone, short landscape, and desktop screenshots were inspected; temporary test accounts and ledgers were removed.

Component organization verification (2026-10-01): lint, TypeScript, domain tests, and production build passed after the moves. Production navigation/report browser checks passed again at all eight sizes, including server-rendered HTML, refresh/history navigation, pagination edits, currency conversion, all sections, and responsive controls.

Conflict recovery verification (2026-10-02): lint, TypeScript, domain tests, production build, live database checks, and the complete production responsive suite passed at all eight sizes. Browser checks cover real stale-version rejection, failed reload/retry, repeated conflicts, preserved transaction/wallet/transfer/category drafts, recovery inside delete confirmations, explicit save after review, other-tab changes retained after retry, and reload persistence. Reloading does not write data or increment the ledger version. Phone, short landscape, tablet, and desktop recovery screenshots were inspected; temporary test accounts and ledgers were removed. The browser test receipt/report fixture now anchors its date to Asia/Jakarta to avoid a UTC-midnight mismatch.

Component organization: ledger UI lives in `components/layout`, `navigation`, `transactions`, `wallets`, `reports`, `settings`, `filters`, `editor`, and `shared`. Sign-in UI lives in `auth/components`. shadcn primitives remain in `src/components/ui/`; routing stays in `src/app/`, and domain/API/hooks stay in their feature roots.

## Decisions needed before the relevant feature

- [ ] AI access: identify the actual GLM/ChatGPT plan or API credentials available, then verify the supported integration. Do not assume subscription credit and API credit are interchangeable.
- [ ] Receipt categories: one category per receipt initially, or item-level splits across categories?
- [x] Image retention: optional private storage on confirmation; owner-only viewing, independent removal, transaction/account deletion, and durable cleanup retries. Production requires the new migration, private bucket, and server storage/cron credentials.
- [ ] Daily insights: choose the generation trigger and whether regenerating a day replaces the previous analysis or keeps revisions.
- [ ] Timezone: retain current device-timezone behavior or use a fixed timezone such as Asia/Jakarta for reports and daily insights?
- [ ] Personal access: allow a private ledger for any Google account, as today, or restrict sign-in to your own account?

## Additional improvements worth considering

These extend the original request and are optional.

- [x] Search transactions and filter by wallet, category, type, and currency. Filters apply within the selected period, persist in the URL, reset pagination when applied, and match either side of transfers.
- [ ] Add a reason and optional effective date to balance corrections so later reconciliation is understandable.
- [ ] Archive wallets without losing their history.
- [x] Export CSV/JSON for backups. JSON preserves the complete ledger; CSV includes all transactions, exact minor-unit amounts, transfer destinations/rates, and linked fees.
- [ ] Validate any future restore/import before changing balances.
- [ ] Add budget targets or recurring transaction reminders if the basic reports and AI advice are not enough.
- [x] Let users reload the latest ledger after a version conflict while preserving their unsaved form values. Reloading fetches current data without refreshing the page; saves remain blocked until reload succeeds, and the user reviews and retries explicitly. Recovery is available in transaction/wallet editors, category settings, and delete confirmations.
- [x] Configure the production Google callback, app URL, server secrets, and database connection; verify Google login and persistence there.
- [x] Paginate transaction history at 20 rows per page, with the page in the URL.
- [x] Give each section its own server-rendered route: `/transactions` (default), `/wallet`, `/report`, and `/settings`. Refresh and browser history retain the route; shared navigation and mobile animations persist.
- [x] Store transactions, wallets, user-owned categories, and receipt import deduplication in separate tables. Use indexed SQL filtering, 20-row database pagination, and report aggregates; retain flexible receipt metadata in JSONB and the original ledger as an immutable cutover snapshot.

## Suggested implementation order

1. Completed: phone layout, then tablet and desktop verification.
2. Completed: reports, custom date ranges, balance labeling, and JSON/CSV export.
3. Resolve AI access, then build image upload → extraction → review → confirmed save.
4. Add saved daily insights using the same reporting totals and chosen AI provider.
5. Choose optional improvements based on actual use.

## Acceptance checks for the new work

- [x] Complete reports/date ranges/exports on a narrow phone first, then verify tablet and desktop layouts without page overflow or inaccessible controls. Apply these checks again to future AI features.
- [x] A representative receipt with mocked extraction saves the correct total, wallet, currency, date, and items; a retry does not charge the wallet twice. Live access is verified; item accuracy and category quality limitations are recorded below.
- [x] Charts and totals agree across month boundaries and custom ranges, including currencies, transfers, and corrections.
- [x] JSON/CSV exports include all dates and currencies, fetch the latest saved ledger, handle failures/retries, and leave balances and ledger versions unchanged.
- [ ] Saved daily insights survive reloads and cannot be accessed by another signed-in user.
- [ ] Existing manual transactions, Google login, and database persistence still work after each feature.

## Production deployment (2026-10-03)

Speed Insights verification (2026-10-09): installed `@vercel/speed-insights` 2.0.0 and mounted the Next.js integration once in the root layout. Production build (including i18n), lint and TypeScript passed. Browser verification confirmed the SDK script is injected with `/sign-in` route tracking; its Vercel-hosted endpoint is unavailable on the plain local production server. The existing Vercel project reports `speedInsights.hasData: false`, and the production LCP sample query over seven days returns empty data. Committed and deployed to production on 2026-10-09; the live SDK initialized with route tracking. Visitor metrics require real traffic.

- [x] Create and link `personal-ledger`; transferred from the work account to personal account `sulthanqintara@gmail.com` (scope `msulthanqs-projects`) on 2026-10-03, preserving production URL: https://personal-ledger-inky-alpha.vercel.app.
- [x] Configure production credentials and authentication origin; enable the pinned pnpm version with Corepack.
- [x] Verify deployment uploads exclude environment files, personal receipt images and local worktrees.
- [x] Complete cloud build and production endpoint, authentication, database read/write, persistence and live OCR checks using temporary accounts; remove test data afterward.
- [x] Register the production Google OAuth callback on `NextJS-personal-ledger` in Google Cloud project `personal-ledger-510306` under `sulthanqintara@gmail.com`, preserving localhost. Verified real Google sign-in returns to `/transactions` with the correct account and authenticated ledger access (HTTP 200).
- [x] Connect `sulthanqintara/dompetara` through the personal account's existing GitHub integration, with production branch `main`. Update local CLI authentication and project linking to the personal scope. Current deployed workspace changes remain uncommitted; future Git deployments use pushed commits.

Transaction history verification (2026-10-05): opening balances and corrections use a scale icon, separate from income/expense arrows. Search and wallet/category/type/currency filters persist in URLs and are applied before pagination. Domain checks cover combined filters, notes, destination wallets/currencies, historical categories, malformed parameters and page clamping. Lint, TypeScript, domain tests and the production build passed. `RESPONSIVE_SCOPE=filters pnpm test:responsive` passed at all eight sizes, including long content, refresh, filtered pagination, reset on Apply, empty results, and 200 ms shadcn dialog/dropdown animations with restored focus. Rebased onto the newer compact history and account/action menus, preserving their layouts and branding; the shared dropdown now animates both the plus menu and top-right account menu. Phone, tablet and desktop screenshots were inspected; temporary test data was removed.

Mobile transaction menu verification (2026-10-05): below 768px, opening the plus menu dims the background by 25% and rotates the icon into an X; button, outside tap, Escape and selection restore it. Tablet/desktop menus retain the plus and have no dimming. TypeScript, lint, production build and responsive checks at all eight sizes passed; phone/tablet/desktop screenshots were inspected and temporary test data removed.

Database pooling verification (2026-10-09): production `DATABASE_URL` was changed to Supabase transaction mode on port 6543. The runtime now uses `pg` with Vercel pool lifecycle integration, two connections per instance, five-second idle cleanup, verified Supabase TLS, and a production session-mode guard. Better Auth errors are routed through the safe logger to suppress raw session/query parameters. Full tests, i18n, TypeScript, lint and production build passed. Live checks passed with 20 independent verified-TLS pools, max-two client reuse, zero idle clients after timeout, schema/access checks and rolled-back database writes. An authenticated local production build passed wallet/report/exchange-rate requests, 20 concurrent ledger reads, and a synthetic wallet save/reload; the temporary account was deleted.


Request/storage protection verification (2026-10-09): authentication and API quotas now share atomic PostgreSQL budgets across instances; receipt attempts also have daily caps and expiring concurrency leases. Ledger count/UTF-8 size limits, recovery for existing overages, bounded model context and single-pass balance validation passed domain/provider tests. Isolated PostgreSQL tests passed concurrent first insert, global denial without partial writes, lease expiry/idempotent release, lock ordering and bounded cleanup under contention. Local HTTP checks passed authenticated save/reload, invalid origins, typed 429/503 responses, malformed receipt intake, shared auth admission and unavailable-store failure. English/Indonesian quota and unavailable-protection screens passed at 320×568, 768×1024, 1440×900 and 568×320 with 44px controls, no horizontal overflow and keyboard reload recovery. Full tests, i18n, lint, typecheck, frozen installation and build passed. Production migration 0006 and table RLS/access restrictions were verified with trusted TLS before deployment. Next.js was updated to 16.3.8; remaining tool-only dependency advisories were absent from all 22 deployed runtime traces. No traffic flood or live provider request was used.

Authentication privacy verification (2026-10-09; local checks before release): create/update hooks discard Google profile images, access/refresh/ID tokens and expiry/scope metadata, and session IP/browser fields. Sessions use authenticated encryption with a separate token digest for lookup; OAuth state uses encrypted temporary cookies. Migration 0007 clears existing provider credentials/images, revokes legacy plaintext sessions, and preserves profiles/account links/ledgers. In-memory tests passed session login/read/renewal/listing/revocation/sign-out, transaction lookup, wrong-key and plaintext rejection. Isolated PostgreSQL tests passed seeded legacy cleanup, the actual Google redirect callback and returning-user provisioning with mocked Google responses, encrypted persisted sessions, minimized account/session fields, and listing/sign-out. Full tests, i18n, lint, typecheck and production build passed. Production cutover is recorded below; everyone must sign in again after legacy sessions are revoked. Real Google consent/callback verification remains a deployment check. Records remain readable to the operator; this is not end-to-end encryption.

Authentication privacy production release (2026-10-09): migrations 0007 and 0008 applied using the existing PostgreSQL credentials with verified Supabase TLS. Aggregate fingerprints confirmed that ledger contents/versions, names/emails/verification status, and account links were unchanged. Existing photos/provider credentials and legacy sessions were cleared. Database constraints prevent old instances from retaining provider tokens/images or writing plaintext sessions/IP/browser fields. Staged production deployment was promoted to dompetara.my.id after migration; authenticated checks passed ledger read/write/reload, rejection of ciphertext/digests as bearer credentials, origin protection, OAuth start with encrypted state and the production callback origin, and sign-out revocation. Temporary verification accounts and their data were removed. Real Google consent was not automated. Full tests, lint, typecheck and cloud build passed; the latest theme work was preserved.

### Account deletion

- [x] Settings account deletion with localized permanent-deletion warning, cancellation, safe errors, and sign-in redirect.
- [x] Reuse Better Auth recent-session enforcement, existing auth API logging, database cascades, and orphan receipt-image cleanup.
- [x] Verified `pnpm test`, `pnpm test:i18n`, `pnpm build`, TypeScript, targeted ESLint, and account-deletion API/browser checks using an isolated migrated schema, in both languages at 320×568, 768×1024, 1440×900, and 568×320. Confirmed safe errors, cancellation, focus restoration, cascading data removal, queued receipt images, user isolation, recent-session enforcement, and origin protection.

### Direct database synchronization (2026-10-09)

- [x] Traced the session mismatch to local checkout `37ae91e` being behind the authentication privacy release `4936b67` from the other machine. Fast-forwarded to that release and preserved existing local edits and account deletion. The required `token_hash` field and privacy guards were intentional, already-applied security changes.
- [x] Replaced `db:generate` / `db:migrate` with strict, verbose `db:push`, limited to the ten app tables in `public`, followed by idempotent permissions/extension setup. Added the direct-schema policy to `AGENTS.md` and updated development instructions; historical SQL remains available for past-release and legacy-cutover checks.
- [x] `pnpm db:push` reported no schema changes. `pnpm test:db` passed actual schema/privacy/permission checks plus rolled-back encrypted-session and ledger writes. Account-deletion API/browser checks passed against the configured database with encrypted fixture sessions in both languages and all four viewport sizes. Full tests, TypeScript, lint and production build passed. Existing account and ledger records were preserved; only synthetic test records were created and removed.
- [x] Final disposable-account verification: production-mode Playwright deletion checks passed against both the configured database and a new local Supabase schema in both languages/all four viewports. Isolated PostgreSQL Google-callback checks passed with mocked Google responses and real account/session persistence. Synthetic receipt API checks now delete through the actual account endpoint and verify storage-object cleanup. Fresh direct schema setup created all ten tables without a migration journal, denied anonymous/Supabase Auth table access, and repeated synchronization preserved ledger contents/version. Added missing extension-schema initialization found by the fresh-database check. Temporary accounts and local verification databases were removed; real Google consent and live storage were not used, and this feature has not been deployed.

## Receipt image storage and payment selector removal (2026-10-12)

- [x] Removed the “This payment represents” selector and separate payment-confirmation validation. Payment screenshots save through normal expense validation.
- [x] Removed receipt-image attachment, opt-in saving, upload handling, saved-image viewing/removal UI, and the image-read endpoint. OCR/AI extraction, temporary review previews, and saved receipt details remain.
- [x] Kept deletion-only legacy storage cleanup and its private table without schema changes. Successful ledger mutations strip old image references and queue their objects for deletion.
- [x] Verified full `pnpm test`, TypeScript, ESLint, `pnpm test:i18n`, production build, receipt browser flows at eight sizes, and bilingual receipt upload/review/save/edit at five sizes with focus restoration. Inspected phone, tablet, desktop, and short-viewport screenshots. Confirmed multipart image saves return 400 without ledger changes and the removed image endpoint returns 404. Provider extraction was mocked; temporary test accounts were removed.

## Receipt picker and modal surface (2026-10-12)

- [x] Replaced the native file-picker presentation with a shadcn outlined button and a separate filename area, stacked on phones and separated horizontally on wider screens. Localized button and empty-state text; long filenames wrap without overflow.
- [x] Matched editor popup/body backgrounds to the shared header/footer card surface in both themes.
- [x] Verified TypeScript, ESLint, i18n checks, and receipt-picker browser checks in both languages/themes at 320×568, 390×844, 568×320, 768×1024, and 1440×900. Covered keyboard file selection/replacement, required validation with focus on the visible button, extraction/review, dialog focus restoration, and matching backgrounds for income, expense, transfer, receipt, and wallet editors. Inspected phone/tablet/desktop/short screenshots; temporary test account removed.

## Legacy receipt-image table retirement (2026-10-12)

- [x] Fetched the latest repository state and inspected the configured database: no `receipt_images` rows, ledger image references, stored objects in the `receipt-images` bucket, or dependent foreign keys/views remained.
- [x] Removed the table from the TypeScript schema, final Drizzle allowlist, and permission list; removed the deletion-only storage client, cleanup route, Vercel cron configuration, and receipt storage environment examples. Simplified ledger saves to one conditional update while preserving legacy-reference stripping, ledger limits, and optimistic concurrency. Updated account-deletion fixtures and schema assertions. Historical migrations remain unchanged.
- [x] Reviewed strict push SQL containing only `DROP TABLE "receipt_images" CASCADE`; applied it through the full `pnpm db:push` command and secured permissions. Repeated push after removing the retired table from the allowlist reported no changes. `pnpm test:db` passed, including an assertion that the table is absent.
- [x] Production build, TypeScript, i18n, and ESLint passed (two existing unused-variable warnings in receipt extraction). Authenticated local production HTTP checks passed ledger save/reload, stale-version rejection, and removed-route 404. Account-deletion browser/API checks passed both languages at phone, tablet, desktop, and short viewport sizes; temporary test accounts were removed.
- [x] Updated stale offline provider tests to match the existing AI-only pipeline and legacy-method compatibility. Provider/fallback context, image requests, localization, fingerprints, validation and failures remain covered; full `pnpm test` passes without external provider requests.
- [x] Deployed with the normalized-ledger release below. The retired production cleanup endpoint returns 404, and Vercel confirms an empty cron definition list.

## Normalized ledger production release (2026-10-12)

- [x] Added user-owned wallets, categories, transactions and durable receipt-import tables through the reviewed, additive full `pnpm db:push` command. Composite foreign keys enforce ownership; exact minor-unit amounts, transfer fees, timestamps and flexible receipt metadata are preserved. RLS, permissions and encrypted-session privacy checks pass.
- [x] Added indexed SQL search/filtering, 20-row database pages, wallet balances and report aggregates. Bootstrap responses contain metadata and balances; complete history is fetched explicitly for export. Mutations update changed rows atomically and retain the existing per-ledger version check. Removed categories remain archived for historical transactions. Original ledger JSON becomes an immutable cutover snapshot.
- [x] Explicit cutover converted both existing ledgers and all 52 transactions in one transaction after field-by-field reconstruction and database read-back checks. Original JSON and versions were retained. The follow-up check found zero unconverted ledgers. Production deployment `dpl_44HEaHjL8DeAtgEhfgJLxgFhjVhG` was promoted to `https://dompetara.my.id` after the cloud build and authenticated staged checks passed.
- [x] Full tests, TypeScript, i18n, database checks, local/cloud builds and ESLint passed (two existing receipt-extraction warnings). API integration verified time boundaries, literal substring search, reports against domain calculations, row-level writes, conflict races, archived categories, cross-user constraints, durable receipt retries and atomic transfer/fee deletion.
- [x] Bilingual local browser checks passed at five sizes; focused phone filtering/pagination and phone/tablet report checks passed, including server HTML without JavaScript, custom/single-day dates, exact totals, empty periods, cached balance conversions and keyboard/focus behavior. Fixed tablet links disappearing before route transitions committed; client-only filter/page resets use Next.js-supported browser-history updates.
- [x] Live authenticated API checks passed encrypted-session reads, bounded pages, SQL totals, complete export, save/reload and stale-edit rejection. Live browser checks passed both languages at 320×568, 768×1024, 1440×900 and 568×320, including mobile filtering, tablet keyboard navigation/focus, reports and no page overflow. Screenshots were inspected and all temporary verification accounts were deleted.
- [x] Remaining performance boundary is documented: mutation validation still reads a full server-side snapshot and conflicts use a per-ledger version. Incremental validation and per-entry conflict versions remain future optimizations.

### Performance investigation and Singapore region — 2026-10-13

- [x] Filtered Speed Insights to the normalized deployment: transactions p75 LCP 8,952 ms, INP 128 ms, and CLS 0.1714, with only 3–6 samples per metric. Confirmed Virginia application functions against the existing Tokyo database. Tested disposable 100/1,000-entry ledgers; representative PostgreSQL execution remained below 1.4 ms while API reads took roughly three seconds.
- [x] Pinned `sin1` in `vercel.json` and retained the free Hobby plan. Staged deployment `dpl_6ewJzpnAJPGqmLWefTn3QTtKjv4u` passed the cloud build and authenticated bootstrap/history/overview/save checks before promotion to `https://dompetara.my.id`. Function metadata, production alias, and response headers confirmed Singapore execution. A bounded runtime error scan returned no error entries.
- [x] Matched 1,000-entry production checks measured history reads improving from 2,919 to 1,353 ms, overview from 3,070 to 1,408 ms, and a changed-entry save from 4,438 to 2,109 ms. Cached-assets transaction-page LCP improved from 6,592 to 2,764 ms. Normal hydrated navigation to wallet/report/settings took 93–280 ms; returning to transactions took 1,456 ms.
- [x] Reproduced first-visit CLS 0.1852 with the mobile filters and summary/card panel shifting after timezone hydration. Observed duplicate history/overview requests and unnecessary USD/CAD exchange-rate requests for an IDR-only fixture. The application changes were implemented in the follow-up below. All audit accounts and temporary workspace scripts were removed.

### Ledger performance implementation — 2026-10-13

- [x] Replaced nine network exchanges for admission with a single invoker-rights PostgreSQL function, retaining atomic per-user/global budgets, stable advisory lock ordering, DB time, concurrency leases, denial without partial writes, and HMAC-only storage. Expired records now use the existing Supabase cron infrastructure in an independent bounded transaction. Function privileges are denied to PUBLIC/anon/authenticated.
- [x] Consolidated history/count/related rows and report aggregates into one SQL statement per read. Summary requests omit chart work; wallet/settings routes read no overview. Layout/page bootstrap uses a request cache to share admission and initialization.
- [x] Targeted writes read only affected entries/fees and wallet/category metadata. Exact UTF-8 size/count/order metadata updates atomically with rows and ledger versions. Preserved archived categories, receipt retries, linked fees, search updates, limits/recovery, rollback, and every affected safe balance prefix. The strict push added only two metadata columns after reconciling existing truncated FK names/expression-index metadata; no data/index/constraint drops were accepted. Explicit metadata initialization preserved legacy JSON and versions.
- [x] Added account-isolated TanStack Query caching, server-provided initial data, previous content during refresh, correct displayed currency/period labels, confirmed row/total patches, selective invalidation, and disabled automatic mutation retries. Added route/summary skeletons matching mobile structure and skipped exchange rates for unused/zero currencies.
- [x] Full offline/cache tests, 10,000-entry targeted API/byte-limit/transfer/receipt/balance-prefix checks, independent-pool security concurrency tests, DB permissions/privacy checks, i18n, TypeScript, lint and production/cloud builds passed. English/Indonesian browser checks passed five general sizes and four delayed-refresh sizes, including account/editor/dialog/focus behavior and overflow. First-visit CLS measured zero in all eight delayed cases; cached periods caused no requests and confirmed edits remained visible during revalidation.
- [x] Promoted `dpl_5YhTxZHQP7JzYMf2Y3UMbnUVfUTa` to `https://dompetara.my.id` on the existing Hobby plan in Singapore. Matched live 1,000-entry reads measured 408 ms (previously 1,353), overview 425 ms (1,408), first changed-entry save 908 ms (2,109), and repeat page LCP 1,032 ms (2,764). Three changed saves had median 945 ms. Staged/live export/conflict checks passed; bounded logs showed no unexpected errors. All disposable accounts were removed; cold-start variance remains a hosting/runtime limitation.

### Authenticated startup performance — 2026-10-17

- [x] Reconciled the repository with verified source from the active production deployment before changing normalized reads; restored the deployed schema, targeted writes, query cache and Singapore region configuration. No shared database schema changes were required.
- [x] Enabled native Better Auth joins while retaining encrypted sessions, uncached revocation and provider-token minimization. Combined bounded bootstrap metadata, version and balances into one SQL snapshot after admission. History/overview reads initialize only when their first select finds no ledger; complete export retains its consistent transaction.
- [x] Streamed the translated route loading view outside asynchronous ledger bootstrap. Saved the browser timezone before Google OAuth; successful login and installed-app entry go directly to `/transactions`. Anonymous `/` redirects directly to sign-in.
- [x] Full offline/i18n tests, production build, TypeScript, database permissions/privacy checks, normalized API tests and 10,000-entry targeted-write tests passed. Isolated PostgreSQL tests passed joined Google provisioning/login, session encryption/revocation and cross-pool security admission. Startup, delayed-refresh, save/navigation and account-deletion browser checks passed both languages at phone/tablet/desktop/short sizes, with zero measured startup CLS and no redundant post-login query requests. ESLint passed with the two existing unused-variable warnings in receipt extraction.
- [x] Matched local 1,000-entry production-build measurements reduced median bootstrap completion from 722 to 365 ms, transaction document completion from 1,093 to 592 ms, and stylesheet discovery from 1,091 to 196 ms. A fresh slower-phone simulation measured LCP 1,840 to 1,292 ms with zero CLS. These are local comparisons, not new production visitor percentiles; field results require fresh samples after release. Removed the investigation report files as requested.

### Dependency security refresh — 2026-10-23

- [x] Reconciled the checkout with current main while retaining the previous working tree in a named Git stash. Preserved the newer startup, theme, authentication and normalized-ledger behavior.
- [x] Updated Next.js and its ESLint configuration from 16.3.8 to 16.4.2, React/React DOM from 19.2.8 to 19.2.9, and transitive Hono/ip-address to 4.13.13/10.7.4. The resolved sharp remains patched at 0.35.5. No application UI, database schema or ledger data changes were needed.
- [x] Frozen-lockfile installation, offline tests (including i18n/security checks), TypeScript, ESLint and production build passed. ESLint retains the two existing receipt-extraction unused-variable warnings.
- [ ] Remaining upstream/tooling advisories: braces 3.0.3 (GHSA-vfj7-8cjw-p6xm, high; no published patch) and esbuild 0.18.20 through Drizzle's deprecated esm-loader chain (GHSA-67mh-4wv8-2f99, moderate; concerns the esbuild development server). Audit findings reduced from seven to two, with no critical findings; no advisory suppressions or incompatible overrides were added.

### Fallow complexity cleanup — 2026-10-27

- [x] Separated cutover row insertion and stored-ledger verification from transaction orchestration; shared the existing table mapping with usage backfill. Preserved source round-trip assertions, transfer-before-fee inserts, read-back validation, locks, rollback and client release. Recording-client tests cover dry runs, scoped/empty reads, arrays/JSON, archived categories, corruption and database failures without connecting to a database.
- [x] Moved exchange-rate request handling into its feature while keeping the route's API error logging wrapper. Offline route tests cover authentication, invalid parameters, admission, cached/missing rates and original-error logging. Added conversion boundary tests and replaced nested color hue selection with explicit branches.
- [x] Full offline tests, i18n, TypeScript, lint and the production build passed; lint retains two existing receipt-extraction warnings. Isolated Chromium component checks passed in English/Indonesian for calendar focus/keyboard/single/range selection, sidebar visibility/labels/expanded state at 320/768/1440px, and sign-in pending/success/provider/network failures with timezone capture. These checks stub authentication and do not exercise live OAuth or a shared database.
- [x] Fallow 3.36.0 reduced `cutoverLedgers` cognitive complexity from 28 to 7 (cyclomatic 13 to 7), and `colorHsl` from 7 to 6. The overall grade remains B (83.9), with 114 complexity findings: the report still uses estimated coverage, so passing tests do not establish measured branch coverage or clear its coverage-risk findings.

### Primary ledger complexity hotspots — 2026-10-27

- [x] Separated the shared ledger model from action handlers, input/business validation, receipt details, and transfer/fee creation. Kept the existing ledger exports, pre-clone growth checks, durable receipt retries, atomic failed mutations, final limits and safe balance validation. Compared original/refactored outputs and errors across 288 cases with deterministic IDs/timestamps; all matched and source ledgers stayed unchanged.
- [x] Replaced repeated saved/manual/received conversion decisions with explicit conversion modes. Centralized entry defaults and wallet/currency transitions, including blank receipt confirmations, archived categories and invalid-destination clearing. Split wallet and transaction editor forms around a shared dialog/actions shell, preserving submission errors, original timestamp precision, receipt import focus and confirmation behavior. Stale reference-rate copy uses whole messages in both languages.
- [x] Added pure write planning before SQL execution, shared transaction comparisons and indexed row lookups. Recording-writer tests use the actual schema and SQL expressions to verify user scoping, old-entry deletion, category archival before replacement, transfers before linked fees, imports after transactions, unchanged-row avoidance and initialization fallback.
- [x] Fallow cognitive scores: `mutateLedger` 198 → 4, `TransferFields` 53 → 11, `EditorForm` 41 → 1, `EntryFields` 40 → 7, and `writeLedgerChanges` 30 → 10. All newly extracted helpers are at or below 15; the unchanged `ledgerBalances` function moved with the model and remains 22. Production functions exceeding branching/nesting thresholds fell from 19 to 13; maximum cognitive complexity fell from 198 to 25. The default health score improved from 83.9/B to 85.4/A. No dependency cycles were found.
- [x] Full offline tests, TypeScript, i18n, lint and production build passed. Added editor state/payload, pure write-plan and recording-writer tests to `pnpm test`. Isolated Chromium checks passed English/Indonesian at 320×568, 768×1024, 1440×900 and 568×320: wallet/income/expense saves, original timestamps, archived categories, rate/received/amount edits, suggested rates, linked fees, same-currency transfers, destination clearing, synthetic receipt image/import/back navigation, pending/conflict states, translated save errors, deletion/cancel, focus restoration and overflow. Browser checks use real components/domain mutations with synthetic receipt/rate boundaries; no shared database or external provider was used.
- [x] Default estimated-coverage complexity findings increased from 114 to 132 because extracted functions add individual coverage-risk findings. Passing local V8 coverage to Fallow leaves 69 findings, with measured evidence where sources match and estimates elsewhere. This is a coverage-informed view, not a like-for-like reduction from the earlier default count. Reproduction commands are in `docs/DEVELOPMENT.md`; no thresholds or suppressions were changed.

### Introduced Fallow findings and reproducible coverage — 2026-10-27

- [x] Verified all 29 introduced findings against the original audit base `a8166f4`. Simplified `ledgerBalances` from cognitive complexity 22 to 9, preserving source/destination update order, safe-integer checks and same-balance transfers. Added overflow/cancellation and missing-wallet regression cases. Simplified two test callbacks while retaining read-back decoding and checking replacement category identity.
- [x] Promoted the editor browser checks into a repeatable fixture and test command. English/Indonesian flows pass at four viewport sizes with real components/domain mutations, synthetic receipt/rate responses and no app server, database or provider credentials. Fixture styles support interaction tests; full app layout remains a separate integration check.
- [x] Added development-only bundling, V8-to-Istanbul conversion and coverage merging. The real offline and Chromium executions produce `coverage/fallow/coverage-final.json`; source maps retain attribution for TSX bundles and mocked-boundary TypeScript modules. `.fallowrc.json` supplies that report to ordinary Fallow runs without changing thresholds, hiding findings or excluding tests. Failed runs invalidate the previous report; successful runs publish atomically and remove their temporary artifacts.
- [x] The same Fallow audit now passes with **0 introduced findings**, down from 29. Three inherited findings remain: the internally used `white`/`black` exports and the pre-existing `shadcn` dependency classification. Offline/browser tests, TypeScript, i18n, lint and production build pass; lint retains the two existing receipt-extraction warnings. Use `pnpm audit:code-health` to regenerate coverage before auditing subsequent changes.
- [x] Cleared the three follow-up findings: `white`/`black` are now private constants, and the unchanged `shadcn` version is a production dependency because `globals.css` imports its stylesheet. The Fallow app audit reports PASS with 0 introduced and 0 inherited findings. Fresh offline/browser coverage, i18n, TypeScript, lint and production build pass; the detailed CLI report still contains two pre-existing styling advisories.

### Ledger Zustand migration (2026-10-29)

- Replaced `LedgerContext`, `useLedgerContext`, and the old `useLedger` state hook with an account-scoped Zustand store and field selectors throughout ledger and receipt components.
- Retained a tiny context solely for the stable store instance; sidebar, navigation, exchange-rate, theme, and translation providers remain separate.
- Preserved current-version writes, query-cache patching/invalidation, conflict recovery, selected periods/currency, hidden balances, and editor-related entries across save/reload.
- Verified store isolation, immutable initial snapshots, functional setters, timezone/period behavior, concurrent-save guards, failed writes and conflict/reload recovery with unit tests.
- Browser fixtures passed hydration without recoverable errors, visibility updates without rerendering an unrelated name subscriber, simultaneous workspace isolation, and account reset. Editor flows passed English/Indonesian at 320×568, 768×1024, 1440×900, and 568×320 using synthetic receipt/rate boundaries.
- Full unit suite, i18n, typecheck, production build, and lint completed successfully. Lint retains two pre-existing unused-variable warnings in `src/features/receipts/extract.ts`. No production deployment or live database/provider writes were performed.
- Fallow cleanup: registered dynamically bundled browser fixtures and aliases, shared report/transaction view subscriptions through a shallow selector, simplified transaction/editor dispatch, shared sign-out/reload handling, and separated save-error classification, filter matching/chip labels and initial-query validation. Added fallback-error, query-version, editor-identity, selector-isolation and real page/control browser regressions. Fresh offline/editor/store/view browser coverage, TypeScript, targeted lint, i18n checks and production build pass. The audit against the revision before the three commits (`702fd84^`) reports PASS with zero introduced and zero inherited findings; no thresholds or suppressions were changed. Browser services and routing are synthetic, with no live auth, database or provider writes.

### Next.js security upgrade — 2026-12-09

- [x] Ran `next upgrade --agent=security` because Next.js 16.4.2 was affected by a published security advisory, and completed the prepared 16.4.2 → 16.5.1 same-major update in a separate Git worktree. Updated Next.js and its ESLint configuration to exactly 16.5.1 and set `experimental.agentUpgrade: "security"` in `next.config.ts` so future upgrade reminders use the same policy. No application UI, database schema or ledger data changes were needed.
- [x] Installation, TypeScript, ESLint (retaining the two existing receipt-extraction unused-variable warnings), the production build including i18n checks and the full offline test suite passed on 16.5.1.
- [x] Patched the in-range auth/validation advisories found by the post-upgrade production audit: better-auth and @better-auth/drizzle-adapter from 1.7.3 to 1.7.30 (covers GHSA-965c-763c-88jm critical OAuth state sign-in bypass, GHSA-r4xp-prcw-77qf high OAuth proxy sign-in bypass and GHSA-44jh-23m7-hpcf low adapter rate-limit bypass) and zod from 4.6.5 to 4.6.7 (covers GHSA-mrhx-c7xc-m3w5 high memory exhaustion). TypeScript, ESLint, the production build including i18n checks and the full offline test suite passed again after the patches.
- [ ] Remaining production audit advisories: transitive cross-spawn via @vercel/functions (GHSA-ghv9-86vm-4v8m critical, GHSA-m6qr-m48x-3xhh high and GHSA-w3gc-668g-rf8f high, all Windows-only injection; patched in 7.1.0/7.1.1), a nested zod copy pinned under @vercel/functions' @vercel/oidc chain (GHSA-mrhx-c7xc-m3w5, high; the direct zod dependency is patched at 4.6.7) and esbuild through Drizzle's esm-loader chain (GHSA-67mh-4wv8-2f99, moderate, development server).
