# Protection Money: report

Planned and played as "The Dark Ages" (folder `dark-ages/`, now `protection-money/`); renamed by Manish after the game, since the revolt and Chaos it was named for never came.

An agent-played game of Dynasty with six players: the Emperor, the Official, the Gentry, the Silk and Rice Peasants, and the Warlord. Provinces 4 and 7 were empty. Each seat was a tool-less `dynasty-player` agent in character, every cast member in the province their name puns on. One Storyteller session per two-year chapter refereed through the engine (the replay needed more: see "Usage"). A Director session chose the deck, wrote the actor's notes and handoffs, and steered lightly between chapters. The deck was shuffled with seed `350` (`seed.md`).

**Years 7–12 were replayed** after Manish found, on 2026-11-18, that a harvest square covers 2 × 2 squares of the map. The first take had bought 93 single squares, more than the board holds as harvest squares; the replay, from the end of Year 6 with the same deck and fresh agents, bought 41 (25 of them in Years 7–12), and the game ended differently. Years 1–6 stand as played, their 16 squares re-placed as 2 × 2 without changing play. See "The replay with 2 × 2 harvest squares" below; the first take's report is in `outtakes/years7-12-one-square-land/REPORT-years7-12.md`.

**It stopped after Year 12, as agreed, with no revolt called in twelve years.** Rich, the Gentry, took the throne with a set in Year 2 and held it for nine more years. Clark held a complete set beside it for seven, paid thirty a year by Rich to leave it unused, and never fired it: in Year 9 Paddy made a set of the Warlord's spoils and took Clark's seat. After that a set came every year. Silke took the Official's seat from Paddy in Year 10 and the throne from Rich in Year 11. In the last auction Clark and Paddy each needed one Scroll, and Reina priced hers two grains above what either would pay. 320 of the works were never built.

The record:
- `game.py`: run it with `run.py`; `RESULT = export(...)` at the end.
- `log/year1–12/`: every prompt and reply.
- `ledger.md`, `diaries/` and `narration.md`.
- `state/setup.json` and `year1–12.json`.
- `handoff/`: the Director's handoffs (`chapter-2`, `chapter-3`, `chapter-4-replay`, `chapter-5`, `chapter-5-year10`, `chapter-6`, `chapter-6-year12`) and the Storytellers' notes (`storyteller-4`, `-5`, `-5b`, `-6`, `-8-notes.md`).
- `outtakes/years7-12-one-square-land/`: the first take of Years 7–12, set aside, with a README.

## The arc, and how it changed

`scenario.md` aimed at **an early revolt, a stretch of Chaos, then a recovery**: the population doubles in Year 3, the next three harvests are lean, and a hard-taxing or broke Emperor faces a revolt around Years 4–6.

