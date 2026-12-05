# Rwanda English edition: writer's handoff

Writer: Claude, 2026-12-01 to 2026-12-03. Branch `claude/lucid-fermat-kh523i` (this session could not push to
`claude/rwanda-english`, the branch of draft PR YukiIkemori/africa#11; draft PR YukiIkemori/africa#22 replaces it, and the working branch holds all of #11's
commits plus `main`). Plan and lineup: `docs/rwanda-plan.md`; brief: `docs/rwanda-writing-brief.md`; research:
`YukiIkemori/others`, `research/africa/rwanda/`. Every guide is `review.status: "drafted"` with no
`factCheckedOn`, `photosApprovedOn` or `offersCheckedOn`. The country stays `hidden`; `site/country-policy.json`
was not touched. No translation was made (Yuki, 2026-12-01: English only, up to the check).

## Process

1. Writers each owned two to four guides end to end, re-opened official pages with `tools/readpage.py` (PDFs with
   pdftotext), used at least 4 photos per guide and viewed every photo at 800 px.
2. Blind scoring by editors who had neither written nor edited the guide and never saw an earlier score
   (`docs/runbooks/rwanda-english/scorer-brief.md`; the accepted Kenya guide of the same type as the 9-point model;
   pass mark 8.5; a wrong booking-critical fact caps a guide at 8.0). Each round used a fresh scorer.
3. Fix rounds to each scorer's list (`fixer-brief.md`, one fixer per guide), against the edition rulings in
   `docs/runbooks/rwanda-english/shared-facts.md` (rounds 1-7). Guides stuck below 8.5 got a restructuring pass
   (festivals, where-to-stay, entry).
4. A consistency audit across all 19 guides (`audit-consistency.md`) and a photo audit (`audit-photos.md`) after
   the first passes. The audit changed the plans (no pre-dawn chimpanzee trek, no arrival after dark, every
   activity in the totals), so every guide was rescored after it.
5. After the last fixes, every guide changed after it passed got one more blind score (rounds `final`, `last`,
   `confirm` in `scores.md`).

## Per guide

Blind scores in order (each from a different scorer). Full log: `docs/runbooks/rwanda-english/scores.md`; score
texts in `.work/rwanda/scores/` (git-ignored).

