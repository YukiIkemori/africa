# AfricaVela status

Updated 2026-12-01. Steps follow LatamVela's set-up (`YukiIkemori/latamvela`, `STATUS.md` and its first PR) and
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
      captions). Klook, 12Go, alerts, event markup and Stay22 items were already empty.
- [x] Front page copy (`site/content.json`: headline, title, intro, country names and card lines) and region names
      written for Africa in 15 languages. Written by one agent in every language: needs an independent language check.
- [x] Site-wide `X-Robots-Tag: noindex` back in `site/firebase.json`; `hosting.site` emptied until dots creates it.
- [x] Logo mark and icons: A mark (header, favicon, touch icon, 512 logo).
- [x] Sister-site footer: AsiaVela, MenaVela and LatamVela (`ui.json` `sisterSites`, `SISTER_SITES` in generate.py).
- [x] Own IndexNow key in `africavela-hosting.yml`.
- [ ] Region copy still LatamVela's in the 14 other languages: the theme hubs (`site/themes.json`; English done),
      the festival calendar and entry table page copy (`site/calendar.json`, `site/entry-table.json`,
      `site/entry-americas.json` notes). Rewrite with the rows / translations, before the first country goes public.
- [ ] [Yuki] Ruleset on `main`: PR required, 0 approvals, required check `check`, no force push or deletion.

## B. Accounts and hosting (through dots)

- [ ] [dots] Firebase project and Hosting site on Blaze; site ID into `site/firebase.json` `hosting.site`.
- [ ] [dots] Workload Identity for the deploy workflows on `main` and the repository variables
      `FIREBASE_PROJECT_ID`, `FIREBASE_SITE_ID`, `GCP_WIF_PROVIDER`, `GCP_SERVICE_ACCOUNT`. Until they exist the
      hosting workflow skips the deploy.
- [ ] [dots/Yuki] Connect africavela.com and www (www 301 to the bare domain).
- [ ] [dots] GA4 property and measurement ID, Clarity project, Klook site AID for africavela.com; declare
      africavela.com (with www) in Stay22. Put the IDs in `site/partners.json`.
- [ ] Terms, privacy, contact and editorial policy: copied from LatamVela (same operator); confirm before launch.
- [ ] Search Console (domain + 15 language prefixes), Bing, IndexNow at launch.

## C. Country editions

| Country | Stage | Log |
|---|---|---|
| South Africa | Research and English: second Claude account | `docs/editions/south-africa.md` |
| Kenya | Research and English: second Claude account | `docs/editions/kenya.md` |
| Tanzania | Research and English: second Claude account | `docs/editions/tanzania.md` |
| Namibia | Research and English: second Claude account | `docs/editions/namibia.md` |
| Rwanda | Research and English: second Claude account | `docs/editions/rwanda.md` |
| Mauritius | Research and English: second Claude account | `docs/editions/mauritius.md` |

Per country, besides the guides: `country.json`, `registry.json`, official-sources and entry-table rows,
ministry pages in `site/readers.json`, country photo and licence, `make_og.py`, calendar rows, 12Go places.
