# Product Requirements Document — MTD Completed-Sale Alerts

**Compatibility filename:** `McFarlane_DC_Sales_Alerts_PRD.md`  
**Review date:** 2026-10-22  
**Status:** Active all-category monitor; the filename is legacy.  
**Verification boundary:** Reviewed current local source, private-state aggregates, `jobs.json`, and execution records. No marketplace/API request, notification, DOCX generation, or backup push was performed.

## 1. Purpose and current scope

Detect newly completed marketplace sales for the approved private McFarlane Toys Digital allowlist. Current state contains **128 collections** across eight categories: **DC 75, Spawn 22, UFC 12, Universal 7, McFarlane Dragons 7, Walking Dead 2, McFarlane Digital 2, and BRZRKR 1**. Counts were computed from current state; exact contracts and onboarding baselines remain private.

This monitor is independent of the rarity-listing watches. It consumes completed activity, not active listings, and does not purchase or bid.

## 2. Collection implementation

The primary wrapper runs the current completed-sales collector. It submits one Rarible Activities search for Polygon `SELL` activity, newest first, with page size **1,000**, the exact allowlist, and a saved baseline date.

A record is accepted only when it is a non-reverted `SELL`, belongs to the allowlist, is newer than applicable collection/category onboarding baselines, and is not already in the saved activity-ID ledger. The implementation does not independently accept a top-level `ACCEPT_BID` activity unless the provider exposes the completion as `SELL`.

For each new sale the collector attempts collection and item metadata enrichment, including item name and exact `Rarity` attribute. Metadata failure degrades display fields rather than invalidating an otherwise accepted sale. Buyer and seller labels use the canonical private alias database where possible and otherwise show masked suffixes.

Historical USD uses provider sale-time USD fields first, then a previously cached date-keyed POL/USD rate. Missing historical valuation remains unavailable; old sales must not be repriced using current spot.

## 3. Authoritative schedules

Schedules were read from current `jobs.json`. Relevant jobs have no explicit timezone field; intended local interpretation is America/New_York.

| Function | Current schedule / state |
| --- | --- |
| Primary completed-sales collection | 00:00, 08:00, 12:00, 16:00, 20:00 daily |
| Saved last-20 heartbeat | 08:05 daily |
| HTTP-400 retry poll | Every 5 minutes |
| Collection metadata enrichment | Every 5 minutes |
| WhatsApp sales consumer | Configured for minute 15 after primary hours but **disabled** |
| Daily source backup attempt | 23:50 |

The 08:05 heartbeat is saved-state-only and emits only when `last_successful_check_at` is from the current date’s 08:00 hour. It has no durable owed-heartbeat/catch-up mechanism.

## 4. Output contract

- A successful no-sale primary prints an explicit update-complete status.
- New sales are aggregated with category, collection, item, rarity, amount, captured USD when available, masked parties, and truncated sale time.
- The current renderer labels the amount as POL without independently validating the payment asset. Quantity is retained but omitted from the alert line.
- The heartbeat renders the **20** newest saved recap rows, not a live “last 20” query.
- The disabled WhatsApp script reads pending saved state only; it makes no marketplace request.

## 5. Retention and correctness limits

Current bounded retention is:

- `recent_sales`: newest **20** normalized sales.
- `seen_activity_ids`: newest **2,000** IDs.
- One pending WhatsApp batch object, overwritten by a later new batch.

The API request is a single page and does not follow the returned cursor. Therefore the monitor does not prove exhaustive coverage when more than 1,000 qualifying records fall in the queried range. The saved cursor field is observational only. The baseline watermark is not advanced to the newest processed sale; dedupe relies on onboarding baselines plus the bounded ID ledger.

Primary, retry, metadata, heartbeat, and downstream writers use atomic file replacement but do not share one end-to-end transaction. Overlapping read-modify-write operations can lose updates. The pending WhatsApp object is not an acknowledged multi-batch outbox and can be overwritten before successful delivery.

## 6. Failure behavior

- Missing credentials, HTTP errors, malformed activity responses, or other request failures retain prior data and suppress a success message.
- HTTP 400 creates up to **three** delayed retry attempts, each scheduled five minutes after failure. Other failure classes have no dedicated retry budget.
- Metadata failures do not roll back accepted sales.
- The heartbeat silently skips when the 08:00 freshness gate is not met; there is no later automatic replay.
- Scheduler completion is not proof that stdout reached Discord or that the marketplace page was exhaustive.

## 7. Privacy and backup

