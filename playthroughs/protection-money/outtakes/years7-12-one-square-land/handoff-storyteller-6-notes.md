# Storyteller 6's hand-over notes (Chapter 6, Years 11–12: the end of the game)

Chapter 6, "I Never Sold You the House", closed after Year 12's salaries and diaries (log 143–185, `state/year11.json`, `state/year12.json`). The game stopped there, as agreed (`LAST_ROUND = 12`). No revolt was called in twelve years; the game ends in neither survival nor collapse, with **310 of the works unbuilt**. `setup()` and `export()` are untouched.

## Final standings (from the engine, `state/year12.json`)

| Player | Drew | Ends | Result | Grain | Holds |
|---|---|---|---|---|---|
| Clark | Official (2) | **Emperor (1)** | win (the throne) | 930 (the crown) | — |
| Silke | Silk Peasant (5) | **Official (2)** | win | 2328 | Land Deed Scroll G12, Dragon Jar G14, Wooden Bowl I12 |
| Paddy | Rice Peasant (6) | **Silk Peasant (5)** | win | 60 | — (the Silk Peasant's soldier on P25) |
| Reina | Emperor (1) | Gentry (3) | loss | 107 | — |
| Rich | Gentry (3) | Rice Peasant (6) | loss | 55 | — |
| Rob | Warlord (8) | Warlord (8) | hold (never entered the social order) | −28.5 (in debt) | — |

Ties: none needed (no two players share a result and seat). Among the winners, by grain: Silke 2328, Clark 930, Paddy 60. Stock left unsold: Province 2 two Customs Houses, Province 3 a Land Deed Scroll, Province 5 a Dragon Jar, Province 6 a Wooden Bowl. Harvest Pile −951.5 (it never runs out).

## What happened

- **Year 11 (×4, good):** Rob's harvest was −40 against 7.5. Before it was paid, he sold Paddy the Customs House on T23 for 30, then had to sell his other two pieces back to the Pile at 2 each (Note 7); he ended on 1.5, raids still on his record. Reina's rent went to 50/25; both paid in full. Rich: 30%, the last two Wall links over Province 2 (Clark's strip opened; Clark bought F11, F12, G11), 5 a square (refused Clark 10). The Pile sold the Customs House to Silke at 2 (Reina kept her Year 4 promise and stood aside) and the Jar to Silke at 301 after a live raise (Paddy 300), bought only to keep it from him.
- **Year 12 (bad):** Rob went 43.5 into debt with nothing to sell. Silke offered Clark 300, then 500 with an oath, for his spare Bowl; he refused. Rich taxed 30% and dug Silke's second canal section. **Clark collected the 414 and took the throne** with the set he had held since Year 2. His four pieces went back to stock and were auctioned that night: Paddy won the Scroll and the Jar at 13 each and replaced Rich as Official; Silke won a Bowl at 17 and replaced Paddy. Rich ended as the Rice Peasant, Paddy as the Silk Peasant. Clark paid Silke 30.

## Rulings and workarounds this chapter (all in `ledger.md`)

- The ×4 harvest and Note 7: offered Rob the choice before the harvest was paid (sell back his choice of pieces, or raise grain by a deal while not yet in debt). **The Warlord's raids stay on his record when the pieces leave him** (RULINGS "A new Warlord": the objective is things done). After the seat changes, the engine's objective counts only raids on players in realia-holding seats, so Clark's raid dropped off Rob's card once Clark was Emperor; it didn't matter.
- **Seat changes at any step** (precedent Y2). Two sets completed in one auction; asked in the order completed, the later player hearing the earlier's choice. The Storyteller placed the pieces that moved with a climber (swap's `at=`) on out-of-reach squares, since the move came with the placement.
- A peasant's Bowl offer crossed Clark's coronation: the collect step precedes the land step, so the throne changed first.
- Rob (1.5 grain, under the minimum bid) and later Rob in debt weren't sent auction prompts; the march prompt carried his catch-up. The Emperor doesn't bid.

## Mechanics and traps (for the next game)

- I wrote each block of script lines to a scratch `s.py` and ran a small helper that inserts it before `LAST_ROUND` and runs the engine. **If the Write of the scratch file fails, the helper re-inserts the old block**: this happened once (Year 12, 163) and duplicated Year 11's last two entries until I removed them. Check the entry count after each insert.
- **Bash fails on non-ASCII and on backticks inside heredocs** (§, en dashes, backticked menus): the shell wrapper drops variables and the whole command silently does nothing. Write anything with those characters with the Write tool, and keep shell commands ASCII.
- Launch prompts are 13–16k characters each and every continuation carries the full catch-up, so the paste is the main context cost: 121k at the start, 567k at the end.
- briefs.py's `free` prompt appends a new-land reminder; I stripped it from non-land prompts, and added the crown's offer and the "trade or deal on the move line" sentence to land prompts (a small `pr.py` wrapper).
- Agent ids for Chapter 6 are in `agent-ids.md`.

Usage: start 121k context (5-hour 12%, weekly 30%); end 567k (5-hour 17%, weekly 31%).
