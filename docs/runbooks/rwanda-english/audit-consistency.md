# Rwanda English edition — consistency audit (read-only)

Auditor: independent read of all 19 guides in `content/rwanda/en/` on 2026-12-02 (UTC 21:13–21:30 snapshots),
against `docs/runbooks/rwanda-english/shared-facts.md` (rulings to round 6), `docs/rwanda-writing-brief.md`,
`docs/english-edition-rules.md` and the Kenya acceptor's "Fixes by kind". No file other than this report was edited.

Files that changed while the audit ran: `festivals-and-events-rwanda.json` (21:24), `food-rwanda.json` (21:23),
`entry-rwanda.json` (21:23), `money-rwanda.json` (21:21), `rwanda-9-days.json` (21:15). Items below were re-read after
those times where noted; re-check festivals and food after their workers finish.

MUST = wrong or inconsistent fact, or a plan/cost rule broken. SHOULD = wording, voice, attribution polish.

---

## Spot-checks against the cited official pages (all read 2026-12-02 with `tools/readpage.py`; PDFs with `pdftotext`)

| Fact | Page | Result |
|---|---|---|
| Gorilla permit Foreigner USD 1,500, min age 15 | visitrwandabookings.rdb.rw …/mountain-gorilla-tracking | Confirmed ("Foreigner $ 1500"; resident promo $500/$200) |
| Low-season discount Nov–May, 2 nights Akagera and/or Nyungwe + receipt + 1 paid activity, or 1+1 consecutive, 1 permit per 3 days/2 nights, 1-day processing | …/low-season-discount | Confirmed |
| Reschedule fee 20%, >7 days automatic, within 7 days RDB approval | …/reschedule-permit | Confirmed |
| Golden monkeys Foreigner USD 100, min age 12 | …/golden-monkeys | Confirmed |
| Visa fee waiver AU/Commonwealth/OIF, 30 days; single USD 50 | rwandainuk.gov.rw visa page | Confirmed (list includes UK, Canada, Australia, NZ, France, Belgium, Switzerland, Romania, Luxembourg; not Ireland, Austria, Czechia, Hungary, Poland). visitrwanda.com/facts/immigration-visas/ returned an empty body (HTTP 200, no text): not worked around |
| Germany: ~USD 50 / ~USD 70; DRC 30 days incl. transit; terror risk Nyungwe, Rusizi–Nyamagabe road, near Volcanoes; state-registered guides | auswaertiges-amt.de (Stand 02.12.2026) | Confirmed ("ca. 50 USD", "ca. 70 USD") |
| FCDO: AATBE Rusizi within 10 km of DRC border, Lake Kivu islands, Kamembe Airport | gov.uk …/warnings-and-insurance | Confirmed |
| BNR average USD 1 = RWF 1,478.27 (1 Dec 2026) | fxrates.bnr.rw | Confirmed |
| MTN 7 GB RWF 5,000 | mtn.co.rw/data-bundles-2/ | Confirmed |
| Akagera 2026–2027: intl 100/150/200; vehicle 10/40; boat 35 / sunset 45; night drive 40 (min 2); camping 25; tent hire 30; AMC game drive 200/350; guide 25/40 | visitakagera.org price list PDF | Confirmed |
| Ruzizi 227/258 standard, 315/361 tree-top, single supplement 98/109 | Ruzizi rack-rate PDF | Confirmed |
| Nyungwe 2025–2026: park 100/150/200; activities 40; chimps 150; habituation 200; Munazi 185/230 (exec 220/270, single suppl. 100/120); Uwinka GH double 115/145, single 95/120; camping 15; tent+bedding 50 | visitnyungwe.org pricing PDF | Confirmed |
| 4x4 Jeep USD 350; airport transfer USD 60 per vehicle one way | Visit Rwanda priced packages PDF (March 2024) | Confirmed (2024 document) |
| KGM: free entry; Ubumuntu USD 30; staff guide USD 200 for 1–5; 09:30 mixed tour; book a week ahead | kgm.rw/know-before-you-go | Confirmed |
| Amakoro Songa (African Spice Safaris) seasons | africanspicesafaris.com | High 6 Jan–15 Feb 2026, 1 Jun–31 Oct 2026, 15 Dec 2026–5 Jan 2027 (USD 2,420); low 16 Feb–31 May, 1 Nov–14 Dec (USD 1,850). Table ends 5 Jan 2027 |
| Five Volcanoes (African Spice Safaris) | same site | Double FB 600 / 850, 2026 dates only; **no VAT statement** on the page |
| MGVL (African Spice Safaris) | same site | 2026–2027, "inclusive of 18% VAT"; double FB 350, HB 325; single FB 280 |

