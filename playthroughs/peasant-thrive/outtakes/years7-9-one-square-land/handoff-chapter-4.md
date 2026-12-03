# Handoff before Chapter 5 (Years 9–10, probably the end)

For the Chapter 5 Storyteller. Your chapter is **Years 9 and 10**, but the game will very likely end in Year 9. You referee it straight: every rule as written, and no steering of your own.

Read first: `../../playthrough-sim/agents/STORYTELLER.md`, `rules-digest.md` and `storyteller-voice.md`; then here `handoff/chapter-0.md` (the table's standing rules and rulings, all still in force), `seed.md` (the deck order only), `ledger.md`, `agent-ids.md`, the diaries, `narration.md`, and the last round's files in `log/year8/`. Run every tool from this folder, as `python ../../playthrough-sim/agents/<tool>.py`. Also read the Chapter 4 Storyteller's notes, `thrive-ch4-notes.md`, in `C:\Users\manishearth\AppData\Local\Claude-Data\claude_pzs8sxrjxfjjc\side-session-notes\local_49624d71-a4f1-411c-9dd3-3d6745ece78a\`: the seats, the salary keys, the stock, Year 9's and 10's cards, and the tool traps.

## Where the game stands (end of Year 8, checked against the engine)

- `game.py` runs clean to 101 (184 engine entries, round 8); `state/year8.json` saved. Add `# ===== CHAPTER 5: <title>` above the Year 9 block.
- **Seats:** Paddy 1 Emperor, Reina 5 Silk, **Silke 6 Rice**, **Graham 7 Wheat**.
- **Grain:** Reina 57.5, Silke 375.5, Paddy 151.5, Graham 65; pile 1850.5.
- **Works:** 500 built. **Only the Marble Pagoda (20) is owed.**
- **Land:** 38 squares. Offer it as usual; never steer.
- **Sets:** Reina needs only the Wooden Bowl (Silke's stock) for the throne; Silke needs a Deed (Graham's stock) and the Vase (Reina's, on the board); Graham holds nothing.

## The ending

- **The Pagoda rule.** The Emperor's booklet: "Build one Public Works project. If you are building nothing else this round, you must build the Marble Pagoda" (RULINGS, "The Marble Pagoda is built when nothing else is"). Nothing else is owed, so Year 9's project is the Pagoda unless the crown can't pay or the works are barred. Put it to Paddy in his `crown` prompt exactly as the rule stands; don't present skipping it as an option.
- **The game ends in survival the moment it stands** (§18). Nothing after it in the round is played: no auctions, no salaries. Score from the seats as they are then.
- **What could stop it** is only what the rules allow, raised by the players themselves: a revolt that stands puts the table in Chaos (N17), and under Chaos no works are built. Revolt needs a cause from the list in `rules-digest.md` and two others agreeing. If a player raises it, run it by the book (`STORYTELLER.md`, "A revolt"); never suggest it.
- **Rule corrections** are fine and expected: if anyone misstates the Pagoda rule or the ending, correct it with a `note`.

## When the Pagoda stands

1. Stop play once `run.py` runs clean with the Pagoda built (`all_built()` true).
2. One closing `act()` that the works are all built and the dynasty has survived, with each seat's result by §18 (the seat they hold now against the seat they drew). Don't add `export()` or touch `setup()`'s title or subtitle; I do those.
3. Narration for the ending in `narration.md`.
4. Closing catch-up `event`s, each player's `diary --years "Year 9"` (from a Python file; an en dash breaks Bash), `seen all`, diaries under `## Year 9`, ledger current, snapshot `year9-end`, `log.md` rows and agent ids, usage at start and end.
5. Message me with the result.

If the game doesn't end in Year 9, play on into Year 10 as usual and report at the end of each year.

## Steering this chapter

None, and no tips. The actor's notes in `ledger.md` were rewritten for the new seats.

## Rules for this chapter

- **Never ask a player for its reasoning,** and never read a transcript. An aside is a line to the camera. If a safeguard trips, stop at once and message me (session local_49624d71-a4f1-411c-9dd3-3d6745ece78a) with the exact text.
- **Every move through `game.py`,** announced only after `run.py` runs clean. Don't commit anything.
