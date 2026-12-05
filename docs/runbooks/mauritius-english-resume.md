# Mauritius English edition: where the work stopped (2 December 2026)

Paused on Yuki's instruction (2 December 2026): countries now go one at a time in priority order, and
Mauritius is last. Translation is not part of this round: finish the English edition up to the finish gate only.

## Blind scores (pass mark 8.5, independent scorer, new scorer per round)

Passed (14): entry, money, transport, health-and-safety, solo-female-travel, first-trip, food, port-louis,
chamarel-and-black-river-gorges, belle-mare-and-the-east, grand-baie-and-the-north (8.6),
festivals-and-events-mauritius (8.5), best-time-mauritius (8.5), blue-bay-and-mahebourg (8.5).

Not yet passed (6), with the latest score and the next step:

| Guide | Latest | Next step |
|---|---|---|
| where-to-stay-mauritius | 8.3 (scores15) | apply the scores15 edits, rescore with brief 16 |
| flic-en-flac-and-the-west | 8.0 (scores12), fixed after it | rescore with brief 13 |
| le-morne | 8.0 (scores10) | one-pass restructure from all score files, then rescore with brief 11 |
| mauritius-trip-cost | 7.8 (scores6) | one-pass restructure (summary table, MUR 100 rounding, Christmas line, breakfast about MUR 300 as money-mauritius), then align 10-days, first-trip, money |
| mauritius-10-days | 8.3 (scores6) | after trip-cost: budget table first, link trip-cost for line items, voice pass; rescore brief 7 |
| mauritius-7-days | 8.2 (scores6), fixed after it (MUR 132,500 for two) | align breakfast with trip-cost, rescore brief 7 |

Scorer briefs are `.work/scorer-brief-N.md` (N up to 30); score files go to `.work/scoresN/`. `.work/` is
git-ignored, so on a fresh container the briefs must be recreated from `.work` backups or rewritten.

## Edition decisions made during the score rounds

- Destination guides: "What it costs" list of topic costs, no trip total. Itineraries and trip-cost: all-in.
- Catamaran Cruises Mauritius: "from EUR 70" / "from EUR 86", no qualifier (flic done; sweep le-morne,
  grand-baie, 7-days, 10-days, trip-cost).
- Tourist fee EUR 3 per person per night (age 12+) is added on top of every room rate, LUX* included.
- Maha Shivaratree (6 March 2027): two nights near Chamarel (3 and 4 March), lake on the morning of 4 or 5 March,
  back to the coast on 5 March; 6 March belongs to the pilgrims.
- Le Morne Brabant section 2: closed by the Le Morne Heritage Trust Fund's notice of 6 October 2026; Cabinet took
  note on 2 October (not a "Cabinet decision").
- Hotel Riu Palace Mauritius is Riu's adults-only hotel at Le Morne (riu.com, 2 December 2026); KAYAK's
  "Riu Le Morne Adults-only" listing is the same hotel under its older name.
- Trip-cost round 5 figures (before the planned restructure): totals for two 101,100 / 155,100 / 326,000;
  mid per day for two MUR 15,500 (about EUR 300). first-trip and money quote these.

## Open items (sources not published or unreachable)

Île aux Aigrettes fee and tour times (Mauritian Wildlife Foundation site does not respond); Casela day-ticket
price (not in text); local taxi fares (only airport fares are official); official bus route numbers and Metro
hours; Teemeedee season; Champ de Mars racing prices (Turf Club unreachable); Mahébourg Monday fair hours
(council page 403); no café breakfast with a menu price in Grand Baie or Le Morne.

## After all 20 pass

Consistency sweep (`.work/sweep-notes.md`), final blind score of all 20, finish gate (article_check, edition_lint
with --urls, build and validate with --origin, unit tests), edition log update, PR #9 body update (stays draft).
