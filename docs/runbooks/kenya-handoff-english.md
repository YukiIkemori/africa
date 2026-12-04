# Kenya English edition: writer's handoff

Writer: Claude, 2026-12-01 to 2026-12-02, branch `claude/kenya-english` (draft PR). Plan: `docs/kenya-plan.md`;
brief: `docs/kenya-writing-brief.md`; research: `YukiIkemori/others`, `research/africa/kenya/`. Every guide is
`review.status: "drafted"` with no `factCheckedOn`. The country stays `hidden`. No translation was made
(Yuki, 2026-12-01: English only, up to the check).

## Process

1. Eight writers, each owning two to four guides end to end. They re-opened official pages with `tools/readpage.py`,
   used at least 4 photos per guide and viewed every photo at 800 px.
2. Blind scoring by editors who had neither written the guide nor seen an earlier score
   (`africavela-review-english/briefs/editor.md`, AsiaVela beppu and nusa-penida as the 9-point references,
   pass mark 8.5). Each round used a fresh scorer.
3. Fix rounds to each scorer's list, against shared edition decisions for fares, times, distances and wording.
   The decisions file is `docs/runbooks/kenya-english-review/decisions.md`, and the scorer brief and fixer prompt
   are kept beside it.
4. Repeated until every guide scored 8.5 or more. The fixes after a pass were light polish that left the totals
   unchanged.
5. A final consistency sweep across all 22 guides covered:
   - Safarilink times and fares, JKIA car fares, Karen and Wilson distances, Kicheche closure dates, Lang'ata
     spelling, the Masai Mara Travel licence and the Crescent Island crossing.
   - The London–Nairobi fare, settled as "from about GBP 535, about USD 710" (KAYAK), in every guide.

## Per guide

Scores are by round (r1 = first blind score). The last column lists what is still open for the acceptor.

| Guide | Scores | Passed | Main fixes | Open items |
|---|---|---:|---|---|
| first-trip-kenya | 7.3, 8.3, 8.5 | 8.5 | Mara fee by half-year in the answer; 7- and 10-day totals from the itinerary guides; section 6 rewritten as reader copy | Jambojet/KQ fares unreadable |
| entry-kenya | 8.2, 8.4, 8.6 | 8.6 | Re-entry on a single-entry eTA (High Commission London) | eTA stay length and Kenyan insurance premium unpublished; immigration.go.ke and ecitizen 403 |
| transport-kenya | 7.6, 8.2, 8.2, 8.4, 8.6 | 8.6 | Safarilink times from its 2026 PDF; JKIA–Wilson car about USD 25; Nanyuki road as laikipia | Jambojet, KQ, KAA, Kenya Ferries unreadable; krc.co.ke 406 to the link checker |
| best-time-kenya | 7.8, 7.4, 8.3, 8.3, 8.4, 8.6 | 8.6 | One value answer; whales July–October; Kicheche closure | No KMD season definition page; Magical Kenya 403 |
| where-to-stay-kenya | 7.6, 7.6, 8.4, 8.6 | 8.6 | Karen distances; Kicheche band; Aero Club as bed and breakfast | Lint warning: Mara conservancies have 3 named camps but not one per budget band; most 2027 rate sheets unpublished |
| festivals-and-events-kenya | 7.2, 7.3, 8.2, 8.1, 8.6 | 8.6 | No estimated dates (Maulidi 2027 "not announced"); Lang'ata | Public Holidays Act and 2027 gazette unreadable; WRC 403 |
| food-kenya | 7.5, 7.7, 8.4, 8.7 | 8.7 | Named places and prices from menus | Most menus undated |
| money-kenya | 7.9, 8.3, 8.4, 8.4, 8.6 | 8.6 | Every park payment method; Mara 10:00 rule; Samburu row; transfer operator named | Whether the JKIA Safaricom counter opens M-Pesa; no readable JKIA ATM location |
| health-and-safety-kenya | 8.2, 8.3, 8.3, 8.6 | 8.6 | Samburu/Isiolo advisory wording; Lamu row | US advisory 403; Samburu reserves' county not on an official page |
| solo-female-travel-kenya | 7.5, 7.6, 8.3, 8.2, 8.4, 8.6 | 8.6 | Solo route priced for one; car fares about USD 35 | JKIA–Karen is 32 km here (transfer site, to central Karen) and 29 km in nairobi/where-to-stay (from Karen shopping centre) |
| kenya-trip-cost | 6.8, 8.2, 8.6 | 8.6 | Totals = rows; for two USD 5,990 / 7,110 / 10,780; licence clause; Muthu Lake Naivasha Country Club | No 2027 rates for most hotels (2026 labelled) |
| safari-kenya | 7.8, 7.8, 8.4, 8.3, 8.6, 8.6 | 8.6 | One all-in model; Masai Mara Travel licence TRA1/47/C01/56969 | Porini PDFs 403; Samburu fee from an operator guide |
| nairobi | 7.6, 8.2, 8.6 | 8.6 | JKIA car from USD 20; Wilson–JKIA about 17 km; Karen distances | NNP gate hours rest on an operator page (kws.go.ke TLS) |
| maasai-mara | 7.4, 8.2, 8.4, 8.3, 8.6 | 8.6 | Crossing wording; 2026 fares labelled; Mara North size re-read | Mara Triangle fee table is an image; Narok 2026/27 notice not found |
| amboseli | 7.3, 7.4, 8.2, 8.6 | 8.6 | One season basis; train package for two; KWSpay source | kws.go.ke TLS; Tortilis and Ol Tukai unreachable |
| laikipia-and-ol-pejeta | 7.4, 7.5, 8.6 | 8.6 | AirKenya times; Kicheche 2027 dates | AirKenya fare unpublished; conservancy day fees sold through camps only |
| samburu | 7.2, 7.3, 8.2, 8.4, 8.6 | 8.6 | Gate exit vs drives; flight times per transport | No county fee table (operator guide USD 85/50); Isiolo table unreadable |
| lake-naivasha-and-hells-gate | 6.8, 7.4, 8.3, 8.4, 8.6 | 8.6 | Crescent by boat only (USD 100 a boat; entry USD 33/16); about 1,890 m; 87 km | Hell's Gate hours unofficial so not given; Elsamere unreachable |
| diani-beach | 6.7, 7.6, 8.3, 8.0, 8.6 | 8.6 | Ukunda–Wilson times; no "driest" December claim; whales July–October | Ferry fares unreadable; Dongo Kundu opening from the press |
| watamu | 7.3, 7.3, 7.8, 8.4, 8.6 | 8.6 | Day 2 route via Gede; festive rate "more than twice" half board | Hemingways 2027 link truncated; UNESCO 403 |
| kenya-7-days | 7.3, 8.2, 8.7 | 8.7 | Re-priced for 2 Jan–1 Mar 2027; USD 6,440 for two, 7,860 with flights | Package times differ from the 2026 timetable (AirKenya used) |
| kenya-10-days | 7.5, 8.4, 8.6 | 8.6 | Season by weather; day-1 pick-up; USD 7,230 for two, 8,650 with flights | Saruni and Hemingways 2027 sheets unpublished |