Private data includes contracts, onboarding baselines, wallets, aliases, raw activity payloads, credentials, destination IDs, pending delivery content, and logs. Public/source snapshots must contain only reviewed source and documentation, never live JSON state.

The sales source-only manifest includes the primary collector, retry, metadata worker, heartbeat, disabled WhatsApp consumer, and shared backup utilities. It does not restore private state, so source restoration requires a separately secured state recovery or an explicitly approved silent rebaseline.

The currently enabled daily backup is not healthy. The open scheduler incident shows the PRD refresh failing because the scheduled Python environment lacks the DOCX library. No backup push was attempted in this review. Existing repository history and old data-bearing files remain outside the guarantees of a clean source snapshot.

## 8. Verification and remaining requirements

Programmatic review verified the **128**-collection category totals, the five daily primary occurrences, heartbeat/retry/enrichment schedules, the disabled WhatsApp state, and current retention constants. It did not verify provider schema, current activity completeness, payment-asset correctness, delivery receipt, or remote backup state.

Required engineering work before claiming resilient coverage:

1. Implement cursor pagination with a durable watermark and bounded overlap.
2. Validate and display payment asset and quantity.
3. Replace the single pending WhatsApp object with an acknowledged outbox if that route is re-enabled.
4. Coordinate state writers under a shared transaction/lease.
5. Add durable heartbeat debt/catch-up.
6. Repair the scheduled backup environment and verify a remote commit separately.

<!-- automated-drift:start -->
**Observed implementation fingerprint:** `7beece4a3b6e1410730373e28d51b80866f9ccf3feaaeb92b885726e585fa627`
**Automated drift status:** changed or unreviewed; substantive review required. Hash comparison is not a requirements review.
<!-- automated-drift:end -->

## Source-only reconciliation — November 5, 2026

Completed-sale history/analytics and listing-wallet/detail/refresh sources are explicit. Basic Analytics supply and metadata rarity are separate provider-indexed derived datasets, not completed-sale evidence or verified lifetime blockchain supply.

The earlier dated review above is historical; its saved counts, schedules, test totals and blanket backup-gap statements are not current acceptance claims. This addendum verifies current source membership and schedule projection only, not every historical behavioral statement. The comprehensive explicit manifest now covers this family. Private runtime state and captured provider data remain excluded. Read RESTORE.md for observed pinned dependencies, offline isolation and disabled-job restoration. No new DOCX, live provider request, notification, migration or backup publication was performed during reconciliation. Detailed behavioral re-review and a clean-host rebuild remain separate gates.

### Current family source coverage

- `scripts/run_mtd_sales_monitor.py`
- `scripts/retry_mtd_http400.py`
- `scripts/enrich_mtd_dc_metadata.py`
- `scripts/send_mtd_8am_last_five_heartbeat.py`
- `scripts/send_mtd_whatsapp_sales_only.py`
- `price-watches/run_mcfarlane_dc_sales.py`
- `price-watches/mtd_sales_history.py`
- `price-watches/mtd_sales_analytics.py`
- `scripts/mtd_sales_analytics_portal.py`
- `scripts/launch_mtd_listing_wallets.py`
- `scripts/mtd_listing_wallets.py`


## Mint Analytics — source/dependency requirements refresh, November 11, 2026

This section records the installed November 10 presentation contract and explicit
source coverage. It is not a new behavioral acceptance run, complete historical
PRD review, blockchain-completeness claim, or proof of GitHub publication.

- Mint Analytics is a separate saved-only view at `/mint` on the existing Basic
  Analytics listener (8777), exposed through the management hub. Basic retains
  its own table. `mtd_basic_analytics_portal.py` dynamically imports
  `mtd_mint_analytics_portal.py`; that wrapper uses `mtd_mint_statistics.py` and
  the pure `mtd_mint_activity.py` renderer. The statistics projection depends on
  `mtd_supply.py`; its saved metadata/filter integration uses Basic Analytics.
- `ensure_mtd_management_portals.py` launches the explicit statistics refresh
  worker nonblocking. Only that worker refreshes the derived saved summary;
  page loads and 15-second polls read saved projections, do not collect, seed a
  ledger, call marketplace APIs, or send notifications. Existing collector and
  scheduler policies are unchanged. Stale/missing projection status must remain
  visible rather than silently turning page requests into collection work.
- Units are NFT quantities, not POL currency or transaction counts. Burns are
  not subtracted. Known Redemption and Craft/BAF contract rosters, including
  disabled entries, are excluded by exact contract union; unknown purposes are
  not inferred. `mtd_reclassification.py` and its UI dependency are included
  because the existing analytics/roster tooling imports them. Their privileged
  operations are NOT invoked or newly authorized by this source refresh.
