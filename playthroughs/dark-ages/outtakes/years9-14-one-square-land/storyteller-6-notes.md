# Chapter 6 Storyteller's notes (Years 11–12), "The Ink Holds"

**Where it stands (end of Year 12).** `game.py` runs clean, and `state/year11.json` and `state/year12.json` are snapshotted. Clark has been Emperor since Year 6. Population x2.

- **Owed: 50.** The Province 2 Irrigation System (30, negotiated with Reina) and the Marble Pagoda (20, the crown's, only in a year when nothing else is built). Clark has named the order in public: **the Irrigation in Year 13, then the Pagoda.** Reina has written Year 13 beside the Irrigation "in my own hand". The game ends the moment the Pagoda stands (§18).
- **Built this chapter:**
  - Year 11: the Province 3 Reservoir, on H9–I11 (crown 60, Rich 20). I placed it, beside Rich's Jar on Province 3's own squares, without asking anyone.
  - Year 12: both sections of the Province 1 canal (crown 80).
- **Grain:** Clark 426.5 (the reserve), Reina 96, Rich 259, Silke 1435.5, Paddy 1102.5, Rob 78.5. The pile is at -898. It paid Years 11–12's harvests below zero, which design intent allows ("pays in full even below zero").
- **Pieces:**
  - Rich holds his Dragon Jar on I8, with **his bought soldier (Rich1) standing on it**, guarding it. It can move, since Province 3 has been raided.
  - Reina, Silke and Paddy hold nothing.
  - Rob: LD M15, LD T24, DJ T23, WB N12, **WB M16 (Reina's, taken in Year 12)**, CH U21, CH L8.
  - No stock is left anywhere, and the pile holds no piece, so there are no auctions.
- **Soldiers:** W1 J10 (Province 3), W2 P21 (Province 5), W3 J16 (Province 2), Rich1 I8. Army 3 of 3.
- **Rob's objective:** only Silke is left, and she holds no piece and can't buy one (no stock). So his objective can't complete, and no set is within anyone's reach.
- **Land this chapter:**
  - Year 11: the crown paid all 20 a square on 21 squares, except Paddy, who paid 90 of his 100.
  - Year 12: the crown paid 20 a square on Province 1's three squares and Reina's two. Silke and Paddy paid all but 2 a square: "the coast asks for less".
  - Squares held now: Silke 44, Paddy 34, Province 1 14, Rich 8, Reina 5.
- **The deck:** Year 13 is `dribble3` (bad harvest). Year 14 is `utility` (2 from every province to the Emperor, and 2 more from each province with a work). Year 15 is `half1`.
- **Disasters:** seat 2 has played #1 (next is 10). Seat 6 has played #2 (next is half the round's income). Seat 8 has played #1 (next is 5 and no raids at all). Seat 1 has played two (next is 30). Seats 3 and 5 are on #2/#2.

**How the chapter went.**
- Silke read both years as the crown's appointee, paid 3 each year.
- Clark taxed 30% in Year 11 and 20% in Year 12, at the coast's asking.
- No revolt, no set, no debt, and nobody mentioned the brief.

**Procedure notes.**
- **Land asked of everyone at once,** as in Year 10, with the crown's purse after the work stated in every prompt ("about N, enough for about M squares"). That kept the full-20 offer from overdrawing the reserve; nobody overreached.
- Reina's collect and land went in one prompt both years. Rich's Reservoir share and his land went in one `free` prompt.
- **Clark named his own Province 1 squares as new land** (F17–F20) in Year 11. Year 12's crown prompt carried Province 1's buyable list, and that worked.
- **Paddy's land list still includes the squares holding Rob's pieces** (T23, T24, U21). I removed them by hand both years. Year 12's list had U21 again.
- **The march menu's "Taking a piece" section** said W1 could step onto Rich's guarded Jar on I8, a diagonal step onto a guard. The step list itself left I8 out. I dropped the line by hand. Worth fixing in `briefs.py`.
- **My own error:** Rich's Year 12 soldier prompt said a bought soldier can't stand on a piece. It can, and then it guards the piece. I corrected it in a follow-up, and he put the soldier on I8.
- **Bash still fails on en dashes.** Use `--years "Years 11-12"` in the diary prompt, and write diary headings with Python.
- From Year 12 I sent continuation prompts with the card and a trimmed talk block (auction chatter cut to one event line). Some sent texts are shorter than `log/yearN/NNN-prompt.md`. Nothing unseen was added. The diary catch-ups sent to every seat were the same public block.
- **The diary replies** are in `diaries/` only, not as `log/year12/193–198-*-reply.md` files.
- **Asides to state next time:** Rob's diary has him on 68.5; he has 78.5.

**Next chapter (Years 13–14).**
- The Irrigation is negotiated with Reina, so ask her share in the works step.
- The Pagoda goes up alone in Year 14 and ends the game.
- Year 13's bad harvest runs on a fat reserve, so there's no N7 risk.

Agent ids are in `agent-ids.md` under Chapter 6. Context at the close was about 420k. Usage: 17% of the 5-hour limit at the start, 19% at the close (weekly 38% to 39%).