## Edition-wide decisions and gaps

- **Lineup change:** `lamu` failed the safety gate. Germany advises against non-essential travel to Lamu and Manda
  islands, so `watamu` replaces it (`docs/kenya-plan.md`), and no guide routes a reader to Lamu or Manda.
- **Safari operator:** package prices come from one operator's own pages, Masai Mara Travel. Its owner, Shoor
  Africa Ltd, is on the TRA licensed list as TRA1/47/C01/56969.
- **Reserve fees:**
  - The Mara fee is USD 100 January–June and USD 200 July–December (Narok PDF headed 2025/26).
  - KWS fees come from the Parliament library copy of Legal Notice 160 of 2025, because kws.go.ke fails TLS.
- **Settled lines** (full list in `decisions.md`):
  - London fare: from about GBP 535 ≈ USD 710.
  - Ukunda–Wilson flights: out 09:45 and 14:00, back 11:10 and 15:30.
  - JKIA–Wilson: about 17 km.
  - Naivasha: about 1,890 m and 87 km.
  - Aero Club: USD 185 a night for two, bed and breakfast.
- **Blocked and never bypassed:**
  - kws.go.ke (TLS); travel.state.gov (403); magicalkenya.com (403/Cloudflare).
  - jambojet.com, kenya-airways.com and kaa.go.ke.
  - flysafarilink.com (Incapsula; its 2026 timetable-and-fares PDF was used instead).
  - Expedia (429); porinicamps.com; whc.unesco.org.
- **Unpublished:**
  - The insurance premium and the eTA stay length.
  - A Samburu county fee table, and the KWS child age band (unreadable).
  - 2027 rate sheets for most hotels: 2026 rates are labelled as such.
- **Route maps and area maps:**
  - The `routemaps/` specs for the 7- and 10-day guides are committed.
  - `routes.json` and areamaps are not, because `validate.py` rejects them for unpublished guides. Build them when
    the guides are marked reviewed.
- **Publish-stage items not done here:**
  - `site/image-licenses.json` and `site/photo-copy.json` hero rows, and og images.
  - The Kenya row of `site/entry-table.json` (15 languages).

## Checks at handover

- `article_check.py`: all 22 report only "published without review.factCheckedOn" (expected for drafts).
- `edition_lint.py kenya`: 0 errors, 1 warning (the where-to-stay Mara conservancies budget bands, above).
- `edition_lint.py kenya --urls`: 7 answers of 406, from ewasolions.org and six krc.co.ke pages. These are bot
  protection, not dead pages.
- Build and validate with `--origin https://africavela.com` pass (drafts are not built).
- Unit tests: 344 passed.
