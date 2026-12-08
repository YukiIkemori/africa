# Namibia edition log

## Translation progress

- Branch: `codex/namibia-translation`, based on `origin/main` at `42d62fecba1c40024a2ea14d5f237a3c2c012926` (English acceptance merged in PR #27 at `5f08656`).
- Draft PR [#29](https://github.com/YukiIkemori/africa/pull/29) targets `main`. German translation commit `f370e8b`.
- Translation order for the 20 English guides and the country hub: `de fr it es sv nl da no fi pl pt cs hu ro`.
- Next stages are independent translation precheck and review. Completed overlays are stamped `translated`.

| Language | Stage | Guides | `translation_check.py` | `translation_qa.py` short / register / other-language |
|---|---|---:|---|---:|
| de | translated | 20 | ERROR 0, WARNING 18 | 0 / 0 / 8 |
| fr | translated | 20 | ERROR 0, WARNING 23 | 0 / 0 / 13 |
| it | translated | 20 | ERROR 0, WARNING 29 | 0 / 0 / 27 |
| es | translated | 20 | ERROR 0, WARNING 31 | 0 / 0 / 7 |
| sv | translated | 20 | ERROR 0, WARNING 18 | 0 / 0 / 11 |
| nl | translated | 20 | ERROR 0, WARNING 19 | 0 / 0 / 19 |
| da | translated | 20 | ERROR 0, WARNING 19 | 0 / 84 / 10 |
| no | translated | 20 | ERROR 0, WARNING 15 | 0 / 5 / 10 |
| fi | translated | 20 | ERROR 0, WARNING 27 | 0 / 0 / 8 |
| pl | translated | 20 | ERROR 0, WARNING 25 | 0 / 6 / 7 |
| pt | translated | 20 | ERROR 0, WARNING 25 | 0 / 0 / 11 |
| cs | translated | 20 | ERROR 0, WARNING 49 | 0 / 0 / 9 |
| hu | translated | 20 | ERROR 0, WARNING 26 | 0 / 511 / 8 |
| ro | translated | 20 | ERROR 0, WARNING 23 | 0 / 0 / 13 |

All 14 language sets are translated. The independent translation precheck and review are the next stage.

German `country.json` description is 169 characters. `translation_numbers.py` flagged only the literal OSRM route path at `swakopmund` `sources[45].supports`. It keeps its original decimal dots so the route remains usable. The eight other-language candidates are seven original English source titles and the German land-border table in `entry-namibia` (`sections[7].paragraphs[1]`). Cross-language duplicate count on the current branch is 0.

German check warnings:

- Source publications' own English titles triggered 12 detections in `damaraland`, `festivals-and-events-namibia`, `fish-river-canyon` (2), `health-and-safety-namibia`, `money-namibia`, `namibia-trip-cost`, `self-drive-namibia`, `sossusvlei`, `swakopmund`, `transport-namibia` and `windhoek`.
- Four date-query parameters were counted as extra numbers in `best-time-namibia`, `fish-river-canyon`, `namibia-14-days` and `sossusvlei`. The literal parameter values match their sources.
- `festivals-and-events-namibia` `sources[14].supports` includes the proper name `Commando No 1`. The food guide's restaurant table (`sections[1].paragraphs[1]`) includes `Leo's at the Castle` and `The Tug`.

French `country.json` description is 151 characters. `translation_numbers.py` again flags only the literal OSRM route path in `swakopmund` `sources[45].supports`. The 13 other-language candidates are ten official English source titles and three French strings detected as Spanish (the festival guide's `season` and the precipitation source notes in `first-trip-namibia` and `windhoek`). Cross-language duplicate count for German and French is 0.

French check warnings include the same 18 retained source titles, query parameters and proper names as German, plus five number detections:

- `damaraland` `sources[10].supports` and `where-to-stay-namibia` `sources[16].supports` repeat 2027 across discontinuous seasonal dates for clarity.
- `health-and-safety-namibia` `sections[7].paragraphs[2]` and `sources[3].supports` contain the French abbreviation `VIH`, which the checker reads as a Roman numeral.
- `solo-female-travel-namibia` `sources[41].supports` uses « 24 heures sur 24 » for the source's 24-hour coverage.

Italian `country.json` description is 156 characters. The sole number-format flag is the same literal OSRM path as in German and French. The 27 other-language candidates are ten retained English titles and 17 Italian strings (16 source notes on routes, dates or rates, and the festival guide's `season`). The three-language duplicate count is 0.

Italian check warnings comprise 11 original source titles, four original date query parameters and the restaurant names in the food table, documented in the German notes above. The remaining 13 are:

- Ten uses of `IVA` interpreted as Roman `IV`: two in `etosha`, six in `money-namibia` and two in `swakopmund`.
- `solo-female-travel-namibia` `sources[41].supports` repeats 24 in « 24 ore su 24 ».
- `sossusvlei` `sources[3].supports` retains the source's 4-to-8-day hike and separate 4-day price.
- `where-to-stay-namibia` `sources[16].supports` repeats 2027 across discontinuous dates.

Spanish `country.json` description is 164 characters. `translation_numbers.py` flags the same literal OSRM path. All seven other-language candidates are retained English source titles. Cross-language duplicate count for the four completed languages is 0.

Spanish check warnings: 11 original English source titles, four literal date query parameters and the proper restaurant names in the food table, as in Italian. Ten uses of `IVA` are read as Roman `IV` in the same three guides as Italian. Two uses of `VIH` in `health-and-safety-namibia` have the same detection as French. The remaining three are the repeated year in the Camp Kipwe date ranges in `damaraland` `sources[10].supports` and `where-to-stay-namibia` `sources[16].supports`, and the two uses of 4 in `sossusvlei` `sources[3].supports` for the hike range and the separate 4-day price.

Swedish `country.json` description is 160 characters. The sole number-format flag is the same literal OSRM path. The 11 other-language candidates are ten retained English titles and the Swedish land-border table in `entry-namibia`, flagged as Finnish. The five-language duplicate count is 0. The 18 check warnings are 12 original source titles, four literal date query parameters, the proper restaurant names in the food table, and `where-to-stay-namibia` `sources[16].supports`, which repeats 2027 across the Camp Kipwe date ranges.

Dutch `country.json` description is 166 characters. `translation_numbers.py` flags the same literal OSRM path and the contract clause number `6.7` in `first-trip-namibia` `sources[1].supports`. Both retain their literal syntax. The 19 other-language candidates are original English source titles and Dutch strings falsely detected as another language, including the `entry-namibia` land-border table and weather, route and price wording. The six-language duplicate count is 0. The 19 check warnings are the same 18 as German plus `where-to-stay-namibia` `sources[16].supports`, which repeats 2027 across the Camp Kipwe date ranges.

Danish `country.json` description is 158 characters. `translation_numbers.py` flags the same literal OSRM path. All ten other-language candidates are original English source titles. The 84 register candidates were examined: they are the sentence-initial preposition `I`, the phrase `I alt`, or the Roman numeral in `CITES bilag I`. Cross-language duplicate count for seven languages is 0. The 19 check warnings are the same as Dutch.

Norwegian Bokmål `country.json` description is 161 characters. Both number candidates are literal OSRM coordinates, in `best-time-namibia` `sources[29].supports` and `swakopmund` `sources[45].supports`. The five register candidates are third-person possessives (`deres`), and the ten other-language candidates are nine original English titles and the Norwegian tipping table in `money-namibia`. Cross-language duplicate count is 0. The 15 check warnings comprise seven original titles marked for English words, two other original titles marked for negation, four date query parameters, the name `Commando No 1` marked for negation, and the two restaurant names in the food table.

Finnish `country.json` description is 163 characters. Both number candidates are the same OSRM coordinates as in Norwegian. All eight other-language candidates are original English source titles, and the cross-language duplicate count is 0. The 27 check warnings are the 15 categories and instances recorded for Norwegian, plus 10 repeated years that bind the relevant months explicitly in `damaraland` (3), `festivals-and-events-namibia` (1) and `fish-river-canyon` (6), and two negation or limitation candidates in `fish-river-canyon` where the meanings remain explicit: food requiring no refrigeration (`kylmäsäilytystä tarvitsematonta ruokaa`) and the only lodge on the rim (`Ainoa majatalo`).

Polish `country.json` description is 158 characters. The two number candidates are the same literal OSRM coordinates as in Norwegian. All six register candidates are the place name Fischer's Pan. The seven other-language candidates are original English source titles, and the cross-language duplicate count is 0. The 25 check warnings include the 15 recorded for Norwegian, four repeated 2027 anchors in `damaraland` and `festivals-and-events-namibia`, three decade or century expressions in `damaraland` (2) and `fish-river-canyon` (1), and three negation or limitation candidates: two activities unavailable to children under 12 in `damaraland`, and the canyon's size ranking in `fish-river-canyon`.

European Portuguese `country.json` description is 149 characters. Both number candidates are the same literal OSRM coordinates as in Norwegian. Of 11 other-language candidates, eight are original English source titles and three are Portuguese text in `money-namibia`. The cross-language duplicate count is 0. The 25 check warnings include the 15 recorded for Norwegian, four repeated 2027 anchors in `damaraland` and `festivals-and-events-namibia`, four possible Roman numeral readings of `IVA` in `damaraland` and `fish-river-canyon`, the use of the Roman ordinal for the early 1900s (`século XX`), and one limitation in `fish-river-canyon` preserved as `inacessível a partir de Hobas`.

Czech `country.json` description is 151 characters. Both number candidates are the same literal OSRM coordinates as in Norwegian. Of nine other-language candidates, eight are original English source titles and one is a Czech note about the Swakopmund menu. The cross-language duplicate count is 0. The 49 check warnings comprise 29 limitations or negations (including two original titles, the name `Commando No 1`, and intact Czech restrictions that the checker misses), 12 number warnings (four date query parameters, four repeated year anchors and four decade or century expressions), and eight English-word warnings for original titles or the restaurant names.

Hungarian `country.json` description is 145 characters. Both number candidates are the same literal OSRM coordinates as in Norwegian. The 511 register candidates were checked: most contain `NAD` or `majd`, and the others are names, nouns, adjectives or third-person verbs that happen to end in a flagged pattern. All eight other-language candidates are original English source titles. The cross-language duplicate count is 0. The 26 check warnings comprise the 15 recorded for Norwegian, eight repeated 2027 anchors, two numeric month forms (May in `money-namibia` and October in `swakopmund`), and one preserved restriction, `Az egyetlen szállás`, in `fish-river-canyon`.

Romanian `country.json` description is 164 characters. Both number candidates are the same literal OSRM coordinates as in Norwegian. Of the 13 other-language candidates, eight are original source titles and five are Romanian notes or tables misidentified by the detector. The cross-language duplicate count is 0. The 23 check warnings include the 15 recorded for Norwegian, four repeated 2027 anchors, two number-format detections for the hiking-season dates and the early 1900s, and two preserved limitations in `damaraland` and `fish-river-canyon`: no price is published and there is only one lodge on the canyon rim.

### Cross-language translation sweep

Compared the English and all 14 translations by stable ID. The English uses a literal border line in the Angola safety paragraph. It contains no figurative “draw the line” travel-advice wording. The two weekend-pass strings are translated as admission in each language. Spreetshoogte Pass and the other mountain passes are geographic features. Checked rates quoted per person when two share, round-trip fares, what to book first, decimal and time formats, latest arrival times, the overnight counts in descriptions, NAD and ZAR, and neutral airport transfers. Checked night driving, walking at night in camps, staying in vehicles on Etosha roads, and the regional and seasonal malaria wording. All 28 English double-room strings use the Hungarian `franciaágyas` wording or its inflection.

The sweep clarified booking order in the German first-trip search description and shared-room wording in the Norwegian, Finnish, Polish, European Portuguese, Hungarian and Romanian trip-cost descriptions. The three equivalent Dutch descriptions of private airport transfers use direction-neutral wording. Rechecked the files after the fixes. The 14 country descriptions are all at most 170 characters. The official English text and country policy match the base commit.

### English points for the pre-publication review

- **Visa fees by age:** the opening summary, fee table, African-passport paragraph and FAQs in `entry-namibia` give child fees for ages 6–10 and adult fees from age 11. Yuki flagged that the Ministry of Home Affairs fact sheet v4 gives child fees to ages 6–11 (NAD 800 for eligible non-African passports and NAD 600 for eligible African passports) and adult fees from age 12. `money-namibia` repeats the 6–10 band in the cash section. Its `sources[33].supports` gives 11+ for adults and 6–11 for children, overlapping at age 11. The guides `namibia-14-days` and `namibia-trip-cost` give the full rate from age 11. Review the matching statements in English and all 14 overlays together. [Ministry visa fact sheet, p. 6](https://eservices.mhaiss.gov.na/form/FactSheetVisaRequirementstoNamibia.pdf#page=6) · [UK FCDO entry requirements for British passport holders](https://www.gov.uk/foreign-travel-advice/namibia/entry-requirements) · [Andersen Namibia fee summary](https://na.andersen.com/insights/do-you-need-a-visa-to-visit-namibia)
- **Passport validity:** Yuki flagged that Namibia Tourism Board's general entry FAQ measures the six months from entry, while the High Commission in the UK measures from departure in its tourist visa application materials. Check whether the two starting dates apply to different procedures before updating the English and corresponding overlays. `first-trip-namibia` also uses departure in the text while its UK FCDO source summary uses arrival. [Namibia Tourism Board FAQ](https://visitnamibia.com.na/faq/) · [Namibian High Commission in the UK visa requirements](https://namibiahc.org.uk/visa-requirements.php)
- **Park fee basis:** `where-to-stay-namibia` and `sossusvlei` state that separate visit days from outside the park incur a new fee. Check that distinction against the English acceptance ruling, which leaves the charging basis open and gives the daily cost as a contingency.
- **Before sunrise at Sossusvlei:** `namibia-10-days`, `namibia-14-days`, `namibia-trip-cost` and `where-to-stay-namibia` refer to reaching the pans in the plural. The English acceptance ruling specifies Sossusvlei itself, with the lodge's guided drive. Check the Dune 45 sunrise photo caption in `namibia-10-days` against the Sesriem opening time and drive from the gate.
- **Swakopmund and Etosha budgets:** the two-night Swakopmund option drops Sandwich Harbour and day 3 dinner, although the following paragraph says each option has the same tours and meals. `etosha` gives a July–October supplement of about NAD 3,150 for two, while the two Okaukuejo nights and one Namutoni night at the listed room rates imply NAD 2,860. The diesel source labels in those two articles say December, while the figures are from November 2026.
- **Roadside stops and SIM registration:** `solo-female-travel-namibia` includes busy rest areas in its allowed stops, while the English acceptance ruling limits the stops to fuel stations and police posts. Compare the same guide's MTC online-registration wording with the ruling on registering the SIM at a shop.

## Stage

**translation-reviewed (2026-12-06).** See "Stage: translation-reviewed" at the end.

**translated (2026-12-05).** All 20 guides and the country hub are translated into the 14 languages listed above. The overlays are stamped `translated` and the country stays `hidden`.

### Previous stage

**english-reviewed (2026-12-05).** The English guides were accepted independently and merged into `main` in PR #27 at `5f08656ede664a7dff3e1db3361624ab3a338af6`. Translation began from `42d62fecba1c40024a2ea14d5f237a3c2c012926`, after PR #28 recorded the English acceptance.

Before that: english-drafted, **all 20 guides at 8.5 or more from a fresh blind scorer** (4 Dec 2026). Ready for the English
acceptance stage (`africavela-precheck-english` -> `africavela-review-english`). No translation (Yuki). Branch
`claude/namibia-english`; draft PR into `main`. The country stays `hidden`; `site/country-policy.json` untouched.
Every guide is `review.status: "drafted"`.

Handoff: `docs/runbooks/namibia-handoff-english.md` (scores by round, open items per guide, rulings, blocked
hosts). Working notes: `docs/runbooks/namibia-english/` (`scores.md` every blind score and fix, newest last;
`shared-facts.md` with the EDITION DECISION blocks, including the resume-session block of 4 Dec; `sweep.md`;
`scorer-brief.md`; `fixer-brief.md`; `STATUS.md`).

## Final blind scores (4 Dec 2026)

entry 8.8, transport 8.8, self-drive 8.8, health-and-safety 8.8, where-to-stay 8.8, namibia-10-days 8.8,
first-trip 8.7, festivals-and-events 8.7, money 8.7, namibia-trip-cost 8.7, swakopmund 8.7, sossusvlei 8.7,
namibia-14-days 8.7, best-time 8.6, food 8.6, solo-female-travel 8.6, windhoek 8.6, fish-river-canyon 8.6,
etosha 8.5, damaraland 8.5. Two last scores capped guides at 8.0 for booking-critical errors (fish-river: the park
gate rule; first-trip: the yellow-fever passport rule); both were fixed and passed on a fresh score.

## Checks at handover (4 Dec 2026, after the last content change)

- `article_check.py`: all 20 report only "published without review.factCheckedOn" (expected for drafts).
- `edition_lint.py namibia`: 0 errors, 6 warnings, all official names in source text (KiKaWi, JuKa, NamEvents,
  McGregor x2, TransNamib).
- `edition_lint.py namibia --urls`: two 404s fixed (Joe's contact page -> home page; FNB ATM locator dropped).
  Remaining 403/000/406 are bot-protected or slow hosts, not dead pages: lac.org.na gazette PDFs (406), thebrief.com.na
  (403), flynam.com schedule (403 to the checker; read by a fixer), westair.com.na (403), alter-action.info (406),
  we.com.na, namibiansun.com, mme.gov.na, flynamibia.com.na and travel.gc.ca/zambia (000).
- Build and validate with `--origin https://africavela.com`: 169 pages, 0 indexable.
- Unit tests: 344 passed.

## Start here

- Skill: `.claude/skills/africavela-write-english/SKILL.md`; rules: `docs/english-edition-rules.md`.
- Research and lineup: `YukiIkemori/others`, `research/africa/namibia/` and `research/africa/LINEUP.md` (once merged;
  `sources.md` holds the source register and open questions). Re-open each official page before using a fact.
- Branch `claude/namibia-english` from the latest `main`; open a draft PR; update this log at handover.
  Claude in the AfricaVela project accepts, fixes and merges.

## Open items

- See the "Open questions" sections in the research files.

## Stage: english-reviewed — 2026-12-05

**Status: all 20 guides reviewed** (`review.status` and registry `published`; `factCheckedOn`, `photosApprovedOn`
and `offersCheckedOn` 2026-12-05; one acceptance line in each guide's `review.notes`). The country stays `hidden` in
`site/country-policy.json` (noindex, not in the sitemaps) until the publisher switches it. Acceptor: Claude (Yuki's
request in the AfricaVela project, 2026-12-05), an agent that neither wrote, fixed nor scored the edition. Branch
`claude/project-thread-77hu6w` from the writer head `af62845` (draft PR #25), which already contained `main` (`0456a56`).

**Measurement** ([audit](../precheck/namibia/audit.md)): mechanical gate clean (edition_lint 0 errors; article_check
expected errors only; `--urls`: 2 dead getaway.co.za pages, the rest bot refusals). 40-claim recheck (seed 51205):
**1 miss (limit 1)**, a source gap (FMD easing date). Shared facts: 22 checked, 20 identical, 2 differing (rain months;
Go2 shuttle times). Blind scores (seed 51205, review-free copies): first-trip 7.6, swakopmund 8.0, self-drive 8.0,
damaraland 7.5, money 7.5 (writer 8.5–8.8). Photos: all opened, 44 flagged (13 to replace).

**Method.** Five fact-check packets in parallel (4 guides each) with the audit and the blind lists as contracts and seven
acceptor rulings (`R1`–`R7`: rain months, park fee per entry or per day, Deadvlei shuttle, heritage fees, night
driving, Etosha roads, park speed limit); a second, deeper check of the eight booking-critical guides (entry,
health and safety, transport, self-drive, first trip, Windhoek, Etosha, Sossusvlei); one cross-guide sweep fed every
pattern; a closure check of the five blind lists and a second, last editing round to them; all five then close
(every booking-critical item fixed or stated as unpublished; other items at least 80%). About 750 string edits in
patch lists (`tools/patch_strings.py`) plus about 80 source entries added or corrected.

### Fixes by kind

- **Facts (booking-critical):**
  - Park fee: Gazette 8877 charges it "for permission to enter" and no official page says per entry or per day, while
    Gondwana reports a daily fee. "You pay it only once" / "each time you enter" are gone everywhere; every budget says
    what it counts and what to add if the gate charges per day (NAD 620 for two with a car per further day; NAD 1,860
    for the three Etosha nights of the ten-day loop).
  - Visa fee scope: NAD 1,600 / 800 is for most non-African passports (NAD 1,200 / 600 on listed African ones); the
    counter visa only for passports on the visa-on-arrival list. Entry needed no other change on the deeper check.
  - Deadvlei shuttle: NWR's own NAD 180 shuttle stated beside the press-reported NAD 260 (budgets keep 260; NWR campers'
    budget uses 180); no timetable published.
  - Etosha: NWR camps are bed and breakfast (only Sossus Dune Lodge, Onkoshi and Dolomite are DBB); "open vehicles"
    dropped; Gondwana rates labelled "no season given"; Okaukuejo fuel attributed to NWR's listing (OSM shows it
    closed; fill up before Etosha); gate times labelled as NWR's 2026 table; drive to/from Windhoek costed.
  - Sossusvlei: Sossus Dune Lodge guests reach Sossusvlei (not Deadvlei) before sunrise; Sossusvlei Lodge's 24/25/31
    December high-season exception; Kolmanskop times and fees; Lüderitz added to first-trip.
  - Distances and times: WDH–Windhoek 46 km (OSRM), Fish River viewpoints–/Ai-/Ais about 80 km, Okahandja direction,
    Rundu and Katima Mulilo by road, Walvis Bay temperatures about 16–20°C; rain months aligned (wet season November to
    April, main rains December to April, FCDO's January–April road warning attributed).
  - Flights: Discover Airlines (Frankfurt daily, Munich from April 2027) and Edelweiss (Zurich) added beside Condor and SAA.
  - Smaller: Namib Trails' camping Hilux carries one rooftop tent; Heroes' Acre fee (latest published); MTC SIM is
    bought and registered at a shop, the NAD 159 is the bundle; FMD easing date sourced; dead getaway.co.za sources
    replaced (McGregor's Desert Bakery, the settlement's own site).
- **Safety:** strictest of UK, Canada, Germany and France applied with scope: France advises against driving at night
  at all and recommends a 4x4 off the tar; no pre-dawn drives outside a park camp (Namib Desert Lodge's sunrise trip,
  Etosha Safari Camp's morning and full-day drives, balloon meetings, the Okahandja procession now with a night in
  Okahandja); late landings take a transfer and collect the car next morning (Germany: no long drives straight after
  landing); stop only at fuel stations or police posts; wild camping not allowed; CARAN hire firms; Katutura only with a
  guide or local driver (France); anti-poaching patrols and landmine risk off the paved roads between Katwitwi and
  Kongola (Canada); zero-tolerance drink-driving (France). Malaria: UK values plus Germany's stricter seasonal high
  risk for Etosha and Kunene from September to May; Zambezi and Kavango high all year.
- **Prices and sources:** fuel lines with a basis; "about" prices given their basis or dropped; operator rates without a
  season labelled; reseller and press figures named; money's cash table (now about NAD 11,840 for two) and a daily-cost
  table copied from trip-cost; self-drive totals restated (NAD 24,000 / 34,000; 35,800 at 10 l/100 km); damaraland's
  Madisa budget follows its own route, with an Adventure Camp mid-range budget (NAD 23,010) and fuel to Etosha.
- **Photos:** 13 replaced (best-time satellite image, two festivals photos incl. a colonial archive image, two trip-cost
  photos, the Sandwich Harbour operator upload, two first-trip near-duplicates, Namutoni slide scan, where-to-stay's
  hero, the entry border post with a "No Entry" board, namibia-14-days' hero and Organ Pipes repeat); 1 removed for weak
  provenance (festivals Independence Day parade); 9 recaptions; 5 credit-field fixes; windhoek hero reordered. Every
  guide keeps 4–7 photos, none reused.
- **Voice and contracts:** damaraland gains the desert-rhino / Palmwag section (Palmwag Lodge tracking NAD 4,375, 12+);
  swakopmund names each unpriced activity in its own gap sentence and gives drive times; first-trip and money close
  their lists (EUR equivalents, SIM, ATMs with a plain gap sentence, cash where banks run out).

### Checks at handover

`generate.py --origin https://africavela.com`: 189 pages, 0 indexable (country hidden); `validate.py`: 0 errors, 83
published articles. Unit tests 344 OK. article_check OK for all 20; edition_lint 0 errors, 10 warnings (official names
in `supports`).

### Open items for Yuki

- **Park fee per day or per entry:** no MEFT or NWR page states it. The guides say so and give the per-day add-on. An
  answer from MEFT would let the budgets settle on one figure.
- **Unpublished:** Go2 shuttle departure times (go2.na is script-only); Deadvlei shuttle timetable and whether non-campers
  can use NWR's NAD 180 shuttle; Levo, Scenic Air, Desert Explorers and Waterfront transfer fares; Twyfelfontein
  visitor-centre hours and card payment; ATM limits and fees for foreign cards; whether NWR camp pumps take cards (and
  their fuel supply, reported unreliable by the trade in November 2026); Heroes' Acre hours; Etosha 2027 gate table;
  December 2026 fuel gazette; Swakopmund monthly temperatures and sea temperature; Grootberg and Desert Rhino Camp rates;
  a 2026/27 National Heritage Council fee table (the 2023 schedule ran to 30 April 2025).
- **Attributed to press or operators only:** park speed limit 60 km/h (The Brief, 2023; Gondwana gives Etosha 50
  km/h); Windhoek taxi seat fare NAD 15 (The Brief); NWR camps taking Visa/Mastercard ("though not everywhere").
- **Blocked to the review client:** lac.org.na (406, gazettes read earlier by the writer), thebrief.com.na (403),
  flynam.com (403), westair.com.na (403), chameleonsafaris.com (429), sanparks.org (403, Mata-Mata conditions),
  travel.state.gov (403, not cited).
- **Polish left (stop rule):** swakopmund weather numbers; self-drive answer still dense; first-trip must-cover
  extras; Desert Quiver Camp 4 vs 5 km (5 km used); health-and-safety-namibia.json is indented with 2 spaces.
- **Tool note:** `tools/readpage.py` sends a Chrome User-Agent; the acceptor used a copy with a descriptive
  User-Agent in `.work/` and did not change the tool.
- **Publish-stage items:** region map for where-to-stay, stay-boxes, calendar and entry-table rows,
  `site/image-licenses.json` and `site/photo-copy.json` rows, og images.

### Merge (2026-12-05)

PR #27 merged into `main` as `5f08656ede664a7dff3e1db3361624ab3a338af6` after one green CI run. The writer's draft
PR #25 was closed as superseded (all its commits are in #27). **Translations of the 20 guides start from `5f08656`.**

## Stage: translation-reviewed — 2026-12-06

**Status: all 20 guides reviewed in all 14 languages** (`translation_check.py --mark reviewed`; not `published`).
The country stays `hidden`. Reviewer: Claude (Yuki's instruction in the AfricaVela project, 2026-12-05/06), an agent
that did not translate. Branch `claude/namibia-translation-review` from Codex's `codex/namibia-translation` (draft PR #29),
merged with `main`. Procedure: skill `africavela-review-translation` and the project's translation-check prompt.

**Rounds.** (1) Mechanical checks: `translation_check` 0 ERROR, `translation_qa` short 0, duplicates 0; pt has no tu forms;
country.json descriptions all within 170 characters. (2) First sample, seed 61205, and fixes (counts not recorded); cross-language
fixes; full reads of da nl sv hu (earlier session, stopped at a usage limit). (3) Fresh residual sample, seed 72814, every
language, each by a proofreader who had not fixed that language. (4) Native read-through of cs and ro, all 20 guides
(five guide groups each). (5) sv no pl hu, which failed (3), fully reread by fresh workers in five guide groups each.
(6) The sentences misread anywhere reread in the other ten languages (105 strings each), then 16 more strings in all 14,
then the 4 booking-critical strings from (7) in all 14. (7) Final sample, seed 39157, every language. Row-level results and
fix-list sizes: `docs/runbooks/namibia-translation-review/results-2026-12-06.json`.

| Lang | Sample 72814: errors / booking (of 150) | Read-through or full read: fixes | Cross fixes (pass 1 / 2) | Sample 39157 | Result |
|---|---|---|---|---|---|
| de | 3 / 0 | – | 14 / 0 | 3 / 0 | pass |
| fr | 2 / 0 | – | 15 / 1 | 3 / 0 | pass |
| it | 4 / 1 | – | 18 / 2 | 1 / 0 | pass |
| es | 4 / 1 | – | 14 / 2 | 2 / 0 | pass |
| sv | 4 / **2** | full read 107 | (in full read) / 3 | 1 / 0 | pass after full read |
| nl | 4 / 1 | – | 14 / 2 | 2 / 0 | pass |
| da | 1 / 0 | – | 9 / 3 | 4 / 1 | pass |
| no | **6** / 0 | full read 210 | (in full read) / 0 | 1 / 0 | pass after full read |
| fi | 5 / 0 | – | 15 / 0 | 4 / 1 | pass |
| pl | **6** / 0 | full read 164 | (in full read) / 3 | 0 / 0 | pass after full read |
| pt | 2 / 0 | – | 20 / 3 | 4 / 0 | pass |
| cs | 2 / 1 | read-through 330 | 11 / 2 | 0 / 0 | pass |
| hu | **13** / 0 | full read 180 | (in full read) / 1 | 2 / 1 | pass after full read |
| ro | 4 / 0 | read-through 278 | 10 / 0 | 3 / 0 | pass |

Acceptance: at most 5 of 150 rows with a real error and at most 1 booking-critical, counted before the fixes. Fix counts
in the read-through and full-read column are strings changed (real errors plus naturalness and name fixes). Sample fixes
also went to every string of the same language with the same wrong term (grep). The last pass (15 strings in 11 languages)
made weekly departures, room-only rates and per-day hire prices explicit everywhere.

**Main mistranslations** (all fixed in every language; full list in the [watchlist](namibia-translation-watchlist.md)):
"before X" in prices read as a time; the press-report tag covering NWR's own NAD 180 shuttle price; "ride on" by shuttle
read as driving on; the NAD 32,000 Frankfurt return read as loop plus flight; "credit for petrol" read as buying on credit;
"tell the lodge about your drop-off" read as naming a drop-off point; "in the rains" read as "when it rains"; advice
("keep to 80 km/h", "advise against") turned into law; Namibian-dollar limit read as a limit on all cash.

**English issues reported, not changed:** `first-trip-namibia` faqs[4].a "a week covers Sossusvlei and Swakopmund or
Etosha, not all three" is ambiguous (translations now say Sossusvlei plus one of the two). The English points in
"English points for the pre-publication review" above are still open.

**Left as style or checker limits (not errors):** `translation_check` reads "NAD 1,600 over 11", "NAD 180, 8 and under",
"NAD 120, 6 and under free" and "children aged 4 to 12 until 31 October 2027" as prices or dates, so a few source notes and
`swakopmund` faqs[4].a keep a note-like word order in cs, hu, pl, ro, sv; mixed "NAD 300" / "300 NAD" order; source labels
partly left in their original language; "bush chalet" in three forms in fi.

**Next:** publication with skill `africavela-publish` when Yuki decides AfricaVela's launch order.

### Merge (2026-12-06)

PR #40 merged into `main` as `51cbc34d80796ca291d5c94f73a567b31f853b89` after one green CI run. Codex's draft PR #29
was closed as merged by GitHub (all its commits are in #40). Namibia stays `hidden`; overlays are `reviewed`, ready for
`africavela-publish`.

## Stay22 hotel names in the body (6 December 2026, Claude)

The stay guide now writes six hotels by their exact names so the generator links them (rules section 9): Okaukuejo Camp, Halali Camp, Namutoni Camp, Onkoshi Camp and The Delight Swakopmund. English and the 14 overlays changed together; no fact changed. A separate reviewer agent read all 15 languages; its three article fixes (de, hu, pt) are applied.

## Stage: public — 2026-12-07

Published at Yuki's request (2026-12-07, AfricaVela project): all six countries together, in all 15 languages.
Country `public` in `site/country-policy.json`, every reviewed overlay marked `published`, `liveLanguages` all 15,
site-wide `X-Robots-Tag: noindex` removed from `site/firebase.json` (first launch; `build-report.json` keeps its own).
Front image, licence and 15-language caption in `site/image-licenses.json` and `site/photo-copy.json`; share image
`site/assets/og/<country>.jpg`. Open items above stay as recorded (accepted as residuals for launch). PR and live
checks: see the PR "AfricaVela: publish all six countries".

## SIM/eSIM guide connectivity-namibia: English, translations and publication (2026-12-08)

Stage: **public** (all 15 languages), with the five other countries' SIM guides in one PR. Model: AsiaVela's
`connectivity-thailand`. The generator now shows the Stay22 "rooms for your first nights" box on connectivity guides
(`FIRST_NIGHTS_RE`), as on entry, money and first-trip guides.

- English: written by one Claude agent from operators' and regulators' pages read on 2026-12-08; independent fact and
  photo check by another (fixes recorded in `review.notes`); one blind editorial score (7/10, 12 findings as the
  contract); one editing pass; closed by checklist (PASS, every critical finding fixed). No re-score.
- Translation: 14 languages by Claude (Sonnet) workers, one per language; full fidelity review of every string by
  separate workers (Rwanda Starter Pack wording, the most common error, fixed everywhere); cross-language check of 17
  misread sentences (Kilimanjaro airport vs mountain, safari operator vs mobile operator, scratch/recharge cards,
  liveness check, recharge vouchers, ordinary residence, pay-as-you-go); acceptance sample seed 61847 (150 rows per
  language over the six SIM guides): all 14 passed (0-4 rows, at most 1 serious); cs, hu, ro read through once more.
- Rate line in the Rwanda sources keeps "1,478.695" in most languages (the checker refuses a grouped 3-digit decimal).
- Open: MTC airport Leisure/Premium prices are MTC's tourist-package page (with VAT); Paratus and TN Mobile prices are before VAT and the guide does not compute VAT for visitors. No MTC coverage map online (404).

## Day-trip guides (8 December 2026): day-trips-from-swakopmund

Stage: **public** (all 15 languages), with the other countries' day-trip guides in one PR. Plan and stay picks:
`docs/day-trips-plan.md`; Stay22 box from `site/stay-picks.json` (after 0), the same named hotels as the stay guides.

- English: one writer per guide; one blind score by a separate worker (its finding list was the contract); fixes by the
  reviewer in at most two rounds, with every price, time and fee rechecked on its official page (`review.notes`);
  closed by checklist, no re-score.
- Translation: 14 languages by Claude (Sonnet), one worker per language; full fidelity review of every string by
  separate workers; cross-language sweep of the misread sentences ("by HH:MM" = at the latest, "off the road",
  "battered hake", "the night of 7 June", "up to/within 24 hours", "a hotel transfer", species names and others);
  150-row sample per language over the eight day-trip guides (seeds: de 5237, fr 5274, it 5311, es 5348, sv 5385,
  nl 5422, da 5459, no 5496, fi 5533, pl 5570, pt 5607, cs 5644, hu 5681, ro 5718): all passed (0-3 rows, at most
  1 serious); cs, hu and ro read through once more.
- Checker quirks: "TZS 2,681.539" stays in English format; "25 December. In 2027" is written as "2027: ...".
- Open: no operator publishes the Walvis Bay Waterfront transfer, scenic-flight or quad fares, so the guide gives none.
  Cape Cross distance is 130 km in one guide and 135 km in another.

## Family guide (2026-12-08)

Stage: `english-drafted` for `family-namibia` only (registry and review status `drafted`; not built until published).
Written by Claude (writer) at Yuki's request of 8 December 2026 (one family guide per country), branch `family-namibia`.

- `content/namibia/en/family-namibia.json` ("Namibia with children", `kind: planning`): children's papers and visa fees by
  age, malaria (malaria-free dunes-and-coast week; Etosha May to October after a clinic visit), heat and seal rabies,
  child seats and family cars, family rooms and child rates (NWR, Gondwana, Desert Quiver Camp, Sossusvlei Lodge,
  Alte Brücke, The Delight), Sossusvlei, Swakopmund and Etosha with children, age limits on guided activities, a
  one-week and a two-week plan with a "what the children add" table. 40 sources, 5 new photos (`family-namibia-1` to `-5`).
- `site/stay-picks.json`: `namibia/family-namibia` -> where-to-stay-namibia, bases Sesriem / Swakopmund town centre /
  Etosha NWR camps, `after` 3 (the rooms section).
- Open items for the precheck: no Namibian legal rule on child car seats was found (rental prices only); the Swakopmund
  aquarium is left out (status unconfirmed); sandboarding age limit not given (Alter Action pages empty); NWR "min 2"
  and the half-price child rate applied to the per-person-sharing rate (see `review.notes`). `article_check` reports
  only "published without review.factCheckedOn", which the reviewer sets.

### English precheck (family guide, 2026-12-08)

Independent precheck of `family-namibia` by Claude (not the writer), branch `family-namibia`, with
`africavela-precheck-english`. Claims ledger `docs/precheck/namibia/english-claims.json` (this guide only): 76 claims
at the start; now 68 current (ok 48, unverifiable 4, general 16) and 30 resolved (fixed 21, softened 3, removed 6).
Pages read on 2026-12-08 are saved under `.work/precheck/namibia/pages/` (not committed); the MEFT Sossusvlei notice
is an image PDF, read as an image. Self-check: every `ok` quote searched in the saved page text (all found);
`claims.py verify namibia 40 1208` found 24 of 40 automatically, the 16 CHECK lines (PDFs, one script-rendered
Gondwana page) were opened by hand and all confirmed.

- Wrong facts fixed: "the whole coast" very low malaria risk (the Kunene coast is seasonal; now Swakopmund and Walvis
  Bay); Alte Brücke family price (NAD 3,360 is four adults sharing; a family with children aged 4 and 9 pays
  NAD 2,460 + NAD 475 = NAD 2,935); the Mola Mola cruise description (no Pelican Point or oyster lines on its page);
  "each on gravel at 80 km/h" for legs that are partly tar; Go2 destinations aligned with transport-namibia.
- Softened or removed: summer temperatures (the Visit Namibia climate page no longer states 35°C / 40°C; note that
  `first-trip-namibia` still quotes them from the older page: the reviewer should re-check that sentence); Deadvlei
  1.1 km and 600-year-old trees (the NTB southern-region page now covers only ǁKaras); Dune 45 "45 minutes"; Namibia2Go
  camping-Hilux day rates (the rack-rate page's 2026/2027 season labels contradict each other); "seals climb onto the
  boats" (only reviews say so); the Windhoek tap-water line (unsourced).
- Sources: the self-drive ban now cites the MEFT public notice of 14 April 2026; the NAD 260 shuttle stays
  "reported" (namibian.org). Park fee: "on entry", with the gazette's silence on multi-day stays said once, as in
  `etosha`. Added Namib Desert Camping2Go (four-bed tents); Visit Namibia now supports the visa sentence.
- Trim: about 3,200 -> 2,540 words of reader text (FAQs included, tables excluded): Halali, Kristall Galerie, kayak,
  transit exemption, duplicate table rows and one hedge cut.
- Stay22: `site/stay-picks.json` entry kept; its bases match `where-to-stay-namibia` exactly and `after` 3 is the rooms
  section. Body hotel facts (Desert Quiver, Sossusvlei Lodge, Alte Brücke, The Delight) match their rate pages and the
  stay guide. Photos 1-5 opened: captions match, none reused.
- Hard-to-translate sentences: the NWR child-rate sentence ("charged for at least two people"; half of the
  per-person-sharing rate) and the visa age bands (6 to 10 / from 11) should be checked in every language.
- Open for the reviewer: no Namibian child car-seat rule found (web search 2026-12-08 returned only South Africa's
  under-3 rule); Gondwana's lodge pages say 50% for ages 6-13, its general terms 6-12 (the guide follows the terms);
  NWR's half price applied to the per-person-sharing rate (writer's reading, kept); four unverifiable claims (the
  climate sentence, OSRM distances, Dune 45 distance, the 360 km return to Windhoek).

### Review fix round (2026-12-08)

The reviewer's editor (Claude: not the writer and not the prechecker) fixed `family-namibia` to the blind scorer's 14 findings
(`.work/family-scores/namibia-findings.md`; record in `.work/family-scores/namibia-fixes.md`, not committed). All 9
booking-critical items are fixed. Item 9, the seal kayak, was already removed in the precheck. Changes:
- Prices now follow the recommended May-to-October trip: Okaukuejo family chalet NAD 2,850 July-October 2027 (NAD 2,130 in May-June).
- Rooms added for the fortnight's other stops: Namutoni (no family chalet; the children share the parents' bush chalet) and Madisa (family tents; ages 4 to 11 half price).
- NWR's room rule stated: two children under 12 share the parents' room; over 12, adult rate.
- Driving legs, the shuttle wording and the per-day park-fee wording are copied from namibia-14-days, sossusvlei and etosha.
- The visa section now advises applying online (cabinet-approved NAD 2,000 counter fee) and gives the 2027 South African school holidays.
- The children's cost table now has totals: NAD 4,980 (age 4) and NAD 13,095 (age 9), arithmetic in `review.notes`.

Other fixes: a Damaraland paragraph for children; the age table cleaned (Fish River row and hedge dropped); the clinic repeat cut; a supplies sentence added.
Partly open: no official source names supermarkets in Outjo or Otjiwarongo. The Stay22 bases are unchanged (the cap is 3 for planning
guides), so Madisa and Namutoni stay named outside them: for the checker. Claims ledger: 72 claims (ok 56, general
13, unverifiable 3), `claims.py check` passes. Reader text is 2,742 words by whitespace split. Not marked reviewed.

### English review closed (family guide, 2026-12-08)

Closed by checklist (`africavela-review-english` "Close by checklist") by an independent checker (Claude: not the writer,
the prechecker or the fixer), against the 14 findings in `.work/family-scores/namibia-findings.md`.

| # | Finding | Kind | Result |
|---|---|---|---|
| 1 | Prices in the recommended season (July-October; May-June named) | booking-critical | fixed |
| 2 | Rooms at Namutoni and in Damaraland (Madisa) | booking-critical | fixed |
| 3 | When the parents' room is enough; family chalet for over-12s | booking-critical | fixed (last clause added at close) |
| 4 | Driving legs of the recommended fortnight | booking-critical | fixed |
| 5 | Park-fee wording (per further day) | booking-critical | fixed |
| 6 | Apply online; NAD 2,000 counter fee | booking-critical | fixed |
| 7 | 2027 school-holiday dates | booking-critical | fixed |
| 8 | Children's cost totals | booking-critical | fixed (4,980 + 13,095 = 18,075 re-added) |
| 9 | Kayak without rabies advice | booking-critical | fixed (kayak line removed in the precheck) |
| 10 | Damaraland for children | other | fixed |
| 11 | Age-limit table | other | fixed |
| 12 | Shuttle wording | other | fixed |
| 13 | Clinic advice repeated | other | fixed |
| 14 | Baby supplies | other | open in part (no official store list for Outjo/Otjiwarongo) |

Result: booking-critical 9 of 9 fixed, other 4 of 5 fixed (80%): **pass**. Spot-check: 10+ claims added or changed in the
fix round, sources reopened 2026-12-08 (NWR rack rates, Madisa stay and experiences, Desert Quiver rates, Gazette 8877,
New Era, LCFN, DBE 2027 calendar, Gondwana terms, OSRM): 0 misses. Photos 1-5 opened, location-correct. Stay22 entry
present. `review.status` and the registry row are `reviewed` (not published: the guide stays unbuilt until all 15
languages are reviewed).

Stage: `english-reviewed` (family-namibia).

## Family guide: translated, reviewed and published (2026-12-08)

`family-namibia` is public in all 15 languages (stage **public**). Translation: 14 Sonnet agents (two per language,
three countries each), `translation_batch.py` by stable IDs, stamped "Claude". Check: a separate agent per language
read every string against the English, then a seeded 150-string sample (seed 20261208; 0 serious errors left in every
language), then a cross-language pass over about 50 English sentences that were mistranslated in at least one
language (canopy walkway, conservancy and reserve fee, airport transfer without a direction, "N and over" age bands,
"before taxes/flights" as excluding, per person sharing, midday vs dinner, the return-flight ticket). Overlays marked
reviewed, then published with `translation_check.py --mark`; the English and the registry row are `published`;
`first-trip-namibia` lists the family guide in `related`. Reports: `.work/check/<lang>/report.md` (not committed).
