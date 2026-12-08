# Edition log: Africa-wide pages (content/africa/)

## Hub and month guides January-June (2026-12-08)

Stage: **published** (English and 14 languages together). Template shared with the July-December thread:
`docs/month-guides-template.md` (PR #64).

- **English**: six guides written by six separate writers (one per month) from the site's best-time, festival,
  trip-cost, itinerary and stay guides and their official sources (35-42 sources each, all re-read 2026-12-08).
  Stay22: one `hotelBases` district per recommended trip with the stay guide's three named hotels (aid mononippon,
  campaign `<lang>_africa_where_to_go_in_africa_<month>_hotel_<n>_<placement>`).
- **English review** (separate reviewers, scored once, findings list as the contract, at most two fix rounds; Yuki's
  rule): every guide 8/10 blind; 47 findings, 9 critical, all critical fixed in round 1. Checklist close by a third
  agent. Open polish (blocked or missing official sources, accepted): the Mauritius Meteorological Services site
  answered 503/timeouts all day (WMO Port Louis and UK FCDO used instead; the official 15 May cyclone-season end is not
  cited); Kenya's January/June public holidays rest on Time and Date (no official 2027 list); March hero shows the
  Ngorongoro Crater (caption says so); January Clifton caption's "summer day" unconfirmed; June has no line on the
  Hermanus whales or Makhanda's National Arts Festival (official dates out of date). Photo february-4 (a concert crowd,
  personality rights) was replaced by -7 (Table Mountain from Kirstenbosch).
- **Photos**: `tools/photos.py approve` checks duplicates only inside the target ledger; about ten picks already used
  in country guides were caught by `edition_lint` and replaced. Run edition_lint after every approve.
- **Translations**: Claude (Sonnet), one worker per language, 945 records each. Checked by a different Sonnet worker
  per language: full read, translation_check 0 errors, sample of 150 long strings (seed 2026120800 + language index,
  de=1 ... ro=14) plus about 20 short items; pass = at most 1 serious and 5 real errors.

| Lang | Full read | Fixes serious/minor | Sample seed | Errors in sample | Verdict |
| --- | --- | --- | --- | --- | --- |
| de | yes | 0/7 | 2026120801 | 0 | pass |
| fr | yes | 0/0 | 2026120802 | 0 | pass |
| it | yes | 0/3 | 2026120803 | 0 | pass |
| es | yes | 0/6 (+2 cross) | 2026120804 | 0 | pass |
| sv | yes | 0/5 (+4 cross) | 2026120805 | 1 minor (fixed) | pass |
| nl | yes | 0/5 | 2026120806 | 0 | pass |
| da | yes | 0/5 | 2026120807 | 0 | pass |
| no | yes | 1/10 | 2026120808 | 0 | pass |
| fi | yes | 6/2 (+4 cross) | 2026120809 | 0 | pass |
| pl | yes | 0/11 | 2026120810 | 0 | pass |
| pt | yes | 2/6 | 2026120811 | 0 | pass |
| cs | yes | 0/13 | 2026120812 | 0 | pass |
| hu | yes | 0/11 | 2026120813 | 0 | pass |
| ro | yes | 0/17 | 2026120814 | 0 | pass |

Serious errors found and cross-checked in all 14 languages: "may not leave your accommodation" weakened (no);
"divided by its days" read as a calendar date (fi, all six guides); "reserve fee" read as a booking fee (pt, es);
"Cape Point" turned into the Cape of Good Hope (de, es, nl, pt, cs, then sv, fr, fi in the cross check).
cs, hu and ro were read once more for naturalness (calques "works against an ordinary trip" replaced).
