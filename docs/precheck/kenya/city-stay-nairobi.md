# English precheck: where-to-stay-nairobi (7 December 2026)

Prechecker: Claude (precheck agent; did not write the guide). Branch `claude/project-thread-knahy5`, not committed
by the prechecker. Pages were read with WebFetch (curl blocked by the proxy). Each read is saved, with URL and
date, under `.work/precheck/kenya/pages/`. Ledger: `docs/precheck/kenya/english-claims.json` (this slug only).

## Claims

90 current claims: ok 75, unverifiable 7 (7.8%), general 8. Resolved 17: fixed 14, softened 3, removed 0.
`claims.py check kenya where-to-stay-nairobi`: 0 problems.

Self-sample: 15 random `ok` claims (seed 1207), with each quote re-found in the saved page text and checked
against the sentence. Misses: 0. One borderline case: "mostly on the Expressway" (JKIA-Westlands). The transfer
page does not name the route. The UK advice names Mombasa Road or the Expressway.

## Fixes by kind

- Wrong fact (6):
  - Karura is "1,041 hectares of forest", not of indigenous trees; indigenous trees cover 260 ha.
  - The National Museum page mentions no fossils. The gallery is now "on early humans and their Stone Age tools".
  - Lions do not graze. The park sentence now has rhinos, giraffes and zebras with the skyline behind them, and
    lions on the move at the 06:00 opening.
  - The nursery's elephants no longer "run out of the forest for their milk bottles". They come for the midday
    milk feed and mud bath.
  - France: Nairobi's four districts are "déconseillées", not "only for a compelling reason". The text now says
    "advises against", as in health-and-safety-kenya.
  - Emakoko: Expert Africa gives an ideal stay of 2 nights, not a minimum. The clause was removed.
- Price drift (2): Wilson-JKIA car USD 25 → about USD 22 (USD 22.29 on 7 Dec). JKIA-centre "from about USD 20" →
  about USD 18 (USD 18.26).
- Date or condition (2): The Panari rate is undated on its page. The rate line now says "undated rate, listed in
  December 2026", and its table cell says "(undated)".
- Unsourced detail softened (3):
  - Hemingways "on Mbagathi Ridge" (body) → "looking out to the Ngong Hills".
  - Monarch "on Rose Avenue" (body) dropped.
  - Upper Hill "about 4 km west of the CBD, office district of new towers" came from Wikipedia. It is now
    "the commercial district beside the centre".
- Banned source removed: Giraffe Manor "1930s manor house" → "manor house", because the page only says "harking
  back to the 1930s". Kilimani's Adam's Arcade (Wikipedia) dropped. Both Wikipedia sources were removed.
- Sources added: etakenya.go.ke eligibility (USD 30 standard eTA, used in the budget) and
  hemingways-collection.com/nairobi (45 suites, Ngong Hills view).
- Translation rewrites (4): see below.

## Hard-to-translate sentences rewritten

1. "The model is two adults ... priced at its 2026 rates, because its 2027 rates are not yet out: land at JKIA..."
   is now two sentences: "... in early 2027, at the lodge's 2026 rates." / "Land at JKIA on day 1, ..."
2. "USD 280 per person for two" → "USD 280 per person when two travel together".
3. "Of the five areas in this guide, only the city centre is named, which is why it is a daytime base." → "...
   only the city centre is on these lists, so use it as a daytime base."
4. The France line now has a plain verb ("advises against ... and against getting about the city on foot").

Kept, for the translation precheck to watch: "Book the nursery before anything else (Giraffe Manor, below, is the
one exception)." and "either email the Trust in your names, or let your operator request the slot from the Trust
in your names."

## Shared hotelBases (identical to where-to-stay-kenya: not edited)

The hotels in Karen, Westlands and Kilimani/centre are word for word the same as in where-to-stay-kenya. The
district notes differ, and the district name differs too ("Karen and Lang'ata" here, "Karen" there). Errors and
gaps for the lead:
- Hemingways Nairobi: "on Mbagathi Ridge" (note and address) is on no page read. The rate PDF and
  hemingways-collection.com/nairobi only say "the leafy suburb of Karen".
- Fairmont The Norfolk: "near Museum Hill" is on no page read. African Spice Safaris says "in the heart of
  Nairobi City".
- The Monarch: "Rose Avenue" (address) is not on the African Spice Safaris page. It came from OSM, which refuses
  WebFetch.
- Sarova Stanley: the page puts the Thorn Tree message board "at the center of the restaurant", but the shared
  note says "on the pavement".

## Conflicts with published guides

- transport-kenya: Wilson-JKIA car "from USD 25" and JKIA-centre "from USD 20". Airports Taxi Transfers shows
  USD 22.29 and USD 18.26 on 7 December 2026, and this guide now uses the new figures.

## Unverifiable (7)

- The comparison table, as one claim: every cell was checked except the Wilson road distances. Those are OSRM
  values shared with nairobi.json and where-to-stay-kenya.
- The Karen shopping-centre distances (4 km and 9 km) and Karen-Wilson 16 km: Nominatim refused WebFetch
  (robots_disallowed), and the OSM Wilson centroid snaps far from the terminal.
- Safarilink's 07:15 and its four-passenger minimum (two claims): the PDF refused WebFetch (robots_disallowed). The
  AirKenya half was verified.
- Shared notes: Hemingways "Mbagathi Ridge" and Norfolk "near Museum Hill".

## Photos and area map

- Photos 1-5 were opened. 1 (Westlands with the Sarit Centre), 2 (Ngong Hills), 4 (Kenyatta Avenue) and
  5 (a giraffe with Britam Tower; the Commons title names it) match their captions.
- Photo 3, "Upper Hill ... between the centre and Wilson Airport": the Commons title is "Upper Hill Building". The
  view looks over a domed building and towers, and the photo alone does not confirm Upper Hill.
- The area map is held (docs/research/area-maps/held/kenya--where-to-stay-nairobi.json). Its five area names match
  the hotelBases districts exactly. The marker labels "Britam Tower" and "Yaya Centre" name places the guide does
  not mention. Everything else matches the guide's names, with "Elephant nursery" for the guide's "Sheldrick
  elephant nursery".

## Blocked or refused (7 December 2026)

- storage.aerocrs.com (Safarilink PDF) and nominatim.openstreetmap.org: robots_disallowed.
- hemingways-collection.com/hemingways-nairobi/: client_error (the /nairobi/ page worked).
- WebSearch: budget used up.

## Open questions

- The Nairobi Gallery fee row in the NMK PDF has two values for three columns. USD 14 reads as the outside-Africa
  rate.
- The Aero Club page says both "alongside Wilson Airport" and "5 km from Wilson Airport". The guide keeps "on the
  airfield".
- The Mercure page names the restaurants inconsistently (Sikia/Baraza and Baraka/Bizari).
