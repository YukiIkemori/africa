# Namibia English edition: writer's handoff

Writer: Claude, 2026-12-01 to 2026-12-04 (paused 2 Dec 06:45 UTC, resumed 4 Dec). Branch `claude/namibia-english`
(main merged at 75254ea). Lineup and research: `YukiIkemori/others`, `research/africa/namibia/`. Every guide is
`review.status: "drafted"` with no `factCheckedOn`, `photosApprovedOn` or `offersCheckedOn`. The country stays
`hidden`; `site/country-policy.json` was not touched. No translation was made (Yuki: English only, up to the check).

## Process

1. Writers each owned a few guides end to end, re-opened official pages (`tools/readpage.py`; PDFs with curl and
   pdftotext under a descriptive User-Agent) and used at least 4 photos per guide.
2. Blind scoring by editors who had neither written nor edited the guide and never saw an earlier score
   (`docs/runbooks/namibia-english/scorer-brief.md`; the accepted Kenya or Rwanda guide of the same type as the
   9-point model; pass mark 8.5; a wrong booking-critical fact caps a guide at 8.0). Each round used a fresh scorer.
3. Fix rounds to each scorer's list (`fixer-brief.md`, one fixer per guide), against the edition rulings in
   `docs/runbooks/namibia-english/shared-facts.md` (EDITION DECISION blocks, including the resume-session block
   of 4 Dec).
4. A consistency sweep (`sweep.md`) after the first passes. Every guide the sweep changed got one more blind score
   (the "last" rounds in `scores.md`). Two last scores caught booking-critical errors and capped guides at 8.0
   (fish-river-canyon: the park gate rule; first-trip-namibia: the yellow-fever passport rule); both were fixed
   and passed on a fresh score.
5. After the last scores the coordinator made small wording alignments by script (SADC fee scope, yellow-fever
   passport rule in entry and health, fuel-cash line, shuttle wording, rain months). Each is a review.notes line
   starting "Coordinator 2026-12-04", and a separate read-only check reviewed them.

## Per guide

Blind scores in order (each from a different scorer). Full log: `docs/runbooks/namibia-english/scores.md`; score
texts in `.work/namibia/scores/` (git-ignored).

