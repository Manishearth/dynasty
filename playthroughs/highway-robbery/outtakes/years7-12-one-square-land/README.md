# Years 7–12 with one-square land (set aside)

The game's first Years 7–12 (log 104–210): Chapters 4 ("A Grain Past Careful"), 5 ("Two Scrolls in the Sand") and 6 ("Grain Doesn't Sit in a Chair"), which ended in survival in Year 12, when Rob was acclaimed Emperor in a revolt called on Paddy's debt and built the Province 3 Reservoir at once.

**Why:** on 2026-11-18 Manish found that a harvest square in the original box covers 2 × 2 squares of the map, not one (Setup; RULINGS, "New harvest squares"). This table bought 81 one-square squares, 69 of them in these years, against room for about 8 harvest squares on the strip below the Wall, 27 in the sea and 47 on the Warlord's land, and the incomes of the ×4 years rested on them. The land bought before Year 7 re-places cleanly, so the game was cut at Year 7 (`tools/replace_land.py --until 7`), a chapter boundary, and Years 7–12 are replayed with the real rule from the end of Year 6 (`design/harvest-replays.md`, option 1). Years 1–6 stand exactly as played.

**What's here** (moved out of the live record; nothing was deleted):

- `game-years1-12.py`: the whole script as it stood, Years 1–12, with `LAND_BLOCK = 1` and the old title, subtitle, result and epilogue.
- `log-year7/` … `log-year12/`: the prompts and replies, 104–210.
- `bids-y7.json` … `bids-y11.json`; `year7.json` … `year12.json` (the state snapshots).
- `talk-years7-12.jsonl`: the table talk from Year 7 on (talk index 149 onward); `seen-end-of-year12.json`.
- `narration-years7-12.md`, `log-years7-12.md`, `agent-ids-chapters4-6.md`: Chapters 4–6 of each.
- `diaries-years7-12.md`: every diary's `## Years 7–8`, `## Years 9–10` and `## Years 11–12` sections.
- `ledger-end-of-year12.md` (trimmed before Chapter 6, as it stood at the end), `REPORT-end-of-year12.md`, and copies of `narration`, `log`, `agent-ids` as they stood at the end.
- `handoff-chapter-3.md`, `handoff-chapter-4.md`, `handoff-chapter-5.md`: the handoffs written for Chapters 4, 5 and 6.

The ledger as it stood at the end of Year 6 was never committed. It was rebuilt from the character entries in the Year 7 launch prompts (`log-year7/104`–`110`), which carried it, and the rulings up to log 103.

**The live record** was restored to the end of Year 6: `game.py` runs to the same state as `state/year6.json` (re-saved with the re-placed land: 12 squares, 3 still over the square first bought, 9 moved), `talk.jsonl` stops at index 148, `seen.json` has everyone at 148, the diaries stop at `## Years 5–6`, and the ledger's land references name the new corners. The steering of the first take stays in `seed.md`'s log, above the replay section.
