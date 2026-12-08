# AfricaVela status

Updated 2026-12-07. Steps follow LatamVela's set-up (`YukiIkemori/latamvela`, `STATUS.md` and its first PR) and
MenaVela's build guide ("menavela 構築説明書（AsiaVela方式）"). [Yuki] / [dots] marks work that needs an account;
dots receives requests through the relay.

## Decided

- Countries (Yuki, 2026-12-01): South Africa, Kenya, Tanzania (with Zanzibar), Namibia, Rwanda, Mauritius, all
  `hidden` until published. Sub-Saharan Africa only: Egypt and Morocco are MenaVela's.
- Languages: the same 15 as the sister sites (en de fr it es sv nl da no fi pl pt cs hu ro).
- Domain: africavela.com (bought by Yuki, 2026-12-01). Repository: YukiIkemori/africa.
- Region pages: `/<lang>/africa/`. Brand: AfricaVela. Home page groups: Southern Africa (South Africa, Namibia),
  East Africa (Kenya, Tanzania, Rwanda), Indian Ocean islands (Mauritius).
- Research and English editions: Yuki's second Claude account, from the paste-ready prompts in the project files
  (`africavela/01-research-prompt.md`, `02-english-prompt.md`). Research and lineups go to `YukiIkemori/others`
  `research/africa/`; English one country per session on `claude/<country>-english` as a draft PR. Claude in the
  project accepts, fixes and merges.

## A. Preparation

- [x] Copy the generator, tools, skills, rules, runbooks and workflows from LatamVela (main at dc1f64b, 2026-12-01);
      rename to AfricaVela. LatamVela's articles, photos, OG images, plans, research and edition logs were not copied.
- [x] Countries, ISO codes, map bounds (`tools/validate.py` GEO and the region box), route-map land
      (`site/geo/land.json`, Natural Earth 1:10m, Namibia to Kenya with Madagascar, Mauritius and Rodrigues) and
      currencies (ZAR, KES, TZS, NAD, RWF, MUR in `tools/translation_currency.json`; aliases to check on the first guides).
- [x] Data files emptied (calendar rows, entry table rows, Americas cells, official sources, image licences, photo
      captions). Alerts, event markup and Stay22 items were already empty.
- [x] Front page copy (`site/content.json`: headline, title, intro, country names and card lines) and region names
      written for Africa in 15 languages. Written by one agent in every language: needs an independent language check.
- [x] Site-wide `X-Robots-Tag: noindex` back in `site/firebase.json`; `hosting.site` emptied until dots creates it.
- [x] Logo mark and icons: A mark (header, favicon, touch icon, 512 logo).
- [x] Sister-site footer: AsiaVela, MenaVela and LatamVela (`ui.json` `sisterSites`, `SISTER_SITES` in generate.py).
- [x] Own IndexNow key in `africavela-hosting.yml`.
- [x] Region copy for Africa in 15 languages (2026-12-01): theme hubs (`site/themes.json`), festival calendar and
      entry table page copy (`site/calendar.json`, `site/entry-table.json`); LatamVela's country notes removed from
      `site/entry-americas.json`. Written by one agent: include in the independent language check. The calendar's
      front teaser names Easter, Eid al-Fitr and Diwali: keep them as rows when the calendar is built.
- [x] Hungarian pages named "AsiaVela" in inflected forms (AsiaVelát, AsiaVelával ...): fixed to AfricaVela, and
      "a AfricaVela" to "az AfricaVela".
- [x] Festival calendar rows and entry-table rows (2026-12-06): 127 calendar rows (every 2027 public holiday, Easter,
      Eid al-Fitr, Divali, festivals and events), six entry-table rows and US/CA/AU cells, from the reviewed festival
      and entry guides and official sources; dates and sources checked and translations reviewed by separate agents
      (reports in the PR). The pages appear when a country is public. Festival-date Stay22 boxes use the dated rows.
- [ ] [Yuki] Ruleset on `main`: PR required, 0 approvals, required check `check`, no force push or deletion.

## Launch (2026-12-07)

All six countries went public together in all 15 languages at Yuki's request (2026-12-07): `liveLanguages` lists
all 15, the site-wide noindex header is gone, front photos and share images are in, the English eyebrow says "in 15
languages", and the festival calendar (127 rows), entry-rules table, theme hubs, sitemaps (index plus one per
language), hreflang, robots.txt and llms.txt are built from the public countries. The cross-site footer block was
removed from every site on 2026-12-02, so the sister sites need no change.