---

## rwanda-trip-cost

- **MUST** `sections[1].paragraphs[4]`: "Five Volcanoes … about USD 600 … with full board in the low season, both including VAT." The operator page (African Spice Safaris) states full board but no VAT for Five Volcanoes (VAT is stated only on the MGVL page). Drop "both including VAT" or limit it to MGVL.
- **MUST** (source/year labels, Kenya rule): body prices carry no source where the rate is a reseller's or a third party's: Flame Tree USD 200, Kigali Serena USD 450 and Serena dinner USD 45, MGVL USD 350, Five Volcanoes USD 600/850 (African Spice Safaris); Urban by CityBlue USD 100 (UN Ozone Secretariat hotel list, July 2026, indicative); the 4x4 USD 350 and transfer USD 60 (Visit Rwanda priced packages, March 2024); the flight USD 650–1,000 (KAYAK). Name each once in the body. The 2026-only rates used for a trip priced "1 Nov–14 Dec and March–May" (Five Volcanoes 2026 table; Serena "2026"; the 2024 vehicle rate) need one "2026 rate"/"2024 package price" label each; Nyungwe's 2025–2026 label is already there.
- **MUST** (cross-guide): `sections[4].paragraphs[0]` and `[0].paragraphs[3]` say full board covers "the packed lunch on the day you leave" and, at mid-range, "every meal outside Kigali … packed lunches included". `rwanda-9-days` `sections[8].paragraphs[3]` and its food box say the road lunches on days 4, 7 and 9 are not in the total and the day-7 lunch is "paid locally" in Huye. One basis is needed for both guides (the Ruzizi sheet says "Dinner, Breakfast and Lunch"; nothing says MGVL packs a lunch on the leaving day).
- **SHOULD** arithmetic: the mid-range column sums to 11,050 (rooms 3,100 + meals 100 + 3,250 + 1,270 + 2,100 + 100 + 130 = 10,050; +1,000 = 11,050) and the unrounded total is USD 11,049 (5,525 pp), but the table and answer show 11,040 / 5,520. Within the stated "can differ by ten", but the column itself contradicts its total; either show 11,050 and 5,530 (then money/first-trip/9-days follow) or note why. Other totals recompute: budget 9,376 → 9,380; comfort 13,116 → 13,120; June–Sep 10,569 / 12,374 / 15,353 shown as 2 × rounded per-person (10,560 / 12,380 / 15,360): fine. Gorilla day USD 2,860, FAQ "about USD 6,600 fixed" (6,620), visa take-off USD 110, flight range 6,170–6,520 and October/mid-Dec ±990 all check.
- **SHOULD** `sections[3].paragraphs[0]` "loop of about 830 km": the OSRM legs in `sources[30]` add to about 841 km (14 + 109 + 216 + 223 + 87 + 192) before the Akagera day; 9-days says "more than 800 km". Use "about 840 km" or "more than 800 km" in both.
- **SHOULD** `hotelBases[0]` Flame Tree Village has `nights: 1` but the note says nights 1 and 9 (the base line says "Kigali (1 + 1)"); the hotelBases nights add to 8 for a 9-night trip.

## rwanda-9-days

