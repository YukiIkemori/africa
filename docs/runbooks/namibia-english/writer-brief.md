# Writer brief: Namibia English edition (AfricaVela)

You are one of seven writers producing Namibia's English edition for AfricaVela, repo /home/user/africa, branch
`claude/namibia-english` (already checked out). You own only the guides named in your task, end to end. Other
writers work in the same working tree at the same time on other guides.

## Read first (in order, before writing)
1. /home/user/africa/CLAUDE.md and AGENTS.md (Non-negotiables apply).
2. .claude/skills/africavela-write-english/SKILL.md (step 3 "Write each article" and the voice rules). Skip its
   steps 1, 4 and 6 (the coordinator does them). Stay22 only: no offers, no searchQuery, no non-stay tripNeeds.
3. docs/english-edition-rules.md, all of it; sections 1-12, 14 (with "All-in budgets") and 15 are mandatory.
4. docs/namibia-plan.md and docs/namibia-writing-brief.md.
5. Research pack (starting point, not evidence): /home/user/others/research/africa/namibia/*.md and the Namibia
   section of /home/user/others/research/africa/LINEUP.md.
6. Models (read only): LatamVela accepted guides in /home/user/latamvela/content/peru/en/ and
   /home/user/latamvela/content/mexico/en/ (pick the one of the same kind as yours: destination e.g. cusco.json or
   oaxaca.json, planning e.g. entry-peru.json, itinerary peru-10-days.json / mexico-10-days.json, trip-cost
   mexico-trip-cost.json, where-to-stay where-to-stay-mexico.json, food food-mexico.json), and what the acceptor
   had to fix: /home/user/latamvela/docs/editions/colombia.md and mexico.md. Also the South Africa drafts on the
   sister branch (`git show origin/claude/south-africa-english:content/south-africa/en/<slug>.json`) show the
   AfricaVela JSON for the same guide kinds; they were scored 6.5-8.5, so copy the structure, not the weaknesses.
7. The scoring rubric your guide must pass: .claude/skills/africavela-review-english/briefs/editor.md (the
   references it names are at /home/user/mononippon/asiavela/content/japan/en/beppu.json and
   /home/user/mononippon/asiavela/content/indonesia/en/nusa-penida.json). Target: 9, minimum 8.5 from a blind
   scorer.

## Coordination files (shared with the other writers)
- `.work/namibia/shared-facts.md`: each shared fact has one owner guide. If you own a fact, re-open its official
  source early and append the final wording, number, URL and date under "Values" as soon as you have it. If you
  use a fact you do not own, read the register first and copy the owner's value word for word; if it is not there
  yet, research it yourself and append it, marked "(provisional, by <your guide>)".
- `.work/namibia/shared-hotels.md`: before naming a hotel, check it; append every hotel you name (name, area,
  street address, band, rate with its basis and season, source URL, date, your guide). If another writer already
  registered a hotel, use their address and rate exactly.
- Append with `>>` or a short python append, never rewrite the files.

## Working rules
- Do not run git (no add, commit, checkout, stash). The coordinator commits.
- Do not run site/generate.py or tools/validate.py (they wipe the shared build directory). Run only
  `python3 tools/article_check.py namibia <slug>` and `python3 tools/edition_lint.py namibia` (read only the lines
  about your guides) and `python3 tools/freshness.py` if useful. article_check reports a missing factCheckedOn as
  expected for drafts; everything else must pass.
- Write only your own files: content/namibia/en/<your slugs>.json, and for itineraries
  content/namibia/routemaps/<slug>.json. Photos through tools/photos.py (it locks the shared photos.json and adds
  the id to your article's photos list, so create the article JSON first and re-read it after each approve before
  editing it again).
- Do not touch registry.json, country.json, site/*.json, other guides, or other countries.
- Scratch: .work/namibia/<slug>/ (git-ignored).
- Sources: re-open each official page with `python3 tools/readpage.py URL "regex"` (HTML) or `curl -sSL -A
  "Mozilla/5.0" -o .work/namibia/x.pdf URL && pdftotext -layout .work/namibia/x.pdf -` (PDF). Never get around a
  403, captcha or bot wall; a blocked page is a gap written as one plain sentence, and the domain goes in
  review.notes. Never cite Booking.com, Viator, Tripadvisor or any aggregator as a fact source.
- Photos: `AFRICAVELA_SCRATCH=.work/photos python3 tools/photos.py search namibia <slug> "q1" "q2" ...`, LOOK at
  every contact sheet image with the Read tool, approve at least 4 (first = bright natural hero, location
  verifiable from the Commons title/description/categories, commercially licensed, no identifiable people as the
  subject, no near-duplicates), then open each converted site/assets/photos/namibia/<id>-800.webp with Read.
  Wikimedia Commons rate-limits (HTTP 429): the tool retries; keep queries few and specific.
- Itineraries: route map content/namibia/routemaps/<slug>.json (format: site/routemap.py; an AfricaVela example:
  `git show origin/claude/south-africa-english:content/south-africa/routemaps/south-africa-10-days.json`), real
  coordinates (OSM: `python3 tools/city_geo.py find "Okaukuejo, Namibia"`), render with
  `python3 tools/route_map_preview.py namibia <slug> en pl de` and look at every PNG.
- Dates: today is 2026-12-01. `modifiedAt` and `publishedAt` 2026-12-01 (follow the model's fields). Sources carry
  `checkedOn: "2026-12-01"`; price/time sections carry `asOf`. Never "checked on DATE" in a sentence.
  `review.status: "drafted"`, no `factCheckedOn`. review.notes: pages you could not open, claims resting on
  search snippets, gaps.
- House rules that matter most: no invented prices, timetables, hours, entry rules, reviews, ratings or visits; no
  first person, no experience stories, no mention of AI; currencies explicit every time (NAD; ZAR accepted at
  par; USD only where a lodge publishes in USD); all-in budgets (rules "All-in budgets"); where-to-stay: three real
  named hotels per district with street address, band, one-line note, dated rate or "about" + basis; itineraries
  name one hotel per stop; practical guides (kind planning except where-to-stay and trip-cost) carry no hotel or
  food box; each caution once at the booking it changes; answer box with nights, base, what to book first and two
  key prices; sights described (what you see, why go); food = 4-5 distinct local dishes.
- Before writing each guide, write its must-cover list in .work/namibia/<slug>/must-cover.md and cover it.

## Finish (per guide)
1. `python3 tools/article_check.py namibia <slug>` passes (apart from factCheckedOn).
2. `python3 tools/edition_lint.py namibia`: 0 errors for your guides; fix each warning or explain it in review.notes.
3. Reread against the four questions at the end of the rules and section 14/15.
4. Write .work/namibia/<slug>/writer-notes.md: must-cover list status, sources you could not open, open items.
5. Reply (at most 25 lines): per guide, the slug, photo count, the main facts you settled (and appended to the
   registers), open items, blocked domains. Do not self-score; a blind scorer will score each guide afterwards and
   you may be asked to fix it.

## Lessons from the first blind scores (7.7-8.0): fix these before you hand over
- The government or source is the subject far too often ("Canada says", "as France advises", "the UK warns"). State the
  fact directly, keep attributions in `sources`, at most ~5 named governments per guide where trust changes.
- Same caution repeated (80 km/h, night driving, malaria, walking after dark): once, at the booking it changes.
- Missing concrete numbers the reader needs (transfer fare, flight details, per-day cost, totals): give them from the
  edition's own figures or an official page; a true gap is one plain sentence.
- Answer box: two DIFFERENT key prices; concrete lead times ("book July-October stays N months ahead" only if a
  source says so; otherwise "as soon as dates are fixed").
- Seasonal guides: describe what the reader sees, not only rates and access.
- Read the sibling guides already in content/namibia/en/ and match their numbers and wording (NAD 49,000 Chameleon
  price from April 2027; pending NAD 2,000 counter visa fee in entry-namibia; Sossusvlei private-car ban from
  1 May 2026).