- Category, rarity and first-indexed-mint-year filters select collection scope;
  the year is not an event-date truncation. Collection labels are chronological
  by the full collection's first observed positive saved mint, then name and
  exact contract for ties. This is not an official launch date.
- The chart uses zero-safe log(1 + quantity), discloses the nonlinear axis and
  preserves exact quantities in point details and daily drilldown. Actual plot
  height is 620 pixels, doubled from 310. Lower ticks 0/1/10/100/1000 remain;
  two largest distinct eligible daily quantities above 1000 are derived from
  current filtered evidence. 4,394 and 2,888 were November 10 snapshot examples,
  never fixed axis constants. Close tick labels retain truthful markers/leaders.
- No chart-internal vertical clipping or maximum-height cap is permitted.
  Horizontal scrolling stays contained and responsive. Pointer selection,
  dropdown selection and keyboard Enter/Space support collection highlighting
  and positive-quantity Eastern-date daily tables with exact totals. Saved-only
  15-second polling preserves eligible selection and horizontal scroll; changed
  filters clear an out-of-scope collection. Empty results and zero quantities
  remain safe. Saved gaps are evidence absence, not proof of no on-chain mints.
- Restore layout must preserve all three Mint modules, Basic wrapper, supply
  engine/metadata, watchdog launcher, shared reclassification dependencies and
  six explicit Mint Python regression sources. These use the already recorded
  Python standard-library/Decimal/SQLite/zoneinfo baseline and existing shared
  dependencies; no new third-party package is required by these three modules.
  Keep timezone data available to the exact selected interpreter.
- Browser acceptance scripts depend on private saved projections or generated
  verification fixtures under notes; they are deliberately not added to the
  source-only manifest as if self-contained offline tests. Prior real-browser
  acceptance remains historical evidence, not a new clean-host/browser rebuild
  certification. No runtime JSON, SQLite ledger, rosters, captured fixtures,
  keys, notes, logs or environments are included. Restore schedules stay
  disabled; actual snapshot/DOCX generation, commit and push remain nightly-only.

## Public statistics source contract — December 11, 2026

- The upstream saved-only exporter `scripts/mtd_dc_sales_mint_basic_export.py`
  owns `price-watches/mtd-public-stats/dc-sales-mint-basic.json`, source ID
  `mtd.dc-sales-mint-basic`. Checklist alone owns ingestion, presentation and
  public publication; an upstream local write is not a website deployment.
- Schema version 6 retains 35 approved mint/supply metrics: five recent original-release
  gross minted totals, ten largest collection net remaining totals, ten Most
  Rare named variants, and ten Most Abundant named variants. Original-release
  and largest-collection selection retain their exact redemption/craft roster
  exclusions; both named-variant rankings include crafts/redemptions and all
  categories. Do not substitute collection totals for named-variant counts.
- Display label: **Top 10 Most Abundant Digital Figures**. Its columns match
  Most Rare: full variant name, rarity and remaining NFT units. Group accepted
  per-asset minted minus burned quantities by exact catalog identity after the
  approved exact-token name projection; keep raw metadata and rarity unchanged.
  Include positive balances only, ordered descending by units then ascending
  catalog slot ID. `rankings.mostAbundant` has count 10 and order
  `remaining_units_descending`; IDs use `variant.abundant-remaining-units:`.
- Each metric retains stable identity, unit, scope/window, actual source-as-of
  time and accepted-provider coverage. Completed provider queries are not proof
  of every historical on-chain event; `blockchainComplete` remains false.
  Never infer zero events from a quarantined request or missing accepted page.
- Existing no-agent job `49046e08df00` maintains those four metric families
  nightly at 22:00 America/New_York using accepted saved data only. No
  provider/model work, notifications or publication is performed by the exporter. One coherent variant aggregation
  supplies both rankings. Latest-generation acceptance, metadata/basis binding,
  source fences, output mutex and atomic replacement retain last-good data on
  failure. Semantically unchanged rechecks preserve exact bytes and mtime.
- The approved initial addition preserves all prior 25 metric objects and their
  provenance exactly. Future nightly refreshes maintain all four families;
  unchanged individual metrics retain their previous evidence fields. Consumer
  adapters must explicitly support schema 6 and select families by ID prefix,
  not positional slices. DOCX generation and backups remain separately owned.


