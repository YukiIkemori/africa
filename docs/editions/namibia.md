# Namibia edition log

## Stage

english-drafted, in blind-score fix rounds. **Paused 2026-12-02 06:45 UTC** on Yuki's instruction (one country at
a time after the usage reset; Namibia resumes when the coordinator says so). No translation (Yuki, 2026-12-02).
Branch `claude/namibia-english`; all 20 guides exist in `content/namibia/en/`. Working notes for the resume are in
`docs/runbooks/namibia-english/` (copies of the git-ignored `.work/namibia/` files): `scores.md` (every blind score
and the fixes it asked for, newest last), `shared-facts.md` (edition decisions: airport handover v2 wording, diesel,
fees), `shared-hotels.md`, `scorer-brief.md` (the blind-scorer prompt), `writer-brief.md`.

## Blind scores at pause (target 8.5 from a fresh third-party scorer)

- Passed: entry-namibia 8.5, etosha 8.5, health-and-safety-namibia 8.6, where-to-stay-namibia 8.6,
  best-time-namibia 8.6, namibia-trip-cost 8.6 (best-time and trip-cost have optional polish lists in scores.md).
- Fix list sent, not yet applied or partly applied: windhoek 7.9 (r5: airport v2, where-to-sleep, advisories),
  swakopmund 8.4 (r4, partly applied), sossusvlei 8.3 (r5), fish-river-canyon 8.3 (r4), namibia-10-days 8.3,
  namibia-14-days 8.3 (day 8 re-timing), solo-female-travel-namibia 8.0 (r8).
- Fixed, awaiting rescore: festivals-and-events-namibia (r4), money-namibia (r4 + diesel/airport alignment),
  damaraland (r3), food-namibia (r3).
- Last scored below 8.5, fixes in progress: transport-namibia 7.8 (partly applied), self-drive-namibia 8.2,
  first-trip-namibia 7.9.

## After the scores

Consistency sweep (airport v2 wording, one diesel figure, trip-cost totals in first-trip and money, Madisa-Okaukuejo
distance, rooftop-tent count, Sossus Dune Lodge figure in where-to-stay, transport's "before sunrise at Dune 45"),
region map, finish gate (article_check, edition_lint and `--urls`, build + validate, unit tests), handoff runbook,
draft PR on main.

## Start here

- Skill: `.claude/skills/africavela-write-english/SKILL.md`; rules: `docs/english-edition-rules.md`.
- Research and lineup: `YukiIkemori/others`, `research/africa/namibia/` and `research/africa/LINEUP.md` (once merged;
  `sources.md` holds the source register and open questions). Re-open each official page before using a fact.
- Branch `claude/namibia-english` from the latest `main`; open a draft PR; update this log at handover.
  Claude in the AfricaVela project accepts, fixes and merges.

## Open items

- See the "Open questions" sections in the research files.
