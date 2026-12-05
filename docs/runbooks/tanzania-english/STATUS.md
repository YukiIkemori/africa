# Tanzania English — paused state (updated 2026-12-02 07:35 UTC)

**Superseded (2026-12-05):** the edition was closed and handed over; see `docs/editions/tanzania.md` and `docs/runbooks/tanzania-handoff-english.md`. This file is the paused state of 2 December, kept for history.

Paused on Yuki's instruction (one country at a time after the usage reset). Resume only when the coordinator says so.

Loop: blind score (score-brief.md, scorer never reads old scores) -> fixer (fix-after-score.txt, fix-brief.md wins) -> rescore. Target: every guide >= 8.5.

## Latest blind scores
| Guide | Round | Score | Next step |
|---|---|---|---|
| entry-tanzania | r12 | 8.6 | PASSED |
| safari-tanzania | r12 | 8.3 | fix r12 points (Go Serengeti 2027 rates, KLA airport pickup, Ngorongoro paragraph, repeats, section 7, balloon seller) |
| festivals-and-events-tanzania | r8 | 8.2 | r8 edits applied; score r9 |
| health-and-safety-tanzania | r7 | 8.1 | r7 edits applied; score r8 |
| kilimanjaro | r7 | 8.0 | fix r7 (insurance label, Jaynevy out, sources, Moshi, food) — fixer was cut off mid-pass |
| serengeti | r8 | 8.0 | r8 edits applied; score r9 |
| transport-tanzania | r8 | 7.9 | r8 edits applied; score r9 |
| best-time-tanzania | r10 | 7.8 | fix r10 — fixer cut off mid-pass (photo 2 swapped to -5) |
| tanzania-7-days | r3 | 7.8 | r3 edits applied (USD 6,700 for two); score r4 |
| zanzibar-stone-town | r6 | 7.8 | r6 edits applied (city budget USD 850); score r7 |
| zanzibar-beaches | r7 | 7.7 | r7 edits applied; score r8 |
| money-tanzania | r9 | 7.6 | r9 edits applied; score r10 |
| solo-female-travel-tanzania | r5 | 7.6 | r5 edits applied (USD 4,310); score r6 |
| arusha | r4 | 7.6 | fix r4 — fixer cut off mid-pass (Ahadi own rates, ranger/gates, Meru, food) |
| food-tanzania | r5 | 7.5 | fix r5 — fixer cut off mid-pass |
| tanzania-trip-cost | r3 | 7.5 | fix r3 — fixer cut off mid-pass |
| ngorongoro-crater | r5 | 7.4 | consolidated pass done; round-13 corrections (Joagro USD 300 for 2 days, vehicle NCA entries priced, Tloma Lodge third Karatu hotel) cut off |
| tanzania-10-days | r2 | 7.4 | fix r2 — fixer cut off mid-pass |
| where-to-stay-tanzania | r4 | 7.4 | r4 edits + Serena at Kelele Square applied; then Ahadi own rates; score r5 |
| tarangire-and-lake-manyara | r4 | 7.3 | fix r4 — fixer cut off mid-pass |
| first-trip-tanzania | r1 | 6.5 | rewrite last, aligned to the settled siblings (see _coordinator-sweep.md) |

Guides whose fixer was cut off may hold half-applied edits: rerun article_check and edition_lint, and restart the fix from the latest score file.

Then: coordinator sweep (_coordinator-sweep.md), finish gate (article_check all, edition_lint, edition_lint --urls, build + validate, unit tests), edition log and handoff runbook, PR #10 body. No translation (Yuki, 2026-12-01).

## Update 07:35 UTC (resumed 07:27, paused again at 07:28 on Yuki's instruction)
Fix passes finished since 06:45 (need rescoring): best-time (r10 edits, photo 2 -> best-time-tanzania-5), food (r5), tanzania-trip-cost (r3; totals 5,090 / 7,270 / 14,400 for two), ngorongoro-crater (round-13 corrections; Karatu 1,770, rim 2,220 for two), where-to-stay (Ahadi on its own rates page).
Stopped mid-pass (rerun checks, then redo from the latest score): arusha (r4), kilimanjaro (r7), tanzania-10-days (r2), tarangire (r4), safari (r12).
All scorers were stopped before writing; no new score files. Rounds to run next: festivals r9, health r8, serengeti r9, transport r9, tanzania-7-days r4, stone town r7, beaches r8, money r10, solo r6, best-time r11, food r6, trip-cost r4, ngorongoro r6, where-to-stay r5.
