# Years 7–13 with one-square land (set aside)

The game's first Years 7–13 (log 137–294): Chapters 4 ("One Grain Over"), 5 ("Whoever Waits"), 6 ("The Price Rises with the Chair") and 7 ("The Mortar Ready"), which ended in survival in Year 13 when Rich built the Marble Pagoda.

**Why:** on 2026-11-18 Manish found that a harvest square in the original box covers 2 × 2 squares of the map, not one (Setup; RULINGS, "New harvest squares"). This table bought 199 one-square squares, the most of any game, 165 of them in these years, against room on the board for about 8 harvest squares on the strip, 27 in the sea and 47 on Province 8's land. Its ×6 harvests from Year 10 rested on land the board can't hold. The land bought before Year 7 re-places cleanly, so the game was cut at the Year 7 marker (`tools/replace_land.py --until 7`), a chapter boundary, and Years 7–13 are replayed with the real rule from the end of Year 6 (`design/harvest-replays.md`, option 1). Years 1–6 stand exactly as played.

**What's here** (moved out of the live record; nothing was deleted):

- `game-years1-13.py`: the whole script as it stood, Years 1–13, with `LAND_BLOCK = 1` and the old title, subtitle, result and epilogue.
- `log-year7/` … `log-year13/`: the prompts and replies, 137–294.
- `bids-y7.json` … `bids-y12.json` (with the mid-auction re-resolves); `year7.json` … `year13.json` (the state snapshots).
- `talk-years7-13.jsonl`: the table talk from Year 7 on (talk index 202 onward); `seen-end-of-year13.json`.
- `narration-years7-13.md`, `log-years7-13.md`, `agent-ids-chapters4-7.md`: Chapters 4–7 of each.
- `diaries-years7-13.md`: every diary's `## Years 7–8`, `## Year 9`, `## Years 10–11` and `## Years 12–13` sections.
- `ledger-end-of-year13.md`, and copies of `narration`, `log`, `agent-ids` as they stood at the end.
- `handoff-chapter-4.md` … `handoff-chapter-7.md` (the Director's handoffs before each chapter). The Storytellers' own hand-overs for Chapters 4–7 stayed in the shared notes folder of the first take (`side-session-notes/local_6b292fcf-…/western-front-chapter-4.md` … `-7.md`).

**The live record** was restored to the end of Year 6: `game.py` runs to the same state as `state/year6.json` (re-saved with the re-placed land), `talk.jsonl` stops at index 201, `seen.json` has everyone at 202, and the ledger was cut back to the end of Year 6 by hand, with its land references corrected to the new corners and new actor's notes for Year 7.
