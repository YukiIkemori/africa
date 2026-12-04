# Rwanda English acceptance audit — 3 December 2026

Acceptor: Claude (acceptance session; did not write, fix or score the drafts). Branch `claude/lucid-fermat-kh523i`
(draft PR #22). The precheck ran first in this session (see the edition log, "English precheck"); every check below
used fresh workers that had not verified or edited the sampled guides.

## Mechanical gate
- `article_check.py`: all 19 report only "published without review.factCheckedOn" (expected before review).
- `edition_lint.py rwanda`: 0 errors; warnings are official compound names (MoMo, OpenStreetMap, RwandAir, CityBlue,
  EcoCenter, DirectPay) and three where-to-stay boxes without one band (no published dated rate).
- `edition_lint.py --urls`: no 404; 403/000/406/500 only from bot-protected hosts (visitakagera.org, visitnyungwe.org,
  visitrwanda.com, kwitaizina.rw, rdb.rw, millecollines.rw, kariburwanda.com, rra.gov.rw); their pages and PDFs were
  read with readpage/pdftotext. The 403 Nominatim URL was replaced with OSM node links.

## 40-claim recheck (seed 51203): 35 agree, 5 miss (limit 2)
1. akagera:8f6dbb114a2f — Mihindi camp facts quoted under the price-list URL; they are on the camping page (provenance).
3. nyungwe:c516fc872013 — "leaves you only one full morning" is the guide's inference (should be general).
5. first-trip:270652920f06 — "apply with the receipt, then buy the permit": RDB's discount form is itself the purchase.
6. gorilla-trekking:99a3744a15e7 — "all work from the same permits" overstates "provides employment for ... rangers".
27. volcanoes:32390d4aee67 — RDB says caves visits start "from the Park Headquarters in Musanze"; the guide says
    "at Kinigi" on RDB's authority (booking-critical wording).
Patterns: page quoted under the wrong URL; the guide's own inference marked ok; place names added to official wording;
reseller (African Spice Safaris) lodge rates; 2025-2026 Nyungwe sheet used for 2027 dates; RDB's 7-day approval
condition left out in places. Arithmetic re-added correctly in every derived claim sampled.

## 30 `general` claims (seed 51203): 29 truly general, 1 miss (first-trip "07:00 briefing at Kinigi", should be ok).

## 10 shared facts: all identical across the 19 guides
Gorilla permit USD 1,500 / low-season 1,050; reschedule 20%; Ebola 30 days; RURA Nyabugogo–Musanze RWF 3,821; driver
USD 350 + 40 allowance; Kigali centre–Kinigi 105 km, airport–Kinigi 117 km; Uwinka Guesthouse USD 115 / 145; memorial
"at least an hour and a half"; BNR rate (RWF 1,478.27, "about 1,480"); Akagera entry USD 100 / 150.

## Blind scores (seed 6613; review-free copies; Kenya reviewed guides as the 9-point reference, AsiaVela models not in
this environment)
| Guide | Writer's final | Blind | Result |
|---|---:|---:|---|
| entry-rwanda | 8.8 | 7.5 | miss (below 8; >1 below writer) |
| first-trip-rwanda | 8.6 | 8.0 | pass |
| food-rwanda | 8.6 | 7.0 | miss |
| health-and-safety-rwanda | 8.7 | 8.0 | pass |
| nyungwe | 8.6 | 7.0 | miss |
No scorer found a wrong fact; the findings were repetition, government-against-government passages, research
narrative, missing named places (food) and westward pointers and a non-all-in total (nyungwe). Each list became the
contract for its guide (`.work/review/rwanda/contracts/`). Items that conflict with Yuki's rulings (meals outside Kigali
out of totals) or the edition's round-7 ruling (no pre-dawn chimpanzee trek in plans) were not taken.

## Photos (precheck step, before this audit)
84 opened, 22 flagged, 16 replaced, 1 recaptioned, heroes and order fixed; 57 licences checked on Commons, all match.

## Verdict
The recheck misses the limit (5 of 40) and three blind scores are below 8. Under `docs/english-workflow.md` the
acceptor does not send the edition back: the patterns are fixed across every guide in the review fact-check (step 2),
with a deeper second check of the booking-critical guides, and the five contract lists are closed by checklist.
