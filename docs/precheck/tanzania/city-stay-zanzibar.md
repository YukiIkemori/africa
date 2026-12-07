# English precheck: where-to-stay-zanzibar (7 December 2026)

Precheck agent: Claude (did not write or score the guide). Branch `claude/project-thread-knahy5`, not committed by
this agent. The shell's proxy refuses every non-GitHub host, so every page was read with WebFetch and the lines that
carry the facts are saved in `.work/precheck/tanzania/pages/` (62 files, URL and date at the top of each).

## Claims

`claims.py check tanzania where-to-stay-zanzibar`: 95 current claims, 0 problems.

| Verdict | Current | Resolved |
| --- | ---: | ---: |
| ok | 78 | |
| unverifiable | 14 (14.7%) | |
| general | 3 | |
| fixed | | 6 |
| removed | | 1 |

The 14 unverifiable claims:
- 11 rest on Go2Africa's season tables (Zanzibar Palace, Zanzibar Serena, The Z Hotel, Zuri, Breezes, all shared with
  where-to-stay-tanzania), including the rooms table and the Christmas-rate sentence. Go2Africa now loads every
  amount by script and WebFetch sees only "Loading price". The dates, the meal basis and the headline ranges are
  readable, and they agree with the guide (Palace $77-$110, Serena $185-$247, Z $125-$180, Zuri $395-$705,
  Breezes $170-$442 per person sharing).
- ZanFast's 1 h 20 to 1 h 30 crossing time (its booking and fleet pages are a JavaScript shell; same figure as
  transport-tanzania).
- The Forodhani and Lukmaan meal estimates (no official price; built from a travel blog's ranges).

## Fixes by kind

- Wrong fact (5): Karafuu "two restaurants" changed to "several" in the body and the hotel note (KAYAK lists
  Marikiti, Bondeni, Eatalian and Grand Bleu). The Stone Town to "any beach area" fare in the FAQ is now limited
  to Nungwi, Kendwa, Paje or Jambiani, the only Stone Town routes GoZanzibar lists. The season line said "fewer
  rain days" but December has 13, the same as November (WMO). The London fare range was GBP 700-1,000 and is now
  KAYAK's GBP 705-1,021, with mid-December returns from GBP 657; the total is unchanged. The Ramadan advice no
  longer says "in Stone Town during the day", because FCDO gives it for Zanzibar in general.
- Voice (3): The repeated Coral Stone Bungalow sentence in the budget is cut (it was ambiguous: "Its"). The fourth
  mention of Christmas rates ("Over Christmas and New Year the same rooms cost more") is cut. The answer's reason
  is now "rates rise to their highest over Christmas and New Year", supported by Seconda Stella's own ultra-high
  season of 20 December to 9 January. The exact 23 December date stays in the price basis and in "Before you book".
- Sources: Explore Parts Unknown was added for urojo (AFAR describes it as a mango-and-tamarind soup and gives no
  turmeric or egg). travell's Zanzibar pizza range is corrected to TZS 10,000-14,000, and the TZS 80,000 estimate
  still holds. The supports text of the KAYAK flights, FCDO and Karafuu sources was updated.

## Sentences rewritten for translation

- The Safari Blue sentence ("the same USD 85 ... as Safari Blue's own price, which leaves out the drive to Fumba,
  but with hotel pickup"). It is now two sentences: GoZanzibar's price with pickup and return, then Safari Blue's
  own price, which does not include the drive to Fumba.
- The rain and Ramadan sentence ("..., and Ramadan 2027 begins ..., when you should not eat..."). It is now two
  sentences.
- "Its Coral Stone Bungalows ..." was removed (two possible antecedents).
- Kept: the price-basis sentence under the verdict table ("unless the cell gives another season; rows marked
  + tax ..."). The translation precheck should check it in every language.

## Self-sample (15 ok claims, seed 71207)

All 15 quotes are in the saved page text. One miss: the FAQ said a car runs from Stone Town to "any beach area" for
USD 45, but the page lists only four routes. It is fixed. One wording point: the long rains are "about mid-March to
May", the edition-wide wording, where FCDO says "the end of March to May". It is not changed here, for consistency
with the other Tanzania guides, and goes to the reviewer.

## Shared hotels and other guides

All nine shared hotelBases entries are identical to where-to-stay-tanzania. No shared fact was found wrong. Seconda
Stella's shared rate note leaves out the hotel's ultra-high season (20 December to 9 January). That is not an
error, because mid-December falls in its mid season. Tide, transfer, Mnemba, Spanish Dancer, Rama, Safari Blue,
turtle pond and ZanFast lines agree with zanzibar-beaches, transport-tanzania and where-to-stay-tanzania.

## Photos and area map

- Photos 1-6 show what the captions say (Nungwi beach, Matemwe beach, Shangani post office, Jambiani seaweed stakes,
  The Rock at low tide, an outrigger near Bwejuu). Photo 2's alt text says "a boat beyond the reef", but the boat
  is at the water's edge. This is for the lead to fix in `photos.json`.
- Area map (held): the six areas match the hotelBases districts, except that the map's "Stone Town" is the short
  form of "Stone Town (Shangani and the old town)". The marker "Michamvi" is the village the guide calls "Michamvi
  Kae", and "Ferry port (Malindi)" is the guide's "Malindi terminal". Nothing was edited.

## Blocked or unreadable

- Shell: every non-GitHub host (proxy 403).
- WebFetch: Go2Africa amounts (script); zanfastferries.co.tz (JavaScript shell).
- KAYAK: plain hotel URLs serve stored copies from October or other dates. Reads with
  `?checkin=2026-12-14&checkout=2026-12-15&adults=2` confirm all nine prices.

## Open questions for the reviewer

1. Read the Go2Africa season amounts in a browser (five shared hotels).
2. Decide whether to keep the edition-wide wording "about mid-March to May" or move to FCDO's "end of March".
3. "Stone Town has no swimming beach" is the guide's own characterisation. Tembo House's agent page calls its site
   "beachfront".