Gap fixes against AsiaVela (2026-12-07): festival Event markup for 15 calendar rows (`site/event-markup.json`), the
women's solo travel stay box (`stay-boxes.json` `solo`, ported from AsiaVela), coordinates on the 54 country-wide
guides that had none, the heritage theme hub (7 guides) plus Serengeti and the Garden Route in the nature hub (theme
`match.also`), and Mexican, Brazilian, Argentine, Chilean and Colombian passports in the entry table
(`docs/research/entry-americas-2026-12.md`). The new copy (solo box text, entry-table headings, the `zaeta` note) was
written by one agent in 15 languages: include it in the independent language check. Later the same day: Stay22 hotels in the four booking-led practical guides (safari Kenya and
Tanzania, gorilla trekking, self-drive Namibia; Yuki's exception, `stay-picks.json` with `after`), and the region maps of
Namibia and Mauritius (first trip, best time, where to stay). Area maps (2026-12-07): the Tanzania region map (first trip, best time, where to stay) and city area maps for Cape Town,
Johannesburg, Durban, Nairobi, Kigali, Windhoek, Swakopmund (with Walvis Bay), Arusha, Stone Town and Port Louis, each in
its city guide. Points come from Nominatim and the OSM editing API, outlines from the OSM land polygons
(`tools/city_geo.py fetch-api`; Overpass still resets the connection here). Specs are in `docs/research/area-maps/`; the
label translations were written by one agent, so include them in the independent language check. Still to do from the
comparison: the /africa/ hub and twelve month guides, city stay guides, multi-country itineraries.

The /africa/ hub and the January-June month guides went live in 15 languages on 2026-12-08 (`docs/editions/africa.md`;
template `docs/month-guides-template.md`); July-December follow from a parallel thread.

Family travel guides (2026-12-08): `family-<country>` for all six countries, in 15 languages, with Stay22 hotel
boxes from each where-to-stay guide (`stay-picks.json`, `after` the rooms section) and a family-week budget.

Still open: Search Console (domain + 15 prefixes), Bing and sitemap submission through dots.

## Launch day checklist (kept for reference)

- Sister sites: add `('africavela', 'africavela.com', 'Africa', <AfricaVela's live languages>)` to `SISTER_SITES` in
  `site/generate.py` of `YukiIkemori/mononippon` (`asiavela/`), `YukiIkemori/menavela` and `YukiIkemori/latamvela`.
  The AfricaVela line is already in each site's `ui.json` `sisterSites` in 15 languages (mononippon #662, menavela #62,
  latamvela #66, 2026-12-01), so the block appears with that one line. AfricaVela's own footer already shows the
  other three.
- `site/firebase.json`: replace the site-wide `X-Robots-Tag: noindex` with the per-path header (as LatamVela PR #31).
- Front photo and licence per public country (`site/image-licenses.json`, `photo-copy.json`), `tools/make_og.py`,
  `tools/make_thumbs.py`; `homeHero` must be a public country.
- Search Console (domain + 15 prefixes), Bing, sitemap submission through dots.
- Front-page eyebrow (`site/content.json`): English says "Source-checked travel guides", the other 14 languages
  say "... in 15 languages". When all 15 languages are live, change English to "Source-checked travel guides in 15
  languages" (as LatamVela did on 2026-12-01).

## B. Accounts and hosting (through dots)

- [x] Firebase project and Hosting site `africavela-d573f` on Blaze (dots, 2026-12-01).
- [x] Workload Identity for the deploy workflows on `main` and the repository variables
      `FIREBASE_PROJECT_ID`, `FIREBASE_SITE_ID`, `GCP_WIF_PROVIDER`, `GCP_SERVICE_ACCOUNT` (dots, 2026-12-01). First
      deploy run 46563950819 published to https://africavela-d573f.web.app/ (200, `X-Robots-Tag: noindex`); only its
      "Verify the live site" step failed because africavela.com is not connected yet.
- [ ] [dots/Yuki] Connect africavela.com and www (www 301 to the bare domain).
- [x] GA4 G-7VMWXG72S6, Clarity zm16o40hqu in `site/partners.json` (Stay22 only since 2026-12-01: Viator,
      GetYourGuide, Klook (site AID 145903, unused) and 12Go removed with `site/klook.json` and `site/twelvego.json`); africavela.com and www
      added in Stay22 (dots, 2026-12-01).
- [ ] Terms, privacy, contact and editorial policy: copied from LatamVela (same operator); confirm before launch.
- [ ] Search Console (domain + 15 language prefixes), Bing, IndexNow at launch.

## C. Country editions

| Country | Stage | Log |
|---|---|---|
| South Africa | Public 2026-12-07 (22 guides, 15 languages) | `docs/editions/south-africa.md` |
| Kenya | Public 2026-12-07 (22 guides, 15 languages) | `docs/editions/kenya.md` |
| Tanzania | Public 2026-12-07 (21 guides, 15 languages) | `docs/editions/tanzania.md` |
| Namibia | Public 2026-12-07 (20 guides, 15 languages) | `docs/editions/namibia.md` |
| Rwanda | Public 2026-12-07 (19 guides, 15 languages) | `docs/editions/rwanda.md` |
| Mauritius | Public 2026-12-07 (20 guides, 15 languages) | `docs/editions/mauritius.md` |

Per country, besides the guides: `country.json`, `registry.json`, official-sources and entry-table rows,
ministry pages in `site/readers.json`, country photo and licence, `make_og.py`, calendar rows.
