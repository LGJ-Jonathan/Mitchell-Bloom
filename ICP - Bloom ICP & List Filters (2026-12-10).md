# Bloom Financial: ICP & List Filters (refreshed 2026-12-10)

Refreshed from the December 10, 2026 strategy calls (3 Fathom recordings) and reconciled with the existing PropStream and stock-holder build specs. Internal LGJ build reference. Where the Dec 10 call changed or tightened a prior number, it is flagged. Nothing fabricated.

Google Doc: https://docs.google.com/document/d/1rx-jb8BYVvKVzUPnQxpViPWf_jh2WIKBkHe9ETILe5M/edit

## The three agreed segments (priority order)

| # | Segment | Priority | Status of list |
|---|---|---|---|
| 1 | Real Estate Sellers (appreciated, not yet closed) | Primary | Partially built (~400 to expand); main build this week |
| 2 | Concentrated Stock Holders ("sudden wealth") | Primary | Built from LinkedIn (V4); needs Dec 10 floor refresh |
| 3 | Business Owners selling their company | Secondary (parked) | Not built; broker channel is the route |

### Shared qualifiers (every segment)
- US only.
- High income-tax state of residence or property (map below). The pitch leans on combined state + federal exposure, so no-income-tax states are excluded.
- A meaningful embedded capital gain: works around $1M+, ideally $2M+.
- Seller has NOT closed yet. The deferral structure must be in place before the sale, so pre-sale and on-market owners are the target; closed sales are dead.
- Reachable individual (a real person with a verifiable email), not an anonymous LLC/corp/trust.

