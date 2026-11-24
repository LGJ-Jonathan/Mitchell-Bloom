# Mitchell Bloom — Missing Lists ICP Brief (Nov 2026)

**Audience:** LGJ list-building team. **Purpose:** define the ICP for the lists that are still **not built**, specifically the ones that **cannot come from PropStream**. PropStream's segments (apartments, rentals/MHP, trophy homes) are built or in progress and are not covered here.

---

## Scope — what's already built vs. what this brief covers

**Built / Instantly-ready (NOT in this brief):**
- C1 Apartments (PropStream) — 4,785 (CA, NY, MA)
- C1 Trophy primary homes (PropStream) — 18,174 + Trophy listed 377 (CA, NY)
- C2 Concentrated Stock Holders (Blitz) — 10,352
- V2 Business Brokers (BizBuySell) — built

**In progress (not a missing list, just unfinished):**
- C1 Rentals + MHP (PropStream) — raw + skip-traced (~4,323), needs the verify → `build_final.py` step to become an upload
- Geographic extension of the PropStream pulls into MN / NJ / HI / CO (currently CA/NY only)

**MISSING lists this brief defines:** below. Only #1 is a full new build; #2 and #3 are a source gap and a parked decision.

---

## MISSING LIST 1 — Commercial Real Estate Sellers  ⟵ the real gap

**Status:** not built (0 sendable). Full ICP already exists in `ICP-Mitchell-Bloom-Commercial.md`; this is the brief version. **Not sourceable via PropStream** (commercial records carry no Estimated Value field, most are LLC-held, most trade off-MLS — verified, Leg C blocked). Source is **Crexi / LoopNet / Reonomy**.

**Feeds:** the C1 "income / commercial" Email 1 track (the finalized copy already names commercial — strip malls, office, retail). Variants B and C of the older C1 copy fit an active commercial seller; the "are you holding off on selling" opener does not.

### Who
A reachable **individual** commercial owner, or the **human with signing authority** behind an LLC / LP / partnership / trust, who is **selling a highly appreciated commercial property** and can set up the deferral **before closing**.

### Qualifiers (hard)
- **Active or approaching sale:** actively listed, under contract, contingent, pending — with an identifiable closing window. (The structure must exist before final papers; a closed sale is dead.)
- **Asking / transaction value ≥ $2,000,000.**
- **Ownership ≥ 15 years** (latest reappraisable transfer, not building age).
- **Owner is a closely held entity or individual** — exclude corporate, institutional, REIT, private equity.
- **A reachable human signer** exists behind the recorded owner.
- **Not** pre-probate / inherited (stepped-up basis erases the gain), **not** new construction / recently acquired.

### Titles
- **Include:** owner, managing member, trustee, general partner, managing partner, principal, founder, co-founder, president, CEO, sole proprietor — *and tied to the recorded owner entity with signing authority.*
- **Exclude:** property manager, asset manager without ownership, leasing agent, listing broker, realtor, registered agent without a management role, sales/marketing/finance/HR/legal roles.

### Property types
Multifamily (large/commercial-classed), mobile-home park, retail, office, mixed use, medical, industrial, self storage, hospitality, income-producing land, special-purpose commercial. **Exclude** owner-occupied homes, institutional/PE portfolios, new builds without appreciation.

### Geography (same fixed high-tax map; property ADDRESS, not search-market label)
- **Tier 1:** San Francisco, San Jose, Los Angeles CA · Denver, Boulder CO · Honolulu HI · Manhattan NY · Boston MA · Minneapolis MN.
- **Allowed states:** CA, NY, NJ, MA, MN, HI, WI, VT, DC, CO.
- **Never:** TX, TN, WA, NV, FL (no state income tax).

