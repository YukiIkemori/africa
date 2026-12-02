# Kenya edition log

## Stage

english-drafting (in progress, paused 2026-12-02 06:45 UTC on Yuki's instruction to work one country at a time;
resume when the coordinator says so). Branch `claude/kenya-english`. 22 guides drafted in `content/kenya/en/`,
`review.status` "drafted", no `factCheckedOn`.

## Blind scoring (pass mark 8.5, rubric `.claude/skills/africavela-review-english/briefs/editor.md`)

Passed (17): entry-kenya, nairobi, health-and-safety-kenya, laikipia-and-ol-pejeta, food-kenya,
where-to-stay-kenya, kenya-trip-cost, safari-kenya, transport-kenya, festivals-and-events-kenya, diani-beach,
lake-naivasha-and-hells-gate, solo-female-travel-kenya, samburu, maasai-mara, best-time-kenya, amboseli.
Per-guide score, round and polish notes: `docs/runbooks/kenya-english-review/passed.md`.

Not yet passed (5), state when paused:
- first-trip-kenya: r2 8.3; r3 fixes done, r3 score not run yet.
- kenya-7-days: r2 8.2; r3 fixes done (Jan–Feb 2027 re-price, USD 6,440 for two), r3 score not run yet.
- kenya-10-days: r2 8.4; r3 fix not applied (the fixer stopped at the usage limit before writing). Its
  alignment list is in the queue and in the coordinator lines of decisions.md.
- money-kenya: r4 8.4; r5 fix list sent, not applied.
- watamu: r4 8.4; r5 fixes done, r5 score not run yet.

## Resume

1. Re-score first-trip-kenya r3, kenya-7-days r3, watamu r5 with `scorer-brief.md`.
2. Fix kenya-10-days (score file r2 + all coordinator lines in `decisions.md`) and money-kenya (r4 list), then score.
3. Final consistency sweep: `docs/runbooks/kenya-english-review/queue.md`.
4. Finish gate: article_check per slug, edition_lint (+ --urls), generate + validate with --origin, unit tests.
5. Write `docs/runbooks/kenya-handoff-english.md`, open the draft PR. No translation (Yuki, 2026-12-01).

Shared edition decisions (fares, times, distances, wording) are in `docs/runbooks/kenya-english-review/decisions.md`;
the working copies, score files and per-guide notes live in `.work/kenya/` (not committed).

## Open items (blocked or unpublished)

kws.go.ke fails TLS; travel.state.gov 403; Magical Kenya 403/Cloudflare; Jambojet, KQ and kaa.go.ke blocked;
flysafarilink.com Incapsula (its 2026 timetable PDF used instead); Expedia 429; insurance premium unpublished;
Mara Triangle fee table is an image; no Samburu county fee table; eTA stay length unpublished; no 2027 lodge
rate sheets for most hotels (2026 rates labelled).