**None of that happened. No revolt was ever called**, in either take. Every diary from Year 4 to Year 6 named the pressure (a reserve of 19.5, then 4, then 0, against Clark's thirty a year), but nobody called it. Why, as far as the record shows:
- **Rich never gave a cause that stuck.** He taxed 30% every year of his reign and never went into debt as Emperor ("the crown ends this year at zero, but it ends it owing nobody"). He paid towards every peasant square from the doubling on, and kept every promise to Clark to the grain.
- **Land arrived before the lean years.** The doubling came in Year 3, a year before the bad harvests, and the crown half-funded the first squares at once.
- **Clark's set did the work a revolt would have done.** He was the player best placed to call one, and he was being paid not to act. A set takes the throne with no allies.

So for the replay Manish set the arc the first take had found, the one the title names (`seed.md`, steering log): Rich keeps the throne by paying protection; Clark sits beside it on a set, paid to leave it unused, and uses it near the end; no revolt; a stop after Year 12. **The replay kept two of those and lost two.** No revolt was called and the game stopped as agreed. But Clark never used his set, and Rich lost the throne in Year 11, both to sets the players built and used themselves.

## The story in brief

**Chapter 1, "The Knife Held Up" (Setup–Year 2).** Reina appointed Clark to read the I Ching, taxed 50% and built the Summer Palace. Rich won the Customs House, Jar and Bowl in Year 1: a complete set, which he held ("the knife is worth more held up than swung"). Rob's raid took him below the 20 grain he needed. The Year 2 harvest put it back, and at the rent step Rich took the throne. Clark won the Jar and Bowl in a live raise against Reina for a second complete set, and named his price for not using it: thirty a year. Rich paid it publicly and promised "not one grain short and not one day late".

**Chapter 2, "Not One Grain Short" (Years 3–4).** The population doubled and land opened. Rich built the Winter Palace and the Marble Pagoda, and half-funded every peasant square. Clark spent 44 on a spare Jar and Bowl, just to keep them from Reina. Every piece of stock was sold by Year 3. Rob took his first piece, Reina's Customs House. The reserve fell to 19.5.

**Chapter 3, "Owing Nobody" (Years 5–6).** Two lean years. A Storyteller's tip read the causes for revolt and the acclamation counts out to the table. Rich kept 30%, built almost nothing, paid Clark, and ended Year 6 on exactly 0, in debt to nobody. Rob took Paddy's Customs House. Silke bought land every year, ten harvest squares by Year 6.

**Chapter 4, "That's Your Receipt" (Years 7–8, replayed).** Good harvests. Rich dug both canal sections on Silke's coast and promised Paddy his second section "next in line"; Clark wrote it down and handed Paddy the receipt. The sea filled. Silke and Paddy asked for the same square in Year 7, Silke got it by table order, and it shut Paddy out of the sea, so he went to the desert. In Year 8 Silke planted her sixteenth harvest square and ran out of shore. Paddy bought his raided Customs House back from Rob for 40. Rich paid Clark thirty a sixth and seventh time, and the reserve climbed to 136.

**Chapter 5, "Admiring Costs Nothing" (Years 9–10, replayed).** Rich finished Paddy's canal a year to the day after the promise. Rob's W2 took Silke's Scroll, his last name: his objective was complete, and with it the right to change places with anyone, the throne included. He sold all three pieces instead, on sealed offers: the Customs House to Silke for 80, the Jar and Scroll to Paddy for 60 each. That gave Paddy a set, and he used it at once on Clark's seat. Clark's set went back to stock unfired, and Clark went to the rice coast. Year 10 brought the first auctions since Year 3. Rich built the whole Wall over his own province and planted five squares behind it. Clark won a Customs House and Jar by a grain each over Reina; Silke won a Scroll and a Bowl, the Bowl by a grain over Paddy, completed a set and took the Official's seat from Paddy within the hour. Rob kept his right in his pocket ("admiring costs nothing").

**Chapter 6, "Two Grains Short" (Years 11–12, replayed).** The population went to ×4. Silke won the Scroll by a grain over Clark, 227 to 226, and the Jar for 24, completed her second set and used it on the throne: Rich went to the Official's seat with 60, and Silke took the reserve. With the seats changed, Rob's objective lapsed (Silke, now the Emperor, no longer counted, and Rich had never been raided). In Year 12, a bad harvest at ×4, Rich ended the harvest 15 in debt and was paid out of it by his salary. Silke cut the tax to 20%, built the Province 3 Reservoir and paid all of Clark's new land. Clark and Paddy each needed only a Scroll; Paddy said aloud he'd bid all but 20 (334), Clark 403, and Reina set her minimum at 405. Nothing sold, and the table stopped.

## Verdicts

Agreed stop after Year 12 (§18, Notes 18–19): each player's final seat against the one they drew, grain breaking ties.

| Player | Drew | Ended | Grain | Verdict |
|---|---|---|---|---|
| Silke | Silk Peasant | Emperor | 629 (the reserve) | won |
| Rich | Gentry | Official | 30 | won |
| Paddy | Rice Peasant | Silk Peasant | 354 | won |
| Rob | Warlord | Warlord | 197.5 | held |
| Reina | Emperor | Gentry | 70.5 | lost |
| Clark | Official | Rice Peasant | 428.5 | lost |

**Five seat changes:** Year 2, Rich took the throne from Reina; Year 9, Paddy took the Official's seat from Clark; Year 10, Silke took it from Paddy; Year 11, Silke took the throne from Rich.

## The replay with 2 × 2 harvest squares: what scarce land did

| | One-square take (set aside) | 2 × 2 replay |
|---|---|---|
| Land bought in Years 7–12 | 77 single squares (Silke 44, Paddy 21) | 25 harvest squares (Silke 6, Paddy 6, Clark as Rice 7, Province 1 6) |
| Land at the end | 93 single squares | 41 harvest squares (Province 1 8, Province 5 16, Province 6 17): 164 map squares |
| Silke's shore | 54 squares, still buying in Year 11 | full at 16 in Year 8 |
| Paddy's sea | 25 squares | shut in Year 7, when Silke took R28 by table order; the desert after that |
| Auctions | none from Year 4 to Year 10 | none from Year 4 to Year 9, then every year from Year 10 |
| Sets used | 4: Rich (Y2), Clark (Y12), Paddy and Silke (Y12) | 4: Rich (Y2), Paddy (Y9), Silke (Y10), Silke (Y11) |
| Rich's reign | Years 2–12 | Years 2–11 |
| Clark's set | used on the throne in Year 12 | never used; lost with his seat in Year 9 |
| Rob's objective | stalled at three of four | complete in Year 9, never used, lapsed in Year 11 |
| Richest player at the end | Silke 2,328 | Silke 629 (the reserve) |
| Revolts | none | none |
| Works unbuilt | 310 | 320 |

- **The protection racket outlived its money's purpose.** In the first take land kept growing, the coast grew rich on it (Silke's harvest was +980 in Year 12), the crown's 30% of that brought the reserve to 443 by Year 11, and Rich could keep paying Clark until Clark chose his night. In the replay the sea was nearly full by Year 7 and Silke's shore was full in Year 8. From then on, as the narration put it, "every grain she earns from here has nothing left to buy but pottery". Grain that would have gone into land went into pieces instead: Silke paid 80 for Rob's Customs House, 222 for a Scroll and a Bowl, 251 for a Scroll and a Jar; Paddy 120 for Rob's Jar and Scroll; Clark 102 for a Customs House and a Jar. Rich's protection money bought Clark's silence, but it couldn't stop the coast buying sets, and the sets came one a year from Year 9.
- **The Warlord sold his spoils because the buyers had cash.** In the first take Rob held his pieces until the ×4 harvest forced him to sell them back to the Pile at 2. In the replay he sold all three, the year he completed his objective, for 200 between two peasants with nowhere else to spend. Two of them made Paddy's set, the one that unseated Clark. That chain (no land to buy, cash for pieces, a set, a seat) is the replay's main finding, though one game can't show it would always run that way.
- **Table order decided the sea.** Silke and Paddy asked for the same square in the same step in Year 7. Silke sits earlier and got it, and that one square closed off every corner of sea Paddy had left. Province 6 bought on the desert from then on, where room is plentiful (47) but Rob's pieces block squares. Province 4 never sat at this table, so its one sea corner near K25 didn't come up.
- **Hunger at ×4 fell on the landless.** Rich, out of the throne and without land of his own, ended Year 12's harvest in debt; Rob, who never held land, sold his pieces in time. In the first take it was Rob in debt.
- **What didn't change: no revolt.** Incomes were lower than in the first take, but the crown paid towards land, built what it promised and paid its Official on time, so no cause for revolt stuck; Rob mentioned in Year 12 that debt is how revolts start, and nobody took it up. Scarce land squeezed the table into the auction, not into a revolt.

