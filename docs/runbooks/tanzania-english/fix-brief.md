# Fix brief after a blind score (Tanzania English)

Your guide was scored blind by a senior editor. Read the score file named in your task
(`/home/user/africa/.work/scores/<slug>-<round>.md`) and apply every edit it lists, in order of effect, until the
guide would score 8.5 or more. Keep `/home/user/africa/.work/writer-brief.md` rules (never/own files/no git).

Edition-wide decisions (coordinator, 1 December 2026) — apply them where your guide touches the topic:

1. **Park fees, one wording.** State each fee as the amount a visitor pays now, VAT included, per adult per 24 hours:
   Serengeti USD 82.60, Tarangire, Lake Manyara and Arusha National Park USD 59, Kilimanjaro USD 82.60 per day.
   TANAPA's tariff has a lower rate from 15 March to 15 May (Serengeti USD 70.80; the other three parks USD 53.10):
   write "less from 15 March to 15 May" once where the season matters, with the amounts only in safari-tanzania and
   best-time-tanzania. Cite ONLY TANAPA's tariff PDF for TANAPA fees (its net rate plus its stated 18% VAT; the
   arithmetic and the 2023/24 year basis go in `review.notes`, not in the prose); do not cite operator fee tables for
   public fees (business pages support only their own prices). Exceptions, because the Ngorongoro authority lists no
   amounts on a readable page: the Ngorongoro Conservation Area fee (USD 70.80 per adult per 24 hours) and the crater
   service fee (USD 295 per vehicle per descent), both VAT included, are written once as "operators list ..." with
   one operator fee page as the source. No "before VAT" figures in reader copy except one short line in
   `safari-tanzania` (the owner) if needed. Concession fees (TANAPA tariff item 9): say "plus a concession fee per
   person per night at lodges and camps inside the parks", with the amounts only in `safari-tanzania`.
2. **No research narrative.** Never "the page was not available", "in the pages we could read", "we could not";
   a gap is one plain reader sentence ("Ngorongoro's fees are paid through your operator; ask for them as a
   separate line") or nothing.
3. **The source is not the subject.** Do not open sentences with "the UK says / Germany says" except where the
   attribution changes trust (a government warning, two governments disagreeing). State the fact; the source list
   carries who said it.
4. **Business pages only for their own business.** An airline's, operator's or hotel's page supports only that
   business's own prices, schedules and services, never climate, migration timing or public rules.
6. **Road distances, one figure each** (OpenStreetMap routing, 1 December 2026): Arusha–Seronera about 306 km
   (a full day with game viewing; about 7 hours of driving), JRO–Arusha about 56 km, JRO–Moshi about 47 km,
   ZNZ–Stone Town about 8 km, ZNZ–Nungwi about 63 km, ZNZ–Kendwa about 61 km, ZNZ–Paje about 51 km,
   ZNZ–Jambiani about 57 km. Source: an OpenStreetMap directions link.
7. **Flight fares.** Flightlink's regional fare sheet gives public gross return fares (Arusha–Zanzibar USD 319,
   Kilimanjaro–Zanzibar USD 292, Dar es Salaam–Zanzibar USD 60, valid 15 July 2026 to 28 February 2027). Its
   safari sheet gives agent NET one-way fares (Arusha–Seronera USD 120, Seronera–Arusha USD 210, Seronera–Zanzibar
   USD 395): never present a net fare as the reader's price or put it in an answer box; if used, say "operators book
   these seats; Flightlink's agent fare sheet lists USD 120 one way from Arusha to Seronera before any operator
   mark-up". Always give the direction.
8. **Ngorongoro transit.** Vehicles driving to the Serengeti cross the Ngorongoro Conservation Area and pay its
   conservation fee (USD 70.80 per adult per 24 hours) for that crossing; do not say "in each direction" unless an
   operator fee page says so (cite it).
