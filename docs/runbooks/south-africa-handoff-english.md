# South Africa English edition: writer's handoff

Writer: Claude, 2026-12-01, branch `claude/south-africa-english` (draft PR #8). The coordinator ran six writers in
parallel, one owner per guide; finishing with blind third-party scores followed on 2026-12-02. Plan:
`docs/south-africa-plan.md`; brief: `docs/south-africa-writing-brief.md`; research: `YukiIkemori/others`,
`research/africa/south-africa/`. Every guide is `review.status: "drafted"` with no `factCheckedOn`. The country
stays `hidden`. The stage record is `docs/editions/south-africa.md`.

## Process

1. Six writers, each owning 3–4 guides end to end (official pages re-opened with `tools/readpage.py`, ≥4 photos each,
   every photo viewed at 800 px).
2. Blind score 1 by editors who had not written the guide (`africavela-review-english/briefs/editor.md`).
3. Fix round 1 by each writer to the scorer's list, with shared decisions for the edition (fees, Gautrain, distances,
   safety lines).
4. Consistency sweep across all 22 guides by one editor: distances, Plaisir tasting, festival dates, fee wording,
   car-hire rate, malaria, bunny chow, Vioolsdrift, the 14-day route, advisory lines.
5. Blind score 2 by four new editors who had not seen score 1.
6. Fix round 2 to the score-2 lists (the 2026-12-01 handoff stopped here).
7. Rounds r3–r7 (2026-12-01): independent scorers who could read `content/` and its `review.notes`, so not counted
   as final; a fixer worked each list.
8. Fully blind rounds (`blind` to `blind13`, 2026-12-01/02): scorers saw only the guide text without its review block
   (see "How to rescore blind"); each guide was fixed and rescored by new scorers until it reached 8.5. Shared facts
   were aligned across guides between rounds (edition log, "Shared facts aligned").
9. Finish gate (2026-12-02): tests, build, validate, preview, article_check, edition_lint and URL check.

## Per guide

Scores out of 10 against AsiaVela's beppu and nusa-penida (= 9); target 8.5. "r3–r7" is the guide's last
non-blind round; "Final blind" is its last fully blind score. Fixes per round are in each guide's `review.notes`.

