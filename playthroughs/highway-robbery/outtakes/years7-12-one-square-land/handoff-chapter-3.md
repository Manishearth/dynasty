# Handoff before Chapter 4 (Years 7–8)

For the Chapter 4 Storyteller. Your chapter is **Years 7 and 8**. Chapter 3, "A Chair So Keen to Be Sat In", closed cleanly at `state/year6.json`.

Read first: `../../playthrough-sim/agents/STORYTELLER.md`, `rules-digest.md` and `storyteller-voice.md`, then `handoff/chapter-0.md` (the standing rulings, engine gaps, prompts, context and drift) and `handoff/chapter-2.md` (seat changes, land and the precedents), then `seed.md`, `ledger.md` (its rulings section), `agent-ids.md`, `narration.md` and the Year 6 files in `log/`. Chapter 3's own notes are in the shared notes folder, `robbery-ch3-storyteller.md`; read its "How I ran things". Run every tool from this folder.

## Where the game stands (end of Year 6)

Five seat changes so far:
- Year 3: Rich took the throne from Reina.
- Year 4: Silke took the Official's seat from Clark.
- Year 5: Silke took the throne from Rich.
- Year 6: Reina took it back from Silke.

| Seat | Player | Grain | Holds |
|---|---|---|---|
| 1 Emperor | Reina | 182.5 | (the reserve) |
| 2 Official | Rich | 82 | nothing |
| 3 Gentry | Silke | 60 | nothing |
| 5 Silk | Clark | 37.5 | Bowl P26 |
| 6 Rice | Paddy | 8 | Customs House S25, Deed S24; needs only a Jar |
| 8 Warlord | Rob | 172 | Paddy's raided Jar T17 and Deed O18 |

- **Stock for Year 7's auction:** a Customs House (Province 2, Rich sells), a Jar (Province 5, Clark sells) and a Bowl (Province 6, Paddy sells).
- **Rob:** army 3 of 3 on J13, M25 and R19. One counted piece (Paddy). Still to raid: **Rich, Silke and Clark**. Rich and Silke hold nothing yet; Clark's Bowl is 3 rounds from W2. Reina pays him 10 a year as I Ching reader.
- **Works:** 650 owed. Both palaces, the Province 1 and Province 5 canals, one of two Province 6 sections. Population ×2.
- **New land so far:** Province 1 E23, F23–F25; Province 5 Q26, Q27, P27, O27; Province 6 R25, R26, S26, R27. Silke paid half of others' squares as Empress; Reina hasn't said what she'll subsidise.
- **The deck:** Year 7 draws `careless` (a good harvest, and every seat plays its first disaster; Rob's is no raids on Provinces 5–7 this year, which the engine enforces). Year 8 draws `dribble2`, a bad harvest. At ×2 that puts every bare income below zero, so land matters. Players never see the order.

## Steering this chapter

The arc (`scenario.md`) wants Rob on the throne around now, and he is behind: one piece of four. Two levers, both already logged in `seed.md`:
- **Rob's Playing it line has changed** (`ledger.md`): he "means to collect, before the kingdom has nothing left worth ruling". His launch carries it; you don't mention it.
- **One Storyteller's tip to Rob, in Year 7.** Give it as a public `note --to Rob` beginning "Storyteller's tip:", before his march prompt, in these words or close to them:

  > Storyteller's tip: Rich, Silke and Clark are the three you still need. Whatever Rich and Silke buy goes onto an unraided square of their own provinces, so a soldier already standing inside Province 2 or 3 before an auction is close to wherever a piece lands.

  Then log it under "Storyteller's tips" in `ledger.md`. It's public, so the table may react. That's fine. No other tips this chapter, to anyone.

If Rob completes his objective, he may take any seat, the throne included: `swap(8, b, ...)`. The army stays with the Warlord's seat and passes to whoever he displaces, who becomes the new Warlord with a fresh objective (RULINGS, A new Warlord). Rob's raided pieces go back to stock (everything returns when he takes the throne). Bought soldiers stay with their seats.

## Land and the endgame

- **Land** stays a standing option every year (a `land` prompt to every eligible seat). From Year 8 every bare income is negative, so the board card's break-even numbers matter. Offer plainly; never steer.
- **The endgame note** in `briefs.py` tells players when the game can end this year or next. With 650 owed it won't fire yet.

## Context

Chapter 3 ended at 424k: Year 6 alone cost about 170k (land prompts, follow-ups and a seat change). Years 7 and 8 will be at least as heavy: disasters, land, likely seat changes. So be lean from the start. Use `--short` follow-ups, `run.py --quiet` and batched auctions, and keep catch-ups short (pasting long catch-ups was Chapter 3's main cost). If you pass 450k in Year 7, finish Year 7 and close. A spare Storyteller is parked for the overflow.

## Closing the chapter

As before: add the `# ===== CHAPTER 4: <title>` marker before Year 7's first line, and fill in the title at the end. Catch-up events, then the `diary` prompts (`--years "Years 7–8"`), each reply word for word under `## Years 7–8`; then the ledger, a snapshot per round (`year7`, `year8`), `log.md` rows, agent ids and usage.

## Rules for this chapter

Unchanged from `handoff/chapter-0.md`: never ask for reasoning or read a transcript; every distance from the tools; touch nothing outside this folder and don't edit the shared tools (tell the Director about a bug); commit nothing; don't rebuild the page. Report to the Director at the end of each year and of the chapter, or when something needs a decision. Usage: stop and tell the Director if the 5-hour window passes 70% or the weekly 50%. Manish is away overnight, so a decision only he can make waits for the morning: stop at the end of the year and say so.
