# Handoff before Chapter 5 (Years 9–10)

For the Chapter 5 Storyteller. Your chapter is **Years 9 and 10**. Chapter 4, "A Grain Past Careful", closed cleanly at `state/year8.json`.

Read first: `../../playthrough-sim/agents/STORYTELLER.md`, `rules-digest.md` and `storyteller-voice.md`, then `handoff/chapter-0.md` (the standing rulings, engine gaps, prompts, context and drift), `handoff/chapter-2.md` (seat changes, land and precedents) and `handoff/chapter-3.md` (how Rob's objective and a Warlord seat change work), then `seed.md`, `ledger.md` (its rulings section), `agent-ids.md`, `narration.md` and the Year 8 files in `log/`. Chapter 4's own notes are in the shared notes folder, `robbery-ch4-storyteller.md`; read its "How I ran things". Run every tool from this folder.

## Where the game stands (end of Year 8)

Seven seat changes so far. The latest, in Year 8, was Paddy taking the Gentry's seat from Silke.

| Seat | Player | Grain | Holds |
|---|---|---|---|
| 1 Emperor | Reina | 140.5 | (the reserve) |
| 2 Official | Rich | 59 | Bowl G16; needs a Deed and a Jar |
| 3 Gentry | Paddy | 131 | Customs House M9, Jar M10; needs only a Bowl, and his set can take the throne |
| 5 Silk | Clark | 172 | Bowl P26, Customs House P23; needs only a Deed |
| 6 Rice | Silke | 60 | nothing |
| 8 Warlord | Rob | 192 | Paddy's raided Jar T17 and Deed O18 |

- **Year 9's only lot** is a Land Deed (Province 3's stock, so Paddy sells it). Clark needs it for his set; Rich and Silke want one too.
- **Rob:** W1 H15 is 1 round from Rich's Bowl, W2 O23 1 round from Clark's Customs House, W3 P21 2 rounds from it. One counted piece; still to raid **Rich, Clark and Silke**. Silke holds nothing.
- **Works:** 580 owed. All canals and the Province 2 Irrigation System are built (+10 to Rich from Year 9). No Wall link yet, so Provinces 2 and 3 can't buy land.
- **Land:** Province 5 has 16 sea squares, Province 6 10, Province 1 8.
- **The deck:** Year 9 draws `double2`. The population doubles to ×4, so every bare income is about −60 for a province and −140 for the crown, before land and works. Year 10 is `double3`, still ×4. Players never see the order. Expect debts: Rich and Paddy have no land, and the crown has 140.5. Debt follows Note 7 (sell realia back at 2, then owe the pile; no bids, trades or seat changes in debt), and debt is a cause for revolt. Run a revolt or Chaos by the rules digest if the table calls one.

## Steering this chapter

- **One public Storyteller's tip to Rob, in Year 9,** before his march prompt. File it as a `note` **with no `--to`** (with `--to` only Rob would see it), beginning "Storyteller's tip:", in these words or close to them:

  > Storyteller's tip: the Jar and the Deed on your desert are yours to sell. The Warlord may sell raided realia privately, to anyone, and keeps the whole price, and the buyer places it at once on a square of their own province.

  This is RULINGS ("Readings the playthroughs rely on"), and it's true for everyone. Log it under "Storyteller's tips" in `ledger.md`. Don't add to it, and don't suggest what Rob might do next; whatever he or the table makes of it is theirs.
- **A sale of a raided piece** is a private trade: `give(8's player, buyer, code, at)` plus the grain as `act(..., deal=True)`, nothing to the pile. A piece Rob later raids back from its buyer counts as a raid on that buyer.
- No other tips this chapter. The actor's notes are unchanged.

## If Rob completes his objective

He may take any seat, the throne included: `swap(8, b, ...)`. Everything he holds goes back to stock when he takes the throne. The army stays with the Warlord's seat and passes to the player he displaces, who becomes the new Warlord with a fresh objective. Bought soldiers stay with their seats. Prompt the new Warlord with a short `free` turn so they know what they now hold.

## Length

The game doesn't stop at Year 10 because the plan said "about ten years". It goes on until every owed work is built or the table gives up (collapse). A parked spare takes Chapter 6. Close your chapter normally at the end of Year 10. If the game ends inside your chapter (all works built, or a collapse the table agrees to), stop there, close as usual, and tell the Director.

## The endgame note

`briefs.py` tells players when the game can end this year or next. With 580 owed it may not fire yet; if it does, send it as printed.

## Context

Chapter 4 ended at 417k, and the main cost was each prompt's "since your last turn" backlog. ×4 years will bring debts, land prompts and maybe a seat change or a revolt. So be lean from the start: `--short` follow-ups, `run.py --quiet`, batched auctions, short catch-ups. If you pass 450k in Year 9, finish Year 9 and close the chapter there; the spare takes it from Year 10.

## Closing the chapter

As before: add the `# ===== CHAPTER 5: <title>` marker before Year 9's first line, and fill in the title at the end. Catch-up events, then the `diary` prompts (`--years "Years 9–10"`), each reply word for word under `## Years 9–10`; then the ledger, a snapshot per round (`year9`, `year10`), `log.md` rows, agent ids and usage.

## Rules for this chapter

Unchanged from `handoff/chapter-0.md`: never ask for reasoning or read a transcript; every distance from the tools; touch nothing outside this folder and don't edit the shared tools (tell the Director about a bug); commit nothing; don't rebuild the page. Report to the Director at the end of each year and of the chapter, or when something needs a decision. Usage: stop and tell the Director if the 5-hour window passes 70% or the weekly 50%. If something needs Manish's decision, finish the year, stop and tell the Director.
