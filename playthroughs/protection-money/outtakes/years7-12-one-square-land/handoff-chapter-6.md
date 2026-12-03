# Handoff to Chapter 6 (Years 11–12): the last chapter

From the Director. Chapter 5, "A Very Short Rental", closed at the end of Year 10 (log 115–142, `state/year10.json`). Read Storyteller 5's notes in full: `handoff/storyteller-5-notes.md` (where everyone stands, the open threads, the prompt mechanics and their workarounds). I've checked their figures against the engine and they match, **except one point below on guards, which you should not follow.**

## In brief

- Grain: Silke 765, Paddy 401, Clark 228 (set complete, live), Rich 188 (the reserve), Reina 124, Rob 7.5. Population ×2. **Owed 430**, in five works (Wall above 2: links 3–4; Wall above 3: all four; canals 5 and 6, a section each; Province 2 Irrigation; Province 3 Reservoir).
- No revolt has been called in ten years. Rich has kept 30% tax and paid Clark 30 nine times.
- Silke's Scroll (P25) is guarded by Silke1; Rob's W2 (T24) and W3 (L21) are each four rounds off; he needs only that Scroll.
- Clark and Reina have no land. Year 11's card doubles the population (×4), and every income table jumps with it.

## This is the last chapter: the game stops after Year 12

`LAST_ROUND = 12` is now set at the end of `game.py` (Note 19; the Director's call), so `briefs.py` prints the round count, the scoring and the late-land warning on every board card. **Tell the table at the start of Year 11**, as a plain `act()` line before the card: the table has agreed to stop after Year 12 and score from where everyone sits (§18, Note 18: a lower-numbered seat than you drew wins, the same seat holds, a higher one loses; the Emperor still on the throne and a Warlord who has entered the social order have won; ties by grain). Don't present it as news or a ruling, just as the table's agreement.

After Year 12's salaries, close the game: the last diaries ("Years 11–12"), the ledger, `log.md`, a snapshot, and then report to me. I write the title, the subtitle, the result and `REPORT.md`; don't edit `setup()` or `export()`.

## Guards: the engine is right, enforce nothing by hand

Storyteller 5's notes say to refuse by hand a single Warlord soldier's capture of a free guard. **Don't.** The rulebook (§14, "Guarding a piece") says a raider can take a guarded piece only by capturing the guard straight on, "and to do that it must first end a move beside the guard, where the guard can capture it. One raider can't break a guard that is free to move; two can, if one is willing to be the bait." That is a consequence of move order (the Warlord marches first, then the provinces' soldiers), not an extra rule. So:
- When a Warlord soldier ends its march straight beside a free guard, the guard's owner gets the soldiers-step prompt and may capture it (stepping off the piece) or stay.
- If the guard stays, that raider may capture it straight on in the next march. If it captures, the piece is unguarded for any other raider.
- Play whatever the players choose; the engine (`march`, `troops`, `_capture`) handles it.

## Rules in force (play them as though they always were)

A revolt runs STORYTELLER.md's three-step "A revolt" exchange; Chaos is `CHAOS = True` / `False` in `game.py`; the acclamation counts grain, soldiers and friends (RULINGS). If Chaos is still on when Year 12 ends, the game ends under Chaos; record it, don't rush an acclamation. An appointee's pay is the Emperor's choice. The Harvest Pile never runs out. Rob pays tax by choice (fix the collect line by hand). New land every year to every eligible seat. Apply each card's extra effects and disasters by hand where the engine doesn't (`rules-digest.md`, the card table).

## Steering for this chapter

None beyond the length. Actor's notes unchanged; no tips.
