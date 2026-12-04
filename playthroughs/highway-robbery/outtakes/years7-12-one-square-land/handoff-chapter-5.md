# Handoff before Chapter 6 (Years 11–12)

For the Chapter 6 Storyteller. Your chapter is **Years 11 and 12**. Chapter 5, "Two Scrolls in the Sand", closed cleanly at `state/year10.json`.

Read first: `../../playthrough-sim/agents/STORYTELLER.md`, `rules-digest.md` and `storyteller-voice.md`, then `handoff/chapter-0.md` (the standing rulings, engine gaps, prompts, context and drift) and `handoff/chapter-4.md` (×4 debts, a sale of raided realia, a Warlord seat change, length), then `seed.md`, `ledger.md` (its rulings section), `agent-ids.md`, `narration.md` and the Year 10 files in `log/`. Chapter 5's own notes are in the shared notes folder, `robbery-ch5-storyteller.md`; read its "How I ran things", especially the player-id trap in `act()` deltas. Run every tool from this folder.

## Where the game stands (end of Year 10)

Eight seat changes so far; none in Year 10.

| Seat | Player | Drew | Grain | Holds |
|---|---|---|---|---|
| 1 Emperor | Reina | Emperor | 52 | (the reserve) |
| 2 Official | Clark | Official | 191.5 | Bowl J16; needs a Deed and a Jar (Rob took his Deed) |
| 3 Gentry | Paddy | Rice | 53.5 | Customs House M9, Jar M10; needs only a Bowl |
| 5 Silk | Rich | Gentry | 121 | Customs House L25, Bowl P26; needs only a Deed |
| 6 Rice | Silke | Silk | 164.5 | nothing; needs a Customs House, a Deed and a Jar |
| 8 Warlord | Rob | Warlord | 157 | raided Jar T17, Deeds O18 and M15 |

- **No stock is left anywhere.** Unless a seat change returns pieces, each year's auction step is a free turn per seat (precedent, Year 3). Pieces change hands only by private trade. Both Land Deeds and one of the two Jars are on Rob's desert; the other Jar is Paddy's.
- **Rob:** two counted pieces (Paddy, Clark). Still to raid: **Rich and Silke**. W2 on M24 is 1 round from Rich's Customs House L25; W1 J14, W3 P22. Reina pays him 20 a year as reader, with a whisper that it stays 20 while no Scroll leaves the desert except to her. He refused Clark's 60 and 100.
- **Works:** 400 owed: the Great Wall above Provinces 2 and 3 (320, 4 links each) and the Province 3 Reservoir (80). One project a year, so **the earliest end is Year 12**. A Wall above Province 2 or 3 also opens that province's strip for land.
- **The crown:** reserve 52, at ×4. Debt follows Note 7 and is a cause for revolt.
- **The deck:** Year 11 draws `utility` (an average harvest; 2 from every province to the Emperor, plus 2 more from each with a work, an `act()`), Year 12 `blight` (average). Both at ×4. Players never see the order.

## Steering this chapter

- **Rob's Playing it line** adds: "He's no hoarder: grain and spoils are only tools to him, and the throne is the one thing he means to keep." His launch carries it; you don't mention it.
- **One public Storyteller's tip to Silke, in Year 11,** before her first decision that year. File it as a `note` **with no `--to`**, beginning "Storyteller's tip:", in these words or close to them:

  > Storyteller's tip: there's no stock left, so every piece now changes hands by private trade. Both Land Deeds and one of the two Jars stand on Rob's desert, and he may sell them; Paddy holds the other Jar.

  Log it under "Storyteller's tips" in `ledger.md`. No other tips, to anyone.
- **A sale of a raided piece** is a private trade: `give(rob_pid, buyer_pid, code, at)` plus the grain as `act(..., deal=True)`, nothing to the pile. The buyer places it at once on a square of their own province (not new land).

## If Rob completes his objective

He may take any seat, the throne included: `swap(8, b, ...)`. Everything he holds goes back to stock when he takes the throne, so the next auction has lots again. The army stays with the Warlord's seat and passes to the player he displaces, who becomes the new Warlord with a fresh objective. Bought soldiers stay with their seats. Give the new Warlord a short `free` turn so they know what they hold. Then Rob runs the crown: tax, works, salaries, land. He may be as mean a ruler as he likes; never steer him.

## The endgame

- **The tool bug:** `briefs.py`'s endgame line says "can end next year" a year early once the year's project is built. Send prompts as printed, then file a public `note` with the true earliest end, as Chapter 5 did. Don't edit the tool.
- **Survival:** the game ends the moment the last owed work is built. Players may refuse to let it end, or keep buying land that can't pay back; the endgame note covers that. Don't steer either way.
- **Collapse:** if the table gives up (or the crown can't build and the table agrees it's over), stop there, record it, and tell the Director.
- **Replays:** never replay a year on your own. If something seems to need one, finish the year and tell the Director (Manish decides).

## Length

If the game is still going at the end of Year 12, close your chapter normally; a parked spare takes Chapter 7. If it ends inside your chapter, close as usual and tell the Director.

## Context and the ledger

Chapter 5 ended at 460k: launches and the "since your last turn" backlog were the cost, and the diary prompts alone were about 25k. Every launch carries the player's whole ledger entry, and the entries now run to a dozen lines. **At your first round's end, trim each entry** to its Playing it line, the current seat, holdings and grain, standing promises and grudges, and a best line. Keep the rest as one line per year at most. Then stay lean: `--short` follow-ups, `run.py --quiet`, short catch-ups. If you pass 450k in Year 11, finish Year 11 and close.

## Closing the chapter

As before: add the `# ===== CHAPTER 6: <title>` marker before Year 11's first line, and fill in the title at the end. Catch-up events, then the `diary` prompts (`--years "Years 11–12"`, run from a .py script, since the en dash breaks Bash), each reply word for word under `## Years 11–12`; then the ledger, a snapshot per round (`year11`, `year12`), `log.md` rows, agent ids and usage.

## Rules for this chapter

Unchanged from `handoff/chapter-0.md`: never ask for reasoning or read a transcript; every distance from the tools; touch nothing outside this folder and don't edit the shared tools (tell the Director about a bug); commit nothing; don't rebuild the page. Report to the Director at the end of each year and of the chapter, or when something needs a decision. Usage: stop and tell the Director if the 5-hour window passes 70% or the weekly 50%. If something needs Manish's decision, finish the year, stop and tell the Director.
