# Years 9–14 with one-square land (set aside)

The game's first Years 9–14 (log 140–215): Chapters 5 ("Counted Into the Mortar"), 6 ("The Ink Holds") and 7 ("The Last Line of the Book"), which ended in survival in Year 14 when the Marble Pagoda went up.

**Why:** on 2026-11-18 Manish found that a harvest square in the original box covers 2 × 2 squares of the map, not one (Setup; RULINGS, "New harvest squares"). This table bought 126 one-square squares in all, 93 of them in these years, about three times what the board holds as 2 × 2 harvest squares (about 8 on the strip below the Wall, 27 in the sea, 47 on the Warlord's land), and the crown's income in these years rested on them. The land bought before Year 9 re-places cleanly, so the game was cut at the Year 9 marker (`tools/replace_land.py --until 9`) and Years 9–14 are replayed with the real rule from the end of Year 8 (`design/harvest-replays.md`, option 1). Years 1–8 stand exactly as played. (Year 10 also re-places, but it falls mid-chapter, so the diaries wouldn't break cleanly.)

**What's here** (moved out of the live record; nothing was deleted):

- `game-years1-14.py`: the whole script as it stood, Years 1–14, with `LAND_BLOCK = 1` and the old title, subtitle, result and epilogue.
- `log-year9/` … `log-year14/`: the prompts and replies, 140–215.
- `bids-y11.json`; `year9.json` … `year14.json` (the state snapshots).
- `talk-years9-14.jsonl`: the table talk from Year 9 on (talk index 185 onward); `seen-end-of-year14.json`.
- `narration-years9-14.md`, `log-years9-14.md`, `agent-ids-chapters5-7.md`: Chapters 5–7 of each.
- `diaries-years9-14.md`: every diary's `## Years 9–10`, `## Years 11–12` and `## Years 13–14` sections.
- `ledger-end-of-year14.md`, `direction-end-of-year14.md` (the brief's last version, Chapters 6–7), and copies of `narration`, `log`, `agent-ids` as they stood at the end.
- `handoff-chapter-5.md`, `handoff-chapter-6.md`, `handoff-chapter-7.md` and `storyteller-5-notes.md` … `storyteller-7-notes.md`.

The Chapter 5 brief used in this take wasn't kept as a file; its text is in every launch prompt of `log-year9/` (for example `140-silke-prompt.md`), and `seed.md` describes every version.

**The live record** was restored to the end of Year 8: `game.py` runs to the same state as `state/year8.json` (re-saved with the re-placed land), `talk.jsonl` stops at index 184, `seen.json` has everyone at 185, and the ledger was cut back to the end of Year 8 by hand, with its land references corrected to the new corners.
