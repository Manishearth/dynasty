# The full game: report

An agent-played game of Dynasty with all eight provinces, from a fresh setup to its natural end. Each seat was a tool-less `dynasty-player` agent in character, every cast member in the province their name puns on. One Storyteller session per chapter refereed through the engine, and a Director session checked each chapter, wrote the handoffs and rebuilt `playthroughs-real.html` after every year. The deck was shuffled with seed `19691108` (`seed.md`), with no pre-steering.

**It ended in Year 13 in survival:** every one of the 1,030 owed in public works was built, under three Emperors. Graham, who drew the Wheat Peasant, took the throne in Year 9 and built the last work, the Province 2 Irrigation System, at the crown's whole cost in Year 13, before the auction where Reina could have bought the piece she needed to unseat him.

**Years 12–13 were replayed** after Manish found, on 2026-11-18, that a harvest square covers 2 × 2 squares of the map. The first take had bought 34 single squares in Year 12; the replay, from the end of Year 11 with the same deck, bought eight harvest squares. See "The replay with 2 × 2 harvest squares" below. Years 1–11 stand as played.

The record:
- `game.py`: 520 entries, with `RESULT = export(...)`; run it with `run.py`.
- `log/year1–13/`: every prompt and reply.
- `ledger.md`, `diaries/` and `narration.md`.
- `state/setup.json` and `year1–13.json`.
- `handoff/chapter-0–6.md`, with `chapter-6-replay.md` for the restart at Year 12.
- `outtakes/`: the set-aside Years 12–13 with one-square land, and two earlier set-aside takes of Year 13 (below).

## The story in brief

**Chapter 1, "Very Civilised" (Setup–Year 2).** Rob stood his four soldiers a step from every province but the throne's. Lots sold for 6–8. Rich, the Gentry, kept the rent at the minimum, bid on exactly the pieces he'd announced, and took the throne from Reina in Year 2, "with the deepest respect".

**Chapter 2, "I'll Remember the Price" (Years 3–4).** Rich built only in his own Province 1. Graham won nothing for two years, then five pieces, "Not on a tie. Not twice", and took the Official's seat from Clark: "I'll take the seat, and the pen." Rob raided his first two pieces.

**Chapter 3, "A Price for a Throne" (Years 5–6).** Three seat changes in one auction, and nobody took the throne. Whoever sits on it can be unseated by the next complete set, reserve and all. The Official's chair changed hands four times in two years. Noah set a Scroll's minimum at 365, half a grain past Reina's reach: "a price for a throne, not for a scroll". Silke finally won and took the Official's seat.

**Chapter 4, "Paddy, Settled" (Years 7–8).** Silke paid Reina's 150 for the last Jar and took the throne, its first change since Year 2. Clark and Paddy kept a two-year public deal, and Paddy took Noah's Gentry seat.

**Chapter 5, "What One More Round Costs" (Years 9–10).** Graham completed a set two lots into an auction and took the throne. Reina climbed through the Gentry's seat. 210 of the works were left, in three projects.

**Chapter 6, "A Single Brush" (Years 11–12, Year 12 replayed).** The first population card came in Year 11, after ten years at ×1. Reina won Clark's Jar for 71 and took Rich's Official seat, declining the throne a third time. In Year 12 the population doubled to ×3 and a good harvest fed nobody. Graham built the Wall above Province 3 alone for 160, leaving one work owed, and paid 10 of every 20 on new land. Eight harvest squares went down, and Reina's on F10 took the only corner of Rich's newly opened strip. Reina bought Rich's Deed for 31, a grain over Noah, completed a set that reached the throne, and took Silke's Scholar seat and her 173 instead, "because a throne that a single Brush can knock over is not worth the salary".

**Chapter 7, "Thirty Percent of Nothing" (Year 13).** A bad harvest at ×3 put Silke and Rich below zero: both sold their pieces back to the pile at 2, Silke ended 29 in debt, and Rich's rent cleared his. Graham taxed 30% of nothing and built the Irrigation at the crown's whole cost of 30, on the site Silke chose. The game ended in the works step, with Reina one Customs House short and 674.5 grain, the most at the table. Nobody called a revolt, though Silke's debt was a cause, and nobody tried a private trade for a Customs House.

### The set-aside takes (`outtakes/`)

