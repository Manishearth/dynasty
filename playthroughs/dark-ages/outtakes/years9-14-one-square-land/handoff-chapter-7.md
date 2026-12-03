# Chapter 7 handoff (Years 13–14), from the Director: the last chapter

Read, in order:
- `handoff/chapter-6.md`: how to run the endgame.
- `handoff/chapter-1.md`: the rules this game relies on.
- `handoff/storyteller-6-notes.md`: Storyteller 11's notes, including two `briefs.py` bugs to work round.
- `direction.md`, unchanged for the last chapter.
- `STORYTELLER.md`, `rules-digest.md`, `ledger.md`, `agent-ids.md`, and `log/year12/`.

Ignore `outtakes/`. Launch fresh agents for every seat, with the prompt text in the launch.

## Where things stand (checked against the engine, end of Year 12)

- **Clark, Emperor:** reserve 426.5, tax 20%. **Built:** both palaces, the whole Great Wall, all three Grand Canals (Provinces 1, 5 and 6), and the Province 3 Reservoir.
- **Owed: 50, in two works:**
  - **the Province 2 Irrigation System (30), in Year 13.** Clark named it, and Reina has it "in my own hand". The split is negotiated with Reina, the Official in Province 2. The engine needs `at=` for the cut-out (1 x 2, inside Province 2, off realia).
  - **the Marble Pagoda (20), alone, in Year 14,** on a square of Province 1.
- **Grain:** Silke 1435.5, Paddy 1102.5, Rich 259, Reina 96, Rob 78.5.
- **No set, revolt or debt anywhere.** Rob's objective can't complete (Silke holds no piece, and no stock is left).
- **The deck:** Year 13 dribble3 (bad, x2). Year 14 utility (average; every province pays the Emperor 2, and 2 more from each province with a work).

## The ending (§18)

- **The game ends the moment the last owed work is built**, in the works step and before the auction. `all_built()` turns true then. Stop the round there: no auction, no march, no salaries.
- **After the build:** file the closing catch-up as events, send each player the `diary` prompt (`--years "Years 13–14"`), file the diaries, and close as usual: the ledger, `log.md`, the narration, a snapshot (`--snapshot year14`).
- **Leave the title, the subtitle and `export()` to me.** Report the final seats and grain.
- **If the table tries to stop before the last work** (agreeing to score where it sits), tell me first. Manish wants this game to reach survival.

## Running it

As in Chapters 4–6: one project a year, no tips, Warlord placements checked by hand, and the two `briefs.py` bugs worked round as Storyteller 11 did. If anything threatens the ending, tell me at once.

## Report

At the end of Year 13, and at the end of the game, to the Director: `local_7b00875e-66cd-4e57-815e-ea787c8f35b1`. Hand-over notes go in `handoff/storyteller-7-notes.md`.
