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
