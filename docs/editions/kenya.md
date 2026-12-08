# Kenya edition log

## Stage

english-drafted (2026-12-02). Branch `claude/kenya-english`, draft PR. 22 guides in `content/kenya/en/`, all
`review.status` "drafted" with no `factCheckedOn`; the country stays `hidden`. No translation (Yuki, 2026-12-01).
Next stage: `africavela-precheck-english` / `africavela-review-english` by an agent that did not write the guides.

## Blind scoring (pass mark 8.5, rubric `.claude/skills/africavela-review-english/briefs/editor.md`)

All 22 passed (8.5 to 8.7) with fresh scorers each round. Per-guide scores by round, main fixes and open items:
`docs/runbooks/kenya-handoff-english.md`; working files (decisions, passed list, scorer brief, fixer prompt):
`docs/runbooks/kenya-english-review/`.

Lineup change: `lamu` replaced by `watamu` (safety gate, Germany's advice on Lamu and Manda).

## Open items (blocked or unpublished)

kws.go.ke fails TLS; travel.state.gov 403; Magical Kenya 403/Cloudflare; Jambojet, KQ and kaa.go.ke blocked;
flysafarilink.com Incapsula (its 2026 timetable PDF used instead); Expedia 429; insurance premium unpublished;
Mara Triangle fee table is an image; no Samburu county fee table; eTA stay length unpublished; no 2027 lodge
rate sheets for most hotels (2026 rates labelled).

## Stage: english-reviewed — 2026-12-02

**Status: all 22 guides reviewed** (`review.status` and registry `published`, `factCheckedOn`, `photosApprovedOn`
and `offersCheckedOn` 2026-12-02). The country stays `hidden` in `site/country-policy.json` (noindex, not in the
sitemaps) until the publisher switches it. Acceptor: Claude (Yuki's instruction in the AfricaVela project,
2026-12-02), an agent that neither wrote, fixed nor scored the edition. Branch `claude/kenya-english-review` from the
writer head `e1d4713` (draft PR #14), merged with `main` (`2aac71d`, no conflicts). Pull request
[#18](https://github.com/YukiIkemori/africa/pull/18); the merge commit is recorded below once merged, and
**translation starts from it**.

**Measurement** ([audit](../precheck/kenya/audit.md)): mechanical gate clean (edition_lint 0 errors, 1 warning;
article_check expected errors only; 16 non-2xx URLs, 14 bot refusals and 2 dead press/locator pages). 40-claim recheck
(seed 821202): **5 misses (limit 1)**, the main one the Mara 10:00 rule applied to the Mara Triangle. 14 shared facts:
7 identical, 7 with differences. Blind scores (seed 6612, review-free copies): diani-beach 8.0, food-kenya 7.0,
samburu 8.0, solo-female-travel-kenya 8.0, money-kenya 7.0 (writer 8.6–8.7). Photos: all 110 opened, 66 licences read
on Commons, 26 flagged.

**Method.** Six fact-check packets in parallel (3–4 guides each, one owner per file) with the audit patterns and the
blind-score lists as contracts; a second, deeper check of the booking-critical guides (health and safety, Nairobi,
safari and Maasai Mara, transport and both itineraries, entry and first trip); two cross-guide sweep workers (11 guides
each) fed with every settled figure; a closure check of the five contract lists (all pass after the acceptor's
closing edits). About 580 string edits in 30 fix lists, applied with `tools/patch_strings.py`, plus source entries.
The strictest-of-four advisory record (UK 6 Nov, Canada 1 Dec, Germany 2 Dec, France 25 Nov 2026) was rebuilt and
copied into every guide.

### Fixes by kind

- **Facts (booking-critical):**
  - Mara fees: the 10:00 last-morning rule rests only on Masai Mara Travel (the Narok 2025/26 PDF says "per person"
    only), and the Mara Triangle's own fee table sells a 12-hour 06:00–18:00 ticket that "will not carry overnight".
    Every plan now counts the departure morning (kenya-7-days: four Triangle tickets, total USD 6,660 for two,
    8,080 with the London flight). The Narok fee is labelled "2025/26 schedule" wherever a 2027 trip uses it.
  - Safarilink Ukunda times from its 2026 PDF, read page by page by the acceptor: Wilson→Ukunda 09:45 and 14:00
    daily (15:45 Mon/Thu/Fri/Sun in high season); Ukunda→Wilson 11:25 and 15:45 daily (14:00 and 17:30 in high
    season). The flysafarilink.com page (11:10/15:30) is stale. No 2027 airline timetables exist yet.
  - Masai Mara Travel windows: fly-in USD 2,400 runs 1 June–30 September 2027; road USD 1,240 runs 3 January–30 June
    2027. kenya-trip-cost re-priced on kenya-10-days' exact route: USD 6,000 / 7,230 / 10,820 for two
    (3,000 / 3,615 / 5,410 each).
  - Entry: eTA window attributed to Germany; Kenya's eTA asks 6 months and one blank page, the UK two pages; eTA valid
    90 days from issue, stay set at the border, re-entry from EAC states; Ebola screening in force since May 2026 (KCAA
    AIC 07/26); onward yellow fever certificates for Tanzania, Rwanda and South Africa; Tanzania's own visa and
    insurance. health.go.ke now serves a gambling page and was removed as a source.
  - Distances: Nairobi Terminus under 10 km from JKIA and about 16 km from the centre; Terminus–Diani about 40–43 km;
    Nairobi–Sekenani about 225 km; JKIA–centre about 16 km; Wilson–Nairobi NP Main Gate about 5 km.
  - Smaller: Reteti's distance (own page), Ashnil 19 tents, Basecamp 17 tents and peak July–September, Kicheche rates
    by season, KWS child band (6–17, five and under free, LN 160), KWS night-drive fee, Sheldrick plus the Nairobi NP
    fee, NMK "visitor from outside Africa", Expressway payment, Madaraka child fares, the KATO bond's scope.
- **Safety:** the strictest of the four advisories with exact scope (Germany's Baringo, West Pokot, Turkana, northern
  Tana River and Moyale; Canada and Germany on Mandera, Wajir, Garissa and mainland Lamu; France's curfews and "limit
  travel" in Laikipia and Samburu; Canada on Isiolo); Nairobi per France and Germany (no getting about on foot, above
  all after sunset; Eastleigh, Pangani, Kibera, Mathare; daytime bag-snatching in Westlands); no night driving outside
  towns, and pre-dawn transfers out of the plans (coast returns on the 15:00 Express or Safarilink); tuk-tuks and
  boda-bodas per Canada and France; hotel cars after dark in Watamu; staff escorts in unfenced camps; France's park
  rule; the 10 August 2027 election line; Lamu events cut to one advisory line; Germany warns of the coast north of
  Malindi but sets no formal level. Malaria: at least eight weeks ahead (UK), very low only in central Nairobi and
  above 2,500 m.
- **Prices and sources:** every African Spice Safaris rate (about 60 hotel rates) now names the reseller; 2026 rates
  for 2027 trips labelled once; guidebook and blog figures that could not be re-read removed (Lonely Planet's Hell's
  Gate prices and hours, Kaya Kinondo's KES 800, a "USD 120 (KES 8,000)" conversion); directories and booking sites
  named where no official price exists. Budgets recomputed: safari-kenya fly-in about USD 6,090 for two; maasai-mara
  3,670 / 3,850 / 7,060; solo road 2,150 / fly-in 5,740.
- **Photos:** 18 replaced (first-trip ×2, kenya-7-days, entry, festivals ×2, trip-cost ×2, kenya-10-days, laikipia ×2
  incl. the hero, safari's late northern white rhino Sudan, money's banknote scan, the health hero with an operator's
  logo, transport, solo, lake-naivasha, amboseli, nairobi's 2005 museum entrance), 4 recaptions (maasai-mara hero is a
  topi herd), 2 credit fixes. Every guide keeps 4–6 photos; photos.json 110 entries, no duplicate.
- **Voice and contracts:** research narrative removed; food-kenya gets Indian and vegetarian food, safari meals and
  dated menu prices; money-kenya a shared-safari daily figure; diani diving months and beach-seller advice; samburu
  Sera rhino and a shorter safety section; solo advice on unwanted attention.
- **Region map** built from `docs/research/area-maps/regions-kenya.json` (first-trip, best-time, where-to-stay;
  area id `nairobi` renamed `nairobi-region` so it no longer collides with the point id); area names still need the
  14 languages at translation.

### Checks at handover

`generate.py --origin https://africavela.com`: 150 pages, 0 indexable (country hidden); `validate.py`: 0 errors, 44
published articles. Unit tests 344 OK. article_check OK for all 22; edition_lint 0 errors, 1 warning (where-to-stay:
the Mara conservancies row names three upper-band camps; no conservancy camp publishes a budget rate).

### Open items for Yuki

- kws.go.ke (TLS) is never readable: KWS fees rest on Legal Notice 160 of 2025 (Parliament library copy); Nairobi NP
  hours, cashless gates and the Hell's Gate gorge-guide rule are attributed to operators or Lonely Planet.
- The Narok-side 10:00 exit rule, ticket hours and gate payment methods rest only on Masai Mara Travel; Narok has no
  2026/27 or 2027 schedule online. Samburu and Isiolo fees rest on an operator guide site (no county table online).
- Unpublished: the Kenyan travel-insurance premium, Kenyan banks' foreign-card ATM fees, whether the JKIA Safaricom
  counter opens M-Pesa, AirKenya fares, 2027 airline timetables, most 2027 hotel rate sheets (2026 labelled),
  Crab Shack and Kaya Kinondo prices, named nyama choma bars and Archers Post cafés.
- Blocked: travel.state.gov (no US level stated), magicalkenya.com, jambojet.com, kenya-airways.com, kaa.go.ke,
  flysafarilink.com web pages, porinicamps.com, whc.unesco.org, immigration.go.ke and ecitizen, cdc.gov Yellow Book
  pages (wwwnc country pages used), Lonely Planet page bodies.
- KRA's 2024 notice on declaring phone IMEI numbers on the F88, and whether the East African Tourist Visa exempts from
  the eTA, are not settled on an official page; neither is stated in the guides.
- Leads not acted on: Crescent Island lists an "LNC Club" boat at KES 5,000 (possibly Muthu's own jetty);
  Madaraka cards (the KRC FAQ says no cards, metickets lists card machines at counters, both stated).
- Publish-stage items: og images, home-hero rows, `site/image-licenses.json` and `site/photo-copy.json` rows, the Kenya
  row of `site/entry-table.json`, `routes.json`.

### Merge (2026-12-02)

PR #18 merged into `main` as `ce6d4f86e0c433e183d589bb25b19a3a445f5706` after one green CI run. The writer's draft
PR #14 was closed as superseded (all its commits are in #18). **Translations of the 22 guides start from `ce6d4f8`.**

## Translation progress — 2026-12-02

**Stage for completed languages:** `translated`. Branch `codex/kenya-translation`, draft PR
[#21](https://github.com/YukiIkemori/africa/pull/21). German translation commit: `baf0a1c`.
Started from fetched `origin/main` at `bedba28d4100d3cb667656194d4a2ef5a83f9872` (PR #20),
which includes the accepted English edition from PR #18, `ce6d4f86e0c433e183d589bb25b19a3a445f5706`.
German, French, Italian, Spanish, Swedish, Dutch, Danish, Norwegian Bokmål, Finnish,
Polish, European Portuguese, Czech, Hungarian and Romanian are complete.
Independent translation precheck and review follow the full translation. Kenya remains hidden.

| Language | Guides | Country slots | Number patches remaining | ERROR | WARNING | QA short / register / other language |
|---|---:|---:|---:|---:|---:|---:|
| de | 22/22 | 23/23 | 0 | 0 | 55 | 0 / 0 / 5 |
| fr | 22/22 | 23/23 | 0 | 0 | 13 | 0 / 0 / 4 |
| it | 22/22 | 23/23 | 0 | 0 | 31 | 0 / 4 / 10 |
| es | 22/22 | 23/23 | 0 | 0 | 17 | 0 / 61 / 2 |
| sv | 22/22 | 23/23 | 0 | 0 | 22 | 0 / 0 / 2 |
| nl | 22/22 | 23/23 | 0 | 0 | 38 | 0 / 4 / 13 |
| da | 22/22 | 23/23 | 0 | 0 | 38 | 0 / 123 / 3 |
| no | 22/22 | 23/23 | 0 | 0 | 39 | 0 / 7 / 3 |
| fi | 22/22 | 23/23 | 0 | 0 | 60 | 0 / 0 / 2 |
| pl | 22/22 | 23/23 | 0 | 0 | 59 | 0 / 0 / 2 |
| pt | 22/22 | 23/23 | 0 | 0 | 49 | 0 / 0 / 18 |
| cs | 22/22 | 23/23 | 0 | 0 | 112 | 0 / 5 / 3 |
| hu | 22/22 | 23/23 | 0 | 0 | 64 | 0 / 554 / 2 |
| ro | 22/22 | 23/23 | 0 | 0 | 61 | 0 / 12 / 16 |

The ten-item sweep is complete across all 14 languages. The final run returned 0 errors,
658 warnings as itemised above, 0 short strings and 0 number patches. All 14 country
descriptions are within 170 characters.

German: all 4,211 stable IDs applied. The country description is 157 characters and the three
section descriptions are 154, 138 and 82. The 55 checker warnings comprise 28 numeric
representations of quantities or times written out in English, 23 translated negations or
restrictions flagged by the checker, and four hits on the article `The` in hospital names.
Of the five other-language candidates, two are quoted English source page titles, one contains the
official name The Stables, and two are German railway timetable descriptions. Cross-language
duplicates: 0 in the German run. Local build and validation passed with 172 pages and 0 indexable.

French: all 4,211 stable IDs applied. The country description is 151 characters and the three
section descriptions are 141, 161 and 92. The 13 checker warnings comprise five centuries
expressed in Roman numerals in Watamu, four translated negations or restrictions (entry,
transport, first trip and trip cost), and four hits on `The` in official hospital names.
Two of the other-language candidates are quoted English page titles. The other two are French
rainfall summaries for Voi and Narok. The joint German and French QA found 0 cross-language
duplicates. Local build and validation passed with 194 pages and 0 indexable.

Italian: all 4,211 stable IDs applied. The country description is 147 characters and the three
section descriptions are 121, 152 and 93. The 31 checker warnings comprise 16 translated
negations or restrictions, 11 numeric candidates (written-out centuries, repeated explicit date
years, and `IVA` interpreted as the Roman numeral IV), and four hits on `The` in official hospital
names. Register candidates are three third-person verb forms and the pronoun `Lei` referring
to Karen Blixen. The ten other-language candidates are Italian prose or official English names
and source titles. The joint German, French and Italian QA found 0 cross-language duplicates.
Local build and validation passed with 216 pages and 0 indexable.

Spanish: all 4,211 stable IDs applied. The country description is 155 characters and the three
section descriptions are 119, 131 and 84. The 17 checker warnings comprise ten numeric flags
(Roman-numeral centuries and `IVA` interpreted as IV), three preserved restrictions or negations,
and four hits on `The` in hospital names. All 61 register candidates were checked in context:
they are nouns, names or subjunctives. Both other-language candidates are quoted source page
titles. Joint QA found 0 cross-language duplicates. Local build and validation passed with
238 pages and 0 indexable.

Swedish: all 4,211 stable IDs applied. The country description is 151 characters and the three
section descriptions are 107, 125 and 82. The 22 checker warnings comprise 13 preserved negations
or restrictions, five century expressions, and four hits on `The` in official hospital names.
Both other-language candidates are quoted English source titles. Joint QA found 0 cross-language
duplicates. Local build and validation passed with 260 pages and 0 indexable.

Dutch: all 4,211 stable IDs applied. The country description is 140 characters and the three
section descriptions are 115, 124 and 93. The 38 checker warnings cover 34 preserved negations
or restrictions and four hits on `The` in official hospital names. The four register candidates
are uses of `u` in the speed unit `km/u`. The 13 other-language candidates are Dutch prose or
quoted English source titles. Joint QA found 0 cross-language duplicates. Local build and
validation passed with 282 pages and 0 indexable.

Danish: all 4,211 stable IDs applied. The country description is 140 characters and the three
section descriptions are 110, 109 and 79. The 38 checker warnings cover 24 preserved negations
or restrictions, nine numeric flags (five century expressions, three explicit years in date
ranges and a fee written numerically), and five hits on English words in official names.
The 123 register flags are occurrences of capitalized `I` used as a preposition. Other-language
flags cover two quoted English titles and a Danish train timetable. Joint QA flagged two identical
Swedish and Danish strings, the Southern Palms pool caption and the Amaica location and price,
which read naturally in both languages. Local build and validation passed with 304 pages and
0 indexable.

Norwegian Bokmål: all 4,211 stable IDs applied. The country description is 157 characters
and the three section descriptions are 105, 104 and 77. The 39 checker warnings cover 24
preserved negations or restrictions, ten numeric flags (six century expressions, three explicit
years in date ranges and a fee written numerically), and five hits on English words in official
names. The seven register candidates use `deres` as a third-person possessive. The three
other-language candidates are two quoted English titles and a Norwegian source note about tips.
Joint QA flagged one shared caption with Swedish, for Karen Blixen Coffee Garden, in addition
to the two previous Danish flags. Local build and validation passed with 326 pages and 0 indexable.

Finnish: all 4,211 stable IDs applied. The country description is 150 characters and the three
section descriptions are 103, 106 and 93. The 60 checker warnings cover 39 preserved negations
or restrictions, 16 numeric flags (ten repetitions of a year within a date range or sequence
and six century expressions), and five hits on English words in official names. Both
other-language candidates are quoted English titles. Joint QA found the same three shared
Scandinavian strings. Local build and validation passed with 348 pages and 0 indexable.

Polish: all 4,211 stable IDs applied. The country description is 137 characters and the three
section descriptions are 108, 105 and 80. The 59 checker warnings cover 33 preserved negations
or restrictions, 21 numeric flags (Roman-numeral centuries, decade formatting and repeated
years in date ranges), and five hits on English words in official names. Both other-language
candidates are quoted English source titles. Joint QA found the same three shared Scandinavian
strings. Local build and validation passed with 370 pages and 0 indexable.

European Portuguese: all 4,211 stable IDs applied. The country description is 156 characters
and the three section descriptions are 113, 123 and 82. The 49 checker warnings cover seven
preserved negations or restrictions, 37 numeric flags (Roman-numeral centuries, repeated years,
a quantity written numerically, and `IVA` or `VIH` parsed as Roman numerals), and five hits on
English words in official names. The 18 other-language candidates are European Portuguese
text or quoted English source titles. The search for the disallowed second-person register and
Brazilian forms had zero hits. Joint QA retained the same three shared Scandinavian strings.
Local build and validation passed with 392 pages and 0 indexable.

Czech: all 4,211 stable IDs applied. The country description is 151 characters and the three
section descriptions are 116, 100 and 77. The 112 checker warnings cover 87 preserved negations
or restrictions, 20 numeric flags (century and decade patterns and repeated years), and five hits
on English words in official names. The five register flags are third-person or demonstrative
pronouns. The other-language candidates are two quoted English titles and a Czech driving-distance
source note. Joint QA had the same three shared Scandinavian strings. Local build and validation
passed with 414 pages and 0 indexable.

Hungarian: all 4,211 stable IDs applied. The country description is 168 characters and the three
section descriptions are 119, 124 and 79. The 64 checker warnings cover 31 preserved negations or
restrictions, 28 numeric flags (written-out quantities, centuries and date patterns), and five hits
on English words in official names. The register scan flagged 554 candidates, including abbreviations
such as USD, English names and third-person verbs. A direct search for informal address and for
`kétágyas` had zero hits after fixes. Both other-language candidates are quoted English source titles.
Local build and validation passed with 436 pages and 0 indexable.

Romanian: all 4,211 stable IDs applied. The country description is 157 characters and the three
section descriptions are 113, 128 and 79. The 61 checker warnings cover 38 negations or restrictions,
17 numeric flags (centuries, repeated years and repeated numbers such as 24-hour notation) and six
hits on English words in source titles or official names. The 12 register hits are substrings within
Romanian words and phrases; the 16 other-language hits are Romanian text or quoted English source
titles. Local build and validation passed with 458 pages and 0 indexable.

### Cross-language sweep

Source and translated strings were matched by stable ID and searched for the ten translation
traps. The sweep covered advisory-zone wording, explicit admission tickets and permits,
per-person and two-person rates, round-trip fares, booking order, decimals and clock times,
inclusive cutoffs, nights in descriptions, KES and USD formatting, airport transfer direction,
negations and conditions for night travel, park walking and malaria, and Hungarian double rooms.

Corrections clarified that Nairobi's after-dark advice specifies how to travel. They also restored
night-time scope in Dutch, removed an unnecessary two-person limit from shared adult rates,
clarified neutral airport transfers, corrected the wording of a Norwegian permit extension and a
Finnish inclusive distance, and restored the German itinerary description's overland segment.
Thousands grouping was aligned with the repository's locale conventions. Hungarian double-room
wording was searched for `kétágyas` and `két-ágyas`; neither occurred. A separate comparison of
scheduled times and decimal values found no missing values. All Markdown tables kept their shape.

The final site build and validation passed with 458 pages and 0 indexable. The English and
country-policy files match the starting revision. The joint QA duplicate scan still reports three
valid shared Scandinavian captions or location strings. Translation precheck and review remain
separate follow-up stages.

### English source issues found while translating

- `entry-kenya`: the introduction says every visitor needs an approved eTA, while the answer and
  exemption section limit that requirement to visitors who are not exempt. The first-trip FAQ
  repeats the broad requirement.
- `best-time-kenya`, `maasai-mara` and `safari-kenya`: the English refers to Nairobi as an area of very low
  malaria risk. `health-and-safety-kenya` distinguishes central Nairobi from the UK advice for the
  whole city.
- `solo-female-travel-kenya`: the answer puts Diani and Watamu before a morning flight from
  Ukunda. The Watamu option in the body uses a Malindi flight arriving in Nairobi at 19:15 and adds
  a night. The same guide's blanket 72-hour window for emergency contraception warrants a source
  check in the English follow-up.
- `kenya-trip-cost`: the Kisite source note gives both USD 120 and KES 8,000. Those amounts
  do not convert at the exchange rate used in the budget. The body budgets in USD.
- `kenya-7-days`: the Narok fee source notes differ on whether age eight is free. The official
  schedule annotation and the main paragraph include age eight.
- `kenya-10-days`: the text describes the 14:00 Ukunda–Wilson flight as seasonal in January–March.
  Source note 18 lists three high-season windows.
- `samburu`: the Ashnil tent count is 19 in the text and operator source and 30 in the reseller
  source note. The Sabache source note lists both 2.5 hours to the summit and a three-hour ascent.

- `laikipia-and-ol-pejeta`: one Ngare Ndare source note calls for booking at least two days ahead.
  The following source note and the body say at least three days.

The English source files retain their accepted revision.

## Stage: translation-reviewed — 2026-12-06

**Status: all 22 guides reviewed in all 14 languages** (`translation_check.py --mark reviewed`; not `published`).
The country stays `hidden`. Reviewer: Claude (Yuki's instruction in the AfricaVela project, 2026-12-05/06), an agent
that did not translate. Branch `claude/kenya-translation-review` from Codex's `codex/kenya-translation` (draft PR #21),
merged with `main`. Procedure: skill `africavela-review-translation` and the project's translation-check prompt.

**Rounds.** (1) Mechanical checks: `translation_check` 0 ERROR, `translation_qa` short 0 (register and other-language
hits are the known false positives listed above). (2) First sample, seed 61205, all 14 languages, fixes. (3) Cross-language
fixes of the sentences that failed. (4) Full reads of de es no fi pl and a native read-through of cs hu ro (counts of
round 2 were not recorded; these languages are treated as having failed it). (5) Fresh residual sample, seed 82606, every
language, each by a proofreader who had not fixed that language. (6) The 24 English sentences with an error in (5) reread
in all 14 languages (~70 fixes). (7) Pattern sweep: 178 English strings carrying a repeated error pattern, reread in all
14 languages (~150 fixes; see the [watchlist](kenya-translation-watchlist.md)). (8) it, pt and ro, which had about 20
booking-critical pattern fixes each, sampled again with seed 91206; the pt findings reread in the other 13 languages
(11 fixes). Row-level results (before/after for every fix): `docs/runbooks/kenya-translation-review/results-2026-12-06.json`.

| Lang | Sample 82606: errors / booking-critical (of 150) | Cross fixes | Pattern fixes (booking) | Sample 91206 | Result |
|---|---|---:|---|---|---|
| de | 2 / 0 | 8 | 10 (2) | – | pass |
| fr | 1 / 1 | 7 | 13 (10) | – | pass |
| it | 2 / 0 | 2 | 23 (20) | 0 / 0 | pass |
| es | 0 / 0 | 4 | 8 (2) | – | pass |
| sv | 4 / 0 | 6 | 8 (3) | – | pass |
| nl | 2 / 1 | 3 | 8 (2) | – | pass |
| da | 3 / 0 | 10 | 6 (3) | – | pass |
| no | 2 / 1 | 4 | 10 (1) | – | pass |
| fi | 1 / 1 | 5 | 7 (2) | – | pass |
| pl | 2 / 1 | 6 | 6 (0) | – | pass |
| pt | 0 / 0 | 7 | 23 (18) | 4 / 1 | pass |
| cs | 3 / 0 | 2 | 1 (1) + 10 by an interrupted worker | – | pass |
| hu | 2 / 0 | 4 | 4 (2) | – | pass |
| ro | 2 / 0 | 1 | 21 (19) | 0 / 0 | pass |

Acceptance: at most 5 of 150 rows with a real error and at most 1 booking-critical, counted before the fixes.

**Main mistranslations** (all fixed in every language): "Beyond Ol Pejeta" read as "outside Ol Pejeta"; land "leased
from" Maasai landowners turned round; "either" read as "both"; directions added to neutral airport and airstrip
transfers; "reserve fee" as a booking fee (cs, pt) and "reserve fund" as the reserve's fund (de, pl); camp and
night-drive minimums ("asks for two nights", "runs once four have booked") softened; "starts at" dropped (fi).

**English issues reported, not changed:** kenya-7-days calls the international round trip "the flight home"; the
earlier list above still stands.

**Next:** publication with skill `africavela-publish` when Yuki decides AfricaVela's launch order.

### Merge (2026-12-06)

PR #34 merged into `main` as `65822aefef0fdff9116c3ab4cf050139ed9b12fd` after one green CI run. Codex's draft PR #21
was closed as superseded (all its commits are in #34). Kenya stays `hidden`; overlays are `reviewed`, ready for
`africavela-publish`.

### Hotel names in the stay guide (2026-12-06)

`where-to-stay-kenya` named only 8 of its 21 hotels by their exact names in the body, so 13 were not Stay22 links
(rules section 9). Karen and Westlands now each end with one sentence naming their three picks, Kilimani names The
Monarch Hotel, and the first mentions of Elewana Sand River Masai Mara, Hemingways Ol Seki Mara, PrideInn Hotel Diani
Beach, Southern Palms Beach Resort, Almanara Luxury Boutique Hotel & Villas and The Stables, Ol Pejeta use the full
names, in English and all 14 overlays (`sourceModifiedAt` 2026-12-06). No fact changed. An independent reviewer
checked the 14 languages and fixed wording in de, it, es, pl, cs and ro and the sentence order in nl, da, no, pl, pt,
cs and ro. Result: 21 of 21 hotels linked in every language.

## Stage: public — 2026-12-07

Published at Yuki's request (2026-12-07, AfricaVela project): all six countries together, in all 15 languages.
Country `public` in `site/country-policy.json`, every reviewed overlay marked `published`, `liveLanguages` all 15,
site-wide `X-Robots-Tag: noindex` removed from `site/firebase.json` (first launch; `build-report.json` keeps its own).
Front image, licence and 15-language caption in `site/image-licenses.json` and `site/photo-copy.json`; share image
`site/assets/og/<country>.jpg`. Open items above stay as recorded (accepted as residuals for launch). PR and live
checks: see the PR "AfricaVela: publish all six countries".

## City stay guide: where-to-stay-nairobi (English reviewed, 2026-12-07)

Yuki's request (2026-12-07, project thread "アフリカベラに都市別の宿ガイドを足す"): city stay guides for Cape Town,
Zanzibar and Nairobi on the AsiaVela model, with Stay22 boxes, English first, then acceptance; translations later.
Branch `claude/project-thread-knahy5`.

- Stage: **english-reviewed**. `review.status` and registry status are `reviewed`, not `published`: the country is
  public, so a published English-only guide would go live alone. The guide is not built until its 14 translations
  are reviewed; then the publisher sets `published` for all 15 languages together.
- Writer, eight blind-score rounds (fresh scorer each round, `briefs/editor.md`): 7.0 -> 7.5 -> 8.0 -> 7.5-8.0,
  plateaued; closed by the stop rule (review skill 2b). One set of hotel picks per district: districts shared
  with `where-to-stay-kenya` reuse its three hotels word for word.
- Precheck and review by separate agents: claims ledger `docs/precheck/kenya/english-claims.json` (this slug), notes
  `docs/precheck/kenya/city-stay-nairobi.md`. Review recheck of 20 random ok claims: see the guide's review.notes.
  Pages were read with WebFetch (the session's proxy blocked curl), quotes saved under .work (not committed).
- Photos: Commons, approved by the area-maps thread; hero checked by the reviewer. Area map built from OSM and
  held in `docs/research/area-maps/held/kenya--where-to-stay-nairobi.json` (validate.py only accepts maps of published
  guides): move it to `content/kenya/areamaps/` at publication.
- At publication also: add a `site/stay-picks.json` entry if the destination guide should show these picks, and
  consider linking the guide from the destination guide's `related`.
- Open (shared with the published where-to-stay-kenya, not edited here): Sarova Stanley's note puts the Thorn Tree
  board "on the pavement" (the page: "at the center of the restaurant"); "Mbagathi Ridge" (Hemingways), "near Museum
  Hill" (Norfolk) and "Rose Avenue" (Monarch) are on no page read. transport-kenya's "from USD 25" Wilson–JKIA and
  "from USD 20" JKIA–centre now read USD 22.29 and 18.26. Fix both guides together at the next Kenya edit.

## City stay guide where-to-stay-nairobi: translations and publication (2026-12-07)

Stage: **public** (all 15 languages). English `review.status` and registry `published`; area map moved from
`docs/research/area-maps/held/` to `content/kenya/areamaps/where-to-stay-nairobi.json`.

- Translation: 14 languages by Claude (Sonnet) workers, one per language, from the reviewed English merged in PR #55
  (commit 42267336). Number formats by `translation_numbers.py` (the Bank of Tanzania rate line in the Zanzibar sources
  keeps the English style: the checker rejects a grouped number with a 3-4 digit decimal).
- Precheck (separate Sonnet workers): full fidelity review of every string in each language (about 180 fixes over the
  three guides, mostly grammar and calques); cross-language check of 17 misread sentences (40 fixes, 10 booking-critical:
  pt "one way" as "per trip"); residual sample seed 41207 (150 rows per language over the three guides, 50 per guide):
  all 14 passed (0-5 rows, 0 booking-critical).
- Review (fresh Sonnet workers): acceptance sample seed 90731 (the 34 long strings not in the precheck sample, all
  medium strings and source notes to 150 rows; the three guides have only about 184 long strings). 12 languages passed
  (0-3 rows, at most 1 booking-critical). da failed (one repeated phrase: "natten til den 14." for the night of
  14 December, 7 rate lines) and cs failed (6/150, weekday abbreviations "po"/"ne" read as after/not, self-catering as
  room only). Both had a second full review by new workers (da 8 fixes, cs 31 fixes) and a final sample with seed 55123:
  da 2/150, cs 0/150, both 0 booking-critical. The date wording was then checked in the other 12 languages (no had the
  same error in 9 Zanzibar rates; fi and ro had self-catering as self-service / no meals): fixed.
- Open: cs writes the Bank of Tanzania rates "2.681,539" (dot grouping) because the checker refuses a space-grouped
  decimal; hotel names after a definite article ("Il The Marly", "Das The Cape Colonial") left as house style.

## SIM/eSIM guide connectivity-kenya: English, translations and publication (2026-12-08)

Stage: **public** (all 15 languages), with the five other countries' SIM guides in one PR. Model: AsiaVela's
`connectivity-thailand`. The generator now shows the Stay22 "rooms for your first nights" box on connectivity guides
(`FIRST_NIGHTS_RE`), as on entry, money and first-trip guides.

- English: written by one Claude agent from operators' and regulators' pages read on 2026-12-08; independent fact and
  photo check by another (fixes recorded in `review.notes`); one blind editorial score (7.5/10, 12 findings as the
  contract); one editing pass; closed by checklist (PASS, every critical finding fixed). No re-score.
- Translation: 14 languages by Claude (Sonnet) workers, one per language; full fidelity review of every string by
  separate workers (Rwanda Starter Pack wording, the most common error, fixed everywhere); cross-language check of 17
  misread sentences (Kilimanjaro airport vs mountain, safari operator vs mobile operator, scratch/recharge cards,
  liveness check, recharge vouchers, ordinary residence, pay-as-you-go); acceptance sample seed 61847 (150 rows per
  language over the six SIM guides): all 14 passed (0-4 rows, at most 1 serious); cs, hu, ro read through once more.
- Rate line in the Rwanda sources keeps "1,478.695" in most languages (the checker refuses a grouped 3-digit decimal).
- Open: kenya-trip-cost and money-kenya still price SIMs at about KES 1,000 for 5 GB from Paybill KE (a payments blog); Safaricom's own figures give KES 4,500 for two lines with 12 GB Jambo bundles. money-kenya says Safaricom does not say whether its airport counter can open M-Pesa; its M-Pesa page says a Safaricom Shop or Care Desk registers foreign passports. Fix both guides together at the next Kenya edit.

## Day-trip guides (8 December 2026): day-trips-from-nairobi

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
- Open (sibling): lake-naivasha-and-hells-gate quotes Transfeero at about USD 140 each way; the live page starts at USD 178.95.

## Family guide (2026-12-08)

**Stage: english-drafted.** New planning guide `family-kenya` ("Kenya with children"), requested by Yuki on
2026-12-08; registry and `review.status` "drafted", no `factCheckedOn`, so it is not built until it is reviewed,
translated and published. Branch `family-kenya` (local worktree).

- Eight sections: eTA and insurance per child (group application, Germany's consent-letter advice); malaria for
  children (UKHSA 2026 guidelines: weight-based doses, atovaquone-proguanil and mefloquine from 5 kg, no doxycycline
  under 12), yellow fever from nine months, sun, rabies and fresh water; a table of camp and activity age limits
  (Basecamp Masai Mara, Enchoro, Kicheche Mara North / Bush Olare / Valley Naboisho, Saruni Eagle View, Hemingways
  Ol Seki, Governors' balloon 8+ and 1.2 m, Ol Pejeta); a children's fee table (KWS, Narok/Mara Triangle, Mara North,
  Ol Pejeta, Sheldrick, Giraffe Centre, Madaraka Express, Safarilink); family rooms at the where-to-stay-kenya hotels;
  Nairobi with children; small planes, the train and car seats; a family week (2 Karen + 4 Mara) and a fortnight
  (+ 7 Diani). 5 FAQs, 47 sources, 5 new photos (`family-kenya-1` to `-5`).
- Stay22: `site/stay-picks.json` entry `kenya/family-kenya` -> `where-to-stay-kenya`, bases Karen, Maasai Mara reserve
  and its gates, Diani Beach, `after` 4 (the rooms section).
- Open items: no Kenyan child car-seat rule found (advice only); Elewana's rates page behind a bot check (not used);
  Basecamp Masai Mara figures are its 2026 table; flight times are 2026 timetables; KWS child band 6-17 as in the
  reviewed Nairobi and Amboseli guides; blind editor scoring not run by the writer (left for the precheck).
- Checks: article_check only the expected draft error (no factCheckedOn); edition_lint 0 errors (1 existing warning on
  where-to-stay-kenya); unit tests OK; build and validate as recorded in the commit report.

### English precheck (family guide, 2026-12-08)

**Stage: english-prechecked** (family-kenya only; `review.status` stays "drafted", no `factCheckedOn`). Branch
`family-kenya`, on top of the writer's commit 314108a. Every cited page was re-read on 2026-12-08 (texts under
`.work/precheck/kenya/pages/fam/`, not committed); the two image-only PDFs (Safarilink 2026 timetable, LN 160 schedule
B) were rendered and read page by page.

- Claims (`docs/precheck/kenya/english-claims.json`, family-kenya): 96 judged = ok 67, fixed 12, softened 2, removed 0,
  unverifiable 0, general 15 (titles, questions, cross-references, itinerary days, advice with no number). All 78
  ok/fixed quotes were found again in the saved page texts. No separate recheck worker was available, so the
  40-claim sample of step 8 is left to the reviewer.
- Wrong facts fixed: dose "by weight, not age" (UKHSA: weight and age, weight the better guide); rabies first aid
  "15 minutes" (TravelHealthPro: flush for several minutes, then soap); the USD 400 private vehicle is Basecamp Masai
  Mara's price, not every Saruni Mara camp's; Hemingways Nairobi's USD 210 child rate is for ages 6 to 12 (6 to 16 is the
  child band); Kicheche Mara North closes 1 April and reopens 23 May 2027; Mara flight 30-45 min -> 30 minutes to an hour
  (AirKenya first stop 30 min, Mombasa Air Safari 1 h, as in maasai-mara); AirKenya stores excess luggage (not "hard
  cases"); Mara North conservancy "under 3 free" not on Kicheche's sheet (dash); Safarilink fare is before taxes;
  Mombasa Air Safari's 13:45 is the coast-airstrip arrival, not Ukunda alone; FAQ conflated eTA and insurance
  exemptions (insurance exemptions are narrower: EAC citizens, residents, diplomats, crew, transit); the 10-day
  itinerary description.
- Missing conditions added: Madaraka Express minor ticket needs a birth certificate, and a second child under 3, or one
  who needs a seat, pays the child fare; Safarilink allows 20 kg to Diani and none for an infant without a paid seat;
  beaches "no lifeguards" -> generally unsupervised, no warning system (Canada; the FCDO safety page no longer carries
  the riptide text, so Canada's advice was added as a source and "France" dropped from the night-driving line).
- Softened: "most camps pay the park fees and bill them" -> camps charge the reserve or conservancy fee on top of the
  room rate (Basecamp, Kicheche sheets); Nairobi National Park "06:00 opening" -> "at dawn" (the hour rests on an operator
  page; kws.go.ke fails TLS).
- Enchoro: no minimum age published, so the table and FAQ now say infants stay free up to 2 instead of "all ages".
  Basecamp Masai Mara "all ages" kept: Saruni's family page welcomes children of all ages and its 5+ list does not
  name Basecamp Masai Mara; the rate sheet has under-5s free.
- Voice and length: reader text cut from about 2,870 to about 2,650 words (tables another 320): repeated malaria and
  age-limit lines, Almanara and Enchoro detail (they are in the hotel box), the Giraffe Centre talk and busy hours,
  shorter FAQs. edition_lint shows no voice warning on the guide.
- Consistency: KWS (LN 160 schedule B, page image: Nairobi child USD 40, Amboseli 45), Narok 2025/26, Mara Triangle,
  Sheldrick, Giraffe Centre, Mombasa Air Safari fares and times, Madaraka times and fares agree with nairobi,
  maasai-mara, transport-kenya and diani-beach. Mara North conservancy fee here is the 2027 USD 150 (Kicheche 2027 sheet);
  where-to-stay-kenya still gives the 2026 USD 130 with its date: both dated, left as they are. Stay22 entry checked:
  bases "Karen", "Maasai Mara reserve and its gates", "Diani Beach" match where-to-stay-kenya exactly, `after` 4 is
  the rooms section. Kicheche Mara North, Saruni Eagle View and Hemingways Ol Seki are in the "Maasai Mara
  conservancies" district, which is not in the family entry (three bases already): reviewer to decide.
- Hard to translate (rewritten): "One child under 3 travels free without a seat; a second one, or one who needs a
  seat, pays the child fare." "Hemingways ... one child of 6 to 16 may share a suite with two adults at a child rate,
  from USD 210 for ages 6 to 12." "Camps charge the reserve or conservancy fee on top of the room rate."
- Open for the reviewer: the krc.co.ke Madaraka FAQ page now carries injected casino spam (facts taken from
  metickets.krc.co.ke instead; consider dropping that source); Southern Palms' USD 240 rate ends 15 December 2026 and the
  Safarilink and Mombasa Air Safari timetables end 31 December 2026; Masai Mara Travel (a tour site) is still the only
  source for the 5.5-6 hour road time; photo -3's caption mentions lions out of the frame (from the Commons description).

### Review fix round (family guide, 2026-12-08)

Editor's fix round on family-kenya against the blind score's 14 findings (7/10; `.work/family-scores/kenya-findings.md`,
results in `kenya-fixes.md`): all 7 booking-critical and all 7 other items fixed, one round. New "What a family week costs"
section (two adults, children of 6 and 10, August, 2026 rates): about USD 12,670 in Kenya (USD 15,510 with London flights),
about USD 8,930 in January-February, about USD 18,260 for the August fortnight with Diani; arithmetic in `review.notes`.
Also: Basecamp season dates and high-season rates, Mombasa Air Safari return and through fares (no child fare published),
operator flight times replacing the 30-45 min line, Safarilink Ukunda-Wilson fare, Kisite fees (diani-beach wording, LN 160
child USD 15), Southern Palms rate for both windows and its Christmas five-night minimum, a season paragraph for the
fortnight, a Laikipia/Ol Pejeta alternative, Naboisho conservancy fee, water/rehydration and Amref sentences, a shorter
answer box. Stay22 entry kept as Karen / Mara reserve / Diani (the plan's three stops); conservancy camps outside it are no
longer named in the body (the Maasai Mara guide is linked for them). Claims: every new or changed sentence verified
(`claims.py check kenya family-kenya` passes; one unverifiable: the CBK 12 November rate copied from the published guides).
Reader text about 2,760 words (plain count). Not marked reviewed; the checklist check is left to a separate checker.

### English review closed (family guide, 2026-12-08)

Closed by checklist by an independent reviewer (not the writer, prechecker or fixer), against the 14 findings in
`.work/family-scores/kenya-findings.md`. Stage: `english-reviewed` (`review.status` and registry row `reviewed`; the
guide stays unbuilt until all 15 languages are reviewed).

| # | Finding | Type | Result |
| --- | --- | --- | --- |
| 1 | No family budget | booking-critical | fixed (week USD 12,670; Jan-Feb USD 8,930; fortnight USD 18,260; arithmetic re-added and correct) |
| 2 | Two seasons conflict in the fortnight | booking-critical | fixed |
| 3 | Basecamp rate for an unstated season | booking-critical | fixed (high USD 500/250, other USD 300/150, dates given) |
| 4 | No child fare for the main flights | booking-critical | fixed (Mombasa Air Safari publishes none; Safarilink Ukunda-Wilson 75%) |
| 5 | Flight time contradicts the timetable | booking-critical | fixed (10:00-11:00, 11:15-12:15) |
| 6 | Kisite day without fees | booking-critical | fixed |
| 7 | Diani rate expires before the beach season | booking-critical | fixed (USD 265 Jan-Apr and Jul-Aug 2026; five-night Christmas minimum) |
| 8 | Ol Pejeta rows lead nowhere | other | fixed |
| 9 | Road advisory cites unlisted sources | other | fixed |
| 10 | Research narrative in reader copy | other | fixed |
| 11 | Conservancy fees incomplete | other | fixed (Mara North billed by camps; Naboisho USD 130/65 + USD 5) |
| 12 | Health basics thin | other | fixed |
| 13 | Answer box overstates and is too long | other | fixed (reviewer dropped the eTA price so the box carries two prices) |
| 14 | Named hotels in a planning guide | other | fixed (decision: stay entry Karen / Mara reserve / Diani; only hotels in those bases named) |

Result: booking-critical 7 of 7, other 7 of 7: pass. Spot-check of 10 fix-round claims re-opened today (Mombasa Air
Safari return and through fares and times; Saruni 2026 Basecamp sheet rates and insurance rule; Southern Palms 2026 rates
and Christmas minimum; Perfect Evaworld Kisite day; Ol Pejeta 2026-27 factsheet; Ol Pejeta Stables; Masaimara.co.ke
Nairobi day; Amref Tourist Bronze Plus USD 35; Hemingways Naboisho fee): 0 misses. Five photos opened, all
location-correct. Still open (noted, not blocking): 2026 timetables end 31 December 2026; no 2027 Basecamp or Southern
Palms rates; road time from an operator site; CBK 12 November rate unverifiable; Masaimara.co.ke now labels its prices
2027 (same USD 245 for two); Basecamp lists Flying Doctors cover as an extra, so the budget's Amref plans are not doubled.

## Family guide: translated, reviewed and published (2026-12-08)

`family-kenya` is public in all 15 languages (stage **public**). Translation: 14 Sonnet agents (two per language,
three countries each), `translation_batch.py` by stable IDs, stamped "Claude". Check: a separate agent per language
read every string against the English, then a seeded 150-string sample (seed 20261208; 0 serious errors left in every
language), then a cross-language pass over about 50 English sentences that were mistranslated in at least one
language (canopy walkway, conservancy and reserve fee, airport transfer without a direction, "N and over" age bands,
"before taxes/flights" as excluding, per person sharing, midday vs dinner, the return-flight ticket). Overlays marked
reviewed, then published with `translation_check.py --mark`; the English and the registry row are `published`;
`first-trip-kenya` lists the family guide in `related`. Reports: `.work/check/<lang>/report.md` (not committed).
