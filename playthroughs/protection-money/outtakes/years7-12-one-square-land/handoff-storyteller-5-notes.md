# Storyteller 5's hand-over notes (Chapter 5, Years 9–10)

Chapter 5, "A Very Short Rental", closed at the end of Year 10 (log 115–142, `state/year9.json`, `state/year10.json`). No revolt was called.

## Where it stands (from the engine)

| Player | Seat | Grain | Holds | Land |
|---|---|---|---|---|
| Rich | Emperor (1) | 188 | — | 11 sea squares (D24–D26, C24, E24–E26, F23–F26); strip open (Wall 4/4) |
| Clark | Official (2) | 228 | LD I15, DJ I16, WB J16 (**set complete**) + spare WB G15 | — (Wall above 2: 2 of 4) |
| Reina | Gentry (3) | 124 | — | — (Wall above 3: 0 of 4) |
| Silke | Silk (5) | 765 | LD P25, **guarded by her soldier Silke1 on P25** | 44 sea squares; P5 canal 1 of 2 |
| Paddy | Rice (6) | 401 | — | 21 squares; P6 canal 1 of 2 |
| Rob | Warlord (8) | 7.5 | CH N14, DJ M15, CH T23 | army 3 of 3: W1 H17, W3 L21, W2 T24 (hired Year 10, moves from Year 11) |

- Population x2. **Owed: 430.** Pile 786.5 (it never runs out). Provinces raided: 1, 2, 3, 5, 6 (all bought soldiers may move).
- Built this chapter: Wall above Province 1 links 3–4 (Year 9), Wall above Province 2 links 1–2 (Year 10).
- Disasters played (`dis_next`): Rich, Clark, Reina 2 each; Silke, Paddy 2; Rob 3 (all three: his next would wrap to #1). Next for Rich #3 (30), Clark #3 (half the round's income), Reina #3 (half her grain), Silke/Paddy #3.
- Tax 30% every year of the reign; Clark paid 30 nine times. Land subsidy: 10 a square in Year 9, back to 5 in Year 10.
- The next cards (seed.md): Year 11 is double3 (x4, so every income table jumps), Year 12 dribble2 (bad).

## What happened

- **Year 9:** Silke bought a soldier from Rob in the public works step and stood it on her Scroll. Rob marched W2 onto P26, straight beside it (5 from Silke); in the soldiers step Silke1 captured W2. Rich finished the Wall over Province 1 and paid 10 a square.
- **Year 10:** Rich built two Wall links over Clark's province, then bought a soldier and stood it on H17, straight beside W1; Rob's march captured it (and raided H17, 10). Rob hired a new W2 on T24. Silke's soldier went back onto P25.

## Open threads

- **The Scroll:** W2 (T24) and W3 (L21) are each four rounds from P25. One raider can't break a free guard; two can. **The engine doesn't enforce "one raider can't break a free guard"** (`_capture` allows any straight-on capture). Enforce it by hand: refuse a single Warlord soldier's capture of a bought soldier standing on a piece in a raided province unless a second Warlord soldier is adjacent (or arrives the same march). I didn't need to rule on it; check RULINGS before you do, and ask the Director if unsure what "two can" means in a march.
- **T23:** Paddy (401) and Silke (765) both mean to buy Rob's Customs Houses; Rob (7.5 grain) keeps saying "bring the purse round" and has named no price. His diary: "nothing leaves the tent until Silke's Scroll is in there."
- **Clark** is the only complete set; diary: "the rent goes up the day a second gun appears." Wants the last two links over Province 2.
- **Rich** diary: next year "the last two links over Clark, five a square, keep the jar growing."
- **Reina** (124, no pieces, no Wall over Province 3) waits for "the first set to change hands."
- **The x4 card next year:** Clark and Reina have no land and an average-year income of −5 at x2; at x4 their harvests go deeply negative. That's the lean-year pressure the scenario expected.

## Prompt mechanics I used

- Launch prompts pasted in full; continuations `--short`, sent by SendMessage to the same agent.
- briefs.py writes a prompt once: if you need to re-generate (I did for 116 after filing the harvest event), delete the file and reset that player's count in `seen.json` first. **File the harvest/disaster event before the Gentry's rent prompt**, or it misses them.
- I edited prompts by hand (small Python scripts) for: Rob's tax line ("he has said he pays"), the appointee pay line in the crown menu, the crown's per-square offer in each land menu, one plain line in every land menu that a trade, deal or bought soldier may go on the move line too, Q26 struck from the land menus while W2 stood on it (Year 9), the march menu's take-list line for a guarded piece (removed), and the free-prompt land reminder (removed from rent and soldier prompts).
- **A bought soldier's move** gets its own `free --short` prompt after the Warlord's march (Year 9 125, Year 10 136), with the squares one step away and what a straight step does.
- Bash drops or chokes on non-ASCII (an en dash in `--years "Years 9–10"` broke the shell); I ran briefs.py through a Python subprocess for the diaries.
- Usage: start 138k context (5-hour 10%, weekly 29%); end 395k (5-hour 12%, weekly 29%).
