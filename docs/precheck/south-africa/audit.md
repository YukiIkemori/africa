# South Africa English acceptance audit — 2 December 2026

Acceptor: Claude (did not write, fix or score the edition). Starting point: writer head `b5bf8f9`
(`claude/south-africa-english`, draft PR #8), merged with `main` (`d3dd15a`) on `claude/south-africa-english-review`.
The writer kept no claims ledger, so the sample was drawn from the edition's current claim sentences
(`claims.current_claims`, 1,812 sentences; 40 drawn from the price, time, date and rule kinds, seed 771202).

## Mechanical gate

- `edition_lint.py south-africa`: 0 errors, 26 warnings (official compound names: KwaZulu, FlySafair, MyCiTi, SkyWalk,
  AfrikaBurn, MobiApp, PortsWood, MacKenzie).
- `edition_lint.py --urls`: 21 non-2xx, all 403 / 406 / 409 / 000 automated-client refusals; no 404.
- `article_check.py`: all 22 guides report only "published without review.factCheckedOn" (expected before review).

## 40-claim recheck (seed 771202): pass (1 miss, limit 1)

AGREE 30, GENERAL 7, UNVERIFIABLE-BLOCKED 2 (Kruger fee days and the Skukuza bungalow rate: sanparks.org is
Cloudflare-blocked; the figures rest on ATTA, an operator page and Siyabona's guideline rates), MISS 1:
- garden-route `answer`: "the Featherbed Eco Experience ... which needs booking before you arrive" is on no
  Featherbed page; the operator says trips are booked online and need at least ten guests.
Wording notes: "SANParks advises against Numbi Gate and its R538 approach road" merges SANParks' advice (the gate)
with the FCDO's own report (the R538 incidents); "Book first a hire car"; "Rooms in town fill for the festival
weekend" has no official basis; the Paarl distances were missing from the OpenStreetMap source entry.

Patterns: SANParks facts without a reachable official page (fees, fee days, rest-camp rates, Wild Card); hotel
rates cited to SA-Venues rather than the hotels' own pages; distances computed with OSRM not named in the source.

## 10 shared facts: 2 identical, 8 with small differences

Identical: Robben Island (ZAR 600, four departures, booked on the museum's website); Gautrain (ZAR 228, 05:30–20:30).
Differences (all fixed in the fact-check packets):
1. Kruger fee: "about ZAR 692" in most guides, without "about" in first-trip and kruger; 5,536 vs 5,540 for four days for two.
2. Boulders "about ZAR 282" with three different date labels; 560 vs 564 for two in trip-cost. Cape Point ZAR 595
   (capepoint.co.za) while ATTA and Rio Times give R592: 595 kept from the operator's page, conflict logged.
3. Storms River Mouth ZAR 422: "about" and the Gecko Tours attribution used unevenly.
4. trip-cost car 620 (615) and Chapman's Peak toll 70 (68); 14-days missing the 615 band's end date.
5. entry: the answer box made the minors' papers a hard rule while its own section and FAQ say "strongly advised" for
   visa-exempt children; "full" vs "unabridged" birth certificate.
6. 14-days London fare GBP 1,100–1,650 vs GBP 1,117–1,658 everywhere else.
7. Malaria: kruger's "fever within weeks" vs the health guide's "from a week after entering up to a year after";
   CDC all-year tablets line missing in 14-days and where-to-stay; no iSimangaliso note in durban.
8. Stellenbosch–Franschhoek 30 vs 31 km.

## Blind scores (5 guides, seed 5512; scorers saw only review-free copies and the editor brief)

| Guide | Writer's final blind | Acceptance blind | Result |
|---|---:|---:|---|
| panorama-route | 8.5 | 7.8 | miss (below 8) |
| hermanus | 8.6 | 8.4 | pass |
| durban | 8.6 | 8.1 | pass |
| south-africa-10-days | 8.6 | 8.5 | pass |
| health-and-safety-south-africa | 8.7 | 8.5 | pass |

Each scorer's numbered edit list became the contract for that guide in the fact-check packets (booking-critical items:
gravel roads with a hire car on Rotary Way and the Three Rondavels–Pilgrim's Rest leg, the Wine Tram day with a car,
the last driving day ending near dusk in winter, Canada's after-dark driving line, the Durban beachfront base, the
panorama budget total, the Durban airport bus and Stadium Tour times).

## Photos (106 opened, every licence and SHA-1 read on Commons)

All licences and authors match the ledger and allow commercial use; `cape-town-1` carries both CC BY 1.0 and CC BY 3.0
tags (the ledger's CC BY 3.0 is valid; its `authorUrl` was a parsing slip). 20 flagged: 11 to replace (food hero with a
posed close-up, a blurred Drakensberg view, two weak entry images incl. a residence-permit scan, a second Old Harbour view,
a Ferrari shopfront, a close-up guest at Sabi Sabi, a strap in frame, a second Knysna Heads view, a near-duplicate
Skukuza airport sign, a generic road), 2 hero reorders (johannesburg, trip-cost), 4 recaptions, 3 kept.

## Verdict

The edition passes the recheck and the shared-fact test after alignment; one blind score (panorama-route) misses.
Under `docs/english-workflow.md` the acceptor does not send it back: every pattern above was fixed across all 22
guides in the fact-check packets and the cross-guide sweep (see the edition log).
