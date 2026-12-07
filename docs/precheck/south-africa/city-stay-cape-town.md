# English precheck: where-to-stay-cape-town (7 December 2026)

Precheck agent: Claude (did not write the guide). Branch `claude/project-thread-knahy5`, working tree only (the lead commits).
Ledger: `docs/precheck/south-africa/english-claims.json` (this slug only). Page texts read through WebFetch and saved
under `.work/precheck/south-africa/pages/` (container curl is blocked for every host); every `ok` evidence quote is copied
from those files.

## Claims

108 claims in all: ok 87, fixed 9, softened 1, removed 1, unverifiable 9, general 1.
Current guide: 97 claims, 9 unverifiable (9.3%). `claims.py check south-africa where-to-stay-cape-town` exits 0.

Unverifiable (read by the writer earlier, not re-readable on 7 December):
- The Cape Colonial, Budget Double Downstairs ZAR 1,400 room only (5 claims: answer, section 1, FAQ 1 and FAQ 6, hotel rate).
  SA-Venues now shows the room SOLD for 7-13 December with no rate; the Budget Double is ZAR 1,550 room only (two-night
  minimum). The pick is shared with where-to-stay-south-africa and south-africa-trip-cost, so it was not edited. The budget
  totals that use it are marked ok as arithmetic, with the input flagged.
- Hotel on the Promenade ZAR 7,703 from 17 December (2 claims): the page shows only 7-13 December now (ZAR 5,312 re-read).
- Mulino cappuccino ZAR 45 and house white ZAR 80: the menu page shows no prices through WebFetch.
- Bo-Kaap Kombuis bobotie ZAR 195: the menu PDF's prices are not paired with dishes in the extracted text (food-south-africa
  gives the same figure).

## Fixes by kind

- Wrong or incomplete fact (4): Iziko museums' winter-weekend hours (08:30-16:00) added; Four Rosmead's ZAR 6,900 runs
  until 19 December, not "outside the school holiday", and "views of the mountain" is on none of its pages (now "on the
  slopes of Table Mountain, has a heated pool"); Hotel on the Promenade's ZAR 5,312 also applies on 9-12 December (now "in
  early December"); FAQ: the two holiday rates start on 17 and 20 December, not with the school holiday.
- Softened (1): Zeitz MOCAA "in a 1920s grain silo" -> "in the Waterfront's Silo District" (the museum's about page no longer
  states the silo or its date; no other page reachable).
- Removed (1): a duplicate paragraph with the London flight line (the median wording round 8 meant to drop).
- Booking gap (1): the Gardens transport paragraph now says MyCiTi takes no cash, each rider needs a ZAR 40 myconnect card,
  and a trip of up to 5 km is ZAR 15 off-peak (MyCiTi fare release, tablemountain.net).
- Sources: Zeitz MOCAA entry rewritten to what the page states; Four Rosmead facilities/home/contact added.

## Sentences rewritten for translation

- "...; each is open daily ... and charges ..." -> "Both museums are open daily ... and charge ..." ("each" could include the
  free garden).
- "By road, the areas are this far from ...; none of these rides takes more than about a quarter of an hour" -> "The table
  gives the road distance from each area ... In free-flowing traffic, each of these rides takes about a quarter of an hour
  or less."
- Robben Island: "Sailings depend on the weather, so book a day early in your stay: if the boat is cancelled, you still have
  time for another try. Boarding gates close 10 minutes before departure."
- Romney Park (section 3 and FAQ): "a two-bedroom apartment for up to four guests costs ZAR 7,500 a night at the rate for two
  people" (was "which sleeps four, is ZAR 7,500 a night for two sharing").
- Leeuwenzee Family Studios (section 4 and FAQ): "up to four guests, at most two of them adults".
Kept for the translation precheck: "Long Street is the one street France names in its night-time warning for Cape Town".

## Self-sample

15 random `ok` claims (seed 71207) re-opened in the saved page texts: 0 misses. One borderline: "City Sightseeing's red
hop-on bus starts at Stop 1" (the page gives Stop 1 as the Two Oceans Aquarium stop and ticket office; "starts" is inferred
from the numbering). An automatic check found every `ok` evidence segment in the saved pages.

## Consistency with published guides

The nine shared hotel objects (Gardens, Waterfront/De Waterkant, Sea Point) are identical to where-to-stay-south-africa.
Robben Island (ZAR 600, 09:00/11:00/13:00/15:00, gates close 10 minutes before), cableway ZAR 475, City Sightseeing ZAR 375
and ZAR 575, A01 suspended, the UK airport-road wording, school-holiday dates and bobotie ZAR 195 agree with cape-town,
first-trip, best-time and food-south-africa. Conflict for the lead: The Cape Colonial's ZAR 1,400 room is no longer shown
(see above), in this guide, where-to-stay-south-africa and south-africa-trip-cost.

## Photos and area map

- Five photos opened (-800.webp); captions match the images. The hero (Kloof Street towards Table Mountain) is under a grey,
  overcast sky (rules section 10); Camps Bay (photo 5) or Green Point Park (photo 3) would make a brighter hero. Photo 5's
  Commons title ("Cape Town coastal suburbs") does not name Camps Bay and its Commons page returned not-found on 7 December;
  the view (Twelve Apostles above the beach and boulders) matches Camps Bay.
- Held area map `docs/research/area-maps/held/south-africa--where-to-stay-cape-town.json`: the five area names match the
  hotelBases districts exactly. Marker labels the guide does not use: Oranjezicht City Farm, Sea Point Pavilion and Cape Town
  station (the guide never mentions them); the others (Company's Garden, Zeitz MOCAA, Robben Island ferry, De Waterkant, Green
  Point Park, Cape Town Stadium, Camps Bay Beach, Cableway lower station) match the text.

## Blocked domains

curl from the container: all hosts. Through WebFetch: data-api.ecb.europa.eu (robots.txt unreachable; flight conversion
uses the writer's 1 December rates), heatherwick.com (client error), capetown.travel/your-neighbourhood-guide-to-de-waterkant
(client error; the ?p=314303 URL worked), the Commons page of photo 5. Web search was unavailable (budget used up).

## Open questions

- The Cape Colonial pick (shared): keep ZAR 1,400 with its 1 December date, or move the shared entry to the Budget Double
  (ZAR 1,550, two-night minimum)? The answer box and budget depend on it.
- robben-island.org.za also shows "Tour Days Friday to Sunday - 09:00 to 14:30" beside a ZAR 1,400 product; read as a
  different tour, not the standard daily one.
- Hero photo order.