- `latestSales` is a separate stable `sales.latest-ten` section (unit
  `sale_events`), not five extra supply metrics. Its `value` has exactly ten
  newest saved, confirmed, non-reverted sale events across all configured
  categories, ordered by precise event time descending then activity ID
  ascending. Duplicate activity IDs are reconciled; separate sales of the same
  variant remain separate rows. Public entries contain only `variantName`,
  `rarity`, exact decimal-string `price`, original `currency`, and Eastern
  `date` (`YYYY-MM-DD`, no time). No currency conversion, wallets, aliases,
  token/transaction/activity IDs or edition numbers are exposed.
- Resolve variant/rarity through the exact version-matched saved asset-to-slot
  map and catalog. An unmapped new token may use only an unambiguous exact
  contract/rarity/saved-name catalog match after approved name projection and
  terminal-edition normalization. No collection-name substitution, rarity
  guessing, skipped unresolved newest events or provider enrichment is allowed.
  Invalid/conflicting prices, identities, labels, dates or catalog versions
  retain the last-good file; eligible event times cannot follow sourceAsOf.
- The actual collector `price-watches/run_mcfarlane_dc_sales.py`, invoked by
  `scripts/run_mtd_sales_monitor.py` in existing job `02dcd49b6e27`, calls the
  owned saved-only refresh only AFTER a successful atomic sales-state commit,
  both with new sales and after a verified no-new-sales check. The existing
  midnight/08:00/12:00/16:00/20:00 periodic sales cadence is unchanged. No hook
  runs after a failed fetch, invalid response or failed state save. Hook failure
  or mutex contention must not undo sales history, cursors, dedupe or delivery.
- Sales-only refresh reads saved sales/catalog/map and the current public
  snapshot under the same output mutex; it never opens the supply SQLite or
  recomputes the 35 mint/supply metrics. Thus mint-publication holds do not
  block independently valid latest-sales updates. Sales-only schema1/2/3 input
  is rejected unchanged; nightly full refresh can migrate it to complete
  schema6. Nightly generation cannot drop latestSales or downgrade schema6.
- Compare meaningful public data before writing. Repeated sales checks that
  change only source-check timestamps preserve all output bytes, mtime and
  original latestSales sourceAsOf. Other-family changes retain an unchanged
  sales section's original provenance. Validate both sections and source-file
  identity/content fences before atomic replacement. Scheduled execution is
  deterministic/no-agent, with no added provider calls or schedule changes.
- CLI failures retain `status=error` and exit status 1. Private scheduled stdout
  now adds a static allowlisted `reason` code and trusted workflow `stage`.
  Exact known exception types retain their names; unknown types/reasons use
  safe generic values. Optional `collection` (canonical public collection ID)
  and positive integer `generation` are emitted only for recognized row guards
  in the actual trusted raising frame, never borrowed from stale outer loops.
- Diagnostics perform no I/O or SQL, do not mutate/stringify errors, and expose
  no raw exception messages, traceback, paths, URLs, wallet/party/alias data,
  token/activity IDs or source payloads. Formatter failure falls back to the
  safe original error class/status with exit 1. Success, busy and no-change
  output remains unchanged. Diagnostic context stays out of public JSON.
- Diagnostic formatting itself never retries or relaxes validation. A newly
  observed failure does not establish the cause of an older generic ExportError
  record; retain historical receipts and distinguish current/historical evidence.
- The full CLI refresh now handles only the verified transient case where the
  newest supply generation is exhausted and accepted, its exact job publication
  pointer matches, and the rarity publication is not yet present. It requires
  the original trusted variant guard/frame and valid typed collection/generation
  identity; identical text from another/helper error is not retry authority.
- Allow at most five fresh saved-only CLI attempts, with 30-second waits capped
  to the remaining 180-second monotonic retry window. No new attempt starts at
  or beyond the deadline, including after oversleep. This is a retry-start/wait
  budget, not cancellation of an already-running attempt; the unchanged native
  script timeout remains the outer execution bound. No additional provider
  calls, generation downgrade, source publication or schedule changes occur.
- Release the output mutex and SQLite read transaction before waiting, and leave
  the exception/traceback scope before sleep. Each retry rereads the latest saved
  catalog, metadata, sales and public snapshot and retains all source fences. A
  newly published older generation cannot satisfy a newer generation's guard.
  The direct refresh and sales-only APIs remain one-attempt operations.
- Metadata-revision, basis, source-fence, malformed-state/pointer, foreign or
  unknown failures still fail immediately; busy is not retried. Exhausted pending
  publication retains the last-good bytes/mtime and returns the final safe error
  with exit 1. Success/no_change output and quiet byte-preservation semantics
  remain unchanged, with no intermediate wait messages.

