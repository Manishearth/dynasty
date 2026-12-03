# Handoff before Chapter 4 (Years 7–8)

For the Chapter 4 Storyteller. Your chapter is **Years 7 and 8**. Read `handoff/chapter-0.md` first: its table notes, rulings, engine gaps, lessons and chapter rules all still hold. This file adds what has changed since.

Then read the three earlier Storytellers' hand-overs, in `C:\Users\manishearth\AppData\Local\Claude-Data\claude_pzs8sxrjxfjjc\side-session-notes\local_6b292fcf-23cc-49f6-a633-5f25d82b9b3c\`: `western-front-chapter-1.md`, `-2.md` and `-3.md`. Between them they cover:
- seats against player ids in `game.py`;
- en dashes in Bash;
- how a seat change places pieces in a new province (`swap(..., at=...)` and `place --dry`);
- how to regenerate a prompt after a late event.

After those, read `ledger.md` (its rulings section holds every precedent), `diaries/` and `log/year6/`.

## Where the game stands

Chapter 3, "One Rung at a Time", is closed. `game.py` runs clean to the end of Year 6, `state/year6.json` is saved, and the population is ×2.

**The arc's climb has happened.** Graham went from Wheat Peasant to Scholar in Year 5, and on to Emperor in Year 6. In the same Year 6 auction Paddy climbed twice, from Rice to Official to the throne, and lost it one lot later to Graham.

| Seat | Player | Grain | Holds |
|---|---|---|---|
| 1 Emperor | Graham | 249.5 (the reserve) | |
| 2 Official | Clark | 70 | |
| 3 Gentry | Reina | 43.5 | land G9, G10 |
| 4 Scholar | Paddy | 65 | |
| 5 Silk | Silke | 81 | Customs House, Land Deed, Brush; needs a Bowl and a Vase |
| 6 Rice | Rich | 65.5 | |
| 7 Wheat | Noah | 88 | a Brush |

- The pile is at 1,837.5.
- The stock is Customs House 3, Land Deed 3, Brush 2, Jar 4, Bowl 4, Vase 4. No lot went unsold, so there's no `--floor` in Year 7.
- **The jobs, from Year 7:**
  - Paddy (Scholar) reads the card;
  - Reina (Gentry) pays the harvest and asks the rent;
  - Clark (Official) collects;
  - Graham sets the crown.

  Salaries of at least 5 each go to Clark and Paddy.
- **Works: 690 owed, in five projects** (one project a year, and any number of sections of one work counts as one):
  - the Wall: four links each above Provinces 1 and 2 (Province 3's four are built, so its strip is open);
  - the Grand Canal: two sections each in Provinces 4, 5 and 6 (the Winter Palace stands, so they may start);
  - the Province 2 Irrigation System;
  - the Province 3 Reservoir;
  - the Marble Pagoda, only in a year when nothing else is built.

  **So the earliest survival ending is Year 11.**
- Province 4 still has no free square of new land.

## This chapter's cards (for you, never the table)

- **Year 7: Heaven Has Favourites.** A good harvest for Provinces 2, 4 and 5 (Clark, Paddy, Silke), and a bad one for 1, 3, 6 and 7 (Graham, Reina, Rich, Noah). At ×2 the bad seats run at −30 bare before land and works, and the crown at −70. Watch for debt.
- **Year 8: growth by half** (a good harvest), population ×3. Every seat's consumption rises by half. Keep land on offer every year.
- Neither card has any extra effect to script.

## Steering this chapter (logged in `seed.md`)

- **New actor's notes**, already in `ledger.md`, for the five who changed seats:
  - Graham: the quiet peasant on the throne, who counts what each work costs;
  - Clark: deposed, back at the Official's desk, and his price has gone up;
  - Paddy: Emperor for one lot, now the Scholar;
  - Rich: fallen to the Rice field;
  - Noah: honest, in the Wheat field, selling the Vases.

  Silke and Reina are unchanged. Launch every player fresh.
- **One Storyteller's tip, to Graham, in his Year 7 `crown` prompt.** File it as a public `note --to Graham` before you build the prompt, and log it in `ledger.md`. Word for word:

  > Storyteller's tip: 690 of the works are owed, in five projects: the Wall above Provinces 1 and 2, the canals in 4, 5 and 6, the Province 2 Irrigation System, the Province 3 Reservoir, and the Marble Pagoda, which must go up in a year when nothing else does. At one project a year, the game can end in survival in Year 11 at the earliest.

  It's all public rules and board. No other tips this chapter.
- **Nothing else.** The players' choices are theirs.

## Lessons from Chapter 3

- **No hand-added lines in prompts.** Prompt 105 carried one, telling Graham about his new job. If a prompt is missing something a player needs, file it as an `event` or `note` *before* building the prompt, so that the prompt carries it.
- **Seat changes are expensive in context.** Year 6's three seat changes took about 240k, and Chapter 3 ended at 561k. Keep catch-ups to the `briefs.py` output, and stay on `run.py --quiet`. If you pass 450k in Year 7, close the chapter at the end of Year 7 and tell me.
- **Player agents using tools.** Two completion notices showed a player agent making two tool calls. Use the replies as given, as before. Don't read any transcript. If a reply shows knowledge the table couldn't have, such as the deck, tell me at once.

## Closing the chapter

As in `chapter-0.md`, with `diary --years "Years 7–8"`, the `year7` and `year8` snapshots, and the `# ===== CHAPTER 4: <title>` marker above Year 7. Report to the Director at the end of each year, at the end of the chapter, and when something needs a decision.