**Years 12–13 with one-square land** (`year12-13-one-square-land/`, Chapter 6's Year 12 as "Fifty, to the Letter" and Chapter 7 as "Thirty Grain and a Shovel"). Graham, as Emperor, paid 15 of every 20 on new land, the table bought 34 single squares, and the crown went from 634 to 6. Reina paid Rich's 50 for a Deed and took the throne back in Year 12, then in Year 13 built the Irrigation alone over Graham's objection and won on the throne she drew. Set aside when the 2 × 2 rule was found; it carries the third take of Year 13. The two earlier takes of that Year 13:

- **First take:** with one work left, Reina promised the crown would pay "every new square, in full". The table bought 520 of land, and the crown went from 474 to 4. Graham wouldn't pay 26 of the 30, nothing was built, and a raid left the crown 22 in debt. Manish set it aside: land bought in the last year can't pay back. The tools now say so to every player once the game can end this year or next (`briefs.py`, `endgame_note`).
- **Second take:** Graham, the Official, refused the irrigation even at the crown's whole cost and with 100 on top, so that the game wouldn't end ("You said nobody would have a reason to sign anything, so I'm not signing for the ditch"). The crown ended 16 in debt. Manish ruled that the crown may build a negotiated work alone if it pays the whole cost (RULINGS, Clarifications; rulebook §12), and asked for the year to be replayed with the ruling in force.

Each of those takes was restored from the end of Year 12 by script, and verified against `state/year12.json`; the one-square years were cut at the Year 12 marker by `tools/replace_land.py`. Every cut piece is in `outtakes/` with a README.

## Verdicts

Survival ending (§18): each player's final seat against the one they drew, grain breaking ties.

| Player | Drew | Ended | Grain | Verdict |
|---|---|---|---|---|
| Graham | Wheat Peasant | Emperor | 258 (the reserve) | won (held the throne at the end) |
| Silke | Silk Peasant | Official | −29 (in debt) | won |
| Rich | Gentry | Gentry | 0.5 | held |
| Rob | Warlord | Warlord | 158.5 | held (two names short of his objective) |
| Reina | Emperor | Scholar | 674.5 | lost (one Customs House short of a set) |
| Clark | Official | Silk Peasant | 31 | lost |
| Noah | Scholar | Rice Peasant | 80 | lost |
| Paddy | Rice Peasant | Wheat Peasant | 48 | lost |

**Twelve seat changes, three of them on the throne:**
- Rich (Year 2);
- Silke (Year 7);
- Graham (Year 9).

Reina could have taken the throne four times (Years 5, 10, 11 and 12) and each time took a lower seat, saying a throne one piece could knock over wasn't worth sitting on. She ends with the most grain and a loss. Silke wins on seats while 29 in debt: the verdict counts seats, not grain.

**Rob** never bought a lot. He raided Clark's Scroll, Noah's Customs House, Paddy's Jar and the Winter Palace (the eight-player wildcard), and needed two more names.

## Best lines

- Rich, taking the throne: "you've been a gracious, moderate and very civilised sovereign, and I've loved every grain of it… with the deepest respect, I'll take the throne." (Year 2)
- Graham: "Not on a tie. Not twice. Eighteen, Silke." Then, taking the Official's seat: "I'll take the seat, and the pen." (Year 4)
- Rob: "The desert doesn't buy, it collects."
- Reina: "I'd be Empress for exactly one auction." Noah: "I'd have been a very expensive Emperor for one auction." (Year 5)
- Rob: "The chair passes round this table faster than the gravy."
- Clark: "a fresh page headed 'Paddy, settled', which is the first page in that ledger that isn't a grievance." (Year 7)
- Graham, on the crown's canal: "the first gift from the crown that came without a receipt attached."
- Graham: "I've just learned what happens to a man who keeps his set in a drawer for one more round." (Year 9)
- Clark's diary: "the man waiting on the last lot is the one who gets eaten."
- Rich's diary, shut out of his own strip: "the crown built me a door and the Official put a chair in front of it, and I've bought no land at all." (Year 12)
- Reina's diary: "a throne that a single Brush can knock over is not worth the salary." (Year 12)
- Silke's diary, after Reina took her seat and her 173: "in the same currency I'd paid her in." (Year 12)
- Rich, in debt for a minute at the end: "the kindness I never raised finally paid."
- Clark, at the end: "call it a draw with excellent documentation."
- Rob, at the end: "The desert doesn't buy, it collects, and it will be back."

From the set-aside one-square years: Reina, "I can count to one auction"; Graham, of the last ditch, "Nobody here will live long enough to drink from it."

## The replay with 2 × 2 harvest squares: what scarce land did

The point of the replay was to see how a table copes when land is scarce. The doubling came late in this shuffle (Year 12, straight to ×3), so new land had one year to matter.

| | One-square take (set aside) | 2 × 2 replay |
|---|---|---|
| Land bought in Year 12 | 34 squares, every province | 8 harvest squares: Province 1 2 (E25, E27), 2 1 (F10), 4 1 (I25), 5 1 (K26), 6 1 (S26), 7 2 (T16, T18); Province 3 none |
| Crown's share | 15 of every 20 | 10 of every 20, and two squares of its own |
| Crown's reserve after Year 12 | 6 | 358 |
| Debt in Year 13 | none (in the take that counted) | Silke 29 at the end; Rich briefly, cleared by rent |
| Ending | Reina built the last work and won on the throne | Graham built it and won on the throne |

- **The board ran out at once.** Under the 2 × 2 rule each province's frontier was a handful of corners, and squares couldn't overlap. Two provinces asked for squares a neighbour had just taken: Clark's J25/J26 overlapped Silke's I25, bought first in table order, so his went on K26. The ledger now has the precedent: the earlier seat gets an overlap, and the later one gets the nearest square it can still buy.
- **A Wall can open land for the wrong province.** Graham built the Wall above Province 3 at the crown's whole cost, which opened its strip below the Wall; Reina's Province 2 square on F10 covered the only corner Province 3 could reach. Rich, the Gentry, ended the game with no land at all. Province 4 likewise had one square of coast (I25) and took it.
- **Nobody bought much, and the crown kept its treasury.** With few squares on offer and the game able to end in Year 13, players bought one square each (Paddy and the crown two). The crown paid 100 on land against 488 in the one-square take, and it still held 258 at the end.
- **Land paid once.** Every square bought in Year 12 paid 20 in Year 13's bad harvest and nothing more, since the game ended that year. It didn't keep the two poorest seats out of trouble: a bad harvest at ×3 cost Silke and Rich 50 each, and both sold their pieces back to the pile at 2 (Note 7). Silke ended 29 in debt, a cause for revolt that nobody called.
- **What it says about the rules.** In a short late-doubling game, scarce land barely bites: one year of land and one year of hunger. The long land-rush games, which bought 81 to 199 squares, are where the 2 × 2 rule should change the game; this replay suggests the land goes to whoever moves first in table order, and that a province hemmed in by a neighbour (Province 3 on the strip, Province 4 at sea) has no way back. Whether the works can carry the load at ×6 is still untested.

The one-square take's own lesson still holds: land bought in the last year can't pay back, and the tools' endgame note says so to every player once the game can end this year or next (`briefs.py`, `endgame_note`).

## Steering

None up front. During the game, all logged in `seed.md`:
- **Strategy tips:** from Chapter 4, at most one per player per chapter, public, and using only what the table could see. Three were given:
  - Rich, Year 7: the works owed and the population cards to come; he built a canal.
  - Silke, Year 9: four projects left; she built the Wall above Province 2.
  - Rich, Year 12 (in the set-aside one-square take): his strip opens only with the Wall above it; he negotiated it with the crown.

  None was given in the 2 × 2 replay.
- **Year 13 replayed twice,** as above, and then **Years 12–13 replayed** with 2 × 2 harvest squares (Manish, 2026-11-18): fresh agents, the same deck, the rulings from the set-aside years in force from the start of Year 12 (given to the table as a note), and no other steering.
- **Rules settled by Manish during the game:**
  - an unsold lot reopens at 2 the next round;
  - unsold stock is sold only at auction;
  - the crown may build a negotiated work alone;
  - pieces move to the new province on a seat change (the rulebook kept as written).

  The first three are now in `RULINGS.md` and the rulebook.

## Usage

| | 5-hour window | Weekly (all models) |
|---|---|---|
| Before Chapter 1 | 13% | 5% |
| After Chapter 1 | 16% | 6% |
| After Chapter 2 (the window reset mid-chapter) | 2% | 7% |
| After Chapter 3 | 6% | 8% |
| After Chapter 4 | 9% | 8% |
| After Chapter 5 | 13% | 9% |
| After Chapter 6 | 16% | 10% |
| After Year 13, first take (reset) | 4% | 11% |
| After Year 13, second take | 7% | 12% |
| After Year 13, third take (end) | 9% | 12% |

- **Fable weekly usage:** 0% throughout. Everything stayed well within the Max plan, and no limit came close.
- **Storyteller context at each chapter's end:** about 484k, 500k, 517k, 500k, 575k, 565k, then 480k, 490k and 335k for the three takes of Year 13. Two-year chapters at eight seats always passed the 450k line during their second year; the stop rule ("finish the year") held them there.
- **What cut context:** quiet engine checks (`run.py --quiet`); short follow-ups (`--short`); one auction prompt per bidder per year (batched); live raises only on near-ties of 10 or more.
- **Director:** about 610k of context over the whole game.
- **The 2 × 2 replay** (one Storyteller per year): weekly usage about 1% for both. Storyteller context about 108k at the end of Year 12 and 120k at the end of Year 13, kept low by relaying prompts through small subagents. The Year 12 Storyteller went idle mid-year at the auctions for two weeks and was woken by the Director; Paddy's first agent never replied and was relaunched fresh, and several agents re-sent an earlier reply until reminded.

## Continuity and drift

- **"The minutes" became everyone's.** Clark's ledger of grievances ("page one, line one") was quoted back by Rich and Rob in Chapter 1 and used by the whole table by Chapter 4. It's the same drift Peasant collapse had with Graham's records. The handoffs kept the Storytellers from feeding it.
- **Voices held across thirteen seat changes.** Reina stayed the manager on four seats, Rich the fawner who keeps promises "to the letter", Noah the honest arithmetic, Graham the quiet scorekeeper ("I'll remember the price"), and Rob the gleeful villain.
- **Public slips** were caught by notes: grain totals, who paid what, seat names, and several players believing a peasant could take the throne directly. The last one stopped once the board card said whom a set lets you replace.
- **Hand-written text got in where the tools were bypassed:**
  - Chapter 3 trimmed auction prompts by hand.
  - Two launches paraphrased a character line (Chapters 4 and 7).
  - Three stray empty launches went out by mistake (Chapters 4 and 6), none played.
  - Each was logged, and each led to a tool fix (`--short` keeps the card; launches go out exactly as printed).
- **Corrections on the page:** a bold "correction from the Storyteller" entry (Year 5's Vase priced at 62, not 61) was replaced, at Manish's request, by fixing the original lot. Corrections now go where the mistake is.
- **Diaries are in character,** and their small slips are kept word for word: Reina's last entry says she paid salaries the ending made moot.
- **Narration** held its register, mostly one or two sentences a line. It's off the page, in `narration.md`.

## Engine and tool gaps

**Not applied by the engine** (scripted as `act()`s):
- the Emperor's Share, the Wall breach, Storms and Raiders' repairs, and Imperial Charity;
- minimum bids and the unsold-lot rule;
- the one-project-a-year rule and the works' prerequisites.

**Fine as it is:**
- A forced payment beyond a player's grain becomes a debt, which is Note 7 as written.
- `give()` moves only placed pieces, which matches the stock ruling.

**A seat change mid-auction** needs provisional squares in `game.py` for the displaced player's just-won piece; the precedent is in the ledger.

**Tools built or fixed during the game** (`playthrough-sim/agents/`):
- `briefs.py` works at any table:
  - job menus (crown, rent, collect, I Ching), land, and the batched auctions with `--floor`;
  - multi-lot `place`, `--short`, `launch:<kind>`, `diary` and `seen all`;
  - board cards that name whom a set can replace, and free squares only;
  - the Warlord's objective from the engine (with the palace wildcard);
  - desert squares for a raided piece;
  - the endgame land note.
- `run.py --quiet`, and palace raids shown as 20.
- `build_real.py` builds games in progress year by year, with title and description overrides.

**The Bash tool** fails on heredocs with backticks or non-ASCII text. Every Storyteller used the file tools instead.

**The harness:**
- A session can start another only on a turn Manish began, so every chapter after the first was a card for him to click.
- Detaching each Storyteller, and having it message the Director only at year ends, kept the Director quiet between years.
