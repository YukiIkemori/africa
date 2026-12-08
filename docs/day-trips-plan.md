# Day trips from the main cities (English, December 2026)

Yuki, 8 December 2026 (handover note `africavela-next-articles-handoff.md`, item 1, day trips only): add day-trip
guides from the main cities, English first, then an independent review, 14 languages, review, and publish all 15
languages together. Family travel and SIM/eSIM guides are another thread's work.

Model: AsiaVela's day-trip guides in `YukiIkemori/mononippon` `asiavela/content/` (`thailand/en/day-trips-from-bangkok.json`,
`japan/en/day-trips-from-tokyo.json`, `south-korea/en/day-trips-from-seoul.json`, `vietnam/en/day-trips-from-hanoi.json`,
`kazakhstan/en/day-trips-from-almaty.json`): `kind: planning`, one guide per city in that city's country folder, a ranking
for a first trip, one section per main trip (how to get there, how long one way, what it costs, what to see), a
cost-for-two section, shorter trips, trips that are better with a night, choosing by day of week and conditions,
guided tour or self-drive, FAQs. AfricaVela has no tour partner (Stay22 only): never point the reader at a tour box.

Stay22 (Yuki): every new guide carries Stay22 hotel links with real hotels, the same ones the city's stay guide picked.
Each day-trip guide has a `site/stay-picks.json` entry (the practical-guide exception with `after`, like the safari
guides) that shows the named hotels of the city's base districts.

| # | Folder / slug | Stay picks (guide · bases) | Trips a reader expects (must cover) |
|---|---|---|---|
| 1 | `south-africa/day-trips-from-cape-town` | where-to-stay-cape-town · Gardens and Oranjezicht, V&A Waterfront and De Waterkant, Sea Point | Cape Point and Boulders penguins (Cape Peninsula loop, Chapman's Peak), the Winelands (Stellenbosch, Franschhoek, wine tram), Hermanus whales (season), Robben Island (half day), West Coast National Park (flowers), Cape Agulhas/Overberg as a night |
| 2 | `south-africa/day-trips-from-johannesburg` | where-to-stay-south-africa · Johannesburg · Rosebank, Sandton and the airport | Pretoria (Union Buildings, Voortrekker Monument, Freedom Park), Cradle of Humankind (Maropeng, Sterkfontein), Pilanesberg, Soweto and the Apartheid Museum (half day), Magaliesberg, Gautrain use, Kruger and Sun City as a night |
| 3 | `south-africa/day-trips-from-durban` | where-to-stay-south-africa · Durban · Umhlanga | Valley of a Thousand Hills, Drakensberg long day, Hluhluwe-iMfolozi, iSimangaliso/St Lucia, Pietermaritzburg and the Mandela capture site, the South Coast (Oribi Gorge), uShaka |
| 4 | `kenya/day-trips-from-nairobi` | where-to-stay-nairobi · Karen and Lang'ata, Westlands, Kilimani and the city centre | Nairobi National Park, Sheldrick elephant orphanage and Giraffe Centre (half day), Lake Naivasha and Hell's Gate, Lake Nakuru, Ngong Hills, Karura Forest, Amboseli and the Mara as a night, SGR use |
| 5 | `tanzania/day-trips-from-arusha` | where-to-stay-tanzania · Arusha town | Arusha National Park, Tarangire, Lake Manyara, Ngorongoro Crater long day, Materuni waterfalls and coffee (Moshi), Chemka hot springs, Lake Duluti, Serengeti as nights; TANAPA fees in TZS with USD as a guide |
| 6 | `tanzania/day-trips-from-stone-town` | where-to-stay-zanzibar · Stone Town (Shangani and the old town) | Prison (Changuu) Island, a spice farm, Jozani forest red colobus, Mnemba snorkelling, Nakupenda sandbank, Safari Blue / Menai Bay, Nungwi and the east coast, Pemba or Mafia as nights |
| 7 | `rwanda/day-trips-from-kigali` | where-to-stay-rwanda · Kigali · Kiyovu and the city centre, Kigali · Remera, Kimihurura and Nyarutarama | Akagera (long day), Nyanza King's Palace and Huye (Ethnographic Museum), memorial sites (Nyamata, Ntarama, Murambi), Lake Muhazi, gorilla trekking as a long day versus a night in Kinigi |
| 8 | `namibia/day-trips-from-swakopmund` | where-to-stay-namibia · Swakopmund town centre | Sandwich Harbour (4x4), Walvis Bay lagoon kayak/catamaran, the dunes (Dune 7, Living Desert tour, sandboarding), the Moon Landscape and Welwitschia drive (permit), Cape Cross seals, Spitzkoppe, Skeleton Coast as a night |

Rules: `CLAUDE.md`, `docs/english-edition-rules.md` (sections 1-12, 14, 15 and the finish gate), the country writing
briefs and the reviewed guides each one links to (transport, the destination guides, park fees). Shared facts must
match the reviewed guides or correct them with a newer official page, recorded in `review.notes`.

Workflow (Yuki, 8 December 2026): one writer per guide (skill `africavela-write-english`, without the writer's own
blind-score loop); then one blind score by a fresh worker, whose finding list is the contract; the reviewer (not the
writer) fact-checks and fixes to that list in at most two rounds; a fresh checker closes by checklist (no re-score);
`review.status: "reviewed"`; then 14 languages (one Sonnet worker per language), a full fidelity check by another
worker, a 150-sentence sample per language, and publication in all 15 languages together.

Status (8 December 2026): **public** in all 15 languages. All eight guides closed by checklist after one score each;
14 languages translated, every string read by a separate fidelity checker (about 450 fixes), a cross-language sweep of
about 60 misread English sentences in every language (about 380 strings fixed), and a 150-row sample per language from
the eight guides (seeds 5237-5718 in `docs/editions/<country>.md`): all 14 passed (0-3 rows with an error, at most 1
serious); cs, hu and ro read through once more.
