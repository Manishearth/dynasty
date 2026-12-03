# Years 7–9 with one-square land (set aside)

The game's first Years 7–9 (log 077–107): Chapter 4 ("I've Written Mine Down Too") and Chapter 5 ("An Awful Lot of Fair Dealing"), which ended in survival in Year 9 when Paddy built the Marble Pagoda.

**Why:** on 2026-11-18 Manish found that a harvest square in the original box covers 2 × 2 squares of the map, not one (Setup; RULINGS, "New harvest squares"). In this take the table bought 19 more single squares in Years 7–8 (38 in all, 12 of them in Province 6's sea), more than the sea around Provinces 1, 5 and 6 holds as 2 × 2 harvest squares. The 19 squares bought in Years 5–6 fit, so the game was cut at Year 7 (`tools/replace_land.py --until 7`) and Years 7 on are replayed with the real rule from the end of Year 6 (`design/harvest-replays.md`, option 1). Years 1–6 stand exactly as played, their land re-placed as harvest squares.

**What's here** (moved out of the live record; nothing was deleted):

- `game-years7-9.py`: the whole script as it stood, Years 1–9, with `LAND_BLOCK = 1` and the old title, subtitle, result and epilogue.
- `log-year7/`, `log-year8/`, `log-year9/`: the prompts and replies, 077–107.
- `bids-y7.json`, `bids-y8.json`; `year7.json`, `year8.json`, `year9-end.json` (the state snapshots).
- `talk-years7-9.jsonl`: the table talk from Year 7 on (talk index 135 onward); `seen-end-of-year9.json`.
- `narration-years7-9.md`, `log-years7-9.md`, `agent-ids-years7-9.md`: Chapters 4 and 5.
- `diaries-years7-9.md`: every diary's `## Years 7–8` and `## Year 9` sections.
- `ledger-end-of-year9.md`: the ledger as it stood at the end of the game.
- `handoff-chapter-4.md`: the handoff written for Chapter 5.
- `REPORT-years1-9.md`: the game's report as it stood.

**The live record** was restored to the end of Year 6: `game.py` runs to the same state as `state/year6.json` (re-saved; only the land changed), `talk.jsonl` stops at index 134, and `seen.json` is 134 for everyone, as when Chapter 4 began. The ledger was rebuilt to the end of Year 6 from the Chapter 4 launch prompts (which carried each character's entry as it then stood) and the old ledger's earlier sections, with the land renamed to the re-placed corners. The Storyteller's notes for Chapters 4 and 5 in the old shared notes folder (`thrive-ch4-notes.md`, `thrive-ch5-notes.md`) also belong to this take.
