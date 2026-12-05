# Namibia English acceptance audit — 5 December 2026

Acceptor: Claude (did not write, fix or score the edition). Starting point: writer head `af62845`
(`claude/namibia-english`, draft PR #25), which already contained `main` (`0456a56`); review branch
`claude/project-thread-77hu6w`. The writer kept no claims ledger, so the sample was drawn from the edition's current
claim sentences (`claims.current_claims`: 1,765 sentences of the number, date, rule, time and price kinds; 40 drawn,
seed 51205). The 30-`general`-claims check needs a ledger and was not run.

## Mechanical gate

- `edition_lint.py namibia`: 0 errors, 6 warnings (official names in `supports`: KiKaWi, JuKa, NamEvents, McGregor ×2,
  TransNamib).
- `edition_lint.py namibia --urls`: 2 dead pages (404: two getaway.co.za articles on Moose McGregor's bakery, cited in
  food-namibia and namibia-10-days); the rest are automated-client refusals or slow hosts (lac.org.na gazette PDFs 406,
  thebrief.com.na 403, flynam.com 403, westair.com.na 403, alter-action.info 406, chameleonsafaris.com 429,
  bradshawfoundation.com, mme.gov.na and flynamibia.com.na 000, the OSRM API root 400).
- `article_check.py`: all 20 guides report only "published without review.factCheckedOn" (expected before review).

## 40-claim recheck (seed 51205): pass (1 miss, limit 1)

AGREE 33, GENERAL 6, MISS 1, BLOCKED 0.
1. food-namibia: "some national restrictions were eased from 27 September" (foot-and-mouth) is right, but no cited page
   gives the date (The Namibian's "Namibia's FMD journey" does). Source gap only.

Watch points raised by the checkers (not misses on the sampled sentence):
- **Park fee per entry.** Government Gazette 8877 charges the fee "for permission to enter"; no official page says per
  entry or per day, and Gondwana (namibian.org) reports "280 Namibian dollars per person per day". namibia-10-days and
  namibia-14-days promise that a three-night Etosha stay pays the fee "only once".
- **Deadvlei shuttle.** NAD 260 rests on a press report; NWR's 2026-2027 rack rates list its own 2x4-to-Deadvlei shuttle
  at NAD 180 per person.
- Park speed limit 60 km/h rests on a 2023 press report quoting MEFT; "Etosha's park roads are gravel" is too broad.
- A rhetorical "never mild at noon" (sossusvlei) overstates NTB's "warm to hot".

## Shared facts: 22 checked, 20 identical, 2 differ

Identical: park fees and their age bands, (no) Wild Card, visa fees, exempt and visa-on-arrival lists, passport rules,
yellow fever, NAD/ZAR and rates, Sesriem and Etosha gate times, hotel prices in more than one guide (same basis and
room type), distances and drive times, fuel and car hire, speed limits and night driving, malaria, trip totals, flight
fares, the Sossusvlei 2x4 rule and shuttle, NWR meals, emergency numbers, MTC SIM, currency limits, Twyfelfontein fee,
Chameleon tour prices, Swakopmund tour prices.
Differences:
1. Rainy-season months: "November to April" (best-time headline, first-trip), "December to April" main rains
   (trip-cost, best-time body, etosha, damaraland), "January to April" (transport, health; the FCDO road warning),
   "January to March" (windhoek). NTB: main rainy season December to April.
2. Go2 shuttle departure times: fixed times in transport-namibia, "times come with the booking" in swakopmund; no readable
   page states the times (go2.na is script-only).
Correctness flags on identical values: the Twyfelfontein NAD 270 rests on a gazette schedule that ran to 30 April 2025;
"each time you enter" is the writer's reading of the gazette (see above).

## Blind scores (5 guides, seed 51205; scorers saw only review-free copies, the editor brief and an accepted guide of the same type)

| Guide | Writer's final | Acceptance blind | Result |
|---|---:|---:|---|
| first-trip-namibia | 8.7 | 7.6 | miss (below 8, more than 1 point below) |
| swakopmund | 8.7 | 8.0 | pass |
| self-drive-namibia | 8.8 | 8.0 | pass |
| damaraland | 8.5 | 7.5 | miss (below 8, 1 point below) |
| money-namibia | 8.7 | 7.5 | miss (below 8, more than 1 point below) |

As on Kenya, the writer's self-scores ran about one point above the blind ones. Each scorer's numbered edit list became
the contract for its guide in the fact-check packets. Main items: damaraland has no desert-rhino / Palmwag–Grootberg
section and its Madisa budget prices less driving than its own plan; swakopmund leaves Levo's cruise, quads, the scenic
flight and the Waterfront transfer unpriced in one bundled sentence and uses 2026 operator prices for 2027.

## Photos (102 opened across 4 checkers; licences spot-checked on Commons, 3 per guide)

44 flagged: 13 to replace (a false-colour satellite image, a colonial archive photo for the Herero commemoration, a
third Lüderitz shot, an HDR jetty, grey oyster floats repeating food, near-duplicate Okaukuejo waterhole ×2 including
where-to-stay's hero, a fifth Swakopmund jetty, a 2002 slide scan of Namutoni, a border post with a "No Entry"
construction board, namibia-14-days' hero repeating damaraland's Twyfelfontein slab, a repeat of the Organ Pipes), 1
optional replacement (Sandwich Harbour, operator upload), 9 recaptions (wrong animal counts, unverifiable places, the
former Air Namibia livery, banks not in the picture), 3 credit-field fixes, 1 hero reorder (windhoek), the rest kept
with notes. Licences and authors matched the ledger.

## Verdict

The recheck passes (1 of 40) and the shared facts are mostly identical, but three of five blind scores fall below 8
and two booking-critical readings (park fee "only once", the Deadvlei shuttle fare) need a ruling. Under
`docs/english-workflow.md` the acceptor does not send the edition back: the patterns are fixed across all 20 guides in
the fact-check packets and the cross-guide sweep (see the edition log).
