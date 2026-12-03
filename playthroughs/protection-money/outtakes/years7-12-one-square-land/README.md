# Years 7–12 with one-square land (set aside)

The game's first Years 7–12 (log 091–185): Chapters 4 ("A Grievance with a Number on It"), 5 ("A Very Short Rental") and 6 ("I Never Sold You the House"), the take that ended with Clark on the throne, Silke the Official on 2,328 grain and 310 of the works unbuilt.

**Why:** on 2026-11-18 Manish found that a harvest square in the original box covers 2 × 2 squares of the map, not one (Setup; RULINGS, "New harvest squares"). This table bought 93 single squares, most of them in Years 7–11 (Silke alone 54 in the sea), far more than the board holds as 2 × 2 harvest squares (about 8 on the strip below the Wall, 27 in the sea, 47 on the Warlord's land). Years 1–6 fit: their 16 squares were re-placed as 2 × 2 harvest squares without changing play (`tools/replace_land.py --until 7`). So the game was cut at the Chapter 4 marker, and Years 7–12 are replayed with the real rule from the end of Year 6 (`design/harvest-replays.md`, option 1). Years 1–6 stand exactly as played. The original ending rested on land that no longer fits, so the replay may end differently.

**What's here** (moved out of the live record; nothing was deleted):

- `game-years7-12.py`: the whole script as it stood, Years 1–12, with `LAND_BLOCK = 1`, the one-square land of Years 3–6, and the old title, subtitle, result and epilogue.
- `log-year7/` to `log-year12/`: the prompts and replies, 091–185.
- `bids-y11.json`, `bids-y12.json`; `year7.json` to `year12.json` (the state snapshots).
- `talk-years7-12.jsonl`: the table talk from Year 7 on (talk index 133 onward); `seen-end-of-year12.json`.
- `narration-years7-12.md`, `log-years7-12.md`: Chapters 4–6.
- `agent-ids-years7-12.md`: the agent ids file as it stood, with Chapters 4–6.
- `diaries-years7-12.md`: every diary's `## Years 7-8`, `## Years 9-10` and `## Years 11-12` sections.
- `ledger-end-of-year12.md`: the ledger as it stood at the end of the game.
- `REPORT-years7-12.md`: the report as it stood, on the set-aside take.
- `handoff-chapter-4.md`, `-5`, `-6` and `handoff-storyteller-4-notes.md`, `-5`, `-6`: the Director's handoffs and the Storytellers' notes for those chapters. The Chapter 4 handoff was written before Year 7 was played, but its land table names the one-square land; `handoff/chapter-4-replay.md` replaces it.

**The live record** was restored to the end of Year 6: `game.py` runs to the same state as `state/year6.json` apart from the land (re-saved with the re-placed squares), `talk.jsonl` stops at the end of Year 6 (index 132), and `seen.json` is 132 for everyone, as it was when Chapter 4 began. The ledger was cut back to Year 6 and its land references corrected to the re-placed corners. The table talk and diaries of Years 3–6 keep the square names the players used at the time; the act lines and the ledger give the real board.
