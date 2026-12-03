# Chapter 7 Storyteller's notes (Years 13–14), the last chapter

**Where it stands: the game is over (survival).** The Marble Pagoda went up on G22 in Year 14's works step. Every owed work now stands and `all_built()` is true. `game.py` runs clean to the end, and `state/year13.json` and `state/year14.json` are snapshotted. The last script line is the "game ends" act. Year 14 has no land, auction, march or salaries.

- **Final seats** (each held all game since Year 6):
  - Clark: Emperor (drew 2, a win).
  - Reina: Official (drew 1, a loss).
  - Rich: Gentry (a hold).
  - Silke: Silk Peasant (a hold).
  - Paddy: Rice Peasant (a hold).
  - Rob: Warlord (a hold).
- **Final grain:** Silke 2991.5, Paddy 2170.5, Clark (the reserve) 1365.5, Rich 530, Reina 354, Rob 61.5. The pile ended at -4973.
- **Left for the Director:** the chapter title (the `# ===== CHAPTER 7:` comment in `game.py` and the `narration.md` heading both read "(title at the close)"), the subtitle and `export()`.

**How it went.**
- **Year 13 (Bad Harvest):**
  - Rich kept rent at 5. Clark taxed 20% (356) and paid all 30 of the Irrigation; Reina agreed and placed it on G13–G14.
  - Land: the crown paid the full 20 on Reina's five squares and Silke's ten. Paddy paid 90 for his five, with the crown paying 10. Rich had no open square.
  - The march: W1 K10 raided Rich, W2 P20 raided Silke, and W3 crossed the river to I17 (raid 10 on Province 1, toll 5).
- **Year 14 (the Utility Tax):**
  - The levy: Provinces 2, 3, 5 and 6 paid the crown 4 each and Rob paid 2, before the harvest.
  - Rich kept rent at 5, and Clark taxed 20% (458).
  - Clark built the Pagoda on G22, Reina collected the tax first, and then the build ended the game.
- No revolt, set, debt or Chaos. Nobody mentioned the brief in a say, an aside or a diary, so there were no re-prompts.

**Procedure notes.**
- **Launches:** every seat was launched fresh with the full prompt text at its first Chapter 7 turn. The other turns were continuations with `--short`.
- **Province 1's land list:** Clark's crown prompt doesn't carry it, so I added it by hand. Worth adding to `briefs.py crown`.
- **Paddy's land list** again included T23, T24 and U21 (Rob's pieces); I removed them by hand.
- **Prompts I edited before sending** (log files edited to match what was sent):
  - Clark's Year 13 crown prompt: its grain line was printed before the rent ran, so I corrected it.
  - Year 14 Reina's collect prompt: the salary line was replaced by a line saying the game ends at the build.
  - Year 14 Clark's crown prompt: added a line asking for the Pagoda's square.
  - Year 14 Silke's reading prompt: added a line with the utility split.
  - Rob's Year 13 march prompt: added a note stating his true grain (78.5, not his diary's 68.5) and that the army is at its cap.
- **The march menu:** this year it had no bad "taking a piece" line, so the second `briefs.py` bug didn't arise.
- **Asides and lines not corrected at the table:**
  - Clark's "between my two palaces": G22 is two squares past G20/H20.
  - Rob's diary has W3 watching the Pagoda from I17; that's flavour.
  - Silke's diary calls P20 Rob's third raid on her, which is right (P25, P21, P20).
- **Diaries:**
  - Filed under `## Years 13–14` with Python, since Bash drops the en dash. The heading was passed to `briefs.py` as "Years 13-14".
  - The replies are in `diaries/` only, not in `log/year14`.
  - I ran `seen all` after sending the prompts.

Agent ids are in `agent-ids.md` under Chapter 7. Context at the close was about 335k. Usage was 19% of the 5-hour limit at the start and 20% at the close; weekly stayed at 39%.
