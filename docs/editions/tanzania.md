# Tanzania edition log

## Stage

**english-reviewed (2026-12-05).** Independent acceptance (a Claude session that did not write, fix or score the
edition) on `claude/project-thread-4akoe9`, from the writer's head `ed1f0f3` (draft PR #10, superseded by the
acceptance PR; all its commits are included). All 21 guides `review.status: published` with fact, photo and offer
dates 2026-12-05 (approved by Yuki on the decision card, 5 December). The country stays `hidden`. Translations start
from the merged commit.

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
