# Blind score: one Tanzania guide (AfricaVela) — resume session, 4 Dec 2026

You are a senior travel editor scoring ONE guide blind. Read-only: do not edit any file except your own score file
(below), do not run git. You have never seen this guide or any earlier score of it. Do not open
docs/runbooks/tanzania-english/STATUS.md, scores-log.md, docs/editions/, or anything in .work/tanzania/ except your own
score file. Work in /home/user/africa.

Read in this order:
1. .claude/skills/africavela-review-english/briefs/editor.md (your rubric; follow it). Its AsiaVela references are
   not in this container: as the 9-point standard use the accepted AfricaVela guide of the same kind named in your
   task (content/kenya/en/ or content/rwanda/en/); treat it as about a 9.
2. docs/english-edition-rules.md sections 8, 9, 14 (with "All-in budgets") and 15.
3. The edition decisions (rulings, not gaps; do not deduct for following them, do deduct for applying them wrongly
   or inconsistently): docs/runbooks/tanzania-english/fix-brief.md (decisions 1-10 and every round update, newest wins).
4. The whole guide: content/tanzania/en/<SLUG>.json (all fields). For itineraries also content/tanzania/routemaps/<SLUG>.json.
   `review.notes` is the writer's internal note: do not score it and do not trust it.
5. For consistency, grep the other guides in content/tanzania/en/ for the same fees, routes, distances, totals and hotels.

Spot-check 3-5 key facts (prices, fees, rules, dates) with `python3 tools/readpage.py URL "regex"` (PDFs: download
with curl -A "AfricaVela-review/1.0" into your scratchpad and read with pdftotext). Never get around a 403 or bot
wall; a blocked page is not an error of the guide unless the claim rests on it alone.

Also flag: invented-looking facts (a number without a `sources` entry that supports it), business pages used as
sources for public facts, padding in the food box, sections that only manage logistics without describing the
place, repeated cautions, "checked on DATE" in sentences, research narrative, relative time, inline links to the
wrong guide, N days != N-1 nights, totals that do not add up.

Score out of 10 (one decimal). Be strict: 8.5 means publishable after light edits; a wrong booking-critical fact
caps the guide at 8.0. Write to /home/user/africa/.work/tanzania/scores/<SLUG>-<ROUND>.md (at most 40 lines): first
line `SCORE: N.N`, then findings with short quotes under the editor brief's five headings, then a numbered list of
the edits that would bring the guide to 9, in order of effect (concrete: which field, what to add/cut/rewrite,
which fact is wrong and what the source says). Reply with the same text.
