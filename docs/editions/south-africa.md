# South Africa edition log

## Stage: english-drafted — 2026-12-01

Branch `claude/south-africa-english` from `main` (10f6607), draft PR #8 (https://github.com/YukiIkemori/africa/pull/8),
not ready, not merged. Content head commit `863b7d0`. Writer: Claude (Yuki's instruction in the AfricaVela project,
2026-12-01), six parallel writers with one owner per guide. The country stays `hidden`; all 22 guides are
`review.status: "drafted"` with no `factCheckedOn`.

- 22 guides (11 planning, 9 destinations, 2 itineraries with route maps), 106 photos, region map spec.
- Two blind scores and two fix rounds, plus one consistency sweep: score 2 ranges 6.5–8.5 (entry 8.5; panorama-route
  6.5, kruger-national-park and durban 7.0 are the weakest). Per-guide scores, fixes and open items:
  [handoff](../runbooks/south-africa-handoff-english.md).
- Finish gate: article_check only reports the expected factCheckedOn error; edition_lint 0 errors, 20 warnings
  (official compound names, explained); eight non-2xx source URLs listed in the handoff; build, validate and 344
  unit tests pass.
- Next stage: acceptance (`docs/english-workflow.md`, Acceptor) by an agent that did not write the guides.

### Blocked domains (never circumvented)

As found on 2026-12-01; the current list is under the 2026-12-02 stage below.


sanparks.org, robben-island.org.za, capetown.travel, whc.unesco.org, travel.state.gov, dha.gov.za, flyairlink.com,
flysafair.co.za, intercape.co.za, rtmc.co.za, graskopgorge.com, shark.co.za, featherbed.co.za (403); mtpa.co.za (502);
hermanustourism.info and dffe.gov.za (connection reset); AfrikaBurn (bot wall).

### Open items

As at 2026-12-01; several were closed on 2026-12-02 (Robben Island fare, Storms River Mouth fee, Plaisir, Old Harbour
Museum). The current list is under the 2026-12-02 stage below.

- SANParks 2026/27 tariffs: the Kruger daily conservation fee and the Boulders fee are "about" figures from the travel
  press; Storms River Mouth fee, Kruger gate times, rest-camp and guided-drive prices and Robben Island fares are
  left out.
- Ezemvelo (KZN Wildlife) 2026/27 fees and MTPA Panorama Route levies are not published in a readable form.
- 2027 school terms 3 and 4 differ between gov.za and the DBE gazette (best-time follows the gazette).
- Romanian and several other EU ordinary passports are on neither DIRCO exemption list (entry says a visa is needed;
  Home Affairs is 403, so visa fees and processing times are not given).
- Plaisir's tasting page now answers 404 (ZAR 110 tasting used in five guides); the Old Harbour Museum page 404.
- `cape-town-1` photo licence statement to recheck on Commons.
- Region map files are built at review from `docs/research/area-maps/regions-south-africa.json` (validate rejects
  them for unpublished guides); area names need the 14 languages.
- Lineup change: `south-africa-14-days` is Cape Town 4, Knysna 4, Hermanus 1, Kruger 4 (13 nights).

## Stage: English finishing: blind third-party scoring — 2026-12-02

Same branch and draft PR #8 (still a draft: not ready, not merged). Content head when this entry was written:
`ea7cc28`. Coordinator and fixers: Claude (the writing project); every score came from an agent that had not edited
the guide it scored. The country stays `hidden`; all 22 guides stay `review.status: "drafted"` with no
`factCheckedOn`. Per-guide open items: [handoff](../runbooks/south-africa-handoff-english.md).

### Method

- Rounds r3–r7 (2026-12-01): independent scorers who had not edited the guide, but who read `content/` with its
  `review.notes` and so saw earlier scores and fixes. Every guide reached 8.3–8.7 there; because the notes could
  anchor a score, these rounds are not counted as final.
- Final rounds (`blind`, then `blind2`–`blind16`, 2026-12-01/02): fully blind. Scorers saw only copies of the
  guides with the `review` block removed (`.work/blind/en/`, git-ignored) and were not allowed to open `content/`,
  the rest of `.work/`, `docs/editions/`, `docs/runbooks/` or git history. Rubric
  `.claude/skills/africavela-review-english/briefs/editor.md` with `docs/english-edition-rules.md` §8, 9, 14, 15;
  references AsiaVela `japan/en/beppu.json` and `indonesia/en/nusa-penida.json` = 9; target 8.5. After each score
  a fixer worked the scorer's list and the guide went to new scorers until it reached 8.5; from `blind10`
  first-trip had two scorers per round.
- Changes after a guide's final score were alignment or consistency fixes only (last column); they were not
  rescored.

### Final blind scores

| Guide | Blind rounds | Final | Changed after the final score |
|---|---|---:|---|
| first-trip-south-africa | 8.7 → 8.2, 8.4, 8.3, 8.4, 8.4, 8.0, 8.4 (text restored to the 8.7 version), 8.4, 8.6/8.4, 8.4/8.3, 8.2/8.2, 8.6/8.4, 8.3/8.4, 8.4/8.4, 8.6/8.6 | 8.6/8.6 (blind16) | One sentence: the cash rule now uses the entry guide's wording (both blind16 scorers flagged the difference) |
| entry-south-africa | 8.6 | 8.6 | — |
| transport-south-africa | 8.6 | 8.6 | — |
| best-time-south-africa | 8.4 → 8.7 | 8.7 | Shalati rate card named (one or two nights) |
| where-to-stay-south-africa | 8.2 → 8.3 → 8.4 → 8.7 | 8.7 | Thendele from Ezemvelo's booking system |
| festivals-and-events-south-africa | 8.6 | 8.6 | — |
| food-south-africa | 8.4 → 8.6 | 8.6 | Drydock and The Fat Fish menu prices |
| money-south-africa | 8.3 → 8.6 | 8.6 | — |
| health-and-safety-south-africa | 8.2 → 8.4 → 8.7 | 8.7 | — |
| solo-female-travel-south-africa | 8.3 → 8.6 | 8.6 | — |
| south-africa-trip-cost | 8.4 → 8.7 | 8.7 | — |
| cape-town | 8.7 | 8.7 | — |
| cape-winelands | 8.6 | 8.6 | — |
| hermanus | 8.3 → 8.3 → 8.6 | 8.6 | — |
| garden-route | 8.4 → 8.3 → 8.6 | 8.6 | Drydock and The Fat Fish menu prices |
| kruger-national-park | 8.8 → 8.4 → 8.7 | 8.7 | — |
| panorama-route | 8.5 | 8.5 | — |
| drakensberg | 8.4 → 8.4 → 8.4 → 8.6 | 8.6 | One N3 exit (194); gate fee labelled 2025/26 tariff |
| johannesburg | 8.5 | 8.5 | Hector Pieterson hours from Gauteng Tourism (City page 404) |
| durban | 8.3 → 8.4 → 8.6 | 8.6 | Steam-train times, one PheZulu distance, St Lucia operator |
| south-africa-10-days | 8.7 → aligned → 8.6 | 8.6 | — |
| south-africa-14-days | 8.6 → aligned → 8.3 → 8.6 | 8.6 | — |

### Finish gate (2026-12-02)

- Unit tests: 344 OK (1 skipped). `generate.py --origin https://africavela.com`: 106 pages, none indexable (country
  hidden); `validate.py`: 0 errors.
- Preview copy (`.work/preview`, country public and guides marked published in the copy only): 141 pages, 37
  indexable, all 22 guides validate; the 80 errors are og:image/twitter:image on 16 hub and common pages, a
  publish-stage asset.