- **MUST** (plan uses unpriced fees): the plan tells the reader to take the 07:30 scheduled boat on day 4 (`sections[3].paragraphs[0]`, USD 35 pp) and, "in the rainy months" — which are the priced season (1 Nov–14 Dec, Mar–May) — the 17:30 night drive on day 3 (`sections[2].paragraphs[2]`, USD 40 pp). Neither is in the USD 1,270 park line or the USD 10,700 total (adds about USD 150 for two, USD 165 with the 10%). Either count them, or mark both as optional extras the way trip-cost does.
- **MUST** (pre-dawn drive): `sections[7].paragraphs[0]` "the park gives the meeting point and pick-up time …, so you leave the lodge in the dark" for the 05:30 chimp start. That is a pre-dawn drive on the NR6 inside Nyungwe — the road the same guide (`sections[6].paragraphs[1]`) says to "drive in daylight" because of the 2023 bus attack and Germany's terror-risk note. Needs a coordinator ruling (e.g. state that the park's tracker/vehicle pick-up is arranged by the park, or plan the colobus/canopy as the default and chimps only with a park pick-up), and the same fix in nyungwe.
- **MUST** (cross-guide lunch basis): see trip-cost item above; 9-days says lunches on days 4, 7 and 9 are outside the total, trip-cost says the lodge packed lunches are inside.
- **SHOULD** `sections[8].paragraphs[2]` "15 Dec–Feb 11,050 / 5,525": 10,710 + (124 + 180) × 1.1 = 11,044 → 11,040 / 5,520 (June–Sep 12,040 and October 11,690 check).
- **SHOULD** 2024 / 2025–2026 labels: USD 350 and USD 60 (Visit Rwanda priced packages, March 2024) and the Nyungwe 2025–2026 sheet (Munazi, park fees) are not labelled in the body for a 2027 trip; Flame Tree and MGVL (African Spice Safaris) are not named in the body.
- **SHOULD** `sections[2].paragraphs[1]` "leave at 06:00, when the park roads open": sunrise at Akagera is about 06:00–06:15; it is a game drive inside the park, not a transfer, but "at first light" (as akagera.json says) avoids a pre-dawn reading.
- **SHOULD** day 2 lunch at Afrika Bite (food box, `food[1].mealPlan`): Afrika Bite is closed on Sundays; add "Monday to Saturday" to the plan line or an alternative.

## rwanda-5-days

- **MUST** `sections[3].paragraphs[1]`: "the cave mouth is beside the NR2 just west of Musanze, 13 km from Kinigi". The guide's own source (`sources[15]`) puts the cave about 4 km west of Musanze bus park, and Musanze–Kinigi is 13 km (ruling), so the cave is about 17 km from Kinigi.
- **SHOULD** attribution: MGVL and Flame Tree rates (African Spice Safaris), the USD 350/60 (Visit Rwanda priced packages, March 2024) and the flight range (KAYAK) are unattributed in the body.
- **SHOULD** arithmetic: unrounded 6,265 × 1.1 = USD 6,892 (3,446 pp), shown as 6,900 / 3,450 — fine; `review.notes` still carries the pre-ruling 6,920 / 3,460 (not reader text).

## first-trip-rwanda

- **SHOULD** `answer` and `faqs[1].a`, `faqs[4].a`: "two paid nights, with an activity, in Akagera or Nyungwe" drops the RDB alternative (one night in each, consecutive) that `sections[1].paragraphs[1]` gives; use "and/or … or one night in each in a row".
- **SHOULD** `sections[5].paragraphs[0]` "gets you to … the 05:30 chimpanzee start in Nyungwe without driving in the dark yourself": this endorses a pre-dawn drive (see 9-days MUST); align with the ruling.
- **SHOULD** USD 350 / USD 60 unlabelled (2024 package prices). Per-day figures (470–660 / 530–770; 550 / 620; 5-day 3,450 = 690 a day) match trip-cost and 5-days.

## money-rwanda (changed 21:21 during the audit; re-read)

