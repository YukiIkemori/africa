# Mauritius edition log

## Stage

**English: partly drafted, not complete (handed over early, 2026-12-01).** Branch `claude/mauritius-english`, draft [PR #9](https://github.com/YukiIkemori/africa/pull/9). The session ran out of usage, so the stage is not `english-drafted`: 16 of 20 planned guides exist as files, and only 8 of them have passed every check. No translation (Yuki, 2026-12-01: English only). Build and `validate.py` with origin `https://africavela.com` pass (106 pages, 0 indexable); Mauritius stays `hidden`. Nothing was blind-scored, `edition_lint --urls` was not run, no Stage-B work was started.

## Guides

Complete (`article_check` shows only the release-only `factCheckedOn`; 4-5 photos each, `review.status` `drafted`):
`entry-mauritius`, `health-and-safety-mauritius`, `solo-female-travel-mauritius`, `transport-mauritius`, `best-time-mauritius`, `festivals-and-events-mauritius`, `chamarel-and-black-river-gorges`, `belle-mare-and-the-east`.

Written but with open work (the writer was stopped mid-way; read each before relying on it):
- `first-trip-mauritius`, `money-mauritius`: complete text; they link to `mauritius-trip-cost`, which does not exist yet (link error until it is written).
- `where-to-stay-mauritius`: text written, 2 photos only (4 needed); hotel rates and meal plans partly unverified.
- `food-mauritius`: text written, 0 photos.
- `flic-en-flac-and-the-west`: text written, 0 photos.
- `le-morne`: text written, 4 photos; one `article_check` problem not looked at.
- `blue-bay-and-mahebourg`: text written with 5 photos; one `article_check` problem not looked at.
- `mauritius-10-days`: text and route map written, 4 photos; one `article_check` problem not looked at (probably the missing trip-cost link).

Not written (empty stubs were removed from the branch; copies in `.work/stubs/`, not committed): `port-louis` (5 photos already approved in `photos.json`), `grand-baie-and-the-north`, `mauritius-7-days` (+ its route map), `mauritius-trip-cost`.

`content/mauritius/registry.json` still lists all 20 planned guides (status `drafted`); the generator builds without the four missing ones.

## Still to do (for whoever continues)

1. Write the four missing guides; photos for `food`, `flic-en-flac`, `le-morne`, `where-to-stay`; route map for the 7-day itinerary.
2. `mauritius-trip-cost` must price **nine nights** (10 days = 9 nights), not "ten nights" as the plan table says; use the shared figures below.
3. Add Mauritius rows to `site/official-sources.json`, `site/calendar.json` (2027 holidays from the festivals guide) and `site/stay-boxes.json`; `routes.json` rows if the generator needs them.
4. The finish gate: `article_check` for each guide, `edition_lint mauritius` and `--urls`, build and validate, unit tests, then a blind score per guide by a worker that did not edit it (fix to 8.5).
5. Two festivals/entry-level checks the reviewer owns: 2027 public holidays are official: Cabinet highlights of 28 August 2026, item 3 (PMO); the calendar rows follow that list; the keywords of `festivals-and-events-mauritius` and `food-mauritius` may need a third entry if the check asks for it.

## Shared facts to keep identical across guides

Tourist fee EUR 3 per night, age 12 and over, from 1 Oct 2025 (MRA). Customs rates 30 Nov to 6 Dec 2026: EUR 1 = Rs 52.1352, USD 1 = Rs 47.8163, GBP 1 = Rs 62.2915. Fuel from 29 Sep 2026: petrol Rs 77.70, diesel Rs 78.35 a litre (STC). Chamarel Geopark: non-resident adult Rs 800, child 5-11 Rs 400, under 5 free (venue FAQ); Ebony Forest Rs 600; distillery with tasting Rs 800. Cyclone season 1 November to 15 May (Mauritius Meteorological Services; France says November to April). Dolphin watching only 06:00 to noon, swimming with dolphins 06:00 to 09:00. Airport road distances (OSRM): Blue Bay 11 km, Flic en Flac 47 km, Port Louis 47 km, Belle Mare 48 km, Le Morne 49 km, Grand Baie 72 km. Emergency numbers 999/112 police, 114 ambulance, 995/115 fire, 177 coastguard.

## Open items and pages that could not be read

- US State Department advisory (403, Cloudflare): not read, said so in the guides; the "US Level 2" in the research came from a secondary report and is not used.
- Not opened: Bank of Mauritius (TLS), the official All in One Travel Form site (404), tourismmauritius.mu / gov.mu / mobis.mu / ntc.mu (proxy errors), MCB and SBM bank pages (script-rendered), Mauritius Ministry of Health bulletins and the yellow-fever country list, the airport operator's site.
- Hotel rates come from KAYAK and Mr & Mrs Smith (hotel own sites gave no rate text); meal plans partly unstated. LUX* Le Morne's closure (1 May to 31 October 2027) rests on the Mr & Mrs Smith page only.
- Metro Express fares were read by eye from 2023 images on the official page; bus fares and hours from expat.com (secondary). Airport taxi fares come from the official 2026 fare list (Blue Bay MUR 1,000 to MUR 3,500 for the north, east and Le Morne; 10-20% night charge 23:00-05:00); hire car from Mauritius Car Rental (USD 61/65 per 24-hour day).
- October 2026 unrest and curfew (Germany's page, updated 1 Dec 2026): referenced in `transport-mauritius` in one sentence; check `health-and-safety`, `first-trip` and `entry` against it. Ebola entry restrictions (DR Congo, South Sudan) are in `entry-mauritius`.
- "Plaine Magnien" as the airport address is from OpenStreetMap, not an airport page.
- No source for sea temperature or seasonal wind direction was found, so `best-time-mauritius` does not match coast winds as the plan asked; the line "the east takes the trade winds" in `country.json` is unsourced.
