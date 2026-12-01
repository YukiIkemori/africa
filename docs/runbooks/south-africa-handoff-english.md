# South Africa English edition: writer's handoff

Writer: Claude, 2026-12-01, branch `claude/south-africa-english` (draft PR #8). The coordinator ran six writers in
parallel, one owner per guide. Plan: `docs/south-africa-plan.md`; brief: `docs/south-africa-writing-brief.md`;
research: `YukiIkemori/others`, `research/africa/south-africa/`. Every guide is `review.status: "drafted"` with no
`factCheckedOn`. The country stays `hidden`.

## Process

1. Six writers, each owning 3–4 guides end to end (official pages re-opened with `tools/readpage.py`, ≥4 photos each,
   every photo viewed at 800 px).
2. Blind score 1 by editors who had not written the guide (`africavela-review-english/briefs/editor.md`).
3. Fix round 1 by each writer to the scorer's list, with shared decisions for the edition (fees, Gautrain, distances,
   safety lines).
4. Consistency sweep across all 22 guides by one editor: distances, Plaisir tasting, festival dates, fee wording,
   car-hire rate, malaria, bunny chow, Vioolsdrift, the 14-day route, advisory lines.
5. Blind score 2 by four new editors who had not seen score 1.
6. Fix round 2 (the last allowed) to the score-2 lists. No re-scoring after it.

## Per guide

| Guide | Score 1 | Score 2 | Main fixes after score 2 | Open items |
|---|---:|---:|---|---|
| first-trip-south-africa | 7.5 | 8.0 | Visa line lists every passport needing a visa; Kruger size; Airlink fare; 14-day cost | Robben Island fare |
| entry-south-africa | 8.0 | 8.5 | Research line removed; overland section with six neighbours | Visa fee and processing time (dha.gov.za 403); "visa needed" rests on absence from DIRCO's lists |
| transport-south-africa | 7.5 | 8.0 | Airlink fare, one car rate, fuel cost, MyCiTi single-trip card | Ride-hail fare; airline sites 403 |
| best-time-south-africa | 7.5 | 8.0 | Whale wording, 2027 festival date unpublished, season months, seasonal lodge price | South-easter (capetown.travel bot wall); 2027 terms 3–4 follow the DBE gazette (gov.za differs) |
| where-to-stay-south-africa | 7.3 | 7.5 | 36 stays; Drakensberg district; Hazyview advice as Kruger | SANParks rest-camp tariffs (403); no Graskop or Plettenberg Bay district |
| festivals-and-events-south-africa | 6.5 | 8.0 | Cape Town Marathon date and Majors status from the organiser; 100th Comrades; Durban July ticket; no Langa venue | AfrikaBurn (bot wall), Joy of Jazz, unpublished ticket prices |
| food-south-africa | 6.5 | 8.0 | Named bunny chow places; kota; biltong history; asOf | No Durban meal-cost row |
| money-south-africa | 7.0 | 7.5 | Meal and tasting prices; per-day costs from trip-cost; tipping and cash cut to one line each | No published safari tip figure; no official fuel price per litre |
| health-and-safety-south-africa | 7.5 | 8.0 | Warnings once each; tap water; private hospital groups | US advisory level (403); no dated doctor's fee |
| solo-female-travel-south-africa | 6.8 | 7.5 | Baz Bus and sightseeing prices in the answer; Wine Tram and Soweto tour; cautions cut | No priced guided Table Mountain hike; no hostel with a dated rate |
| south-africa-trip-cost | 8.4 | 8.0 | Drive back as default ending; day-10 dinner dropped; drinks basis; totals 40,900 / 57,900 / 102,100 for two | Storms River Mouth fee not in totals (no page states it); Kruger/Boulders fees from the press |
| cape-town | 7.0 | 8.0 | Hiking group four or more; District Six day; MyCiTi card wording | Robben Island fare and departures (403) |
| cape-winelands | 6.5 | 7.7 | Vine Hopper ZAR 450; costed tram day; five dishes; Village Museum, Jonkershoek | Tram transfer price; harvest dates; Plaisir ZAR 110 page now 404 |
| hermanus | 6.5 | 8.1 | Local seafood food box; Old Harbour Museum; Creation tastings | Whale crier (no official page); transfer price; whale festival 2027 dates unpublished |
| garden-route | 7.5 | 7.4 | Book-first in the answer; Bloukrans 37 km by road; local food box | Storms River Mouth fee (403); Featherbed and cruise prices |
| kruger-national-park | 6.5 | 7.0 | No hotel in the answer; all-in self-drive budget about ZAR 17,450 for two; Phabeni warning once | Gate times, rest-camp and guided-drive prices (SANParks 403); fee "about ZAR 692" from the travel press |
| panorama-route | 6.0 | 6.5 | Duration line, book-first, day cost, food box | MTPA levies and hours (mtpa.co.za 502, latest readable schedule 2023/24); Gorge Lift price (403) |
| drakensberg | 6.5 | 7.5 | Thendele and Witsieshoek first, Witsieshoek ZAR 1,385 pp; rock-art figure; flash line credited | Ezemvelo 2026/27 fees and gate hours not published; Thendele rate; Sani Pass border hours |
| johannesburg | 7.0 | 8.0 | Two-day plan around Monday closures; food box; Maboneng wording as France | Hector Pieterson fee and hours; Mandela House hours; airport-to-Sandton journey time |
| durban | 6.0 | 7.0 | Five dishes at named places; France cited once; Valley of a Thousand Hills stop | Airport transfer fare; Sharks Board times (403); SkyCar price |
| south-africa-10-days | 8.0 | 7.9 | Day 6 without drinking and driving; own mid budget ZAR 57,900 for two; Wine Tram and Robben Island in the answer; route map ends in Cape Town | Robben Island fare; Storms River fee |
| south-africa-14-days | 7.0 | 8.3 | Travel-press basis once in the body; Robben Island as day-2 option | Airlink "from ZAR 3,216" does not say one way or return |