- **SHOULD** `sections[2].paragraphs[0]` and the payment table: "A driver-guide with a 4x4 costs about USD 350 a day": the earlier "(2024 price)" label was removed in the 21:21 edit; the 2024 Visit Rwanda package rate needs its label once.
- Per-day table (470/550/660; 480/570/720; 530/620/770; 520/600/710), USD 11,040, tips USD 120, ATM RWF 200,000 ≈ USD 135, taxi RWF 9,200 ≈ USD 6, MTN USD 3.40: all recompute from trip-cost.

## solo-female-travel-rwanda

- **MUST** `sections[4].paragraphs[0]`: "A car with a driver but no guiding costs less, from about USD 140 a day plus fuel at Rwanda Car Rental (USD 100 for a Land Cruiser and USD 40 …)". transport-rwanda `sections[5].paragraphs[2]` says "a RAV4 with driver costs about USD 100 a day from Rwanda Car Rental" (RAV4 USD 60 + driver USD 40). The same firm cannot start "from USD 140" in one guide and USD 100 in another; use "from about USD 100 (RAV4) or USD 140 (Land Cruiser)".
- **SHOULD** attribution: Flame Tree single 150, MGVL single 280 (African Spice Safaris), Chez Lando 92/115 (UN Ozone list, July 2026), USD 350 (2024 package) unnamed in the body. Arithmetic checks: 4,337 + 434 = 4,771; 3,132 + 313 = 3,445; 2,757 + 276 = 3,033; taxis RWF 8,500 / 10,600 match the RURA tariff; Ruzizi and Munazi single supplements match the rate sheets.

## where-to-stay-rwanda

- **MUST** `sections[2].paragraphs[1]` (Amakoro): "costs about USD 2,420 … from mid-December to mid-February and from June to October … on its 2026 rate table": "its" attributes the table to the lodge; it is African Spice Safaris' table (as the hotelBases rate says). Also "mid-December to mid-February" merges two separate windows (15 Dec 2026–5 Jan 2027 and 6 Jan–15 Feb 2026) from a table that ends 5 Jan 2027.
- **MUST** Uwinka camping price: hotelBases `[5].hotels[0].rate` "USD 50 per person for a park tent with bedding" and the base table "USD 100 in a park tent" (for two) leave out the USD 15 pp camping fee that nyungwe ("up to USD 65 per person") and trip-cost ("USD 50 … plus the USD 15 camping fee") add. For two: USD 130.
- **SHOULD** Five Volcanoes in `sections[2].paragraphs[2]` ("charges about USD 850 … and USD 600 in its low seasons") does not use the ruled one-wording (season dates + "African Spice Safaris 2026 rate table"); the hotelBases rate does.
- **SHOULD** MGVL "about 15 minutes from the park entrance" (`sections[2].paragraphs[1]`, hotelBases note) vs "about 6 km … about 10 minutes" in rwanda-5-days and 9-days (OSRM).
- **SHOULD** Kigali body rates (`sections[1].paragraphs[2]`: CityBlue 100, Chez Lando 115, Mille Collines 190, Radisson 250, Serena 450, Flame Tree 200) carry no source in the sentence; the boxes do.
- **SHOULD** answer recommends "two at Uwinka in Nyungwe" while every itinerary and trip-cost use Munazi (mid) — not wrong (Uwinka is the budget pick), but "two nights at Uwinka or Munazi" matches the routes.

## volcanoes-national-park

- **MUST** Amakoro season wording (`sections[7].paragraphs[0]` and `hotelBases[0].hotels[1].rate`): "from 15 December 2026 to 5 January 2027 and in the June to October high season; USD 1,850 … (16 February to 31 May, 1 November to 14 December)" leaves 6 January–15 February unassigned; the operator table (read 2 Dec) and where-to-stay hotelBases put 6 Jan–15 Feb in the USD 2,420 high season.
- **MUST** plan day 4 (`sections[8].bullets[3]`): "the Musanze caves at 07:00 … about two and a half hours … then the drive on, to Kigali or south towards Nyungwe by way of Huye". Kinigi/Musanze to Nyungwe is about 310 km and "eight hours or more" (9-days, trip-cost, where-to-stay), so leaving about 10:00 puts the forest stretch of the NR6 at or after dark (~18:00), against the edition's daylight rule. Offer Kigali only after the caves, or a dawn departure for Nyungwe without the caves.
- **SHOULD** `sections[6].paragraphs[0]` "In good conditions the drive takes about two hours … tour packages allow two and a half" vs "about two and a half hours" in its own plan (`sections[8].bullets[0]`) and in 5-days, first-trip, kigali, festivals, where-to-stay.
- **SHOULD** "a tour operator's 2026-2027 rate table" (MGVL, Amakoro, Five Volcanoes in `sections[7]`) does not name African Spice Safaris; hotelBases rates for MGVL/Amakoro also say only "tour operator".
- Plan total USD 6,580 recomputes (5,984 × 1.1).

