# Mitchell Bloom — PropStream Build Spec: Real Estate Segment (Oct 2026)

**Audience:** LGJ list-building team. This is the single source-of-truth for building the **Campaign 1 — Real Estate Sellers** list in PropStream, as that campaign is scoped in `ICP - Bloom Campaigns (Oct 2026).md`. It consolidates and supersedes, for this segment, the split guidance in `Leads/Mitchell Bloom - PropStream Filters Launch.md` (income/rental) and `Leads/Mitchell Bloom - PropStream Filter Spec.md` (trophy homes). Those two remain the rationale references; this doc is what you run.

**What this list feeds:** the finalized C1 copy (two Email 1 tracks) in the client doc *Bloom - ICP and Sequences (Clean)* and `Copy/C1 - Property Sellers (Apartment, Rental, MHP, Commercial).md`. Every lead must carry the variables in §13 or the copy breaks.

---

## 1. The segment, in one line

Owners of **highly appreciated real estate who have NOT yet closed**, in high-tax states, where there is a **large embedded capital gain** (Mitch's floor: a ~$2M+ transaction with ~$1M+ gain exposure), and the owner is a **reachable individual** (not an LLC, corp, or trust with no personal email). The deferral has to be set up *before* the sale, so pre-sale and on-market owners are the target; closed sales are dead.

This segment splits into **two tracks** because the tax math and the copy differ:

| Track | Property | Copy track it feeds | Tax hook |
|---|---|---|---|
| **A — Income / rental** | Apartments (5+), duplex/triplex/quad, multi-family 2–4, mobile-home / trailer parks | C1 Email 1 "income / commercial" | Capital gains + 3.8% NIIT + **depreciation recapture** |
| **B — HNW residence** | Single family, condo/townhouse, seasonal / vacation, roughly $3M+ | C1 Email 1 "primary residence" | Gain above the ~$500K married exemption (no recapture) |

Build both. Keep them in separate saved searches and separate exports — they run different Email 1 copy.

---

## ⚑ PRIOR PULL — you are EXTENDING an existing list, not starting fresh (REQUIRED)

A full V1 pull was already completed in Aug 2026. **Do not re-pull or re-pay for those records.** The new build must dedupe against them *inside PropStream*.

**What already exists (PropStream marketing lists):**

| Prior list (PropStream) | Property types | Count | Status |
|---|---|---|---|
| `V1-Apartment Rental Commercial Sellers` | Apartments / multi-family 5+ (Leg A) | **4,320** | complete 2026-07-31 |
| `V1-Rentals + Mobile Home Parks` | Multi-family 2–4, duplex/tri/quad, MHP (Leg B) | **4,323** | complete 2026-08-03 |
| `V1-Commercial` | Commercial/office | **0** | blocked (data-coverage) — ignore |

**The dedupe mechanism — this is the whole point:** PropStream **dedupes on APN on the way into a marketing list**. Re-saving a property already in a list does **not** consume Saves quota and nets 0 (verified at Leg A close: 4,330 Saves against a 4,320 list total; MN+WI's 52 saves netted only 15 unique). So:

1. **Save Track A Apartments into the EXISTING `V1-Apartment Rental Commercial Sellers` list** (not a new list). Save Track A Rentals+MHP into the existing `V1-Rentals + Mobile Home Parks` list. PropStream drops anything already there automatically; only net-new records are added and billed.
2. **Only genuinely new records (new geography, new property-type codes, or new listings) add to the count.** If a city/county was already run in V1, re-running it nets ~0 — that's correct, not a failure.
3. **Track B (HNW homes) is a new property-type set** (Single Family / Condo / Seasonal were never in V1 — those are residential-homes types, excluded from V1). Save Track B into its **own new list** (`V1-Homes`); nothing to dedupe against inside PropStream, but still dedupe against **Robyn Taylor's** HNW list before ordering (§11).
4. **Marketing-list picker gotcha:** typing in the "Add to Marketing List" box does **not** filter — it creates a NEW list. Scroll and click the exact existing row, and read the list name in the dialog before every Save, or you'll fork a duplicate list and lose the auto-dedupe.
5. **Also suppress at export** against leads already loaded into Instantly from the V1 upload (§12) — the PropStream-side dedupe handles APN duplicates, but the Instantly suppression catches owners already in an active sequence.

> **Run-method note (matches what was actually executed in V1):** the V1 pull used **county** as the unit of work (a county is a strict superset of its cities and costs one search instead of ~40), a **frozen filter set**, and a **neutral MLS block** (On/Off = All, no status) rather than an on-market-first split. Keep that method: it's cheaper, it's what the existing lists were built on, and it's what makes the APN dedupe line up. The On-Market / Pending / Off-Market variants in §6–§7 are optional signal filters only; the **default run is neutral MLS into the existing lists.**

---

## 2. What PropStream CAN and CANNOT source (read before building)

PropStream is the source for the **individually-owned residential and small-multifamily** records above. It is **not** the source for everything in the real-estate ICP:

- **Individually-owned commercial (strip malls, office, retail, mixed-use) is NOT buildable cold via PropStream.** Verified 2026-07-29 / 2026-08-05: commercial records carry **no Estimated Value field**, most are **LLC-held** (stripped by Owner Type = Individual), and most trade **off-MLS**. Commercial is deferred to **Reonomy / LoopNet / Crexi** (per the Oct ICP sourcing table). Do not try to force it through PropStream.
- **Some HNW residential comes from Robyn Taylor's lists**, per the Oct ICP. PropStream is the **backup / volume** source for Track B, not the only one. Dedupe PropStream Track B against anything Robyn supplies before ordering contacts.

If a stakeholder expects commercial out of this run, point them here — it is a known data-coverage limit, not a filter mistake.

---

## 3. Geography (the target map is FIXED — do not expand it)

**Standing rule:** the geography is the agreed high-tax map. A thin state is the **value floor working as intended**, never a reason to add a state. Do not add states to hit a number.

**Agreed target states (high-tax, income-tax states):** California, New York, New Jersey, Massachusetts, Minnesota, Colorado, Hawaii, Wisconsin, Vermont + Washington DC. (Per the launch doc and ICP Hierarchy. If the governing map has since narrowed, follow the narrower map — do not widen it here.)

**Oct 2026 priority order (build these first):** **California, New York, Minnesota, New Jersey, Hawaii.** Colorado is Mitch's home turf and a strong reply market; keep it high.

**Never build:** Florida, Texas, Wyoming, Tennessee, Nevada, Washington state — **no state income tax**, so the pitch loses ~10 points of urgency (the copy leans on "the state and the IRS").

**Priority cities (client-named, run first):**
```
San Francisco CA, San Jose CA, Denver CO, Boulder CO, Honolulu HI, Manhattan NY, Santa Barbara CA, Newport Beach CA
```

**Name vs ZIP:** search small enclaves by **city name**. Search full metros that balloon the count — **Manhattan NY** and **San Francisco CA** — **by ZIP**:
- Manhattan: 10021, 10023, 10024, 10028, 10065, 10075, 10128, 10011, 10014
- San Francisco: 94123, 94115, 94118, 94109, 94133

The full ~215-city list (all target states) lives in `Leads/Mitchell Bloom - PropStream Filters Launch.md` §"FULL CITY LIST" — copy it from there rather than re-typing. **Trophy enclaves** (Aspen, Vail, Sagaponack, Atherton, Bel Air, Montecito, Rancho Santa Fe) are **Track B only** — they have near-zero individually-owned apartments, so don't run Track A there.

---

## 4. The qualifying math (why the filters exist)

```
Estimated Value  −  Last Sale Price  =  embedded capital gain
```

Every filter either widens or protects that spread. Anything that doesn't is noise and gets left blank. Rule of thumb: keep at least a **$1.5M spread** between the value floor and any basis cap. **Long ownership is the real proxy for embedded gain** (Mitch @21:53: bought in the 70s–80s for $70K, worth $15–20M now).

---

## 5. Badge / diagnostic check — do this BEFORE running any city

Standing rule: before you run a city, **state in chat the four PropStream badges and the Estimated Value min/max you have set**, so the filter state is visible and reviewable:

1. **Owner Type** badge = Individual
2. **Lead List** badge = High Equity
3. **Pre-Probate** badge = Exclude
4. **Property type** badge set (the exact track's types)
5. **Estimated Value** min / max (or, for commercial only, MLS Listing Amount min/max — N/A here since commercial is deferred)

Watch the live count at the top of the screen **after each panel**. If it drops to 0, the last thing you touched is the culprit — undo it and re-check. **No filter change without approval — ask first, every time; a counts-only test still counts as a change.**

---

## 6. TRACK A — Income / rental (paste-ready)

Two searches, because PropStream splits these property types. Run **On Market first** (primary), **Pending** as its own search, **Off Market** only as backfill where On Market is thin.

### Search A1 — Apartments
```
Save as: Bloom — C1 — {City} — Apartments — OnMkt
Property tab: Residential > Multi-Family
Property types: Multi-Family 5+, Apartment house (5+ units), Garden/Court Apt (5+ units),
                Multi-Family Dwellings (Generic 2+), Residential Income (General)
Owner Type: Individual
Estimated Value: Min 2000000, Max 25000000
Years of Ownership: Min 15
Lead List: High Equity
Pre-Probate: Exclude
Vacant: No
Intra-Family Transfer: Exclude
MLS On/Off Market: On Market
MLS Listing Type: For Sale          <- RE-CHECK after flipping the toggle; it resets to Any/For Rent
MLS Status: Active, Active Under Contract, Coming Soon, Contingent
Leave blank: Last Sale Price, Year Built, Estimated Equity %, Owner Occupied,
             Include Unknown Sales Dates, MLS Status Date, Days on Market, MLS Listing Amount,
             MLS Keywords, PropStream Intelligence, Pre-Foreclosure, Lien/Bankruptcy/Divorce
```
- **Pending (separate search):** identical, but `MLS Status: Pending` only. Save as `… — Apartments — Pending`.
- **Off-Market backfill (Pass 2):** identical, but `MLS On/Off Market: Off Market` and **clear MLS Listing Type + MLS Status**. Save as `… — Apartments — OffMkt`.

### Search A2 — Rentals + Mobile-Home Parks
```
Save as: Bloom — C1 — {City} — Rentals+MHP — OnMkt
Property tab: Residential > Multi-Family
Property types: Multi-Family 2-4, Duplex, Triplex, Quadruplex, Mobile Home or Trailer Park
(everything else identical to Search A1)
```
- **Pending / Off-Market backfill:** same pattern as A1.
- **MHP note:** mobile-home parks sometimes classify under **Commercial**, not Residential. If A2 shows no parks in a city, that's why — do not chase them into the (deferred) commercial tab for this run.

---

## 7. TRACK B — HNW residence (paste-ready)

One search. Primary list is **On Market** (just listed / under contract / pending), per Mitch's "just listed and/or pending" instruction; Off Market is the higher-volume backfill.

```
Save as: Bloom — C4 — {Market} — Homes — OnMkt
Property tab: Residential
Property types (check exactly 4): Single Family, Condo/Townhouse, Condominium (Residential),
                                  Seasonal/Cabin/Vacation Residence
Owner Type: Individual
Estimated Value: Min 3000000, Max 25000000   (tiered — see table below)
Years of Ownership: Min 25   (drop to 20 if a market is thin)
Lead List: High Equity
Pre-Probate: Exclude
Intra-Family Transfer: Exclude
Vacant: No
Owner Occupied: Any   (set No later to isolate second homes — no exemption, sharper)
Include Unknown Sales Dates: Any
MLS On/Off Market: On Market
MLS Listing Type: For Sale          <- RE-CHECK after flipping the toggle; it resets
MLS Status: Active, Active Under Contract, Coming Soon, Contingent
Leave blank: Last Sale Price, Year Built, Estimated Equity %, MLS Status Date, Days on Market,
             MLS Listing Amount, MLS Keywords, PropStream Intelligence, Pre-Foreclosure,
             Lien/Bankruptcy/Divorce
```
- **Pending (separate search):** identical, `MLS Status: Pending` only.
- **Off-Market backfill:** identical, `Off Market`, **clear MLS Listing Type + MLS Status**.

**Estimated Value floor by market tier (keep the $25M ceiling throughout):**

| Market tier | Est. Value min |
|---|---|
| Beverly Hills, Bel Air, Malibu, Montecito, Atherton, Aspen | $3,000,000 |
| Santa Barbara, Newport Beach, Rancho Santa Fe, Los Altos, Vail, Hamptons | $2,500,000 |
| Cherry Hills, Boulder, Scarsdale, Wellesley, Maui, broader Tier 2 metros | $2,000,000 |

**Why the sharpest type is Seasonal/Vacation:** second homes get **no** Section 121 exclusion, so the full gain is exposed. Critical for Vail, Aspen, Montecito, Maui.

---

## 8. Universal rules & the traps that zero a search

**Never loosen these (they protect list quality and the bill):**
- **Owner Type = Individual.** Billed per contact; Trust/Corp/Mixed records often return "[Family] Trust" with no personal email, break `{{firstName}}`, and waste credits. The offer fits trust owners fine — this is a data/cost call, not an offer-fit one.
- **Pre-Probate = Exclude.** Inherited property gets a **stepped-up basis** — the gain is erased, nothing to defer. These look perfect on paper and are worthless. Most important exclusion on the page.
- **Property types** stay within the track. Never mix Track A and Track B types in one search.
- **$2M value floor** (Track A) / tier floor (Track B).

**The two UI traps (both produce 0 records):**
- **Off Market + any MLS Status selected = 0, every city.** A property can't be off market and actively listed. On Pass 2 off-market runs, MLS Status must be fully cleared.
- **Listing Type silently resets** to "Any"/"For Rent" every time you flip the On/Off toggle. Re-check `For Sale` on every On-Market search or you pull rental listings (the "$18k list price" is monthly rent, not a sale).

**Loosen in this order only (check count after each):** clear Last Sale Price cap → clear any Estimated Equity % → clear Year Built → Include Unknown Sales Dates = Any → Years of Ownership down 5 → Est. Value floor down one tier → **add the next city** (right answer most of the time) → run the Off-Market backfill.

---

## 9. Volume expectations (so small isn't mistaken for broken)

This is a **multi-market campaign**; a single city yields dozens, not thousands. On-market is deliberately tiny (SF apartments: **509** qualified owners off-market vs **6** actively listed). Expect On-Market to be **1–5%** the size of Off-Market. Volume comes from **city count**, not from loosening filters. Run On-Market across every priority city before backfilling.

---

## 10. Run protocol (billing is per contact)

Mirror the V1 method so the dedupe lines up:

1. Freeze the filter set. Change **location only** between runs; never touch the filter panel mid-pass. Never hit **Clear Filter** (it sits next to Search).
2. Per location: clear location → type county (county is the unit, not city — superset of its cities, one search instead of ~40) → Search → read the count → **Add to Marketing List**, saving into the **existing** V1 list for that track (§⚑), **Skip Trace UNCHECKED** → record the count → next location.
3. **Skip Trace stays OFF on every save.** It is billed per record and happens **once at the very end**, on the fully deduped set, after a total count review. This is what keeps the APN dedupe free.
4. `0` is a real result; blank = not run. Never guess a number. Spot-check the applied-filters panel every ~10 counties. Stop and report if five counties in a row return 0 across a track.
5. The **Contacts-grid counts are unreliable** (stale filtered totals). Judge fill rates from the **CSV export**, not the grid.
6. Keep the two Track-A property-type searches on their own existing lists so the same property is never paid for twice; APN duplicates between *Multi-Family Dwellings (Generic 2+)* and *Multi-Family 2-4* (both contain duplexes) resolve on the way into the shared list — verify on APN before skip trace.

---

## 11. Skip-trace cost controls (before ordering any contacts)

- **Skip trace ONLY the net-new records, never the whole list.** The V1 set is already skip-traced/loaded. After the new pass, the existing lists hold V1 (already traced) + net-new (not traced). Trace only the net-new delta — do not re-run skip trace across the 8,643 V1 records or you re-pay for every one.
- **Dedupe by owner name BEFORE ordering** — PropStream bills **per match**. One owner holding five buildings is five billable records for one human who gets one email. Largest avoidable cost by far. Dedupe on APN across the two Track-A legs as well.
- **Check the Saves / skip-trace quota** before a bulk order; don't blow the month's allowance on one county.
- **Read the Order Details** screen (count + cost) before confirming. Confirm counts match the count review from §10, and that the number equals net-new, not the full list.
- Dedupe Track B against **Robyn Taylor's** HNW list before ordering, to avoid paying for overlap.

---

## 12. Export → Instantly handoff

- Use the **`propstream-export-to-instantly` skill** after every export. Do not hand-roll the CSV mapping.
- Export **separately per track and per list** (On-Market / Pending / Off-Market). Track A and Track B run different Email 1 copy; On/Off run different sequences; **keep Pending separate** so its reply rate can be judged on its own (a share of pending closes inside the sequence window and is already too late).
- **Verify every email** (MillionVerifier) before load. PropStream contact data is estimated and multi-match (often several emails per property) — **bounce rate is the launch risk.**
- Suppress against existing Instantly C1 leads before load.

---

## 13. Variables the list MUST deliver (or the copy breaks)

The finalized C1 copy uses these merge fields:

| Variable | Source | Notes |
|---|---|---|
| `[First Name]` | PropStream owner first name | Individual owner types only; verify it's a person, not an entity. Set a fallback. |
| `[City]` | Property city | Used in subjects and body ("before you sell the [City] property"). Set a fallback. |
| `[Rate]` | Per-state table | Combined federal 20% + 3.8% NIIT + state rate. Pull from `Copy/Per-State Capital Gains Tax - Copy Personalization.md`. Map by the property's state. |

A record missing First Name or City is not sendable on this copy — count it out of the sendable total.

---

## 14. Yield math (plan the order size)

```
Net-new raw  = new pass added to the existing V1 lists (APN-deduped by PropStream on entry)
Sendable     ≈ Net-new raw × ~0.55        (after owner dedupe, verification, variable completeness)
Final new    ≈ Sendable − overlap with leads already in Instantly from the V1 upload (and Robyn's Track B list)
```

Order and launch planning uses **Final new**, not raw and not the full list total. The V1 lists already contain ~8,643 records (4,320 + 4,323, pre-cross-leg-dedupe) that are already loaded — this build is about the **incremental** owners on top of that. Don't promise volume off the full PropStream list count.

---

## 15. Naming & handoff

**Marketing lists (where records are saved — reuse V1 to dedupe):**
- Track A Apartments → existing `V1-Apartment Rental Commercial Sellers`
- Track A Rentals+MHP → existing `V1-Rentals + Mobile Home Parks`
- Track B Homes → new `V1-Homes`

**Saved-search names (for the frozen filter sets, if you save searches too):**
```
Track A:  Bloom — C1 — {County} — {Apartments | Rentals+MHP}
Track B:  Bloom — C4 — {Market} — Homes
```
Export per the §12 rules. Never merge tracks. Export only the **net-new, skip-traced** delta for upload; the V1 set is already in Instantly.

---

## 16. Open items / dependencies

- **Per-state `[Rate]` table** confirmed current for all target states (`Copy/Per-State Capital Gains Tax - Copy Personalization.md`).
- **Robyn Taylor's HNW list** — confirm coverage + states before deciding how much Track B volume PropStream needs to carry.
- **Commercial** (strip malls/office) — not here; Reonomy / LoopNet / Crexi, Phase 2.
- **Mitch's disclaimer + ad-review sign-off** — already in hand; compliance footer per `Copy/Mitchell Bloom - CAN-SPAM Compliance Standard.md`.

---

*Grounded in `ICP - Bloom Campaigns (Oct 2026).md`, `Leads/Mitchell Bloom - PropStream Filters Launch.md` (income/rental, verified 2026-07-29), `Leads/Mitchell Bloom - PropStream Filter Spec.md` (trophy homes, verified 2026-07-29), and the standing PropStream rules (fixed map, badge check, skip-trace cost controls, export-to-Instantly). Trophy enclaves are Track B only. Commercial is deferred off PropStream. Nothing fabricated.*