Guides below 8.5 after the second round (all except entry) are listed for the acceptor. The weakest are
panorama-route, kruger-national-park and durban, where the missing facts sit behind blocked official pages.

## Edition-wide decisions and gaps

- SANParks (sanparks.org) returns 403 to scripts and was never circumvented. The Kruger daily conservation fee
  ("about ZAR 692 per international adult per day") and the Boulders fee ("about ZAR 282") rest on travel-press
  reports and say so once per guide; Cape Point (ZAR 595) comes from the Cape Point Partnership page. The acceptor
  should replace them from SANParks' 2026/27 tariff if it can be read.
- Distances settled once: central Cape Town to Stellenbosch about 50 km, Franschhoek 75, Hermanus 120, George 430,
  Knysna 490; from Cape Town International to Knysna 473; George Airport–Knysna 71; O. R. Tambo–Hazyview about 385.
- Gautrain from gautrain.co.za: daily 05:30–20:30, airport fare ZAR 228.
- Car hire: Pace Group D automatic ZAR 615 a day (665 from 10 December to 10 January, 535 from 16 April 2027).
- Lineup change: the 14-day itinerary is Cape Town 4, Knysna 4, Hermanus 1, Kruger 4 (13 nights); LINEUP.md's
  4+4+4 was twelve. The trip-cost guide prices the 10-day route (nine nights).
- Region map: spec `docs/research/area-maps/regions-south-africa.json` (first-trip, best-time, where-to-stay, after
  section 0). `validate.py` rejects an areamaps file for an unpublished guide, so the files are not committed:
  build them with `python3 tools/area_map_build.py docs/research/area-maps/regions-south-africa.json` when the
  guides are marked reviewed, then `tools/area_map_preview.py`. Area names need `names` for the 14 languages.
- Publish-stage items not done here: `site/image-licenses.json` and `site/photo-copy.json` home-hero rows, og images,
  and the South Africa row of `site/entry-table.json` (15 languages).

## Checks at handover

- `article_check.py`: all 22 report only "published without review.factCheckedOn" (expected for drafts).
- `edition_lint.py south-africa`: 0 errors, 20 warnings, all official compound names in source descriptions
  (FlySafair, MyCiTi, KwaZulu-Natal, SkyCar, SkyWalk, MobiApp, PortsWood), explained in review.notes.
- `edition_lint.py south-africa --urls`: eight non-2xx answers (fernkloof.org.za 409, westerncape.gov.za Old Harbour
  Museum 404, durbanbotanicgardens.org.za 406, featherbed.co.za 403, hermanuswhalefestival.co.za 406, iziko.org.za
  000, plaisir.co.za /taste/ 404, plett-tourism.co.za 406). Most are bot protection; Plaisir and the Old Harbour
  Museum page need a new URL at review.
- Build and validate pass (the drafts are not built). A preview copy with every guide set to published and the
  country public passed validate except the publish-stage og-image checks.
- Unit tests: 344 passed.

## Photos

106 photos, each viewed at 800 px. Photo licence to recheck: `cape-town-1` (the Commons page states CC BY 1.0
attribution text while the ledger records CC BY 3.0; the Commons API rate-limited the check).
