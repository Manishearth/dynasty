# Handoff before Chapter 5 (Years 9–10)

For the Chapter 5 Storyteller. Your chapter is **Years 9 and 10**. Read `handoff/chapter-0.md` first: its table notes, rulings, engine gaps, lessons and chapter rules all still hold. This file adds what has changed since.

Then read the four earlier Storytellers' hand-overs, `western-front-chapter-1.md` to `-4.md`, in `C:\Users\manishearth\AppData\Local\Claude-Data\claude_pzs8sxrjxfjjc\side-session-notes\local_6b292fcf-23cc-49f6-a633-5f25d82b9b3c\`. They cover the tooling traps:
- seats against player ids;
- en dashes in Bash;
- `swap(..., at=...)` and `place --dry`;
- regenerating a prompt after a late event;
- scripting an unsold lot as a plain `act()`;
- the stale land line after a swap.

After those, read `ledger.md` (the rulings section holds every precedent), `diaries/` and `log/year8/`.

## Where the game stands

Chapter 4, "One Grain Over", is closed. `game.py` runs clean to the end of Year 8 (363 entries), `state/year8.json` is saved, and the population is ×3.

| Seat | Player | Grain | Holds |
|---|---|---|---|
| 1 Emperor | Graham | 0.5 (the reserve) | |
| 2 Official | Clark | 28.5 | a Brush |
| 3 Gentry | Silke | 257 | Customs House, Brush, Wooden Bowl, Vase; **needs only a Jar** |
| 4 Scholar | Paddy | 72.5 | |
| 5 Silk | Reina | 97 | a Wooden Bowl; she sells the Jars |
| 6 Rice | Rich | 95.5 | Brush, Customs House, Land Deed, Vase; **needs only a Jar** |
| 7 Wheat | Noah | 202 | Brush, Customs House, Land Deed, Jar; **needs only a Wooden Bowl** |

- The pile is at 1,747.
- The stock is Customs House 1, Land Deed 2, Brush 0, Jar 3 (Reina's), Bowl 2, Vase 2.
- **Year 9's auctions need `--floor 5:DJ`.** Reina's Jar went unsold at her 300 minimum, so this year it must go up at 2. This is the unsold-lot rule `scenario.md` tests.
- Two players need only that Jar:
  - Silke, as the Gentry, could take the throne with it;
  - Rich could take any seat but the throne.
- **The jobs:**
  - Paddy reads the card;
  - Silke pays the harvest and asks the rent;
  - Clark collects;
  - Graham sets the crown.

  Salaries of at least 5 each go to Clark and Paddy. Graham has twice needed a loan to pay them.
- **Works: 370 owed, in four projects.** The Wall is complete. Left:
  - the canals in 4, 5 and 6;
  - the Province 2 Irrigation System;
  - the Province 3 Reservoir;
  - the Marble Pagoda, alone.

  At one project a year, **the earliest survival ending is now Year 12.** The Year 7 tip said Year 11, which assumed the whole Wall in one year. If anyone at the table repeats "Year 11", file a plain `note` with the count.
- Province 4 still has no free square of new land.

## This chapter's cards (for you, never the table)

- **Year 9: a bad harvest** at ×3. Bare income is −70 for seats 2–7 and −130 for the crown, before works and land. The crown starts at 0.5.
- **Year 10: the third doubling,** to ×6, with a good harvest. Bare income is −140 for seats 2–7 and −260 for the crown, before land. **This is the year debts are likely:**
  - first the sale of placed realia back to the pile at 2 each;
  - then debt, which blocks bidding, buying, funding works and changing seats;
  - and it's a cause for revolt.

  Run revolt and Chaos by `rules-digest.md` (§16), and tell me at once if one is called.
- Neither card has any extra effect to script. Land stays on offer every year. The board card's break-even numbers matter most now.

## Steering this chapter (logged in `seed.md`)

- **New actor's notes**, already in `ledger.md`, for the two who swapped in Year 7:
  - Reina, now in the silk fields with the richest harvest and the last Jars;
  - Silke, a peasant in the landlord's chair, one set from the throne.

  The others are unchanged. Launch every player fresh.
- **One conditional tip.** If Year 9 ends with no work built, give it in Year 10's `crown` step, to Graham, or to whoever is Emperor then. File it as a public `note --to <Name>` before the `crown` prompt, and log it in `ledger.md`. Word for word:

  > Storyteller's tip: the Province 2 Irrigation System, the Province 3 Reservoir and the Province 4 canal are negotiated works. The crown and that province may split the cost any way they agree, up to the province paying all of it. The canals in 5 and 6 and the Pagoda are the crown's alone.

  If a work was built in Year 9, give no tip. No other tips this chapter.
- **Nothing else.** Rent, tax, land, debt and revolt are the players' own. If the table collapses, let it, and tell me.

## Lessons from Chapter 4

- **Send each prompt exactly as printed.** Pasting the printed text word for word into SendMessage is fine. The one sanctioned edit is dropping the stale automatic land line after a swap, and it must be logged.
- **Parallel land prompts** are fine. Conflicting squares go by seat order.
- **Context.** Year 7 took about 220k and Year 8 about 180k, and the chapter ended at 514k. If you pass 450k in Year 9, close the chapter at the end of Year 9 and tell me.

## Closing the chapter

As in `chapter-0.md`, with `diary --years "Years 9–10"`, the `year9` and `year10` snapshots, and the `# ===== CHAPTER 5: <title>` marker above Year 9. Report to the Director at the end of each year, at the end of the chapter, and when something needs a decision.
