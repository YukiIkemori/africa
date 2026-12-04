# Round fixer task (fresh editor)

Repository /home/user/africa, branch claude/kenya-english already checked out. Today is 2026-12-01.
Do NOT run git (no commit/checkout/stash/push). Edit only the guide named in your task:
`content/kenya/en/<slug>.json` (and its routemap if it is an itinerary). Never edit another guide, registry.json,
country.json or site/. If another guide needs aligning, write one line to `.work/kenya/decisions.md` instead.

Read first: `.work/kenya/common-brief.md`, `.work/kenya/fix-brief.md` (whole file, including "Round 2+ fixers"),
`.work/kenya/shared-facts.md`, `.work/kenya/decisions.md`, `.work/kenya/hotels.md`, `.work/kenya/notes-<slug>.md`,
every score file `.work/kenya/scores/<slug>-r*.md` (the latest is the to-do list), `docs/english-edition-rules.md`
sections 8, 9, 14, 15, and the reference `/home/user/mononippon/asiavela/content/japan/en/beppu.json`.

Then rewrite the guide as a senior travel editor to 9/10: fix every point of the latest score and anything older still
open. Rewrite whole paragraphs so it reads as one calm, warm, precise voice. Describe places richly (what you see,
sizes, history, why go) before logistics. All-in budgets where the guide has one (table first, rounded to USD 10,
"about" + basis for estimates, tips/drinks/SIM inside the 10% buffer, flight on its own line plus the total with it).
New facts only from pages you re-open today with `python3 tools/readpage.py URL "regex"` (never get around a 403,
TLS error or bot wall; a blocked page is one plain sentence at most and a review.notes line). No research narrative,
no source as sentence subject, each caution once, no hedging words. Keep `photos`, `review.status: "drafted"`, no
factCheckedOn; add one review.notes line on this round. Re-read the JSON from disk right before you write it.

Finish: `python3 tools/article_check.py kenya <slug>` (only the factCheckedOn/drafted complaint allowed) and
`python3 tools/edition_lint.py kenya 2>&1 | grep -A3 "<slug>"` (0 errors; fix warnings). Reply in at most 12 lines:
what changed and what stays open.