9. **Hotels.** Use the named hotels and rates in `/home/user/africa/.work/facts/hotels.md` and
   `content/tanzania/en/where-to-stay-tanzania.json` (same name, same rate wording) when your guide names a hotel.
10. Inline links to any of the 21 slugs are fine even if the file does not exist yet (they will).

After editing: `python3 tools/article_check.py tanzania <slug>` (only "published without review.factCheckedOn"
may remain) and `python3 tools/edition_lint.py tanzania` (nothing naming your guide). Update `review.notes` for
what changed. Reply in at most 10 lines: what you changed, what you could not fix and why.

Update (round 2): **Planning guides name no hotel or camp and give no camp rate in the answer box** (rules 9 and 14:
only where-to-stay, itineraries and trip cost name hotels). **A shared/group price that needs a minimum party
size** (e.g. six travellers) must say so where it is quoted and cannot be the answer box's headline price for two.
**Ramadan 2027** starts around 8 February 2027 (moon sighting); mention it where a guide recommends February on
Zanzibar, linking festivals-and-events-tanzania.

Update (round 3): **Rain seasons, one wording** (owner best-time-tanzania): "the long rains, from about mid-March to
May" and "the short rains, from about late October to mid-December". Use exactly this wherever a guide names the
rainy seasons. **Ndutu** lies in the Ngorongoro Conservation Area: its fee is the NCA fee (operators list USD 70.80).

Update (round 4): **Arusha–Zanzibar one way.** Flightlink publishes only return fares (Arusha–Zanzibar USD 319,
Kilimanjaro–Zanzibar USD 292); its sheet says one-way fares are set in its booking system. Never write a one-way
figure derived from the return (no "about USD 160"). Write "Flightlink's published return fare is USD 319 per
person; one-way fares are quoted in its booking system", and in budgets either price the return fare as the ceiling
("up to USD 319 per person") or use the return trip if the plan returns. Direct ARK–ZNZ departures 10:00, 13:00,
15:00, 17:00 and 18:30 (about 1 h 15 min; the 18:30 is printed at 1 h 45 min) may be given with the validity dates.
**Seronera flight time:** no readable source; give none anywhere (no "about an hour"). **Arusha–Seronera road:**
only decision 6 (about 306 km, a full day with game viewing, about 7 hours of driving); no "320 km" or "8 to 10
hours". **Ferry crossing time:** none published on a readable page; say "Azam lists sailings and times when you
book" once, no estimate.

Update (round 5): **Fee basis, one sentence.** Any guide that gives a TANAPA park fee may say once, where the fee
first appears: "These are TANAPA's published tariff rates, in force since July 2023, plus 18% VAT." Nothing more on
the year in reader copy. **US visa:** the USD 100 multiple-entry visa that US citizens must take is bought online
before flying (entry-tanzania); never tell US citizens to bring USD 100 cash for a visa on arrival.
**Sources named in sentences:** never "on OpenStreetMap routing" or a company name inside a sentence; the source
list carries it (a business may be named only as the seller of its own price, once).

Update (round 6): **Arusha to the Ngorongoro Lodoare gate, one figure:** "about 160 km, about two hours of
driving" (the Ngorongoro Conservation Area Authority's figure; OSM routing gives 159 km). Use it in
safari-tanzania, ngorongoro-crater, tanzania-7-days, tanzania-10-days and where-to-stay; no other time for this
leg. **Arusha to Tarangire:** "about 120 km" (TANAPA gives 121 km); a time only if TANAPA's own page gives one.
**Operator packages:** when a guide prices an operator's package, say in one clause what it includes and excludes
(park, crater and concession fees, crater descent) exactly as that operator's page states; never generalise one
operator's terms to others.

Update (round 7, replaces the round-4 line on Seronera flight time): Flightlink's own safari timetable (same
fare-sheet page) gives its scheduled departure and arrival times; a guide may give a flight time from it, as
Flightlink's schedule, with the validity dates. In an all-in budget a fly-in leg may use the agent net fare only
as a floor ("at least USD 120 per person one way; operators add their mark-up"), never as the reader's price.

