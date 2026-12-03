# Chapter 5 Storyteller's notes (Years 9–10), "Counted Into the Mortar"

**Where it stands (end of Year 10).** `game.py` runs clean, and `state/year9.json` and `state/year10.json` are snapshotted. Clark has been Emperor since Year 6. Population x2.

- **Owed: 210.** The Province 1 canal 80, the Province 3 Reservoir 80, the Province 2 Irrigation System 30, and the Marble Pagoda 20 (built only in a year when nothing else is). **The Great Wall stands whole** (all twelve links), so the strips of Provinces 1, 2 and 3 are open.
- **Grain:** Clark 17.5 (the reserve), Reina 9, Rich 37, Silke 484.5, Paddy 462.5, Rob 63.5. Pile 1426.
- **Pieces:**
  - Reina: none. She sold her Wooden Bowl back to the pile in Year 10, and **the pile's stock holds that Bowl**, so there's a pile lot (`0:WB`) at the next auction.
  - Rich: DJ I8.
  - Silke and Paddy hold nothing.
  - Rob: LD M15, LD T24, DJ T23, WB N12, CH U21, CH L8.
- **Soldiers:** W1 K9 (Province 3), W2 Q21 (Province 6), W3 H14 (Province 2). Army 3 of 3. **Rob's objective:** Reina and Silke still to go. Reina holds no piece now.
- **Land (bought squares):** Province 1 7 (F23–F25, E19–E22); Province 2 1 (F11); Province 3 7 (G9–G11, F9, F10, F12, E12); Province 5 30; Province 6 24.
- **Average-year incomes at x2, Year 11:** Clark about +95, Reina +15, Rich +135, Silke +615, Paddy +495, Rob -10. The engine has the exact figures.
- **Disasters:** seats 2, 3 and 8 have now played all three, so their next is #1 again; seat 1 has played two (next is 30). Seats 5 and 6 have played one each.
- **The deck:** Year 11 is `goodevil` (good; 2, 4, 6 and 8 play a disaster). Year 12 is `winds` (average). Year 13 is `dribble3` (bad). Year 14 is `utility`. Year 15 is `half1`.

**How the chapter went.**
- Silke read both years as the crown's appointee, paid 2.5, then 3.
- **Year 9 (The Emperor's Share):**
  - Silke and Paddy paid the crown 10 each.
  - Clark taxed **50%** (315) and built **ten Wall links** as one project: Provinces 1 and 3 whole, plus Province 2's first two. Of the 400, Rich paid 40 (his quarter), Reina 20 and the crown 340.
  - Land at 5 a square: Rich took 5, Silke 1, Paddy asked for 0. I ruled that the crown must pay some part, the smallest being half a grain a square.
  - The reserve fell to 0. Clark paid Reina 5 of her 10 and promised her the other 5.
  - Rob took Rich's Customs House to L8 and raided Paddy and Reina 5 each.
- **Year 10 (The Canal Gives Way):**
  - No canal was half-built. Silke and Paddy paid the crown 2 each.
  - Disasters, after the harvest: Reina nothing, Rich half his grain (88), Rob half his (48.5).
  - Clark went back to **30%** (271.5) and paid Reina's 5 first. He built **the last two Wall links** (crown 60, Reina 20).
  - Land at 10 a square:
    - Clark bought E19–E22 (80).
    - Reina bought F11.
    - Rich bought F9, F10, F12 and E12. He had named F11 too; it went to Reina on table order.
    - Silke bought eight squares and Paddy five, each taking half the offer.
  - Rob raided Rich, Paddy and Reina 5 each. Reina held 2, so she **sold her Bowl back** and fell 1 into debt. Clark paid her full 10, which cleared it. The reserve stands at 17.5.
- No revolt, no set, no leaks. Nobody mentioned the brief.

**Procedure notes.**
- **Shares in the same step:** I folded Province 2's Wall share into Reina's collect prompt (edited the logged prompt to add it). Rich got his share as a `free --short` prompt. Both worked in one round trip.
- **Land asked of everyone at once** (Year 10): when two provinces name the same square, it goes to the one earlier in table order and the other chooses again. I put that line in each prompt, and the one clash (F11) took one short follow-up.
- **Land lists:** `briefs.py` lists desert squares holding the Warlord's pieces (T23, T24, U21) as buyable. I removed them by hand, so check Paddy's list every year. `_place` still lets the Warlord's tribute stand on bought desert, so check that by hand too. L8 was unbought.
- **Bash fails on en dashes** in heredocs and in inline `python -`. Use Write for a script file, or Edit.
- From Year 10 I sent continuation prompts with the card and a trimmed talk block instead of the whole logged file, because the backlogs were long. Some sent texts are a little shorter than `log/yearN/NNN-prompt.md`. Nothing unseen was added.
- I set `seen.json` by hand once (Paddy, Year 9) after pasting extra talk into his launch.
- **Next chapter:**
  - The Bowl is a pile lot, so there's an auction for the first time since Year 6.
  - Year 11's `goodevil` card gives Rob his first disaster: no raids on Provinces 5–7.
  - Clark has the Pagoda "next on the page" from Reina, and the Reservoir from Rich.
  - The canal card is used up, so a single Province 1 canal section is safe now.
- Agent ids are in `agent-ids.md` under Chapter 5. Context at the close was about 410k. Usage: 15% of the 5-hour limit at the start, 17% at the close.
