# Mauritius edition log

## Stage

**translation-reviewed (2026-12-06).** All 20 guides and the country top are reviewed in 14 languages; every guide overlay has status `reviewed` (not `published`). Mauritius remains `hidden` in `site/country-policy.json`. Review below ("Translation review"); the earlier translated-stage notes follow it.

The English edition was accepted on 2026-12-05. Its 20 guides and registry entries retain their existing `published` status, and their `factCheckedOn`, `photosApprovedOn` and `offersCheckedOn` dates are 2026-12-05. See the original [PR #9](https://github.com/YukiIkemori/africa/pull/9) and the independent English review below.

## Family guide (2026-12-08)

Stage: **english-drafted** (family guide only; the rest of the edition is unchanged). Branch `family-mauritius` (local worktree), from `origin/main` 33e51ca.
- New guide `content/mauritius/en/family-mauritius.json` ("Mauritius with children", `kind: planning`), registry `status: drafted`, review `drafted`, no `factCheckedOn`.
  Nine sections: documents per child (passport, one All in One Travel Form each, consent letter per Canada, yellow fever over 1 year,
  tourist fee from 12), health (no malaria, dengue/chikungunya, heat), lagoons and sea safety (beach table), coast and room (Sugar Beach family
  room and kids club, LUX* Belle Mare, Eden Villa, Shandrani kids club), taxis and car seats, days out (Casela Good Morning Safari, La Vanille,
  Île aux Cerfs packages, Chamarel, Ebony Forest, age limits), when to go, a one-week plan (Flic en Flac 3 + Belle Mare 3) and a two-week
  outline (+ Grand Baie and Blue Bay) with a ticket total for a family of four. 5 FAQs, 51 sources, 5 new photos (family-mauritius-1..5).
- `site/stay-picks.json`: `mauritius/family-mauritius` -> `where-to-stay-mauritius`, bases Flic en Flac, Belle Mare, Blue Bay, `after: 3`
  (box after "Choosing the coast and the room"); `_note` sentence added. Checked by a temporary local publish: box after section 4, inline hotel links.
- Open items for the precheck: Mauritius Car Rental's baby-seat price conflicts between its conditions (EUR 5 a day) and home page (no extra
  charge); no Mauritian child-seat law found, none stated; odysseo.mu unreachable (no price given); Casela plain day ticket not published as text;
  La Vanille under-3 rule not stated. Details in the guide's `review.notes`.

### English precheck (family guide, 2026-12-08)

