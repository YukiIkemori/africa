# Translation sweep of the published guides (2026-12-07)

Follow-up to the multi-country and city stay guides (PRs 61 and 62), whose reviews found error patterns that the
older guides could share. Every published guide except those six was swept in all 14 languages for these patterns.

- Candidates: every overlay string whose English names noon/midday, self-catering, one-way / each way / return fares,
  time limits ("within", "at least N hours before", "N days ahead"), or dated nights ("night of 14 December"), plus
  translation-side risk words (sv/da/no "middag", da/no "natten til", pl "lodża", pt "regime de cozinha"). About 1,200
  strings per language, read as aligned sentence windows.
- Checkers (Sonnet, 42 workers, three per language) only reported; a separate fixer decided and wrote each change; a
  third worker verified every changed piece (17 corrections in round 2: Polish "lodgech" and pronoun gender, two
  doubled "kitchen" words). No new findings were taken after the first grading.
- Fixes applied: about 420 (pl 266, da 58, then pt, no, fr, sv, nl, ro, es, de, cs, it, fi, hu).
  - noon as dinner: sv/da/no "middag", "middagstid" (idioms "middagshetta/middagsheden" kept);
  - pl "lodża" (= loggia) for a safari lodge: replaced by "lodge" (indeclinable, masculine) everywhere;
  - self-catering as "no meals" / "self-service" / calques: Namibia (Sossusvlei, Swakopmund, where-to-stay), Rwanda
    (Uwinka, Nyungwe), Kruger rest camps, South Africa where-to-stay, in cs da es fi fr it nl no pl pt ro;
  - "each way" fares turned into one price (de "je EUR 15", pt "cada", ro "fiecare", hu "mindkét irányban", nl "per
    rit" beside a round trip), Mauritius car delivery, Durban, Panorama Route, Cape Town; fr "vol de retour" for a
    return flight; no "tur-retur" for a one-way fare back (safari-tanzania).
- No errors found for "within 24 hours" vs "at least 24 hours before" or for the "night of" dates in these guides.

Other fixes in the same PR:
- Central Bank of Kenya: the weekly bulletin PDF (404) behind KES 129.96 in 15 Kenya guides now points to the CBK daily
  KES exchange rates page (its archive holds the 12 November 2026 sheet, re-read: USD 129.96, GBP 172.72, EUR 144.38);
  labels updated in 15 languages. The forex bureaux directory moved to `uploads/licensed_institution/` (money-kenya).
  `factCheckedOn` moved with the rechecked sources.
- tanzania-10-days: Ngorongoro Farm House's agent rate excludes taxes, so 18% VAT (USD 73.80) is added; totals
  USD 12,430 for two (6,220 each), 14,050 with a London return. English and 14 overlays updated (arithmetic in the
  guide's review notes).