### Geography (fixed high-tax map, do not widen to hit a number)
- **Target states:** California, New York, New Jersey, Massachusetts, Minnesota, Colorado, Hawaii, Wisconsin, Vermont, plus Washington DC.
- **Dec 2026 priority order:** California, New York, Minnesota, New Jersey, Hawaii. Colorado stays high (Mitch's home turf, strong reply market).
- **Never build:** Florida, Texas, Wyoming, Tennessee, Nevada, Washington state (no state income tax). Washington is excluded even with its separate capital-gains tax, because the live pitch is broad state-and-federal income-tax exposure.

---

## Segment 1 (Primary): Real Estate Sellers

**Who (Dec 10 refinement):** owners of large, highly appreciated real estate who have not yet closed, with **active listings prioritized**. The call narrowed focus to **large assets**: multi-family complexes, mobile-home parks, farmland, and ranches, plus high-net-worth homes. Long ownership is the real proxy for embedded gain.

**New vs the Oct spec:** farmland and ranches were explicitly added on Dec 10 and are not yet in the PropStream build (see Track C and the decision flag). Everything else matches the standing PropStream build spec.

| Track | Property types | Tax hook | Copy track |
|---|---|---|---|
| A - Income / rental | Apartments (5+), multi-family 2-4, duplex/triplex/quad, mobile-home / trailer parks | Capital gains + 3.8% NIIT + depreciation recapture | C1 "income / commercial" |
| B - HNW residence | Single family, condo/townhouse, seasonal/vacation, roughly $3M+ | Gain above the ~$500K married exemption (no recapture) | C1 "primary residence" / C4 |
| C - Farm / ranch (NEW, Dec 10) | Farmland, ranch, agricultural land, orchard/grove, pasture | Capital gains + NIIT; decades of appreciation, often entity-held | Needs a copy variant; not yet written |

### Track A - Income / rental (paste-ready PropStream filters)

**Search A1 - Apartments**

| Field | Value |
|---|---|
| Property tab | Residential > Multi-Family |
| Property types | Multi-Family 5+, Apartment house (5+ units), Garden/Court Apt (5+ units), Multi-Family Dwellings (Generic 2+), Residential Income (General) |
| Owner Type | Individual |
| Estimated Value | Min 2,000,000 / Max 25,000,000 |
| Years of Ownership | Min 15 |
| Lead List | High Equity |
| Pre-Probate | Exclude |
| Vacant | No |
| Intra-Family Transfer | Exclude |
| MLS On/Off Market | On Market (primary pass) |
| MLS Listing Type | For Sale (re-check after every On/Off toggle; it silently resets) |
| MLS Status | Active, Active Under Contract, Coming Soon, Contingent |
| Leave blank | Last Sale Price, Year Built, Estimated Equity %, Owner Occupied, Include Unknown Sales Dates, MLS Status Date, Days on Market, MLS Listing Amount, MLS Keywords, PropStream Intelligence, Pre-Foreclosure, Lien/Bankruptcy/Divorce |

Pending = identical but MLS Status = Pending only (separate search). Off-Market backfill = identical but MLS On/Off = Off Market and **clear** MLS Listing Type + MLS Status.

**Search A2 - Rentals + Mobile-Home Parks** - same as A1 except Property types = Multi-Family 2-4, Duplex, Triplex, Quadruplex, Mobile Home or Trailer Park. Mobile-home parks sometimes classify under Commercial; if a city shows none, that is why.

### Track B - HNW residence (paste-ready PropStream filters)

| Field | Value |
|---|---|
| Property tab | Residential |
| Property types (exactly 4) | Single Family, Condo/Townhouse, Condominium (Residential), Seasonal/Cabin/Vacation Residence |
| Owner Type | Individual |
| Estimated Value | Min 3,000,000 / Max 25,000,000 (tiered, see below) |
| Years of Ownership | Min 25 (drop to 20 if a market is thin) |
| Lead List | High Equity |
| Pre-Probate | Exclude |
| Intra-Family Transfer | Exclude |
| Vacant | No |
| Owner Occupied | Any (set No later to isolate second homes, which have no exemption) |
| MLS On/Off Market | On Market (primary pass) |
| MLS Listing Type / Status | For Sale; Active, Active Under Contract, Coming Soon, Contingent |

**Estimated Value floor by market tier (keep the $25M ceiling):**

| Tier | Est. Value min |
|---|---|
| Beverly Hills, Bel Air, Malibu, Montecito, Atherton, Aspen | $3,000,000 |
| Santa Barbara, Newport Beach, Rancho Santa Fe, Los Altos, Vail, Hamptons | $2,500,000 |
| Cherry Hills, Boulder, Scarsdale, Wellesley, Maui, broader Tier 2 | $2,000,000 |

Sharpest type is Seasonal/Vacation: second homes get no Section 121 exclusion, so the full gain is exposed (critical for Vail, Aspen, Montecito, Maui).

### Track C - Farm / ranch (NEW, Dec 10, needs confirm)

Intended filters, to confirm against the live PropStream UI (exact subtype labels vary):

| Field | Value |
|---|---|
| Property tab | Land / Agricultural |
| Property types | Agricultural, Farm, Ranch, Orchard/Grove, Pasture, Timberland (confirm exact labels on screen) |
| Owner Type | Individual (expect many entity/trust holders; see flag) |
| Estimated Value | Min 2,000,000 / Max 25,000,000 |
| Years of Ownership | Min 15 |
| Lead List / Pre-Probate / Intra-Family | High Equity / Exclude / Exclude |
| MLS | On Market first (active listings), then Off-Market backfill |

**Caveat:** agricultural land often has weak Estimated-Value coverage in PropStream and is frequently LLC/trust-held, similar to commercial. Run a counts-only diagnostic on 2-3 priority counties before a full pass; if coverage is thin, farm/ranch may need Reonomy/LandWatch like commercial.

### Real estate: universal rules and traps
- **Owner Type = Individual** and **Pre-Probate = Exclude** are the two most important filters. Inherited property gets a stepped-up basis, so the gain is erased (looks perfect, worthless).
- Two UI traps that return 0 records: (1) Off Market + any MLS Status selected, every city; (2) Listing Type silently resets to Any/For Rent on every On/Off toggle, so re-check For Sale.
- Volume comes from **city/county count**, not from loosening filters. On-Market is deliberately tiny (SF apartments: 509 off-market vs 6 actively listed). Expect On-Market at 1-5% of Off-Market.
- County is the unit of work. Skip Trace stays OFF on every save; run it once at the end on the net-new, deduped set.
- Dedupe by owner name before ordering (PropStream bills per match; one owner with five buildings is five charges for one human).

### Real estate: source routing and variables

| Sub-segment | Source |
|---|---|
| Income/rental, HNW residence, farm/ranch (individually owned) | PropStream (dedupe into existing V1 lists) |
| HNW residential / MLS-listed sellers | Robyn Taylor's lists (dedupe before ordering) |
| Commercial (strip malls, office, retail) | Reonomy / LoopNet / Crexi (NOT PropStream; no Est-Value field, LLC-held, off-MLS) |

**Variables the list must deliver:** `[First Name]`, `[City]`, `[Rate]` (combined federal 20% + 3.8% NIIT + state rate, from the per-state table). A record missing First Name or City is not sendable.

---

## Segment 2 (Primary): Concentrated Stock Holders ("sudden wealth")

**Who (Dec 10 refinement):** individuals with "sudden wealth" holding a large, low-basis concentrated position in their employer's stock, new to high-value tax planning. The call named a **$5M to $50M position** range and highlighted NVIDIA, Meta, and Apple. Not yet sold; high-tax-state residence.

### Target companies (cohorts)
- **A - Recent public** (public debut ~5-10 years ago): NVIDIA, Meta, Tesla, Arista Networks, Apple, Super Micro, AMD, Broadcom, Micron, Palantir. Passes only if started at least 6 months before first public price, or a split-adjusted start-to-current multiple of at least 2.0x.
- **B - Private tender / employee secondary:** SpaceX (Mitch's top pick), Stripe, Databricks, Anduril, Rippling, Ramp, OpenAI, Anthropic. Refresh tender terms before any event-specific copy.
- **C - Repriced public:** older public names passing only on actual appreciation (at least 150% over 3 years or 190% over 5 years).

### Person-level hard gates (V4, every delivered row)
1. Current experience matching the target company's LinkedIn, with a known current-employer start date.
2. At least **5.0 years** at the current employer.
3. Residence in CA, NY, NJ, MA, MN, HI, WI, VT, DC, or CO. None in WA, TX, TN, NV, FL.
4. No founder/co-founder, current C-suite/officer, president, chairman, or board-only role.
5. No platform-participant records (rideshare/courier/host/property-manager).
6. Cohort-appropriate low-basis / appreciation test.
7. Modeled liquidatable gain exposure over the floor (see Dec 10 flag).
8. Independently verified work email on the current-employer domain, plus a usable first name.

No general seniority minimum: long-tenured engineers, scientists, product, and operations ICs remain eligible.

### Dec 10 floor refinement (DECISION NEEDED)
The built V4 list uses a **$1,000,000 modeled-gain** floor. On Dec 10 Mitch described the target as a **$5M to $50M position**. These are different thresholds, and raising to a $5M position floor shrinks the list substantially. Recommended: keep the $1M floor as the outer pool but **rank and send the $5M+ modeled tier first** (tiered send, not a hard cut), and confirm with Mitch whether he wants a hard $5M position minimum.

### Build pipeline
Blitz API + GetLeads: resolve each company's LinkedIn URL, pull US profiles by high-tax-state metros, match current experience to the exact company, apply state/tenure/title/cohort/gain gates, dedupe by LinkedIn URL, enrich work email with Blitz, independently verify with EmailGuard, drop role/invalid/domain-mismatch rows, rank by score then tenure, cap each employer domain to 20 new contacts per week. Target ~2,000-3,000 qualified.

**Variables:** `[First Name]`, `[Company]`, `[Rate]`. (Drop "depreciation" from stock copy; it does not apply to publicly traded shares.)

---

## Segment 3 (Secondary, parked): Business Owners Selling

**Who:** owners selling their company, with a large embedded gain. **Lower priority** (Dec 10): long sales cycles and complex closing issues, and direct owners are hard to find because most listings go through brokers.

**Route:** the broker channel (BizBuySell brokers) rather than direct owners, so the message frames Bloom as a deal accelerator, not a risk. Mitch is sending research on broker/CPA objections to shape that copy. Direct business-seller lists stay parked until the two primary segments are producing.

**If/when built, broker filters (BizBuySell):** active business brokers in the target states, enriched to verified work email, suppressed against existing lists. Full spec in `Leads/Mitchell Bloom - BizBuySell Broker Scrape Spec.md`.

---

## Decisions to confirm

| # | Decision | Why it matters | Recommendation |
|---|---|---|---|
| 1 | Stock position floor: keep V4 $1M modeled gain, or hard-set $5M position minimum per Dec 10? | $5M is ~5x tighter and sharply shrinks volume | Keep $1M pool, send $5M+ tier first; confirm before a hard cut |
| 2 | Farm/ranch (Track C): PropStream or route like commercial? | Ag land has weak value coverage and heavy entity ownership | Counts-only diagnostic on 2-3 counties first |
| 3 | Business owners: direct vs broker channel only? | Direct owners are hard to source cold | Broker channel only for now; keep direct parked |
| 4 | ~1,500 contact target across all ICPs by Monday: which split? | Capacity is finite at launch | Weight to Segments 1 and 2 (primaries) |

---

*Grounded in the Dec 10, 2026 call transcript, the PropStream Build Spec (Oct 2026), the V4 Stock Holders ICP & Build Spec (Sep 2026), and the Oct 2026 Campaign ICP doc. New or changed items are flagged; nothing is overstated as built that is not.*