Update (round 8): **tanzaniatourism.com is "Tanzania Tourism Gateways", a private tour company** (its footer says so),
not the Tanzania Tourist Board. It cannot support public facts (park sizes, altitudes, seasons, wildlife). Replace
it with TANAPA, the NCAA's old site (ngorongorocrater.org, as the edition uses), UNESCO, or a government advisory,
or cut the fact. Never label it "Tanzania Tourist Board". **Fee basis:** use the round-5 sentence word for word
("These are TANAPA's published tariff rates, in force since July 2023, plus 18% VAT."); do not print the tariff's
end date. **Zanzibar airport distances:** decision 6 figures only (Paje 51, Kendwa 61, Nungwi 63, Jambiani 57,
Stone Town 8 km).

Update (round 9, replaces the round-2 Ramadan date): the only cited source (Canada) says Ramadan 2027 begins "on or
around 7 February". Write "Ramadan begins on or around 7 February 2027, depending on the moon sighting" (festivals
owns it). The coordinator will sweep remaining "8 February" mentions at the end.

Update (round 10, cancels round 9): festivals-and-events-tanzania now cites a source for "around 8 February 2027"
(astronomical projection). Keep "Ramadan begins around 8 February 2027, depending on the moon sighting" everywhere
and link festivals-and-events-tanzania; no "7 February".

Update (round 11): **KLA mid-range circuit, one total.** safari-tanzania and serengeti price the same KLA five-day
circuit for two with one total only: about USD 4,950 (package USD 3,810 + Arusha night + tips + visas and inbound
insurance + 10% buffer, as safari-tanzania computes it). The package lists park fees as included; say once:
"make sure the quote names the crater service fee, the Conservation Area fees and the concession fee". No second
"if not in the quote" total.

## Round 12 updates (21:05)
- Kilimanjaro climbing months (owner: best-time-tanzania): "late June to October, and late December to February". kilimanjaro.json follows it.
- First Mara River crossings: "from mid or late July" (serengeti wording) in every guide; Grumeti River crossings "June and early July".
- Ramadan 2027: "around 8 February 2027, depending on the moon sighting", sourced to the same projection festivals-and-events-tanzania cites (The National). Never cite a page that says 7 February for it.
- Zanzibar temperatures: describe only what the cited WMO/climate table shows (no "coolest months" claim the table contradicts).
- Arusha–Karatu: "about 144 km" with no drive time (transport-tanzania); Karatu–Lodoare gate about 15 km. Arusha–Tarangire "about 120 km". JRO is given only as distances from Arusha (56 km) and Moshi (47 km); never place it on the Arusha–Moshi road arithmetic.
- Calving wording (all guides): "the herds are on the southern short-grass plains around Ndutu from about December to March, with calving peaking in February".
- The Ngorongoro Conservation Area fee is paid for every 24-hour period spent in the area: the crossing to or from the Serengeti AND the crater day each count (see tanzania-7-days for the worked count).
- Itinerary/cost headlines (7-days, 10-days, trip-cost, first-trip): price the season the reader is most likely booking (from 16 December 2026 onwards, or the guide's recommended 2027 months), never a rate that ends within weeks of publication; a short-season price may follow as one line.
- A vehicle-with-guide day rate is usable only from an operator page that states what it includes (fuel, guide's lodging, vehicle/guide park entries); otherwise use an operator's published private package for the same route, quoted with its includes/excludes.
- Each separate entry into the Ngorongoro Conservation Area is a new permit (the permit is per entry, valid 24 hours).
- REPLACES the round-12 crossing line: Mara River crossings "from about July to October, peaking in August and September" (National Geographic / NASA Earth Observatory support July–October). Do not write "mid or late July" (no non-business source).
- Safari flight floors (all guides): exactly three agent fares, as floors before operator mark-up, from the Flightlink safari sheet: Arusha–Seronera USD 120, Seronera–Arusha USD 210, Seronera–Zanzibar USD 395. No other net fares.
- CONCRETE headline season for all cost models (trip-cost, 7-days, 10-days, first-trip, solo, beaches): a February 2027 trip, priced at each place's rate covering February 2027 (e.g. 16 Dec 2026–31 Mar 2027 or Jan–Mar 2027). Not the Christmas fortnight. Where a place publishes no 2027 rate, say "its 2026 rate for the same months" once.

## Round 13 decisions (2026-12-02)
- **Vehicle hire (Joagro):** Joagro publishes two pages. Each itinerary uses the rate that matches its own hire length and says so in one clause: the car-hire page's USD 220 a day applies to hires of six to eight days (fuel, unlimited km, driver-guide's meals and bed included); for shorter hires use the cost page's USD 250–300 a day (top of range). The vehicle's and guide's own park and Conservation Area entries are priced from the TANAPA tariff and the NCAA fee page, never pushed into the buffer.
- **Concession and campsite amounts:** printed only in safari-tanzania; other guides link there.
- **Tips:** sourced to money-tanzania's guideline (or the operator's own), the same figure in every guide.
- **Floors and "from" rates:** a "from" price is a floor; label it "from" and never present it as the model's rate unless no dated rate exists (then say "from" once).
- **Every cost model** for a trip that lands at JRO includes the JRO–Arusha transfer.
- **Hotel rates, whose page wins:** where the hotel publishes its own rates, those win over any agent's or reseller's table; an agent's table is used only when the hotel publishes none (and the text says it is an agent's rate). Ahadi Lodge: its own page (USD 150 December/July/August, 130 rest of year, 110 March–May, double B&B, tax included) replaces the African Spice Safaris table everywhere.

