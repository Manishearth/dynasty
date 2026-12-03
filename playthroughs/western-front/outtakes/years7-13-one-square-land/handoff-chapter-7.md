# Handoff before Chapter 7 (Years 12–13), the last chapter

For the Chapter 7 Storyteller. Your chapter is **Years 12 and 13**, and the game should end in it. Read `handoff/chapter-0.md` first: its table notes, rulings, engine gaps, lessons and chapter rules all still hold. This file adds what has changed since.

Then read the six earlier Storytellers' hand-overs, `western-front-chapter-1.md` to `-6.md`, in `C:\Users\manishearth\AppData\Local\Claude-Data\claude_pzs8sxrjxfjjc\side-session-notes\local_6b292fcf-23cc-49f6-a633-5f25d82b9b3c\`. Chapter 6's matters most: it has the Pile reading, the stale land line (`cut.py`) and the endgame note. After those, read `ledger.md` (the rulings section holds every precedent), `diaries/` and `log/year11/`.

## Where the game stands

Chapter 6, "The Price Rises with the Chair", is closed at the end of Year 11. `game.py` runs clean (525 entries), and `state/year11.json` is saved. The population is ×6, and no population cards are left.

| Seat | Player | Grain | Holds |
|---|---|---|---|
| 1 Emperor | Rich | 784 (the reserve) | |
| 2 Official | Clark | 177 | a Brush |
| 3 Gentry | Noah | 60 | sells the Deeds |
| 4 Scholar | Silke | 10 | sells the Brush |
| 5 Silk | Graham | 607 | **a complete Silk set, held**; 57 squares; sells the Jars |
| 6 Rice | Reina | 336.5 | a Vase |
| 7 Wheat | Paddy | 463.5 | a Customs House |

- The Pile is at 62. The **provisional Pile reading** still stands: pay in full, let it go below zero, and pay a displaced player's 60 draw in full too (`ledger.md`).
- The stock: check it with the engine. No lot went unsold, so there's no `--floor` in Year 12.
- **The jobs:**
  - Silke reads the card;
  - Noah pays the harvest and asks the rent;
  - Clark collects;
  - Rich sets the crown.

  Salaries of at least 5 each go to Clark and Silke.
- **Works: 50 owed, in two projects:**
  - the Province 2 Irrigation System, 30, negotiated with Clark. **The crown may build it alone if it pays the whole cost** (R: The crown may build a negotiated work alone);
  - the Marble Pagoda, 20, the crown's, built only in a year when nothing else is.

  **So the earliest ending is Year 13:** one in Year 12 and the other in Year 13. The game ends the moment the last work is built, in the Public Works step, before the auction (§18).
- **Graham holds a complete Silk set.** He may replace the Official, the Gentry, the Scholar or another peasant whenever a set is checked: when asked after a lot, or at the year's end. Never the Emperor directly. Ask him at the same points as before. Don't prompt him beyond the usual "change places or hold".

## This chapter's cards (for you, never the table)

- **Year 12: double1.** The population is already capped at ×6, so the engine treats it as a good harvest. There's nothing else to script.
- **Year 13: Rain and Flood.** Good for Provinces 1, 3, 6 and 7 (Rich, Noah, Reina, Paddy); bad for 2, 4 and 5 (Clark, Silke, Graham). There's nothing else to script.
- Watch Silke, a landless Scholar with 10 grain: her harvest at ×6 is −140, so she'll be in debt again unless her salary covers it.

## The endgame note in `briefs.py`

- **Year 12, before the works step:** two projects are owed, and "the game can end next year" is correct. Send it as printed.
- **Year 12, after the works step:** if one work is left, the note says "the game can end this year", but this year's works step is over, so it really means Year 13. Strip that line from prompts with `cut.py`, as Chapter 6 did, and log each cut in `log/year12/notes.md`.
- **Year 13, before the works step:** "this year" is correct. Send it as printed.

The tool fix is noted for the main session; don't edit `briefs.py`.

## Steering this chapter (logged in `seed.md`)

- **New actor's notes**, already in `ledger.md`, for Rich (Emperor), Reina (Rice) and Graham (holding his set). The others are unchanged. Launch every player fresh.
- **No tips.** Let the ending happen as the table plays it.
- **If the table refuses to end it**, for example if a crown declines to build the last work, let it play, and tell me. Don't push. If a year needs replaying, that's Manish's call through me.

## The end

When the last work is built, the game is over: the auction and the rest of that year don't happen.

1. File the closing catch-up as `event`s, and say plainly that the game has ended in survival.
2. Send each player `diary --years "Years 12–13"` (or `"Year 12"` if it ran short), then run `seen all`. File the entries word for word.
3. Bring the ledger up to date, take the `year12` and `year13` snapshots, and add the `log.md` rows, the agent ids and the narration. Put the `# ===== CHAPTER 7: <title>` marker above Year 12.
4. **Don't write the result, the subtitle or `export()`.** Those are the Director's. Report to me once, with the final seats and grain.

**Context:** Chapter 6 ended at 610k. If you pass 450k in Year 12, close at the end of Year 12 and tell me. Report to the Director at the end of each year, at the end of the chapter, and when something needs a decision. My message allowance is nearly used up for the night, so keep the reports to those.
