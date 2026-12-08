# Tanzania edition log

## Stage

**translation-reviewed (2026-12-06).** All 21 guides reviewed in all 14 languages (`reviewed`, not `published`); the
country stays `hidden`. See "Stage: translation-reviewed" at the end of this log. The English stage below is history.

**english-reviewed (2026-12-05).** Independent acceptance (a Claude session that did not write, fix or score the
edition) on `claude/project-thread-4akoe9`, from the writer's head `ed1f0f3` (draft PR #10, superseded by the
acceptance PR; all its commits are included). All 21 guides `review.status: published` with fact, photo and offer
dates 2026-12-05 (approved by Yuki on the decision card, 5 December). The country stays `hidden`. Translations start
from the merged commit.

### Translations applied, independent precheck did not pass (2026-12-05)

- The branch `codex/tanzania-translation` starts at fetched `origin/main`
  `7c0be59fa4e8fa9315591c13b1e266b985d3b853` (merge of English acceptance PR #31).
- Draft PR [#33](https://github.com/YukiIkemori/africa/pull/33) targets `main`.
- The scope covers 21 guides and the country hub for each of de, fr, it, es, sv, nl, da, no, fi, pl, pt, cs,
  hu and ro. Stable-ID extraction yielded 4,006 records per language (22 files). The branch is for
  one draft pull request targeting `main`.
- Resume from this branch and the saved language-specific ID maps under
  `.work/translations/tanzania/`. Inspect the existing maps and overlays before extracting again.
  A language is complete after all 22 files are present and its structural check, local number
  check and QA are recorded below. Keep guide overlays at `translated`.
- The precheck is blocked at the residual-sample gate. German's second sample after the full
  repeat review found 14 erroneous rows, 11 booking-critical, against limits of 5 and 1.
  The fixes identified in the sample are recorded in this branch. The precheck procedure calls for
  stopping after this resample. Keep PR #33 in draft and treat this checkpoint as a translation
  work product that still requires quality review.
- Resume from the verification table below. In German, carry forward the failed second-sample
  patterns into the next independent review. In Spanish, Polish and Romanian, finish their
  second full checks before sampling again. In Czech, finish the first review, then sample. Meet
  the same first-review and sampling requirements for French, Italian, Swedish, Dutch, Danish,
  Norwegian Bokmål, Finnish, European Portuguese and Hungarian.
- The English `tanzania-trip-cost.json` has no `keywords` field. Because the translation check
  requires at least three keywords, supply three localized search phrases based on the guide
  through the overlay's existing `tanzania-trip-cost.json#keywords` array slot in the stable-ID
  application. The 4,006 source-record count excludes these overlay-only search phrases.

Local checkpoint (2026-12-05 16:02 UTC). The table covers 115 checked guide overlays in the translation workspace.
All 14 hubs have all 17 slots and descriptions of at most 170 characters. The repository's automated
article checks cover the indicated guide count. Full-language checks and independent precheck are pending.

| Language | Guides applied | ERROR | WARNING | QA short / register candidates / other-language |
|---|---:|---:|---:|---|
| de | 17/21 | 0 | 0 | 0/0/0 |
| fr | 16/21 | 0 | 8 | 0/0/0 |
| it | 15/21 | 0 | 96 | 0/0/0 |
| es | 17/21 | 0 | 97 | 0/35/0 |
| sv | 18/21 | 0 | 3 | 0/0/0 |
| nl | 17/21 | 0 | 0 | 0/0/0 |
| da | 15/21 | 0 | 3 | 0/72/0 |
| no, fi, pl, pt, cs, hu, ro | 0/21 each | — | — | Hub translated, guide checks pending |

- Warnings reviewed at this checkpoint include numeral detection of `IV` inside `IVA` and the
  localized forms of centuries, explicit years on both date-range endpoints, and the proper noun
  `The Z Hotel`. Danish semantic warnings cover exclusion of park entry from the balloon fare
  (`safari-tanzania.json#sections[0].paragraphs[1]`), admission to the national park alone
  (`tanzania-trip-cost.json#sections[3].paragraphs[4]`), and less tidal recession
  (`tanzania-trip-cost.json#sources[16].supports`). Each of those meanings is present.
  The Spanish and Danish register candidates were checked against the prescribed register. QA found
  zero cross-language duplicates in the available overlays.
- Source comparison sampled the seven guide languages for yellow fever age and transit, insurance
  by first entry point, malaria altitude and geographic scope, the published return fare used as
  a ceiling for a one-way fare, and the Kilimanjaro costs per person and for two.

#### Completed language deliveries

Initial checks are recorded below. Independent fixes are tracked separately.

The original stable IDs, complete guide sets and hub descriptions were checked against the English
baseline. All 14 languages are on the draft branch: 294 guides have status `translated`, plus 14
country hubs. The isolated build generated and validated 524 pages with no errors or warnings.
No Tanzania page was indexable. The tools test suite ran 344 tests with one skip and no failures.

| Language | Files | Source IDs | Hub description | ERROR | WARNING | QA short / register candidates / other-language / duplicates | Number candidates |
|---|---|---:|---:|---:|---:|---|---:|
| sv | 21 + hub | 4,006 | 144 | 0 | 38 | 0/0/0/0 | 0 |
| es | 21 + hub | 4,006 | 161 | 0 | 145 | 0/49/0/0 | 0 |
| nl | 21 + hub | 4,006 | 162 | 0 | 0 | 0/0/0/0 | 0 |
| fr | 21 + hub | 4,006 | 164 | 0 | 12 | 0/0/0/0 | 0 |
| de | 21 + hub | 4,006 | 169 | 0 | 1 | 0/0/0/0 | 0 |
| it | 21 + hub | 4,006 | 163 | 0 | 145 | 0/0/0/0 | 0 |
| da | 21 + hub | 4,006 | 142 | 0 | 6 | 0/113/0/0 | 0 |
| pt | 21 + hub | 4,006 | 168 | 0 | 147 | 0/0/4/0 | 0 |
| no | 21 + hub | 4,006 | 148 | 0 | 73 | 0/0/0/0 | 4 |
| fi | 21 + hub | 4,006 | 169 | 0 | 1 | 0/0/0/0 | 0 |
| ro | 21 + hub | 4,006 | 170 | 0 | 44 | 0/13/2/0 | 0 |
| pl | 21 + hub | 4,006 | 147 | 0 | 11 | 0/0/0/0 | 0 |
| cs | 21 + hub | 4,006 | 163 | 0 | 4 | 0/0/1/0 | 0 |
| hu | 21 + hub | 4,006 | 152 | 0 | 11 | 0/521/0/0 | 0 |

- **sv (2026-12-05).** 37 warnings reflect the existing year repeated on both date-range endpoints,
  and one is the hotel name `The Z Hotel`. The numbers scan found no pending fixes. The trip-cost
  overlay has the three localized search phrases described above.
- **es (2026-12-05).** Warnings are 136 IVA numeral matches, four XIX, two XX, two VIH and one match in the official name The Z Hotel. The 49 register candidates were checked against the tú form. Meanings were verified in context.
- **nl (2026-12-05).** Numbers and QA completed with zero errors, warnings or register candidates. The hub and all 21 guides were checked for the hard translation points.
- **fr (2026-12-05).** Warnings are five repeated years, four numeral matches in XIXe, two numeral matches in VIH, and one match in the official hotel name The Z Hotel.
- **de (2026-12-05).** The only warning is a check on the official name The Z Hotel in the lodging table. Numbers and QA scans found no pending changes.
- **it (2026-12-05).** Warnings are 133 standalone IVA numeral matches, three combined IVA and repeated year, three repeated year alone, four XIX, one match in the official name The Z Hotel, and one visa-table exclusion retained as salvo.
- **da (2026-12-05).** Six warnings cover three retained limitations (balloon fee exclusion, national-park-only admission, smaller tidal recession), two repeated 2027 years at date-range endpoints, and the official name The Z Hotel. The 113 register candidates are Danish prepositions or I alt, with du used for address.
- **pt (2026-12-05).** 147 warnings cover Roman numerals detected in IVA and VIH, the Roman form XIX, repeated years on localized date ranges, the official name The Z Hotel, and the festival venue still unannounced. Four language candidates are correctly written in European Portuguese (tariff tables in Kilimanjaro and transport, money sources[9].supports, and ten-day itinerary sources[32].supports).
- **no (2026-12-05).** Seventy warnings are repeated source years on localized date ranges, two are the Norwegian century expression 1800-tallet, and one is the official name The Z Hotel. The four number candidates are verified Flightlink version 1.1 identifiers, which retain the decimal point in transport sources[38].label, best-time sources[25].label, safari sources[13].label and Serengeti sources[46].label.
- **fi (2026-12-05).** The sole warning concerns the official property name The Z Hotel repeated in the accommodation table. The numbers and QA scans returned zero candidates.
- **ro (2026-12-05).** The 44 warnings cover 22 repeated years, 18 retained limitations or negations, two nineteenth-century Roman numerals, one parsed zero from localized clock formatting, and The Z Hotel. The 13 register candidates are third-person verbs or a noun. The two language candidates in Zanzibar beaches are Romanian descriptions of tides (hotelBases[0].note and sources[11].supports).
- **pl (2026-12-05).** Two Ngorongoro warnings are Polish 1990s decade formatting, two in the ten-day itinerary and seven in Stone Town are nineteenth-century and decade notation. The source years and decades are retained. Cross-language review clarified one-way versus return fares in transport and each-way airport fares in the festival answer.
- **cs (2026-12-05).** Four warnings cover the quoted English article title No Revolution Day parade in 2023, two Czech 1990s decade/century matches, and the official name The Z Hotel. The single other-language candidate is a Czech Flightlink source note in solo-female-travel-tanzania sources[20].supports.
- **hu (2026-12-05).** WARNING 11: 10 repeated years in paired calendar dates and The Z Hotel proper name. QA short, other-language and duplicate 0, register 521 machine suffix matches assessed with formal Ön/third-person instructions. Numbers 0. Confirmed no kétágyas for double room.

#### Final mechanical checkpoint

The draft contains 14 hubs (142–170 characters in their descriptions)
and 294 guides with all 4,006 English IDs per language. The language-by-language counts at
initial delivery are above. All 14 language checks returned ERROR 0. Eleven Polish
warnings remain, all from localized century and decade notation.
The subsequent Romanian warning count is 42. Its six language
candidates are valid Romanian and include four lodging notes and two beach passages. Czech has
four warnings. They come from the English source title “No Revolution Day parade in 2023”,
an official hotel name and two translated safety prohibitions. Danish register candidates decreased
to 112. All short candidates remain zero. Norwegian has four verified version identifiers, each
retained as 1.1.

The four fidelity groups use the same guide sets for each language. Group 1 covers Arusha,
entry, first trip, seven days and accommodation. Group 2 covers best time, food, money,
Ngorongoro, Serengeti and transport. Group 3 covers the hub, health, Kilimanjaro, solo travel,
trip cost and Tarangire/Lake Manyara. Group 4 covers festivals, safari, ten days, Zanzibar beaches
and Stone Town.

#### Independent translation precheck

These figures describe an independent precheck of the translated overlays. Each group has an
independent editor who did not translate its strings. Sample counts use the residual review
threshold of five real errors and one booking-critical error per 150 strings.

| Language | Groups read | Stable IDs checked | Real fixes | Booking-critical fixes | Second pass (groups, IDs, fixes / critical) | Residual sample |
|---|---:|---:|---:|---:|---|---|
| de | 4/4 | 4,006/4,006 | 224 | 77 | 4/4, 4,006, 185 / 81 | 17/150 real, 9 critical (seed 29365, fail); 14/150 real, 11 critical (seed 88647, fail) |
| fr | 0/4 | 0/4,006 | 0 | 0 | — | Pending |
| it | 0/4 | 0/4,006 | 0 | 0 | — | Pending |
| es | 4/4 | 4,006/4,006 | 246 | 101 | 1/4, 1,012, 125 / 66 | 18/150 real, 12 critical (seed 61943, fail) |
| sv | 0/4 | 0/4,006 | 0 | 0 | — | Pending |
| nl | 0/4 | 0/4,006 | 0 | 0 | — | Pending |
| da | 0/4 | 0/4,006 | 0 | 0 | — | Pending |
| no | 0/4 | 0/4,006 | 0 | 0 | — | Pending |
| fi | 0/4 | 0/4,006 | 0 | 0 | — | Pending |
| pl | 4/4 | 4,006/4,006 | 306 | 114 | 1/4, 1,012, 107 / 21 | 28/150 real, 13 critical (seed 71084, fail) |
| pt | 0/4 | 0/4,006 | 0 | 0 | — | Pending |
| cs | 2/4 | 2,062/4,006 | 209 | 88 | — | Pending |
| hu | 0/4 | 0/4,006 | 0 | 0 | — | Pending |
| ro | 4/4 | 4,006/4,006 | 423 | 183 | 1/4, 1,012, 55 / 26 | 39/150 real, 18 critical (seed 45837, fail) |

#### Cross-language corrections

The cross-language check covered the requested booking, currency, safety and entry themes using
paired English and all 14 localized values. Remaining cross-check work includes carrying findings
from each subsequent fidelity group into the other languages and verifying airport, park,
harbour, operator and law names across every guide.

- Across the safari, trip-cost, and solo-travel guides, corrected the advertised price wording,
  accommodation-sharing eligibility, and rooms booked for a single traveller's private use.
  In the Serengeti guide, made both departures from the Serengeti explicit in the Coastal timetable
  for the 10:45 to Arusha and 11:00 to Zanzibar, following the timetable source.
- The QA duplicate scan flags shared official airport names and a place-name list that is naturally
  identical in Italian and Portuguese. These matches were checked against the relevant English
  slots and do not indicate duplicated translated prose.
- Norwegian Bokmål, `tanzania-7-days.json#sections[7].paragraphs[1]`: restored the upper bound
  in “by about 18:00” while retaining the 21:00 or later departure.
- Danish, `transport-tanzania.json#sections[1].paragraphs[2]`: removed a stray preposition
  beside the published return fare of USD 319 per person.
- Romanian, `festivals-and-events-tanzania.json#answer`: kept the general airport-transfer
  wording. The detailed paragraph still specifies round-trip transfers.
- German, `first-trip-tanzania.json#sections[6].bullets[6]` and
  `health-and-safety-tanzania.json#sections[0].paragraphs[3]`: made the scope of government
  travel advisory areas explicit. In Stone Town `sections[10].paragraphs[0]`, kept the
  description of the festival without adding a city-wide venue.
- Spanish and Italian, `health-and-safety-tanzania.json#sections[0].paragraphs[3]`:
  preserved the FCDO advice's scope for British travellers.
- Swedish, `first-trip-tanzania.json#sections[6].bullets[6]`: restored the far south-east.
  Portuguese, `zanzibar-beaches.json#sections[8].paragraphs[0]`: kept the specific wording
  of burglaries in accommodation.
- For Arusha park access, the German, Italian, Spanish, Swedish, Dutch, Danish, Polish,
  Portuguese and Romanian translations place the vehicle-exit wording in the context of
  walking safaris or other organized activities in `sections[3].paragraphs[4]`.
- German fee descriptions in the Ngorongoro, best-time, first-trip and seven-day guides specify
  that the charge applies to each descent into the crater. The Romanian transfer rates in
  `money-tanzania.json#sources[35].supports` specify the price per direction.

#### English source questions for separate review

- The Serengeti NIC note in `serengeti.json#sources[31].supports` uses “USD 44 per person”, while
  `sections[12].paragraphs[1]` and the money guide `sources[13].supports` give child-specific rules.
  Verify the summary against the [NIC policy page](https://www.nicinsurance.co.tz/products/01a19c57-0c4b-72fc-81f4-787deae307d7).
- The Tanzania hub's `country.json#intro` can be read as placing the Serengeti within a morning's drive;
  `health-and-safety-tanzania.json#sections[1].paragraphs[1]` gives about seven hours from Arusha to Seronera.
  Verify the scope of “a morning's drive” against the health guide’s cited road-distance source.
- The Ngorongoro model `ngorongoro-crater.json#sections[2].paragraphs[7]` uses “USD 890 with its 1%”
  beside the rounded USD 900 total. Check the published levy basis in the same guide's `sources[19].supports`.
- The Fumba transfer descriptions in `zanzibar-beaches.json#sections[7].paragraphs[0]`
  and `sources[30].supports` differ in the direction they explicitly name.
  Verify exclusion of both directions with the [Safari Blue FAQ](https://www.safariblue.net/faq).

- Hotel guides vary between “Shanti Town” in `where-to-stay-tanzania.json#sections[1].paragraphs[1]` and
  “Shanty Town” in `kilimanjaro.json#sections[8].paragraphs[0]` and `sources[4].supports`.
  Verify the neighborhood spelling with [Altezza’s hotel page](https://altezzatravel.com/hotels/brubru-lodge).
- At Randilen, `tarangire-and-lake-manyara.json#hotelBases[0].hotels[2].rate` and
  `where-to-stay-tanzania.json#hotelBases[3].hotels[2].rate` quote USD 55 per adult per night.
  The Nimali Tarangire 2026 rate sheet cited in both guides lists USD 30 per adult per day for
  conservation and USD 25 per adult per bed-night. Confirm how the combined amount is meant to
  apply when the numbers of days and nights differ.
  [Nimali Tarangire 2026 rate sheet](https://stwetuproduction.blob.core.windows.net/azure-blob-resources-wetu-production/Resources/55411/1754921366688rack-rates-2026.pdf)
- For Zanzibar’s infrastructure tax, `money-tanzania.json#sections[6].paragraphs[0]` states the statutory
  per-day unit. The worked double-room example in the next paragraph labels the amount for two
  as a nightly amount. Confirm the intended day count in the worked example.
  [Zanzibar Revenue Authority](https://www.zanrevenue.org/tax/zrb)
- The yellow fever guidance in `entry-tanzania.json#sections[5].paragraphs[0]` follows the WHO annex.
  The France Diplomatie annotation (`sources[6].supports`) in the same guide still includes Rwanda as a risk country.
  Confirm the attribution and risk-country list at the next English source review.
  [WHO ITH Annex 1](https://cdn.who.int/media/docs/default-source/travel-and-health/countries-with-risk-of-yellow-fever-transmission.pdf)
  [France Diplomatie](https://www.diplomatie.gouv.fr/fr/information-par-pays/tanzanie/conseils-aux-voyageurs-sante)
- Under the entry thresholds, `entry-tanzania.json#faqs[3].a` exempts airport connections of up to 12 hours,
  while the German advisory is summarized as under 12 hours (`sources[4].supports`).
  `sections[6].paragraphs[0]` gives the USD 2,000 personal baggage exemption and the declaration rule,
  while the source summary (`sources[18].supports`) adds more than 24 hours outside the partner states.
  `sections[4].paragraphs[0]` describes the mainland insurance exemption for EAC and SADC travelers,
  while the ZIC notice uses an undefined eligibility qualifier (`sources[13].supports`).
  [German travel advisory](https://www.auswaertiges-amt.de/de/service/laender/tansania-node/tansaniasicherheit-208662)
  [Tanzania Revenue Authority](https://www.tra.go.tz/page/returning-resident)
  [ZIC notice](https://zic.co.tz/2026/10/07/public-notice-clarification-on-the-implementation-of-mandatoryinbound-travel-insurance-for-foreign-visitors-enteringzanzibar-and-tanzania-mainland)
- Confirm the starting date for the six-month passport validity period in `entry-tanzania.json#answer`
  and `sections[3].paragraphs[0]`. For US visitors, compare the multiple-entry requirement in
  `sections[2].paragraphs[2]` with the “ordinary” US fee in the Washington embassy note
  `sources[23].supports`. [UK entry guidance](https://www.gov.uk/foreign-travel-advice/tanzania/entry-requirements)
  [Canada travel advice](https://travel.gc.ca/destinations/tanzania)
  [Directorate of Immigration circular](https://www.immigration.go.tz/websiteportal/uploads/information_links/info_link_20260910_084204_a50ed70947.pdf)
  [Tanzania Embassy in Washington](https://www.us.tzembassy.go.tz/services/category/visa-information)
- For health advice, `health-and-safety-tanzania.json#sections[2].bullets[1]` gives the yellow fever
  requirement from age one, while the TravelHealthPro annotation says over one (`sources[10].supports`).
  `sections[5].paragraphs[0]` gives a maximum sleeping-altitude gain of 500 m, while the
  TravelHealthPro annotation says under 500 m (`sources[21].supports`). The four-to-six-week clinic
  visit in `sections[3].paragraphs[0]` and the FCDO advice to check vaccines at least eight weeks
  ahead (`sources[3].supports`) are preserved as distinct recommendations.
  [TravelHealthPro Tanzania](https://travelhealthpro.org.uk/country/220/tanzania)
  [TravelHealthPro altitude illness](https://travelhealthpro.org.uk/factsheets/altitude-illness)
  [FCDO Tanzania health advice](https://www.gov.uk/foreign-travel-advice/tanzania/health)
- The Flightlink price in `transport-tanzania.json#answer` is a budget for a one-way
  flight based on the published return fare. `sections[1].paragraphs[2]` explains that the actual
  one-way price is dynamic and the return fare is a ceiling. `faqs[4].a` suggests road or air for
  both the northern parks and Zanzibar, while `sections[3]` gives the ferry for the sea crossing.
  The recurring ZanFast schedules in `sections[3].paragraphs[0]` cite a booking sample for
  December 15–22, 2026 (`sources[40].supports`). Coastal's exact 28-day cutoff merits confirmation
  in `sections[4].paragraphs[5]` against `sources[4].supports`.
  [Flightlink schedules](https://www.flightlink.co.tz/documents/regional-domestic-schedules)
  [ZanFast ticket shop](https://zanfastferries.co.tz/book-ticket)
  [Coastal booking terms](https://coastal.co.tz/en/terms-and-conditions)
- For the TANAPA season boundary, `best-time-tanzania.json#faqs[2].a` says “until 14 March 2027, when they
  change”. `sections[6].paragraphs[0]` and `sources[8].supports` distinguish the last day of the
  published rate (March 14) from the following period (from March 15).
  [TANAPA entrance fees](https://www.tanzaniaparks.go.tz/api/tariff-items?filters%5BCategory%5D%5B%24eq%5D=Entrance&pagination%5BpageSize%5D=1000)
- For camping in Ngorongoro, `ngorongoro-crater.json#sections[3].paragraphs[2]` says nobody may camp in
  the crater, while the NCAA source summary (`sources[32].supports`) says camping is generally
  barred on the crater floor. Confirm the intended strength of the wording.
  [NCAA accommodation guidance](https://www.ngorongorocrater.org/accommodations.html)
- For the safari operator terms, `safari-tanzania.json#sections[3].paragraphs[2]` and `sources[49].supports`
  use overlapping 45- and 30-day cancellation boundaries. `sections[4].bullets[0]` and `faqs[2].a`
  give unrestricted start dates for Vision's tour, while `sources[10].supports` qualifies them
  by availability. `sections[2].bullets[3]` describes the usual boxed lunch and NCAA permit
  for hot food, while the operator advertises hot lunch in `sources[37].supports`.
  [Akondo booking terms](https://akondoadventures.com/terms-and-conditions/)
  [Vision itinerary](https://www.safaribookings.com/day/t56017)
  [Nkollo itinerary](https://www.safaribookings.com/day/t90563)
- In the first-trip summary, `first-trip-tanzania.json#sections[6].bullets[4]` gives USD 22 per child,
  while the entry guide distinguishes NIC's free cover for ages 0–2 from ZIC pricing.
  `sections[5].paragraphs[2]` says to report one hour before the ferry, while the Azam annotation
  (`sources[44].supports`) says at least one hour.
  [ZIC inbound insurance](https://zic.co.tz/inbound-insurance)
  [Azam booking terms](https://azammarine.com/general-booking-terms-and-conditions/)
- In Stone Town, `zanzibar-stone-town.json#sections[11].bullets[0]` budgets up to USD 20 in
  infrastructure tax for two on a three-day, two-night itinerary. Confirm the number of taxable
  days against the daily rate in `sources[22].supports`. The hotel pickup wording in
  `sections[0].paragraphs[4]` and the shared walk's Forodhani Gardens departure in
  `sections[2].paragraphs[1]` and `sources[42].supports` merit a check by product.
  [Zanzibar Revenue Authority](https://www.zanrevenue.org/tax/zrb)
  [GoZanzibar Transfers](https://gozanzibartransfers.com/tours/stone-town-tour)
- The Tarangire source annotation `tarangire-and-lake-manyara.json#sources[16].supports` retains the agent's February 29,
  2026 endpoint quoted in the source annotation. The article uses February 2026 without the day.
  The same invalid date appears in `tanzania-7-days.json#sources[16].supports`, where the body
  gives February 28, and in `tanzania-10-days.json#sources[26].supports` and
  `where-to-stay-tanzania.json#sources[9].supports`.
  [African Spice Safaris](https://africanspicesafaris.com/tour/baobab-tented-camp-tarangire-national-park/)
- In the trip-cost guide, `tanzania-trip-cost.json#faqs[5].a` opens with “Only at comfort” but later describes
  lower costs at budget and mid-range levels too. `faqs[1].a` says no Zanzibar park fee is added;
  `sections[3].paragraphs[4]` and `sections[4].paragraphs[4]` mention park or marine fees included
  in individual tours. Confirm whether the FAQ refers to an extra fee outside those tour prices.
  `sections[4].paragraphs[0]` calls the crater visit a full day. Confirm operator timing and how
  it relates to the NCAA half-day wording.
  [SafariBookings itinerary](https://www.safaribookings.com/day/t89551)
  [Ahadi Lodge rates](https://www.ahadilodge.com/rates/)
  [Kahawa House rates](https://africanspicesafaris.com/tour/kahawa-house-arusha-tanzania/)
  [Arusha Coffee Lodge rates](https://elewanacollection.com/arusha-coffee-lodge/rates-and-seasons)
  [Zuri Zanzibar listing](https://www.go2africa.com/accommodation/zuri-zanzibar-hotel-resort)
- For the seven-day itinerary, compare the roughly USD 1,410 in
  `tanzania-7-days.json#sections[8].paragraphs[1]` with the corresponding USD 1,080, 360,
  100 and 70 items in `sections[9].paragraphs[2]` (USD 1,610 combined). Confirm the intended subtotal.
- For the medical time windows, `solo-female-travel-tanzania.json#sections[7].paragraphs[0]` and
  `sources[46].supports` use 72 hours for emergency contraception and HIV PEP, matching the
  FCDO Tanzania page. The NHS describes method-specific windows for emergency contraception.
  Ask the source reviewer to confirm the methods available locally and the scope of the 72-hour statement.
  [FCDO medical treatment guidance](https://www.gov.uk/government/publications/tanzania-information-for-victims-of-rape-and-sexual-assault/tanzania-information-for-victims-of-rape-and-sexual-assault#medical-treatment)
  [NHS emergency contraception](https://www.nhs.uk/contraception/emergency-contraception/)
- For the Serengeti concession, `solo-female-travel-tanzania.json#sections[1].paragraphs[3]` gives
  TZS 153,300 as the latest rate, while `sources[51].supports` specifies July–September 2026.
  Confirm which tariff applies to the February 2027 example.
  [TANAPA concession tariff](https://www.tanzaniaparks.go.tz/api/tariff-items?filters%5BCategory%5D%5B%24eq%5D=Concession&pagination%5BpageSize%5D=1000)
- For the marathon count, `festivals-and-events-tanzania.json#sections[1].paragraphs[0]` says the
  marathon has run annually since 2003 and calls 2027 the 25th anniversary. Confirm the
  organizer's intended distinction between anniversary and edition number.
  [Kilimanjaro Marathon](https://www.kilimanjaromarathon.com/)
  [Organizer's event overview](https://www.kilimanjaromarathon.com/about/the-event/)
- For museum tickets, `arusha.json#sections[2].paragraphs[1]` gives the USD 3 rate for foreign
  students, while `sources[10].supports` also lists foreign college students with the USD 6
  adult rate. Confirm how the museum distinguishes the categories.
  [National Museums of Tanzania rates](https://www.nmt.go.tz/pages/nmt-fees)
- For access to Arusha National Park, `arusha.json#sections[3].paragraphs[3]` combines the current 24-hour
  tariff with older day-trip permit wording of twelve daylight hours. The next two paragraphs
  describe walking in the park and guided activities, and `sources[50].supports` specifies
  ranger-led walks. Check the permit terms and when a ranger is mandatory.
  [TANAPA tariffs](https://www.tanzaniaparks.go.tz/tourism/visitor-information/tariff)
- For the Baobab high-season rate, `where-to-stay-tanzania.json#sections[4].paragraphs[1]` and
  `hotelBases[3].hotels[1].rate` give USD 490 for August or July–October.
  `sources[9].supports` lists that rate for December 22, 2026–January 5, 2027.
  [African Spice Safaris rate table](https://africanspicesafaris.com/tour/baobab-tented-camp-tarangire-national-park/)
- For the ten-day booking order, `tanzania-10-days.json#answer` puts the vehicle and evening flight after
  the Serengeti camp. `sections[11].paragraphs[0]` puts the other five stays first after the camp,
  then the flight and vehicle. Confirm the intended order. The one-way flight in
  `sections[6].paragraphs[1]` is budgeted at the published return fare in `sections[12].paragraphs[5]`.
  [Flightlink schedules and fares](https://www.flightlink.co.tz/documents/regional-domestic-schedules)

- For Ngorongoro child rates, `ngorongoro-crater.json#sections[2].paragraphs[0]` gives ages 5–15.
  NCAA's entry permit categories (`sources[2].supports`) summarize a 5–16 group, and the commercial
  source (`sources[34].supports`) says below 16 for the area and from 16 for Olduvai's adult rate.
  Confirm treatment at age 16. The same guide's three-hour drive from the top of Lerai in
  `sections[2].paragraphs[3]` and OSM (`sources[36].supports`) are preserved alongside the
  operator's four to five hours (`sources[9].supports`).
  [NCAA fees](https://www.ngorongorocrater.org/fees.html)
  [Operator's two-day itinerary](https://www.jaynevytours.com/2-day-tarangire-ngorongoro-safari-from-arusha.html)
- In the Tarangire and Lake Manyara guide, `sections[6].paragraphs[0]` says “both rates” after listing three
  accommodations. Confirm the two accommodations meant by that sentence. The TANAPA brochure
  (`sources[0].supports`) gives both more than 550 and more than 500 bird species. The agent's
  Farm House summary (`sources[24].supports`) gives 4 km to the gate while the lodge cited in
  `ngorongoro-crater.json#sources[17].supports` gives 5 km.
  [TANAPA brochure](https://www.tanzaniaparks.go.tz/uploads/publications/en-1632297156-TA.pdf)
  [Agent's Farm House page](https://africanspicesafaris.com/tour/ngorongoro-farm-house-karatu-tanzania/)
- For itinerary meals and availability, the 7-day itinerary (`sections[3].paragraphs[0]`,
  `sections[9].paragraphs[5]`, `sources[16–17].supports`) and the 10-day itinerary
  (`sections[12].paragraphs[5]`, `sources[26–28].supports`) describe some lunches in full-board
  terms or list picnic and arrival lunches as extras. Confirm which meal is included at each
  stay. For Zuri, the agent's rate starts January 10, while direct reservations resume January
  15 (`tanzania-10-days.json#hotelBases[5].note`, `sources[62–63].supports`).
  [Baobab rate sheet](https://africanspicesafaris.com/tour/baobab-tented-camp-tarangire-national-park/)
  [Go2Africa Zuri listing](https://www.go2africa.com/accommodation/zuri-zanzibar-hotel-resort)
  [Beachcomber Zuri page](https://www.beachcomber-hotels.com/en/hotel/zuri-zanzibar)
- For Zanzibar events, `festivals-and-events-tanzania.json#sections[5].paragraphs[1]` places Mwaka
  Kogwa around the third week of July; the tourism board summary (`sources[35].supports`)
  says late July. Sauti za Busara's three price phases in `sections[4].paragraphs[2]` appear
  alongside a four-phase source table (`sources[23].supports`). Confirm the available phases for
  the 2027 event, since the notes on early-bird sellouts describe 2026.
  [Zanzibar tourism events](https://zanzibartourism.go.tz/show-events)
  [Sauti za Busara ticket policy](https://busaramusic.org/new-ticket-policy/)

- In the Serengeti Ndutu model, `serengeti.json#sections[12].paragraphs[1]` refers to “a night at
  Ndutu” in the fly-in option. The preceding table and `sections[12].paragraphs[2]` both
  budget three nights there. Confirm whether the phrase refers to the location generally or
  should state the three-night stay.

- In Arusha, the guide and route map assign 36 km to Usa River–JRO
  (`arusha.json#sections[1].paragraphs[2]`, `sources[36].supports`), while the Rivertrees
  annotation lists 25 km from the property to JRO (`tanzania-7-days.json#sources[28].supports`).
  Compare the departure points explicitly.
  [Rivertrees restaurant](https://rivertrees.com/restaurant/)
  [OpenStreetMap route](https://www.openstreetmap.org/directions?engine=fossgis_osrm_car&route=-3.37140%2C36.85822%3B-3.42808%2C37.07629)
- In `money-tanzania.json#sections[4].paragraphs[5]`, the note issue-year threshold is “after
  2006”. The UK annotation (`sources[3].supports`) uses “from 2006 on”, while the French
  annotation (`sources[10].supports`) also uses “after 2006”. Confirm treatment of 2006-series notes.
  [France Diplomatie entry requirements](https://www.diplomatie.gouv.fr/fr/information-par-pays/tanzanie/conseils-aux-voyageurs-entree-sejour)

### English acceptance (2026-12-05)

- Mechanical gate: edition_lint 0 errors, article_check OK for all 21, 344 unit tests OK, build and validate 0 errors.
- 40-claim recheck (seed 91205, from `claims.current_claims`; no ledger kept): AGREE 32, GENERAL 6, MISS 2, both
  unit slips (Zanzibar infrastructure tax per day, not per night; Randilen conservancy fee per day). Passes (limit 2).
- Earlier audit (`docs/precheck/tanzania/audit.md`) closed by checklist: 40 of 43 items fixed by the writer; the
  3 partial ones (first-trip advisory scope, "29 February" Baobab date, JRO-Arusha "about an hour") fixed here.
  No re-scoring (Yuki, 2026-12-05).
- Booking-critical fixes (36 strings in 15 guides): Rwanda dropped as a yellow fever risk country (WHO ITH Annex 1);
  US multiple-entry visa no longer "not sold on arrival" (immigration visa guidelines list the US for both); SGR runs
  Dar es Salaam-Morogoro-Dodoma; Flightlink prices one-way seats in its system before March 2027 ("budget up to the
  return fare"); infrastructure tax per day in five guides; tips at the USD 15 plan figure (money guide's 10-25 range);
  TZS beside every TANAPA fee; Kati Kati's USD 71 set against TANAPA's TZS 153,300; 2026 labels on Arusha Coffee Lodge.
- Not verifiable (blocked, not bypassed): travel.state.gov (US Level 3 kept from the research pack); ZanFast timetable.
- Left as is (judgement): kilimanjaro park-fee totals add rounded USD parts (776 vs 772 from TZS; written "about");
  express-kidnapping towns Arusha and Morogoro (from the blocked US page; Canada names Dar es Salaam and Zanzibar);
  Flightlink 2026/27 fares carry their validity in the `season` field only; Serengeti Balloon Safaris USD 599 is valid
  to 31 December 2026.
- The "Edition decisions" fee and totals bullets below are from before the finish pass: the guides now use the TANAPA
  2026/27 TZS tariff (Serengeti TZS 178,850, about USD 67; Tarangire, Manyara, Arusha TZS 127,750, about USD 48;
  valid to 14 March 2027) and the "Finish pass" totals.

### Writer's stage (history)

- Branch: `claude/tanzania-english`. Draft PR: YukiIkemori/africa#10 (keep it a draft).
- Head commit: content final at `8303808`; later commits only touch these handover docs
  (`git log -1 origin/claude/tanzania-english`).
- Guides: 21 in `content/tanzania/en/`. Every guide has `review.status: drafted` and no `factCheckedOn`,
  `photosApprovedOn` or `offersCheckedOn`.
- Photos: 4-6 per guide, 108 ledger entries in `content/tanzania/photos.json` (106 used; `arusha-7` and
  `food-tanzania-5` are in the ledger but in no article).
- Writer's handoff with per-guide scores, fixes and open items: `docs/runbooks/tanzania-handoff-english.md`.
  Working briefs, edition decisions (rounds 1-14) and the score log: `docs/runbooks/tanzania-english/`.

## Finish pass (2026-12-05, after the handover)

Resumed from `claude/tanzania-english-wip` and merged back into `claude/tanzania-english`. Yuki's decisions:
TANAPA fees in TZS first with an approximate USD beside them, everywhere (rates at TZS 2,681 per USD; the tariff
says VAT is included). Fix rounds 2 and 3 (the last) on the 12 guides below 8.5, each followed by a consistency
sweep. Then closed by checklist, not by re-scoring (review-english SKILL 2b; Yuki, 2026-12-05).

- Round-3 blind scores (before the last fixes): first-trip 8.3, trip-cost 8.3, serengeti 8.4, solo-female 7.6,
  ngorongoro 8.3, best-time 7.8, money 8.2, safari 8.2, transport 8.2, tarangire 7.8, stone-town 7.8, where-to-stay 7.8.
- Checklist after round 3: no item MISSED; every undone item is recorded in its guide's review.notes. Every
  booking-critical item is fixed except those with no readable source (below). Results per guide:
  `docs/runbooks/tanzania-english/finish-check-2026-12-05.md`.
- Totals now: trip-cost 5,660 / 8,540 / 15,250 for two (London 7,280 / 10,160 / 16,870); 7-days 6,820;
  10-days 12,350; safari 5,650; Stone Town (January 2027) 670; first-trip Zanzibar-only 1,960.
- NCA concession: lodges and tented camps USD 50 + VAT = 59, special campsites 60 + VAT = 70.80, Simba public
  campsite 30 + VAT = 35.40; NCA child fee USD 20 + VAT (ages 5-15).
- Open, no readable source (not invented): ZanFast crossing time; Zanzibar hotel card surcharge; Coastal's
  departures by airstrip; Serengeti gate hours and Retima/visitor centre; Osupuko and Migunga WMA fees; Lake
  Manyara gate hours; other airlines, Shabiby, Riverside and SGR fares; dala dala and scooter prices; Paje by
  Night and Seconda Stella high-season rates; stand-alone entrance fees in Stone Town; Altezza single-tent and
  single-room supplements; Arusha Coffee Lodge VAT basis; whether Embalakai is on a special campsite
  (comfort total 15,280 if so).
- Small leftovers: tanzania-10-days still counts Lukmaan at about USD 10 a person (food-tanzania now about
  TZS 30,000 for two); where-to-stay says "three named hotels" but the east coast lists four.

## Last blind scores

Target 8.5. Scores are the last blind score each guide received (fresh scorer each round). The final session
(5 December) had no subagent tool, so it could not run fresh blind scorers: guides it changed carry their last
recorded score, and the acceptor should treat every guide as unscored against its current text.

| Guide | Last blind | Changed after it? | Guide | Last blind | Changed after it? |
|---|---:|---|---|---:|---|
| arusha | 8.4 (r5) | sweep only | safari-tanzania | 7.8 (r13) | yes: re-priced model |
| best-time-tanzania | 8.4 (r12) | yes: answer box | serengeti | 8.0 (r9) | yes: model, answer |
| entry-tanzania | 8.6 (r12) | no | solo-female-travel-tanzania | 8.4 (r6) | yes: r6 fixes, flight line |
| festivals-and-events-tanzania | 7.8 (r9) | yes: r10 fixes | tanzania-10-days | 7.8 (r3) | yes: r3 items 1-7 |
| first-trip-tanzania | 6.5 (r1) | yes: realigned | tanzania-7-days | 8.6 (r4) | yes: r4 items 1, 2, 4, 5 |
| food-tanzania | 8.4 (r7) | r6 fixes before r7 | tanzania-trip-cost | 8.3 (r4) | yes: model, r4 items 1, 3-5, 7 |
| health-and-safety-tanzania | 8.5 (r8) | yes: US level, Mafia | tarangire-and-lake-manyara | 8.4 (r5) | sweep only |
| kilimanjaro | 8.4 (r8) | yes: r8 fixes | transport-tanzania | 8.4 (r9) | yes: r9 fixes |
| money-tanzania | 8.4 (r10) | sweep only | where-to-stay-tanzania | 7.9 (r5) | yes: Treetops, Kelele, tide |
| ngorongoro-crater | 8.6 (r6) | sweep only | zanzibar-beaches | 8.4 (r8) | sweep only |
| | | | zanzibar-stone-town | 8.4 (r7) | yes: r7 fixes |

Passed at their last score: entry, health-and-safety, ngorongoro-crater, tanzania-7-days. The skill's stop rule
(two rounds, then close by checklist) was long exceeded (up to 13 rounds); the remaining guides are closed by
checklist with the open items below.

## Edition decisions (full list: `docs/runbooks/tanzania-english/fix-brief.md`, rounds 1-14)

- **Fees.** TANAPA 2023/24 tariff plus 18% VAT: Serengeti USD 82.60 per adult per 24 hours (70.80 from 15 March to
  15 May); Tarangire, Manyara, Arusha 59 / 53.10; concession amounts printed only in safari-tanzania. NCA "operators
  list" USD 70.80 per 24 hours, each entry a new permit; crater service fee USD 295 per vehicle per descent.
- **Entry.** Visa USD 50 for most nationalities, USD 100 for US and Irish citizens (US: multiple-entry, online only);
  inbound insurance USD 44 per adult from the insurer of the first port of entry (NIC mainland, ZIC Zanzibar),
  compulsory on the mainland since 1 October 2026 and on Zanzibar since 1 October 2024; yellow fever certificate
  only when arriving from a risk country such as Kenya, Uganda or Rwanda or after 12+ hours in transit there.
- **Advisories.** Strictest of UK, Canada, Germany, France: far south-east (Mtwara, Mozambique border), Germany also
  the islands and coast south of Kisiju (Mafia Island and Kilwa: not in any route). US Level 3 "Reconsider travel"
  country-wide is stated in health-and-safety and first-trip.
- **Kilimanjaro.** Seven-day Machame minimum; Altezza group climb 3-11 February 2027 USD 3,210 pp; about USD 4,320 per
  climber (8,650 for two) all in apart from trekking insurance; crew tips about USD 300 per climber; months late June
  to October and late December to February.
- **Safari model (round 14, 5 Dec).** KLA Adventures' t113438 and t76089 are "unavailable for new bookings"; the
  mid-range circuit is Nkollo Tours & Safaris' private five-day tour (SafariBookings t90563, USD 2,178 pp for two in
  2027). safari-tanzania about USD 5,480 for two on the ground; tips USD 15 pp per day (Avocet's guideline, as
  money-tanzania).
- **Long-haul flight.** "A London–Kilimanjaro economy return for February 2027 departures costs from about GBP 625
  per person, about USD 810 each at the Bank of England's rate" (KAYAK route page, BoE XUDLUSS 1.2978); trips that end
  on Zanzibar give totals without the flight.
- **Totals for two, February 2027.** trip-cost 5,090 / 7,870 / 14,400; 7-days 6,700; 10-days 12,340; safari 5,480.
- **Other.** Ramadan begins around 8 February 2027; ferry Dar es Salaam–Zanzibar USD 35 one way economy (Azam);
  malaria risk below 1,800 m, Zanzibar included; N days = N-1 nights throughout.

## Open items

- **Unscored current text** (see the table): first-trip-tanzania above all (last blind score 6.5 on an earlier draft).
- **Zuri Zanzibar.** Its rate PDFs (2026 and 2027) return 404 since 4 December; zurizanzibar.com redirects to
  Beachcomber with no rates. USD 1,220 (10 January-31 March 2027) rests on the 2 December read (where-to-stay,
  zanzibar-beaches, trip-cost comfort, 10-days).
- **Mto wa Mbu Cultural Tourism** tour pages (four) return 404 (tarangire-and-lake-manyara, food-tanzania).
- **US advisory.** travel.state.gov returns 403 to scripts (not bypassed); Level 3 and its reasons rest on the research
  pack's reading of 1 December 2026 (`research/africa/tanzania/safety.md`, quoted).
- **Agent rate tables.** Kahawa House, Baobab, Kati Kati, Ngorongoro Farm House and Tembo House are priced from
  African Spice Safaris' 2026 tables (labelled as such); none publishes its own. The serengeti fly-in budgets still
  use Kahawa House for their Arusha night.
- **Not done from the last score lists:** safari S8 tier amenities; serengeti r9 items 2-5, 7 (day by day, park
  rules, northern ground description, hedge cuts) and the OSRM source; where-to-stay r5 items 2-4 (Paje/Nungwi
  mid-range rates, getting-there lines, day totals); best-time r12 items 1, 4-7; trip-cost r4 items 2, 6, 8;
  10-days r3 items 8-9; 7-days r4 items 3 and 6 (picnic counting, food box); arusha r5, tarangire r5, beaches r8,
  food r7, money r10 lists (in the score log).
- **Region map** (rule 7a) for first-trip still open.

## Blocked or unreadable domains (not bypassed)

travel.state.gov (403), whc.unesco.org (403), divinginzanzibar.com (403), zaa.go.tz (403), zanzibartourism.go.tz
(no response), zanzibardiaspora.go.tz (500), rivertrees.com (no response to the lint client),
ngorongorocratertanzania.org (no response to the lint client; read 2 December), olmeserarestaurant.com (403/404,
removed), elewana.com (TLS error; elewanacollection.com read instead), US embassy Tanzania (403),
Auswärtiges Amt tsetse page (no text). jaynevytours.com and tatotz.org answer 406 to the lint client only and open
with a browser User-Agent.

## Stage: translation-reviewed — 2026-12-06

**Status: all 21 guides reviewed in all 14 languages** (`translation_check.py --mark reviewed`; not `published`).
The country stays `hidden`. Reviewer: Claude (Yuki's instruction in the AfricaVela project, 2026-12-06), an agent that
did not translate. Branch `claude/tanzania-translation-review` from Codex's `codex/tanzania-translation` (draft PR #33,
all its commits included), merged with `main`. Procedure: skill `africavela-review-translation` and the project's
translation-check prompt. Codex's precheck seeds (29365, 88647, 61943, 71084, 45837) were not reused.

**Rounds.** (1) Mechanical checks: `translation_check` 0 ERROR in every language. (2) German full read (Codex's last
sample had failed, 14/150 with 11 booking-critical). (3) First residual sample, seed 120612, the other 13 languages.
(4) Full reads by fresh workers of the seven languages that failed (sv nl da no pt cs hu) and a native read-through of
ro. (5) Cross-language round 1 for the languages that passed (de fr it es fi pl ro). (6) Cross-language round 2: every
English sentence misread anywhere so far, reread in all 14 languages (two parts). (7) Final sample, seed 206127, all 14
languages, each by a proofreader who had not fixed that language, plus 30 short strings (headings, captions, FAQ
questions) per language. (8) sv resampled with seed 61207; fi (failed in round 7, never fully read) fully read in four
groups, then sampled with seed 73519. (9) Cross-language round 3: the 163 English sentences with an error in rounds 7-8
reread in all 14 languages (~190 fixes). Row-level worker reports stay in the git-ignored `.work/qa/tanzania/`
(AGENTS.md evidence limits). Patterns: [watchlist](tanzania-translation-watchlist.md).

| Lang | Sample 120612 (errors / booking, of 150) | Full read (fixes, booking) | Sample 206127 | Resample | Cross r3 fixes (booking) | Strings changed vs PR #33 | Result |
|---|---|---|---|---|---:|---:|---|
| de | – (full read first) | 63 (~20) | 1 / 0 | – | 7 (2) | 117 | pass |
| fr | 4 / 1 | – | 2 / 1 | – | 14 (4) | 124 | pass |
| it | 1 / 1 | – | 2 / 0 | – | 15 (9) | 150 | pass |
| es | 2 / 0 | – | 2 / 0 | – | 3 (1) | 75 | pass |
| sv | 3 / 3 | ~120 (24) | 3 / 2 | 61207: 1 / 0 | 16 (4) | 250 | pass |
| nl | 6 / 1 | ~110 (22) | 1 / 0 | – | 11 (5) | 182 | pass |
| da | 8 / 0 | ~130 (29) | 1 / 0 | – | 17 (3) | 391 | pass |
| no | 5 / 2 | ~170 (35) | 3 / 0 | – | 11 (1) | 278 | pass |
| fi | 5 / 1 | ~140 (10), after 206127 | 6 / 1 | 73519: 0 / 0 | 9 (0) | 271 | pass |
| pl | 4 / 0 | – | 1 / 0 | – | 33 (5; 13 register case only) | 156 | pass |
| pt | 8 / 1 | ~170 (44) | 3 / 1 | – | 15 (4) | 352 | pass |
| cs | 6 / 1 | ~330 (47) | 2 / 0 | – | 17 (2) | 452 | pass |
| hu | 8 / 0 | ~380 (55) | 2 / 0 | – | 15 (5) | 602 | pass |
| ro | 3 / 1 | read-through ~180 (11) | 0 / 0 | – | 9 (2) | 234 | pass |

Acceptance: at most 5 of 150 rows with a real error and at most 1 booking-critical, counted before the fixes. Short
strings (30 per language) had 0-1 errors in every language. "Strings changed" counts overlay strings that differ from
Codex's head (3,634 in all), including cross-round and sample fixes.

**Main mistranslations** (all fixed in every language; full list in the watchlist): "before X" read as a time instead
of "X not included"; park "entry" as immigration; "per person sharing" as a shared room; "each way" as one permit for
the round trip; "VAT inclusive" attached to the rates instead of the USD 71 fee; "two nights at USD 57" as a total;
the multiple-entry visa condition read as a duty for every traveller; minimum-booking conditions softened; "Kilimanjaro"
(the airport) read as the mountain.

**English issues reported in the review** (the first four were settled the same day; see the next subsection):
- `where-to-stay-tanzania.json#hotelBases[6].hotels[0].rate` "concession fee USD 59 per adult per night with VAT extra":
  the USD 59 already includes VAT (USD 50 + 18%, as best-time and ngorongoro state). Suggested: "concession fee extra,
  USD 59 per adult per night including VAT". Every language now says the 59 includes VAT and is added to the rate.
- `serengeti.json#hotelBases[1].hotels[1].rate` "USD 890 in January-March 2026" after "December 2026": probably 2027
  or "its 2026 rate".
- `tanzania-10-days.json#sources[26].supports` "to 29 February 2026": not a date (hotelBases says 28 February).
- `arusha.json` "foreign students USD 3": the source has USD 6 for college students and USD 3 for school pupils;
  "students" is ambiguous (ro and others translate it as school pupils, which matches the source).
- The earlier English questions above ("English source questions for separate review") still stand.

### English points settled after the review (2026-12-06)

Fixed in the English and all 14 translations (guides' `modifiedAt` and overlays' `sourceModifiedAt` 2026-12-06, sources'
`checkedOn` 2026-12-06), then checked by a separate agent against the sources (all confirmed; one pl string fixed):
- `where-to-stay-tanzania#hotelBases[6].hotels[0].rate`: "concession fee extra, USD 59 per adult per night including VAT".
  Source (African Spice Safaris, Ndutu Safari Lodge): "Concession fees for adults, per person per night, including Value
  Added Tax – 59 US Dollars", listed under the exclusions. Already right in most languages; fi, es, pt made explicit.
- `serengeti#hotelBases[0].hotels[1]`, `[1].hotels[0]`, `[1].hotels[1]` rates: the January-March price is "its 2026 rate for
  those months" (Kati Kati USD 430, Ndutu Safari Lodge USD 700, Lake Ndutu Luxury Tented Lodge USD 890). The operator's
  tables give only 1 January-31 March 2026 and December 2026 bands, so the year is not changed to 2027.
- Baobab Tented Camp (`where-to-stay#sources[9]`, `tanzania-10-days#sources[26]`, `tanzania-7-days#sources[16]`,
  `tarangire-and-lake-manyara#sources[16]`): "6 January to the end of February 2026, which the table prints as 29 February"
  (the table reads "6th Jan 2026 | 29th Feb 2026"; the next band starts 1 March).
- `arusha#sections[2].paragraphs[1]`: "foreign adults and foreign college students pay USD 6 ... other foreign students USD 3"
  (National Museums of Tanzania fees: "Foreign Adults/Foreign College Students ... USD 6.00"; "Foreign Students ... USD 3.00").

**Smaller open points (style, not errors):** fi uses two standard names for the black rhino and calls the House of
Wonders both "Ihmeiden talo" and "House of Wonders"; pl keeps "Old Fort" / "House of Wonders" in a few source notes
and trip-cost strings; several languages keep the list-style child-fee fragment in arusha/tarangire `sources` because
of the checker note in the watchlist.

**Next:** publication with skill `africavela-publish` when Yuki decides AfricaVela's launch order; Stay22 links for
the Tanzania guides (separate thread).

## Stage: public — 2026-12-07

Published at Yuki's request (2026-12-07, AfricaVela project): all six countries together, in all 15 languages.
Country `public` in `site/country-policy.json`, every reviewed overlay marked `published`, `liveLanguages` all 15,
site-wide `X-Robots-Tag: noindex` removed from `site/firebase.json` (first launch; `build-report.json` keeps its own).
Front image, licence and 15-language caption in `site/image-licenses.json` and `site/photo-copy.json`; share image
`site/assets/og/<country>.jpg`. Open items above stay as recorded (accepted as residuals for launch). PR and live
checks: see the PR "AfricaVela: publish all six countries".

Launch fix: `theme_data.py` (run only for public countries) found that `costSummary.midPerPerson` 4,270 was not in
the short answer of `tanzania-trip-cost` (the answer gave totals for two). The answer now adds "(USD 4,270 per
person)" after the mid-range total, in English and the same parenthesis in all 14 overlays; no figure changed.

## City stay guide: where-to-stay-zanzibar (English reviewed, 2026-12-07)

Yuki's request (2026-12-07, project thread "アフリカベラに都市別の宿ガイドを足す"): city stay guides for Cape Town,
Zanzibar and Nairobi on the AsiaVela model, with Stay22 boxes, English first, then acceptance; translations later.
Branch `claude/project-thread-knahy5`.

- Stage: **english-reviewed**. `review.status` and registry status are `reviewed`, not `published`: the country is
  public, so a published English-only guide would go live alone. The guide is not built until its 14 translations
  are reviewed; then the publisher sets `published` for all 15 languages together.
- Writer, eight blind-score rounds (fresh scorer each round, `briefs/editor.md`): 7.0 -> 7.5 -> 8.0 -> 7.5-8.0,
  plateaued; closed by the stop rule (review skill 2b). One set of hotel picks per district: districts shared
  with `where-to-stay-tanzania` reuse its three hotels word for word.
- Precheck and review by separate agents: claims ledger `docs/precheck/tanzania/english-claims.json` (this slug), notes
  `docs/precheck/tanzania/city-stay-zanzibar.md`. Review recheck of 20 random ok claims: see the guide's review.notes.
  Pages were read with WebFetch (the session's proxy blocked curl), quotes saved under .work (not committed).
- Photos: Commons, approved by the area-maps thread; hero checked by the reviewer. Area map built from OSM and
  held in `docs/research/area-maps/held/tanzania--where-to-stay-zanzibar.json` (validate.py only accepts maps of published
  guides): move it to `content/tanzania/areamaps/` at publication.
- At publication also: add a `site/stay-picks.json` entry if the destination guide should show these picks, and
  consider linking the guide from the destination guide's `related`.
- Open: Go2Africa season prices (Zanzibar Palace, Serena, The Z Hotel, Zuri, Breezes; shared with
  where-to-stay-tanzania) now load by script and could not be re-read; Zuri's direct reservations resume 15 January
  2027; Seconda Stella's shared note says "bungalows with private plunge pools" (only the Deluxe Bungalow has one).

## City stay guide where-to-stay-zanzibar: translations and publication (2026-12-07)

Stage: **public** (all 15 languages). English `review.status` and registry `published`; area map moved from
`docs/research/area-maps/held/` to `content/tanzania/areamaps/where-to-stay-zanzibar.json`.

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

## SIM/eSIM guide connectivity-tanzania: English, translations and publication (2026-12-08)

Stage: **public** (all 15 languages), with the five other countries' SIM guides in one PR. Model: AsiaVela's
`connectivity-thailand`. The generator now shows the Stay22 "rooms for your first nights" box on connectivity guides
(`FIRST_NIGHTS_RE`), as on entry, money and first-trip guides.

- English: written by one Claude agent from operators' and regulators' pages read on 2026-12-08; independent fact and
  photo check by another (fixes recorded in `review.notes`); one blind editorial score (6.5/10, 12 findings as the
  contract); one editing pass; closed by checklist (PASS, every critical finding fixed). No re-score.
- Translation: 14 languages by Claude (Sonnet) workers, one per language; full fidelity review of every string by
  separate workers (Rwanda Starter Pack wording, the most common error, fixed everywhere); cross-language check of 17
  misread sentences (Kilimanjaro airport vs mountain, safari operator vs mobile operator, scratch/recharge cards,
  liveness check, recharge vouchers, ordinary residence, pay-as-you-go); acceptance sample seed 61847 (150 rows per
  language over the six SIM guides): all 14 passed (0-4 rows, at most 1 serious); cs, hu, ro read through once more.
- Rate line in the Rwanda sources keeps "1,478.695" in most languages (the checker refuses a grouped 3-digit decimal).
- Open: Vodacom (403) and Airtel (script-only) give no prices; visitor SIM registration rests on a law firm's summary of the 2020 regulations (TCRA's PDF host unreachable). money-tanzania still says "Tigo Pesa" without "(now Mixx by Yas)".

## Day-trip guides (8 December 2026): day-trips-from-arusha, day-trips-from-stone-town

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
- Open (sibling): ngorongoro-crater pickup time 05:30-06:00 to recheck. The Jozani photo's author asks to be contacted
  before commercial use (the CC BY-SA licence allows it).

## Family guide (2026-12-08)

Yuki's request (8 December 2026): one family-travel guide per country, written, checked, translated and published.
Stage: **english-drafted**. Branch `family-tanzania` (local worktree, from origin/main).

- `content/tanzania/en/family-tanzania.json` (kind `planning`, "Tanzania with children"), registry row `drafted`,
  `review.status` `drafted`, no `factCheckedOn`. About 2,670 words of reader text (8 sections, 6 FAQs), 40 sources,
  4 new Commons photos (Kendwa beach, Serengeti safari vehicles, Changuu giant tortoise, Jozani red colobus).
- Covers: e-visa and consent letter per child, NIC/ZIC child insurance, malaria tablets by weight and yellow fever,
  sun and water, age limits (game drives, Nasikia camps, balloon 6+, Kilimanjaro under 12 not above 3,000 m, chimps 15+,
  The Z Hotel 16+), TANAPA and NCA child fees (TZS first with approx USD at TZS 2,681), long drives, car seats and the
  Arusha-Seronera flight, family rooms in Arusha, Karatu and the Serengeti, Zanzibar tides and child prices, a family
  week, an under-sixes week and two weeks with the beach.
- Stay22: `site/stay-picks.json` entry `tanzania/family-tanzania` -> `where-to-stay-tanzania`, bases Arusha town,
  Karatu, Nungwi and Kendwa, `after` 5 (rooms section); `_note` extended by one sentence.
- Open items for the precheck: Kilimanjaro minimum age rests on TANAPA's 2020 brochure (no current page); Zanzibar
  Infrastructure Tax rates differ between the ZRA web page (USD 1-5) and the consolidated Act PDF (USD 2/4/5/10), which
  affects money-tanzania; reused sources keep their earlier checkedOn dates; no blind editor score was run by the writer
  (no worker available in this session); see the guide's `review.notes`.

### English precheck (family guide, 2026-12-08)

Stage: **english-prechecked** (family guide only). Branch `family-tanzania` (local worktree), checker: Claude, not the writer.
Guide `family-tanzania` stays `drafted`, no `factCheckedOn`.

- Claims ledger `docs/precheck/tanzania/english-claims.json`: 108 claims for this guide — ok 58, fixed 18, softened 5,
  removed 6, unverifiable 0, general 21 (27%; 11 are titles, FAQ questions and intro lines). `claims.py check` passes.
  Pages saved under `.work/precheck/tanzania/pages/` (not committed); every ok quote matched against the saved text.
  `verify 40 1208`: the family CHECK lines (Immigration PDF, Nasikia PDF, Flightlink PDF behind its page, OSM directions)
  were opened by hand: PDFs via pdftotext, OSM via the OSRM engine (306 km / 6.8 h; 56 km / 1.0 h). No miss found.
- Fixes by kind. Wrong fact: malaria "every night below 1,800 m" / "parks below 1,800 m" (crater rim is higher);
  mefloquine "from 5 kg" (above 5 kg); Kati Kati "one family tent among its ten" (ten plus one; closed in April); Zuri
  kids' activities "from its water-sports centre"; Safari Blue "snorkelling gear" (page says everything but the Fumba
  transfer); season "mid-March" (FCDO: end of March to May, and October to mid-December). Missing source: yellow fever
  10-day validity (WHO), Kendwa/east-coast tides (Kendwa.com, Frommer's), Changuu crossing (Easy Travel), Mnemba fee
  inclusion (Spanish Dancer Divers), visa for minors and first-entry insurer (Auswärtiges Amt), clinics not accepting
  the state cover (France Diplomatie). Condition: tariff validity dates added (adult entrance 16 May 2026-14 March 2027,
  child to 30 June 2027). Cut as unsourced: Tarangire gate 258 km, pop-up roof, "family room cheaper than two doubles",
  "staff walk you to the tent" (now Canada's "do not walk around at night"). Length: intro, vehicle paragraph, rooms
  lead, infrastructure-tax paragraph and duplicate insurance FAQ trimmed (about 2,500 words of reader text).
- Stay22: `site/stay-picks.json` `tanzania/family-tanzania` bases now Arusha town, Karatu and Central Serengeti
  (Seronera area), `after` 5 (rooms section). "Nungwi and Kendwa" was dropped because its picks include The Z Hotel,
  which takes no children under 16; the box would have offered it and linked its body mention as a family hotel.
  All three Central Serengeti picks take children (Kati Kati family tent; Osupuko babysitting; Dunia above age 5).
- Hard-to-translate sentences rewritten: the yellow fever sentence split in two ("valid from 10 days after the vaccine.
  A family flying from Kenya to Tanzania therefore vaccinates..."); "The camp closes in April and has only one family
  tent, so book it before anything else."
- Open for the reviewer/Yuki: (1) Kilimanjaro minimum age rests on TANAPA's 2020 general brochure ("Children under the
  age of 12 years are not allowed above 3000 amsl"); no current TANAPA/KINAPA page states an age, operators often say
  10, and `kilimanjaro` states only Altezza's 12-70 — decide whether `kilimanjaro` should carry the brochure rule too.
  (2) Zanzibar Infrastructure Tax: ZRA web page USD 1-5 vs the consolidated Act USD 2/4/5/10 — affects `money-tanzania`
  (not edited). (3) Approx USD amounts use the BoT rate of 1 December (TZS 2,681), as the other guides. (4) Flightlink
  safari fare sheet and the WHO page are script-rendered: quotes come from the PDF behind the page and from WebFetch.

### Review fix round (family guide, 2026-12-08)

Editor: Claude (reviewer's editing pass, section 2b; not the writer or the prechecker), one round plus a re-read of the touched items.
Contract: the blind score (7/10) and its 15 findings in `.work/family-scores/tanzania-findings.md`; per-item results in
`.work/family-scores/tanzania-fixes.md`. All 9 booking-critical items are fixed (item 9, the Stay22 base, by the precheck), and all 6 other items are fixed.
Changes: the answer box now gives nights by base, what to book first and two key prices. A new section, "What a family week costs", prices the week for two adults and two children aged 6 to 12 on the 7-day route in February 2027: about USD 8,800 on the ground (USD 2,200 each) and about USD 12,040 with London flights (arithmetic in `review.notes`).
Also new: the health form; the Irish visa fee and the visa on arrival, as in entry-tanzania; and the Serengeti adult concession. The child concession is now scoped to all four parks, as the tariff data lists it. The Seronera fares to 28 February 2027 come before the March 2027 fares, and the Zanzibar flight now uses one-way fares.
Further: tsetse flies, game-drive ages from the safari-tanzania operators, the crater timing from Karatu, Materuni priced from Altezza's page, the Infrastructure Tax amount and a when-to-go paragraph.
Zuri, Kendwa Rocks and Baobab are no longer named in the body, because they sit outside the Stay22 entry's bases. Reader text is about 2,700 words.
`claims.py check` passes. The guide stays `drafted`, with no `factCheckedOn`, for the separate checker.
Assumption for the checker: Kati Kati prices family rooms "according to the room configuration". The budget uses a double tent plus a children's tent at its own-room child rate (25% off).

### English review closed (family guide, 2026-12-08)

Checker: Claude (independent; not the writer, the prechecker or the fixer). Closed by checklist against the 15 findings
of `.work/family-scores/tanzania-findings.md`, each re-read in the current guide. Stage: `english-reviewed`
(`review.status` and the registry row `reviewed`; not published, the guide stays unbuilt until all 15 languages are reviewed).

| # | Kind | Finding | Result |
|---|---|---|---|
| 1 | booking-critical | Answer box: nights by base, book first | fixed |
| 2 | booking-critical | Family budget | fixed (USD 8,800 on the ground; arithmetic re-added: 8,000 + 800 buffer; 12,040 with flights) |
| 3 | booking-critical | Health form | fixed |
| 4 | booking-critical | Visa fee exceptions (US, Irish; on arrival) | fixed |
| 5 | booking-critical | Serengeti concession, child scope | fixed (TANAPA API re-read: child NR row in all four parks) |
| 6 | booking-critical | One-way Zanzibar fare | fixed |
| 7 | booking-critical | Seronera flight before March 2027 | fixed |
| 8 | booking-critical | Zanzibar family hotel over the holidays | fixed |
| 9 | booking-critical | Stay box offered The Z Hotel | fixed (bases Arusha town, Karatu, Central Serengeti) |
| 10 | other | Game-drive ages | fixed |
| 11 | other | When to go with children | fixed |
| 12 | other | Tsetse flies | fixed |
| 13 | other | Crater not a half-day drive | fixed |
| 14 | other | Altezza and Materuni | fixed |
| 15 | other | Voice and length | fixed (about 2,700 words, slightly above the 2,500 target; accepted) |

Result: booking-critical 9 of 9 fixed, other 6 of 6 fixed, none open: **pass**.
Spot-check: 10 random claims added or changed in the fix round, each source opened today (Flightlink 2027-28 sheet,
ZRA Infrastructure Tax, SafariBookings t120772, African Spice Safaris Kati Kati, Auswärtiges Amt, Kayak LON-JRO,
TravelHealthPro children, NASA Earth Observatory, National Geographic, TANAPA concession API): 0 misses.
Photos 1-4 opened (Kendwa, Serengeti vehicles, Changuu tortoise, Jozani colobus): real, location-correct, CC BY-SA.
Stay22 entry passes `test_hotel_links`. Open items carried from the precheck: Kilimanjaro age rests on the 2020
TANAPA brochure; Infrastructure Tax web page vs Act (`money-tanzania`).

## Family guide: translated, reviewed and published (2026-12-08)

`family-tanzania` is public in all 15 languages (stage **public**). Translation: 14 Sonnet agents (two per language,
three countries each), `translation_batch.py` by stable IDs, stamped "Claude". Check: a separate agent per language
read every string against the English, then a seeded 150-string sample (seed 20261208; 0 serious errors left in every
language), then a cross-language pass over about 50 English sentences that were mistranslated in at least one
language (canopy walkway, conservancy and reserve fee, airport transfer without a direction, "N and over" age bands,
"before taxes/flights" as excluding, per person sharing, midday vs dinner, the return-flight ticket). Overlays marked
reviewed, then published with `translation_check.py --mark`; the English and the registry row are `published`;
`first-trip-tanzania` lists the family guide in `related`. Reports: `.work/check/<lang>/report.md` (not committed).