| Guide | Scores | Final | Main fixes | Open items for the acceptor |
|---|---|---:|---|---|
| first-trip-rwanda | 8.3, 8.5, 8.6, 8.6, 8.5, 8.6 | 8.6 | Totals from trip-cost round 7; answer box prices the nine-day plan by season (5,320 / 5,480 / 5,980 per person); booking order: lodge + activity, discount application, then the USD 1,050 permit | No "before you fly" block (malaria, SIM, tips, USD 10,000 declaration); s3 still calls the trip-cost route "ten days" beside the nine-day plan |
| entry-rwanda | 8.3, 8.6, 8.2, 8.8 | 8.8 | East Africa Tourist Visa now Rwanda + Uganda only, with Kenya's own eTA (USD 30) and insurance, as entry-kenya; RRA duty-free allowances | Yellow-fever transit rests on the 2023 WHO list (no transit clause); CDC 403; eac.int 403 |
| transport-rwanda | 8.2, 8.2, 8.5, 8.6, 8.5, 8.6 | 8.6 | Door-to-door times for the two long days; Akagera bus access; chimpanzee 05:30 ruling | No readable source for driving side or Kigali ride-hailing; Musanze trek-morning vehicle "agreed locally" (musanze budgets USD 350) |
| best-time-rwanda | 8.3, 8.4, 8.4, 8.7, 8.7 | 8.7 | WMO station tables (Kigali 254, Musanze 1507); lodge seasons | No whole-trip cost by season (link to trip-cost would lift it) |
| where-to-stay-rwanda | 8.3, 8.4, 8.2, 8.4, 8.7, 8.4, 8.4, 8.6 | 8.6 | Restructured: two-nights-all-in tables; Kinigi top lodges (Bisate, Singita, One&Only named); Uwinka band | Lint: Kinigi, Musanze and Nyungwe boxes lack one band (no Kinigi budget lodge, no dated Musanze mid-range rate); Munazi banded upper; One&Only no rate; Bisate/Magashi levy unpublished |
| festivals-and-events-rwanda | 7.8, 8.4 ×6, 8.6, 8.6 | 8.6 | Restructured; coordinator pass replaced unsourced lines with sourced ones; lodge seasons sourced | Kwita Izina access for independent visitors unclear on kwitaizina.rw; Hobe and Film Festival rest on an undated Visit Rwanda page; 2027 Eid dates differ by a day from festivals-and-events-kenya (moon-dependent) |
| food-rwanda | 7.8, 8.4, 8.2, 8.2, 8.4, 8.6, 8.4, 8.6 | 8.6 | Named Kigali places with menu prices; meal ruling outside Kigali; "What a meal costs" section; lodge meal basis from the rate sheets | Musanze, Uwinka and Huye restaurants publish no prices (meal ruling); food box only 3 Kigali items; Musanze Agri Market hours rest on a tour blog (musanze dropped them); no Primus price |
| money-rwanda | 8.2, 8.4, 8.3, 8.3, 8.4, 8.4, 8.7, 8.6, 8.7 | 8.7 | Per-day table = trip-cost ÷ 10 in four seasons; park payment rules; MoMo fees as MTN's page states them | How a visitor registers MoMo unsourced; no airport ATM or bureau source; SipStack dish wording differs from food |
| health-and-safety-rwanda | 7.9, 8.4, 8.6, 8.7, 8.7 | 8.7 | Four-government advisory table; Germany's terror-risk note for Nyungwe and the Rusizi–Nyamagabe road; 05:30 chimp start | No evacuation provider with a published price; US page 403, not cited |
| solo-female-travel-rwanda | 7.8, 8.3, 8.4, 8.4, 8.5, 8.6, 8.6 | 8.6 | Solo costs priced for one; Isange One Stop Centre | No SIM or ride-hailing step; no source for checking an operator licence |
| rwanda-trip-cost | 8.2, 8.4, 8.6, 8.7, 8.8 | 8.8 | Round-7 totals (USD 4,650 / 5,490 / 6,520 per person low season); every activity in the totals | Meals outside Kigali left out by ruling; most 2027 lodge rates unpublished (2026 labelled) |
| kigali | 8.3, 8.4, 8.4, 8.6, 8.8, 8.8 | 8.8 | Memorial package, closures and under-12 rule; RURA taxi fares | Nyandungu hours date from 2022 |
| musanze | 8.0, 8.2, 8.4, 8.4, 8.5, 8.6, 8.5, 8.5 | 8.5 | Caves about 4 km west of town, 11 km from Kinigi; Ruhondo boat wording | Cave logistics (trek morning vs afternoon add-on); no dated mid-range hotel; Hotel Muhabura and Red Rocks have no published price |
| volcanoes-national-park | 8.4, 8.3, 8.5, 8.6, 8.6, 8.7, 8.7, 8.7 | 8.7 | Fossey house sentence (only the graveyard remains); box bands as musanze; caves report at the Kinigi HQ at 07:00 | Amakoro 2027 rates unpublished (research wording still in s7); Kwita Izina 438 count probably to 2025; no "when to go" paragraph; Kinigi–Munazi time wording differs slightly from rwanda-9-days |
| gorilla-trekking-rwanda | 8.3, 8.6, 8.8, 8.8, 8.8 | 8.8 | Refund, reschedule (20%) and low-season rules from the RDB portal | No Uganda/DRC alternatives; RDB "90-minute drive" is to Musanze from Nyabugogo |
| akagera | 8.4, 8.3, 8.6, 8.6, 8.6 | 8.6 | 07:30 boat in the total; 2026-27 price list | Totals unrounded with no buffer; driver's park entry and lunches not in the total; Karenge guide fee RWF 20,000 vs 30,000 between park pages |
| nyungwe | 8.3, 8.4, 8.4, 8.6, 8.6, 8.6 | 8.6 | Uwinka campsite USD 130 for two; no pre-dawn chimp trek; 2025-26 price PDF | Colobus walk start time unpublished; one Nominatim lookup URL returns 403 (replace with an OSM object link); Uwinka café cash policy inferred; Kitabi lodges' park agreement unknown |
| rwanda-5-days | 8.4, 8.6, 8.6, 8.8 | 8.8 | USD 6,900 for two (3,450 each) | Memorial closures and under-12 rule could be added |
| rwanda-9-days | 8.3, 8.4, 8.6, 8.6, 8.6 | 8.6 | Day 8 colobus walk + canopy walkway; loop about 840 km; four season totals | No "what to book, in order" section; free visa nationalities not stated in the cost section |

