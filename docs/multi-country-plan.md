# Multi-country trips and border crossings (English, December 2026)

Yuki, 7 December 2026: add two or three guides for trips that cross borders (Kenya + Tanzania, South Africa +
Namibia), with Stay22 hotels, English first, stopping once the English passes review (status `reviewed`; the pages
stay off the site until they are translated and published). Model: AsiaVela's cross-border guides in
`YukiIkemori/mononippon` `asiavela/content/` (`hong-kong/en/hong-kong-and-macau-7-days.json`,
`hong-kong/en/hong-kong-to-macau.json`, `cambodia/en/bangkok-to-siem-reap.json`,
`kazakhstan/en/central-asia-14-days.json`): a cross-border guide lives in the folder of one country and its
`hotelBases` may name stops in the other.

| # | Folder / slug | Kind | Booking decision it answers |
|---|---|---|---|
| 1 | `kenya/kenya-and-tanzania-14-days` | itineraries | How to join the Maasai Mara and the northern Tanzania parks (Serengeti, Ngorongoro, Tarangire) in one trip and end on Zanzibar: which order, where to cross (Namanga by road, or a flight), two visas or one, park fees, nights per stop, the all-in cost. |
| 2 | `namibia/south-africa-and-namibia-14-days` | itineraries | Cape Town to Windhoek by self-drive (Cederberg, the Orange River at Vioolsdrif–Noordoewer, Fish River Canyon, Sossusvlei, Swakopmund): the one-way cross-border rental and its paperwork, the border post's hours, fuel and distances, nights per stop, the all-in cost. |
| 3 | `tanzania/nairobi-to-arusha` | itineraries | The Nairobi–Arusha crossing on its own: shared shuttle, private transfer or flight; the Namanga one-stop border post step by step; Tanzania's e-visa and the yellow-fever rule; where to sleep the night before and after; a short plan around it. |

Rules: `CLAUDE.md`, `docs/english-edition-rules.md` (sections 1-12, 14, 15 and the finish gate), the country
writing briefs (`docs/kenya-writing-brief.md`, `docs/tanzania-writing-brief.md`, `docs/south-africa-writing-brief.md`,
`docs/namibia-writing-brief.md`), and the reviewed guides they link to (entry, transport, safari, self-drive,
trip-cost). Shared facts (visa, fees, border rules) must match the reviewed entry and transport guides or correct them
with a newer official page, recorded in `review.notes`.

Workflow: one writer per guide (skill `africavela-write-english`), then an independent precheck and review of each
guide by a worker that did not write it (`africavela-precheck-english`, `africavela-review-english`), then the
coordinator builds, validates and merges with `review.status: "reviewed"`.

## Status (2026-12-07): English reviewed

All three guides are `review.status: "reviewed"` (registry too): written by one worker each, scored blind
(8/10 each), then fact-checked in full, fixed to the score list and photo-checked by a different worker. `reviewed` is
not rendered (only `published` is), so nothing is live; next step is translation (skill `africavela-translate`),
translation review, then `published` in all 15 languages.

| Guide | Plan | All-in (two sharing, ground) |
|---|---|---|
| kenya/kenya-and-tanzania-14-days | Nairobi 1, Mara Triangle 3 (fly-in package), Nairobi 1, fly Wilson-Arusha, Tarangire 1, Serengeti 2, Ngorongoro highlands 1, Stone Town 1, Nungwi 3 | about USD 14,800 |
| namibia/south-africa-and-namibia-14-days | Cape Town 2, Cederberg 2, Orange River 1, Fish River Canyon 1, Aus 1, Sesriem 2, Swakopmund 3, Windhoek 1; one-way Bushlore 4x4 | about NAD 160,400 |
| tanzania/nairobi-to-arusha | Nairobi 1, Riverside shuttle through Namanga (one hall, 15-45 min), Arusha 1; flights compared | about USD 690 |

Open items:
- Flightlink one-way fares sit behind a bot wall; the Kenya + Tanzania budget uses its published return fares (said once).
- 2027 rates not yet published for the Aero Club and four Tanzanian camps (2026 rates used); TANAPA lists the Serengeti
  special-campsite fee only to September 2026; AirKenya's 2027 timetable not out.
- immigration.go.tz renders no text to scripts: Namanga's 24-hour listing rests on entry-tanzania's read of 2026-12-05.
- South Africa publishes no hours for Vioolsdrif (Namibia lists Noordoewer as 24 hours); Deadvlei shuttle about NAD 260
  is a press-report fare; Kolmanskop has no official ticket price online.
- Kenya's compulsory travel-insurance premium is unpublished (outside the totals).
- Found in other guides (not edited here, to keep their translations): the Central Bank of Kenya bulletin PDF behind
  KES 129.96 returns 404 in about 16 Kenya/Tanzania guides (current page: centralbank.go.ke/exchange-rates/);
  money-kenya also cites a dead CBK bureaux PDF; tanzania-10-days adds no VAT to Kati Kati and Ngorongoro Farm House
  although both rate tables exclude taxes.
