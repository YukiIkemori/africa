# Tanzania translation watchlist

Patterns found in the 2026-12 translation review (three cross-language rounds, every row reread in all 14 languages).
grep these first when a Tanzania string is retranslated or a new language is added. Row-level worker reports
stay in the git-ignored `.work/qa/tanzania/` (AGENTS.md evidence limits).

| Pattern (English) | What went wrong | Languages where it was found |
|---|---|---|
| "concession fee USD 59 per adult per night with VAT extra" (where-to-stay, Kaskaz Mara) | the 59 already includes VAT (USD 50 + 18%) and the fee is added to the room rate; translations made VAT an extra on top of the 59, or the 59 all-in | sv, fr, pt (fixed); no, cs, hu, pl made clearer. The English is ambiguous (see the edition log) |
| "special camping fee of USD 71 per adult per night, VAT inclusive" after "rates exclude taxes and" | "VAT inclusive" attached to the rates instead of the fee | fi, sv, nl, it, da, fr, pt, ro, hu, pl |
| "each way" (Kenya border permit, transfers) | one permit or price for the round trip ("åt båda hållen", "v obou směrech", "mindkét irányban") | sv, cs, hu |
| "two nights at about USD 57 per adult" | read as one price for both nights | fi, nl, fr, it |
| "USD X per person for two" | group size merged with the per-person price | fi |
| "or about USD 4,470 with a London return" | "or" read as "that is" (fi "eli"); "about" dropped | fi, cs |
| "for each one" / "its own limit per withdrawal" (bank ATM fees) | "each" dropped | fi, cs |
| "runs once six travellers have booked" / "needs six travellers" | a minimum softened to a plain description | fi, es, it, and earlier rounds |
| "For everyone else it requires evidence..." (multiple-entry visa) | read as a duty for every traveller, not a condition of that visa | fi, da, cs, it, pl |
| "listed for 1 July to 30 September 2026 only" (TANAPA rates) | read as a fee that applies only then | fi, cs, pt, de |
| "before tips" / "before the flight" | read as a time, not "excluding" | many (rounds 1-2) |
| park / area "entry" | rendered as immigration entry (innreise, indrejse, inresa) | no, da, sv |
| "per person sharing" | read as a shared or dorm room | cs, it, hu, fr |
| "Ahadi ... rates kept all year" | "valid all year round" instead of the same rates every year | several (round 2) |
| "This operator's listed NCA fee" | read as the operator's own fee | several (round 2) |
| "either park" / "for either" | "both" | several |
| "driving back to Kilimanjaro" (the airport) | read as the mountain, or "driving" dropped | hu, fr, sv, fi, pl |
| "the summit at 5,895 m" (where the ice sits near) | the ice placed at 5,895 m | fi, da, nl, pt, pl |
| "Seronera as the busiest airstrip with Kogatende, Grumeti and Ndutu" | "busiest among them" | fi, da, fr, cs, ro, it |
| "then up the crater wall", "down one road at first light" | turned into orders to the reader to drive or climb | fi, es, fr, it, ro, no, pt |
| "Kilimanjaro climbers should look to Moshi rather than Arusha" | the advice reduced to a distance statement | fi, sv, nl |
| "keep swimwear for the beach" | "only" lost | fi, no, hu, ro |
| "Full board USD 330" (hotel night prices) | reads as the price of the meal plan | no, nl, fi |
| "the hut beds must be booked in advance, so operators sell the trek as a package" | the causal "so" and the package that reserves the huts lost | fi, no, da, cs, pl, pt |
| "signal its two dangerous forms", "booking ahead is essential", "ideal" | softened to "may be signs", advice, "good" | fi, no, da, cs, pl, sv, hu |
| France "formally advised against (red)" | weaker than the orange level | fi, sv |
| "its tuk-tuks cost the same" (one transfer company) | any tuk-tuk at the transfer price | cs, nl, pl |
| "USD 5 a day" (solo guide total) | the infrastructure tax not named | es, sv, da, fr, it, ro, pt, hu |
| "the Category filter changed to Public Camping, Huts, Rescue and Mountain Crew" | one category split into four | fi, sv, fr, pl |
| Meta descriptions under 170 characters | names (Kilimanjaro, Stone Town) or verbs dropped; "licensed" dropped | es, sv, nl, fi, hu, it, no, fr, ro, pt |
| species: black rhino, eland, sable, lesser/greater flamingo, fish eagle/osprey, olive baboon, warthog | calques or wrong species | fi, hu, it, pt, others |
| pt register | European você-verb forms; no "safári", no Brazilian forms | fixed in pt |

Checker notes (`translation_check.py`):
- "child 5 to 15, TZS 38,325" is read as TZS [15, 38325]: a translation must keep "15, TZS" adjacent.
- "USD 10s and 20s" (money guide) must keep the bare "10 ... 20" form; "20 USD" counts as an extra amount.
- An amount written right after a month name is read as a date; "USD 70 each for 2-3" reads 2 and 3 as USD amounts.
- where-to-stay `season`: "December 2026, January" is read as January 2026; keep the overlay's date list as it is.