| Guide | Scores | Final | Open items for the acceptor |
|---|---|---:|---|
| first-trip-namibia | 7.8, 8.0, 8.0, 8.4, 7.9, 8.6, 8.0 (cap), 8.7 | 8.7 | 4x4 row has no excess; season paragraph thin; rate list in the cost section reads like a ledger; no 14-day cost line |
| entry-namibia | 8.2, 8.5, 8.8 | 8.8 | Cash FAQ gives no yes/no; African-passport fee (NAD 1,200 / 600) and cruise fee (NAD 300 a day) not stated; neighbours' visas (KAZA) and Mata-Mata conditions missing |
| transport-namibia | 7.7, 8.0, 7.8, 7.8, 7.8, 8.4, 8.8 | 8.8 | Coast shuttles and Intercape have no fare from their own pages; FlyNamibia Safari 2027 dates unpublished; whole-cab taxi NAD 60 is 4 x the regulated NAD 15 seat fare (practice unsourced) |
| self-drive-namibia | 8.0, 8.3, 8.2, 8.4, 8.2, 8.7, 8.8 | 8.8 | Answer dense; child park fee missing; no December 2026 fuel price was readable (November gazette used) |
| best-time-namibia | 7.7, 8.3, 8.4, 8.6 | 8.6 | Optional polish list in scores.md |
| where-to-stay-namibia | 7.8, 8.3, 8.6, 8.2, 8.8 | 8.8 | Region map not built (validate rejects area maps for unpublished guides); Swakopmund has no real upper-band hotel; the cheapest-bed column mixes meal bases; Deadvlei shuttle NAD 260 rests on Namibian.org |
| festivals-and-events-namibia | 7.8, 8.0, 8.2, 8.4, 8.7 | 8.7 | Lint flags official names (KiKaWi, JuKa, NamEvents) |
| food-namibia | 8.3, 8.4, 8.4, 8.6 | 8.6 | Lint flags McGregor (bakery's name) |
| money-namibia | 8.0, 8.2, 8.3, 8.0, 8.5, 8.4, 8.7 | 8.7 | Per-day levels not in a table; first cash not in the answer; N$10 coin to check on bon.com.na |
| health-and-safety-namibia | 8.4, 8.4, 8.4, 8.3, 8.6, 8.8 | 8.8 | No evacuation provider with a published price; park speed limit (60 km/h) rests on a 2023 news report; no snakes/scorpions line |
| solo-female-travel-namibia | 7.7, 8.2, 8.3, 8.2, 8.3, 8.1, 8.0, 8.6, 8.6 | 8.6 | Tour with a room of your own unpriced (Chameleon publishes no supplement); no flight line; 45 sources |
| namibia-trip-cost | 8.2, 8.6, 8.7 | 8.7 | Subtotal table unrounded; hotelBases have no `hotels` arrays; fuel "plus a little for inland pumps" |
| windhoek | 7.6, 7.9, 8.3, 7.9, 8.2, 8.6, 8.6 | 8.6 | Hotel and rate in the answer box; Heroes' Acre hours unpublished; Uhland "from" rate without season caveat; vetkoek has no trading fallback |
| swakopmund | 7.5, 8.0, 8.4, 8.4, 8.6, 8.7 | 8.7 | Cape Cross hours; nothing on Mondesa/DRC; Dune 7; Go2 return legs |
| sossusvlei | 7.9, 8.2, 8.4, 8.3, 8.6, 8.7 | 8.7 | Gate rule repeated; research lines ("as quoted in December 2026" x6); car hire and drive in not in the budget |
| etosha | 8.3, 8.5 | 8.5 | Passed early; changed since only by the SADC fee-scope wording |
| damaraland | 7.8, 7.6, 8.2, 8.5 | 8.5 | 4x4 months now sourced to the Namib Trails FAQ in self-drive, not cited here |
| fish-river-canyon | 8.0, 8.2, 8.2, 8.3, 8.7, 8.0 (cap), 8.6 | 8.6 | Answer long; curfew said four times; food box rests on a 2013 blog (no current C37 menus); no 2027 small-group hike with a price |
| namibia-10-days | 8.4, 8.3, 8.7, 8.8 | 8.8 | No driving hours per leg; nothing on the Day 9 drive; Etosha waterhole lines rest on Viatu (tour blog) |
| namibia-14-days | 8.3, 8.3, 8.6, 8.7 | 8.7 | 57 sources (each a different page; note explains); NWR booking channel not in "What to book"; photos show no dunes |

## Edition-wide decisions and gaps

- **Rulings** (shared-facts.md): airport handover v2 wording; park fee "each time you enter"; Hobas to the main
  viewpoint about 10 km; no estimated prices (fuel worked from published consumption and pump prices is
  arithmetic); Gondwana's Fish River slackpacking trails discontinued; sources point to the page that shows each
  fact; jetty is the iron-and-concrete one of 1912; rains November to April, 4x4 advised October to April (Namib
  Trails FAQ); park fee scope "from outside the Southern African Development Community (SADC)".
- **Totals** (two sharing, July to October 2027): budget NAD 76,900, mid 108,000, comfort 142,000; per person a day
  3,800 / 5,400 / 7,100; 14-day mid NAD 156,200.
- **Flights:** SAA's EUR 1,693 Frankfurt fare is kept in the past tense with checkedOn 2026-12-01 (SAA's fare pages
  rotate; a fixer saw Munich from EUR 1,403 on 4 Dec). Condor flies Frankfurt-Windhoek direct from the end of June
  2027 (newsroom, no fare).
- **Chameleon's Highlights tour** now lists a stop at Naankuse Wildlife Sanctuary on its page; first-trip and solo
  describe day 1 without it.
- **Maps:** the region map for where-to-stay is not built; `validate.py` rejects area maps for unpublished guides.
- **Publish-stage items not done here:** stay-boxes, calendar and entry-table rows, image-licence and photo-copy
  rows, og images.
- **Tool note for Yuki:** `tools/readpage.py` sends a Chrome browser User-Agent string. The briefs ask for a
  descriptive User-Agent; fixers used curl with "AfricaVela-research/1.0" for PDFs. The tool was not changed here.

## Checks at handover

See the "Checks at handover" section of `docs/editions/namibia.md` (article_check, edition_lint 0 errors / 6
warnings, `--urls` with two 404s fixed, build + validate 169 pages / 0 indexable, 344 unit tests).

A read-only check of the coordinator's post-score wording edits found small slips, all fixed in the last commit:
Turnstone's NAD 120 concession fee (Turnstone adds it to the bill), the Sesriem morning drive (campsite guests),
SADC punctuation, an unsourced rain-month bracket in self-drive, the fuel-card wording and night-driving
attribution in windhoek, the Condor clause in trip-cost, the solo satellite phone per day, a doubled shuttle clause
in both itineraries. One difference is left for the acceptor: namibia-trip-cost says the main rains fall from
December to April (NTB), while best-time and first-trip say November to April.
