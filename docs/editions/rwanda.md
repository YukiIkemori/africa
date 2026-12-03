# Rwanda edition log

## Stage

**english-drafted, finish gate passed (2026-12-03).** The English writing stage is complete; next is the
acceptance (`africavela-precheck-english`, then `africavela-review-english`) by an agent that did not write it.
Translation is out of scope until Yuki asks (Yuki, 2026-12-01 22:10Z: English only, through the check). The
country stays `hidden`; `site/country-policy.json` was not touched.

- Branch: `claude/lucid-fermat-kh523i` (all of `claude/rwanda-english` plus `main`; this session could not push to
  `claude/rwanda-english`). Draft PR: YukiIkemori/africa#22 (replaces #11, whose branch this session could not push to). Keep it a draft.
- Head commit: content and scores final at `12c4c54`; later commits only touch these handover docs (`git log -1 origin/claude/lucid-fermat-kh523i`).
- Guides: 19 in `content/rwanda/en/`. Every guide has `review.status: drafted` and no `factCheckedOn`,
  `photosApprovedOn` or `offersCheckedOn`.
- Photos: 4-6 per guide, 84 entries in `content/rwanda/photos.json`, none reused, every one used.
- Writer's handoff with per-guide scores by round, fixes and open items: `docs/runbooks/rwanda-handoff-english.md`.
  Score log: `docs/runbooks/rwanda-english/scores.md`.

## Final blind scores (fresh scorer each round; target 8.5; all 19 passed)

| Guide | Final | Guide | Final |
|---|---:|---|---:|
| akagera | 8.6 | musanze | 8.5 |
| best-time-rwanda | 8.7 | nyungwe | 8.6 |
| entry-rwanda | 8.8 | rwanda-5-days | 8.8 |
| festivals-and-events-rwanda | 8.6 | rwanda-9-days | 8.6 |
| first-trip-rwanda | 8.6 | rwanda-trip-cost | 8.8 |
| food-rwanda | 8.6 | solo-female-travel-rwanda | 8.6 |
| gorilla-trekking-rwanda | 8.8 | transport-rwanda | 8.6 |
| health-and-safety-rwanda | 8.7 | volcanoes-national-park | 8.7 |
| kigali | 8.8 | where-to-stay-rwanda | 8.6 |
| money-rwanda | 8.7 | | |

Each guide changed after it passed got one more blind score; the table gives that last score.

## Lineup changes

- `lake-kivu` was replaced by `musanze` (UK, Canada and Germany advisories for the DRC border). No other change.

## Edition rules decided during the writing (full list in `docs/runbooks/rwanda-english/shared-facts.md`)