### Build path (from the Sept 3 pilot — the free route works, owner resolution is the blocker)
1. Collect active ≥$2M commercial listings from **Crexi** (listing + asking price + address). Free route confirmed working.
2. County parcel match (house number + ZIP + street token agree). Pilot: 68% exact-match rate.
3. **15-year ownership gate** on matched parcels. Pilot: ~28% of matches pass → this is the real funnel bottleneck.
4. **Resolve recorded owner entity → human signer.** THIS IS THE BLOCKER: the free county portal does **not** publish current private owner names (0% resolution). Needs a **licensed/paid ownership source** (e.g. Reonomy), run **only on parcels that passed the 15-year gate** to control cost.
5. Secretary-of-State + public evidence to confirm the signer; enrich work email; MillionVerifier.
6. LoopNet only via a permitted access path (direct HTTP returned 403 in the pilot).

### Known blocker / decision needed
The pilot proved the listing + parcel + ownership-history pipeline but stopped at owner-name resolution, which is **paid**. **Decision owed (Jonathan):** allocate budget for a licensed ownership source on the ~15-year-pass parcels, and allocate sending capacity to this segment. Until then, 0 rows ship.

### Required fields & qualification prompt
Full field list, dedupe order (listing ID → parcel → owner entity → person/email → suppression), and the qualification prompt live in `ICP-Mitchell-Bloom-Commercial.md`. A row without every applicable field does not ship.

---

## MISSING LIST 2 — HNW Residential via Robyn Taylor (source gap, not a new ICP)

**Status:** the HNW primary-residence segment is **already built from PropStream** (Trophy lists, 18,174 + 377). Per the Oct ICP, **Robyn Taylor's lists** are a second source for this same segment (HNW residential $3M+ and MLS-listed sellers). We do **not** yet have Robyn's list.

**Action:** confirm with Robyn what she can supply and for which states, then **dedupe against the built Trophy lists** before loading — this is additional volume for an existing segment, not a new ICP. Same qualifiers as the trophy-homes build (individual owner, long hold, high value, not pre-probate). Feeds the C1 "primary residence" Email 1 track.

---

## PARKED — Business Sellers (decision owed by Mitch)

**Status:** parked, not built. Mitch raised on Oct 17 that the real-estate copy could also serve people **selling a business**. This overlaps the already-built **Business Brokers** channel (V2). ICP not scoped; `Copy/C5 - Business Sellers ($2M-$20M) [PARKED].md`.

**Action:** **do not build until Mitch confirms in or out.** If in, scope separately (direct business sellers vs. the broker referral channel already built).

---

## Common rules (apply to every list above)
- **Compliance:** defer / mitigate / minimize, never "avoid / eliminate"; non-promissory; CPA/attorney review; CAN-SPAM footer per `Copy/Mitchell Bloom - CAN-SPAM Compliance Standard.md`.
- **Suppression:** email + domain level against **all** existing Bloom campaigns and positive replies; refresh immediately before export.
- **Verify** every email (MillionVerifier) before load; dedupe by owner/person before paying per contact.
- **Copy variables the list must deliver:** `[First Name]`, `[City]`, `[Rate]` (per-state table). A record missing First Name or City is not sendable.

---

## Summary — what to go build
| # | List | Source | Status | Blocked on |
|---|---|---|---|---|
| 1 | **Commercial real estate sellers** | Crexi / LoopNet / Reonomy | Not built (0) | Budget for paid owner-resolution + sending capacity |
| 2 | HNW residential (extra volume) | Robyn Taylor | Source not obtained | Robyn's list + dedupe vs. Trophy |
| 3 | Business sellers | TBD | Parked | Mitch's in/out decision |

*Grounded in `ICP - Bloom Campaigns (Oct 2026).md`, `ICP-Mitchell-Bloom-Commercial.md` (+ its 2026-09-03 pilot), `Leads/Mitchell Bloom - PropStream Build Spec - Real Estate (Oct 2026).md`, and the built upload files in `Leads/V1 Nov 2026 - Instantly Uploads/`. Nothing fabricated; the commercial funnel figures are the measured pilot's.*
