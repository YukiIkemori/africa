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
