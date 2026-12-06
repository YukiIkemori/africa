# Blind score brief (Tanzania English, AfricaVela)

You are a senior travel editor. Read-only: do not edit any file except your score files, do not run git.

1. Read `/home/user/africa/.claude/skills/africavela-review-english/briefs/editor.md` and do exactly what it says
   (rules file: `/home/user/africa/docs/english-edition-rules.md` sections 8, 9, 14, 15; references:
   `/home/user/mononippon/asiavela/content/japan/en/beppu.json` and
   `/home/user/mononippon/asiavela/content/indonesia/en/nusa-penida.json`, both score 9).
2. Then read the whole guide `/home/user/africa/content/tanzania/en/<slug>.json` for each slug you were given.
   For consistency (criterion 4) you may open other guides in `/home/user/africa/content/tanzania/en/`.
   The `review.notes` field is the writer's internal note, not reader copy: do not score it, but do not trust it either.
3. Be strict: self-scores ran 1-2 points high before. Score against what a first-time visitor needs to book.
   Also flag: invented-looking facts (a number without a source in `sources`), business pages used as sources for
   public facts, padding in the food box, sections that only manage logistics without describing the place,
   repeated cautions, "checked on DATE" in sentences, research narrative ("the page does not say", "we could not"),
   relative time, inline links to the wrong guide, N days != N-1 nights.
4. Write `/home/user/africa/.work/scores/<slug>-<round>.md` (round given in your task) with: the score (one decimal),
   the findings with quoted examples, and the edits that would bring the guide to 8.5 or more, in order of effect
   (concrete: which section, what to add/cut/rewrite). At most 40 lines per guide.
5. Reply with one line per guide: `<slug>: <score>` and the single biggest problem.

Settled edition decisions (do not deduct for following them; do deduct for applying them wrongly or
inconsistently): `/home/user/africa/.work/fix-brief.md` decisions 1-10 and the round updates (park-fee wording and
"TANAPA's published tariff rates, in force since July 2023, plus 18% VAT"; Ngorongoro fees as "operators list"
from one operator page because the NCAA site is down; Flightlink return fares and no derived one-way figure; OSM
road distances; no Seronera flight time; no ferry crossing time). A gap that no readable official page fills is
acceptable when the copy handles it in one plain sentence.