- **Meals outside Kigali (Yuki's rule "Price each item locally").** No Musanze, Nyungwe or Huye restaurant publishes a dated menu. Meals there are left out of the totals, with one plain sentence saying why. Full-board lodge meals stay in the totals, and Kigali meals use Kigali menus (SipStack, Afrika Bite).
- **Distances.** Kigali–Musanze is about 90 km from Nyabugogo. Musanze–Kinigi is 13 km. Kigali centre–Kinigi is 105 km. KGL to the park HQ is 117 km. Akagera–Kinigi is 216 km.
- **Red Rocks** is about 9 km by road *south* of Musanze bus park (OSM way 261808347).
- **Driver-guide.** About USD 350 a day plus about USD 40 a day for the driver's room and meals.
- **Low-season permit.** USD 1,050 from November to May. It needs two paid nights in Akagera and/or Nyungwe (or one in each, consecutive) and one paid activity there. The application is online through RDB.
- **Reschedule fee.** 20%: USD 300 on the full permit, USD 210 on the low-season permit.
- **Hotel Muhabura.** No dated rate; the guides say to ask the hotel for a quote; it is kept out of hotel boxes.
- **Advisories.** Use the strictest of the UK, Canada, Germany and France. The US page returns 403 and is not cited. No route goes to Lake Kivu, Rusizi or Kamembe.
- **Plans (round 7, 2-3 Dec).** No pre-dawn chimpanzee trek in any plan (the 05:30 start means the Nyungwe forest road before sunrise; the daytime colobus walk and canopy walkway at USD 40 are used instead). No arrival after dark (arrive by 17:00). Every activity in the totals (Akagera boats USD 35/45, night drive USD 40).
- **Caves.** About 4 km west of Musanze, about 11 km and a quarter hour from the park office at Kinigi; visits report at 07:00 at the park headquarters (RDB).
- **Totals.** Trip-cost per person, low season: USD 4,650 / 5,490 / 6,520; nine days mid-range for two: 10,640 (low), 10,960 (15 Dec-Feb), 11,620 (October), 11,960 (June-Sep); five days USD 6,900 for two.

## Open items

- **No dated price found:**
  - a budget lodge in Kinigi;
  - any Musanze, Nyungwe or Huye menu;
  - the Ritco timetable;
  - Buhanga Eco-Park's distance;
  - Heaven's cooking class;
  - Huye Mountain Coffee's tour;
  - Red Rocks.
- **Unsourced or unpublished (added 3 Dec):** a dated mid-range Musanze hotel rate; One&Only Gorilla's Nest rate; Bisate and Magashi conservation levies; the Nyungwe colobus walk start time; Kitabi lodges' park agreement; an evacuation provider with a published price; Kwita Izina access for independent visitors; Hobe and Rwanda Film Festival dates (undated Visit Rwanda page); Kigali ride-hailing.
- **Unsourced or unpublished:**
  - which side of the road Rwanda drives on;
  - how a visitor registers for MTN MoMo;
  - an ATM or bureau in KGL arrivals;
  - 2027 Tour du Rwanda stage towns (not yet published).
- **Uwinka café cash policy** is inferred from the park's cashless price sheet.
- **RDB pages:** the Fossey tomb page contradicts itself on what remains (the guides follow "All that remains today is the graveyard"); RDB's "90-minute drive" is read as Kigali (Nyabugogo) to Musanze, not to Kinigi.
- **Yellow-fever transit** (entry) rests on the 2023 WHO country list, which has no transit clause for Rwanda; CDC's page is 403.
- **Eid 2027** dates in festivals (9 March, 16 May) differ by a day from festivals-and-events-kenya; both are moon-dependent.
- **Musanze Agri Market hours** in food rest on a tour blog; musanze dropped them.
- **Region map:** spec fixed in `docs/research/area-maps/regions-rwanda.json`; build when the guides are reviewed (validate rejects maps for unpublished guides).
- **Akagera Karenge guide fee:** RWF 20,000 and RWF 30,000 conflict between park pages.
- **Huye Mountain Coffee** `/rates/` page showed injected text; it was ignored and not cited.
- **Not added:** FESPAD and the Basketball Africa League, because no organiser page with 2027 dates was readable.
- **Site config, not the guides:** `site/stay-boxes.json` has no Rwanda `events` rows and `calendar.json` has no Rwanda rows. Decide at publish whether the festivals guide gets a festival-dates Stay22 box (Ubumuntu 12–18 July 2027, Peace Marathon 12–13 June 2027, Tour du Rwanda 19–28 February 2027).

## Blocked or unreadable domains (lint `--urls`, 3 Dec 2026; no 404; usually bot protection, not dead pages)

- **Read with `tools/readpage.py` or the PDFs, but refused or failed in lint:**
  - visitakagera.org and visitnyungwe.org (403);
  - visitrwanda.com (000/500 on some pages);
  - kwitaizina.rw (000);
  - rdb.rw news (000);
  - millecollines.rw (406);
  - kariburwanda.com (406);
  - huyemountaincoffee.com (000);
  - theculturetrip.com (000);
  - wisc.pb.unizin.org (403).
- **Nominatim:** one Nominatim lookup URL in nyungwe returns 403. Replace it with an OSM object link at review.
- **Not used:** eac.int (403) and CDC Yellow Book (403).
- **Not cited:** travel.state.gov (403) and Trip.com (robots refuse).

## Claims resting on pages that could not be opened as text

- The Nyungwe and Akagera price PDFs did not parse with readpage in some runs. Their figures were read from the PDFs by the writers and cross-checked by scorers where the text parsed.
- The Umuganura date rests on Presidential Order 062/01 (Official Gazette p. 28), a scan read from a rendered image.
- The RURA fuel-cap communiqué is an image PDF and was read the same way.
- One&Only Gorilla's Nest returned no readable text; it is named without a price.
- Some sources re-read on 3 Dec before midnight UTC still carry `checkedOn` 2026-12-02; sources read later carry 2026-12-03.