## musanze

- **SHOULD** `sections[8].paragraphs[1]`: "with the low-season permit discount, which needs two paid nights in Akagera or Nyungwe" — add "or one in each". Totals recompute (4,121 × 1.1 = 4,533 → 4,530; low 3,543 → 3,540).
- **SHOULD** Five Volcanoes and La Palme wording match the rulings; the USD 350 day rate is unlabelled (2024 package).

## nyungwe

- **MUST** `sections[1].paragraphs[1]`: "with a 05:30 start, you leave Munazi or Uwinka in the dark" — same pre-dawn NR6 drive as 9-days; contradicts `sections[5].paragraphs[1]` "drive in by day" and Germany's terror-risk note for the Nyungwe area. Needs the same ruling.
- **SHOULD** Uwinka address: hotelBases `[1].address` "Uwinka Visitor Centre, … Nyamasheke District" (also where-to-stay) while health-and-safety's review notes place Uwinka in Nyamagabe District, Southern Province. Verify on a readable page and use one district everywhere (or drop the district).
- **SHOULD** USD 350 day rate unlabelled (2024). Stay totals 1,500 / 1,680, 990 / 1,050 and driver 1,170 recompute; fees match the 2025–2026 sheet.

## akagera

- **SHOULD** `answer`: "Spend the day between the nights driving north to the Kilala plains and back" is unconditional, while 9-days (and the park FAQ cited there) keep the day north to June–August because Kilala, Mohana and the Giraffe area flood in the rains. Add the season condition.
- **SHOULD** `sections[1].paragraphs[0]` "take the 07:30 boat if you would rather see the lake at dawn": 07:30 is not dawn (sunrise ~06:00).
- **SHOULD** drive time "two to two and a half hours" and "about 110 km" vs "about two and a half hours" / "109 km" (9-days, where-to-stay, kigali). Pick one.
- Totals 2,618 / 2,742 and self-drive 1,718 / 1,842 recompute; fees match the 2026–2027 list.

## best-time-rwanda

- No MUST found. Discount arithmetic (USD 450 saving, 190/185 fees, 110 and 200 net, 90 difference) recomputes; seasons match the Ruzizi and Munazi sheets.
- **SHOULD** `sections[3].paragraphs[2]` USD 350 day rate unlabelled (2024).

## gorilla-trekking-rwanda

- **SHOULD** `sections[1].paragraphs[0]`: "Lower promotional rates for residents … do not apply from June to October 2026" — an expired window (rule 5: past dated facts go in the past tense or out); the portal still shows the asterisked promo rates. Rewrite without the past window or drop.
- Day cost 3,360 / 2,460 recomputes; reschedule, refunds, 96 permits, min age match RDB.

## health-and-safety-rwanda

- **SHOULD** `answer`: "Kigali, Volcanoes National Park, Musanze, Nyungwe and Akagera are all open under British, Canadian, German and French advice" — Germany advises against non-essential travel to "the border regions with the DRC" (undefined) and notes a terror risk near Volcanoes and in Nyungwe; Canada has high caution in the park's border section. `sections[0].paragraphs[0]` itself leaves Volcanoes out of "none of them advises against". Say "none advises against the parks themselves" and keep the Volcanoes caveat in the answer.
- **SHOULD** `sections[4].paragraphs[2]` "No case had been confirmed in Rwanda by 1 December 2026": a dated status in prose (the "checked on" pattern); move the date to `asOf` or the source.
- Advisory table matches FCDO and Germany as read; no US level cited anywhere in the edition.

