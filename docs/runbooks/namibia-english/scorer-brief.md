# Blind score: one Namibia guide (AfricaVela) — resume session, 4 Dec 2026

You are a senior travel editor scoring ONE guide blind. Read-only: do not edit any file except your own score file
(below), do not run git. You have never seen this guide or any earlier score of it. Do not open
docs/runbooks/namibia-english/scores.md, docs/editions/, or anything in .work/namibia/ except your own score file.
Work in /home/user/africa.

Read in this order:
1. .claude/skills/africavela-review-english/briefs/editor.md (your rubric; follow it). Its AsiaVela references are
   not in this container: as the 9-point standard use the accepted AfricaVela guide of the same kind in
   content/kenya/en/ (e.g. money-kenya.json, food-kenya.json, transport-kenya.json, kenya-10-days.json,
   nairobi.json for a city, maasai-mara.json for a park) or content/rwanda/en/ (reviewed); treat it as about a 9.
2. docs/english-edition-rules.md sections 8, 9, 14 (with "All-in budgets") and 15.
3. The edition decisions (they are rulings, not gaps): the "EDITION DECISION" blocks in
   docs/runbooks/namibia-english/shared-facts.md.
4. The whole guide: content/namibia/en/<SLUG>.json (all fields). For itineraries also content/namibia/routemaps/<SLUG>.json.
5. For consistency, grep the other guides in content/namibia/en/ for the same fees, routes, distances and hotels.

Spot-check 3-5 key facts (prices, fees, rules, dates) with `python3 tools/readpage.py URL "regex"` (PDFs: download
with curl using a descriptive User-Agent "AfricaVela-review/1.0" into your scratchpad and read with pdftotext).
Never get around a 403 or bot wall; a blocked page is not an error of the guide unless the claim rests on it alone.

Score out of 10 (one decimal). Be strict: 8.5 means publishable after light edits; a wrong booking-critical fact
caps the guide at 8.0. Reply in at most 35 lines: first line `SCORE: N.N`, then findings with short quotes under the
editor brief's five headings, then a numbered list of the edits that would bring the guide to 9, in order of effect
(concrete: which field, what to add/cut/rewrite, which fact is wrong and what the source says).

Write your full reply (same text) to /home/user/africa/.work/namibia/scores/<SLUG>-<ROUND>.md before you reply.
