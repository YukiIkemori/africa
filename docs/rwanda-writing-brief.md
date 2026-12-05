# Rwanda English writing brief

Research pack: `YukiIkemori/others`, `research/africa/rwanda/` (twelve files, checked 2026-12-01, PR #3 on
`claude/africa-research`) and the Rwanda section of `research/africa/LINEUP.md`. It is the starting point; every
fact in a guide comes from an official page re-opened when the guide is written (`python3 tools/readpage.py URL "regex"`).

## Official sources

- **Entry.** Visit Rwanda / RDB, Immigration and Visas (https://visitrwanda.com/facts/immigration-visas/): every
  nationality can get a visa on arrival without applying first; citizens of African Union, Commonwealth and
  Francophonie (OIF) member countries get a free 30-day visa on arrival; the fee for others is at most USD 50
  (single entry) or USD 70 (multiple entry); online applications through Irembo (irembo.gov.rw). The Directorate
  General of Immigration and Emigration (migration.gov.rw) returned empty pages to the research: try it once, never
  get around a block. Passport validity: strictest is Canada (six months beyond the date you leave Rwanda); the UK
  says six months from arrival and one blank page. East Africa Tourist Visa (Rwanda, Kenya, Uganda; 90 days;
  USD 100 per France and Germany; first entry into the issuing country when applied before travel, per Canada).
  Ebola: foreigners who were in the DRC (including transit) in the 30 days before arrival are refused entry
  (Germany, Auswärtiges Amt). Yellow fever certificate for travellers aged one and over arriving from a country with
  risk of transmission (TravelHealthPro, CDC); this matters on a combined Kenya, Tanzania or Uganda trip.
  Plastic bags and vapes banned (UK FCDO); drones (Germany: import not allowed).
- **Advisories.** UK FCDO (https://www.gov.uk/foreign-travel-advice/rwanda), Canada
  (https://travel.gc.ca/destinations/rwanda), Germany (https://www.auswaertiges-amt.de/de/service/laender/ruanda-node/ruandasicherheit-212026),
  France (https://www.diplomatie.gouv.fr/fr/information-par-pays/rwanda/conseils-aux-voyageurs-securite).
  The US State Department page returns 403 to scripts (1 December 2026): do not cite its level or zones; one plain
  line in review.notes. Apply the strictest of the four.
- **Health.** TravelHealthPro (UK), CDC (traveler page), FCDO health page. Malaria: high risk throughout Rwanda,
  including Kigali, all year (TravelHealthPro, Germany). Keep the yellow-fever entry rule (entry guide) apart from the
  vaccine advice (health guide).
- **Parks.** RDB booking portal (visitrwandabookings.rdb.rw) for gorilla and other Volcanoes permits; Nyungwe
  Pricing Scheme 2025-2026 PDF (visitnyungwe.org, Nyungwe is run by RDB with African Parks); Akagera price list
  (African Parks PDF 2025; look for a 2026 or 2027 sheet on visitakagera.org / africanparks.org first).
- **Weather.** WMO WWIS station normals for Kigali (254) and Musanze (1507). No station inside Nyungwe: say the
  forest is higher, cooler and wetter only if a page states it.
- **Holidays.** Ministry of Public Service and Labour (mifotra.gov.rw) for the 2027 public holidays if readable;
  otherwise the dates follow the law's fixed days plus a plain line for Eid dates (moon-dependent).

## Shared decisions (every guide uses the same wording and numbers)

- **Currency.** "RWF" before the figure (RWF 5,000); "Rwandan francs (RWF)" on first mention in a guide. Permits,
  park fees, most lodges and transfers are priced in US dollars: "USD 1,500". Give no RWF/USD conversion unless you
  cite a dated National Bank of Rwanda (bnr.rw) rate.
- **Gorilla permit.** USD 1,500 per person per trek for foreign visitors (RDB portal); minimum age 15; report at
  07:00 at the park office at Kinigi; no cash payment at the park; a no-show forfeits the permit; you may be refused
  if ill with a cold, flu or other contagious illness. 96 permits a day (12 habituated families, 8 visitors each;
  Visit Rwanda). Low season, November to May: 30% off (USD 1,050) for visitors who also stay two nights in Akagera
  and/or Nyungwe with one paid activity (hotel payment receipt), one discounted permit per person per two-night
  stay; the RDB page also accepts one night in Akagera and one consecutive night in Nyungwe.
- **Nyungwe fees** (2025-2026 scheme): international adult park fee USD 100 for one night, USD 150 for two, USD 200
  for three (nights four to seven free); canopy walk, guided birding, primate tracking and night treks USD 40;
  chimpanzee tracking USD 150 (no under-15s); chimpanzee habituation USD 200.
- **Akagera fees**: from the newest African Parks price list the Akagera writer can read (2025 as researched:
  international visitor USD 100 one day/night, USD 150 two nights, USD 200 three; foreign-registered vehicle USD 40,
  Rwandan-registered USD 10; sunset boat trip USD 45). The Akagera writer records the final figures in
  `.work/rwanda/shared-facts.md`; other guides copy them.
- **Advisory wording (one line, used where it changes a booking).** "The UK advises against all but essential
  travel to the parts of Rusizi District within 10 km of the DRC border, including the Lake Kivu islands and
  Kamembe Airport; Canada asks for a high degree of caution between the NR11 and NR2 roads and the border, including
  Gisenyi; and Germany advises against non-essential travel to the border regions with the DRC. For lake time, use
  Burera and Ruhondo near Musanze or Ihema in Akagera rather than Lake Kivu." Never write "this edition" or "this
  guide does not use" in reader copy. Canada's high-caution areas (between the NR11/NR2 and the border including Gisenyi;
  Rusizi within 10 km; the section of Volcanoes National Park along the DRC border) and France's whole-country yellow
  go in the health-and-safety guide, once. Germany also notes a terror risk in Nyungwe, on the Rusizi–Nyamagabe road
  and near Volcanoes National Park, and that hikes in both parks are possible only with state-registered guides:
  say it once in each park guide.
- **Routing.** No guide sends a reader to Lake Kivu (Gisenyi/Rubavu, Kibuye/Karongi, Cyangugu/Rusizi) or to
  Kamembe Airport. Nyungwe is reached inland from Huye (Kigali–Muhanga–Huye–Nyamagabe), and Nyungwe bases stay
  at Uwinka or east of it (Uwinka, Kitabi); do not use the NR6 west of Uwinka toward Gisakura and Rusizi, and do not
  use the NR11 Lake Kivu road. If chimpanzee tracking starts in Cyamudongo (Rusizi District) check it against the
  UK 10 km zone and leave it out if it is inside or you cannot tell.
- **Days and nights.** N days = N-1 nights. `rwanda-5-days`: Kigali 1 night, Volcanoes (Kinigi) 3 nights, departure
  on day 5. `rwanda-9-days`: Kigali 1, Akagera 2, Volcanoes 3, Nyungwe 2 (8 nights), departure on day 9.
  `rwanda-trip-cost`: the 9-day route plus a last night in Kigali (9 nights, ten days), three budgets, gorilla
  permits included (low-season and June–October totals both shown).
- **Hotels.** Hotels named in more than one guide carry the same name, street address and dated rate. The
  where-to-stay writer owns `.work/rwanda/hotels.json` (name, address, band, rate, rate basis, source URL, date);
  itinerary and trip-cost guides use the mid picks from it. Rate sources: the hotel's own page first; otherwise a
  booking-site or tour-operator rate page for that hotel, written as "about" with its basis.
- **Driver-guide.** Most visitors tour with a driver-guide and 4x4 from a licensed operator. Price from a real
  operator's published rate (dated); Visit Rwanda's March 2024 priced packages list a 4x4 with driver at USD 350
  for a day and an airport–hotel transfer at USD 60 per vehicle one way.
- **Umuganda and car-free mornings.** Last Saturday of each month, 07:00–11:00, most services close (FCDO); Kigali
  car-free mornings 07:00–10:00 on the first and third Sunday. Say it at the booking it changes.
- **Affiliates.** Stay22 boxes only (hotelBases). No offers, no searchQuery, no non-stay tripNeeds, no tour "below".
  Gorilla permits are bought from RDB (portal) or through a licensed operator.

All guides are English drafts (`review.status: "drafted"`) pending independent acceptance. No travel narrative, no
first person, no mention of AI.
