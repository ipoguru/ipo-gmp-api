<!-- Generated from the live API reference. Edit the source on the server and re-run the export, not this file. -->
# Changelog

Changes to the v2 API, newest first. Watch this repository (Watch → Custom → Releases) to hear about new ones.

Within v2, fields are only added: never renamed, removed or retyped. See [Versioning & changes](README.md#versioning--changes).

## 2026-12-25 · Fixed: Past days with bids no longer read 0 in SME subscription history

Some past days in the day-wise subscription history (Pro) showed 0 although bids had come in. The figures are corrected; no field was added, renamed or removed.

- This affected 29 SME issues that were open between March and December 2026. We had saved the bids for those days but not the shares on offer, so the multiple was stored as `0`. Example: Clay Craft India `total` now reads 2.40x on day 1 and 8.43x on day 2, and Papadmalji Agro Foods `qib` reads 86.85x on all three days.
- If a multiple is ever missing for a day that had bids, the history now sends `null`, not `0`.
- If you store day-wise history for SME issues, please fetch it again for issues that opened from March 2026.

See: [GET /ipos/{slug}/subscription/history](docs/endpoints.md#ep-subscription-history)

## 2026-12-24 · Fixed: Zero or missing, update times after the close, and withdrawn issues

Reported by an API client who checks our figures against the exchange documents. Some values were misleading. They are corrected; no field was added, renamed or removed.

- A subscription of `0` now always means shares were on offer and nobody bid. Where a category had nothing on offer, or we hold no figure, the value is `null` (it was `0`, `-` or blank). This applies to `subscription_total` on `/ipos`, `subscription_summary` on `/ipos/{slug}`, and `summary`, `times` and `times_value` on `/ipos/{slug}/subscription` and its `/history`. Most often it is `employee` and `shareholder`.
- `updated_at` and `updated_at_label` beside the subscription figures are the time bidding was last read. Allotment data and corrections used to move them days after the close. They are `null` for issues where the reading time is not known.
- A withdrawn issue reads `status` `Closed` and `is_listed` `false` on `/ipos/{slug}`, whatever its dates were, and stays out of the `/ipos` list. Three withdrawn SME issues read as listed once their planned listing date passed: Twinkle Papers, Sri Priyanka Geo Commex and Saffron Speciality Papers.
- `employee_discount` always reads like `Rs 11.00 per share`, or is `null`. 22 issues had other text such as `NA`; Aequs (₹11), Nephrocare (₹41) and GenXAI Analytics (₹10) were missing their discount.
- `issue_price` and `issue_size` no longer contain `₹` or `Cr.` (5 and 33 issues). They are still strings.
- The docs now say what these fields hold: `issue_price` is the top of the price band until the price is final, `bse_scrip_code` is usually the temporary bidding number and not the 6-digit scrip code, and `nse_symbol` carries an exchange suffix.

See: [GET /ipos/{slug}](docs/endpoints.md#ep-ipo-detail) · [GET /ipos/{slug}/subscription](docs/endpoints.md#ep-subscription) · [GET /ipos](docs/endpoints.md#ep-ipos-list)

## 2026-12-22 · Notice: IPO GMP is no longer provided in the API

After SEBI's advisories on grey market premium, we have stopped giving IPO GMP updates in the API. Every GMP value is now null, on all plans, in v1 and v2.

- The `gmp` block on `/ipos` and `/ipos/{slug}` is still there with the same keys. `price`, `percentage`, `kostak`, `subject_to_sauda`, `estimated_listing_price`, `updated_at` and `updated_at_label` are always `null`.
- `/gmp` and `/ipos/{slug}/gmp` still answer `200` with the same null block. `/ipos/{slug}/gmp/history` answers with empty `trend` and `timeline` lists. They still count against your quota, so please stop calling them.
- The `gmp`, `gmp_history` and `gmp_intraday` scopes are gone from every plan, and `gmp_history_days` on `/me` and `/plans` is `0`.
- What to do: hide GMP in your website or app, or make sure it copes with `null`. Do not show `null` as a GMP of ₹0.
- Nothing else changes. Your API key, dates, price band, subscription, anchors, OFS and pre-IPO prices work as before.

See: [Retired: GMP](https://www.ipoguru.in/ipo-data-developer-api#doc-retired) · [GET /ipos](docs/endpoints.md#ep-ipos-list) · [GET /ipos/{slug}](docs/endpoints.md#ep-ipo-detail)

## 2026-12-22 · Notice: API v3 is coming soon

We are working on API v3, with more IPO data, more insights and more features.

- We will email you when it is ready. You do not need to do anything now: keep using v2 with your current key.

## 2026-12-21 · Fixed: InvIT and REIT issues are now in the API

Reported by an API client: NDR InvIT Trust opened on 18 December and was missing from the API. InvIT and REIT public issues are now picked up from the exchange's own issue list.

- InvIT and REIT public issues appear on `/ipos` and `/ipos/{slug}` like any main board issue, with `type` `Mainboard` and `sub_type` `Trust`. Added today: `ndr-invit-trust-ipo` (open till 22 December) and `cube-highways-trust-ipo` (listed on 31 July 2026).
- A trust issue lists within six working days of the close, not three. Until the exchange confirms its dates, `allotment_date` is T+3, `refund_date` and `credit_to_demat_date` are T+4 and `listing_date` is T+6 trading days after the close.
- A trust issue has no retail or HNI categories. Its `lot_calculator` carries one `Minimum` tier (same keys as before; `shares` counts units), and its retail subscription figures are `null`.
- Raajmarg Infra Investment Trust InvIT now reads `sub_type` `Trust`. It was `Equity`.
- A new check compares our issues with the exchange's list of open and upcoming issues, so a missing one is flagged to us the same day.

See: [GET /ipos](docs/endpoints.md#ep-ipos-list) · [GET /ipos/{slug}](docs/endpoints.md#ep-ipo-detail)

## 2026-12-09 · Notice: Compatibility promise for v2, and every change by email

From today the v2 response format only grows: existing fields keep their name and type, and paid plans get an email about every change.

- Within v2 we add fields, endpoints and filter values, and never rename or remove a field or change its type. Ignore keys you do not know and your integration keeps working.
- If a field ever has to change, the new form arrives under a new name beside the old one, with at least 14 days' notice by email first.
- Data corrections (wrong values, or the rule behind a value) keep the field's name and type and are emailed to paid plans the same day.
- Every response shape is now checked by an automated contract test, so an accidental rename, removal or type change is caught.

See: [Versioning & changes](https://www.ipoguru.in/ipo-data-developer-api#doc-versioning)

## 2026-12-09 · Fixed: status turns Closed when bidding ends at 5 PM

Reported by an API client: an issue closing today stayed Open until midnight. It now reads Closed from the moment bidding ends on the close date.

- `status` on `/ipos`, `/ipos/{slug}` and `/gmp` reads `Closed` from 5:00 PM IST on the close date, when exchange bidding ends, not from the next day. An issue given a longer window by the exchanges (Jio Platforms bid 9 AM to 7 PM) closes at the end of its own window.
- The `status=open` and `status=closed` filters on `/ipos`, and `status=open` on `/gmp`, turn over at the same moment, so a filtered list always agrees with the `status` field.
- `/gmp?status=open` and `status=upcoming` now follow the price band rule from 3 December: an issue past its open date without a price band is upcoming, as its `status` already said.
- `shares_offered.qib`, `.nii` and `.retail` on `/ipos/{slug}` read a reservation percentage as a share count for 28 older issues (Wakefit's 75% QIB quota came out as `75` shares). They now come from the exchange book or the offer document, or are `null` when neither has them.

See: [GET /ipos](docs/endpoints.md#ep-ipos-list) · [GET /ipos/{slug}](docs/endpoints.md#ep-ipo-detail) · [GET /gmp (retired)](https://www.ipoguru.in/ipo-data-developer-api#doc-retired)

## 2026-12-06 · Improved: Old slugs keep working after a rename

When a company name is corrected its slug can change, and requests with the old slug used to return 404. They now return the same IPO under its current slug.

- `/ipos/{slug}` and every sub-resource (`/gmp`, `/gmp/history`, `/subscription`, `/subscription/history`, `/anchors`) answer `200` for a slug that has been renamed. Example: `sjp-ultrasonics-sme-ipo` now returns `sjp-ultrasonic-sme-ipo`.
- The response carries the current slug in `data.slug`. When it differs from the slug you sent, store the new one. Nothing else in the response changes.
- `/unlisted/{slug}` follows renames the same way.
- A slug that never existed is still a `404`.

See: [GET /ipos/{slug}](docs/endpoints.md#ep-ipo-detail) · [GET /unlisted/{slug}](docs/endpoints.md#ep-unlisted-detail)

## 2026-12-03 · Fixed: Confirmed dates only, and post-issue dates that follow the close

Reported by an API client: Integris Medtech showed as open on dates that had not been announced, and after its dates moved, its allotment and refund dates stayed on the old schedule.

- An issue gets its dates in the API once its RHP is filed with SEBI or its price band is announced. Dates reported before that are tentative and are not published: the issue stays upcoming with `dates_tba: true`.
- `allotment_date`, `refund_date`, `credit_to_demat_date` and `listing_date` are set as soon as an issue has dates (T+1, T+2, T+2 and T+3 trading days after the close), and move with the close date in the same update when it changes.
- `status` is `Open` only for an issue with a price band; `status=open` and `status=upcoming` on `/ipos` filter the same way.
- New and rescheduled issues are checked every hour against SEBI's RHP filings and every 3 hours against the IPO lists.

See: [GET /ipos](docs/endpoints.md#ep-ipos-list) · [GET /ipos/{slug}](docs/endpoints.md#ep-ipo-detail)

## 2026-11-25 · New: Sector and industry for every IPO

Every mainboard and SME issue now carries its sector and industry, so you can group or filter IPOs by business.

- New fields `sector` (e.g. `Capital Goods`) and `industry` (the basic industry, e.g. `Packaging`) on `/ipos` and `/ipos/{slug}`, on every plan.
- Listed companies follow the NSE / BSE industry classification. For an issue not yet listed, IPO Guru classifies it from the offer document; the exchange classification replaces it once the company lists. Null while a company is not classified yet.

See: [GET /ipos](docs/endpoints.md#ep-ipos-list) · [GET /ipos/{slug}](docs/endpoints.md#ep-ipo-detail)

## 2026-11-18 · Fixed: shares_offered filled before bidding opens

Reported by an API client: shares_offered on the IPO detail was empty for issues that had not opened yet (Watrana Rentals, Mahanadi Coalfields). It now falls back to the offer document's reservation table, and a new source key says which figures you are reading.

- `shares_offered` on `/ipos/{slug}` (Basic+) carries the offer document's share split until the exchange book is published. Watrana Rentals now reads QIB 23,22,000, NII 6,98,400, Retail 16,29,600, Total 46,50,000.
- New key `shares_offered.source`: `exchange` (live book: QIB net of anchor), `offer_document` (prospectus: QIB includes the anchor portion, Total is the sum of the categories) or `null`.

See: [GET /ipos/{slug}](docs/endpoints.md#ep-ipo-detail)

## 2026-11-17 · Fixed: Subscription figures corrected, and final allotment figures added

Fixes reported by an API client: SME NII figures included market-maker shares, a few Total rows were missing employee shares, and shares_offered on the IPO detail was nearly always empty. The final Basis of Allotment is now served beside the live bidding book.

- SME issues: `NII` and `TOTAL` on `/ipos/{slug}/subscription` no longer count the market maker's shares, which nobody can bid for. NII is now bNII + sNII, matching the Basis of Allotment, and the multiples are recalculated. Antala Industries NII moves from 37.38x to 50.29x and Total from 12.20x to 12.85x. History snapshots are corrected too.
- A few mainboard issues had a `TOTAL` row without the employee quota, which pushed the multiple slightly up (Bonfiglioli Transmissions read 46.13x; NSE says 46.06x). These now match the exchange.
- `shares_offered` on `/ipos/{slug}` (Basic+) was null for almost every issue. It now carries integer counts for `qib`, `nii`, `retail`, `employee`, `shareholder`, `total` and `anchor`.
- New block `basis_of_allotment` on `/ipos/{slug}/subscription`: the registrar's final figures per category: applications, shares applied and allotted, allottees, `allotment_chance_percent` and `price`, plus `issue_price` and `total_shares_allotted` (final shares, anchor included). Null until allotment is published.

See: [GET /ipos/{slug}/subscription](docs/endpoints.md#ep-subscription) · [GET /ipos/{slug}](docs/endpoints.md#ep-ipo-detail)

## 2026-11-11 · Fixed: Current gain now allows for bonus issues and stock splits

After a bonus or split, current_gain_percent compared today's share price with the price of an IPO share, so a 1:1 bonus read as a 50% fall. It is now worked out per IPO share.

- `current_gain_percent` on `/ipos` and `/ipos/{slug}` multiplies the CMP by the bonus and split ratio since listing, as recorded by BSE. 28 listed issues change, for example EaseMyTrip (1:1 bonus, 3:1 bonus with a ₹2 → ₹1 split, then a 1:1 bonus).
- `cmp` is unchanged and is still today's market price.
- New field `listing.cmp_adjust_factor` on `/ipos/{slug}`: today's shares per IPO share (1 when there was no bonus or split).

See: [GET /ipos](docs/endpoints.md#ep-ipos-list) · [GET /ipos/{slug}](docs/endpoints.md#ep-ipo-detail)

## 2026-11-02 · New: API docs and this changelog, inside the portal

The full v2 reference now lives in the portal and is marked against your own plan, so you can see at a glance which endpoints your key can call.

- Every endpoint shows **Included** or the plan that unlocks it, plus your own per-minute and daily limits.
- Ready-to-run curl, PHP, Python and JavaScript snippets with the base URL filled in.
- The Pre-IPO reference now documents fields that were already being served: `dealer_range`, `implied_market_cap_cr`, `ipo_journey_status`, `valuation.market_cap_basis`, `valuation.shares_outstanding`, `ipo.journey_status`, `ipo.journey_label` and `ipo.ipo_url`.

See: [GET /unlisted](docs/endpoints.md#ep-unlisted-list) · [GET /unlisted/{slug}](docs/endpoints.md#ep-unlisted-detail)

## 2026-11-01 · New: Developer portal: self-serve keys, usage history, renewals and invoices

Sign in with your mobile number to manage your key yourself - no email back-and-forth.

- Get a Free key instantly after completing your profile; copy it from the dashboard any time.
- Day-by-day request history for your key (recorded from 1 November 2026), next to today's live usage.
- Upgrade or renew by UPI from the portal; your plan moves as soon as the payment is approved, and every payment gets a downloadable PDF invoice.
- Regenerate your key yourself if it leaks (up to 3 times a day). The old key stops working at once.
- New keys look like `ipoguru_` followed by 40 characters. Existing `ipo_` keys keep working unchanged - nothing to do.

See: [Authentication](https://www.ipoguru.in/ipo-data-developer-api#doc-auth)

## 2026-10-13 · New · Free+: Pre-RHP IPOs: see mainboard issues before their dates are announced

Mainboard IPOs that already trade in the grey market but have no RHP or dates yet now appear across the API - weeks before most calendars list them.

- Listed first on `/ipos` and `/gmp`, and resolvable on every per-IPO endpoint: `/ipos/{slug}` and its `/gmp`, `/subscription` and `/anchors` sub-routes.
- New fields `stage` (`pre_rhp` or `live`) and `dates_tba` (`true` while the dates are not out). Date fields are `null` for these rows - handle that.
- `/ipos?status=upcoming` includes them, so an "upcoming IPOs" screen built on it fills itself earlier.

See: [GET /ipos](docs/endpoints.md#ep-ipos-list) · [GET /gmp (retired)](https://www.ipoguru.in/ipo-data-developer-api#doc-retired)

## 2026-10-13 · New · Standard+: Subscription in rupees, plus the QIB funding cost

Live subscription now tells you how much money each category has bid, not just how many times it is covered.

- `categories[].demand_crore` - rupee demand per category and per sub-category (FII, MF, bNII, sNII and more), in ₹ crore.
- `demand_price` - the price the demand is worked at (upper end of the band).
- `qib_interest_cost` - what it costs a QIB to fund its bid per share allotted, worked at 7–12% a year. `null` until QIBs start bidding.
- The exchanges publish no rupee figures; these are calculated by IPO Guru from the official share counts.

See: [GET /ipos/{slug}/subscription](docs/endpoints.md#ep-subscription)

## 2026-10-08 · New · Pro+: Pre-IPO shares: dealer price range, market cap and IPO journey

Unlisted share data went from a single price to a full picture of where the company stands.

- `dealer_range` - low / high / median of the latest quote from every dealer we track, with the dealer count. Present when two or more dealers quote the company.
- `implied_market_cap_cr` - price × shares outstanding, in ₹ crore. The detail endpoint adds `valuation.shares_outstanding` and `valuation.market_cap_basis`.
- `ipo_journey_status` - a 12-step stage from `rumoured` through `drhp_filed`, `sebi_approved`, `rhp_filed`, `ipo_open` to `listed`, derived from SEBI filings so it never goes stale. The detail endpoint adds `ipo.journey_label` and `ipo.ipo_url`.
- Coverage expanded sharply - from 23 companies at the start of October to 200+ today, most with a logo, profile and financials.

See: [GET /unlisted](docs/endpoints.md#ep-unlisted-list) · [GET /unlisted/{slug}](docs/endpoints.md#ep-unlisted-detail)

## 2026-10-06 · Improved · Free+: Stricter, more useful filters

Filters now either do what you asked or tell you why they cannot.

- `type` and `status` are case-insensitive (`status=Upcoming` works).
- **Behaviour change:** an unknown `type` or `status` value now returns `422` listing the allowed values. It used to be ignored silently and return the unfiltered list.
- `/ipos?search=` searches the whole archive - the default 3-month window is skipped when you search. Use `months=0` for no date limit without a search.
- `/unlisted?search=` also matches ISIN.

See: [GET /ipos](docs/endpoints.md#ep-ipos-list) · [Errors](https://www.ipoguru.in/ipo-data-developer-api#doc-errors)

## 2026-10-06 · Fixed · Pro+: Pre-IPO quotes: provenance and accurate 52-week range

Every unlisted price now says where it came from and how fresh it is.

- New fields `price_date` (date of the quote at source), `price_source`, `price_type` and `is_stale` (no price, or older than 7 days).
- **Fixed:** `week_52_high` / `week_52_low` could lag the live price. They are now recalculated from the stored daily prices on every refresh.
- Missing ISINs are filled in automatically.
- A company leaves `/unlisted` once its IPO lists (its detail endpoint returns `404`); use the IPO endpoints for it from then on.

See: [GET /unlisted](docs/endpoints.md#ep-unlisted-list)

## 2026-10-02 · Notice: API v1 retired

/api/v1 now answers 403 with error v1_retired. Your existing key works on /api/v2 as-is - only the base URL and endpoints change.

- The error body carries `v2_base_url` and a link to the plans, so a client can surface it.
- v1 and v2 keep separate counters, so moving does not touch your v2 quota.

See: [Base URL & authentication](https://www.ipoguru.in/ipo-data-developer-api#doc-auth)

## 2026-09-24 · New · Pro+: Pre-IPO (unlisted) share prices

Two new endpoints for the unlisted market: every tracked company with its latest indicative price, and one company with its full daily price history.

- `GET /unlisted` - list with price, 52-week range, lot size and minimum investment.
- `GET /unlisted/{slug}` - profile, valuation, IPO outlook and the complete price series (oldest first, ready to chart; `days=N` to trim).

See: [GET /unlisted](docs/endpoints.md#ep-unlisted-list) · [GET /unlisted/{slug}](docs/endpoints.md#ep-unlisted-detail)

## 2026-09-22 · New · Free+: API v2 launched

A clean, plan-based API for Indian IPO data: Free, Basic, Standard and Pro, each unlocking deeper data.

- IPO calendar and IPO documents for Mainboard and SME - dates, price band, lots, reservation and listing performance on every plan; financials, promoters, documents and contacts from Basic.
- Grey market: current GMP with kostak and subject-to-sauda rates, the day-wise trend (Standard) and the intraday timeline of up to 3 readings a day (Pro).
- Live subscription by category and sub-category (Standard), the day-by-day build-up (Pro) and anchor investor allocations (Standard).
- Offer For Sale issues with the live exchange bid book (Pro).
- `/me` returns your plan, scopes, limits and today's usage; a call outside your plan returns `402` with the cheapest plan that unlocks it in `upgrade_to`.

See: [Plans & scopes](https://www.ipoguru.in/ipo-data-developer-api#doc-scopes) · [GET /me](docs/endpoints.md#ep-me)
