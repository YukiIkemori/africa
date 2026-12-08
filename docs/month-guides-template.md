# Monthly "Where to go in Africa in <Month>" guides: template

Shared by the January-June and July-December writers (2026-12-08) so the twelve pages read as one set. The model is
AsiaVela's `asiavela/content/asia/en/where-to-go-in-asia-<month>.json` in `YukiIkemori/mononippon`: read January
there before writing. Rules: `docs/english-edition-rules.md` (section 16 for this folder) and CLAUDE.md.

## Files

- `content/africa/en/where-to-go-in-africa-<month>.json` (English), `content/africa/<lang>/<same>.json` (overlays).
- `content/africa/registry.json` already lists all twelve (`status` "planned"; set "published" with the page).
- Photos: `python3 tools/photos.py search|approve africa where-to-go-in-africa-<month> ...`; ids are
  `where-to-go-in-africa-<month>-N` in `content/africa/photos.json`. At least four, none used in any other guide.
  Pick photos that show that month (a scene of that season or event), and prefer places the month's trips name.
- The hub copy (`content/africa/country.json` and `<lang>/country.json`) is done; the hub appears in a language once
  one month guide is published there.

## Fields

`slug`, `region` "", `name` "Where to go in Africa in <Month>", `kind` "planning", `province` "Africa", `title`
(about 60 characters, "Where to go in Africa in <Month>: ..."), `description` (at most 160 characters), `intro`,
`answer` (the short answer: the trips, the daily costs, what to avoid, the month's dated events), `duration`, `base`,
`season`, `cta`, `related` (the best-time guides of the trips recommended, `country/best-time-<country>`),
`searchIntent`, `keywords` (about six), `sections`, `faqs` (five), `sources` (each with `supports` and `checkedOn`),
`publishedAt`/`modifiedAt` (the day written), `food` [], `photos`, `hotelBases`, `staySection`, `review`.
No `coordinates`. `airport` as AsiaVela's (the gateway of the first trip, with `onward`); the page shows no flight box.

## Sections (in this order)

1. **"<Month> at a glance"**: one sentence, then a Markdown table
   `| Trip | <Month> weather | Mid-range day, per person | Holidays and events |`, one row per recommended trip, then
   the cost note (copy it, changing nothing but the month): "Every daily cost on this page comes from the country's
   trip-cost guide: its mid-range all-in total per person, for two people sharing a room, divided by its days and
   converted to euros at the rate that guide states. That covers rooms, meals, local transport, park fees, activities
   and a buffer; only the international flight is extra. Each guide prices its own route, so the figures show the
   level of a country, not a quote for your dates." (Check this list against what the trip-cost guides actually include before the first page is reviewed.)
2. **One section per recommended trip** (three to five), titled by the place ("Kenya: the Maasai Mara and the
   coast"), four paragraphs:
   1. Weather and wildlife that month, with the source named ("the South African Weather Service ...", "Kenya
      Wildlife Service ..."); figures only from a source that states them.
   2. Which of our itineraries to follow, linked (`[Kenya in 10 days](kenya/kenya-10-days)`).
   3. Daily cost: "In Kenya, a mid-range trip costs about **EUR 325 a day all-in**, from our [Kenya trip-cost
      guide](kenya/kenya-trip-cost)."
   4. Holidays and events that month, from `site/calendar.json` and the country's festivals guide (linked), and where
      to sleep: name the three hotels of the matching district of the country's where-to-stay guide in one sentence
      ("In the Mara, our [Kenya stay guide](kenya/where-to-stay-kenya) picks Enchoro Wildlife Camp, Basecamp Masai Mara
      and Elewana Sand River Masai Mara."). The generator links the one hotel kept in `hotelBases` (see below) where the
      body names it and puts its button after the section; the other two names stay plain text.
3. **"Also good in <Month>"**: one line, then three or four bullets (a bold place, why, one link).
4. **"Where not to go in <Month>, and why"**: one line, then bullets (bold place: the reason from a source, and the
   better month with a link to the best-time guide). Every one of the six countries appears somewhere on the page.

Evergreen (AsiaVela, 2026-11-02): no year-specific dates for moving events. Give the rule or usual timing (Easter,
Eid al-Fitr, Divali, the Maha Shivaratri pilgrimage, the migration's calving) and link the festivals guide that carries
the year's dates; fixed-date holidays keep their day ("Heritage Day, 24 September"). No "checked on" in the body.

## Daily costs (EUR a day, mid-range, all-in per person; `tools/theme_data.cost_row`)

| Country | EUR/day | Guide |
| --- | --- | --- |
| South Africa | 155 | south-africa/south-africa-trip-cost |
| Kenya | 325 | kenya/kenya-trip-cost |
| Tanzania | 390 | tanzania/tanzania-trip-cost |
| Namibia | 285 | namibia/namibia-trip-cost |
| Rwanda | 505 | rwanda/rwanda-trip-cost |
| Mauritius | 150 | mauritius/mauritius-trip-cost |

The same figures on all twelve pages. If a trip-cost guide changes, recompute with `cost_row` and update every page.
TANAPA fees, where quoted: TZS first with "about USD" beside it (Yuki, 2026-12-05).

## Stay22: `hotelBases`

One district per recommended trip section, in section order, copied from the country's stay guide
(`where-to-stay-<country>`, or `where-to-stay-cape-town`, `where-to-stay-nairobi`, `where-to-stay-zanzibar`):

```json
{"name": "Maasai Mara reserve and its gates", "country": "kenya",
 "address": "<the district's address from the stay guide>",
 "note": "<one short sentence: why this base for this month's trip>",
 "hotels": [{"name": "...", "address": "...", "band": "mid"}]}
```

**One hotel per trip** (Yuki, 2026-12-08: pages had 44-54 Stay22 links, each of three hotels linked three times):
keep only the district's mid-range hotel (or the stay guide's clear first pick if there is no mid band). It appears
three times: linked in the body, one button after its trip section and once in the stay box, so a page carries 9-18
Stay22 links (three to six trips). Overlays keep the same one-element `hotels` list.

Copy `name`, `address` and `band` of each hotel exactly; leave out the hotels' `note` and `rate` (they carry prices
and dates that would need a yearly rewrite and a translation). `staySection` is the index of "Also good in <Month>",
so the full stay box follows it. Links to Stay22 are built with `aid=mononippon` and the campaign
`<lang>_africa_where_to_go_in_africa_<month>_hotel_<n>_<placement>` (underscores).

## Review notes

`review.status` "drafted" until the review; the reviewer sets "published" and `factCheckedOn` at publication.
Write in `review.notes` the date drafted, which best-time, festival and trip-cost guides the facts came from, and
which sources were re-read.

## Checks before handover

```bash
python3 tools/article_check.py africa where-to-go-in-africa-<month>
python3 tools/edition_lint.py africa
cd site && python3 generate.py --origin https://africavela.com && python3 ../tools/validate.py --origin https://africavela.com
```
