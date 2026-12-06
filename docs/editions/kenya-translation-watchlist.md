# Kenya translation watchlist

Patterns found in the 2026-12 translation review. grep these first when a Kenya string is retranslated or a new language
is added. Each was checked and fixed in all 14 languages (178 strings x 14 for the first seven).

| Pattern (English) | What went wrong | Languages where it was found |
|---|---|---|
| "leased from Maasai landowners" | landowners turned into the tenants ("leased to/by") | de, da, fr, pt, sv (es left: context clear) |
| "Beyond Ol Pejeta, ..." (= apart from Ol Pejeta) | "outside / further than Ol Pejeta" | nearly all: de es fi fr it nl no da pl pt cs hu ro sv |
| "enough for either" (= whichever one) | "both places" (three nights covering both) | it, de, sv, nl, da, no, fi, pl, cs, hu |
| "each way", airport / airstrip / JKIA–Wilson transfers, "the airport ride" | a direction added ("to the airport" or "from") or dropped | no, pl, sv, it, de, fr, nl, da, fi, hu, es |
| "by air" in a fare table | read as a per-aircraft price ("per vliegtuig", "per Flug") | nl, de |
| "reserve fee" (= reserve entry fee) | booking fee ("poplatek za rezervaci", "taxa da reserva") | cs, pt; also de, no money/answer lines |
| "reserve fund" (a savings fund) | "fund of the reserve" ("Reservatsfonds", "fundusz rezerwatu") | de, pl |
| "booked for those months" | "booked during those months" | it, pt |
| "The camp asks for at least two nights" / "needs four people booked" / "runs once four have booked" | a requirement softened to advice or a plain description ("four bookings") | fr, da, pt, pl, cs, hu |
| "starts at about USD 140" | "from" dropped, so a starting price reads as a set price | fi |
| "the rain eases without stopping" | "keeps easing" | pt, fr, it, ro |
| France / Germany "advises", "your own government" | the advising country blurred to "the authorities" | da |
| hu "kétágyas" | must not be used for a double room ("franciaágyas") | none found |
| pt register | você only; no tu forms | none found |

Checker note: `laikipia-and-ol-pejeta` cost table, English "day 2, KES 63,000" is read by `translation_currency.py`
as KES [2, 63000]; a translation must keep "2, KES" adjacent (hu: "fél nap az 1. napon és egész nap a következőn, napok száma: 2, KES 63 000").
