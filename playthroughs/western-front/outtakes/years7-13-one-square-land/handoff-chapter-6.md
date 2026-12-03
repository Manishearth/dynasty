# Handoff before Chapter 6 (Years 10–11)

For the Chapter 6 Storyteller. Your chapter is **Years 10 and 11**. Read `handoff/chapter-0.md` first: its table notes, rulings, engine gaps, lessons and chapter rules all still hold. This file adds what has changed since.

Then read the five earlier Storytellers' hand-overs, `western-front-chapter-1.md` to `-5.md`, in `C:\Users\manishearth\AppData\Local\Claude-Data\claude_pzs8sxrjxfjjc\side-session-notes\local_6b292fcf-23cc-49f6-a633-5f25d82b9b3c\`. **Chapter 5's matters most:** it has the dry run of Year 10 and the newest tooling traps (mid-auction swaps before `resolve`, stale cards in `place` prompts, seen.json counts). After those, read `ledger.md` (the rulings section holds every precedent), `diaries/` and `log/year9/`.

## Where the game stands

Chapter 5, "Whoever Waits", closed at the end of Year 9, a one-year chapter because of context. `game.py` runs clean (418 entries), `state/year9.json` is saved, and the population is ×3.

| Seat | Player | Grain | Holds |
|---|---|---|---|
| 1 Emperor | Noah | 550 (the reserve) | |
| 2 Official | Clark | 40 | a Brush |
| 3 Gentry | Graham | 60 | |
| 4 Scholar | Silke | 70 | no land |
| 5 Silk | Reina | 357 | Customs House, Wooden Bowl; 38 squares; sells the Jars |
| 6 Rice | Rich | 258 | Brush, Customs House, Land Deed, Vase; **needs only a Jar** |
| 7 Wheat | Paddy | 65 | sells the Vases |

- The pile is at 1,100.
- The stock: Customs House 2 (Clark), Land Deed 3 (Graham), Brush 2 (Silke), Jar 4 (Reina), Wooden Bowl 3 (Rich), Vase 3 (Paddy).
- **Year 10's auctions need `--floor 3:LD`**: the Deed went unsold at 21, and Graham now sells it.
- **The jobs:**
  - Silke reads the card;
  - Graham pays the harvest and asks the rent;
  - Clark collects;
  - Noah sets the crown.

  Salaries of at least 5 each go to Clark and Silke.
- **Two players have climbed twice to the throne:** Graham (Years 5–6) and Noah (Year 9). Silke and Paddy each held it for a lot or two.
- **Works: 290 owed, in four projects:**
  - the Grand Canal in Provinces 4 and 5, two sections each, one project if built in the same year;
  - the Province 2 Irrigation System;
  - the Province 3 Reservoir;
  - the Marble Pagoda, alone.

  At one project a year, **the earliest survival ending is Year 13.** `briefs.py`'s endgame note will start showing once the game can end this year or next.

## This chapter's cards (for you, never the table)

- **Year 10: the third doubling,** to ×6, with a good harvest. Bare income is −140 for seats 2–7 and −260 for the crown, before land.
- **Year 11: the Wall Is Breached** (good harvest). Script it as `act()`s:
  - Provinces 1–3 pay 5 each for repairs, since a Wall stands above all three;
  - seats 4–7 (Silke, Reina, Rich, Paddy) each play their next personal disaster. Look up each seat's next number in `rules-digest.md`'s table, from what that seat has already played (Year 6 played #1 for seats 2, 4 and 6).

## The Harvest Pile (provisional, awaiting Manish)

Chapter 5's dry run of Year 10's harvest left the pile at −80, and Silke (a Scholar with no land, so −140 income and no realia to sell) at −70 in debt.

**The Director's provisional reading:** the Gentry pays every harvest in full, and `pile` goes below zero. The shortfall is the pile's own debt, repaid by whatever flows in later.
- File it as a public `event` at the harvest: the bags in the Pile ran out, and the shortfall is owed by the Pile, as a provisional Storyteller's reading.
- Add it to `ledger.md`'s rulings, marked provisional.
- **Side effect:** the engine's displaced-player draw takes `max(0, pile)`, so a seat change while the pile is negative pays the displaced player nothing. **If a seat change comes while the pile is below zero, stop before scripting it, and tell me.**

**Silke in debt:**
- she can't bid, buy, trade, give grain, fund works or change seats, and every bag she receives pays the debt first;
- her salary from the crown goes to the debt;
- it's a cause for revolt. Run revolt and Chaos by `rules-digest.md` (§16), and tell me at once if one is called.

## A trace from Chapter 5's rollback

Chapter 5's Storyteller started Year 10 and then undid it. Silke's agent had turned the card, and her Year 9 diary, filed word for word, mentions a card that "doubles the mouths". She turns that same card first thing in Year 10, so nothing changes in play. Don't refer to it, and don't correct it. The Director has noted it for Manish.

## Steering this chapter (logged in `seed.md`)

- **New actor's notes**, already in `ledger.md`, for the four who moved in Year 9: Noah, Silke, Graham and Paddy. Launch every player fresh.
- **One Storyteller's tip, to Noah, in his Year 10 `crown` prompt.** File it as a public `note --to Noah` before you build the prompt, and log it in `ledger.md`. Word for word:

  > Storyteller's tip: 290 of the works are owed, in four projects: the canals in Provinces 4 and 5 (one project if built in the same year), the Province 2 Irrigation System, the Province 3 Reservoir, and the Marble Pagoda, which goes up in a year when nothing else does. At one project a year, the game can end in survival in Year 13 at the earliest.

  No other tips this chapter.
- **Nothing else.** Debt, revolt, rent and land are the players' own. If the table collapses, let it, and tell me.

## Context

Year 9 alone took about 300k (seven launches and three mid-auction climbs).
- Stay on `run.py --quiet`.
- Send one batched auction prompt per bidder, with `--short` follow-ups.
- Script each lot as soon as its squares are known.
- **If you pass 450k during Year 10, close the chapter at the end of Year 10** and tell me. A one-year chapter is fine.

## Closing the chapter

As in `chapter-0.md`:
- `diary --years "Years 10–11"`, or `"Year 10"` if you close early;
- the year snapshots;
- the `# ===== CHAPTER 6: <title>` marker above Year 10.

Report to the Director at the end of each year, at the end of the chapter, and when something needs a decision.
