# Years 12–13 with one-square land (set aside)

The game's first Years 12 and 13 (log 216–264): the end of Chapter 6 ("Fifty, to the Letter") and Chapter 7 ("Thirty Grain and a Shovel"), with Year 13 in the take that stood after the two earlier ones (`../year13-first-take/`, `../year13-second-take/`).

**Why:** on 2026-11-18 Manish found that a harvest square in the original box covers 2 × 2 squares of the map, not one (Setup; RULINGS, "New harvest squares"). In this take the table bought 34 single squares of new land in Year 12, more than the board holds as 2 × 2 harvest squares where they stood (about 8 on the strip below the Wall, 27 in the sea, 47 on the Warlord's land). No land was bought before Year 12, so the game was cut at the Year 12 marker (`tools/replace_land.py --until 12`) and Years 12–13 are replayed with the real rule from the end of Year 11 (`design/harvest-replays.md`, option 1). Years 1–11 stand exactly as played.

**What's here** (moved out of the live record; nothing was deleted):

- `game-years12-13.py`: the whole script as it stood, Years 1–13, with `LAND_BLOCK = 1` and the old title, subtitle, result and epilogue.
- `log-year12/`, `log-year13/`: the prompts and replies, 216–264.
- `bids-y12.json`, `year12.json`, `year13.json` (the state snapshots).
- `talk-years12-13.jsonl`: the table talk from Year 12 on (talk index 330 onward); `seen-end-of-year13.json`.
- `narration-years12-13.md`, `log-years12-13.md`, `agent-ids-years12-13.md`: the Year 12 part of Chapter 6 and all of Chapter 7.
- `diaries-years11-13.md`: every diary's `## Years 11–12` and `## Year 13` sections. The diaries were written per chapter, so the Years 11–12 entries go with the take; the live diaries stop at Years 9–10.
- `ledger-end-of-year13.md`: the ledger as it stood at the end of the game.
- `handoff-chapter-6.md`: the end-of-Year-12 handoff written for the Year 13 replays.

**The live record** was restored to the end of Year 11: `game.py` runs to the same state as `state/year11.json` (re-saved; only the engine's new land fields were added), `talk.jsonl` stops at the end of Year 11 (index 329), and `seen.json` is set back to 307, where Chapter 6 began, so the fresh agents' launch prompts carry Year 11's table talk. The ledger was rewritten by hand to the end of Year 11, since no snapshot of it was kept then. The rulings made during these years (the crown may build a negotiated work alone; the Note 7 debt rulings; unsold stock only at auction) stand, and are in the replay's handoff.
