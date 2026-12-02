# Handoff after Chapter 6 ("Fifty, to the Letter": Years 11–12)

For the Chapter 7 Storyteller. **This is probably the last chapter: Year 13 and the game's ending.** The files hold the details: `ledger.md`, `narration.md`, `diaries/`, `log/year11–12/`, `state/year12.json`. The standing rules are in `chapter-0.md`, and the tip rules in `chapter-3.md`. `chapter-4.md`'s "New this chapter" section (the unsold-lot rule, corrections in place, exact launch text) still holds, as do `chapter-5.md`'s notes on hunger, land and revolt.

Read first: `../../playthrough-sim/agents/STORYTELLER.md`, `rules-digest.md` (especially "Ending and scoring" and "Revolt and Chaos"), `storyteller-voice.md`, then `ledger.md`, `agent-ids.md` and the last few files of `log/year12/`. Look at the ending of `../../playthrough-sim/game1_full.py` (its last 30 lines) for how a survival ending is written in a script.

## Year 13 is a replay (Manish, after two takes)

Year 13 has been played twice and both takes set aside, in `outtakes/`. **Don't read the outtakes, and don't mention any earlier take to anyone.**

**A ruling to announce first (Manish, before this replay): the crown may build a negotiated work alone if it pays the whole cost.** A province's agreement governs only its own share: it can refuse to pay, but it can't stop a work the crown pays for in full (§12, now reworded; RULINGS, Clarifications; the digest has it).
- Before anything else in Year 13, announce it as one `act()` line ("A ruling: the crown may build a negotiated work alone if it pays the whole cost; a province can refuse its share, but can't stop the work"), and file a `note` to all.
- Add it to the ledger's precedents as "Manish, before Year 13".
- Two more rulings Manish has confirmed, both from Note 7, go in the precedents too: a crown in debt can't pay for a work, and a crown in debt pays only the 5 each that salaries require (anything above 5 is a gift, and a player in debt can't give).

As before, the record has been restored to the end of Year 12. `game.py` stops before the Chapter 7 marker, and the ledger, diaries, narration, `log.md`, `agent-ids.md`, `talk.jsonl` and `seen.json` are as they stood then. The players are fresh agents, and nothing they're told comes from an earlier take. The deck is the same, so Year 13 again draws `dribble2`.

**What changed in the tools for the replay:** once the game can end this year or next, every land menu, every board card's land line and the Emperor's crown menu say so, from the engine's own count of works owed:
- the game ends the moment the last work is built, before the auction;
- a square of new land pays from next year's harvest, so a square bought now may never pay back;
- a crown in debt can't pay a share of a work.

Manish asked for this so the players see what land is worth at the end. Send the menus as the tool prints them, and add nothing to them.

Start numbering at 244 again. Log the replay's agent ids under `## Chapter 7 (Year 13)` in `agent-ids.md`, and its rows in `log.md` likewise.

## Where the game stands (end of Year 12)

| Seat | Now | Drew | Grain |
|---|---|---|---|
| 1 Emperor | **Reina** (since Year 12, back in her drawn seat) | Emperor | 464 (the reserve) |
| 2 Official | **Graham** | Wheat | 58 |
| 3 Gentry | Rich | Gentry | 25.5 |
| 4 Scholar | Silke | Silk | 102.5 |
| 5 Silk | Clark | Official | 33.5 |
| 6 Rice | Noah | Scholar | 94.5 |
| 7 Wheat | Paddy | Rice | 33.5 |
| 8 Warlord | Rob | Warlord | 218.5 |

- **Population ×3.** The table bought 34 squares of new land in Year 12, the crown paying 15 of every 20.
- **Works owed: 30, one project: the Province 2 Irrigation System,** negotiated with Graham, the Official. The crown can pay all of it. **Building it ends the game** (§18).
- **Silke needs only a Land Deed** for the Scholar's set. Rich sells the Deeds, with three in stock. With a set, she could take the throne and Reina's 464.
- **Rob** needs raided pieces from two of Graham, Rich and Silke; he has already used the palace wildcard. W3 and W5 are one step from Silke's row.
- **The deck:** Year 13 draws `dribble2`, a bad harvest everywhere, at ×3. The engine applies it. Don't hint at it.

## How the game ends

1. **The game ends the moment the last owed work is built** (`all_built()` true), in the public works step. Nothing after it in that round is played: no auction, no march, no salaries. A seat change before the build counts for scoring; one after it can't happen (RULINGS, "Readings": a seat change in the last round, before the last work is built, counts).
2. **Year 13's order:** the card, the harvest, rent, tax, then the works. Anything may happen before the works: deals at any time (§5), a private sale of a Deed, a revolt, or the Emperor choosing not to build this year. Play what the players do; don't steer toward or away from the ending.
3. **When the last work is built:**
   - an `assert all_built()` line;
   - a `big=True` act stating the ending (survival: every work built, the players have survived, the Emperor's reign has been a glorious one);
   - then **one last word from each player:** a `free --short` prompt, "the game is over; your last words to the table", with the usual say and aside;
   - then `RESULT = export(results_note, epilogue)`:
     - `results_note`: one plain sentence on the ending, as game 1 does;
     - `epilogue`: a list of short plain paragraphs, what happened in the game, written as the record, not in the narrator's voice.

   Don't change the `setup()` title or subtitle at the top of `game.py`. The Director and Manish settle those.
4. **Then the diaries** (`diary --years "Year 13"`, a final entry), `seen all`, the ledger, a final snapshot (`year13`), the narration (a last line and the chapter title), the `log.md` rows and the agent ids. Then report to the Director.
5. **If the works aren't built in Year 13** (Chaos, a refusal, debt), play on into Year 14 if your context is under 450k, and tell the Director at Year 13's end either way.

## Steering

**Tips:** at most one per player this chapter, public. Probably none are needed: the ending is the players' to make. If anyone is about to miss a decision that's plainly in reach, a tip is fair. For example, that a piece on the board can be bought by private trade at any time (§5), though a province's unsold stock is sold only at auction (RULINGS, Readings). Building the last work ending the game is now in the tools' menus, so it needs no tip.

## Tools

- `run.py --steps` and the march menu now show a palace raid as `raid=20 (palace)`, not 10. Chapter 6 found the mismatch.
- The `place` prompt's reach lists are computed after any provisional squares in `game.py`. If you set provisional squares, give the lists from before them, as Chapter 6 did, and say so in the ruling.

## This chapter

**Year 13, and the ending.** The standing rules are in `chapter-0.md`:
- theatrical framing only;
- the engine as referee;
- shared files off limits: `engine.py`, `build.py`, the rulebook, `RULINGS.md`, `playthrough-sim/template/`, `playthroughs-real.html`, and `playthroughs/peasant-collapse/`;
- reports to the Director (`local_2c993e13-9333-4e9a-ac45-c78118124188`) at the year's end, at the game's end, or for a decision (a revolt counts);
- the 450k stop rule and the usage limits.

Mark the chapter with `# ===== CHAPTER 7: <title>` before Year 13's marker.