## Edition-wide decisions and gaps

- **Lineup change (earlier session):** `lake-kivu` was replaced by `musanze` because of the UK, Canada and Germany
  advisories for the DRC border; no guide routes a reader to Lake Kivu, Rubavu, Rusizi or Kamembe. No lineup
  change in the last session.
- **Rulings kept:** meals outside Kigali left out of the totals with one plain sentence (Yuki's "price each item
  locally"); low-season permit USD 1,050 November–May with its two-night condition in full; reschedule fee 20%;
  US advisory page 403, not cited; no pre-dawn chimpanzee trek in any plan; arrive by 17:00.
- **Dates:** sources read on 3 Dec carry `checkedOn` 2026-12-03; a few re-read on 3 Dec before midnight UTC still
  carry 2026-12-02. Guides changed on 3 Dec have `modifiedAt` 2026-12-03.
- **Maps:** the region map spec is fixed (`docs/research/area-maps/regions-rwanda.json`); `validate.py` rejects
  area maps for unpublished guides, so build it when the guides are reviewed.
- **Publish-stage items not done here:** `site/stay-boxes.json` Rwanda events rows, `site/calendar.json` Rwanda
  rows, the Rwanda row of `site/entry-table.json`, image-licence and photo-copy rows, og images.
- **Blocked and never bypassed:** visitakagera.org and visitnyungwe.org (403 to the link checker; their PDFs were
  read), visitrwanda.com (000/500 on some pages), millecollines.rw and kariburwanda.com (406), wisc.pb.unizin.org
  (403), Nominatim (403), theculturetrip.com, rdb.rw news and kwitaizina.rw (000 to the checker, readable with
  readpage), travel.state.gov (403, not cited), eac.int and CDC Yellow Book (403, not used).

## Checks at handover

Run on 3 Dec 2026 after the last content change:

- `article_check.py`: all 19 report only "published without review.factCheckedOn" (expected for drafts).
- `edition_lint.py rwanda`: 0 errors, 28 warnings. 25 flag official names (RwandAir, OpenStreetMap, MoMo,
  DirectPay, CityBlue, EcoCenter); 3 are where-to-stay hotel boxes without one band each (Kinigi has no budget
  lodge with a dated rate, Musanze no dated mid-range rate, Nyungwe only the park-run lodges). Each is explained in
  the guide's `review.notes`.
- `edition_lint.py rwanda --urls`: no 404. 403/000/406/500 only from bot-protected or slow hosts: visitakagera.org
  and visitnyungwe.org (403; their PDFs were read), visitrwanda.com (000/500 on some pages), millecollines.rw and
  kariburwanda.com (406), wisc.pb.unizin.org and Nominatim (403), theculturetrip.com, rdb.rw and kwitaizina.rw (000).
- Build and validate with `--origin https://africavela.com`: 150 pages, 0 indexable (drafts are not built).
- Unit tests: 344 passed.