| Guide | Score 1 | Score 2 | r3–r7 | Final blind | Open items |
|---|---:|---:|---:|---:|---|
| first-trip-south-africa | 7.5 | 8.0 | 8.5 | 8.6 | Skukuza car-hire base rate and SANParks drive prices, so the rest camp is given as a unit price, not an all-in total; Kruger fee, Robben Island fare and the 11-month booking window rest on second-hand sources |
| entry-south-africa | 8.0 | 8.5 | 8.6 | 8.6 | Visa fee and processing time (dha.gov.za 403); "visa needed" rests on absence from DIRCO's lists |
| transport-south-africa | 7.5 | 8.0 | 8.7 | 8.6 | Intercape, Rovos and Blue Train routes and fares (403, bot challenge); Greyhound departures only in its booking engine; ride-hail fares only in the apps |
| best-time-south-africa | 7.5 | 8.0 | 8.6 | 8.7 | Kruger gate times from an operator and a visitor guide (sanparks.org); sea temperatures; 2027 Whale Festival date; 2027 terms 3–4 follow the DBE gazette |
| where-to-stay-south-africa | 7.3 | 7.5 | 8.6 | 8.7 | SANParks rest-camp tariffs (Siyabona guideline rates); parking per city base |
| festivals-and-events-south-africa | 6.5 | 8.0 | 8.5 | 8.6 | AfrikaBurn 2027 dates and tickets (Cloudflare); Reed Dance 2027; Two Oceans international package price; Oyster Festival 2027 programme |
| food-south-africa | 6.5 | 8.0 | 8.6 | 8.6 | Kalky's, Bunny Bar and Cane Cutters publish no prices; Oude Werf menu last updated May 2024; Southern Sun's 5312 menu (Cloudflare) |
| money-south-africa | 7.0 | 7.5 | 8.7 | 8.6 | ATM fees and limits for foreign cards (no bank publishes them; Standard Bank invalid request, Capitec Cloudflare); SANParks guide tipping |
| health-and-safety-south-africa | 7.5 | 8.0 | 8.6 | 8.7 | US State Department level (travel.state.gov 403, US embassy human verification); Smartraveller (dropped connection); no private hospital near Kruger; ER24 and Netcare 911 fees |
| solo-female-travel-south-africa | 6.8 | 7.5 | 8.5 | 8.6 | SANParks drive prices; FlySafair days (script-rendered); Citi Hopper and Centurion airport fares; priced guided Table Mountain hike |
| south-africa-trip-cost | 8.4 | 8.0 | 8.3 | 8.7 | Kruger, Boulders and Storms River fees from press or operator reports; no Stellenbosch by-the-glass list; The Fat Fish wine list dated December 2024 |
| cape-town | 7.0 | 8.0 | 8.6 | 8.7 | Robben Island fare from Cape Town ETC, not the museum (403); ride-hail fare; no fifth City Bowl food item |
| cape-winelands | 6.5 | 7.7 | 8.6 | 8.6 | Airport transfer fare to Stellenbosch or Franschhoek; Wine Tram and Vine Hopper transfers on request; Village Museum fee; Spier's 2025 braai menu |
| hermanus | 6.5 | 8.1 | 8.6 | 8.6 | Whale-season 2027 room rate (Lekkeslaap and TravelGround bot wall); Baz Bus westbound time; Bientang's Cave hours; museum fee |
| garden-route | 7.5 | 7.4 | 8.5 | 8.6 | Storms River Mouth gate hours and the Wilderness 2026/27 fee (sanparks.org); Storms River fee from Gecko Tours; Featherbed departure times |
| kruger-national-park | 6.5 | 7.0 | 8.7 | 8.7 | Gate times, rest-camp tariffs, sunset and night-drive prices, 2026/27 pre-booking fee (sanparks.org, Lekkeslaap); fee "about ZAR 692" from ATTA and an operator; Skukuza car-hire rate; eatout.co.za Cloudflare |
| panorama-route | 6.0 | 6.5 | 8.6 | 8.5 | MTPA 2026/27 tariff and gate-hours page (mtpa.co.za, mpumalanga.com 403); Swadini fee; cruise departure times; no dated menu near Pilgrim's Rest, Sabie or Blyde |
| drakensberg | 6.5 | 7.5 | 8.6 | 8.6 | Ezemvelo 2026/27 fees (2025/26 labelled); Lesotho road toll and Sani border-post regular hours; Sani Pass Tours price; trail distances from SA-Venues; central-Berg menu prices |
| johannesburg | 7.0 | 8.0 | 8.5 | 8.5 | Hector Pieterson fee and opening days (Gauteng Tourism gives 10:00–17:00 only); Mandela House hours; Gautrain airport–Sandton time; Cradle operator price; Liliesleaf status |
| durban | 6.0 | 7.0 | 8.6 | 8.6 | Budget and upper beachfront hotel (Southern Sun, Garden Court Cloudflare); stadium arch and Segway prices; Sharks Board boat trips; fuel after the December adjustment |
| south-africa-10-days | 8.0 | 7.9 | 8.5 | 8.6 | Wine Tram transfer price; Storms River fee from Gecko Tours |
| south-africa-14-days | 7.0 | 8.3 | 8.6 | 8.6 | Rest-camp version leaves out Skukuza car hire and fuel, Kruger meals and SANParks drives; Storms River shore-trail length |

All 22 guides reached the 8.5 target blind (first-trip last, at 8.6/8.6 in blind16); johannesburg and panorama-route
sit exactly on it. The acceptor and fact-checker should start with the guides whose gaps sit behind SANParks:
kruger-national-park, south-africa-14-days, garden-route and where-to-stay-south-africa.

## How to rescore blind

1. Copy each guide to a scratch folder under `.work/` with the `review` block removed (nothing else changed), and
   score only those copies; refresh a copy after every fix.
2. Give the scorer a brief that forbids opening `content/`, the rest of `.work/`, `docs/editions/`, `docs/runbooks/`
   and git history, and lets it grep the other blind copies for consistency.
3. Rubric `.claude/skills/africavela-review-english/briefs/editor.md`, `docs/english-edition-rules.md` §8, 9, 14
   (with "All-in budgets") and 15; references AsiaVela `japan/en/beppu.json` and `indonesia/en/nusa-penida.json`
   (= 9). House policy is not a defect: Stay22 only, no boxes on planning guides, plain gap sentences for blocked
   official pages.
