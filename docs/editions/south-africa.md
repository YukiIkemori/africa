# South Africa edition log

## Stage: english-drafting — 未完了 (incomplete), 2026-12-01

Branch `claude/south-africa-english` from `main` (10f6607); draft PR to `main` (not ready, not merged). Writer: Claude
(Yuki's instruction in the AfricaVela project thread, 2026-12-01), with six parallel writers, one owner per guide.
The country stays `hidden`; every guide has `review.status: "drafted"` and no `factCheckedOn`.

### Done

- `docs/south-africa-plan.md` (22 guides from LINEUP.md) and `docs/south-africa-writing-brief.md` (official sources,
  shared decisions).
- `content/south-africa/`: registry (22 rows), `country.json`, all 22 English guides, 106 photos (each viewed), route
  maps for `south-africa-10-days` and `south-africa-14-days`, the region map on first-trip, best-time and
  where-to-stay (spec `docs/research/area-maps/regions-south-africa.json`).
- `site/official-sources.json`: South Africa advisory links (UK, Germany, France).
- Blind score of every guide by an editor who did not write it (2026-12-01): 6.0–8.4. A fix round to the scorers'
  lists is running.

### Still to do (残っている作業)

1. Finish the fix round on all 22 guides (target 8.5), then a fresh blind check.
2. Consistency sweep across guides: Gautrain hours and fares, road distances (Cape Town–Knysna 473 or 490 km),
   car-hire rate by season, petrol-attendant tip, malaria wording, Kruger and Boulders fee wording, Kruger lodges in
   where-to-stay, bunny chow and koesister wording, Hermanus distance.
3. Finish gate: article_check for all 22, `edition_lint.py south-africa` (and `--urls`), build, validate, unit tests.
4. Hand-over file `docs/runbooks/south-africa-handoff-english.md` (per guide: score, fixed list, open items).
5. Stage `english-drafted` in this log with the head commit.

### Open items known now

- Blocked to scripts (never circumvented): sanparks.org, robben-island.org.za, capetown.travel, whc.unesco.org,
  travel.state.gov, dha.gov.za, flyairlink.com, flysafair.co.za, intercape.co.za, rtmc.co.za, graskopgorge.com (403);
  mtpa.co.za (502); hermanustourism.info and dffe.gov.za (connection reset).
- No official 2026/27 SANParks tariffs: the Kruger daily conservation fee and Boulders fee appear only as "about"
  figures from the travel press; Storms River Mouth and Robben Island fares are left out.
- No 2026/27 Ezemvelo (KZN Wildlife) fee table published; MTPA Panorama Route levies only in a 2023/24 schedule.
- 2027 school terms 3 and 4 differ between gov.za and the DBE gazette (best-time follows the gazette).
- Romanian ordinary passports are on neither DIRCO exemption list (entry guide says a visa is needed).
- `article_check.py` reports "published without review.factCheckedOn" for every drafted guide: writers must not set
  it, so the acceptor's review clears it.
- Lineup change: `south-africa-14-days` is Cape Town 4, Knysna 4, Hermanus 1, Kruger 4 (13 nights); LINEUP.md's
  4+4+4 was twelve. The trip-cost guide prices the 10-day route (nine nights).
