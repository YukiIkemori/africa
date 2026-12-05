# Tanzania English edition: writer's handoff

Writers: Claude, 2026-12-01 to 2026-12-05 (two sessions; the first stopped mid fix rounds on 5 December at 03:56 UTC,
the second closed the edition). Branch `claude/tanzania-english`, draft PR YukiIkemori/africa#10. Plan:
`docs/tanzania-plan.md`; research: `YukiIkemori/others`, `research/africa/tanzania/` (branch
`claude/africa-research`). Every guide is `review.status: "drafted"` with no `factCheckedOn`. The country stays
`hidden`; no translation was made (Yuki, 2026-12-01).

## Process

1. Writers owned guides end to end, re-opened pages with `tools/readpage.py`, and used 4-6 photos per guide.
2. Blind scoring by fresh scorers (`docs/runbooks/tanzania-english/score-brief.md`, `scorer-brief-s2.md`; Kenya
   guide of the same type as the model; pass 8.5; a booking-critical error caps at 8.0), then fix rounds
   (`fix-after-score.txt`, `fixer-brief-s2.md`) under the edition decisions in `fix-brief.md` (rounds 1-14).
   Score texts from 4-5 December: `scores-log.md`; earlier score files were lost with the first container
   (summary in `STATUS.md`).
3. Final session (5 December): no subagent tool was available, so no fresh blind scorer could be run. It applied
   the round-14 decisions edition-wide, the open sweep list (`_coordinator-sweep.md`) and the unapplied edits of
   the latest score files, then closed every guide by checklist and ran the finish gate.

## Per guide

| Guide | Last blind | Fixed in the final session | Open for the acceptor |
|---|---:|---|---|
| arusha | 8.4 (r5) | URL notes | r5 list (scores-log) |
| best-time-tanzania | 8.4 (r12) | Answer gives the NCA fee for the calving trip instead of the one-camp "twice as much" line; duration counts the Arusha night | S6 trip-level season comparison; low-season repeats; Dec/Nov table cells |
| entry-tanzania | 8.6 (r12) | none (owner of the visa and insurance wording) | US embassy page 403 |
| festivals-and-events-tanzania | 7.8 (r9) | r10 pass by the first session (marathon sold out, fun run only) | rescore |
| first-trip-tanzania | 6.5 (r1) | Kilimanjaro months, cost (4,320 / 8,650) and tips (USD 300); trip-cost totals (5,090 / 7,870); Zanzibar-only line quotes stone-town 890 and beaches 1,110-3,040 instead of a sum; Nungwi tide; Irish visa; flight line; advisories incl. US Level 3 and Mafia | rescore first; region map (rule 7a) |
| food-tanzania | 8.4 (r7) | URL notes | Mto wa Mbu tour pages 404; r7 list |
| health-and-safety-tanzania | 8.5 (r8) | US Level 3 in section 0 and FAQ 1 (research-pack reading; page 403); Mafia and Kilwa inside Germany's south-of-Kisiju zone (OSM latitudes) | one rescore after these two additions |
| kilimanjaro | 8.4 (r8) | r8 fixes by the first session (heights, long-haul value) | rescore |
| money-tanzania | 8.4 (r10) | Tip source moved to Avocet (KLA unavailable); Irish visa | r10 list |
| ngorongoro-crater | 8.6 (r6) | Tip source moved to Avocet | none beyond URL notes |
| safari-tanzania | 7.8 (r13) | Mid-range model now Nkollo t90563 (USD 2,178 pp; JRO transfer, Ahadi Lodge night, tips, visas, buffer: about USD 5,480 for two); Go Serengeti 2027 rates; rim-night sentence plain; flight line | S8 tier amenities; optional tipping FAQ |
| serengeti | 8.0 (r9) | Road circuit follows safari (5,480); flight column USD 810 each (7,100 / 8,670 / 8,590); answer gives the way in; base "June and early July"; Ndutu clause on the Serengeti fee; Ol Mesera replaced by Lilac Café | r9 items 3-5, 7; fly-in Arusha night still Kahawa (agent table); OSRM source |
| solo-female-travel-tanzania | 8.4 (r6) | r6 fixes by the first session; flight line | rescore |
| tanzania-10-days | 7.8 (r3) | Zuri 1,220; vehicle and guide entries priced (USD 99); Kati Kati picnic in, Lukmaan unpriced; stale short-rains line and Amaan cut; agent rates labelled; total 12,340 for two | r3 items 8-9 (source count, Mnemba reef, Forodhani dish) |
| tanzania-7-days | 8.6 (r4) | KLA comparison replaced (Nkollo, 1,220 more); Kati Kati dates; agent label; crater fee "operators list"; Kahawa address; flight line (8,320 with flights) | food box (chapati, chipsi mayai); picnic counting |
| tanzania-trip-cost | 8.3 (r4) | Mid-range package Nkollo (total 7,870 / 3,940 each); flight table removed; Maisha Nungwi menu added as a source (every price matches); agent labels; cross-guide totals cut | Zuri PDF 404; priced Ndutu swap; ARK car; photo mix |
| tarangire-and-lake-manyara | 8.4 (r5) | Treetops on Elewana's own rates (1,698 / 2,076); tip source; Irish visa | Mto wa Mbu tour pages 404; r5 list |
| transport-tanzania | 8.4 (r9) | r9 fixes by the first session | rescore |
| where-to-stay-tanzania | 7.9 (r5) | Treetops on Elewana's own page; African Spice narrative cut; Kelele Square placed on the seafront; Nungwi tide | r5 items 2-4 (Paje/Nungwi rates, getting there, day totals); Serena "about"; photo-2 consulate clause |
| zanzibar-beaches | 8.4 (r8) | Nungwi tide wording (intro, base note, captions); "one of the driest months"; Irish visa | r8 list; Zuri PDF 404 |
| zanzibar-stone-town | 8.4 (r7) | r7 fixes by the first session | rescore |

## Photos

Four photos by an author who asks to be contacted before commercial use were replaced from Wikimedia Commons with
`tools/photos.py`: safari-tanzania-5 and -6 (Kirawira Tented Camp, Harvey Barrison, CC BY-SA 2.0),
tanzania-10-days-5 (Shangani Point, Anniechappel, CC BY-SA 3.0), where-to-stay-tanzania-6 (Lobo Lodge, Christoph
Strässler, CC BY-SA 2.0, now the lead photo). `arusha-7` and `food-tanzania-5` are in the ledger but unused.

## Finish gate (5 December 2026, head `8303808`)

- `article_check.py` for all 21 guides: only "published without review.factCheckedOn".
- `edition_lint.py tanzania`: 0 errors, 0 warnings.
- `edition_lint.py tanzania --urls`: 34 URLs flagged, each explained in the citing guide's last review note
  (406 to the lint client only: jaynevytours.com, tatotz.org; 403: travel.state.gov, UNESCO, divinginzanzibar.com,
  zaa.go.tz; no response: zanzibartourism.go.tz, rivertrees.com, ngorongorocratertanzania.org; 404: Zuri rate PDFs,
  Mto wa Mbu tour pages; 500: zanzibardiaspora.go.tz; 400: OSRM API root).
- `generate.py` + `validate.py --origin https://africavela.com`: 169 pages validated.
- Unit tests: 344 run, OK (1 skipped).

## Finish pass, 2026-12-05

Fix rounds 2-3 and sweeps after the handover are summarised in `docs/editions/tanzania.md` (section "Finish pass"); checklist results in `docs/runbooks/tanzania-english/finish-check-2026-12-05.md`.
