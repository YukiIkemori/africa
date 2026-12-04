# Namibia edition log

## Stage

english-drafted, **all 20 guides at 8.5 or more from a fresh blind scorer** (4 Dec 2026). Ready for the English
acceptance stage (`africavela-precheck-english` -> `africavela-review-english`). No translation (Yuki). Branch
`claude/namibia-english`; draft PR into `main`. The country stays `hidden`; `site/country-policy.json` untouched.
Every guide is `review.status: "drafted"`.

Handoff: `docs/runbooks/namibia-handoff-english.md` (scores by round, open items per guide, rulings, blocked
hosts). Working notes: `docs/runbooks/namibia-english/` (`scores.md` every blind score and fix, newest last;
`shared-facts.md` with the EDITION DECISION blocks, including the resume-session block of 4 Dec; `sweep.md`;
`scorer-brief.md`; `fixer-brief.md`; `STATUS.md`).

## Final blind scores (4 Dec 2026)

entry 8.8, transport 8.8, self-drive 8.8, health-and-safety 8.8, where-to-stay 8.8, namibia-10-days 8.8,
first-trip 8.7, festivals-and-events 8.7, money 8.7, namibia-trip-cost 8.7, swakopmund 8.7, sossusvlei 8.7,
namibia-14-days 8.7, best-time 8.6, food 8.6, solo-female-travel 8.6, windhoek 8.6, fish-river-canyon 8.6,
etosha 8.5, damaraland 8.5. Two last scores capped guides at 8.0 for booking-critical errors (fish-river: the park
gate rule; first-trip: the yellow-fever passport rule); both were fixed and passed on a fresh score.

## Checks at handover (4 Dec 2026, after the last content change)

- `article_check.py`: all 20 report only "published without review.factCheckedOn" (expected for drafts).
- `edition_lint.py namibia`: 0 errors, 6 warnings, all official names in source text (KiKaWi, JuKa, NamEvents,
  McGregor x2, TransNamib).
- `edition_lint.py namibia --urls`: two 404s fixed (Joe's contact page -> home page; FNB ATM locator dropped).
  Remaining 403/000/406 are bot-protected or slow hosts, not dead pages: lac.org.na gazette PDFs (406), thebrief.com.na
  (403), flynam.com schedule (403 to the checker; read by a fixer), westair.com.na (403), alter-action.info (406),
  we.com.na, namibiansun.com, mme.gov.na, flynamibia.com.na and travel.gc.ca/zambia (000).
- Build and validate with `--origin https://africavela.com`: 169 pages, 0 indexable.
- Unit tests: 344 passed.

## Start here

- Skill: `.claude/skills/africavela-write-english/SKILL.md`; rules: `docs/english-edition-rules.md`.
- Research and lineup: `YukiIkemori/others`, `research/africa/namibia/` and `research/africa/LINEUP.md` (once merged;
  `sources.md` holds the source register and open questions). Re-open each official page before using a fact.
- Branch `claude/namibia-english` from the latest `main`; open a draft PR; update this log at handover.
  Claude in the AfricaVela project accepts, fixes and merges.

## Open items

- See the "Open questions" sections in the research files.
