# Tanzania English acceptance audit — 5 December 2026

Acceptor: Claude (did not write, fix or score the edition). Starting point: writer head `4d9850d`
(`claude/tanzania-english`, draft PR #10; content final at `8303808`), merged with `main` on
`claude/tanzania-english-review` (already up to date, no conflicts). The writer kept no claims ledger, so the sample
was drawn from the edition's current claim sentences (`claims.current_claims`, 1,581 sentences; 1,298 of the price,
time, date and rule kinds; 40 drawn, seed 51205). Pages were read with a descriptive User-Agent (`tools/readpage.py`
sends a browser one; nothing blocked was retried).

## Mechanical gate

- `edition_lint.py tanzania`: 0 errors, 0 warnings.
- `article_check.py`: all 21 guides report only the missing `review.factCheckedOn` (expected before review).
- `edition_lint.py --urls`: non-2xx are bot refusals or no response (travel.state.gov, whc.unesco.org, zaa.go.tz,
  divinginzanzibar.com, jaynevytours.com ×11 and tatotz.org ×3 at 406, riverside-shuttle.com, courageworldwide.org,
  zanzibartourism.go.tz, tanzaniatourism.com 503, rivertrees.com, OSRM API root) and real 404s: the four Mto wa Mbu
  Cultural Tourism tour pages and both Zuri Zanzibar rate PDFs (2026, 2027).

## 40-claim recheck (seed 51205): miss (10 misses, limit 1)

AGREE 25, GENERAL 5, UNVERIFIABLE-BLOCKED 0, MISS 10:
1. where-to-stay: Arusha Coffee Lodge's 2026 table given as January–March 2027 prices in the prose.
2. where-to-stay answer: "Nungwi and Kendwa swim at every tide" (sources say so only for Kendwa).
3. ngorongoro-crater: Tortilis Camp USD 550 is African Spice Safaris' 2026 table, written as open-ended; holiday
   supplement left out.
4. ngorongoro-crater: Kelly's Lounge hours (its own site gives three different schedules).
5. tanzania-10-days cost table: Kati Kati (a mobile camp) charged the USD 59 hotel concession; its page lists the
   special campsite fee (USD 71) and rates exclusive of taxes.
6. tanzania-7-days answer total: same Kati Kati concession and tax problem.
7. tanzania-10-days: "each stay's rate" — five of six are an agent's 2026 rates.
8. zanzibar-beaches: Kisiwa on the Beach USD 495 is an agent's (Tourgy Tourz) rate, written as the hotel's.
9. tanzania-10-days answer: "flight is up to USD 319" — Flightlink's USD 319 is the return fare; one-way is dynamic.
10. festivals FAQ: "every package includes guaranteed entry in the distance of your choice" — only the 3-night race
    package says so, and the full and half marathons are sold out.

Patterns: agent rates (African Spice Safaris, Tourgy Tourz) named in hotel boxes but read as the hotel's own in the
prose; 2026 rates used for 2027 without saying so in the text; seasonal limits and holiday supplements dropped; the
Flightlink return fare used as a one-way "ceiling"; Kati Kati's campsite fee; sweeps that fixed the body but not the
answer box, FAQ or table cells.

## 30 general claims

Not run separately: the 40-claim sample already failed, so every guide gets a full fact-check packet (step 2).

## Shared facts (16 checked): 9 identical, 7 with differences

Identical: TANAPA fees, visa fees, USD 44 insurance, Azam USD 35, Kilimanjaro figures, Nkollo safari, London flight,
every trip total and every quote of another guide's total, Ramadan dates, the malaria line, N days = N-1 nights.
Differences (fixed in the packets and the sweep):
1. Advisory scope in first-trip (far south-east only) vs health-and-safety (France also Kagera, Kigoma, Lindi,
   Ruvuma; Canada high caution country-wide).
2. trip-cost tips: mid-range at USD 15 though its operator suggests 10; comfort at its operator's 10.
3. tarangire hotel boxes: January–March rates dated 2026; Baobab "29 February 2026" (no such date).
4. Exchange rate TZS 2,680 vs 2,681 (same Bank of Tanzania rate).
5. NCA permit wording (each crossing a new 24-hour permit) phrased four ways; best-time and money name only one way.
6. Yellow fever in first-trip without "aged one or older" and "at an airport"; kilimanjaro's visa line implies a
   single-entry USD 100 visa for US citizens (theirs is multiple-entry); entry's answer gives the US total only.
7. Small: zanzibar-beaches London–Zanzibar GBP 650–1,250 without date or rate; Kahawa House date ranges; Arusha
   Coffee Lodge March rate; JRO–Arusha "1 to 1.5 hours" vs "about an hour"; zanzibar-beaches' Canada line leaves out
   Stone Town; where-to-stay punctuation.

## Blind scores (5 guides, seed 1205 plus first-trip; scorers saw only review-free copies and the editor brief)

| Guide | Writer's last | Acceptance blind | Result |
|---|---:|---:|---|
| first-trip-tanzania | 6.5 (r1, older text) | 7.0 | miss (below 8) |
| tanzania-7-days | 8.6 | 7.5 | miss (below 8, >1 below writer) |
| tanzania-10-days | 7.8 | 7.5 | miss (below 8) |
| tanzania-trip-cost | 8.3 | 7.5 | miss (below 8) |
| solo-female-travel-tanzania | 8.4 | 7.0 | miss (below 8, >1 below writer) |

Main findings (each list is the contract for that guide in step 2): a February plan sleeping at Seronera without
saying where the calving herds are (Ndutu, the southern plains) in the 7-day, 10-day and trip-cost guides; no total
with the international flight; `costSummary.midPerPerson` 3640 against 3,940 in the trip-cost body (drives the
14-language home-currency line); first-trip missing Ngorongoro fees, the passport rule and the 7-day price, a baggage
rule attached to the wrong flight, and a 10-day price that differs from the itinerary without explanation; solo
missing what to do after an assault, harassment tactics and mainland town rides; the 10-day answer box naming a hotel
(rule 14); day-7 / day-6 flight timing; agent-rate narrative and "make sure the quote names…" checklists in the copy.

## Photos (108 opened, all 108 licences matched on Commons)

Flagged for replacement: entry-tanzania-6 (Kenyan side of Namanga), safari-tanzania-1 (marketing shot of a branded
camp, doubtful own-work licence), first-trip-tanzania-1 (near-duplicate of kilimanjaro-1, same author, 13 minutes
apart), food-tanzania-3 (dim and soft), tanzania-10-days-1 (HDR hero), tarangire-and-lake-manyara-2 (tilt-shift),
zanzibar-beaches-1 (blurred), zanzibar-beaches-5 and where-to-stay-tanzania-3 (identifiable people as the subject);
money-tanzania-2 and -3 (banknotes: Commons currency policy). Recaption: where-to-stay-tanzania-2 (street side).
