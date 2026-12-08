# Rwanda edition log

## Stage

**translation-reviewed (2026-12-06).** All 19 guides reviewed in all 14 languages (`translation_check.py --mark reviewed`;
not `published`). Rwanda stays `hidden`. Details in "Stage: translation-reviewed" below.

Before that: **translated（2026-12-05）**。英語の全19ガイドと `country.json` を14言語に翻訳済み。ブランチ `codex/rwanda-translation`、翻訳最終コミット `6c6ae8d`、[ドラフト PR #26](https://github.com/YukiIkemori/africa/pull/26)。英語の起点は PR #24 のマージ `0456a56a26d1e07712017098bc46bc2e559fdc8a`。ルワンダは `hidden`、`liveLanguages` は `en`。

### 英語版の履歴

**english-reviewed (2026-12-04).** Merged to `main` in PR #22, merge commit `a88ad667677324a130e99707f2bf2c1526f6741f`. PR #24 later superseded #22 as the translation base. The country stays `hidden`. Precheck record below ("English precheck").
Before that: **english-drafted, finish gate passed (2026-12-03).** The English writing stage is complete; next is the
acceptance (`africavela-precheck-english`, then `africavela-review-english`) by an agent that did not write it.
Translation is out of scope until Yuki asks (Yuki, 2026-12-01 22:10Z: English only, through the check). The
country stays `hidden`; `site/country-policy.json` was not touched.

- Branch: `claude/lucid-fermat-kh523i` (all of `claude/rwanda-english` plus `main`; this session could not push to
  `claude/rwanda-english`). Draft PR: YukiIkemori/africa#22 (replaces #11, whose branch this session could not push to). Keep it a draft.
- Head commit: content and scores final at `12c4c54`; later commits only touch these handover docs (`git log -1 origin/claude/lucid-fermat-kh523i`).
- Guides: 19 in `content/rwanda/en/`. Every guide has `review.status: drafted` and no `factCheckedOn`,
  `photosApprovedOn` or `offersCheckedOn`.
- Photos: 4-6 per guide, 84 entries in `content/rwanda/photos.json`, none reused, every one used.
- Writer's handoff with per-guide scores by round, fixes and open items: `docs/runbooks/rwanda-handoff-english.md`.
  Score log: `docs/runbooks/rwanda-english/scores.md`.

## Final blind scores (fresh scorer each round; target 8.5; all 19 passed)

| Guide | Final | Guide | Final |
|---|---:|---|---:|
| akagera | 8.6 | musanze | 8.5 |
| best-time-rwanda | 8.7 | nyungwe | 8.6 |
| entry-rwanda | 8.8 | rwanda-5-days | 8.8 |
| festivals-and-events-rwanda | 8.6 | rwanda-9-days | 8.6 |
| first-trip-rwanda | 8.6 | rwanda-trip-cost | 8.8 |
| food-rwanda | 8.6 | solo-female-travel-rwanda | 8.6 |
| gorilla-trekking-rwanda | 8.8 | transport-rwanda | 8.6 |
| health-and-safety-rwanda | 8.7 | volcanoes-national-park | 8.7 |
| kigali | 8.8 | where-to-stay-rwanda | 8.6 |
| money-rwanda | 8.7 | | |

Each guide changed after it passed got one more blind score; the table gives that last score.

## Lineup changes

- `lake-kivu` was replaced by `musanze` (UK, Canada and Germany advisories for the DRC border). No other change.

## Edition rules decided during the writing (full list in `docs/runbooks/rwanda-english/shared-facts.md`)

- **Meals outside Kigali (Yuki's rule "Price each item locally").** No Musanze, Nyungwe or Huye restaurant publishes a dated menu. Meals there are left out of the totals, with one plain sentence saying why. Full-board lodge meals stay in the totals, and Kigali meals use Kigali menus (SipStack, Afrika Bite).
- **Distances.** Kigali–Musanze is about 90 km from Nyabugogo. Musanze–Kinigi is 13 km. Kigali centre–Kinigi is 105 km. KGL to the park HQ is 117 km. Akagera–Kinigi is 216 km.
- **Red Rocks** is about 9 km by road *south* of Musanze bus park (OSM way 261808347).
- **Driver-guide.** About USD 350 a day plus about USD 40 a day for the driver's room and meals.
- **Low-season permit.** USD 1,050 from November to May. It needs two paid nights in Akagera and/or Nyungwe (or one in each, consecutive) and one paid activity there. The application is online through RDB.
- **Reschedule fee.** 20%: USD 300 on the full permit, USD 210 on the low-season permit.
- **Hotel Muhabura.** No dated rate; the guides say to ask the hotel for a quote; it is kept out of hotel boxes.
- **Advisories.** Use the strictest of the UK, Canada, Germany and France. The US page returns 403 and is not cited. No route goes to Lake Kivu, Rusizi or Kamembe.
- **Plans (round 7, 2-3 Dec).** No pre-dawn chimpanzee trek in any plan (the 05:30 start means the Nyungwe forest road before sunrise; the daytime colobus walk and canopy walkway at USD 40 are used instead). No arrival after dark (arrive by 17:00). Every activity in the totals (Akagera boats USD 35/45, night drive USD 40).
- **Caves.** About 4 km west of Musanze, about 11 km and a quarter hour from the park office at Kinigi; visits report at 07:00 at the park headquarters (RDB).
- **Totals.** Trip-cost per person, low season: USD 4,650 / 5,490 / 6,520; nine days mid-range for two: 10,640 (low), 10,960 (15 Dec-Feb), 11,620 (October), 11,960 (June-Sep); five days USD 6,900 for two.

## Open items

- **No dated price found:**
  - a budget lodge in Kinigi;
  - any Musanze, Nyungwe or Huye menu;
  - the Ritco timetable;
  - Buhanga Eco-Park's distance;
  - Heaven's cooking class;
  - Huye Mountain Coffee's tour;
  - Red Rocks.
- **Unsourced or unpublished (added 3 Dec):** a dated mid-range Musanze hotel rate; One&Only Gorilla's Nest rate; Bisate and Magashi conservation levies; the Nyungwe colobus walk start time; Kitabi lodges' park agreement; an evacuation provider with a published price; Kwita Izina access for independent visitors; Hobe and Rwanda Film Festival dates (undated Visit Rwanda page); Kigali ride-hailing.
- **Unsourced or unpublished:**
  - which side of the road Rwanda drives on;
  - how a visitor registers for MTN MoMo;
  - an ATM or bureau in KGL arrivals;
  - 2027 Tour du Rwanda stage towns (not yet published).
- **Uwinka café cash policy** is inferred from the park's cashless price sheet.
- **RDB pages:** the Fossey tomb page contradicts itself on what remains (the guides follow "All that remains today is the graveyard"); RDB's "90-minute drive" is read as Kigali (Nyabugogo) to Musanze, not to Kinigi.
- **Yellow-fever transit** (entry) rests on the 2023 WHO country list, which has no transit clause for Rwanda; CDC's page is 403.
- **Eid 2027** dates in festivals (9 March, 16 May) differ by a day from festivals-and-events-kenya; both are moon-dependent.
- **Musanze Agri Market hours** in food rest on a tour blog; musanze dropped them.
- **Region map:** spec fixed in `docs/research/area-maps/regions-rwanda.json`; build when the guides are reviewed (validate rejects maps for unpublished guides).
- **Akagera Karenge guide fee:** RWF 20,000 and RWF 30,000 conflict between park pages.
- **Huye Mountain Coffee** `/rates/` page showed injected text; it was ignored and not cited.
- **Not added:** FESPAD and the Basketball Africa League, because no organiser page with 2027 dates was readable.
- **Site config, not the guides:** `site/stay-boxes.json` has no Rwanda `events` rows and `calendar.json` has no Rwanda rows. Decide at publish whether the festivals guide gets a festival-dates Stay22 box (Ubumuntu 12–18 July 2027, Peace Marathon 12–13 June 2027, Tour du Rwanda 19–28 February 2027).

## Blocked or unreadable domains (lint `--urls`, 3 Dec 2026; no 404; usually bot protection, not dead pages)

- **Read with `tools/readpage.py` or the PDFs, but refused or failed in lint:**
  - visitakagera.org and visitnyungwe.org (403);
  - visitrwanda.com (000/500 on some pages);
  - kwitaizina.rw (000);
  - rdb.rw news (000);
  - millecollines.rw (406);
  - kariburwanda.com (406);
  - huyemountaincoffee.com (000);
  - theculturetrip.com (000);
  - wisc.pb.unizin.org (403).
- **Nominatim:** one Nominatim lookup URL in nyungwe returns 403. Replace it with an OSM object link at review.
- **Not used:** eac.int (403) and CDC Yellow Book (403).
- **Not cited:** travel.state.gov (403) and Trip.com (robots refuse).

## Claims resting on pages that could not be opened as text

- The Nyungwe and Akagera price PDFs did not parse with readpage in some runs. Their figures were read from the PDFs by the writers and cross-checked by scorers where the text parsed.
- The Umuganura date rests on Presidential Order 062/01 (Official Gazette p. 28), a scan read from a rendered image.
- The RURA fuel-cap communiqué is an image PDF and was read the same way.
- One&Only Gorilla's Nest returned no readable text; it is named without a price.
- Some sources re-read on 3 Dec before midnight UTC still carry `checkedOn` 2026-12-02; sources read later carry 2026-12-03.

## English precheck (2026-12-03)

Prechecker: Claude, acceptance session (did not write, fix or score the drafts), with one fresh worker per guide.
Branch `claude/lucid-fermat-kh523i` (draft PR #22); `main` was already contained. Head after the precheck: see
`git log` (commit "Rwanda precheck: ledger evidence for the trip-cost extras sentence").

- **Claims ledger** `docs/precheck/rwanda/english-claims.json`: 1,618 claims, `claims.py check` 0 problems.
  ok 1,404, general 180, unverifiable 34 (none above 5.3% of a guide); resolved 161 (fixed and softened sentences).
  Every ok has a page quote; sentences resting on two pages name the second in `note` ("also: URL — 'quote'");
  derived totals list their inputs and arithmetic.
- **Fixes by kind** (about 600 strings in 19 guides, two claims rounds plus two cross-guide sweeps):
  - *Wrong fact:* Ebola rule now Rwanda Biomedical Centre's (30 days, transit included); visa ("everyone else pays
    USD 50" wrong: free 30-day visas for AU, Commonwealth and Francophonie citizens, free 90-day visas for some others);
    Akagera boat times and sunset trip; memorial visit "at least an hour and a half", closures, under-12 rule; Kwita
    Izina 2026 = 18 babies (not 22; "438 named" dropped); MoMo fees are published (MTN tariff page); La Palme USD 120
    is the executive suite; King Faisal Hospital address; Mille Collines "premier" (not "first") grand hotel; Nyungwe
    has no day rate; activity cancellation terms; Akagera Karenge fee (both park figures stated).
  - *Booking-critical / plan:* rwanda-9-days day 3 was not feasible in daylight (Akagera crossing "at least 5-6 hours",
    exit by 18:00): now turns at Mihindi, back by 17:00 (also akagera); booking order (Akagera lodge + activity, then the
    low-season application with the receipt); "what to book, in order" added to 9-days; full low-season condition
    everywhere, "in either order" removed; Musanze budget now includes the USD 40 driver allowance (USD 4,620 for two,
    3,630 Nov-May); akagera totals rounded with a 10% line (USD 2,960 / 3,090).
  - *Condition / label:* driver USD 40 = "allowance and accommodation" (Rwanda Car Rental); USD 350 / 60 labelled
    Visit Rwanda's 2024 package prices; taxi fares RURA's 2019 tariff; airport taxis "listed" not "licensed" by RAC;
    WMO tables labelled 1961-1990 averages; reseller rates named.
  - *Consistency:* Kinigi-Munazi day (7 h 30-8 h 30 driving, about 10 h 30 door to door, arrive about 16:30); Musanze
    about 1,850 m; twelve gorilla families; Uwinka Guesthouse "USD 115 a night for double occupancy"; road numbers (NR6,
    NR18...) removed from reader copy; first-trip gets a "Before you fly" section; best-time gets the season totals.
  - *Voice:* research narrative, unsupported comparatives ("most visitors", "usual", "first", "far less"), "ask for a
    quote" and "before sunrise" phrasing removed; chimpanzee 05:30 start now cites Germany's day-only driving advice.
  - *Sources:* Wikivoyage, a tour blog and an unreadable Culture Trip page removed; the 403 Nominatim URL replaced with
    OSM node links.
- **Totals re-added** (trip-cost all 12 cells, 9-days four seasons, 5-days USD 6,900, where-to-stay 13 two-night
  totals): all correct. Open: 9-days' combined "Kigali meals, visas, SIM data and tips" line carries the ruled USD 50
  for Kigali meals while its named meals come to about USD 26; the four 9-days totals are marked unverifiable.
- **Self-measured samples** (`docs/precheck/rwanda/precheck-samples.md`): seed 31203 **9 of 40 missed** (patterns:
  second page not named, derived totals, wording drift) -> second claims round across all 19 guides; seed 41203
  **3 of 40 missed** (limit 1): permit USD 1,050 derivation not named, Ubumuntu USD 20 option, a Musanze FAQ add-on;
  each fixed across the edition. No third sample (two rounds is the limit); the review draws its own.
- **Photos** (review step, done early): 84 opened, 22 flagged, 16 replaced, 1 recaptioned, heroes and order fixed;
  57 licences spot-checked, all match.
- **Hard-to-translate sentences rewritten** (check in every language at translation): the low-season permit condition
  (split, condition kept in full) in gorilla, money, best-time, health, festivals, where-to-stay; the reschedule
  sentence (20% on every change; RDB approval inside seven days); Ebola entry sentence; "which the daylight advice
  rules out" (nyungwe, transport); Kigali answer box "there"; the Isange paragraph (solo); the 5-days Umuganda "it"
  sentence; the trip-cost "costs less between November and May, because..." sentence.
- **Open for the reviewer / Yuki:** Musanze altitude (RDB 1,700 m vs Visit Rwanda 1,850 m; guides use 1,850);
  gorilla families (Visit Rwanda 12 vs RDB 10; guides use 12); Karenge guide fee (RWF 20,000 vs 30,000);
  Ruhondo Beach Resort boat hire (operator page only); Eid 2027 (expected dates only); Hobe and Rwanda Film Festival
  (undated Visit Rwanda page); Nyandungu hours (2022 RDB notice); yellow-fever transit (no Rwandan page);
  MoMo registration and an airport ATM (no page); no Kinigi budget lodge or dated Musanze mid-range rate; Bisate and
  Magashi levies; One&Only rate; timings that rest on sunrise or dusk (no official page) are unverifiable.

## English review (2026-12-03/04) — english-reviewed

Acceptor: Claude (same acceptance session as the precheck; every audit, score and closure check used fresh workers).
Audit record: [docs/precheck/rwanda/audit.md](../precheck/rwanda/audit.md).

- **Audit:** 40-claim recheck (seed 51203) 35/40; 30 `general` 29/30; 10 shared facts identical; blind scores (seed
  6613) entry 7.5, first-trip 8.0, food 7.0, health-and-safety 8.0, nyungwe 7.0. No scorer found a wrong fact.
- **Fixes after the audit:** edit passes to the five contracts; deep check of the booking-critical guides (gorilla,
  Volcanoes, Musanze; transport, rwanda-9-days, trip-cost; rwanda-5-days, Akagera); audit-pattern pass on the other
  eleven; alignment. Main changes:
  - caves and Fossey report at 07:00 at the park headquarters at Kinigi (RDB's cave page: "Park Headquarters in Musanze");
  - the low-season permit is bought through RDB's discount service with the lodge receipt (no separate "apply" step),
    one per person per three days / two nights; every reschedule costs 20%, within 7 days only with RDB's approval;
  - **rwanda-9-days totals corrected** (Kigali meals were USD 50 against named meals of RWF 38,000 = USD 26):
    low 10,600 / 5,300 (was 10,640 / 5,320), October 11,600 / 5,800, 15 Dec–Feb 10,940 / 5,470, June–Sep
    11,920 / 5,960, with flights 11,900–12,600; first-trip follows; day 4 is about six and a half hours;
  - nyungwe all-in USD 2,370 / 2,550 for two, no errands west of Uwinka; entry, food and health voice passes;
  - one photo near Rubengera (Lake Kivu side) replaced by Huye cathedral.
- **Closure by checklist:** first-trip, health-and-safety and nyungwe passed; entry (duplicate paragraphs) and food
  (gap sentence for the Kigali dishes) were closed by the acceptor afterwards. Open, stated as plain gaps or logged:
  Rusumo not named (no page names it as the Tanzania crossing), akabanga, Primus and milk-bar prices, zipline start,
  Mayebe distance, chimp health rules, driving side and Kigali ride-hailing (no official page), SIM purchase steps,
  operator-licence check, evacuation price, MoMo registration, Musanze mid-range and Kinigi budget rates, Bisate and
  Magashi levies, Uwinka café payment, Kwita Izina access, Hobe and Film Festival dates, Uganda/DRC alternatives.
- **Region map** built from `docs/research/area-maps/regions-rwanda.json` (first-trip, best-time, where-to-stay;
  preview checked: Lake Kivu side in no area). Area names need the 14 languages at translation.
- **Checks:** `claims.py check` 0 problems (1,614 claims: ok 1,396, general 187, unverifiable 31); article_check
  only the factCheckedOn error; edition_lint 0 errors; unit tests OK; build 150 pages, 0 indexable; validate fails
  only on the three region maps ("no published guide") until the guides are marked reviewed.
- **Marked reviewed (Yuki approved, 2026-12-04):** all 19 guides `review.status: "published"`, `factCheckedOn`,
  `photosApprovedOn`, `offersCheckedOn` 2026-12-04, registry `published`. The country stays `hidden` (noindex, not in
  the sitemaps); `site/country-policy.json` untouched. `site/official-sources.json` gained the Rwanda advisory links
  (UK, Germany, France) the build needed. Build 169 pages, 0 indexable; validate OK (63 published articles); CI green.
- **Merged:** PR #22, merge commit `a88ad667677324a130e99707f2bf2c1526f6741f`. The Codex review of #22 finished after the merge
  with one finding (P2): health-and-safety's answer box said only the Lake Kivu strip is singled out, leaving out
  Canada's caution for the Volcanoes National Park border section. Fixed in PR #24; **translation starts from #24's
  merge commit** on `main`.

## 翻訳作業ログ（2026-12-05）

- 英語原稿の起点は PR #24 のマージ `0456a56a26d1e07712017098bc46bc2e559fdc8a`。
- 作業ブランチは `codex/rwanda-translation`。ドラフト [PR #26](https://github.com/YukiIkemori/africa/pull/26) は同ブランチから `main` 向け。
- **de: translated**。全19ガイドと `country.json`、計3,042安定ID。コミット `9c322b5`。
- **fr: translated**。全19ガイドと `country.json`、計3,042安定ID。コミット `d0f5b9f`。
- **it: translated**。全19ガイドと `country.json`、計3,042安定ID。コミット `1f8ad89`。
- **es: translated**。全19ガイドと `country.json`、計3,042安定ID。コミット `e1dcb7f`。
- **sv: translated**。全19ガイドと `country.json`、計3,042安定ID。コミット `3ee90ea`。
- **nl: translated**。全19ガイドと `country.json`、計3,042安定ID。コミット `fbb5c47`。
- **da: translated**。全19ガイドと `country.json`、計3,042安定ID。コミット `71b79dd`。
- **no: translated**。ノルウェー語ブークモール。全19ガイドと `country.json`、計3,042安定ID。コミット `4079df7`。
- **fi: translated**。全19ガイドと `country.json`、計3,042安定ID。コミット `b000504`。
- **pl: translated**。全19ガイドと `country.json`、計3,042安定ID。コミット `1318fa1`。
- **pt: translated**。欧州ポルトガル語。全19ガイドと `country.json`、計3,042安定ID。コミット `9bf8b00`。
- **cs: translated**。全19ガイドと `country.json`、計3,042安定ID。コミット `ae39804`。
- **hu: translated**。全19ガイドと `country.json`、計3,042安定ID。コミット `bdf8b86`。
- **ro: translated**。全19ガイドと `country.json`、計3,042安定ID。コミット `6c6ae8d`。

| 言語 | ステータス | ERROR | WARNING | short | register 候補 | 他言語候補 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| de | translated | 0 | 11 | 0 | 6 | 2 |
| fr | translated | 0 | 10 | 0 | 0 | 2 |
| it | translated | 0 | 8 | 0 | 0 | 9 |
| es | translated | 0 | 7 | 0 | 22 | 2 |
| sv | translated | 0 | 7 | 0 | 0 | 2 |
| nl | translated | 0 | 8 | 0 | 0 | 11 |
| da | translated | 0 | 7 | 0 | 101 | 2 |
| no | translated | 0 | 7 | 0 | 8 | 2 |
| fi | translated | 0 | 8 | 0 | 0 | 2 |
| pl | translated | 0 | 9 | 0 | 0 | 3 |
| pt | translated | 0 | 15 | 0 | 0 | 1 |
| cs | translated | 0 | 61 | 0 | 0 | 0 |
| hu | translated | 0 | 17 | 0 | 415 | 0 |
| ro | translated | 0 | 16 | 0 | 0 | 1 |

de の WARNING は数詞・時刻の表記差5件、引用・固有名・限定語の検出6件。register は Tour du Rwanda 等の固有名、他言語候補は英語の出典ラベル。数字整形候補2件は OSRM の座標・URL 断片だったため、原表記を保持した。注意箇所の対照検索では渡航勧告の範囲、入場券、相部屋時の1人料金、往復運賃、予約順、期限、空港送迎、夜間・国境・マラリアの条件を確認した。トップ説明は165文字でキガリの1～2泊を保持。

fr の WARNING は時刻表記差4件と、引用・固有名・限定語の検出6件。他言語候補2件は英語の出典ラベル。数字整形候補2件は座標・URL 断片だったため原表記を保持した。トップ説明は169文字でキガリの1～2泊を保持。

it の WARNING は日時・年代表記差2件と、引用・固有名・限定語の検出6件。他言語候補9件は英語の出典ラベル2件と、イタリア語の表・日付表現7件。数字整形候補2件は座標・URL 断片だったため原表記を保持した。トップ説明は162文字でキガリの1～2泊を保持。

es の WARNING は日付表記差1件と、引用・固有名・限定語の検出6件。register 候補は文中の接続法や名詞の判定、他言語候補2件は英語の出典ラベル。it と同一の1件は地名・泊数の並び。数字整形候補2件は座標・URL 断片だったため原表記を保持した。トップ説明は168文字でキガリの1～2泊を保持。

sv の WARNING は引用・固有名・限定語の検出7件。他言語候補2件は英語の出典ラベル。数字整形候補2件は座標・URL 断片だったため原表記を保持した。トップ説明は168文字でキガリの1～2泊を保持。

nl の WARNING は引用・固有名・限定語の検出8件。他言語候補11件は英語の出典ラベル2件とオランダ語の文・表9件。数字整形候補2件は座標・URL 断片だったため原表記を保持した。対照確認時にトップ説明にアカゲラのサバンナを補い、167文字（`5c56468`）。キガリの1～2泊を保持。

da の WARNING は引用・固有名・限定語の検出7件。register 候補101件は前置詞 I とローマ数字 I の検出。他言語候補2件は英語の出典ラベル。sv と同一の1件は地名・泊数の並び。数字整形候補各2件は座標・URL 断片だったため原表記を保持した。トップ説明は162文字でキガリの1～2泊を保持。

no の WARNING は引用・固有名・限定語の検出7件。register 候補8件は三人称所有格 deres の検出。他言語候補2件は英語の出典ラベル。数字整形候補2件は座標・URL 断片だったため原表記を保持した。トップ説明は166文字でキガリの1～2泊を保持。

fi の WARNING は英語の引用タイトル、固有名 One&Only、片道と限定表現の検出8件。他言語候補2件は英語の出典ラベル。数字整形候補2件は座標・URL 断片だったため原表記を保持した。トップ説明は164文字でキガリの1～2泊を保持。

pl の WARNING は年代の書式差1件と、引用・固有名・片道・限定表現の検出8件。他言語候補3件は英語の出典ラベル。数字整形候補2件は座標・URL 断片だったため原表記を保持した。トップ説明は162文字でキガリの1～2泊を保持。

pt の WARNING は時刻・日付の書式差と年またぎ料金の開始年の明示5件、引用・固有名・片道・否定や限定語の検出10件。他言語候補1件は英語の出典ラベル。数字整形候補2件は座標・URL 断片だったため原表記を保持した。トップ説明は170文字でキガリの1～2泊を保持。você の動詞形を用い、指定のブラジル語彙と tu 系代名詞は検出なし。

cs の WARNING は時刻・数字表記差および年またぎ料金の開始年の明示5件、チェコ語の接頭辞 ne- を用いた否定や限定語、引用・固有名の検出56件。禁止・限定の意味を原文と照合し、入国ガイドのケニアの免除条件を明確化した（`bf2cd12`）。数字整形候補3件は座標・URL 断片だったため原表記を保持した。トップ説明は150文字でキガリの1～2泊を保持。

hu の WARNING は時刻の書式差と年またぎ料金の開始年の明示3件、引用・固有名・片道・否定や限定語の検出14件。register 候補415件は USD、majd、固有名、三人称の動詞等の誤検出。呼びかけは Ön の形で、franciaágyas szoba と別々のベッドを訳し分け、kétágyas は検出なし。数字整形候補3件は座標・URL 断片だったため原表記を保持した。トップ説明は150文字でキガリの1～2泊を保持。

ro の WARNING は時刻書式と年またぎ料金の開始年の明示3件、引用・固有名・片道・否定や限定語の検出13件。他言語候補1件は Chez Lando と Remera を含むルーマニア語の出典説明。数字整形候補2件は座標・URL 断片だったため原表記を保持した。トップ説明は165文字でキガリの1～2泊を保持。

ドイツ外務省の引用ページ名「Ruanda: Reise- und Sicherheitshinweise」は原言語に統一した。pt `0930f9e`、cs `db006fb`、hu `fb0dd06` と ro の翻訳コミットに反映。上記の検査件数は修正後の値。

### 14言語の完了時確認

- 266ガイドの `review.status` は `translated`。14件の `country.json` を含む全42,588安定IDが入力済み。トップ説明は各150～170文字で、すべてキガリの1～2泊を保持。
- 渡航勧告の範囲、入場券、相部屋時の1人料金、往復運賃、予約順、到着期限、空港送迎、夜間運転・園内徒歩・コンゴ民主共和国国境側・マラリア、ハンガリー語の客室種別を、検索で抽出した原文279安定IDと照合した。通貨と数値は言語別検査で照合し、座標・URLの表記差は上記のとおり扱った。
- 全14言語の `translation_check.py` は ERROR 0、WARNING 計191、`translation_qa.py` は short 0。残存 WARNING と敬称・他言語候補は上表に記録。言語間で同一と検出された5件は地名・泊数の並びや共通語によるもの。
- 翻訳最終コミットでサイト生成・検証に成功。435ページ、インデックス対象0ページ。ユニットテスト344件を実行し、1件スキップ。翻訳の precheck と review-translation は別セッションに引き継ぐ。

### 英語原文の疑義

英語原文の記述を保持して翻訳した。

- 入国ガイドでは旅券の残存期間を出国後6か月とし、引用先の英国の記載は到着後6か月。黄熱の乗継時の扱いは既存の英語版ログに根拠の不足が記録されている。
- 交通ガイドの空港から虐殺記念館までは本文13 km、出典欄14 km。
- 平和マラソンの EAC 割引対象は本文の「国民」と出典欄の「居住者」で異なる。Kigali Serena Hotel は本文で客室とスイートを合わせ148室、出典欄で客室148室とスイート25室。
- Musanze の洞窟には07:00集合と午後の立ち寄り案が併記され、午後枠の時刻・条件が不明。Volcanoes の出典欄には Dian Fossey の家が見える説明と墓地のみ現存する説明が併記されている。
- 9日間ガイドの費用表で、食事・ビザを指す “The last line” の後に予備費と合計の行がある。
- アカゲラの Karenge で同行ガイドが泊まる場合の宿泊・食事代は、公園の料金表で 20,000 RWF、公園 FAQ で 30,000 RWF。英語ガイドに併記されている両額を保持した。

## Stage: translation-reviewed — 2026-12-06

**Status: all 19 guides reviewed in all 14 languages** (`translation_check.py --mark reviewed`; not `published`).
The country stays `hidden`. Reviewer: Claude (Yuki's instruction in the AfricaVela project, 2026-12-05/06), an agent
that did not translate. Branch `claude/rwanda-translation-review` from Codex's `codex/rwanda-translation` (draft PR #26),
merged with `main`. Procedure: skill `africavela-review-translation` and the project's translation-check prompt.

**Rounds.** (1) Mechanical checks: `translation_check` 0 ERROR, `translation_qa` short 0 (register hits in hu and da are
false positives of the suffix and "I" patterns); pt has no tu forms; country.json descriptions all within 170 characters.
(2) First sample, seed 61205, and fixes (counts not recorded). (3) Cross-language fixes. (4) Full reads of de fr it and a
native read-through of cs hu ro; no fi pl pt got sample fixes (scope not recorded). The session stopped at a usage limit.
(5) Fresh residual sample, seed 48317, every language: 150 long strings plus 30 short ones (headings, captions, labels,
country.json), each by a proofreader who had not fixed that language. (6) The 22 sentences with an error in (5) reread in
all 14 languages. (7) sv and pl, which failed (5), fully reread by fresh workers in eight guide groups each. (8) The patterns
the full reads found (121 English strings) reread in all 14 languages. (9) sv and pl sampled again with seed 27604; nl and
cs, which had the most pattern fixes, sampled again as a check. Row-level results:
`docs/runbooks/rwanda-translation-review/results-2026-12-06.json`.

| Lang | Sample 48317: errors / booking (of 150), short (of 30) | Cross fixes (booking) | Full read (booking) | Pattern fixes (booking) | Sample 27604 | Result |
|---|---|---|---|---|---|---|
| de | 4 / 0, 0 | 5 (4) | – | 6 (2) | – | pass |
| fr | 1 / 0, 0 | 4 (4) | – | 6 (5) | – | pass |
| it | 1 / 0, 0 | 10 (6) | – | 3 (0) | – | pass |
| es | 2 / 0, 0 | 6 (5) | – | 13 (4) | – | pass |
| sv | 5 / **2**, 0 | – | 66 (12) | 29 (4) | 2 / 0, 0 | pass after full read |
| nl | 1 / 0, 0 | 5 (2) | – | 24 (15) | 3 / 1, 0 | pass |
| da | 3 / 0, 0 | 14 (4) | – | 15 (4) | – | pass |
| no | 3 / 1, 0 | 2 (1) | – | 34 (6) | – | pass |
| fi | 4 / 1, 0 | 4 (3) | – | 12 (5) | – | pass |
| pl | 5 / **2**, 0 | – | 126 (23) | 77 (7) | 0 / 0, 0 | pass after full read |
| pt | 4 / 0, 0 | 14 (6) | – | 10 (6) | – | pass |
| cs | 3 / 0, 0 | 10 (3) | – | 22 (14) | 1 / 0, 0 | pass |
| hu | 4 / 1, 1 | 13 (6) | – | 13 (3) | – | pass |
| ro | 2 / 0, 0 | 5 (2) | – | 4 (2) | – | pass |

Acceptance: at most 5 of 150 rows with a real error and at most 1 booking-critical, counted before the fixes.
Sample fixes also went to every string of the same language with the same wrong term (grep). After the last samples, the
entry-rwanda meta description was tightened in hu and ro ("what other passports pay at Kigali airport" had become "what
you pay in Kigali").

**Main mistranslations** (all fixed in every language; full list in the [watchlist](rwanda-translation-watchlist.md)):
RDB's permit transfer service (a date change) read as a transfer to another person; Day 4's "the city" (Kigali) read as
Musanze; a per-night rate read as a two-night total; cancellation tiers read as surcharges; "inside the southern gate"
dropped; "and/or" collapsed to "or" in the low-season permit condition; "all in" as "in total"; "return flight" as the
flight back; "does not recommend" strengthened.

**English issues reported, not changed:** the cancellation tiers ("cancelling costs 25% more than 45 days ahead") are
easy to misread; best-time and rwanda-9-days could say "a 25% fee if you cancel more than 45 days ahead".

**Left as style (not errors):** mixed "USD 90" / "90 USD" order in some languages (the currency check needs adjacent
pairs), "07:00" vs "07.00" time formats (fi, no), English source labels, several names for the German Foreign Office.

**Next:** publication with skill `africavela-publish` when Yuki decides AfricaVela's launch order.

### Merge (2026-12-06)

PR #37 merged into `main` as `89f537a738ab4e814d4277cc35db16a7d75cf949` after one green CI run. Codex's draft PR #26
was closed as superseded (all its commits are in #37). Rwanda stays `hidden`; overlays are `reviewed`, ready for
`africavela-publish`.

## Stage: public — 2026-12-07

Published at Yuki's request (2026-12-07, AfricaVela project): all six countries together, in all 15 languages.
Country `public` in `site/country-policy.json`, every reviewed overlay marked `published`, `liveLanguages` all 15,
site-wide `X-Robots-Tag: noindex` removed from `site/firebase.json` (first launch; `build-report.json` keeps its own).
Front image, licence and 15-language caption in `site/image-licenses.json` and `site/photo-copy.json`; share image
`site/assets/og/<country>.jpg`. Open items above stay as recorded (accepted as residuals for launch). PR and live
checks: see the PR "AfricaVela: publish all six countries".

## SIM/eSIM guide connectivity-rwanda: English, translations and publication (2026-12-08)

Stage: **public** (all 15 languages), with the five other countries' SIM guides in one PR. Model: AsiaVela's
`connectivity-thailand`. The generator now shows the Stay22 "rooms for your first nights" box on connectivity guides
(`FIRST_NIGHTS_RE`), as on entry, money and first-trip guides.

- English: written by one Claude agent from operators' and regulators' pages read on 2026-12-08; independent fact and
  photo check by another (fixes recorded in `review.notes`); one blind editorial score (7/10, 12 findings as the
  contract); one editing pass; closed by checklist (PASS, every critical finding fixed). No re-score.
- Translation: 14 languages by Claude (Sonnet) workers, one per language; full fidelity review of every string by
  separate workers (Rwanda Starter Pack wording, the most common error, fixed everywhere); cross-language check of 17
  misread sentences (Kilimanjaro airport vs mountain, safari operator vs mobile operator, scratch/recharge cards,
  liveness check, recharge vouchers, ordinary residence, pay-as-you-go); acceptance sample seed 61847 (150 rows per
  language over the six SIM guides): all 14 passed (0-4 rows, at most 1 serious); cs, hu, ro read through once more.
- Rate line in the Rwanda sources keeps "1,478.695" in most languages (the checker refuses a grouped 3-digit decimal).
- Open: first-trip-rwanda says "buy a local SIM on arrival"; MTN lists an Airport Connect Shop with no hours, so the new guide names MTN Kimironko as the fallback. Airtel Rwanda is behind a bot wall: MTN prices only.

## Day-trip guides (8 December 2026): day-trips-from-kigali

Stage: **public** (all 15 languages), with the other countries' day-trip guides in one PR. Plan and stay picks:
`docs/day-trips-plan.md`; Stay22 box from `site/stay-picks.json` (after 0), the same named hotels as the stay guides.

- English: one writer per guide; one blind score by a separate worker (its finding list was the contract); fixes by the
  reviewer in at most two rounds, with every price, time and fee rechecked on its official page (`review.notes`);
  closed by checklist, no re-score.
- Translation: 14 languages by Claude (Sonnet), one worker per language; full fidelity review of every string by
  separate workers; cross-language sweep of the misread sentences ("by HH:MM" = at the latest, "off the road",
  "battered hake", "the night of 7 June", "up to/within 24 hours", "a hotel transfer", species names and others);
  150-row sample per language over the eight day-trip guides (seeds: de 5237, fr 5274, it 5311, es 5348, sv 5385,
  nl 5422, da 5459, no 5496, fi 5533, pl 5570, pt 5607, cs 5644, hu 5681, ro 5718): all passed (0-3 rows, at most
  1 serious); cs, hu and ro read through once more.
- Checker quirks: "TZS 2,681.539" stays in English format; "25 December. In 2027" is written as "2027: ...".
- Open: no published lunch prices on the Nyanza/Huye route, so none are given.

## Family guide (2026-12-08)

**Stage: english-drafted** (`family-rwanda`, branch `family-rwanda`, local worktree commit; requested by Yuki on 8 December 2026).

- Written: `content/rwanda/en/family-rwanda.json` ("Rwanda with children", `kind: planning`), registry row `drafted`,
  review.status `drafted`, no `factCheckedOn`. Nine sections: activities by minimum age (table), passports/visas/yellow
  fever/consent letter, malaria-water-altitude, Akagera (child fees and a family-of-four park-side model), Volcanoes with
  children under 15 (parents trek on two days), Nyungwe and the King's Palace at Nyanza, Kigali, family rooms, a one-week
  and a ten-day plan with a drive table. Six FAQs, 32 sources read on 2026-12-08, five new photos (`family-rwanda-1` to `-5`).
- Stay22: `site/stay-picks.json` entry `rwanda/family-rwanda` with bases Kigali · Kiyovu and the city centre, Akagera ·
  inside the park, Kinigi · at the Volcanoes park office, `after: 7` (the rooms section).
- Open items for the precheck: Nyungwe's child rates for the canopy walkway (documents disagree; the guide gives no child
  rate); the Uwinka Guest House rate reading (per unit, as in where-to-stay-rwanda); migration.gov.rw and rdb.rw were
  unreachable (no DGIE page on minors; Nyandungu left out); about 3,000 words with FAQs, a little above the brief's range.

### English precheck (family guide, 2026-12-08)

**Stage: english-prechecked** (`family-rwanda`; branch `family-rwanda`, local commit after the writer's `0314c36`). Checked by
a Claude subagent that did not write the guide. `review.status` stays `drafted`; no `factCheckedOn`.

- Claims ledger (`docs/precheck/rwanda/english-claims.json`): 93 claims, 73 live (ok 66, unverifiable 1, general 6) and 20
  resolved (fixed 10, softened 3, removed 7). Every `ok` quote was re-found in the page text saved under
  `.work/precheck/rwanda/pages/` (PDFs through pdftotext). `claims.py check rwanda` passes.
- Wrong facts fixed: the Sabyinyo hike is 12+ on the RDB portal (the guide said every volcano hike starts at 15; answer,
  table and FAQ); the night drive is not "for overnight guests only" (the price list says it picks you up at your lodge); the
  Musanze cave is 2 km in volcanic rock (Visit Rwanda), not a "lava tube"; Nyanza (94 km of 213) is not the halfway point;
  Kandt was "first colonial governor" (Visit Rwanda); hepatitis A is for every unvaccinated traveller (THP).
- Conditions: the Akagera family model now says it uses standard-tent rates (the family tent has no separate rate); totals
  re-added: USD 2,084 low and 2,208 high, written as about 2,080 and 2,210, correct. Table now lists Karisimbi, Muhabura
  and Gahinga (15) and says foreign children pay the adult fee from the minimum age (the RDB portal has no foreign child fee).
- Softened: the consent letter rests on Canada's recommendation only, and the unsourced advice to carry birth certificates
  is cut (migration.gov.rw reset the connection on curl and returned 503 on WebFetch on 8 December); the yellow-fever
  transit line now sends a Nairobi or Addis Ababa connection to the travel clinic, because no official page gives a transit
  rule; "most families travel with a driver-guide" became the dated USD 350 package price.
- Kept after checking: the travel clinic "six to eight weeks" ahead (UK: at least 8 weeks; Canada: preferably 6), as in
  health-and-safety-rwanda. Dian Fossey's grave and Bisoke (15, USD 75) were re-read on the RDB portal.
- Sources added: RDB portal pages for Sabyinyo, Bisoke, Fossey's tomb, Karisimbi, Muhabura and Gahinga; Visit Rwanda caving,
  hiking, Musanze and weather; UK health; Rwanda Biomedical Centre (Ebola); Rwanda High Commission UK (visa fees); German
  Foreign Office (malaria all year, towns included); visitnyungwe.org Uwinka page; OSRM legs (lodge to park office, Kinigi to
  Musangabo, airport to centre, the edition's Ruzizi-Kinigi 216 km leg); OSM Musangabo node.
- Length: about 2,860 words with the two tables and four FAQs (from about 3,070): the repeated age list, a repeated permit
  rule, the drive distances repeated above the drive table and two FAQs that repeated the answer box were cut.
- Stay22: `rwanda/family-rwanda` bases match `where-to-stay-rwanda` exactly; `after: 7` is the rooms section; the body's
  Serena, Ruzizi and Mountain Gorilla View Lodge are hotels of those bases, and their facts match the stay guide.
- Hard to translate (check in every language): "Children follow the same visa rules as adults: ..."; "With a connection in
  Nairobi or Addis Ababa, take the question to the travel clinic, which also decides whether the vaccine suits each child";
  the table's "adult fee from 12" and "not allowed under 15" cells; "USD 1,050 from November to May after two paid nights
  and a paid activity in Akagera or Nyungwe, which give each person one discounted permit".
- Open for the reviewer: Uwinka Guest House sheet headed "per person per night" but priced by occupancy (read per cottage,
  as the rest of the edition); Nyungwe child activity rates disagree between the pricing notes ("only park entry fee rates
  apply") and the FAQ ("activity fees rate for children"), so the guide says the canopy walkway has no child rate listed;
  "about 6 hours 30 minutes with lunch" (Ruzizi-Kinigi) and "plan about 3 hours" (airport-Kinigi) in the drive table are
  edition planning figures (OSRM driving times 4 h 14 min and 1 h 44 min); no Rwandan page on minors' entry documents.

### Review fix round (family guide, 2026-12-08)

The reviewer's editor (a Claude subagent that neither wrote nor prechecked the guide) fixed `family-rwanda` to the blind
scorer's 14 findings (7/10): 6 of 6 booking-critical fixed, 8 of 8 other fixed, two in part. New: a whole-week family
budget (two adults, children 8 and 10: about USD 10,850 from 1 November to 14 December and March to May, USD 11,980 from
June to September; arithmetic in `review.notes`), the low-season discount's buying order, Kinigi's two-cottage answer,
day three's game drive, the driver's USD 40 allowance, one plan for the memorial, the nature walk (USD 55, from 5),
hospitals and 112/912, the plastic-bag ban, Umuganda, the day-four timing and the canopy-walkway gap. Open: the Ellen
DeGeneres Campus (gorillafund.org 403) and a school-holiday line (no source). About 2,710 words without tables. Claims
re-verified (57 new verdicts; `claims.py check rwanda` passes). Not marked reviewed: a separate checker closes the list.

### English review closed (family guide, 2026-12-08)

A Claude subagent that did not write, precheck or fix `family-rwanda` checked the 14-item contract against the current
guide. Stage: `english-reviewed` (`review.status` and the registry row `reviewed`; not built until all 15 languages are
reviewed).

| # | Finding | Result |
| --- | --- | --- |
| 1 | Whole-week family budget (booking-critical) | fixed (USD 10,850 / 11,980; arithmetic re-added, correct) |
| 2 | Low-season discount conditions and buying order (booking-critical) | fixed |
| 3 | Yellow-fever transit rule (booking-critical) | fixed |
| 4 | Family of four at Kinigi; Ruzizi under-5 and family tent (booking-critical) | fixed; Ruzizi under-6 closed with note (sheet lists none, guide says ask) |
| 5 | Day three's game drive provider and price (booking-critical) | fixed |
| 6 | Driver-guide cost plus allowance (booking-critical) | fixed |
| 7 | Memorial plan with younger children | fixed |
| 8 | Under-12 options at Kinigi | fixed (Fossey campus was optional; gorillafund.org 403) |
| 9 | Hospitals, emergency numbers, evacuation cover | fixed |
| 10 | Plastic-bag ban | fixed |
| 11 | Umuganda for drives | fixed |
| 12 | Day-four timing | fixed |
| 13 | Canopy walkway gap sentence | fixed |
| 14 | Rains and school holidays | open in part: rains added; school-holiday line not added (no source) |

Booking-critical 6 of 6 closed; other 7 of 8 fixed (88%). Pass.

Spot-check: 11 claims the fix round added or changed, re-read on 8 December (RDB low-season discount and nature walk,
African Spice Safaris Kigali Serena and Mountain Gorilla View Lodge, Rwanda Car Rental, Visit Rwanda packages PDF and money
page, kfh.rw, UK FCDO safety, Canada, Akagera FAQ PDF): 0 misses. The Ruzizi rate sheet could not be re-read (SSL name
mismatch on curl, 503 on WebFetch). Photos: 5 opened, all location-correct. Stay22 entry `rwanda/family-rwanda` present.

## Family guide: translated, reviewed and published (2026-12-08)

`family-rwanda` is public in all 15 languages (stage **public**). Translation: 14 Sonnet agents (two per language,
three countries each), `translation_batch.py` by stable IDs, stamped "Claude". Check: a separate agent per language
read every string against the English, then a seeded 150-string sample (seed 20261208; 0 serious errors left in every
language), then a cross-language pass over about 50 English sentences that were mistranslated in at least one
language (canopy walkway, conservancy and reserve fee, airport transfer without a direction, "N and over" age bands,
"before taxes/flights" as excluding, per person sharing, midday vs dinner, the return-flight ticket). Overlays marked
reviewed, then published with `translation_check.py --mark`; the English and the registry row are `published`;
`first-trip-rwanda` lists the family guide in `related`. Reports: `.work/check/<lang>/report.md` (not committed).
