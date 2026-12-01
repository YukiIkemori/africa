# South Africa edition log

## Stage: english-drafted — 2026-12-01

Branch `claude/south-africa-english` from `main` (10f6607), draft PR #8 (https://github.com/YukiIkemori/africa/pull/8),
not ready, not merged. Content head commit `863b7d0`. Writer: Claude (Yuki's instruction in the AfricaVela project,
2026-12-01), six parallel writers with one owner per guide. The country stays `hidden`; all 22 guides are
`review.status: "drafted"` with no `factCheckedOn`.

- 22 guides (11 planning, 9 destinations, 2 itineraries with route maps), 106 photos, region map spec.
- Two blind scores and two fix rounds, plus one consistency sweep: score 2 ranges 6.5–8.5 (entry 8.5; panorama-route
  6.5, kruger-national-park and durban 7.0 are the weakest). Per-guide scores, fixes and open items:
  [handoff](../runbooks/south-africa-handoff-english.md).
- Finish gate: article_check only reports the expected factCheckedOn error; edition_lint 0 errors, 20 warnings
  (official compound names, explained); eight non-2xx source URLs listed in the handoff; build, validate and 344
  unit tests pass.
- Next stage: acceptance (`docs/english-workflow.md`, Acceptor) by an agent that did not write the guides.

### Blocked domains (never circumvented)

sanparks.org, robben-island.org.za, capetown.travel, whc.unesco.org, travel.state.gov, dha.gov.za, flyairlink.com,
flysafair.co.za, intercape.co.za, rtmc.co.za, graskopgorge.com, shark.co.za, featherbed.co.za (403); mtpa.co.za (502);
hermanustourism.info and dffe.gov.za (connection reset); AfrikaBurn (bot wall).

### Open items

- SANParks 2026/27 tariffs: the Kruger daily conservation fee and the Boulders fee are "about" figures from the travel
  press; Storms River Mouth fee, Kruger gate times, rest-camp and guided-drive prices and Robben Island fares are
  left out.
- Ezemvelo (KZN Wildlife) 2026/27 fees and MTPA Panorama Route levies are not published in a readable form.
- 2027 school terms 3 and 4 differ between gov.za and the DBE gazette (best-time follows the gazette).
- Romanian and several other EU ordinary passports are on neither DIRCO exemption list (entry says a visa is needed;
  Home Affairs is 403, so visa fees and processing times are not given).
- Plaisir's tasting page now answers 404 (ZAR 110 tasting used in five guides); the Old Harbour Museum page 404.
- `cape-town-1` photo licence statement to recheck on Commons.
- Region map files are built at review from `docs/research/area-maps/regions-south-africa.json` (validate rejects
  them for unpublished guides); area names need the 14 languages.
- Lineup change: `south-africa-14-days` is Cape Town 4, Knysna 4, Hermanus 1, Kruger 4 (13 nights).