## Round 14 decisions (2026-12-04, resume session)
- **KLA mid-range circuit is no longer bookable** (SafariBookings t113438: "This tour is unavailable for new bookings",
  re-read 4 Dec 2026). safari-tanzania (owner) replaces it with a currently bookable private 5-day / 4-night Arusha
  circuit with two central-Serengeti nights and a crater drive, with a dated 2027 rate for two, and recomputes the
  model. serengeti, tanzania-trip-cost, tanzania-10-days (and first-trip, solo if they use it) follow safari's new
  package, total and per-person figure word for word once safari's fixer has finished: the coordinator passes the
  new values in their fix tasks. Never cite an unavailable tour.
- **Go Serengeti budget camping:** 2027 rates (USD 1,738 each for two, USD 1,943 single) everywhere, as
  solo-female-travel-tanzania.
- **Agent's room rate tables** (e.g. African Spice Safaris for an Arusha guesthouse) are labelled "an agent's rate"
  where quoted; a hotel's own page wins (round 13).
- **Every model that lands at JRO** prices the JRO-Arusha arrival transfer as its own line (USD 60 per person each way,
  one operator's price as transport-tanzania gives it), unless the package's own page includes it (say so in a clause).
- **No source may cite the unavailable KLA tour (t113438)** in any guide, for tips or anything else: tips cite
  money-tanzania's guideline source (or the operator whose package the guide prices).
- **Visa wording everywhere:** "USD 50 for most nationalities (USD 100 for US and Irish citizens; US citizens take
  the multiple-entry visa online before flying)", as entry-tanzania.
- **Open-jaw:** any model that starts at JRO and ends on Zanzibar prices the long-haul ticket as an open-jaw
  (into Kilimanjaro, home from Zanzibar), with tanzania-trip-cost's wording and figure.
- **Long-haul flight line (replaces the "USD 1,250 midpoint stand-in"):** no midpoint or stand-in figure. Each
  model gives the London-Kilimanjaro (open-jaw where the trip ends on Zanzibar) economy fare as a "from about" figure
  for February 2027 departures from one readable fare page, converted at one cited exchange rate (Kenya's
  model: "costs from about GBP 535 per person, about USD 710 each at the Central Bank of Kenya's rate"). The value
  is found once (kilimanjaro fixer, round 14) and then copied word for word by every guide that prices the flight;
  if no readable page gives a February fare, the totals are given without the flight and the flight is one
  separate line with the published monthly range.
