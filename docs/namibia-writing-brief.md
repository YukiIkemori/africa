# Namibia English writing brief

Research pack: `YukiIkemori/others`, branch `claude/africa-research`, `research/africa/namibia/` (twelve files, checked
2026-12-01) and the Namibia section of `research/africa/LINEUP.md`. It is the starting point, not the evidence: every
fact in a guide comes from an official page re-opened when the guide is written (`tools/readpage.py`; PDFs with
`curl` + `pdftotext -layout`).

## Official sources

- **Entry.** Visa required for most of the site's markets since 1 April 2025: visa on arrival at a port of entry or
  e-visa before travel (Ministry of Home Affairs, Immigration, Safety and Security: the e-visa portal and its fact
  sheet). The UK FCDO entry page gives the fee (NAD 1,600 over 11 years, NAD 800 for ages 6-11, under 6 free) and
  the passport rule (6 months after arrival, 3 blank pages). Germany (Auswärtiges Amt) and France (Diplomatie) add
  the 90-day stay, multiple entry and the "visa on arrival" option online. Children: unabridged birth certificate
  (FCDO, Germany). Yellow fever: certificate when arriving from a country with risk of transmission (FCDO;
  Germany adds transits over 12 hours and the age). Cash: declaration from NAD 5,000 (Germany). Copy each rule
  completely and say whom it applies to; a nationality that no official page lists is written as a gap.
- **Advisories.** UK FCDO (https://www.gov.uk/foreign-travel-advice/namibia), Canada
  (https://travel.gc.ca/destinations/namibia), Germany (Auswärtiges Amt, Namibia: Reise- und Sicherheitshinweise),
  France (Diplomatie, Namibie, conseils aux voyageurs, sécurité), and the US State Department page if it opens (say
  nothing about its level if it does not). No government advises against any part of Namibia; Canada's "Exercise a
  high degree of caution" is the strictest overall wording. Windhoek street crime, night driving and single-vehicle
  accidents on gravel are the risks that change bookings. Name the government with each warning.
- **Health.** NHS fitfortravel and TravelHealthPro (malaria: high risk December-April in the northern regions,
  Etosha included; low risk May-November; very low in Windhoek and on the coast), CDC as a second source. Keep the
  yellow-fever entry rule (entry guide) apart from vaccine advice.
- **Parks.** Park fees: Government Gazette 8877, Government Notice 115, in force 1 April 2026 (copy at
  https://www.lac.org.na/laws/2026/8877.pdf): Etosha, Namib-Naukluft (Sossusvlei) and the other listed parks.
  Namibia Wildlife Resorts (nwr.com.na) runs the camps inside Etosha, Sesriem and Sossus Dune Lodge, Hobas and Ai-Ais;
  its rack rates for 1 November 2026-31 October 2027 are at
  https://www.nwr.com.na/wp-content/uploads/2026/06/NWR-Rack-Rates-2026-2027.pdf (rooms, Deadvlei 4x4 shuttle,
  guided drives). Ministry of Environment, Forestry and Tourism (meft.gov.na) for park rules and gate times.
- **Transport.** Hosea Kutako International Airport (Namibia Airports Company, airports.com.na), Walvis Bay airport,
  FlyNamibia and Air Namibia's successor routes only from the airline's own pages, Intercape for coaches, car-hire
  companies' own rate pages (Namib Trails 4x4 rate page in the research), fuel prices from the monthly Government
  Gazette (lac.org.na copies; Ministry of Mines and Energy), Roads Authority (ra.org.na) for road rules.
- **Weather.** WMO station normals for Windhoek (worldweather.wmo.int); the Namibia Meteorological Service
  (meteona.com) for other stations if it opens.
- **Holidays and events.** Public holidays from the Public Holidays Act and the Government Gazette (2027), school
  terms from the Ministry of Education, festivals from the organisers' own pages.

## Shared decisions (every guide uses the same wording and numbers)

- Currency: "NAD" before the figure (NAD 1,600); "Namibian dollars (NAD)" on first mention in a guide, and once
  that the South African rand (ZAR) is accepted at par. Foreign currency only for the international flight line
  (EUR or GBP) and for lodges that publish in USD (say so).
- Days and nights: N days = N-1 nights. Routes and hotels per stop: `docs/namibia-plan.md` and the shared hotel
  register (`.work/namibia/shared-hotels.md` while writing; the final list is in the handoff).
- Park fees, the Deadvlei shuttle, gate times, visa fees, car-hire rates, fuel prices and distances are written
  once in the owning guide and copied word for word elsewhere: the shared-facts register
  (`.work/namibia/shared-facts.md`) names the owner of each fact.
- Safety lines (Windhoek after dark, night driving, gravel speed) are stated in full in
  `health-and-safety-namibia` and `self-drive-namibia`; other guides repeat only the line that changes their booking.
- Safari: no walking outside the fenced camps in Etosha; no getting out of the car on park roads except at
  marked places; Etosha camps' gate times follow sunrise and sunset (from the official page).
- Affiliates: Stay22 boxes only (hotelBases). No offers, no searchQuery, no tour "below", no non-stay tripNeeds.

All guides are English drafts (`review.status: "drafted"`) pending independent acceptance. No contributor travel
narrative, no first person, no mention of AI.
