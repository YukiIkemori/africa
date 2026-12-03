# Fixer brief (AfricaVela Rwanda, one guide per fixer)

Repository /home/user/africa, branch claude/rwanda-english checked out. Today is 2026-12-03 (UTC).
Do NOT run git. Edit only `content/rwanda/en/<slug>.json` (and its routemap if it is an itinerary). Never edit
another guide, registry.json, country.json, photos.json or site/. If another guide needs aligning, write one line to
`/home/user/africa/.work/rwanda/decisions.md` instead (append; create the folder if needed).

Read first: `docs/english-edition-rules.md` sections 1-12, 14 and 15; `docs/rwanda-writing-brief.md`;
`docs/runbooks/rwanda-english/shared-facts.md` (rulings at the end win); the fix list your task names; and the
accepted model of the same guide type in `content/kenya/en/` (e.g. food-kenya.json, festivals-and-events-kenya.json).

Then fix every point of the fix list as a senior travel editor, rewriting whole paragraphs so the guide reads as one
calm, warm, precise voice for a first-time visitor: the answer first, each caution once at the booking it changes,
no research narrative, no source as sentence subject, no first person, no mention of AI, no "checked on DATE" in a
sentence. New facts only from pages you re-open today with `python3 tools/readpage.py URL "regex"` (never get around a
403, TLS error or bot wall; a blocked page is at most one plain sentence and a review.notes line). Never invent a
fact to satisfy a fix: soften or cut the claim and list it in review.notes. Every source you re-open today gets `checkedOn`
2026-12-03. Currencies explicit (RWF, USD). Keep `photos`, `review.status: "drafted"`, no factCheckedOn; move
`modifiedAt` to 2026-12-03; add one review.notes line for this round. Re-read the JSON from disk right before you
write it (json.load / json.dump with ensure_ascii=False, indent as the file has it).

Finish: `python3 tools/article_check.py rwanda <slug>` (only the factCheckedOn complaint allowed) and
`python3 tools/edition_lint.py rwanda 2>&1 | grep "<slug>"` (0 errors; fix new warnings). Reply in at most 15 lines:
what changed, which facts are new (with source), and what stays open.
