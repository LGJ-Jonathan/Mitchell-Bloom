# Bloom Campaign ICPs (October 2026)

Audience: LGJ team, internal build spec. Source of truth for the current campaign plan, built from the October 7 strategy call and Mitchell's October 17 (real estate + concentrated stock) example copy. Supersedes earlier per-campaign ICP notes where they conflict.

Shared across every campaign: US only, high-tax states, a meaningful capital gain (works best around $1M+, ideally $2M+), and a seller who has NOT yet closed or sold, since the deferral structure has to be in place before the sale. Compliance: defer / mitigate / minimize, never "avoid" or "eliminate," no promised outcome, the lead's own CPA and attorney review everything. Copy follows the CAN-SPAM standard in `Copy/Mitchell Bloom - CAN-SPAM Compliance Standard.md`.

Both campaigns are evergreen. The Anduril tender campaign (Campaign A) launched separately and is now live; it has its own doc.

## CAMPAIGN B - Real Estate Sellers

**Who:** owners of highly appreciated real estate who have not yet closed. Two copy tracks because the tax math differs by property type:
- Income and commercial property (apartments, rentals, mobile-home parks, strip malls, offices). Depreciation recapture applies here.
- High-net-worth residential, primary homes roughly $3M+ value. No recapture; the hook is the gain above the ~$500K married exemption.

**Geography:** high-tax states, opened up beyond the prior fixed map. Priority California, New York, Minnesota, New Jersey, Hawaii. Exclude no-income-tax states Florida, Texas, Wyoming. US only.

**Why they qualify:** long-held, highly appreciated property in high-growth markets faces capital gains plus (for income/commercial) depreciation recapture that their CPA bills but does not mitigate. Primary-home sellers owe on the gain above the ~$500K exemption.

**Sourcing:**
| Sub-segment | Source |
|---|---|
| HNW residential ($3M+) and MLS-listed sellers | Robyn Taylor's lists (confirm coverage and states) |
| Commercial / investment (strip malls, offices) | Reonomy (unmasks LLC and trust ownership) |
| Residential backup | PropStream (filter by value, equity, length of ownership; built-in skip trace) |
Enrich via Clay where needed, verify with MillionVerifier before load.

**Copy:** Mitchell's three October 17 real estate drafts are the rotating Email 1 versions, with his preferred draft ("Has your CPA or tax attorney shown you this?") as the lead. The depreciation-recapture line stays on the income/commercial track only. A high-net-worth residential version (exemption angle, no recapture) is the LGJ-added track. CTA tested: Mitchell's send-the-info offer (Version A, always first) vs a quick 15-minute call (Version B). Email 2 and 3 are shared follow-ups.

**Variables:** [First Name], [City], [Rate] (combined federal 20% + 3.8% NIIT + state rate, from the per-state table). Set a fallback on [City].

---

## CAMPAIGN C - Concentrated Stock Holders (evergreen)

**Who:** long-tenured current or former employees holding a large, low-basis position in their employer's stock. Target companies (per Mitchell's Oct 23 list): SpaceX (his top pick), NVIDIA, Meta, Tesla, Arista Networks, Apple, Super Micro, Dell, AMD, Broadcom, plus Micron and Palantir from his earlier note. Google is out (he never named it). US only, high-tax-state residence preferred.

**Qualifier:** tenure of roughly 5+ years (proxy for a large vested, low-basis position), senior individual contributors and above. Not yet sold.

**Sourcing:** Blitz API and GetLeads. Search by company + title + tenure, US locations, enrich LinkedIn to verified work email (+ mobile where available), suppress against existing Instantly C2 leads, verify with MillionVerifier before load. Target ~2,000-3,000 qualified. See `Leads/Mitchell Bloom - V3 Stock Holders Build Spec (Blitz).md`.

**Copy:** Mitchell's three October 17 concentrated-stock drafts (separate "Email copy for concentrated stock positions" thread) are the source. Email 1 rotates two angles: his "Has your CPA or tax attorney shown you this?" tax hook as the lead, and his concentration-risk angle (the Nasdaq ~80% drawdown hook, reworked) as the second. CTA tested: Mitchell's send-the-info offer (Version A, always first) vs a quick 15-minute call (Version B). Shared follow-ups.

**Copy accuracy flag:** his draft 2 lists "deductions, deferrals, depreciation, and tax credits." Depreciation does not apply to publicly-traded stock. Drop "depreciation" on the stock track before launch. His draft 1 Nasdaq-crash opener is a concentration/loss-risk hook rather than a tax hook; strong, but note the angle.

**Variables:** [First Name], [Company], [Rate].

---

## PENDING - Business Sellers

Mitchell raised on October 17 that his real estate copy could also serve people selling a business. Not built. This overlaps the parked broker channel, so confirm with him before standing up a campaign. See `Copy/C5 - Business Sellers ($2M-$20M) [PARKED].md`.

---

## CTA test (all campaigns)

Every Email 1 runs two versions identical except for the final line, so the CTA is the only variable. Mitchell's version always runs first (Version A):
- Version A, Mitchell's send-the-info offer: offer to send over the options and the timing. Do NOT use the word "playbook" in the copy, the asset is his. This is his own lane and matches the give-the-fix finding (a send-the-value CTA beats a call ask in Email 1).
- Version B, Call: ask for a quick 15-minute call.

Keep whichever earns the higher interested-reply rate. Version A needs the actual asset from Mitchell to send on a "yes" (still outstanding).

## Outstanding from Mitchell
- The playbook / framework asset for the Version A arm.
- Business-sellers decision (in or out).
- We owe feedback replies on his two October 17 copy threads.
