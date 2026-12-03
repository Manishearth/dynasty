# Chapter 5 handoff (Years 9–10), from the Director: the recovery, the heavy works

Read, in order:
- `handoff/chapter-4.md`: how to run the recovery.
- `handoff/chapter-1.md`: the rules this game relies on.
- `handoff/storyteller-4-notes.md`: Storyteller 9's notes.
- `direction.md`, rewritten for this chapter.
- `STORYTELLER.md`, `rules-digest.md`, `ledger.md`, `agent-ids.md`, and `log/year8/`.

Ignore `outtakes/`. Launch fresh agents for every seat, with the prompt text in the launch.

## Where things stand (checked against the engine, end of Year 8)

- **Clark, Emperor:** reserve 21, tax 30%.
  - **Built:** both palaces, and both canal sections in Provinces 5 and 6.
  - **Promised:** the Wall over the north in Year 9. He moved it once already, and Reina has it "in ink".
  - **On land:** he offers 10 a square.
- **Owed: 690.** The Great Wall 480 (12 links: four above each of Provinces 1, 2 and 3), the Province 1 canal 80, the Province 3 Reservoir 80, the Province 2 Irrigation System 30, and the Marble Pagoda 20 (built only in a round when nothing else is).
- **Offers on the table:** Rich has offered a quarter of every Province 3 Wall link.
- **Land:** Province 5 has 16 squares, Province 6 14, Province 1 3. Provinces 2 and 3 can buy none until their four Wall links stand.
- **Grain:** Silke 249, Paddy 243, Rich 201.5, Rob 107, Reina 57.
- **The deck:**
  - **Year 9: share** (average; provinces with works pay the Emperor half their works bonus).
  - **Year 10: canal** (average). Unfinished canal work is lost; a province with both sections pays the Emperor 2; Provinces 2, 3, 7 and 8 play a disaster. Provinces 5 and 6 have both sections, so nothing is at risk, unless a single section goes up in Province 1 in Year 9.
  - **Disasters:** seats 1, 2, 3 and 8 are on #3: the Emperor's is 30, the Official's half the round's income, the Gentry's half his grain, the Warlord's half his.

## Running it

- **As in Chapter 4:** one project a year (any number of sections or links of one work), the Pagoda alone, the crown's year with a land offer, no pay-or-revolt round, and no tips.
- **Shares of a negotiated work:** the Wall above Provinces 2 and 3, the irrigation system and the reservoir. Ask the province concerned for its share in the same works step, with a `free --short` prompt, and file the split in `build()`.
- **Still unfixed:** the engine's `_place` lets the Warlord's tribute stand on bought land on the desert. Check any placement by hand.

## Report

At the end of each year and of the chapter, to the Director: `local_7b00875e-66cd-4e57-815e-ea787c8f35b1`. Hand-over notes go in `handoff/storyteller-5-notes.md`. If your context nears 450k, finish the year and close.
