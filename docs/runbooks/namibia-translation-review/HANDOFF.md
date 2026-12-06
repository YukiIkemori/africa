# Namibia translation review: handoff (paused 2026-12-06; resumed and completed the same day, see docs/editions/namibia.md)

Branch `claude/namibia-translation-review`. Old Codex draft PR #29 (close as superseded once the new PR merges).
Rules: skill `africavela-review-translation` (3b: 150 rows, at most 5 real errors and at most 1 booking-critical)
and the project file `africa-translation-review/10-translation-check-prompt.md`. Country stays `hidden`.

## Done in this session (2026-12-06)

- Mechanical: `translation_check.py namibia` 0 ERROR; `translation_qa.py` short 0, duplicates 0.
- New residual sample, seed **72814**, all 14 languages (same 150 English rows in each language), by fresh workers;
  rows counted before fixing, then fixed and grepped across the language.
- cs and ro native read-through redone for guide groups A, B and C (see below); D and E not yet read.

| Lang | Sample 72814: real / booking | Result |
|---|---|---|
| de | 3 / 0 | pass |
| fr | 2 / 0 | pass |
| it | 4 / 1 | pass |
| es | 4 / 1 | pass |
| sv | 4 / 2 | **fail** (both "before flights" read as a time; fixed in all sv strings) |
| nl | 4 / 1 | pass |
| da | 1 / 0 | pass |
| no | 6 / 0 | **fail** |
| fi | 5 / 0 | pass |
| pl | 6 / 0 | **fail** |
| pt | 2 / 0 | pass (no tu forms anywhere) |
| cs | 2 / 1 | pass |
| hu | 13 / 0 | **fail** (6 rows were the springbok name; fixed in all hu strings as szökőantilop) |
| ro | 4 / 0 | pass |

cs/ro read-through (fidelity brief plus naturalness), fix lists only in `.work/` (not committed):
- Group A (entry, first-trip, money, health-and-safety, country.json): cs 51 strings (27 real, 1 booking); ro 42 (19 real, 3 booking).
- Group B (transport, self-drive, where-to-stay, trip-cost): cs 56 (27 real, 6 booking); ro 62 (21 real, 4 booking).
- Group C (10-days, 14-days, best-time, festivals): cs 60 (~33 real, 2 booking); ro 63 (14 real).

## Next

1. cs and ro read-through, groups D (etosha, sossusvlei, fish-river-canyon, damaraland) and
   E (swakopmund, windhoek, food, solo-female-travel). cs: etosha (14) and swakopmund (1) still say "Etoshi" (use "Etoshy").
   ro: unify "ochi de apă" -> "adăpătoare" and "câmpie" (pan) -> "depresiune"/"bazin" in the remaining guides; the
   ministry name in namibia-14-days and namibia-trip-cost to the full "Ministerul Afacerilor Interne, Imigrației, Siguranței și Securității".
2. Full independent review of every string in sv, no, pl and hu (fresh workers, by guide group), then a new sample
   with a new seed (not 61205 or 72814).
3. Cross-language check of the booking-critical and misread English sentences found today, in all 14 languages:
   - "before flights" (= flights not included): first-trip answer and sections[2].paragraphs[2]; namibia-10-days answer and sections[11].paragraphs[0]; namibia-14-days answer and sections[15].paragraphs[1]
   - "park fees and the Etosha drive" (solo-female sections[4].paragraphs[1])
   - "the camp's half-day drive ... park fees not included" (where-to-stay sections[5].paragraphs[2])
   - "children aged 11 and above" (first-trip sections[6].paragraphs[0])
   - "a week covers Sossusvlei and Swakopmund or Etosha, not all three" (first-trip faqs[4].a; English ambiguous, flag)
   - "needs the hire company's written permission" (entry sections[7].paragraphs[2]); "Namibian dollars are limited to NAD 50,000" (first-trip sections[6].paragraphs[1]); "carry cash outside the towns" (first-trip sections[6].paragraphs[2])
   - "NAD 2,270 a day for 7 to 14 days" (money sections[4].paragraphs[2]); "only after cleaning and a mechanical check" (namibia-10-days sections[10].paragraphs[0])
   - "voids all insurance and reduced excesses" (self-drive sections[1].paragraphs[2]); "low season"; "Allow most of the day for a leg" (transport sections[5].paragraphs[0])
   - "(press report; NWR lists its own shuttle at NAD 180)" (transport sections[10].paragraphs[0], self-drive sections[0].paragraphs[4], where-to-stay sections[2].paragraphs[0])
   - "warm to hot" (best-time sections[2].paragraphs[0]); "single-vehicle accident/rollover"; "no faster than 80 km/h" (advice, not law)
4. Edition log results table and `docs/editions/namibia-translation-watchlist.md`; `--mark reviewed`; build, validate,
   PR (draft, then ready), CI, merge; close #29.
