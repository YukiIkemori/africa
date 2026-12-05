# Precheck self-sample, seed 31203 (fresh recheck worker, 3 Dec 2026): agree 31, miss 9 (limit 1) -> FAIL
Misses (index: claim id: reason):
4  rwanda-9-days:93bc645433c2 — second fact (receipt + paid activity) rests on RDB low-season page not named in source.
7  kigali:5181fc8c60b9 — "booked tour at 09:00": the page gives only the 09:30 daily mixed-group tour (interpretation).
12 solo-female-travel-rwanda:78d0888c357a — "112 for ambulance": Canada page gives medical 912; UK says ambulance 112 but not cited for it.
13 rwanda-9-days:d4ce4ce2b9cd — memorial 13:00 on Umuganda Saturdays rests on kgm.rw, not named.
17 rwanda-9-days:eb2b202a50ce — budget table marked ok against one input page; other rows unsourced in ledger; buffer 480 vs 485.
21 best-time-rwanda:bc97d370b1bd — "barely at all in June" true for Kigali only; Musanze has 7 rain days in June.
27 transport-rwanda:0c64f46f771d — "usual choice / far less / buses don't reach the parks" not on the cited RDB page.
33 where-to-stay-rwanda:e2c4921b9439 — "first grand hotel": page says "premier grand hotel" (leading, not first).
39 rwanda-5-days:41f8f22f116d — USD 6,900 total marked ok against OSRM only; inputs are other claims.
Patterns: (1) one `source` URL for a sentence that uses two pages; (2) derived totals/tables marked ok against one input;
(3) small wording drifts (premier->first, comparatives like usual/most/barely, implied times); (4) RURA row numbers in notes.
Also: RURA Kayonza is row 126 (not 125); RWF 5,010 row 138 is Nyabugogo–Kabarore, not Kabarondo.

# Second self-sample, seed 41203 (fresh recheck worker, after the second claims round): agree 37, miss 3 (limit 1)
3  musanze:32ad2dba97b9 — "restaurants and the bus are in town" and "20 minutes" not on a named page -> sentence rewritten (bus from Kigali ends in town; about a quarter of an hour, OSRM 15.6 min), verified.
8  best-time-rwanda:74c05de176c3 — USD 1,050 derived from USD 1,500 (RDB gorilla page) not named -> note added on all 18 claims with 1,050.
29 rwanda-9-days:fa2e5a0d632b — Ubumuntu USD 30 shown as the only price; USD 20 without the pin also includes the audio guide -> 5-days, 9-days, trip-cost now give both.
Patterns fixed across the edition by the coordinator; no third sample drawn (two claims rounds is the limit; the review stage draws its own sample).