## What the rules did

- **A held set is a standing threat, and it can be rented** (Years 2–8): Clark was paid thirty a year for seven years. Nothing makes a set decay. But a rented set is only safe while nobody else can make one: the replay ended it with a rival set, not a revolt.
- **Six players, two pieces of each type, and every piece was sold by Year 3.** For six years there were no auctions. The market reopened only when pieces came back, through the Warlord's sales and the sets' climbs, and then it ran every year.
- **The Warlord's objective follows the seats.** "Realia-holding" means the seat (RULINGS), so when Silke took the throne in Year 11, her raided Scroll stopped counting and Rich, newly in a realia-holding seat, became a name Rob still needed: a completed objective lapsed through no act of the Warlord's. The engine plays it that way and the Director ruled to follow it (Y11, 164). It's a consequence no game had shown before.
- **A completed objective went unused.** Rob held the right to change places with anyone, the throne included, for two years, and sold his pieces instead. His diary: undecided "between using the swap and being paid to keep it". Nobody paid.
- **A seller's minimum can price out a whole table.** In the last auction Reina set the Scroll at 405, two above Clark's stated ceiling, and nothing sold.

## Steering

All in `seed.md`'s steering log:
- **The deck:** seed 350, the scenario's recommendation, kept for the replay.
- **The actor's notes:** written before Chapter 1, rewritten before Chapter 2 (the throne had changed hands). For the replay, rewritten before Year 7 towards the protection-money arc (Manish's direction: Rich pays the dangerous people at his elbow; Clark's loyalty rented by the year; Reina wants the chair by her own hand; Silke bargains rather than pulls the table down; Paddy's word for a crown that keeps its own). Rewritten again as seats changed: Clark, Paddy and Rob after Year 9 (Rob's old note ended "the chair is the prize", which with his objective complete pointed at the throne; the new one said a threat earns more held up than spent); Silke and Paddy after Year 10; Silke and Rich after Year 11. Stances only. Clark's first Year 7 launch went out before his note changed, and the Storyteller passed him the new one as a private note on playing his character.
- **One Storyteller's tip,** in Year 5, to Paddy and public: the causes for revolt and the acclamation's counts. None in the replay.
- **Length:** stopped after Year 12 (`LAST_ROUND = 12`). In the first take it was set before Chapter 6; in the replay the cut lost it, and it was set again before Year 7, so every card carried the round count.
- **Not steered:** the Director didn't act against the sets. The notes leaned Rob away from the throne, and he never took it; whether the note or his own reading kept him off it, the record can't say.

## Not steering, but…

- **The ruling on Rob's objective** (Y11, 164) decided whether he could still take the throne in Years 11–12. It followed the written rules and the engine.
- **A public say reached sealed bidders** (Y12, 172–176): Paddy's "all but 20" on the Scroll was filed before the other auction prompts went out, against the Year 10 precedent that sealed limits are simultaneous. Clark's 403 was his grain less 20 and Reina's 405 was set against Clark's purse, so it probably didn't change the result.
- **Public rules corrections** (all in the ledger), none of which decided anything.

## Rulings to look at

The Storytellers' precedents are in `ledger.md`. These go beyond the written rules and may want a ruling from Manish:
- **(Y6, 084) A raider may take the 5 on a piece's square instead of the piece; that square is then raided, so the piece can never be taken from it.**
- **(Y7, 097–099) Two seats asking for the same harvest square in one step: the earlier in table order gets it.** With 2 × 2 squares one such clash can shut a province out of the sea for good.
- **(Y10, 135; Y12, 171) Overlapping harvest squares asked in one move are bought in the order asked; one that no longer fits is refused.** The land menus list corners that overlap each other, so players keep asking for both.
- **(Y11, 164) A completed Warlord's objective lapses when the seats change** (see "What the rules did").
- **(Y9, 128) The Emperor's promise to the Official goes with the chair:** Rich paid the new Official the thirty and Clark only the I Ching's 10.

## Usage

Chapters 1–3 (which stand) ended at 29% of a weekly window. The replay ran in a new week, from 2% at the start of Chapter 4 to 6% at the end of Year 11 (`log.md` has each Storyteller's figures and every completion's tokens). The replay took five Storytellers for six years, not three: the sessions' windows were 400k, not the 450k the stop rule assumes, and each ran short after about a year and a half (Storyteller 4 ended Chapter 4 at about 340k; Storyteller 5 stopped after Year 9 at 298k; Storyteller 6 played Year 10; Storyteller 7 stopped after Year 11 at 328k; Storyteller 8 played Year 12). Several prompts were condensed by hand to save context, each noted in its log file.

## Engine and tool gaps

- **`give()` lifts the first piece of a type it finds.** With two Customs Houses on the board, Rob's sale to Paddy would have moved the wrong one; `game.py` pins the other around the call (Year 8). Shared engine, not changed.
- **The 450k stop rule doesn't fit a 400k window.** Storytellers should plan for about one and a half years each, or relay prompts through subagents as the full game's replay did.
- **Bash commands with non-ASCII characters or backticks** fail silently or with a parse error; every Storyteller wrote `game.py` additions through small Python scripts.
- **Hand-written prompts aren't tracked by `seen.json`,** so a `briefs.py` prompt after one may repeat a line or two.
- From the first take, still open: the engine doesn't apply minimum bids, the unsold-lot rule, the cards' extra effects or personal disasters (scripted as `act()`s).

## For the page

The title ("Protection Money"), subtitle ("Six players · twelve years · the protection is paid, and the sets take the throne anyway") and description are in `game.py`'s `setup()`, the result and epilogue in its `export()`. Ready for the main session to rebuild `playthrough.html`.