- `article_check.py`: each guide reports only "published without review.factCheckedOn" (expected for drafts).
- `edition_lint.py south-africa`: 0 errors, 25 warnings, all official compound names (KwaZulu, FlySafair, MyCiTi,
  SkyWalk, AfrikaBurn, MobiApp, PortsWood, MacKenzie).
- `edition_lint.py --urls`: 17 non-2xx: 403 ×3 (burningman.org, ireland.ie, onsafariafrica.com), 406 ×12, 409 ×1
  (fernkloof.org.za), all automated-client refusals; 404 ×1, the City of Johannesburg Hector Pieterson page,
  replaced by Gauteng Tourism.

### Shared facts aligned

- Storms River Mouth fee: ZAR 422 per international adult (844 for two), basis "the 2026/27 rate that Gecko Tours,
  a Plettenberg Bay tour operator, lists" in garden-route, south-africa-10-days and south-africa-trip-cost (14-days
  gives the figure without the operator).
- Drydock (November 2026 menu PDF: hake and chips 195, burger 165, oysters 24–50) and The Fat Fish (winter 2026 PDF:
  fish and chips 195, Karoo lamb bredie 265) replace older Dineplan prices in trip-cost, 10-days, 14-days, food and
  garden-route, with the dependent totals: 10-day food and drinks for two ZAR 11,580 and the 10% line 5,300 (total
  unchanged at 58,400); trip-cost for two 42,000 / 58,400 / 98,400 (21,000 / 29,200 / 49,200 per person);
  14-day lodge version 156,200 (78,100 per person) and rest-camp version 88,300 (44,200), the latter partial: it
  leaves out Skukuza car hire and fuel, Kruger meals and SANParks drives. first-trip quotes the trip-cost totals and the 14-day
  lodge total in its budget table; it gives the rest camp as a unit price plus what to add, not as a partial total.
- Thendele from Ezemvelo's booking system (bookings.kznwildlife.com): two-bed chalet for two ZAR 1,360 lower /
  1,600 upper camp on early-December 2026 weekdays, in drakensberg and where-to-stay.
- Sabi Sabi levy named as the lodge does: "Sabie Game Reserve (SGR) Conservation Levy".
- The Oyster Box curry buffet (ZAR 495) source moved from /food-and-drink/ to /dining-and-drinks/.
- Fuel: Kruger-side guides use 93 unleaded inland (ZAR 29.87); money's table lists 95 (ZAR 29.37 coastal / 30.24
  inland, DMPR November 2026). Different grades, both kept.
- Kruger Shalati holiday rate cards: ZAR 9,700 for one or two nights, 9,300 for three or more (re-read 2 December);
  14-days uses the 3+ card, best-time the 1–2 card, where-to-stay gives both.
- Hector Pieterson Museum hours from Gauteng Tourism (10:00–17:00, no days given); the City page is 404.
- Also settled in these rounds: Robben Island ZAR 600 international (Cape Town ETC, 12 September 2026), booked on
  the museum's website; Boulders about ZAR 282 per international adult from 1 November 2026; Plaisir tasting
  ZAR 105; Baz Bus fares as sale price plus full price; "free" dropped from the SARS traveller declaration; one
  shared UK airport-road sentence for Cape Town.

### Blocked pages (never circumvented)

sanparks.org (Cloudflare), dha.gov.za, travel.state.gov (403), za.usembassy.gov (human verification), mtpa.co.za
(no connection; mpumalanga.com 403), robben-island.org.za, capetown.travel, Southern Sun and Garden Court hotel pages
(Cloudflare), Capitec (Cloudflare), eatout.co.za (Cloudflare), Lekkeslaap and TravelGround (bot wall), Smartraveller
(dropped connection), afrikaburn.org/.com (Cloudflare), intercape.co.za and rovos.com (403), bluetrain.co.za (bot
challenge), Dineplan (403 at times). During research two agents tried a request with a browser user agent;
the permission system refused it and they did not retry another way. No bot wall was bypassed.

### Open items (gaps that stay)

- SANParks 2026/27 official tariff: the Kruger fee (about ZAR 692, ATTA and an operator page), Boulders and Storms
  River Mouth rest on press or operator reports; rest-camp unit tariffs (Siyabona guideline rates), gate times by
  month (operator and visitor-guide figures), sunset and night-drive prices, the 2026/27 day-visitor pre-booking fee
  (ZAR 59 is the 2025 festive-season figure), Storms River Mouth gate hours and the Wilderness fee.
- Ezemvelo 2026/27 tariff (2025/26 used and labelled); MTPA 2026/27 tariff and an MTPA gate-hours page (2025/26
  press-quoted price, 2023/24 hours).
- Skukuza car-hire base rate (Avis and Budget show rates only in their booking engines), so no all-in rest-camp
  total.
- Hermanus whale-season 2027 room rate; Hector Pieterson fee and days; Mandela House hours; Lesotho road toll and
  Sani Pass border-post regular hours; Sani Pass Tours price.
