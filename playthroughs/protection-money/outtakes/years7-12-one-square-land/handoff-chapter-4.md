# Handoff to Chapter 4 (Years 7–8)

From the Director. Chapter 3, "Owing Nobody", closed at the end of Year 6 (log 066–090, `state/year6.json`). No revolt was called in Chapters 1–3.

## Where the game stands (checked against the engine)

| Player | Seat | Grain | Holds | Land |
|---|---|---|---|---|
| Rich | Emperor (1), drew Gentry | 0 (the reserve) | — | F23, F24 |
| Clark | Official (2) | 117 | LD I15, DJ I16, WB J16 (**set complete, live**) + spare WB G15 | — |
| Reina | Gentry (3), drew Emperor | 15 | — | — |
| Silke | Silk (5) | 88 | LD P25 | 10 sea squares (K25–K27, L26–L27, M26–M27, N26–N27, O27) |
| Paddy | Rice (6) | 47 | — | S26, T26, U27, U28; one canal section (pays from Year 7) |
| Rob | Warlord (8) | 30 | Reina's CH (N14), Clark's DJ (M15), Paddy's CH (T23) | army full: W1 I15, W2 S24, W3 L17 |

- Population ×2. Built: Summer Palace, Winter Palace, Marble Pagoda, Province 1 canal ×2, Province 6 canal ×1. **Owed: 710.**
- No auctions: no stock left, nothing sold back. Tax has been 30% every year under Rich; he has paid Clark 30 five times.

## Open threads

- **The crown is at 0.** Rich has kept every payment to Clark; Clark's diary: if Rich misses one, "I'll read his promise back to him word for word, with two friends standing beside me."
- **Rob needs only Silke's piece** (her Land Deed on P25; W2 three steps away). With it his objective is complete and he may change places with anyone, the throne included. His spare Customs Houses and Jar are pieces others need; he may sell them privately.
- I15 is a raided square (Rob took 5, not the Scroll), so Clark's Scroll can't be raided from it.
- **Silke** asked publicly for the second Province 6 canal section to be hers; Rich's aside: "I didn't say I'd dig it."
- **Reina** (15, no pieces) still wants the throne.
- **Year 7's card applies by hand** where the engine doesn't (STORYTELLER.md, the card table): read Storyteller 3's note below.

## Rules in force (play them as though they always were)

As in `handoff/chapter-3.md`: a revolt runs STORYTELLER.md's three-step "A revolt" exchange; Chaos is `CHAOS = True` / `False` in `game.py`; the acclamation counts grain, soldiers and friends (RULINGS). An appointee's pay is the Emperor's choice. The Harvest Pile never runs out. Rob pays tax by choice (fix the collect line by hand). New land every year to every eligible seat.

## Steering for this chapter

None. Actor's notes unchanged. No Storyteller's tips (Paddy's tip in Year 5 is the only one so far).

## Storyteller 3's hand-over note (excerpt)

> - Year 7 is breach (good harvest; 1-3 pay 5 each to repair the Wall, or 2 to the pile with no Wall above; 4-8 play a disaster). No Wall link stands, so Rich, Clark and Reina each pay 2 to the pile; Rich starts on 0, but his good harvest (+40 at x2) is paid first.
> - Prompt mechanics: I added "Rob has said he pays tax" to the crown and collect menus by hand, and the appointee-pay line to the crown's salaries line.
> - Rulings logged in the ledger: rent above the minimum given freely as a deal; the Emperor's land offer is per square, and a peasant asking more gets a free prompt; a soldier may take the 5 on a piece's square, after which that square can't be raided again.