4. The scorer writes "SCORE: x.x", findings by criterion and a numbered edit list. A different agent fixes; new
   scorers score the next round. Use two scorers when a guide swings between rounds.

## Edition-wide decisions and gaps

- SANParks (sanparks.org) returns a Cloudflare challenge to scripts and was never circumvented. The Kruger daily
  conservation fee ("about ZAR 692 per international adult per day") rests on ATTA trade press and an operator page;
  Boulders is "about ZAR 282 per international adult from 1 November 2026"; Storms River Mouth ZAR 422 is the
  2026/27 rate Gecko Tours lists; Cape Point (ZAR 595) comes from the Cape Point Partnership page. Kruger gate times
  come from Hello Marloth and Kurt Safari, rest-camp rates from Siyabona. The acceptor should replace them from
  SANParks' 2026/27 tariff if it can be read.
- Robben Island: ZAR 600 international (Cape Town ETC, 12 September 2026), booked on the museum's website.
- Distances settled once: central Cape Town to Stellenbosch about 50 km, Franschhoek 75, Hermanus 120, George 430,
  Knysna 490; from Cape Town International to Knysna 473; George Airport–Knysna 71; O. R. Tambo–Hazyview about 385.
- Gautrain from gautrain.co.za: daily 05:30–20:30, airport fare ZAR 228.
- Car hire: Pace Group D automatic ZAR 615 a day (665 from 10 December to 10 January, 535 from 16 April 2027).
- Fuel: 93 unleaded inland ZAR 29.87 on the Kruger side; money lists 95 (ZAR 29.37 coastal / 30.24 inland, DMPR
  November 2026).
- Budgets: trip-cost for two 42,000 / 58,400 / 98,400; 10-day mid 58,400; 14-day lodge 156,200, rest camp 88,300
  (partial). Shared menus: Drydock November 2026 and The Fat Fish winter 2026 PDFs. The full alignment list is in
  the edition log.
- Lineup change: the 14-day itinerary is Cape Town 4, Knysna 4, Hermanus 1, Kruger 4 (13 nights); LINEUP.md's
  4+4+4 was twelve. The trip-cost guide prices the 10-day route (nine nights).
- Region map: spec `docs/research/area-maps/regions-south-africa.json` (first-trip, best-time, where-to-stay, after
  section 0). `validate.py` rejects an areamaps file for an unpublished guide, so the files are not committed:
  build them with `python3 tools/area_map_build.py docs/research/area-maps/regions-south-africa.json` when the
  guides are marked reviewed, then `tools/area_map_preview.py`. Area names need `names` for the 14 languages.
- Publish-stage items not done here: `site/image-licenses.json` and `site/photo-copy.json` home-hero rows, og images,
  and the South Africa row of `site/entry-table.json` (15 languages).
- Blocked pages and the browser-user-agent attempt (refused by the permission system, not retried) are listed in the
  edition log; no bot wall was bypassed.

## Checks at handover (finish gate, 2026-12-02)

- Unit tests: 344 OK (1 skipped). Build 106 pages, none indexable (country hidden); validate 0 errors.
- Preview copy (country public, guides published in the copy only): 141 pages, 37 indexable, all 22 guides validate;
  80 og:image/twitter:image errors on 16 hub and common pages (publish-stage asset).
- `article_check.py`: all 22 report only "published without review.factCheckedOn" (expected for drafts).
- `edition_lint.py south-africa`: 0 errors, 25 warnings, all official compound names (KwaZulu, FlySafair, MyCiTi,
  SkyWalk, AfrikaBurn, MobiApp, PortsWood, MacKenzie).
- `edition_lint.py south-africa --urls`: 17 non-2xx: 403 ×3 (burningman.org, ireland.ie, onsafariafrica.com),
  406 ×12, 409 ×1 (fernkloof.org.za), all automated-client refusals; the one 404 (City of Johannesburg Hector
  Pieterson page) was replaced by Gauteng Tourism.

## Photos

106 photos, each viewed at 800 px. Photo licence to recheck: `cape-town-1` (the Commons page states CC BY 1.0
attribution text while the ledger records CC BY 3.0; the Commons API rate-limited the check).

## Next

PR #8 stays a draft. Next: the independent English review and fact-check (`africavela-review-english`) by an agent
that neither wrote nor fixed these guides, then translation; Yuki asked to stop before translation for now.
