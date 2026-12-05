# Mauritius English edition: writer's handoff

Writers: Claude, 2026-12-01 to 2026-12-02 (first writer, paused) and 2026-12-05 (finishing writer). Branch
`claude/mauritius-english`, draft PR YukiIkemori/africa#9. Plan: `docs/mauritius-plan.md`; research:
`YukiIkemori/others`, branch `claude/africa-research`, `research/africa/mauritius/`. Every guide is
`review.status: "drafted"` with no `factCheckedOn`; the country stays `hidden`; no translation. Edition state and
the finish gate: `docs/editions/mauritius.md`.

## Process

1. 2026-12-01/02: 20 guides drafted; fix rounds against blind scores until 14 passed 8.5
   (`docs/runbooks/mauritius-english-resume.md` has the decisions of those rounds).
2. 2026-12-05: `origin/main` merged; the six open guides scored afresh, fixed twice (rounds A and B), scored after
   each round. Each score came from a new headless scorer that saw only a copy of the guide without its `review`
   block, `.claude/skills/africavela-review-english/briefs/editor.md`, the rules and the two AsiaVela references
   (no sibling guides, no earlier scores, read-only tools). Score texts are in `.work/score/r1`-`r3`
   (git-ignored). Stop rule reached: two rounds, then a closing checklist.
3. Calibration of that scorer: grand-baie-and-the-north 8.0 (passed earlier at 8.6), blue-bay-and-mahebourg 7.5
   (passed earlier at 8.5).

## Per guide

| Guide | Blind scores | Final | Fixed on 2026-12-05 | Open items |
|---|---|---:|---|---|
| where-to-stay-mauritius | ... 8.3 (2 Dec); 7.3, 7.0, 7.5 | 7.5 | Concrete book-first line without a hotel in the answer; LUX* "60 days" narrative and the December-percentage line replaced; budget six nights MUR 20,800 (was 20,900, sum of rounded lines); fee and cyclone repeats cut; Astroea adults only; related adds 7-days and trip-cost; unused sources cut | Rates are one-night KAYAK stays of 3-9 Dec; no Belle Mare all-inclusive price; no coast-by-month weather (no source); 43 sources with research wording |
| flic-en-flac-and-the-west | ... 8.0 (2 Dec); 7.3, 7.6, 7.4 | 7.4 | Four-day plan (boat, spare/Tamarin, Casela); answer commits to four nights and swaps the unpriced dawn taxi for the hire car; dated model for two before the room (MUR 40,800); FCDO named on theft | Casela day ticket not published as text; BlackRiver Charters "on request"; Martello and salt-pan hours/fees; Karlos swim or watch-only; beach-stand lunches and drinks named as extra |
| le-morne | ... 8.0 (2 Dec); 7.5, 7.6, 7.6 | 7.6 | Section 2 closure dated to the Trust's notice of 6 Oct 2026 (Cabinet only took note on 2 Oct); three nights in the answer, boat day as the December-March booking; model for two before the room (MUR 42,500, boat variant 29,700); "as listed", "guided group's pace", "as read on" cut | Food box: three items from the Wapalapam/Enso group; no summit height; 49 sources; car or taxi for the three days not priced |
| mauritius-trip-cost | ... 7.8 (2 Dec); 7.5, 7.4, 7.0 | 7.0 | Breakfasts priced locally (Mugg & Bean MUR 245 near Mahébourg, Wapalapam MUR 390 at Le Morne); totals 102,100 / 153,500 / 326,000; food paragraphs turned into a per-level table; worked mid-range day (day 5, MUR 18,400 with 10%); research sentences and four-decimal rates out of reader copy; GBP 1,230 | Rooms at early-December "from" rates while the December averages are much higher (budget +MUR 25,700, upper +103,100, stated); mid Grand Baie breakfasts and Île aux Aigrettes outside the total; flight fare window (10-24 Dec) vs "first half of December"; upper level eats at mall/delivery prices; 57 sources |
| mauritius-10-days | ... 8.3 (2 Dec); 7.4, 7.7, 7.5 | 7.5 | Budget aligned (MUR 153,500 for two); proxy breakfast removed; coral garden and Chamarel Waterfall described; car age, excess and cyclone booking at Day 1; Day 6 walk duration and afternoon; dish prices shown singly; crime line attributed to the FCDO | Île aux Aigrettes fee; Grand Baie breakfasts; Day 7 thin; carbonara/pizza meals in the mid model; 98 sources |
| mauritius-7-days | ... 8.2 (2 Dec); 7.5, 8.0, 7.8 | 7.8 | Budget MUR 129,000 for two (216,200-222,400 with London flights); tasting before the mountain drive, luggage on moving day, Day 3 breakfast after the walk and lunch at Enso; Chamarel Waterfall; excess sourced; Day 7 for a mid-afternoon flight | Grand Baie breakfasts, first-evening drinks and the airport lunch come out of the 10% or sit outside; one operator per boat day; drive times are router figures |
| first-trip-mauritius | passed (2 Dec) | ≥8.5 | Per-day figure MUR 15,300 for two (about EUR 290), MUR 8,800 besides the room; breakfast basis and sights list aligned with trip-cost | - |
| money-mauritius | passed (2 Dec) | ≥8.5 | Same alignment as first-trip | - |
| entry-mauritius | passed | ≥8.5 | - | Official travel-form site 404; Ministry of Health yellow-fever list not readable (WHO list used, said in the text) |
| transport-mauritius | passed | ≥8.5 | - | Metro fares read from 2023 images; bus fares from expat.com (secondary) |
| health-and-safety-mauritius | passed | ≥8.5 | `--urls` 406 note | US advisory 403, not cited |
| solo-female-travel-mauritius | passed | ≥8.5 | `--urls` 406 note | - |
| food-mauritius | passed | ≥8.5 | `--urls` 403 note | - |
| port-louis | passed | ≥8.5 | - | - |
| chamarel-and-black-river-gorges | passed | ≥8.5 | - | Happy Days source row names a stay date now past |
| belle-mare-and-the-east | passed | ≥8.5 | - | - |
| grand-baie-and-the-north | 8.6 | 8.6 | - | No priced café breakfast in the town (affects the budgets) |
| festivals-and-events-mauritius | 8.5 | 8.5 | `--urls` 403 notes | Calendar rows for 2027 holidays not yet in `site/calendar.json` |
| best-time-mauritius | 8.5 | 8.5 | - | No source for sea temperature or wind by coast |
| blue-bay-and-mahebourg | 8.5 | 8.5 | - | Île aux Aigrettes fee and boat times not published |

"..." stands for the first writer's earlier rounds, listed in each guide's `review.notes`.

## Finish pass, 2026-12-05

Fix rounds 2-3 and sweeps after the handover are summarised in `docs/editions/mauritius.md` (section "Finish pass"); checklist results in `docs/runbooks/mauritius-english/finish-check-2026-12-05.md`.