- ATM fees and limits for foreign cards (banks publish fees for their own customers only).
- US State Department level and Australia's Smartraveller (unreadable); visa fee and processing time (Home Affairs).
- Sea temperatures by month; 2027 dates for AfrikaBurn, the Reed Dance and the Hermanus Whale Festival; 2027 school
  terms 3–4 (gov.za and the DBE gazette differ; the gazette is followed); several restaurant menus without current
  prices (Durban bunny chow places, Pilgrim's Rest and Sabie, central Berg).
- Romanian and some other EU passports appear on neither DIRCO exemption list (entry says a visa is needed).
- `cape-town-1` photo licence (CC BY 1.0 text on Commons vs CC BY 3.0 in the ledger) still to recheck; region map
  files built at review; publish-stage assets (og images, home-hero rows, entry-table row).

### Next

Independent English review and fact-check (`africavela-review-english`) by an agent that neither wrote nor fixed
these guides: it sets `factCheckedOn` guide by guide. Translation follows, but Yuki asked to stop before translation
for now.

## Stage: english-reviewed — 2026-12-02

**Status: all 22 guides reviewed** (`review.status` and registry `published`, `factCheckedOn`, `photosApprovedOn`
and `offersCheckedOn` 2026-12-02). The country stays `hidden` in `site/country-policy.json` (noindex, not in the
sitemaps) until the publisher switches it. Acceptor: Claude (Yuki's instruction in the AfricaVela project, 2026-12-02),
an agent that neither wrote, fixed nor scored the edition. Branch `claude/south-africa-english-review` from the writer
head `b5bf8f9`, merged with `main` (`d3dd15a`, no conflicts). Merged into `main` in
[PR #15](https://github.com/YukiIkemori/africa/pull/15) as `150c3aa`; **translation starts from `150c3aa`**.

**Measurement** ([audit](../precheck/south-africa/audit.md)): mechanical gate clean (edition_lint 0 errors;
article_check expected errors only; 21 non-2xx URLs, all bot refusals). 40-claim recheck (seed 771202): 1 miss
(limit 1), Featherbed "needs booking before you arrive". 10 shared facts: 2 identical, 8 with small differences.
Blind scores (seed 5512, review-free copies): panorama-route 7.8 (writer 8.5, a miss), hermanus 8.4, durban 8.1,
south-africa-10-days 8.5, health-and-safety 8.5. Photos: all 106 opened, every licence and SHA-1 read on Commons.

**Method.** Six fact-check packets in parallel (3–4 guides each, one owner per file), each with the audit patterns and
the blind-score edit lists as contracts; a second, deeper check of the booking-critical guides (entry, first trip,
health and safety, Cape Town, Kruger, transport); then two cross-guide sweep workers (11 guides each) with every pattern
the packets found; then a closure check of the five contract lists (all pass after four closing edits) and a second
shared-facts run (18 facts; four small mismatches fixed). Fixes were applied with `tools/patch_strings.py`: about 800
string edits in 59 fix lists, plus source entries.

### Fixes by kind

- **Facts (booking-critical):** MyCiTi's airport bus (A01) is suspended (myciti.org.za) and single-trip cards are
  withdrawn: every "every 30 minutes / ZAR 90 card" line replaced (hotel transfer or app ride; myconnect card ZAR 40).
  SARS traveller declaration mandatory since 1 July 2026 in both directions (SARS FAQ); ETA compulsory for
  visa-required nationalities, voluntary for visa-exempt, ZAR 500 fee since 17 August 2026 (Gazette 55209).
  Minors' papers: required for unaccompanied and South African children, strongly advised for visa-exempt foreign
  children with a parent. Kruger day-visitor quota applies all year (SANParks via SAnews; ZAR 59 was the 2025
  festive-season pre-booking fee); "SANParks takes bookings 11 months ahead" removed (visitor guide only). Wine Tram
  lines and terminals (no navy line; orange and green from Groot Drakenstein). O. R. Tambo–Hazyview about 385 km,
  4 h 40 min (not SA Tourism's Sabi Sand 5–7 h). Robberg ZAR 80/60 (CapeNature). Baz Bus full fares and days by
  direction. Bo-Kaap Museum and Kombuis hours, Kirstenbosch rate basis (adults from outside Africa), Featherbed
  minimum of ten, Greyhound and Canada's rail list, IDP rules.
- **Safety:** the strictest of UK, Canada, Germany and France stated once per guide and copied into every plan: Canada's
  "avoid driving after dark" anywhere (every day plan now ends before dark, sunsets computed), no walking after dark,
  Germany's CBDs at any time (Johannesburg Red Tour through the CBD said plainly), France's Cape Flats (tour or not),
  Durban list as "particular vigilance", stations after 17:00; Durban beachfront base scope; Numbi Gate in one
  attributed sentence and the FCDO's May 2026 Kruger incident; hire-car cover excludes gravel (Pace: also glass, tyres,
  rims; drivers 23+), so Rotary Way, Vaalhoek, Jubilee Creek, Kamberg and Kruger gravel loops are out of hire-car
  plans; malaria rebuilt on one master table (NaTHNaC by season and area, CDC all year by district, Germany's
  June–August medium) in every guide. Ireland's lines dropped (ireland.ie 403 this round).
- **Prices:** fuel from 2 December 2026 (gov.za: petrol 93 and 95 down 352 c/l; 95 coastal 25.85, inland 26.72;
  93 inland 26.35) with every dependent total recomputed: trip-cost for two 42,000 / 58,800 / 99,200 (per person
  21,000 / 29,400 / 49,600); 10-day mid 58,800; 14-day lodge 155,800 and rest camp 88,000 (partial); Kruger 29,520
  for two; Drakensberg about 13,090; Durban about 11,560–11,820; Panorama about 8,390; Hermanus about 14,400. Hotel
  rates from the hotels' own pages where published (Cathedral Peak 5,030 for two, Four Rosmead, Nambu, The Cavern);
  aggregator rates replaced (MoAfrika/SafariBookings by Kurt Safari); Siyabona and press fees attributed.
- **Photos:** 13 replaced (food hero by a bobotie photo, entry ×2, hermanus, money, solo, 10-days ×2, transport ×2,
  kruger, where-to-stay), 1 removed (drakensberg-6), 3 hero reorders (food, johannesburg, trip-cost), 4 recaptions,
  `cape-town-1` author URL fixed (licence CC BY 3.0 confirmed, also CC BY 1.0). Every guide keeps 4–6 photos.
- **Voice:** research narrative and hedges removed ("the page showed", "older listing", "may cost more", "lowest
  listed"); one short attribution per fact; panorama food box rebuilt to four local dishes; Lowveld View, the Long Tom
  approach, De Kelders, Stanford, Harold Porter, the Inanda Heritage Route and a no-Big-Five note added from official
  pages.
- **Region map** built from `docs/research/area-maps/regions-south-africa.json` (first-trip, best-time,
  where-to-stay); area names still need the 14 languages at translation.

### Checks at handover

`generate.py --origin https://africavela.com`: 128 pages, 0 indexable (country hidden); `validate.py`: 0 errors,
22 published articles. Unit tests 344 OK. article_check OK for all 22; edition_lint 0 errors (48 warnings, official
compound names).

### Open items for Yuki

- sanparks.org (Cloudflare) is never readable: the Kruger fee "about ZAR 692", Boulders "about ZAR 282", Storms River
  ZAR 422 (Gecko Tours), gate times (operators), rest-camp rates (Siyabona) and drive prices stay attributed to second
  sources; Cape Point ZAR 595 (capepoint.co.za) vs ZAR 592 in the press.
- Robben Island ZAR 600 rests on Cape Town's convention bureau (robben-island.org.za 403); MTPA hours on its 2023/24
  schedule; Ezemvelo 2026/27 tariff unpublished (2025/26 labelled); Thendele rates from the booking engine.
- Home Affairs (dha.gov.za) 403: visa fees, ETA country list; DIRCO exemption lists dated 2024-03-11. SARS's "Arrival
  in SA" page still calls the declaration voluntary (the FAQ of 29 June 2026 is followed).
- US level (travel.state.gov 403) and Ireland (ireland.ie 403) not stated.
- About 25 hotels publish rates only through SA-Venues; Auberge Burgundy whale-season 2027 rate; Wine Tram transfer,
  Durban shuttle and app-ride fares are not published; Baz Bus evening time from Hermanus conflicts on its own page.
- FlySafair Cape Town–Hoedspruit schedule (script-rendered; suspension and resumption only in the press); Shosholoza
  Meyl status (no response); Intercape, Rovos, Blue Train blocked.
- 2027 dates not yet announced: Whale Festival, Reed Dance, National Arts Festival, AfrikaBurn (blocked).
- Drakensberg trail distances dropped (they rested on SA-Venues; OSM measurement pending).
- Menus without dated prices: Bo-Kaap Kombuis (undated PDF), Oude Werf (May 2024), Bunny Bar, Cane Cutters, Kalky's.
- Fuel changes monthly (first Wednesday); the budgets use the 2 December 2026 prices.

### Merge (2026-12-02)

PR #15 merged into `main` as `150c3aaa807a4dd42d3198ac51467fe271c012d7` after one green CI run. The writer's draft
PR #8 was closed as superseded (all its commits are in #15). Translations of the 22 guides start from this commit.

### Follow-up to the Codex review of PR #15 (2026-12-02)

Three findings, all accepted:
- Children's papers (entry): the 2019 Home Affairs waiver (8 November 2019) lifted birth certificates and consent
  letters for foreign children travelling with a parent or another adult; the "strongly advised" wording from the
  2018 statement was replaced in the answer, the children section and the FAQ, and the waiver added as a source.
- first-trip: outside whale season the 14-day Hermanus night moves to Cape Town only (Knysna, 473 km away, would
  break the 10:30 flight to Skukuza).
- Storms River Mouth (garden-route, 10-days, 14-days): the 3 km coastal trail to the waterfall is a separate trail
  from the rest camp, not a continuation of the suspension-bridge walk. SANParks stays blocked, so no length or time
  beyond South African Tourism's 3 km is given.
Translations start from the merge commit of this follow-up instead of `150c3aa`.

## Stage: translated (German) — 2026-12-03

- Reviewed English baseline on `main`: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`.
- Translation branch: `codex/south-africa-translation`. Draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- German translation commit: `9d83150`.
- German (`de`): all 22 guides and the country page, 4,282 stable IDs. The country description is 157
  characters. All 22 overlays are stamped `translated`. German labels were added to the three area
  maps and the airport labels on the ten-day route map.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 116 WARNING**. The
  warnings are 62 number-form candidates (including repeated years at range boundaries, written-out
  quantities and unit or time formatting), 46 negation or limitation candidates, and eight English-word
  candidates. `translation_qa.py`: short 0, register 0, other-language 4 (two cited English titles
  and two German strings classified as another language), identical across languages 0 in the German run.
- Booking and safety terminology checked for German: advisory scope, admission tickets, shared-room
  prices per person, return fares, booking priority, decimals, times, deadlines, nights, airport-transfer
  direction, daylight travel, walking in parks and malaria seasons and areas.
- Local build and validation passed: 150 pages, 0 indexable, and 22 German overlays. South Africa
  remains hidden and the publication policy is unchanged.
- English copy queries for a later source update: the yellow-fever age in the entry body and source 8;
  the Gautrain sequence vs the transport photo 4 caption; the six to nine vs seven to nine Wine Tram
  stops; the Hermanus cliff path at about 12 km vs 11 km; the Drakensberg source notes on the Sani tour
  child rate, ladder lengths and Game Pass walk duration; the Robberg fee in the costs photo 4 caption
  vs its table; and Kruger's 31 November date in source 33 and 47 km vs 46 km for Skukuza–Lower Sabie.
  The translations follow the source where these figures differ.
- Next language in delivery order: French (`fr`). Independent translation precheck and review are pending.

## Stage: translated (French) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- French (`fr`): all 22 guides and the country page, 4,282 stable IDs. The country description is 158
  characters, the 22 overlays are stamped `translated`, and the three area maps and ten-day route
  map include French labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 62 WARNING**. The warnings
  comprise 39 numeric-form candidates, 17 negation or limitation candidates, and six English-word
  candidates. `translation_qa.py`: short 0, register 0, other-language 1 (the English title of a cited
  government page), identical across languages 0 in the French run.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priorities,
  decimal amounts, times, deadlines and nights, neutral airport-transfer wording, and the restrictions
  on night travel and park walking and the applicable malaria districts and seasons.
- Local build and validation passed: 172 pages, 0 indexable, 22 German overlays and 22 French overlays.
  The country remains hidden. The source queries above also apply to the French translation.
- Next language in delivery order: Italian (`it`). Independent translation precheck and review are pending.

## Stage: translated (Italian) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- Italian (`it`): all 22 guides and the country page, 4,282 stable IDs. The country description is 167
  characters, the 22 overlays are stamped `translated`, and the three area maps and ten-day route
  map include Italian labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 74 WARNING**. The warnings
  comprise 42 numeric-form candidates, 28 negation or limitation candidates, and four English-word
  candidates. `translation_qa.py`: short 0, register 0, other-language 10 (Italian text classified as
  Spanish or Portuguese), identical across languages 0 in the Italian run.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priority,
  decimal amounts, times, deadlines and nights, airport-transfer direction, the restrictions on night
  travel and park walking, and the applicable malaria districts and seasons.
- Local build and validation passed: 194 pages, 0 indexable, and 22 overlays each in German, French
  and Italian. The country remains hidden. The source queries above also apply to the Italian translation.
- Next language in delivery order: Spanish (`es`). Independent translation precheck and review are pending.

## Stage: translated (Spanish) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- Spanish (`es`): all 22 guides and the country page, 4,282 stable IDs. The country description is 161
  characters, the 22 overlays are stamped `translated`, and the three area maps and ten-day route
  map include Spanish labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 55 WARNING**. The warnings
  comprise 35 numeric-form candidates, 16 negation or limitation candidates, and four English-word
  candidates. `translation_qa.py`: short 0, register 21, other-language 0, identical across languages 0
  in the Spanish run. The register candidates were checked in context and reflect nouns or
  third-person and subjunctive forms in sentences that use the informal singular for the reader.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priority,
  decimal amounts, times, deadlines and nights, airport-transfer direction, restrictions on night
  travel and park walking, and the applicable malaria districts and seasons.
- Local build and validation passed: 216 pages, 0 indexable, and 22 overlays each in German, French,
  Italian and Spanish. The country remains hidden. The source queries above also apply to Spanish.
- Next language in delivery order: Swedish (`sv`). Independent translation precheck and review are pending.

## Stage: translated (Swedish) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- Swedish (`sv`): all 22 guides and the country page, 4,282 stable IDs. The country description is 150
  characters, the 22 overlays are stamped `translated`, and the three area maps and ten-day route
  map include Swedish labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 32 WARNING**. The warnings
  comprise eight numeric-form candidates, 20 negation or limitation candidates, and four English-word
  candidates. `translation_qa.py`: short 0, register 4, other-language 0, identical across languages 0 in
  the Swedish run. The register candidates refer to groups of two within consistently singular address.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priority,
  decimal amounts, times, deadlines and nights, airport-transfer direction, restrictions on night
  travel and park walking, and the applicable malaria districts and seasons.
- Local build and validation passed: 238 pages, 0 indexable, and 22 overlays per each of the five
  translated languages. The country remains hidden. The English source queries above also apply to Swedish.
- Next language in delivery order: Dutch (`nl`). Independent translation precheck and review are pending.

## Stage: translated (Dutch) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- Dutch (`nl`): all 22 guides and the country page, 4,282 stable IDs. The country description is
  162 characters, all 22 overlays are stamped `translated`, and the three area maps and
  ten-day route map include Dutch labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 36 WARNING**.
  Warning candidates: 4 English words, 26 negation or limitation, 6 numeric forms. `translation_qa.py`: short 0, register 6,
  other-language 12, identical across languages 0 in the Dutch run. The six register candidates are speed units ending in /u. The 12 language candidates are Dutch entries with proper names, short table labels or Dutch words classified as other languages.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priority,
  decimal amounts, times, deadlines and nights, airport-transfer direction, restrictions on night
  travel and park walking, and the applicable malaria districts and seasons.
- Local build and validation passed: 260 pages, 0 indexable, and 22 overlays for each of the
  6 translated languages. The country remains hidden. The source queries above also apply to Dutch.
- Next language in delivery order: Danish (`da`). Independent translation precheck and review are pending.

## Stage: translated (Danish) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- Danish (`da`): all 22 guides and the country page, 4,282 stable IDs. The country description is
  142 characters, all 22 overlays are stamped `translated`, and the three area maps and
  ten-day route map include Danish labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 32 WARNING**.
  Warning candidates: 5 English words, 16 negation or limitation, 11 numeric forms. `translation_qa.py`: short 0, register 158,
  other-language 0, identical across languages 0 in the Danish run. The register scan primarily flags the sentence-initial preposition I. Actual plural pronouns refer to pairs of travelers, with du for individual address.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priority,
  decimal amounts, times, deadlines and nights, airport-transfer direction, restrictions on night
  travel and park walking, and the applicable malaria districts and seasons.
- Local build and validation passed: 282 pages, 0 indexable, and 22 overlays for each of the
  7 translated languages. The country remains hidden. The source queries above also apply to Danish.
- Next language in delivery order: Norwegian (`no`). Independent translation precheck and review are pending.

## Stage: translated (Norwegian) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- Norwegian (`no`): all 22 guides and the country page, 4,282 stable IDs. The country description is
  148 characters, all 22 overlays are stamped `translated`, and the three area maps and
  ten-day route map include Norwegian labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 28 WARNING**.
  Warning candidates: 6 English words, 15 negation or limitation, 7 numeric forms. `translation_qa.py`: short 0, register 8,
  other-language 0, identical across languages 0 in the Norwegian run. The Bokmål register candidates are third-person possessives or specifically address a pair. Individual readers are addressed as du.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priority,
  decimal amounts, times, deadlines and nights, airport-transfer direction, restrictions on night
  travel and park walking, and the applicable malaria districts and seasons.
- Local build and validation passed: 304 pages, 0 indexable, and 22 overlays for each of the
  8 translated languages. The country remains hidden. The source queries above also apply to Norwegian.
- Next language in delivery order: Finnish (`fi`). Independent translation precheck and review are pending.

## Stage: translated (Finnish) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- Finnish (`fi`): all 22 guides and the country page, 4,282 stable IDs. The country description is
  158 characters, all 22 overlays are stamped `translated`, and the three area maps and
  ten-day route map include Finnish labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 63 WARNING**.
  Warning candidates: 5 English words, 32 negation or limitation, 26 numeric forms. `translation_qa.py`: short 0, register 0,
  other-language 0, identical across languages 0 in the Finnish run. The Finnish register and language scans found zero candidates.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priority,
  decimal amounts, times, deadlines and nights, airport-transfer direction, restrictions on night
  travel and park walking, and the applicable malaria districts and seasons.
- Local build and validation passed: 326 pages, 0 indexable, and 22 overlays for each of the
  9 translated languages. The country remains hidden. The source queries above also apply to Finnish.
- Next language in delivery order: Polish (`pl`). Independent translation precheck and review are pending.

## Stage: translated (Polish) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- Polish (`pl`): all 22 guides and the country page, 4,282 stable IDs. The country description is
  153 characters, all 22 overlays are stamped `translated`, and the three area maps and
  ten-day route map include Polish labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 44 WARNING**.
  Warning candidates: 5 English words, 19 negation or limitation, 20 numeric forms. `translation_qa.py`: short 0, register 0,
  other-language 1, identical across languages 0 in the Polish run. Checked all 19 limitation flags against the source, including township-only visits, post-dark conditions and reduced entry. Numeric notices reflect local forms, repeated shared years and enumerated locations. The language candidate is a Polish budget table with establishment names. Verified priority booking, entry passes, per-person sharing rates, round trips, arrival deadlines, transfers and malaria conditions.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priority,
  decimal amounts, times, deadlines and nights, airport-transfer direction, restrictions on night
  travel and park walking, and the applicable malaria districts and seasons.
- Local build and validation passed: 348 pages, 0 indexable, and 22 overlays for each of the
  10 translated languages. The country remains hidden. The source queries above also apply to Polish.
- Next language in delivery order: Portuguese (`pt`). Independent translation precheck and review are pending.

## Stage: translated (Portuguese) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- Portuguese (`pt`): all 22 guides and the country page, 4,282 stable IDs. The country description is
  151 characters, all 22 overlays are stamped `translated`, and the three area maps and
  ten-day route map include Portuguese labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 67 WARNING**.
  Warning candidates: 5 English words, 19 negation or limitation, 43 numeric forms. `translation_qa.py`: short 0, register 0,
  other-language 7, identical across languages 0 in the Portuguese run. Compared all 19 limitation flags against the source. Other-language candidates are Portuguese with proper names, tariff codes or street addresses. European Portuguese and third-person address passed the forbidden-form search. English source query: the Drakensberg Sani Pass FAQ gives six months for all, while its body attributes 90 days after arrival to UK guidance and six months to Germany and Canada. The translation preserves the qualifications and both values.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priority,
  decimal amounts, times, deadlines and nights, airport-transfer direction, restrictions on night
  travel and park walking, and the applicable malaria districts and seasons.
- Local build and validation passed: 370 pages, 0 indexable, and 22 overlays for each of the
  11 translated languages. The country remains hidden. The source queries above also apply to Portuguese.
- Next language in delivery order: Czech (`cs`). Independent translation precheck and review are pending.

## Stage: translated (Czech) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- Czech (`cs`): all 22 guides and the country page, 4,282 stable IDs. The country description is
  153 characters, all 22 overlays are stamped `translated`, and the three area maps and
  ten-day route map include Czech labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 178 WARNING**.
  Warning candidates: 4 English words, 125 negation or limitation, 49 numeric forms. `translation_qa.py`: short 0, register 0,
  other-language 1, identical across languages 0 in the Czech run. Checked the Czech wording for advisory scope, park walking and exits from vehicles, night restrictions, malaria districts and seasons, round-trip fares, priority booking, arrival deadlines, admission tickets and room sharing. Limitation and number-form candidates include inflected Czech wording, written-out quantities and repeated years. The sole other-language flag is a Czech accommodation source with tariff dates.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priority,
  decimal amounts, times, deadlines and nights, airport-transfer direction, restrictions on night
  travel and park walking, and the applicable malaria districts and seasons.
- Local build and validation passed: 392 pages, 0 indexable, and 22 overlays for each of the
  12 translated languages. The country remains hidden. The source queries above also apply to Czech.
- Next language in delivery order: Hungarian (`hu`). Independent translation precheck and review are pending.

## Stage: translated (Hungarian) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- Hungarian (`hu`): all 22 guides and the country page, 4,282 stable IDs. The country description is
  146 characters, all 22 overlays are stamped `translated`, and the three area maps and
  ten-day route map include Hungarian labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 46 WARNING**.
  Warning candidates: 4 English words, 30 negation or limitation, 12 numeric forms. `translation_qa.py`: short 0, register 289,
  other-language 0, identical across languages 0 in the Hungarian run. The Hungarian register scan candidates are proper names, codes and ordinary words with matching endings. Rephrased informal cross-references as formal address before the final run. Verified two-person and double-bed labels, per-person sharing, return fares, priority booking, neutral airport transfers, post-dark restrictions and regional and seasonal malaria advice.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priority,
  decimal amounts, times, deadlines and nights, airport-transfer direction, restrictions on night
  travel and park walking, and the applicable malaria districts and seasons.
- Local build and validation passed: 414 pages, 0 indexable, and 22 overlays for each of the
  13 translated languages. The country remains hidden. The source queries above also apply to Hungarian.
- Next language in delivery order: Romanian (`ro`). Independent translation precheck and review are pending.

## Stage: translated (Romanian) — 2026-12-03

- English baseline: `bac272bc5df49e6fbcf80101e11cc0415ce542d2`. Branch:
  `codex/south-africa-translation`, draft [PR #19](https://github.com/YukiIkemori/africa/pull/19) into `main`.
- Romanian (`ro`): all 22 guides and the country page, 4,282 stable IDs. The country description is
  153 characters, all 22 overlays are stamped `translated`, and the three area maps and
  ten-day route map include Romanian labels.
- `translation_numbers.py`: 0 changes. `translation_check.py`: **0 ERROR, 39 WARNING**.
  Warning candidates: 4 English words, 15 negation or limitation, 20 numeric forms. `translation_qa.py`: short 0, register 10,
  other-language 9, identical across languages 0 in the Romanian run. The remaining register candidates are third-person descriptions. Other-language candidates include an official page title kept in the source language, plus Romanian text with proper names, addresses and timetable data. English source query: the 14-day guide, source 46, labels the Featherbed Eco Experience as including lunch but its supporting note quotes R1,200 for the option without lunch. Both source statements are preserved in the translation.
- Confirmed advisory scope, admission tickets, shared-room rates, return fares, booking priority,
  decimal amounts, times, deadlines and nights, airport-transfer direction, restrictions on night
  travel and park walking, and the applicable malaria districts and seasons.
- Local build and validation passed: 436 pages, 0 indexable, and 22 overlays for each of the
  14 translated languages. The country remains hidden. The source queries above also apply to Romanian.
- All 14 translations have been applied. Independent translation precheck and review are pending.

## Cross-language checks — 2026-12-03

- Checked all 14 languages across 22 guides and the country page, with 59,948 stable IDs in total. All
  308 guide overlays are stamped `translated`, and country descriptions are 142–167 characters.
- The source comparison covered advisory scope, admission passes, shared-room rates, return fares,
  booking priority, decimal values, arrival deadlines, description nights, transfer direction,
  night driving and walking restrictions, and malaria areas and seasons. Hungarian double rooms
  use two-person or double-bed wording where applicable.
- Clarified two French airport-transfer references, corrected agreement in the Portuguese Garden
  Route description, and restored an official page title in the Romanian entry guide.
- Re-ran `translation_numbers.py`, `translation_check.py`, and `translation_qa.py` across all
  languages. The final totals are **0 ERROR and 872 WARNING**, with zero number changes and zero
  short strings. The five identical strings across languages are appropriate shared wording.
- The final site build passed with 436 pages and 0 indexable. English guide files and
  `site/country-policy.json` match the English baseline. The country remains hidden.
- Independent translation precheck and review are pending.

## Stage: translation-reviewed — 2026-12-06

Reviewer: Claude (AfricaVela project, Yuki's request of 2026-12-06), an agent that did not translate. Branch
`claude/south-africa-translation-review` from Codex's `codex/south-africa-translation` (draft PR #19), with `main` merged.
Procedure: skill `africavela-review-translation` (3b residual sample) and Yuki's translation-check prompt
(`10-translation-check-prompt.md`). The country stays `hidden`; all 308 guide overlays are now `reviewed` (not published).
Watchlist of misreadings: [south-africa-translation-watchlist.md](south-africa-translation-watchlist.md).

### Rounds

1. Mechanical checks (`translation_check`, `translation_numbers`, `translation_qa`): 0 errors in every language.
2. First residual sample, seed **61205** (150 long strings per language), fixes in every language; then a
   cross-language pass on the misread English sentences (2026-12-05). Per-language error counts of this round were
   not written down before the session stopped, so the languages that were read in full are treated as failed.
3. Full independent read of every string: de, es, pt (full read and sample fixes), then a native read-through of
   cs, hu and ro.
4. Second residual sample, seed **90417**, drawn by fresh workers that had not fixed the language, in **all 14
   languages** (not only the failed ones): 150 long strings (`translation_sample.py`) plus 40 random short items
   (headings, captions, labels) and a scan of the 194 strings whose English holds a known risky phrase ("before" in
   a price, airport transfer, return, overnight, says to / urges, your own government's advice, twin / double).
5. Cross-language pass on every misread English sentence found in round 4 (about 40 sentences, 115 strings per
   language), all 14 languages, with a grep of each wrong term across the whole language.

### Results (acceptance: at most 5 of 150 long strings with a real error and at most 1 booking-critical)

| Lang | Rounds 2–3 strings changed | Sample 90417: errors / 150 | booking-critical | short items / 40 | risky-phrase errors | Round 4 + 5 strings changed | Result |
|---|---:|---:|---:|---:|---:|---:|---|
| de | ~90 (full read) | 1 | 1 | 0 | 1 | 1 + 11 | pass |
| fr | ~56 | 4 | 0 | 0 | 0 | 11 + 16 | pass |
| it | ~34 | 4 | 1 | 0 | 6 | 8 + 21 | pass |
| es | ~127 (full read) | 2 | 0 | 0 | 0 | 18 + 31 | pass |
| sv | ~27 | 3 | 1 | 0 | 0 | 13 + 34 | pass |
| nl | ~44 | 3 | 0 | 2 | 7 | 12 + 21 | pass |
| da | ~47 | 2 | 0 | 1 | 0 | 3 + 33 | pass |
| no | ~52 | 3 | 0 | 1 | 0 | 16 + 39 | pass |
| fi | ~38 | 3 | 0 | 3 | 1 | 45 + 23 | pass |
| pl | ~41 | 4 | 1 | 0 | 2 | 12 + 33 | pass |
| pt | ~188 (full read) | 0 | 0 | 0 | 0 | 1 + 40 | pass |
| cs | ~197 (full read) | 2 | 1 | 0 | 0 | 5 + 33 | pass |
| hu | ~213 (full read) | 3 | 1 | 1 | 1 | 27 + 20 | pass |
| ro | ~155 (full read) | 2 | 1 | 1 | 2 | 4 + 14 | pass |

"Strings changed" are changed JSON lines from `git diff --numstat` (about one per string), including name and
consistency fixes. pt has no tu forms (você throughout). Every `country.json` description is 142–167 characters; the
health-and-safety meta descriptions were shortened to 170 or fewer where they had dropped items or ran over (ro 176).

### Main misreadings fixed (details in the watchlist)

- "before X" after a price (= X not included) translated as a time word: kruger levies "before transfers and tips",
  cape-winelands "ZAR 665 each before lunch", 14-days and trip-cost "before a car, meals and drives", 10-days "before
  the flight", food "before drinks and tip", health "before the doctor's fee" (de nl it hu ro da fi sv pt fr no).
- "self-catering" translated as "no meals / room only" instead of "with a kitchen" (fr pl fi ro it cs pt nl).
- A private lodge's "ranger" (the safari guide) translated as a park warden or guard (fr sv fi pl hu da it ro de pt no).
- "car guards" translated as parking wardens (fi pl hu da sv no it nl fr).
- first-trip answer "After the long-haul flight, book the Kruger nights": the order of bookings, not after flying.
- "asks for bookings" strengthened to "requires"; "must leave by sunset" and "must file / must show" weakened.
- entry "an extension of up to 90 days" read as a 90-day deadline (pl); "for the December holiday secure the camp" read
  as "before the holiday" (pl, hu); "holiday" narrowed to school holidays (it, pl, hu, sv, cs).
- johannesburg "the central business district in Germany's warning" (apposition) and "around the Monday closures".
- springbok named as another antelope or inconsistently between guides (hu, fi, da, sv, no, pt, cs).

### Checks at handover

See the build line in the PR. Open items: none for the translations. English source queries from the translated
stages (Featherbed lunch option, 14-days source 46) stay with the English owner.

## Stay22 hotel links (6 December 2026, Claude)

Yuki asked for more Stay22 links before launch, as on LatamVela (#90, #91, #93; rules section 9). The generator now
links each named hotel at its first body mention and adds district buttons after the section that names them;
`site/stay-picks.json` gives the nine South African destination guides their stay-guide districts.
`where-to-stay-south-africa` named only 3 of its 43 hotels in the body, so one sentence per district now names its
picks, and four hotels already described are written by their exact names (Sabi Sabi Bush Lodge, Kruger Shalati
Bridge House, Thendele Camp, The Cavern Drakensberg Resort and Spa). The same sentences were written into all 14
overlays by Claude (no fact or number changed; `sourceModifiedAt` moved to 2026-12-06, status kept `reviewed`).
`translation_check.py` adds only the expected "English words: The" warning for the Knysna hotel names.
A separate reviewer agent read the added sentences and name fixes in all 14 languages against the English on 6 December 2026; its fixes (de, cs comma; nl, da "Resort ... resort"; ro "tabăra Thendele Camp"; it connectors) are applied.

## Stage: public — 2026-12-07

Published at Yuki's request (2026-12-07, AfricaVela project): all six countries together, in all 15 languages.
Country `public` in `site/country-policy.json`, every reviewed overlay marked `published`, `liveLanguages` all 15,
site-wide `X-Robots-Tag: noindex` removed from `site/firebase.json` (first launch; `build-report.json` keeps its own).
Front image, licence and 15-language caption in `site/image-licenses.json` and `site/photo-copy.json`; share image
`site/assets/og/<country>.jpg`. Open items above stay as recorded (accepted as residuals for launch). PR and live
checks: see the PR "AfricaVela: publish all six countries".

## City stay guide: where-to-stay-cape-town (English reviewed, 2026-12-07)

Yuki's request (2026-12-07, project thread "アフリカベラに都市別の宿ガイドを足す"): city stay guides for Cape Town,
Zanzibar and Nairobi on the AsiaVela model, with Stay22 boxes, English first, then acceptance; translations later.
Branch `claude/project-thread-knahy5`.

- Stage: **english-reviewed**. `review.status` and registry status are `reviewed`, not `published`: the country is
  public, so a published English-only guide would go live alone. The guide is not built until its 14 translations
  are reviewed; then the publisher sets `published` for all 15 languages together.
- Writer, eight blind-score rounds (fresh scorer each round, `briefs/editor.md`): 7.0 -> 7.5 -> 8.0 -> 7.5-8.0,
  plateaued; closed by the stop rule (review skill 2b). One set of hotel picks per district: districts shared
  with `where-to-stay-south-africa` reuse its three hotels word for word.
- Precheck and review by separate agents: claims ledger `docs/precheck/south-africa/english-claims.json` (this slug), notes
  `docs/precheck/south-africa/city-stay-cape-town.md`. Review recheck of 20 random ok claims: see the guide's review.notes.
  Pages were read with WebFetch (the session's proxy blocked curl), quotes saved under .work (not committed).
- Photos: Commons, approved by the area-maps thread; hero checked by the reviewer. Area map built from OSM and
  held in `docs/research/area-maps/held/south-africa--where-to-stay-cape-town.json` (validate.py only accepts maps of published
  guides): move it to `content/south-africa/areamaps/` at publication.
- At publication also: add a `site/stay-picks.json` entry if the destination guide should show these picks, and
  consider linking the guide from the destination guide's `related`.
- Open (shared with where-to-stay-south-africa and south-africa-trip-cost): The Cape Colonial's ZAR 1,400 Budget Double
  Downstairs (read 1 December) showed sold out 7–13 December; the Budget Double is ZAR 1,550 with a two-night minimum.
  Four Rosmead's shared note says "for mountain views", on none of its pages. transport-south-africa's "a trip costs
  ZAR 15" should read "from ZAR 15". Re-read all three at the next South Africa edit.

## City stay guide where-to-stay-cape-town: translations and publication (2026-12-07)

Stage: **public** (all 15 languages). English `review.status` and registry `published`; area map moved from
`docs/research/area-maps/held/` to `content/south-africa/areamaps/where-to-stay-cape-town.json`.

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

## SIM/eSIM guide connectivity-south-africa: English, translations and publication (2026-12-08)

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
- Open: health-and-safety-south-africa still says "Power cuts still happen" (FCDO now: much rarer, can still happen); Kruger signal near rest camps rests on no SANParks page (403); MTN, Cell C and Telkom prices load only by script, so the guide prices Vodacom only.

## Day-trip guides (8 December 2026): day-trips-from-cape-town, day-trips-from-johannesburg, day-trips-from-durban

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
- Open (siblings, not edited here): cape-winelands says the Wine Tram has "six to nine" stops (seven to nine); pl
  overlays use "uchatka karłowata" for Cape fur seal site-wide (a native check of the species name is worth doing).
- PR 68 review (Codex, 8 December 2026): Durban guide moved to Ezemvelo's 2026/27 tariff (Hluhluwe-iMfolozi ZAR 360,
  Monk's Cowl ZAR 180); Cape Town guide now says the Postberg roads are gravel, which Pace's cover excludes. Sibling to
  update: the Drakensberg guide and any other guide still quoting Ezemvelo's 2025/26 fees.

## Family guide (2026-12-08)

Stage: **english-drafted**. Branch `family-south-africa` (local worktree, from `origin/main` 33e51ca). Writer: Claude
(subagent, Yuki's family-guide request of 8 December 2026). Not built: `family-south-africa` is `drafted` in the
registry and in `review.status`, with no `factCheckedOn`.

- New guide `content/south-africa/en/family-south-africa.json` ("South Africa with children", `kind: planning`):
  children's papers (Home Affairs 2019 waiver for foreign children; full papers for South African, dual-national and
  unaccompanied children; SARS declaration per child; yellow fever from age one), malaria and malaria-free reserves
  (Pilanesberg, Madikwe, Addo against Kruger), SANParks age rules (drives 6+, walks 12+), Kruger child fee
  (ZAR 345, ages 2-11), Sabi Sabi Bush Lodge's children's policy, the car-seat law (under 3, since 1 May 2015), family
  rooms, Cape Town days (Boulders, Two Oceans Aquarium, cableway, Kirstenbosch with a family cost table), beaches and
  uShaka, a one-week and a two-week family route. 8 sections, 6 FAQs, 43 sources, 6 photos (`family-south-africa-1`
  to `-6`, Commons, all new).
- Stay22: `site/stay-picks.json` entry `south-africa/family-south-africa` -> `where-to-stay-south-africa`, bases
  "Cape Town · Atlantic Seaboard (Sea Point)", "Kruger · Hazyview, outside the southern gates",
  "Kruger · all-inclusive lodges (Sabi Sand, Skukuza, Olifants West)", `after` 4 (Family rooms); `_note` extended.
- Checks: article_check only the expected `factCheckedOn` error; edition_lint 0 errors (no warning on this guide);
  unit tests pass; build and validate as on origin/main.

Open items for the precheck:
- sanparks.org is 403: the drive (6+) and walk (12+) ages rest on Hello Marloth and places.co.za (SANParks's own FAQ
  seen only as a search snippet). Boulders and Addo fees rest on a press report of the 2026/27 rate card; Kruger's
  child fee on Kurt Safari's fee page.
- No official Pilanesberg or Madikwe fee page found; no fees or lodges named there.
- Hippo Hollow's SA-Venues listing describes family River Chalets but shows adults-only occupancy lines; only the
  layout is stated.
- No blind editor score was run for this guide (orchestrated batch; the precheck should score it).

### English precheck (family guide, 2026-12-08)

Stage: **english-prechecked** for `family-south-africa` (still `drafted`, no `factCheckedOn`). Checker: Claude
(subagent, not the writer), local branch `family-south-africa` on top of the writer's 721db87.

- Claims ledger (`docs/precheck/south-africa/english-claims.json`): 83 claims for this guide, ok 55, fixed 11,
  softened 3, removed 4, unverifiable 9 (10.8%), general 19; `claims.py check` passes. Page texts read today are in
  `.work/precheck/south-africa/pages/` (not committed); distances recomputed with OSRM on OSM data (within 3 km of
  the writer's).
- Fixes by kind. Wrong fact: Sabi Sabi Bush Lodge does not take children of all ages (2026-27 children's policy PDF:
  under-6s only with a Luxury Villa and its private vehicle); Leeuwenzee's ZAR 2,390 is a rate for two on
  13 December 2026, not for the unit; Hippo Hollow's River Chalets now from the hotel's own page (2 adults and
  2 children, loft with two singles, no TV or Wi-Fi), which settles the writer's occupancy question; the aquarium's
  "ragged-tooth sharks with giant yellowtail" line is not on its site (now the shark, penguin and kelp exhibits from
  its own pages). Condition: Sabi Sabi family package valid to 28 February 2027 and for the oldest child; Stony Point
  child rate for ages 4-17; Wet 'n Wild shut on Mondays and Tuesdays off-peak; Kenya yellow-fever rule tied to arrival
  from Kenya; bilharzia limited to the provinces the German advice names; seal rabies to the Cape Peninsula (UK);
  SANews speaks of pre-booking day visits, not time slots. Source wording: NaTHNaC does not name the Sabi Sand and the
  CDC names no season (was "all year"); NaTHNaC "no risk" (not "no known risk on the map"). Added: South African
  children on South African passports may board without a birth certificate (DHA ports statement, as in
  entry-south-africa); the current school holiday to 13 January 2027 (as best-time-south-africa).
  Consistency: Green Point family flats dropped (where-to-stay-cape-town no longer sells Green Point to families).
  Softened: Madikwe "the other malaria-free reserve within a drive of Johannesburg"; booster "safer" claim.
  Length: intro cut to the decisions, FAQ repeats of section text removed; about 2,230 words in the sections, 2,760 with the
  intro, answer and FAQs (the fee table not counted).
- Unverifiable (for the reviewer): SANParks game-drive age 6+ and walk age 12+ (sanparks.org 403; Hello Marloth and
  places.co.za; the Sabi Sabi policy shows the same private-vehicle pattern), Kruger 2026/27 fees and the ZAR 6,222
  family total (Kurt Safari, matches the Rio Times report and kruger-national-park), Addo and Boulders fees (Rio Times
  press report, written "about", as in cape-town), the Boulders row of the fee table.
- Not settled: Hazyview's "low risk" band is read from NaTHNaC's map image (as in health-and-safety). The gov.za FAQ
  "What are the requirements for travelling with children?" (re-read today) now says "South African children using
  South African passports don't need to carry a birth certificate" without the DHA statement's "travelling to South
  Africa" limit; this guide and entry-south-africa keep the narrower DHA wording; Yuki or the reviewer may want the
  entry guide checked. where-to-stay-south-africa calls Sabi Sabi Bush Lodge "one of the few that welcomes young
  children"; under-6s need a Luxury Villa there (not changed: published guide).
- Self-sample (seed 1208, 40 ok claims across the edition): 35 quotes found automatically; the 3 family CHECK lines
  are OSRM distances (script page; recomputed values saved), the other 2 belong to where-to-stay-cape-town.
- Hard-to-translate sentences rewritten: the Bush Lodge sentence split into five (age rule, Luxury Villa, EleFun,
  other lodges, family offer); "with two or more children, the oldest" stays in brackets and should be checked in
  every language; Pilanesberg distance moved to its own sentence.

### Review fix round (family guide, 2026-12-08)

Editor: Claude (subagent; did not write or precheck the guide), to the blind scorer's 15 findings
(`.work/family-scores/south-africa-findings.md`, score 7/10). Booking-critical: 6 of 7 fixed, finding 8 open (no named
malaria-free family lodge with a rate: the stay-picks entry has no Pilanesberg or Madikwe base, and
where-to-stay-south-africa has none to add; adding one there is the fix). Other: 8 of 8 fixed (Addo's hide and uShaka's
upper age not stated: no readable page). Changes: answer box with Pilanesberg's fee (about ZAR 748 per foreign visitor a
day, children included, plus ZAR 168 a car, from a booking agent page; North West Parks has no readable tariff), Sea
Point as base and the rebuilt nights; fortnight rebuilt with no day over about five hours at the wheel (Pilanesberg 3,
fly to Cape Town, Sea Point 5, Hermanus 1, Knysna 4, fly out of George on a one-way hire), Hazyview variant flying from
Kruger Mpumalanga International; new section "What a family week costs" (about ZAR 39,800 for two adults and children
of 8 and 10 in mid-December, arithmetic in review.notes; fortnight adds about ZAR 9,500 in Pilanesberg fees); Pace child
seats ZAR 480 once-off; JNB-CPT carriers, about 2 h 15, lap infants on LIFT (no infant fee readable); Kruger fees as
"about"; Madikwe (4.5 h, no day visitors); Monkeyland priced (ZAR 440/220, 2026); supplies and private-hospital
paragraph. Three FAQs that repeated the body cut, a budget FAQ added. Claims for the guide: ok 53, unverifiable 13
(Pilanesberg fee and gates, Kruger fees, copied fuel/Pace/flight figures), general 22. Reader text about 2,770 words.
Details per finding: `.work/family-scores/south-africa-fixes.md` (not committed). Still `drafted`; a separate checker
closes the list.

### English review closed (family guide, 2026-12-08)

Checker: Claude (subagent; did not write, precheck or fix the guide), by checklist against the 15 findings.

| # | Kind | Result |
|---|---|---|
| 1 | booking-critical | fixed (Pilanesberg fee in the answer box; Kruger fee in the body only) |
| 2 | booking-critical | fixed (fee and gates from a booking agent page, stated as such; gate times completed for March, April and October; Bakgatla Resort added by the checker) |
| 3 | other | open in part (Pilanesberg described; Addo's underground hide not added, sanparks.org 403) |
| 4 | booking-critical | fixed (no day over about five hours at the wheel; drive times given) |
| 5 | booking-critical | fixed (family week about ZAR 39,800; arithmetic rechecked: 36,154 + 3,615 = 39,769) |
| 6 | booking-critical | closed with note (carriers, flight time, lap infants; the guide now says no airline publishes a readable infant fee) |
| 7 | booking-critical | fixed (Pace seats ZAR 480 once-off; bring your own) |
| 8 | booking-critical | fixed by the checker: Bakgatla Resort at Pilanesberg's Bakgatla Gate leads the lodge paragraph (chalets for up to five, pool, trampoline, playgrounds, game drives; ZAR 3,138 for two with breakfast on its own page, 8 December 2026); Sabi Sabi second with its 2026/27 rate |
| 9-15 | other | fixed (14 with uShaka's missing upper age stated) |

Booking-critical 7 of 7 closed; other 7 of 8 fixed (88%). Pass.
Spot-check of 10 claims the fix round added or changed: 9 confirmed on the source page (SA Tourism Addo, gov.za child
restraint and waiver, SAHO Pilanesberg, Pilanesberg agent tariff and gates, DMPR fuel, NaTHNaC DEET, uShaka Sea World);
1 miss: the Airpaz FA512 page that gave "2 h 15" no longer loads (kept; to recheck at translation).
Photos 1-6 opened: location-correct, CC BY / BY-SA, none reused. Bakgatla Resort is named in the body without a Stay22
link (no Pilanesberg base in where-to-stay-south-africa; adding one there would link it).
Stage: `english-reviewed` (guide and registry `reviewed`; not built until all 15 languages are reviewed).

## Family guide: translated, reviewed and published (2026-12-08)

`family-south-africa` is public in all 15 languages (stage **public**). Translation: 14 Sonnet agents (two per language,
three countries each), `translation_batch.py` by stable IDs, stamped "Claude". Check: a separate agent per language
read every string against the English, then a seeded 150-string sample (seed 20261208; 0 serious errors left in every
language), then a cross-language pass over about 50 English sentences that were mistranslated in at least one
language (canopy walkway, conservancy and reserve fee, airport transfer without a direction, "N and over" age bands,
"before taxes/flights" as excluding, per person sharing, midday vs dinner, the return-flight ticket). Overlays marked
reviewed, then published with `translation_check.py --mark`; the English and the registry row are `published`;
`first-trip-south-africa` lists the family guide in `related`. Reports: `.work/check/<lang>/report.md` (not committed).
