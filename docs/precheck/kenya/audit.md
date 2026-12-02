# Kenya English acceptance audit — 2 December 2026

Acceptor: Claude (did not write, fix or score the edition). Starting point: writer head `e1d4713`
(`claude/kenya-english`, draft PR #14), merged with `main` on `claude/kenya-english-review` (`2aac71d`, no conflicts).
The writer kept no claims ledger, so the sample was drawn from the edition's current claim sentences
(`claims.current_claims`, 2,028 sentences; 1,644 of the price, time, date and rule kinds; 40 drawn, seed 821202).

## Mechanical gate

- `edition_lint.py kenya`: 0 errors, 1 warning (where-to-stay: the Mara conservancies row names three camps, not one
  per budget band).
- `edition_lint.py --urls`: 16 non-2xx. 403 / 406 / 000 / 400 ×14 are automated-client refusals (krc.co.ke ×6,
  ewasolions.org, aeroclubea.com, traveltheworldpages.com, Safaricom FAQ, travel.gc.ca, OSM/OSRM API roots); 404 ×2:
  a Business Daily kitesurfing article and javahouseafrica.com/locations.
- `article_check.py`: all 22 guides report only "published without review.factCheckedOn" (expected before review).

## 40-claim recheck (seed 821202): miss (5 misses, limit 1)

AGREE 30, GENERAL 4, UNVERIFIABLE-BLOCKED 1, MISS 5 (one substantive, the rest sourcing or wording):
1. kenya-7-days: "waiting at the Serena airstrip from 10:00 for the 11:15 ... keeps three nights to three tickets".
   The 10:00 grace is an operator's statement (masaimara.travel), not in the Narok 2025/26 PDF, and the Mara
   Triangle, which runs the Serena airstrip, sells a 12-hour 06:00–18:00 ticket that "will not carry overnight".
2. nairobi: Fairmont The Norfolk rate (USD 330) is a reseller's (African Spice Safaris), written as the hotel's.
3. where-to-stay: Villa Rosa Kempinski rate (USD 370), same reseller, not named.
4. kenya-10-days: crossings "cannot be predicted" (the Triangle: "difficult to predict").
5. amboseli (blocked kind): Kilimanjaro visibility rests on Rough Guides; TANAPA calls dry-season days clear.

Patterns: the Mara 10:00 rule applied to the Triangle (5 guides); reseller hotel rates without the reseller's name
(where-to-stay 14, trip-cost and nairobi 10 each, diani, samburu, watamu 9 each); "cannot be predicted" (6 guides);
2026 rates and the Narok 2025/26 schedule used for 2027 trips without saying so in the text; KWS facts from operator
pages (kws.go.ke TLS).

## 14 shared facts: 7 identical, 7 with differences

Identical: KWS fees (Legal Notice 160 of 2025), eTA and insurance rule, exchange rate (CBK 12 Nov 2026), Madaraka
Express times and fares, flight fares and times, the London fare, itinerary totals as quoted elsewhere.
Differences (fixed in the fact-check packets and the sweep):
1. Mara fee days with an 11:15 return: kenya-7-days counts three days, maasai-mara and safari-kenya four.
2. The 2027 Mara fee stated as fact in five guides while money says it is not announced; KAPS placed on different sides.
3. Masai Mara Travel package date ranges (fly-in from 1 June vs July; road to 28 February vs 30 June 2027).
4. JKIA–centre 16 vs 16.5 km; JKIA–Karen 29 vs 32 km.
5. solo FAQ totals 1,940 / 5,530 vs 1,950 / 5,540 in its own table.
6. "USD 120 (KES 8,000)" in diani and kenya-10-days (KES 8,000 is about USD 62); a KES label on a USD row.
7. Small: Samburu child age bands, the Likoni sentence, "Saruni Basecamp", laikipia Nanyuki times copied from
   Samburu, Basecamp peak months, Kicheche Mara North rate structure in where-to-stay.

## Blind scores (5 guides, seed 6612; scorers saw only review-free copies and the editor brief)

| Guide | Writer's final | Acceptance blind | Result |
|---|---:|---:|---|
| diani-beach | 8.6 | 8.0 | pass |
| food-kenya | 8.7 | 7.0 | miss (below 8) |
| samburu | 8.6 | 8.0 | pass |
| solo-female-travel-kenya | 8.6 | 8.0 | pass |
| money-kenya | 8.6 | 7.0 | miss (below 8) |

Two guides ran more than one point below the writer's last score (food, money). Each scorer's numbered edit list became
the contract for that guide in the fact-check packets (booking-critical items: weak price sources in diani, the
reserve-fee payment line, the Safarilink frequency, Reteti's distance, the Kalama/Ashnil transfer model, the solo
05:45 pre-dawn transfer and FAQ totals, a shared-safari daily budget, the airport M-Pesa question, ATM banks).

## Photos (110 opened, 66 licences read on Commons)

All 66 licences and authors match the ledger. 26 flagged: 17 to replace (near-duplicates of other guides' heroes ×3,
two near-identical rally cars, a second balloon shot, dark or blurred or HDR images, the late northern white rhino
Sudan shown as a sight today, a scan of a Kenyan banknote (copyright), an operator's promo hero with its logo), 2 to
verify (laikipia hero provenance, a 2005 National Museum entrance), 4 recaptions, 2 credit-only fixes, 1 kept.

## Verdict

The edition misses the recheck (5 of 40) and two blind scores (food, money at 7.0). Under `docs/english-workflow.md`
the acceptor does not send it back: every pattern above was fixed across all 22 guides in the fact-check packets and
the cross-guide sweep (see the edition log).