- **Lukmaan:** unpriced everywhere (no current menu or dated price); tanzania-10-days drops its 'about USD 10' (coordinator).
- **Long-haul flight, the value (kilimanjaro fixer, 5 Dec):** "A London–Kilimanjaro economy return for February
  2027 departures costs from about GBP 625 per person, about USD 810 each at the Bank of England's rate." Source:
  https://www.kayak.co.uk/flight-routes/London-LON/Kilimanjaro-JRO (Feb 2027 deals GBP 625/664/680) and Bank of
  England XUDLUSS 1.2978 on 3 Dec 2026. No open-jaw fare is readable: trips that end on Zanzibar give totals
  WITHOUT the flight and one separate flight line ("... about USD 810 each; an open-jaw ticket home from Zanzibar
  is quoted when you book"). Trips that return from JRO may add USD 810 each (USD 1,620 for two).

## Round 15 decisions (2026-12-05, writer session 3, after the acceptance pass `371bc85`)
- **The acceptance pass stands.** Keep every fix of `371bc85` (`docs/precheck/tanzania/audit.md`): agent rates
  (African Spice Safaris, Tourgy Tourz) labelled as agent rates; Flightlink USD 319 is a RETURN fare (one-way fares
  are set in its booking system); Kati Kati's special campsite fee USD 71 per person per night and taxes extra, as its
  own page lists them; first-trip advisory scope includes France's Lindi, Ruvuma, Kagera and Kigoma; Zuri USD 1,220
  attributed to Go2Africa; serengeti fly-in back leg USD 295; trip-cost mid per person 3,940.
- **TANAPA fees (replaces decision 1 amounts and the round-5/8 fee-basis sentence).** TANAPA's live tariff
  (`https://www.tanzaniaparks.go.tz/tourism/visitor-information/tariff`, whose table loads from
  `https://www.tanzaniaparks.go.tz/api/tariff-items?filters%5BCategory%5D%5B%24eq%5D=Entrance&pagination%5BpageSize%5D=1000`,
  re-read 5 December 2026) lists the 2026/27 fees in Tanzanian shillings, "inclusive of 18% VAT where applicable",
  valid 24 hours from entry. It replaces the 2023/24 USD PDF for every TANAPA amount. Non-resident adult, per 24 hours:
  **Serengeti TZS 178,850 (about USD 67)**; **Tarangire, Lake Manyara and Arusha National Park TZS 127,750 (about
  USD 48)** — these four are the tariff's "entry high" rates, valid 16 May 2026 to 14 March 2027; **Kilimanjaro
  TZS 178,850 (about USD 67)**, one rate to 30 June 2027. Children 5-15 (non-resident): Serengeti and Kilimanjaro
  TZS 51,100, the other three TZS 38,325. The tariff lists no entrance rate yet for 15 March 2027 onwards: write once,
  where the season matters, "TANAPA has not yet listed its rates from 15 March 2027" (no "less from 15 March to
  15 May", no 70.80 / 53.10). Fee-basis sentence, word for word, once where a TANAPA fee first appears: "These are
  TANAPA's 2026/27 tariff rates, listed in Tanzanian shillings with 18% VAT included." USD equivalents use the Bank of
  Tanzania mean rate of TZS 2,681 per USD on 1 December 2026 (money-tanzania's source) and are written "about USD 67" /
  "about USD 48"; models that add fees use USD 67 and USD 48 per person per 24 hours (recompute every total and every
  per-person figure). Other TANAPA lines from the same data (category filter changed in the URL), amounts in
  safari-tanzania only unless a model prices them: concession fee, non-resident adult per night, Tarangire, Lake
  Manyara, Arusha and Kilimanjaro TZS 102,200 all year; Serengeti TZS 153,300 listed only for July-September 2026
  (no amount listed for other months: say so in one plain sentence in safari-tanzania); vehicle entry, locally
  registered 2,001-3,000 kg, TZS 35,000; licensed guide entry TZS 0; camping crew entry TZS 1,500. Source entry
  (use exactly): label "Tanzania National Parks (TANAPA) · Tariff 2026/27 (entrance fees)", url the API URL above,
  supports stating the amounts used, checkedOn "2026-12-05". Remove the 2023/24 PDF source wherever no amount still
  rests on it. Fees for the Ngorongoro Conservation Area (operators list USD 70.80; crater service fee USD 295) are
  NOT TANAPA and do not change. Packages that include park fees (Nkollo, Altezza, Go Serengeti, Avocet...) keep
  their package prices; only the fee lines and DIY models change.
- **Exchange rate everywhere:** "TZS 2,681" per USD (Bank of Tanzania mean, 1 December 2026); no 2,680.
- **money-tanzania:** park fees are listed in shillings now; do not say park fees are paid in US dollars.

## Round 16 decisions (2026-12-05, writer session 3; REPLACES the round-15 TANAPA amounts)
- **TANAPA amounts are before VAT.** The 2026/27 tariff data lists each non-resident amount as the 2023/24 net USD
  figure x TZS 2,555 (Serengeti 178,850 = 70 x 2,555; Tarangire 127,750 = 50 x 2,555), and the 2023/24 PDF says "All
  charges are VAT (18%) exclusive". A visitor pays the listed amount plus 18% VAT. Per non-resident adult per 24 hours,
  with VAT: **Serengeti TZS 211,043 (about USD 79)**; **Tarangire, Lake Manyara and Arusha National Park TZS 150,745
  (about USD 56)** (both valid 16 May 2026-14 March 2027); **Kilimanjaro TZS 211,043 (about USD 79)** to 30 June 2027.
  Children 5-15: TZS 60,298 (Serengeti, Kilimanjaro) and TZS 45,224 (the other three). Concession, non-resident adult
  per night: TZS 120,596 (about USD 45) in Tarangire, Lake Manyara, Arusha and Kilimanjaro; Serengeti TZS 180,894
  (about USD 67) listed for July-September 2026 only. Locally registered vehicle 2,001-3,000 kg TZS 41,300; Gol kopjes
  vehicle entry TZS 30,149; camping crew TZS 1,770. Models add USD 79 and USD 56 per person per 24 hours.
  Fee-basis sentence, word for word, once where a TANAPA fee first appears: "TANAPA's 2026/27 tariff lists its fees
  in Tanzanian shillings before 18% VAT; the amounts here include the VAT." Sources: the round-15 API entry (supports:
  the net shilling amounts used) AND the 2023/24 PDF (supports: "All charges are VAT (18%) exclusive"; the same net
  amounts in USD). "TANAPA has not yet listed its rates from 15 March 2027" stays.
- **Nkollo model (owner safari-tanzania):** the package includes the round-trip airport transfer, so no separate JRO
  line: about USD 5,350 for two, about USD 2,680 each, about USD 6,970 with London flights.
- **tanzania-trip-cost totals:** budget USD 5,070 (2,540 each); mid-range USD 7,800 (3,900 each; 9,420 with London
  flights); comfort USD 14,320 (7,160 each). Guides quoting them copy them.
- **Arusha-Lodoare gate:** keep round 6 ("about 160 km, about two hours of driving"; the NCAA's own figure). An
  operator's longer range may follow once, attributed, in ngorongoro-crater only.
- **Long-haul flight:** the GBP 625 / USD 810 sentence stays word for word; a guide may add KAYAK's typical range from
  the same page ("Returns on the route more typically cost GBP 732 to 1,076, about USD 950 to 1,400 each").
