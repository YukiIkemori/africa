# Rwanda edition log

## Stage

**english-drafted, paused (2026-12-02 06:45 UTC).** On 2 Dec 2026 Yuki asked for one country at a time (South Africa → Kenya → Tanzania → Namibia → Rwanda). Rwanda is paused until the coordinator restarts it. Translation is out of scope until Yuki asks (Yuki, 2026-12-01 22:10Z: English only, through the check).

- Branch: `claude/rwanda-english`. Draft PR: YukiIkemori/africa#11. Keep it a draft; checks are skipped on drafts.
- Head commit: see `git log -1 origin/claude/rwanda-english`.
- Guides: 19 in `content/rwanda/en/`. Every guide has `review.status: drafted` and no `factCheckedOn`; the precheck and the review set those later.
- Photos: at least 4 per guide, 89 entries in `content/rwanda/photos.json`. The ledger entry `rwanda-9-days-3` (zebra) is unused; drop it or use it before publishing.

## Blind scores (third-party scorers that did not write or edit the guide; target 8.5)

16 of 19 guides passed. The latest score for each:

| Guide | Latest score | State |
|---|---|---|
| akagera | 8.6 | passed |
| best-time-rwanda | 8.7 | passed |
| entry-rwanda | 8.6 | passed |
| first-trip-rwanda | 8.5 | passed |
| gorilla-trekking-rwanda | 8.6 | passed |
| health-and-safety-rwanda | 8.6 | passed |
| kigali | 8.6 | passed |
| musanze | 8.5 | passed |
| nyungwe | 8.6 | passed |
| rwanda-5-days | 8.6 | passed |
| rwanda-9-days | 8.6 | passed |
| rwanda-trip-cost | 8.6 | passed |
| solo-female-travel-rwanda | 8.5 | passed |
| transport-rwanda | 8.5 | passed |
| volcanoes-national-park | 8.5 | passed |
| where-to-stay-rwanda | 8.7 | passed |
| food-rwanda | 8.4 | **fix list ready, not applied**: `docs/runbooks/rwanda-english/fix-food5.md` |
| festivals-and-events-rwanda | 8.4 | **fix list ready, not applied**: `docs/runbooks/rwanda-english/fix-festivals5.md` |
| money-rwanda | 8.4, then fix 5 applied | **needs a fresh blind score**; fix 5 is in the guide |

Passed guides also had light polish rounds for accuracy and consistency after passing.

## Restart here

1. Apply `fix-food5.md` and `fix-festivals5.md` (in `docs/runbooks/rwanda-english/`), then get fresh blind scores for food, festivals and money. Use `scorer-brief.md` and the rulings at the end of `shared-facts.md`.
2. Run the finish gate:
   - `article_check` on each slug (only the factCheckedOn error is allowed at this stage);
   - `python3 tools/edition_lint.py rwanda` (0 errors) and `--urls`;
   - `cd site && python3 generate.py --origin https://africavela.com && python3 ../tools/validate.py --origin https://africavela.com`;
   - `python3 -m unittest discover -s tools -p 'test_*.py'`.

   As of 2 Dec 02:04 UTC: build and validate passed, 344 unit tests passed (1 skipped), and lint gave 0 errors with 26 warnings (official names such as RwandAir, OpenStreetMap, CityBlue and EcoCenter, and one Kinigi box with two hotels).
3. Finish `docs/runbooks/rwanda-handoff-english.md`, then update PR #11's body. Keep the PR a draft.

The writers' build scripts were in `.work/rwanda/` (git-ignored) and may be gone after a container restart. If they are, edit the JSON directly. The JSON in git is the source of truth.

## Edition rules decided during the writing (full list in `docs/runbooks/rwanda-english/shared-facts.md`)

- **Meals outside Kigali (Yuki's rule "Price each item locally").** No Musanze, Nyungwe or Huye restaurant publishes a dated menu. Meals there are left out of the totals, with one plain sentence saying why. Full-board lodge meals stay in the totals, and Kigali meals use Kigali menus (SipStack, Afrika Bite).
- **Distances.** Kigali–Musanze is about 90 km from Nyabugogo. Musanze–Kinigi is 13 km. Kigali centre–Kinigi is 105 km. KGL to the park HQ is 117 km. Akagera–Kinigi is 216 km.
- **Red Rocks** is about 9 km by road *south* of Musanze bus park (OSM way 261808347).
- **Driver-guide.** About USD 350 a day plus about USD 40 a day for the driver's room and meals.
- **Low-season permit.** USD 1,050 from November to May. It needs two paid nights in Akagera and/or Nyungwe (or one in each, consecutive) and one paid activity there. The application is online through RDB.
- **Reschedule fee.** 20%: USD 300 on the full permit, USD 210 on the low-season permit.
- **Hotel Muhabura.** No dated rate; the guides say to ask the hotel for a quote.
- **Advisories.** Use the strictest of the UK, Canada, Germany and France. The US page returns 403 and is not cited. No route goes to Lake Kivu, Rusizi or Kamembe.

## Open items

- **No dated price found:**
  - a budget lodge in Kinigi;
  - any Musanze, Nyungwe or Huye menu;
  - the Ritco timetable;
  - Buhanga Eco-Park's distance;
  - Heaven's cooking class;
  - Huye Mountain Coffee's tour;
  - Red Rocks.
- **Unsourced or unpublished:**
  - which side of the road Rwanda drives on;
  - how a visitor registers for MTN MoMo;
  - an ATM or bureau in KGL arrivals;
  - 2027 Tour du Rwanda stage towns (not yet published).
- **Akagera Karenge guide fee:** RWF 20,000 and RWF 30,000 conflict between park pages.
- **Huye Mountain Coffee** `/rates/` page showed injected text; it was ignored and not cited.
- **Not added:** FESPAD and the Basketball Africa League, because no organiser page with 2027 dates was readable.
- **Site config, not the guides:** `site/stay-boxes.json` has no Rwanda `events` rows and `calendar.json` has no Rwanda rows. Decide at publish whether the festivals guide gets a festival-dates Stay22 box (Ubumuntu 12–18 July 2027, Peace Marathon 12–13 June 2027, Tour du Rwanda 19–28 February 2027).

## Blocked or unreadable domains (lint `--urls`, 2 Dec 2026; usually bot protection, not dead pages)

- **Read with `tools/readpage.py` or the PDFs, but refused or failed in lint:**
  - visitakagera.org and visitnyungwe.org (403);
  - visitrwanda.com (000/500 on some pages);
  - travel.gc.ca (000);
  - kwitaizina.rw (000);
  - rdb.rw news (000);
  - millecollines.rw (406);
  - kariburwanda.com (406);
  - huyemountaincoffee.com (000);
  - theculturetrip.com (000);
  - wisc.pb.unizin.org (403).
- **Nominatim:** one Nominatim query URL in kigali (Rebero) returns 403. Replace it with an OSM object link at review.
- **Not cited:** travel.state.gov (403) and Trip.com (robots refuse).

## Claims resting on pages that could not be opened as text

- The Nyungwe and Akagera price PDFs did not parse with readpage in some runs. Their figures were read from the PDFs by the writers and cross-checked by scorers where the text parsed.
- The Umuganura date rests on Presidential Order 062/01 (Official Gazette p. 28), a scan read from a rendered image.
- The RURA fuel-cap communiqué is an image PDF and was read the same way.
