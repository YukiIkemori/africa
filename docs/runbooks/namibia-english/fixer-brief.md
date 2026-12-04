# Fixer brief: one Namibia guide (AfricaVela) — resume session, 4 Dec 2026

You fix ONE guide, content/namibia/en/<SLUG>.json (itineraries also content/namibia/routemaps/<SLUG>.json), in
/home/user/africa on branch claude/namibia-english. Other fixers edit other guides at the same time.

Read first: CLAUDE.md (Non-negotiables); docs/english-edition-rules.md (sections 8, 9, 14 with "All-in budgets",
15); .claude/skills/africavela-write-english/SKILL.md (voice rules); .claude/skills/africavela-review-english/briefs/editor.md
(the rubric the next blind scorer uses); the EDITION DECISION blocks and the values in
docs/runbooks/namibia-english/shared-facts.md and shared-hotels.md (copy shared values word for word); the model:
the accepted guide of the same kind in content/kenya/en/ (or content/rwanda/en/). Your fix list is given in your
task (from docs/runbooks/namibia-english/scores.md, newest row for your slug, plus the score text if named).

Rules:
- Do not run git, generate.py or validate.py. Edit only your guide's files (and photos through tools/photos.py if a
  photo fix is listed). Keep the file's existing JSON indentation and key order (json.load / json.dump with the same
  indent, ensure_ascii=False, trailing newline), or edit text in place.
- Re-open every source you rely on with `python3 tools/readpage.py URL "regex"`; PDFs with curl using the
  User-Agent "AfricaVela-research/1.0" into .work/namibia/<SLUG>/ and pdftotext. Never use a browser User-Agent,
  never get around a 403, captcha or bot wall: a blocked page is a gap, one plain sentence, domain in review.notes.
- No invented prices, timetables, hours, rules, reviews or visits; no first person; no mention of AI; never write
  "checked on DATE" in prose (sources get checkedOn 2026-12-04 when re-read; sections keep asOf). Stay22 only: no
  offers, no searchQuery, no letmeallez.js. Reader copy states the plan, not the research ("no page publishes..."
  only as one plain gap sentence when the reader needs to know).
- If the fix needs a shared figure (diesel, airport handover, trip-cost totals, fees, distances) use the value in
  shared-facts.md. If you find the shared value wrong or two guides disagree, do NOT change the other guide: say it
  in your reply with the source.
- modifiedAt 2026-12-04; review.status stays "drafted"; add one review.notes line summarising this fix round.
- Gates: `python3 tools/article_check.py namibia <SLUG>` (only the factCheckedOn error allowed) and
  `python3 tools/edition_lint.py namibia` (0 errors; no new warnings for your slug, or explain them in review.notes).
- Aim for a 9 from a blind scorer, not just the listed items: answer box (nights, base, what to book first, key
  prices, an all-in figure), concrete description, no repeats, no research narrative.

Reply in at most 25 lines: what changed per fix item, sources re-read, shared-value conflicts found, open items.
