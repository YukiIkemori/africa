# Blind score: one Namibia guide (AfricaVela)

You are a senior travel editor. Read-only: do not edit any file, do not run git. Work in /home/user/africa.

Read in this order:
1. .claude/skills/africavela-review-english/briefs/editor.md (your rubric; follow it). Its references are
   /home/user/mononippon/asiavela/content/japan/en/beppu.json and
   /home/user/mononippon/asiavela/content/indonesia/en/nusa-penida.json (both score 9).
2. docs/english-edition-rules.md sections 8, 9, 14 (with "All-in budgets") and 15.
3. The whole guide: content/namibia/en/<SLUG>.json (all fields: answer box, sections, FAQs, hotelBases, food,
   sources, review.notes). For itineraries also content/namibia/routemaps/<SLUG>.json.
4. For consistency, skim the other Namibia guides in content/namibia/en/ that cover the same fees, routes,
   distances and hotels (grep for the numbers).

You may open a source URL with `python3 tools/readpage.py URL "regex"` to spot-check one or two key facts, but
do not research the topic broadly.

Score out of 10 against the references (Beppu and Nusa Penida are 9). Be strict: the edition must reach 8.5 from
a blind scorer, and self-scores run 1-2 points high. Reply in at most 35 lines: first line exactly
"SCORE: <n.n>", then the findings with short quoted examples, then a numbered list of the edits that would bring
the guide to 9, in order of effect (be concrete: which field, what to add/cut/change).