Stage: **english-prechecked** (family guide only). Checker: Claude, a precheck agent that did not write the guide; branch `family-mauritius`
(local worktree, on top of the writer's f9285f0). Claims (`tools/claims.py`, ledger `docs/precheck/mauritius/english-claims.json`):
81 current (ok 66, general 11, unverifiable 4) and 14 resolved (fixed 12, removed 2). Fixes by kind:
- **Wrong fact**: season field (November is in the cyclone season); intro "no coast much more than an hour" (Grand Baie is 1-1.5 h, fare list);
  dengue "all year" (Canada: risk varies by season); Mauritian winter "dry" (only the west coast); Christmas "dearest weeks" (unsourced; now
  busiest, book first); Easter "in April" (28 March 2027); Day 7 "about an hour" -> an hour to an hour and a half, as in belle-mare-and-the-east.
- **Source quality**: Sugar Beach "under-12s stay and eat free" removed with its KAYAK source; hepatitis A attributed to the US CDC (new source).
- **Condition**: Île aux Cerfs booking is compulsory; car seat: conditions EUR 5 a day vs home page "no extra charge", both stated, plus free
  airport delivery for rentals over 10 days; "two seats at most EUR 10 a day".
- **Arithmetic**: ticket total now exact (MUR 25,260); every child band checked for ages 5 and 8.
- **Voice/length**: sea safety limited to France's and the UK's wording (drownings, no-swimming signs); repeated taxi/time detail cut;
  about 2,600 words with intro and answer (from about 2,960).
- **Photo**: family-mauritius-5 shows one ring-tailed lemur, so its alt and caption are now singular.
- Consistency: Casela GMS, La Vanille, Chamarel, Ebony, Île aux Cerfs, SSRBG, airport taxi fares, 48 km/11 km distances and hotel facts
  (Eden Villa 600 m, Shandrani kids club 3-11, LUX* pool) match the published guides. stay-picks bases match where-to-stay exactly; `after: 3`
  is "Choosing the coast and the room".
- Sample: seed 1208, 40 ok claims; 31 quotes found by script; 9 CHECK lines (taxi-fare and MRA PDFs, car-rental conditions) confirmed by hand;
  0 misses. No separate recheck worker was available.
- Hard-to-translate sentences rewritten: the consent-letter sentence (Mauritius publishes no rule; Canada recommends one); the car-seat sentence
  ("although its home page lists ... no extra charge"). Check both in every language.
- Unverifiable / open for the reviewer: metservice.intnet.mu (503 / reset, 2026-12-08) for the 2026-27 outlook and the 1 November-15 May
  season dates (same wording as the fact-checked health and best-time guides); Odysseo hours and price (odysseo.mu unreachable; described from
  mauritiusnow only); Casela plain day ticket not published as text; no Mauritian child-seat law or minors' document rule found (none stated).

### Review fix round (2026-12-08, family guide)

Editor: Claude, a fix agent that neither wrote nor prechecked the guide; branch `family-mauritius` (local worktree). Contract: the blind score (7.5/10) list `.work/family-scores/mauritius-findings.md`; results per item in `.work/family-scores/mauritius-fixes.md`. One edit round plus a re-read of the touched items. Booking-critical 7 of 7 fixed: an all-in family budget for the one-week plan (two adults, children 5 and 8: about MUR 130,700 on a budget and MUR 211,800 at mid-range before flights; two rooms per level because no base pick publishes a dated rate for a room for four), second-week costs for four, age bands (Casela no under-4 price, Île aux Cerfs child rate 3-9 only, catamaran infants 1-4 free and no child fare from 5), the two Île aux Cerfs packages described and Day 5 moved to a weekend, LUX* Belle Mare from its own pages (Studio 17 12-17), Eden Villa and Veranda Belle Mare, a 96-word answer box with the booking order. Other 7 of 8 fixed (88%): car-seat wording, repeats and two FAQs cut, Pamplemousses and the Blue Bay boat described, a two-week day plan with OSRM moves, operator attributions, the fresh-water line, the flight and children's food. Open: PLAY kids-club ages (no LUX* page states them), whether under-4s ride Casela's jeep, where to buy nappies and formula (no official or operator page), Odysseo hours and price. Claims ledger 96 claims, 0 problems. About 2,750 words. Not marked reviewed.

### English review closed (family guide, 2026-12-08)

Stage: **english-reviewed** (family guide only). Checker: Claude, a fresh agent that did not write, precheck or fix the guide; closed by checklist against `.work/family-scores/mauritius-findings.md` (no re-score). `review.status` and registry `status` = `reviewed`; the guide stays unbuilt until its 14 translations are reviewed.

| # | Kind | Result |
|---|---|---|
| 1 all-in family budget | booking-critical | fixed (two rooms per level: no base pick publishes a rate for a room for four; arithmetic re-done, totals match) |
| 2 second-week costs | booking-critical | fixed |
| 3 age bands | booking-critical | closed with note (Casela under-4 and Île aux Cerfs under-3 unpublished, said in the text; catamaran infants 1-4 free) |
| 4 Île aux Cerfs packages | booking-critical | fixed (contents of both; Day 5 on a weekend) |
| 5 resort policy from KAYAK | booking-critical | fixed (sentence gone; Sunlife fact sheet only) |
| 6 east-coast picks | booking-critical | closed with note: this close added "LUX* publishes no age range for it" and attributed the lifeguard hours to Mr & Mrs Smith (LUX*'s pages give neither) |
| 7 answer box | booking-critical | fixed (96 words, plan and booking order) |
| 8 airport drive time | other | fixed |
| 9 car seats | other | fixed |
| 10 repeats and length | other | fixed |
| 11 two sights described | other | fixed (Odysseo one line, site unreachable) |
| 12 flight, baby supplies, food | other | open in part: no official or operator page for nappies and formula |
| 13 second week | other | fixed |
| 14 operator rules attributed | other | fixed |
| 15 fresh water, demand phrase | other | fixed |

Booking-critical 7 of 7 closed; other 7 of 8 fixed (88%): **pass**. Spot-check: 10 random claims added or changed by the fix round re-opened (passport office, time zone, OSRM legs, Île aux Cerfs weekend package, winter shelter, taxi-fare PDF, Sunset Garden menu, Karlos child price, MRA customs rates, Casela FMD notice): 0 misses. Photos: all 5 opened, location-correct. Claims ledger 97 claims, 0 problems.

## Translation review (2026-12-06, independent reviewer)

Reviewer: Claude (project thread), with fresh workers who neither translated nor fixed the language they checked.
Branch `claude/mauritius-translation-review` from Codex's `codex/mauritius-translation` (draft PR #32), with `main` merged.
Rules: skill `africavela-review-translation` 3b (150 long strings per language; pass = at most 5 rows with a real error
and at most 1 booking-critical) and the project brief `10-translation-check-prompt.md`. Sources notes were not re-read.

Steps:
1. Mechanical: `translation_check.py mauritius` 0 ERROR (1,071 warnings, the translator's documented set); `translation_qa.py`
   short 0 in every language, register and other-language candidates unchanged from the translator's list; pt has no tu forms;
   every description at most 170 characters.
2. Sample 1, seed **30127**: 150 long strings + 30 short items per language, plus a watch packet of 212 strings per language
   with the risky phrases from the South Africa and Kenya watchlists (not counted in the acceptance figure).
3. Cross-language check 1: the 37 English phrases misread in sample 1 (127 strings) in all 14 languages.
4. Full independent read of every string (5 guide groups per language): pt and fi (failed sample 1); cs, hu and ro as the
   native read-through the brief asks for after a pass.
5. Cross-language check 2: 85 further English phrases found in steps 3-4 (121 strings) in all 14 languages, plus term clean-ups.
6. Sample 2, seed **81206**, with new workers: pt and fi (failed sample 1) and cs, hu and ro (more than 100 strings changed after
   sample 1). The other nine languages changed in 24-70 strings after their pass and keep the sample-1 result.

| Lang | Sample 30127: real / booking (short /30) | Watch errors | Cross 1 / Cross 2 fixed | Full read fixed | Sample 81206: real / booking | Result |
|---|---|---:|---|---:|---|---|
| de | 2 / 1 (0) | 4 | 12 / 27 | - | - | pass |
| fr | 2 / 0 (2) | 2 | 6 / 18 | - | - | pass |
| it | 1 / 1 (0) | 5 | 8 / 32 | - | - | pass |
| es | 3 / 1 (0) | 7 | 11 / 36 | - | - | pass |
| sv | 2 / 0 (1) | 10 | 8 / 62 | - | - | pass |
| nl | 3 / 0 (0) | 11 | 13 / 22 | - | - | pass |
| da | 3 / 1 (0) | 11 | 17 / 29 | - | - | pass |
| no | 4 / 0 (1, booking) | 3 | 19 / 41 | - | - | pass |
| fi | 4 / **2** (0) | 10 | 27 / 12 | 108 | 1 / 0 | fail, then pass |
| pl | 4 / 0 (0) | 1 | 19 / 17 | - | - | pass |
| pt | 3 / **2** (0) | 9 | 15 / 21 | 40 | 1 / 0 | fail, then pass |
| cs | 3 / 1 (2) | 5 | 20 / 16 | 181 (read-through) | 1 / 0 | pass |
| hu | 2 / 1 (0) | 1 | 16 / 31 | 149 (read-through) | 2 / 0 | pass |
| ro | 4 / 1 (0) | 8 | 20 / 25 | 143 (read-through) | 1 / 0 | pass |

Notes: no counted 0 booking rows in sample 1 because Norwegian "før X" after a price reads as "excluding"; all 12 such
strings were rewritten to "uten X" anyway (counting them would have made no 6/2, a fail). pt also unified the country name
(Maurícias -> Maurícia, 47 strings). Several languages unified Flat Island to Île Plate and fixed species and term names.
Misread patterns: `docs/editions/mauritius-translation-watchlist.md`.

### English points settled after the review (2026-12-06)

Fixed in the English and all 14 translations (guides' `modifiedAt` and overlays' `sourceModifiedAt` 2026-12-06), then checked
by a separate agent against the sources (all confirmed, translations ok):
- `health-and-safety-mauritius#sections[5].paragraphs[2]`: Mauritius **requires** the yellow-fever certificate (was "asks for"),
  as in `entry-mauritius`. Source: Government of Mauritius health advice, "A yellow fever vaccination certificate is required for
  travellers over 1 year of age coming from infected areas".
- `transport-mauritius#sections[2].paragraphs[1]` and `#sources[25].supports`: for a hire of more than 10 days Mauritius Car Rental
  waives **both** the airport (EUR 15 each way) and the hotel (EUR 10) delivery fee ("For rental beyond 10 days, delivery and
  recovery are free at the airport or at your hotel or private accommodation", checked 2026-12-06). The review had first read it
  as the hotel fee only; the translations now waive both.
- `le-morne#intro`: "Inside the reef the lagoon is pale and shallow; outside it, the open ocean breaks on the reef" (ION Club, Le Morne Kite School).
- `mauritius-trip-cost#sections[3].paragraphs[3]`: "about MUR 80,800 for two with the 10%, which is MUR 21,300 less than with the car"
  ((92,700 - 29,400 + 10,100) x 1.1 = 80,740; 102,100 - 80,800 = 21,300).
- Checker false positives that force stiff wording: "Days 2 and 3, EUR 72" (belle-mare), "on Day 2, and MUR 325" and
  "Days 1 and 3" (mauritius-7-days), "route 82 and MUR 82" (grand-baie): `translation_currency.py` reads the day or route
  numbers as amounts; "MUR 2 million" must keep "MUR" before the number in cs, hu and ro.

## Translation

- English starting point: `3924055bcd15c353d6dd52a1dc173d20666a484e` on `origin/main`, the independent review merge from [PR #30](https://github.com/YukiIkemori/africa/pull/30). The English history below also records PR #9.
- Translation branch: `codex/mauritius-translation`. Delivery: [draft PR #32](https://github.com/YukiIkemori/africa/pull/32) targeting `main`.
- Completed languages: de, fr, it, es, sv, nl, da, no, fi, pl, pt, cs, hu, ro. Check results and dispositions are recorded below.

### Completed language checks

| Language | Guides + country top | Number patches | ERROR | WARNING | QA short / register / other language |
| --- | --- | ---: | ---: | ---: | --- |
| de | 20/20 + country top | 0 | 0 | 90 | 0 / 15 / 5 |
| fr | 20/20 + country top | 0 | 0 | 86 | 0 / 1 / 3 |
| it | 20/20 + country top | 0 | 0 | 109 | 0 / 1 / 11 |
| es | 20/20 + country top | 0 | 0 | 65 | 0 / 15 / 0 |
| sv | 20/20 + country top | 1 | 0 | 43 | 0 / 0 / 2 |
| nl | 20/20 + country top | 0 | 0 | 82 | 0 / 2 / 14 |
| da | 20/20 + country top | 355 | 0 | 26 | 0 / 99 / 2 |
| no | 20/20 + country top | 0 | 0 | 58 | 0 / 4 / 2 |
| fi | 20/20 + country top | 0 | 0 | 78 | 0 / 0 / 2 |
| pl | 20/20 + country top | 0 | 0 | 69 | 0 / 0 / 3 |
| pt | 20/20 + country top | 0 | 0 | 112 | 0 / 0 / 9 |
| cs | 20/20 + country top | 0 | 0 | 109 | 0 / 0 / 7 |
| hu | 20/20 + country top | 0 | 0 | 59 | 0 / 197 / 4 |
| ro | 20/20 + country top | 0 | 0 | 87 | 0 / 16 / 16 |

**de.** All 3,745 stable IDs present. Country description 166 characters. Retranslated the five short candidates. The checker warnings cover 50 alternative limitation expressions (“verboten”, “weder … noch”, “freiwillig” or “statt”, and the official “Adults Only” listing), 39 numeric formatting or word-to-digit differences (“four-star” and “4-Sterne”, or “noon” and “12:00”), and one use of the operator's two quoted English tour names in `flic-en-flac-and-the-west#sources[45].supports`. The 15 register candidates are French proper names with “du”, such as Rivière du Rempart and L’Aventure du Sucre. The five language candidates are venue, menu and stop names and original French newspaper titles, including `festivals-and-events-mauritius#sources[42,44].label`. Matched the stable IDs for the advisories, yellow-fever age/countries/transit, the travel form, admissions and passports, room occupancy and night counts, booking deadlines, 24-hour and weekday/Sunday schedule differences, accident and swimming precautions, undirected transfers, round-trip fares and totals. The budget lines are “Posten” and the Rodrigues round-trip is “Hin- und Rückflug”.

**fr.** All 3,745 stable IDs present. Country description 164 characters. Checked that “only” applies to the adults-only hotel policy in `belle-mare-and-the-east#sources[45].supports` and made “non-drivers” explicit in `chamarel-and-black-river-gorges#food[2].mealPlan`. Remaining warnings reflect the translated cues “réservé aux adultes”, “en supplément”, “limitez-vous”, “gratuité”, “interdiction”, “exemption” and “facultatif”; leading zeros, 24-hour trading and intervals written as 1 h 15 or 1 h 30; and the operator's two quoted English tour names in `flic-en-flac-and-the-west#sources[45].supports`. The register hit in `first-trip-mauritius#intro` is the noun “ton” in “le ton”. The three language candidates are French prose: the Medine rainfall in `flic-en-flac-and-the-west#sources[19].supports`, the dish photo in `food-mauritius#photos.food-mauritius-3.alt`, and the drives in `mauritius-7-days#sources[51].supports`. Matched the stable IDs for government advisory scope, travel form and yellow-fever conditions, per-person and two-person prices, return fares, booking sequence and latest departures, stay lengths, undirected airport transfers, cyclone and swimming precautions, and timetable day restrictions.

**it.** All 3,745 stable IDs present. Country description 170 characters. Short candidates 0. The single register candidate in `transport-mauritius#sections[2].paragraphs[1]` is a vehicle/company description; reader address is voi. The 11 language candidates are Italian with venue names and quoted French source titles/terms. The checker warnings include 24-hour times and precision in rendering “quarter past” as 14:15, dates with explicit years, “24 ore su 24” and “7 giorni su 7”, limits such as “limitatevi” and “a parte”, and the original tour names in `flic-en-flac-and-the-west#sources[45].supports`. Matched the stable IDs for advisory scope, ticket/passport terminology, double occupancy and individual prices, return fares, booking order, last departures, number of nights and budgets, direction-neutral airport transfers, travel form, yellow-fever conditions and transit, night-time/cyclone/swimming rules and weekday/Sunday schedules.

**es.** All 3,745 stable IDs present. Country description 168 characters. The numeric warnings are IVA/IV and VIH/VI (Roman-numeral false positives), added zeros in 24-hour times and translating “quarter past” precisely as a 14:15 deadline in `port-louis#sections[4].bullets[4]`. The other warnings include plain-language forms of “excluded”, “unavailable” and “prohibited”, the hotel's original “Adults Only” name, and the two official English tour names in `flic-en-flac-and-the-west#sources[45].supports`. Register candidates are subordinate subjunctives such as “pídele que organice” and the noun “cruce”. Direct address uses tú. Matched the stable IDs for advisory scope, admission and passports, fares and currency, booking/minimum times and nights, transfer direction, permitted watching and swimming, travel form, yellow-fever age/countries/connections and the weekday/Sunday timetables. Examples: `entry-mauritius#sections[2].paragraphs[0]` and `#sections[3].paragraphs[1]`, `festivals-and-events-mauritius#sections[2].paragraphs[1]`, `transport-mauritius#sections[4].paragraphs[2]`, and `mauritius-trip-cost#answer`.

**sv.** All 3,745 stable IDs present. Country description 162 characters. Corrected three plural forms to du or an impersonal phrase. The two language candidates, `festivals-and-events-mauritius#sources[42,44].label`, are quoted French newspaper titles. Remaining warnings include limitations expressed with “utan”, “enbart” and “frivillig”, 12-to-24-hour clock conversions, years repeated to give each historical date unambiguously, and quoted official English tour names in `flic-en-flac-and-the-west#sources[45].supports`. Matched advisory scope, park admission passes and passports, rates for one versus two people, return fares, appointment order and limits, nights, airport-transfer direction, swimming/cyclone/night precautions, form, yellow-fever age and countries/connections, Sunday and weekday timetables and high-value MUR totals against the stable IDs.

**nl.** All 3,745 stable IDs present. Country description 161 characters. Short candidates resolved before application. The two register hits are cyclone warning class “Klasse IV” in `best-time-mauritius#sections[3].paragraphs[1]` and `health-and-safety-mauritius#sections[1].paragraphs[1]`. The 14 language hits are Dutch prose with shared words or names, two original French newspaper titles (`festivals-and-events-mauritius#sources[42,44].label`) and official English operator names (`flic-en-flac-and-the-west#sources[45].supports`). The mechanical warnings include 24-hour renderings of “noon” and leading zeros on times, and contextual limitations such as “verboden”, “hoogstens” and “vrijwillig”. Verified the night-walking restriction and bathing bans in `health-and-safety-mauritius#sections[4].paragraphs[1]` and `#faqs[3].a`, the weekday-only route 215 interval and Sunday caveat in `transport-mauritius#sections[4].paragraphs[2]`, the national advisories in `port-louis#sections[7].paragraphs[0]`, and the full yellow-fever list, age, transit and form in `entry-mauritius#sections[2].paragraphs[0]` and `#sections[3].paragraphs[1]`. Also matched admission passes, return fares, sequence and deadlines, room occupancy and stay lengths, direction-neutral airport transfers, and the large MUR totals against the English stable IDs. The section identifier (3.1) in `le-morne#sources[1].supports` retains the source punctuation. Clarified room-only tariffs as “alleen de kamer” in the festival, solo, money and 10-day guides.

**da.** All 3,745 stable IDs present. The numeric warnings are implicit years made explicit in the festival dates and weather figures, “noon” as 12.00 and a quarter hour as 15 minutes. Limitation warnings include “undtagen”, “frivillige” and the official “Adults Only” accommodation label. The two English operator tours in `flic-en-flac-and-the-west#sources[45].supports` retain their names. The register candidates are the preposition “i” at the start of a sentence or label, and the Roman numeral in cyclone class I. Reworked direct plural forms to du or an impersonal form. The language candidates are the original French newspaper titles in `festivals-and-events-mauritius#sources[42,44].label`. Checked the advisory scope, admissions and passports, one- and two-person prices, booking order and deadlines, number of nights, undirected airport transfers, return fares, large totals, time windows and days, night/cyclone/swimming, form and yellow-fever age, country list and transit against the source stable IDs. Used 14:30 for the affected clock deadlines and kept the source's section identifier (3.1) in `le-morne#sources[1].supports`.

**no.** All 3,745 stable IDs present. Country description 162 characters. Direct address is du. The four register candidates are third-person possessive “deres” in `blue-bay-and-mahebourg#sections[6].paragraphs[2]`, `le-morne#sections[0].paragraphs[0]`, `mauritius-10-days#sections[5].paragraphs[0]` and `mauritius-7-days#sections[2].paragraphs[0]`. The two language candidates are the French Le Mauricien headlines in `festivals-and-events-mauritius#sources[42,44].label`. The three English-word warnings preserve the institution and UNESCO programme in `chamarel-and-black-river-gorges#sources[17].supports`, two operator tour names in `flic-en-flac-and-the-west#sources[45].supports` and menu names in `mauritius-trip-cost#sources[18].supports`. Other warnings cover “1800-tallet” for nineteenth century, leading zeros, the repeated year specifying both festival dates, and limits expressed as “forbud”, “stengt”, “frivillig”, “utenom”, “forbeholdt voksne” or “kommer i tillegg”. Compared advisory scope (“gir mer omfattende råd”), admission versus passport, two-person totals versus per-person rates, airport-transfer direction, return fares, booking order and deadlines (“senest”), nights, time and weekday/Sunday conditions, swimming and night/cyclone precautions, the travel form, and yellow-fever age/countries/transit at the source stable IDs. Used nonbreaking thousands spaces and decimal commas. The undirected airport transfer in `solo-female-travel-mauritius#searchIntent` is “flyplasstransport”.

**fi.** All 3,745 stable IDs present. Country description 160 characters. Address is informal singular. The numeric warnings include leading zeroes and the 24-hour equivalents of noon and afternoon times. Limitation warnings cover Finnish cues such as “maksuton”, “vain”, “kielletty”, “ei sisälly” and quoted hotel terms. Operator tour names in `flic-en-flac-and-the-west#sources[45].supports` and menu names in `mauritius-trip-cost#sources[18].supports` retain the source wording. Checked the stable IDs for advisory scope, admissions versus passports, one- and two-person prices, undirected airport transfers, return fares, booking order and latest times, nights, hours and weekday/Sunday conditions, entry forms, yellow-fever age/countries/transit, and night, cyclone and swimming precautions. For the guide tariffs in `grand-baie-and-the-north#sources[21].supports`, kept the age boundary attributed to each table and stated the group size separately from the per-person rate. The two other-language candidates are Finnish route summaries with many place names, in `festivals-and-events-mauritius#sources[53].supports` and `mauritius-trip-cost#sources[26].supports`. The yellow-fever certificate starts being valid ten days after the vaccination date in `entry-mauritius#sources[14].supports`.

**pl.** All 3,745 stable IDs present. Country description 162 characters. Direct address uses ty. Retranslated five short candidates in the Chamarel food note, the festival and Le Morne headings, and two Port Louis captions. The 27 numeric warnings include 24-hour clock formats, decimal equivalents for fractional hours, a repeated shared year, local century notation and reusing route number 82 where the English uses a pronoun. The 40 limitation warnings include the equivalents “wstęp wzbroniony”, “bezpłatnie”, “wyłącznie”, “nie obejmuje”, and the operator's “Adults Only” listings. Two English-word warnings preserve official boat tours in `flic-en-flac-and-the-west#sources[45].supports` and menu item names in `mauritius-trip-cost#sources[18].supports`. The three other-language candidates are Polish, with hotel names in `mauritius-trip-cost#sections[1].paragraphs[1]` and strings dominated by place names in `mauritius-trip-cost#sources[26].supports` and `transport-mauritius#sources[31].supports`. Stable-ID checks covered the scope of advisory advice, admissions and passports, individual and two-person pricing, return fares, booking order and limits, nights, local clocks and weekday/Sunday departures, undirected airport transfers (“transfer lotniskowy”), swimming/night/cyclone precautions, the travel form, and yellow-fever age, countries and transit conditions.

**pt.** All 3,745 stable IDs present. Country description 166 characters. European Portuguese uses third-person singular address forms, with “autocarro”, “comboio”, “telemóvel”, “pequeno-almoço”, “aluguer” and “alojamento” checked against Brazilian variants. The guide uses decimal commas and nonbreaking thousands spaces when grouping is needed. The 60 numeric warnings include IV/VI detected within IVA/VIH, leading zeros in 24-hour times, and explicit time and capacity forms. The 51 limitation warnings use wording such as “encerrado ao público”, “proibido”, “exclusiva”, “pouco prático”, “nada incluído” and original “Adults Only” listings. Under `mauritius-trip-cost#sources[18].supports`, quoted Chinese Garden dish names keep the English menu wording. Other-language hits include the original Le Mauricien headlines in `festivals-and-events-mauritius#sources[42,44].label`, official names and translated notes dominated by place names, including `port-louis#sources[7].supports` and `transport-mauritius#sources[31].supports`, and `le-morne#sources[51].supports`. Confirmed advisory scope, admission and passport vocabulary, return fares, occupancy and nights, booking deadlines, undirected airport transfers (“transfer aeroportuário”), per-person and two-person prices, local time and weekday/Sunday conditions, entry form and yellow-fever age/countries/transit, and the night/cyclone/swimming rules by stable ID.

**cs.** All 3,745 stable IDs present. Country description 168 characters and all guide descriptions at most 170 characters. Retranslated eight short candidates. Reader address uses vy. The 16 numeric warnings include local 24-hour clocks, source quantities made explicit, and decade notation. Kept the latest Le Morne departure at 14:30 and the document section number (3.1). The 91 limitation warnings include “výhradně”, “uzavřeno”, “zákaz”, “není zahrnuto”, and original “Adults Only” listings. Rephrased two demonstratives that the register scan had matched in `health-and-safety-mauritius#sections[5].paragraphs[1]` and `money-mauritius#sections[4].paragraphs[4]`. The two English-word warnings are names of tours in `flic-en-flac-and-the-west#sources[45].supports` and dishes in `mauritius-trip-cost#sources[18].supports`. Other-language hits are Czech strings dominated by names, e.g. `le-morne#sources[51].supports`, `mauritius-trip-cost#sources[21].supports`, and the hotel table in `mauritius-trip-cost#sections[1].paragraphs[1]`. Checked source stable IDs for the scope of government advice, admissions and passports, room occupancy and number of nights, booking and timetable limits, one-person prices versus two-person totals, return fares, airport-transfer direction and the safety and entry conditions, including the yellow-fever age, list and transit wording.

**hu.** All 3,745 stable IDs present. Country description 154 characters. Reader address uses Ön and the corresponding third-person verb forms. “Double room” is rendered as “kétszemélyes szoba”. Register candidates match currency codes and names such as USD and Road, ordinary words such as “majd”, “negyed”, “szakasz” and “szabad”, or third-person verbs such as “halad”. Rephrased nine “lásd” references in the formal register and retranslated the short candidates. Other-language candidates contain many place names, such as the road distances in `festivals-and-events-mauritius#sources[53].supports`, `mauritius-10-days#sources[66].supports` and `mauritius-trip-cost#sources[26].supports`, and bus stops in `le-morne#sources[51].supports`. The 20 numeric warnings include local clock notation, equivalents of English fractional hours, and repeated years that qualify individual dates. The 39 limitation warnings include “tilos”, “ingyenes”, “csak”, “térítésmentes”, and official booking-list names. Checked government advisory scope, passports versus admissions, return fares, booking order and closing deadlines, nights and room occupancy, schedules on weekdays and Sundays, direction-neutral airport transfers, per-person versus two-person totals, night/swimming/cyclone precautions, and the travel form and yellow-fever age/countries/transit by stable ID. Kept the Le Morne document's section number (3.1).

**ro.** All 3,745 stable IDs present. Country description 170 characters. Uses dumneavoastră and polite forms. The 29 numeric warnings include leading zeros in 24-hour clocks, years repeated to qualify each date, and the source's round-the-clock hotline rendered as “24 de ore din 24”. Kept the document section number (3.1). The 56 limitation warnings include “doar”, “fără”, “închis”, “interzis” and the original “Adults Only” labels, with language-specific wording for uninterrupted and excluded services. The register candidates include third-person present forms “pleacă” for boats and trains, “urcă” for trails and guided trips, “urmează” for the sequence of roads in `mauritius-7-days#sections[1].paragraphs[2]`, “intră” for cost items in `money-mauritius#faqs[8].a`, and “schimbă” for the bank in `money-mauritius#sections[0].paragraphs[1]`. The two English-word warnings are the institution and UNESCO programme names in `chamarel-and-black-river-gorges#sources[17].supports` and official tour names in `flic-en-flac-and-the-west#sources[45].supports`. Other-language candidates include Romanian route summaries dominated by place names in `grand-baie-and-the-north#sources[32].supports` and `solo-female-travel-mauritius#sources[18].supports`, and French menu item names from the operator in `mauritius-trip-cost#sources[46].supports`. Checked advisory scope, admission and passport terms, nights and occupancy, prior booking and latest times, return fares, country-specific number formatting, per-person and two-person prices, direction-neutral transfers, night, swimming and cyclone precautions, the travel form and the yellow-fever age, list and connection wording by stable ID.

### Combined translation checks

All 14 languages match the 3,745 stable IDs in the English guides and country top. The country descriptions are within the 170-character limit (de 166, fr 164, it 170, es 168, sv 162, nl 161, da 152, no 162, fi 160, pl 162, pt 166, cs 168, hu 154, ro 170). The checks returned 0 errors, 1,073 documented warnings and 0 short QA candidates. The 350 register candidates and 80 other-language candidates are accounted for above.

The cross-language comparison paired the English and each translation by stable IDs. Checked Port Louis advisory scope, the distinction between venue admissions and passports, return fares, booking order and deadlines, nights and occupancy, per-person prices and two-person totals, local number and currency notation, transfers without a stated direction, night and swimming precautions, cyclone restrictions, and entry conditions. Specifically matched the yellow-fever age and country list and transit wording in `entry-mauritius#sections[3].paragraphs[1]`, the form in `entry-mauritius#sections[2].paragraphs[0]`, weekday and Sunday schedules in `transport-mauritius#sections[4].paragraphs[2]`, and MUR 516,600 and MUR 77,500 per person in `mauritius-trip-cost#answer`.

Combined QA found 13 identical strings across languages. Five matches are the shared Kot Nou address in Italian, Dutch, Norwegian, Polish and Romanian. Four Swedish/Danish matches are a Port Louis food location, one list of bases and two itinerary headings. One Norwegian/Swedish match is the caption of the bus on St Jean Road. The three Portuguese matches with French or Italian are place-name lists with the same valid conjunction. The retained strings are correct in each language.

Local generation and validation passed with 489 pages and zero indexable pages. The repository unit suite ran 346 tests with no failures and one skipped test. The original English content and country policy match the starting commit.

### English source questions

- `transport-mauritius.json#sections[0].paragraphs[2]` says a pre-booked transfer is cheaper than the taxi counter. Its examples to Blue Bay and Mahébourg (EUR 40, about MUR 2,100) and Port Louis (EUR 55, about MUR 2,900) exceed the counter fares in the preceding paragraph (MUR 1,000 and MUR 2,500). `solo-female-travel-mauritius.json` already distinguishes the Blue Bay case.
- `entry-mauritius.json#sections[2].paragraphs[0]`, `#faqs[3].a` and `first-trip-mauritius.json#sections[4].paragraphs[1]` mention a paper form at the gate alongside showing a QR code. The entry guide's `#sources[4].supports` and `#sources[12].supports` describe the digital form and paper alternative respectively, without confirming how a passenger who uses paper shows a QR code.
- `entry-mauritius.json#intro` describes a stay in the Democratic Republic of the Congo or South Sudan. `#sections[3].paragraphs[0]` covers travel from either country and transit as well as a stay.
- `health-and-safety-mauritius.json#faqs[4].a` says “and their neighbours” after naming five South American countries for yellow fever. The list in `#sources[20].supports` and `entry-mauritius.json#sections[3].paragraphs[1]` is specific and does not include every neighbour.
- `entry-mauritius.json#sections[6].paragraphs[1]` and `transport-mauritius.json#sections[7].paragraphs[1]` tell readers to carry a passport on flights to Rodrigues. The German advisory summarized in `entry-mauritius.json#sources[12].supports` also accepts a German identity card, and the travel-advice summary in `transport-mauritius.json#sources[19].supports` lists a passport or identity card.
- `transport-mauritius.json#sections[1].bullets[6]` gives about 56 km for Blue Bay to Le Morne. The OSRM notes in `#sources[31].supports` give 56.2 km from Le Morne to Blue Bay and 59.3 km the other way.
- `first-trip-mauritius.json#sections[4].paragraphs[1]` and `#sources[32].supports` use “more than MUR 500,000” for the customs declaration threshold, while the German advisory summary in `#sources[17].supports` uses “from MUR 500,000”.
- `solo-female-travel-mauritius.json#sections[9].paragraphs[1]` applies the same 72-hour limit to PEP and emergency contraception and says neither works after that. `#sources[43].supports` gives 72 hours without distinguishing the medications or establishing that broader efficacy claim.
- `mauritius-trip-cost.json#sections[1].paragraphs[1]` lists lunch and dinner under meals added for Veranda and LUX*, whereas `#sections[2].paragraphs[1]` includes the Grand Baie café breakfasts in the model. The transfer source summary in `#sources[49].supports` specifies journeys from the airport or between hotels, while `#sections[3].paragraphs[2]` budgets a journey to the airport.
- `mauritius-7-days.json#sections[6].paragraphs[1]` appears to reverse the Port Louis condition: `#sections[3].paragraphs[2]` advises visiting on the way to the airport if the visit moves to day 7. `#sources[46].supports` retains the source’s 2% figure for Black River Gorges as an attribution; the English acceptance above removed the figure from the guide copy.
- `best-time-mauritius.json#sources[3].supports` and `#sources[12].supports` express numbers of rainy days by month. The date checker interprets “10 to 13 September” and “17 to 18 July” as calendar dates. Source summaries use an explicit monthly rain-day count with compact month periods. This preserves the meaning and passes the checker.
- `le-morne.json#sources[1].supports` places section 2 next to its length of 760 m and difficulty grade 3 next to the 260 m altitude. The checker originally parsed these as 2,760 m and 3,260 m. The checker now separates these facts without changing the guide text. A second checker fix distinguishes “B&Bs” in `where-to-stay-mauritius.json#sections[8].paragraphs[0]` and `#sources[37].supports` from the boliviano symbol “Bs”. Both cases have regression tests. The repository suite ran 346 tests with no failures and one skip.
- `le-morne.json#sources[38].supports` describes EUR 1,500 for a maximum of four passengers and EUR 375 for each additional passenger. The reader guidance in `#sections[4].paragraphs[3]` preserves the four-passenger capacity. The rate PDF access restriction is already recorded below.
- `port-louis.json#sections[5].paragraphs[3]` gives the 190 shuttle frequency without the weekday condition in `#sources[26].supports` and `transport-mauritius.json#sections[4].paragraphs[2]`.
- `blue-bay-and-mahebourg.json#sections[6].paragraphs[2]` describes room rates as coming from the lodging sites. The USD 127 reference in `#sources[22].supports` is a KAYAK quote with no stated meal plan, while Chantauvent’s own pricing in `#sources[43].supports` specifies breakfast and gives rates in rupees.
- `belle-mare-and-the-east.json#sections[3].paragraphs[0]` sends kayakers upriver, while `#sources[11].supports` describes paddling downriver. `#food[4].description` names the weekday package for a shellfish allergy while the grill menu also includes shellfish and the recorded source does not address cross-contact.

- `grand-baie-and-the-north.json#sections[3].paragraphs[3]` and `#sources[29].supports` place age 12 in both the adult and child price bands at Domaine de Labourdonnais. `food-mauritius.json#sections[3].paragraphs[4]` lists the five-rum tasting at the age-12-and-over price, while the Grand Baie source note states that minors are not served rum. Confirm the tariff boundary and distinguish the ticket tariff from tasting eligibility.
- `flic-en-flac-and-the-west.json#sources[26].supports` lists a May–October tour window of 09:30–12:30. The visitor guidance in `#sections[3].paragraphs[0]` gives noon as the limit on watching, and `#sections[3].paragraphs[3]` recommends the first departure. The source summary does not establish whether the half hour after noon is for the return journey.

- `grand-baie-and-the-north.json#sections[2].paragraphs[0]` places Coin de Mire about 4 km offshore, while `mauritius-10-days.json#sources[44].supports` gives about five miles (8 km) off the north coast. The two statements do not specify a common measuring point.
- The English and French tariff tables summarized in `grand-baie-and-the-north.json#sources[21].supports` differ on whether a 12-year-old is entitled to a free authorised guide. The translation keeps the two variants attributed to their respective tables.
- `where-to-stay-mauritius.json#sections[0].paragraphs[1]` describes the figures as the hotels’ own rates. Several source notes, including `#sources[1].supports`, give KAYAK listings that include unspecified fees. The source summaries do not establish whether those fees overlap with the tourist fee added separately in the guide.

- `chamarel-and-black-river-gorges.json#sections[5].paragraphs[2]` can read as one bottle of water per person. The itemized tariffs in `#sources[12].supports` and `#sources[15].supports` support one shared bottle and one soft drink per person. That combination reproduces both MUR 495 at Le Chamarel Restaurant and the MUR 2,050 total with two curries at L’Alchimiste.
- `flic-en-flac-and-the-west.json#sections[8].paragraphs[0]` gives shared costs for the room, car and SIM within the budget for two, then says “Prices in this list are per person unless stated.” The sentence appears to apply to the meal prices at the end of the paragraph. The scope should be made explicit in the source.
- `belle-mare-and-the-east.json#sections[5].bullets[4]` includes a 10% service charge in the dinner budget, while `#sources[43].supports` describes the charge as discretionary.
- `festivals-and-events-mauritius.json#sections[2].paragraphs[4]` says “about MUR 1,700 each for two fish curries”. The menu in `#sources[52].supports` gives MUR 850 per curry and the paragraph totals two dinners at MUR 3,400, so “each” refers to each dinner for two.

## English acceptance (2026-12-05, independent acceptor)

Closed by checklist, not by re-scoring (Yuki, 2026-12-05): no new blind scorer. Method: five fact-check packets in
parallel (4 guides each; entry, health and safety, solo female, money, transport, first trip and Port Louis at the
highest effort) against the official pages; a cross-guide sweep of every shared fact and number; every photo opened
and all 108 Commons records re-read (licence, author, SHA1). Mechanical gate: `edition_lint` 0 errors,
`article_check` clean, build and `validate.py` OK, unit tests OK. `origin/main` merged (official-sources: Mauritius
and Namibia rows both kept).

Fixes (12): Ferney 5 km trail 1-1.5 h (blue-bay); route 215 every 30 minutes on weekdays only, no Sunday times
(transport, port-louis); a pre-booked transfer is dearer than the counter to Blue Bay (solo-female); Black River
Gorges "2% of the island" removed (7-days; 6,574 ha is about 3.5%); Blue Bay meals RO / BB / RO (where-to-stay);
festival table in date order; trip-cost `costSummary.midPerPerson` 76,700 -> 77,500 with "about MUR 77,500 each" in
the answer (validate's cost-summary check would have blocked publishing); rum distillery MUR 800 per adult in the
food sample day; Wapalapam in Le Morne (10-days); yellow-fever age wording aligned (entry); banknote photo
`money-mauritius-5` removed from money (the photo licence does not cover the note design; 5 photos remain).

Left as is (minor, from the photo check): saturated heroes of 10-days and le-morne; weak catamaran photo
trip-cost-4; best-time-7 caption "at Le Morne" (Commons says Rivière Noire District); two Jummah Mosque photos in
port-louis; caption full stops differ by guide. Not re-read today: mauritiushelicopter.mu rates PDF (bot check, not
worked around; le-morne's EUR 1,500 line rests on the 2026-12-02 read).

## Finish pass (2026-12-05, after the handover)

Resumed from `claude/mauritius-english-wip` and merged back into `claude/mauritius-english`. Fix round 2 on the 16
guides below 8.5, a consistency sweep, round-3 scores, then the last fix round on 9 guides (booking-critical
items only) and sweep 3. Closed by checklist, not by re-scoring (review-english SKILL 2b; Yuki, 2026-12-05).

- Round-3 blind scores (before the last fixes): entry 8.3, festivals 8.2, first-trip 8.2, flic-en-flac 8.3,
  trip-cost 8.2, money 8.3, port-louis 8.4, solo-female 8.2, transport 8.4; earlier in round 3: food 8.0,
  belle-mare 8.2, grand-baie 7.9, blue-bay 8.2, chamarel 8.2, health 8.1, where-to-stay 8.2.
- Checklist: no item MISSED; every undone item is recorded in its guide's review.notes. Results per guide:
  `docs/runbooks/mauritius-english/finish-check-2026-12-05.md`.
- Shared facts set in this pass: yellow fever by the Ministry list (Kenya, Tanzania, Rwanda, Uganda, Ethiopia,
  Zambia among others), no separate transit rule, carry a certificate when connecting in a listed country;
  All in One Travel Form free, every passenger, from 15 days before arrival to boarding; airport taxi 10-20%
  extra 23:00-05:00 and 10% by card; Île aux Cerfs packages MUR 1,950 / 1,350, boats from 09:00, last package
  boat 17:00; Île aux Aigrettes about EUR 24 per adult (booking agent); bus route 5 to Le Morne MUR 44;
  coast-Port Louis 20-30 minutes, 30-45 at the morning rush.
- Totals: 7 days MUR 132,100 and 10 days 155,000 for two at the hotels' lowest early-December rates
  (trip-cost gives the December-average figures); festivals 3-5 March about MUR 30,200 all in;
  flic-en-flac MUR 95,500; solo-female weeks MUR 44,000 / 72,000.
- Open, no readable source (not invented): Casela day-ticket price; coast-Port Louis taxi fares; Blue Bay second
  lagoon operator and dive price; Black River Gorges western entrance and Macchabée trail; Grand Baie local
  taxi fares and glass-bottom boat; clinic and A&E fees; Christmas rates for the mid-range picks; contactless
  payments; topless rule; Bras d'Eau size.

## Finish gate (2026-12-05, on `d3ae253`)

- `article_check` for each of the 20 guides: only `published without review.factCheckedOn`.
- `edition_lint.py mauritius`: 20 articles, 0 errors, 0 warnings, 0 info.
- `edition_lint.py mauritius --urls` (first run): 6 URLs not 2xx, all explained in the guides' `review.notes`:
  allAfrica (2 x 403, food and festivals: bot protection), Nominatim search URLs (2 x 403, festivals: the API
  refuses scripted requests), tourismauthority.mu curfew communiqué and accommodation-certificate page
  (406, health-and-safety and solo-female-travel). None was worked around.
- `generate.py` + `validate.py --origin https://africavela.com`: 169 pages, 0 indexable, validated.
- `python3 -m unittest discover -s tools -p 'test_*.py'`: 344 tests OK (1 skipped).
- `origin/main` merged on 2026-12-05 (`site/official-sources.json`: both sides kept, Mauritius row added after
  South Africa, Kenya and Rwanda).

## Blind scores

14 guides passed 8.5 with the earlier writer's scorers (1-2 December). The six that had not were taken through
two more fix rounds on 2026-12-05 with a fresh blind scorer per guide and per round (guide copy without the
`review` block, the editor brief, rules and the two AsiaVela references; no edition siblings, no earlier
scores). **None of the six reached 8.5; the two-round stop rule closed them by checklist.** Calibration: the
same scorer set gave two guides that had passed before 8.0 (grand-baie, passed at 8.6) and 7.5 (blue-bay, passed
at 8.5), so it reads about 0.5-1.0 lower than the earlier scorers, and round-to-round noise was about ±0.4.

| Guide | 2026-12-05 scores (baseline, after round A, after round B) | Final |
|---|---|---:|
| where-to-stay-mauritius | 7.3, 7.0, 7.5 | 7.5 |
| flic-en-flac-and-the-west | 7.3, 7.6, 7.4 | 7.4 |
| le-morne | 7.5, 7.6, 7.6 | 7.6 |
| mauritius-trip-cost | 7.5, 7.4, 7.0 | 7.0 |
| mauritius-10-days | 7.4, 7.7, 7.5 | 7.5 |
| mauritius-7-days | 7.5, 8.0, 7.8 | 7.8 |

Passed earlier (unchanged in substance on 2026-12-05 except the shared budget figures in first-trip and money):
entry, money, transport, health-and-safety, solo-female-travel, first-trip, food, port-louis,
chamarel-and-black-river-gorges, belle-mare-and-the-east, grand-baie-and-the-north (8.6), festivals-and-events (8.5),
best-time (8.5), blue-bay-and-mahebourg (8.5).

## Shared facts to keep identical across guides

Tourist fee EUR 3 per person per night, age 12 and over, from 1 Oct 2025 (MRA), on top of every room rate. Customs
rates 30 Nov to 6 Dec 2026: EUR 1 = MUR 52.1352, USD 1 = MUR 47.8163, GBP 1 = MUR 62.2915 (reader copy: about 52.1 /
47.8 / 62.3). Petrol MUR 77.70 a litre from 29 Sep 2026 (STC). Chamarel Geopark: non-resident adult MUR 800, child 5-11
MUR 400. Cyclone season 1 November to 15 May (MMS). Dolphin watching only 06:00 to noon, swimming with dolphins
06:00 to 09:00. Airport road distances: Blue Bay 11 km, Flic en Flac 47 km, Port Louis 47 km, Belle Mare 48 km,
Le Morne 49 km, Grand Baie 72 km. Le Morne Brabant section 2 closed by the Trust's notice of 6 October 2026.

Budget model (trip-cost after sweep 3, 2026-12-05): ten days for two at mid-range MUR 155,000 (77,500 each), about
MUR 15,500 a day, MUR 9,600 of it besides the room and tourist fee; budget 102,100, upper 277,400. Breakfasts priced locally:
Mugg & Bean near Mahébourg MUR 245 for Blue Bay, Wapalapam MUR 390 at Le Morne; the three mid-range Grand Baie
breakfasts are inside the total at Sunset Restaurant, MUR 470 a person. Seven days for two
at mid-range MUR 132,100. first-trip and money quote the per-day figures.

## Open items for the acceptor

- **Room rates** are KAYAK one-night "from" rates for stays of 3-9 December 2026 (LUX* from Mr & Mrs Smith, cheapest
  double over the next 60 days from 1 December); hotels' own sites gave no readable rate text. Several stay
  nights have now passed; December month averages are given separately. Rate refresh from hotel pages is open.
- **Breakfast in Grand Baie** (mid-range) and **Île aux Aigrettes** (fee given only at booking; Mauritian Wildlife
  Foundation site did not respond on 1 or 5 December) are outside the totals of trip-cost, 7-days and 10-days.
- **Casela day ticket**: price shown only in a booking date picker, not as text; flic-en-flac gives the Good Morning
  Safari (MUR 3,600) instead.
- **Scorer asks not done (no source, or against edition rulings)**: all-in totals with rooms in destination guides
  (rules section 14 keeps rooms in stay guides, itineraries and trip-cost; le-morne and flic-en-flac now give a
  dated model "before the room"); sea temperature and wind by coast (no source); Martello Tower and salt-pan hours
  and fees; La Tourelle guide channel; Karlos swim or watch-only; summit height of Le Morne Brabant; sources above
  about 40 in le-morne (49), 10-days (98), trip-cost (57), 7-days (54).
- **Calendar, stay-boxes, entry-table**: no Mauritius rows in `site/calendar.json`, `site/stay-boxes.json` or
  `site/entry-table.json` (South Africa, Kenya and Rwanda have none either); the 2027 holidays from the festivals
  guide (Cabinet highlights of 28 August 2026, PMO) are ready for them.
- **Advisories**: UK, Canada, Germany and France read; the US State Department page answered 403 (Cloudflare), was
  not read or worked around and is not cited; the research pack's "US Level 2" came from a secondary report and is
  not used. Germany's October 2026 unrest/curfew note is in transport only.
- Hotel source lines still name KAYAK stay dates (e.g. chamarel's Happy Days row, stay 3-4 December 2026), which
  `tools/freshness.py` lists as expired.

## Pages that could not be read (blocked or unreachable)

travel.state.gov (403), Bank of Mauritius (TLS), the All in One Travel Form site (404), tourismmauritius.mu, gov.mu,
mobis.mu and ntc.mu (proxy errors), MCB and SBM bank pages (script-rendered), the Ministry of Health yellow-fever
country list, the airport operator's site, mauritian-wildlife.org (no response), the Turf Club, the Mahébourg
council page (403), Ordermanzer town listings (script-rendered), allAfrica and Nominatim to scripted checks (403),
tourismauthority.mu to the link checker (406).

## Stay22 hotel names in the body (6 December 2026, Claude)

The stay guide now writes six hotels by their exact names so the generator links them (rules section 9): Shandrani Beachcomber Resort & Spa. English and the 14 overlays changed together; no fact changed. A separate reviewer agent read all 15 languages; its three article fixes (de, hu, pt) are applied.

## Stage: public — 2026-12-07

Published at Yuki's request (2026-12-07, AfricaVela project): all six countries together, in all 15 languages.
Country `public` in `site/country-policy.json`, every reviewed overlay marked `published`, `liveLanguages` all 15,
site-wide `X-Robots-Tag: noindex` removed from `site/firebase.json` (first launch; `build-report.json` keeps its own).
Front image, licence and 15-language caption in `site/image-licenses.json` and `site/photo-copy.json`; share image
`site/assets/og/<country>.jpg`. Open items above stay as recorded (accepted as residuals for launch). PR and live
checks: see the PR "AfricaVela: publish all six countries".

## SIM/eSIM guide connectivity-mauritius: English, translations and publication (2026-12-08)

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
- Open: mauritius-trip-cost says Emtel's SIM is "sold at its airport counter"; Emtel's page says the counter hands over SIMs booked online. Fix at the next Mauritius edit.

## Family guide: translated, reviewed and published (2026-12-08)

`family-mauritius` is public in all 15 languages (stage **public**). Translation: 14 Sonnet agents (two per language,
three countries each), `translation_batch.py` by stable IDs, stamped "Claude". Check: a separate agent per language
read every string against the English, then a seeded 150-string sample (seed 20261208; 0 serious errors left in every
language), then a cross-language pass over about 50 English sentences that were mistranslated in at least one
language (canopy walkway, conservancy and reserve fee, airport transfer without a direction, "N and over" age bands,
"before taxes/flights" as excluding, per person sharing, midday vs dinner, the return-flight ticket). Overlays marked
reviewed, then published with `translation_check.py --mark`; the English and the registry row are `published`;
`first-trip-mauritius` lists the family guide in `related`. Reports: `.work/check/<lang>/report.md` (not committed).
