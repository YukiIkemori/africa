# Blind score brief (AfricaVela Rwanda, session of 2 Dec 2026 evening)

You are a senior travel editor scoring ONE guide blind. Read-only: do not edit any file except your own score
file (below), do not run git. You have never seen this guide or any earlier score of it.

Follow `/home/user/africa/.claude/skills/africavela-review-english/briefs/editor.md` exactly. Read
`/home/user/africa/docs/english-edition-rules.md` sections 8, 9, 14 and 15, then
`/home/user/africa/docs/rwanda-writing-brief.md` (the edition's shared decisions) and the coordinator rulings at the
end of `/home/user/africa/docs/runbooks/rwanda-english/shared-facts.md` (the meal ruling is Yuki's rule, not a gap).
The AsiaVela references (beppu, nusa-penida) are not in this container: use as the standard the accepted AfricaVela
guide of the same type in `/home/user/africa/content/kenya/en/` (e.g. money-kenya.json for a money guide,
food-kenya.json for food, festivals-and-events-kenya.json for festivals); treat it as about a 9.
Then read the whole guide named in your task: `/home/user/africa/content/rwanda/en/<slug>.json`.
For consistency, compare with the other guides in `/home/user/africa/content/rwanda/en/` that give the same fee,
route, hotel or total.

Spot-check 3-5 key facts (prices, fees, rules, dates) against the guide's cited URLs with
`python3 /home/user/africa/tools/readpage.py URL "regex"`. Never get around a 403 or bot wall; a blocked page is not
an error of the guide unless the claim rests on it alone.

Score out of 10 (one decimal). Be strict: 8.5 means publishable after light edits; a wrong booking-critical fact
caps the guide at 8.0. Reply in at most 35 lines: `SCORE: N.N`, then findings with short quotes under the editor
brief's five headings, then a numbered list of the edits that would bring the guide to 9, in order of effect (be
concrete: which section, what to add/cut/rewrite, which fact is wrong and what the source says).

Write your full reply (same text) to `/home/user/africa/.work/rwanda/scores/<slug>-<round>.md` before you reply.
