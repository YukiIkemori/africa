# Fixer brief: one Tanzania guide (AfricaVela) — resume session, 4 Dec 2026

You fix ONE guide, content/tanzania/en/<SLUG>.json (itineraries also content/tanzania/routemaps/<SLUG>.json), in
/home/user/africa on branch claude/tanzania-english, so that the next independent blind scorer gives it 8.5 or more
(aim for 9). Other fixers edit other guides at the same time.

Read first: CLAUDE.md (Non-negotiables); docs/english-edition-rules.md sections 3, 4, 5, 7, 8, 9, 11, 14 (with
"All-in budgets") and 15; .claude/skills/africavela-review-english/briefs/editor.md (the rubric the scorer uses);
docs/runbooks/tanzania-english/fix-brief.md (edition decisions 1-10 and EVERY round update, newest last: they win over
a scorer); docs/runbooks/tanzania-english/_coordinator-sweep.md (open cross-guide items); the newest score file named in
your task (.work/tanzania/scores/<SLUG>-<ROUND>.md); the guide; the model: the accepted guide of the same kind
named in your task (content/kenya/en/ or content/rwanda/en/).

Do every edit the score file lists, in its order of effect, unless a fix-brief decision says otherwise (then
follow the decision). Do not create new problems while fixing:
- Do not run git, generate.py or validate.py. Edit only your guide's files. Keep the file's JSON indentation and
  key order (json.load / json.dump with the same indent, ensure_ascii=False, trailing newline), or edit in place.
- Every number is in a `sources` entry whose `supports` states it (re-open pages with
  `python3 tools/readpage.py URL "regex"`; PDFs with curl -A "AfricaVela-research/1.0" into .work/tanzania/<SLUG>/
  and pdftotext), or it is cut. A business page supports only its own price/service. Never use a browser
  User-Agent, never get around a 403, captcha or bot wall: a blocked page is a gap (one plain sentence, or
  nothing). tanzaniatourism.com is a private tour company: never a source.
- No invented or estimated prices, timetables, hours, rules, reviews or visits; no first person; no mention of AI;
  never "checked on DATE" in prose (re-read sources get checkedOn 2026-12-04; sections keep asOf). No research
  narrative. The source is not the subject of a sentence. Stay22 only: no offers, no searchQuery.
- Each fact and caution once in the body (plus once in the answer box at most). Sections describe the place or
  season, not only logistics. Totals add up; N days = N-1 nights.
- Shared facts follow their owner guide (fees: safari-tanzania; seasons/rain/climb months: best-time-tanzania;
  entry: entry-tanzania; distances/flights: transport-tanzania; hotels: where-to-stay-tanzania; tips:
  money-tanzania; Kilimanjaro climb model: kilimanjaro; Ramadan: festivals-and-events-tanzania). If an owner guide
  looks wrong or two guides disagree, do NOT edit the other guide: write it in .work/tanzania/requests/<SLUG>.md
  with the source and mention it in your reply.
- Practical and planning guides name no hotel and carry no food box.
- modifiedAt 2026-12-04; review.status stays "drafted"; add one review.notes line for this pass.
- Gates: `python3 tools/article_check.py tanzania <SLUG>` (only "published without review.factCheckedOn" may
  remain) and `python3 tools/edition_lint.py tanzania` (nothing naming your guide).

Reply in at most 20 lines: what changed per fix item, sources re-read, shared-value conflicts found, open items.