## entry-rwanda (changed 21:23 during the audit; re-read)

- **SHOULD** `sections[3].paragraphs[2]` "No case had been confirmed in Rwanda by 1 December 2026" (same as health-and-safety).
- **SHOULD** `intro` "in the month before arrival" vs "30 days" in the Ebola section, first-trip and health-and-safety; use 30 days.
- **SHOULD** `sections[0].paragraphs[4]` "about USD 50 … about USD 70" (Germany's "ca.") vs "USD 50 / USD 70" in the answer and table and "at most USD 50" in trip-cost/first-trip/money (Visit Rwanda wording). One wording.
- Visa list, EATV USD 100, Kenya/Uganda figures, passport rule and yellow-fever scope are consistent with the High Commission list and the shared facts.

## kigali

- No MUST found. KGM facts, museum fees, RURA taxi maths (69 km = RWF 41,300; +RWF 10,500 waiting) and the one-Kigali-night ruling check. Akagera "about 110 km, about two and a half hours" (see akagera SHOULD).

## transport-rwanda

- **MUST** (pair with solo): `sections[5].paragraphs[2]` "a RAV4 with driver costs about USD 100 a day from Rwanda Car Rental" vs solo "from about USD 140 a day" — align (see solo).
- Taxi tariff (RWF 4,300 for 5 km, RWF 9,200 for 12 km), RURA bus fares, helicopter legs (USD 3,360 / 7,500 / 11,400, 2024) and advisory line are consistent.

## festivals-and-events-rwanda (being edited; snapshot 21:24)

- **SHOULD** `sections[5].paragraphs[1]` "The organiser had published no 2027 stage towns by 1 December 2026" — research narrative and a dated status in reader text; move to `review.notes`.
- **SHOULD** `sections[3].paragraphs[2]` "The ceremony site publishes no tickets or registration for visitors" — research-narrative shape; say what to do ("visitors attend through a tour operator's package").
- The Kwita Izina nights now read "two nights" in answer, section and FAQ (an earlier snapshot said three in the section).

## food-rwanda (being edited; snapshot 21:23)

- **SHOULD** `sections[0].paragraphs[1]` black coffee "RWF 2,500" vs shared-facts SipStack "African coffee 3,000" (W5): the live menu page did not show prices to the reader script; confirm which item and price the guide means.
- Afrika Bite, SipStack brochette and Question Coffee prices consistent with the other guides.

---

## Cross-edition notes (no single guide owns them)

1. **05:30 chimpanzee start** (9-days, nyungwe, first-trip): every version implies a pre-dawn drive from Munazi/Uwinka on the NR6. The Kenya rule allows only a ~07:00 check-in from a lodge beside the gate; a ruling is needed before acceptance.
2. **Reseller attribution in body text**: the hotelBases boxes name African Spice Safaris / UN Ozone list, but the itinerary, trip-cost, solo, volcanoes and where-to-stay body sentences mostly do not (Kenya fix: every reseller rate names the reseller).
3. **2024 vehicle rate**: USD 350 a day and USD 60 transfer come from Visit Rwanda's March 2024 packages; labelled in transport, akagera, kigali and gorilla-trekking only.
4. **Not found** (checked and clean): Lake Kivu/Rubavu/Rusizi/Kamembe routing (all mentions dissuade); US advisory levels; "this edition"/"not yet listed"; first person (only "our X guide" link anchors, allowed by rules §11); Kinigi Guest House; Hotel Muhabura rate; "matoke"/"ibitoke"; "Rwanyakazinga" outside a label; "KK 69 St"; 14 km Musanze–Kinigi; 109 km in rwanda-5-days; malaria wording (consistent: high risk all year, Kigali included); gorilla permit, discount conditions, reschedule fee, Akagera and Nyungwe fees, exchange rate, MTN price, airport transfer and taxi fare (identical wherever used).
