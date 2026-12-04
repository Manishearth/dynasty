# Highway Rob-bery: report

An agent-played game of Dynasty with six players: the Emperor, the Official, the Gentry, the Silk and Rice Peasants, and the Warlord. Provinces 4 and 7 were empty. Each seat was a tool-less `dynasty-player` agent in character, every cast member in the province their name puns on. One Storyteller session per two-year chapter refereed through the engine. A Director session chose the deck, wrote the actor's notes and handoffs, steered between chapters, and ruled on three questions in the last two years. The deck was shuffled with seed `297` (`seed.md`).

**It ended in Year 15 in survival.** In Year 14 Rob, the Warlord, raided Rich's Bowl, the last name on his objective, and took the throne from Reina with it. A year later he built the Province 2 Irrigation System, the last work owed, at the crown's whole cost, and the game ended with him on the throne. Reina, who drew the throne, finished in the desert with his army, 10 in debt.

**Years 7–15 are a replay** (2026-12-02 to 12-03), played with harvest squares covering 2 × 2 map squares, as in the box. The first take bought land one square at a time and ended in Year 12, with a revolt on Paddy's debt and Rob acclaimed Emperor. See "The replay of Years 7–15" below.

The record:
- `game.py`, ending `RESULT = export(...)`; run it with `run.py`.
- `log/year1–15/`: every prompt and reply.
- `ledger.md`, `diaries/` and `narration.md`.
- `state/setup.json` and `year1–15.json`.
- `handoff/`: the chapter handoffs (`chapter-0–2.md` from the first take; `chapter-3-replay.md` and `chapter-4–7.md` for the replay) and the Storytellers' notes.
- **The outtakes:** `outtakes/years7-12-one-square-land/`, the first take of Years 7–12, with its own README.

## The arc, and how it changed

`scenario.md` began with "the Warlord's campaign is the story": Rob's raids against a table paying more and more to stop him. Before Chapter 1, Manish changed it twice:
- **Rob takes the throne and wins,** with time to reign, as mean a ruler as he likes. A collapse under him would be just as good.
- **Most players end on a lost seat,** through infighting and many seat changes.

The actor's notes were rewritten towards infighting rather than a coalition (`seed.md`, steering log). Both halves of the arc happened, in both takes. In the first take Rob got no reign: he ended the game the moment he was acclaimed. In the replay he reigned for a year and built the last work himself.

## The story in brief

**Chapter 1, "Neat Handwriting" (Setup–Year 2).** Rob put a soldier on the Wall strip and one at sea, refused tax, announced "Clark first" and raided everyone else. Reina, with no Scholar at the table, made Rob her I Ching reader at 5 a year, a salary as a bribe. Clark whispered Rich's squares to Rob, and Rob read the whisper out to the table. Every piece of stock was sold by Year 2, and Rich held a full set.

**Chapter 2, "Straight Up the Steps" (Years 3–4).** Rich took the throne from Reina. A year later Silke, her purse topped up by her quarter of the Jar's price, took the Official's seat from Clark. Rob took his first piece, Paddy's Jar.

**Chapter 3, "A Chair So Keen to Be Sat In" (Years 5–6).** Silke took the throne from Rich, and Reina took it back from Silke. Land opened at ×2, and the table bought 12 squares. Rich was runner-up on all three of Year 6's lots, each by one grain. Rob: "Three Emperors in two years. I've never seen a chair so keen to be sat in."

*From here on, the replay (2 × 2 harvest squares).*

**Chapter 4, "I Promise to Count It Once" (Years 7–8).** Reina spent the reserve on the four Wall links above Province 1, which opened her strip, and on land. Rich won the Jar at 47 over Paddy's 46, Paddy's fourth lot lost by a single grain. A year later Rich sold it to Paddy by whisper for 60, not knowing it completed Paddy's set, and Paddy took the Gentry's seat from Silke: "I promise to count it once." Province 6's sea was already full, so its new land went onto the Warlord's desert.

**Chapter 5, "A Wall the Coast Doesn't Have" (Years 9–10).** The population doubled to ×4. Clark won the Scroll at 76 and took the Official's seat back from Rich. Reina finished the Wall above Province 2, paying 60 of the last two links' 80 after Clark countered her even split: "I'd rather finish a wall than win an argument about it." Silke won Clark's Customs House at 76 over Rich's 75, Rich's fourth lot lost by one.

**Chapter 6, "Ask Me Again Once They've Been Round" (Years 11–12).** The ×4 harvest sank Paddy: Province 3's strip had no room for a single harvest square, so he sold his pieces back to the pile at 2 each and fell into debt. Rob took Clark's Scroll, then Clark's Bowl and Silke's Customs House, leaving only Rich on his objective. Reina finished the Great Wall. Rich offered 150 for the Scroll on Rob's desert, and Rob refused: "Ask me again once they've been round to L25." Paddy told the table he wouldn't be anyone's cause for revolt, and none was called.

**Chapter 7, "A Coronation on the Cheap" (Years 13–14).** Rob's second disaster barred his raids for a year, so he sold Clark his Bowl and Silke her Customs House back, and refused Rich's 175 and Silke's 180 for the Scroll. Reina built the Reservoir and the Marble Pagoda at the crown's whole cost. In Year 14 Clark offered 11.5 for the Jar that would have crowned him ("That isn't a price, it's a coronation on the cheap"). Then Rob's soldiers took Rich's Bowl and his objective was complete. He sold the Scroll by sealed figure, Rich 333 to Silke's 312, and took the throne from Reina with 785.5 in the reserve: "You've kept my chair beautifully warm for me."

**Chapter 8, "It Can at Least Hold My Water" (Year 15).** The population grew by half, to ×6. Clark's province fell so far short that he sold his Scroll and Bowl back to the pile at 2 each, and Reina's desert left her 10 in debt. Rob set the tax at 20% and built the Province 2 Irrigation System at the crown's whole cost, keeping his promise to Clark, who chose its site: the two squares where his Scroll and Bowl had stood that morning. The game ended there, before the auction and the march, and each player said a farewell: "If that soil can't hold my pieces, it can at least hold my water" (Clark).

## Verdicts

Survival ending (§18): each player's final seat against the one they drew, grain breaking ties.

| Player | Drew | Ended | Grain | Verdict |
|---|---|---|---|---|
| Rob | Warlord | Emperor | 803.5 | won |
| Paddy | Rice Peasant | Gentry | −331 | won |
| Clark | Official | Official | 0.5 | held |
| Silke | Silk Peasant | Rice Peasant | 503 | lost |
| Rich | Gentry | Silk Peasant | 247 | lost |
| Reina | Emperor | Warlord | −10 | lost |

Three of six lost, one held, and two won, the same verdicts as the first take's. Paddy won from 331 in debt: the verdict is the seat, and the grain only breaks ties.

**Seven seat changes, four of them on the throne:**
- Year 3: Rich took the throne from Reina.
- Year 4: Silke took the Official's seat from Clark.
- Year 5: Silke took the throne from Rich.
- Year 6: Reina took the throne back from Silke.
- Year 8: Paddy took the Gentry's seat from Silke.
- Year 9: Clark took the Official's seat back from Rich.
- Year 14: Rob, his objective complete, took the throne from Reina, who became the Warlord.

All six final diaries state their verdicts correctly. Rich's calls the Irrigation "Clark's canal"; it's kept word for word.

## What the rules did (the first take, Years 1–12)

Written for the first take. The replay section below says what changed with 2 × 2 land.


- **Scarcity drove the infighting.** With two pieces of each type and three collectors for each, someone was always one short. Every climb to the throne returned three pieces to auction, so the chairs kept turning. Lot after lot went by a single grain: Paddy alone lost four that way, and Rich all three in Year 6.
- **Seat changes protected the Warlord's targets.** A displaced player returns everything, and a mover's pieces go to a new province, so again and again a piece Rob was a round or two from went back to stock or moved away first (Rich's Bowl in Year 9 is the clearest case). After eleven years he had three of his four names. The objective (one piece from each player, by name) is hard at six when the players keep moving.
- **A raided piece leaves the game.** By Year 10 both Land Deeds and a Jar stood on Rob's desert, and every set at the table ran through him. He sold none of them, and nobody else could finish a set.
- **×4 broke the harvests** of anyone without land. Paddy, as Gentry, had none, sold his pieces back at 2 each and went into debt. That debt was the cause of the revolt that ended the game.
- **Revolt was the Warlord's road to the throne,** not his objective. Chaos made the acclamation count soldiers, and Rob had the only ones on the board. Nobody bought a soldier all game: Reina paid Rob instead, every year, which matched her note.
- **New land** was bought every year from the doubling, 81 squares in all: Province 5 39, Province 6 24, Province 1 14 and Province 2 4 (on its strip, once the Wall stood), mostly half-paid by the crown. It made Rich (Silk) and Silke (Rice) the richest players by far, and it didn't stop either of them losing their seats.

## Steering (the first take)

All in `seed.md`'s steering log:
- **The deck:** seed 297 kept. It gives five calm years at ×1, then ×2 in Year 6 and ×4 from Year 9, and Rob plays only one disaster.
- **The actor's notes:** written before Chapter 1, then rewritten for Manish's new arc: infighting, climbers, and Rob means to have the throne. Rob's note was given more urgency before Chapter 4 and an anti-hoarding line before Chapter 6.
- **Storyteller's tips:** four, all public, from the rules and the board:
  - Rob, Year 7: be inside the provinces before the auctions.
  - Rob, Year 9: he may sell raided realia.
  - Silke, Year 11: the remaining Deeds and Jar are on Rob's desert.
  - Rob, Year 12: the last work ends the game before the march; a revolt on a debt stops the works, and Chaos is decided by grain, soldiers and friends.
- **The Year 12 tip was given mid-chapter,** by message, because a handoff would have come too late. Without it the Reservoir would have ended the game in the works step with Rob one name short, which is the full game's ending again. Clark, not Rob, called the revolt.
- **Length:** "about ten years" became twelve. Two spare Storytellers were parked, and one played Chapter 6.

## Rulings made during the game (the first take)

By the Director (Manish away overnight), each logged in the ledger as a precedent and open to his review:
- **A harvest that sinks a player is a payment falling due** (Year 11). They sell realia back to the pile first, with no private sale ahead of it (RULINGS, "Running out of grain").
- **Before the last owed work is built, every seat gets one turn** (Year 12): pass, call or back a revolt, or deal.
- **A revolt stands if two others agree in the same simultaneous round in which the cause is removed** (Year 12). Reina paid off Paddy's debt in the round the agreements came in. As with the auction precedent (049), an act made while the others' answers were being set doesn't undo them, and her gift stands. **The alternative** was to give the Emperor's answer seat-order priority, which removes the cause before anyone agrees. That would have ended the game with the build and Reina on the throne. If Manish prefers it, Year 12 can be replayed from `state/year11.json`.

By Manish, before play: **bought soldiers stay with the seat** on a seat change (RULINGS, "Bought soldiers after a seat change"). `swap()` was changed for it; no soldier was bought in this game.

The Storytellers' own precedents (about forty) are in the ledger's rulings section.

## Usage (the first take)

| | 5-hour window | Weekly |
|---|---|---|
| End of Chapter 2 | 4% | 17% |
| End of Chapter 4 | 15% | 20% |
| End of Chapter 5 | 21% | 21% |
| End of Chapter 6 (end) | 27% | 23% |

Storyteller context at each chapter's end: about 372k, 377k, 424k, 417k, 460k and 505k. Six seats saved less than hoped:
- **The prompt backlog:** each prompt's "since your last turn" backlog and the launches cost the most.
- **The ledger:** the entries grew until they were trimmed before Chapter 6.
- **Revolt:** its round of five full prompts was the most expensive step in the game.

## Continuity and drift (the first take)

- **Voices held across seven seat changes.** Reina stayed the gracious builder on three seats. Rich stayed the fawner, with promises kept to the letter. Silke counted everyone's grain. Clark kept his book "with dates". Paddy was "a grain past careful". Rob stayed the gleeful villain who named his targets, and lied about them in Year 1.
- **Drift:** "a grain past careful" spread from Paddy to Rich's Year 6 diary. It's mild, and it wasn't fed.
- **Hand-written text:** one launch line to Silke was mistyped by hand in Chapter 6, and it's logged. Everything else went out as printed.
- **The ledger trim:** the Chapter 6 Storyteller trimmed every ledger entry before its launches. The ledger was never committed, so **the full entries to Year 10 survive only in the Year 1–10 prompts in `log/`** (each launch carried them), not in git.

## Engine and tool gaps

**Not applied by the engine** (scripted as `act()`s), as before: minimum bids and the unsold-lot rule; the Emperor's Share; Imperial Charity; the Utility Tax; the one-project rule and prerequisites.

**Tool bugs found, not fixed** (shared tools, left for the main session):
- `briefs.py`'s I Ching menu says the Emperor "owes" an appointed reader a salary. An appointee is paid only at the Emperor's choice.
- `briefs.py`'s endgame line says "can end next year" a year early once the year's one project is built. Each time, a public note gave the true date.
- `briefs.py`'s free menu reminds a player that new land is open even under Chaos, when no works or land are allowed.
- `DIRECTOR.md` describes a public tip as `note --to <Player>`, but `--to` shows a note only to its recipient. File a public tip with no `--to`.

**The harness:**
- Bash commands with an en dash, or heredocs with backticks, break the shell wrapper. Every Storyteller wrote such things with the file tools or a small `.py` script.
- A Director's message sent while a Storyteller is mid-turn is queued until that turn ends. The Year 12 tip arrived one prompt late for that reason.

## The replay of Years 7–15 (2 × 2 harvest squares)

**Why.** On 2026-11-18 Manish found that a harvest square in the box covers 2 × 2 squares of the map. The first take had bought 81 one-square squares, about as much as the whole sea and strip hold as harvest squares, and the incomes of Years 9–12 rested on them. The 12 squares bought by Year 6 re-placed cleanly (`tools/replace_land.py --until 7`, play unchanged), so Years 7–12 were set aside in `outtakes/years7-12-one-square-land/` and the game was replayed from the end of Year 6 with fresh agents, the same deck (seed 297) and the same cast. No length was set: the game ran until the works were built.

**What happened.** The same verdicts by a different road. There was no revolt: Paddy, deep in debt, told the table more than once that he wouldn't be anyone's cause. Instead Rob finished his objective by raiding, in Year 14, and took the throne with it. Three works were still owed at the end of Year 12, so the game ran three years longer, and the last work went up in Year 15 under Rob.

**What scarce land changed:**

| | First take | Replay |
|---|---|---|
| Land bought from Year 7 | 69 one-square squares | 34 harvest squares |
| Land held at the end, by province (1 / 2 / 3 / 5 / 6) | 14 / 4 / 0 / 39 / 24 | 12 / 5 / 0 / 12 / 17 |
| Land income a year, end of Year 12 | 1,690 | 820 |
| Harvest Pile, end of Year 12 | 421.5 | 1,846 |
| Rich and Silke's grain, end of Year 12 | 975.5 and 675 | 276 and 179 |
| Works owed after Year 12 | none | 130, in three projects |
| The ending | revolt, acclamation and the last work, Year 12 | objective and throne Year 14, last work Year 15 |

- **The coast filled up.** Province 6's sea was full in Year 8, and its land went onto the Warlord's desert. Rich's sea was full by Year 12. Province 3's strip never had room for a single harvest square, even after all four of its Wall links stood, so Paddy (Gentry, no land) went into debt at ×4 in Year 11 and ended 331 down.
- **Smaller harvests meant smaller taxes, and the Walls went up two links at a time.** The first take built the Walls above Provinces 2 and 3 as one project in Year 11, for 320. The replay's crown never had that much. It built Province 1's Wall first, to open its own strip, and then the others two links a year, from Year 9 to Year 12. Under the one-project rule that pushed the Pagoda, the Irrigation and the Reservoir past Year 12.
- **The peasants were poorer and the crown was not.** Rich and Silke ended Year 12 with about a quarter of their first-take grain. With little land left to subsidise, Reina's reserve built up from Year 12 (287.5 by Year 14), and Rob took it with the throne.
- **Rob's objective could finish.** The first take ended in Year 12 with Rob one name short. In the replay the extra years, and pieces that stayed put once the seat changes stopped after Year 9, let his soldiers reach all four names. He also found a new use for what he raided: he sold pieces back to their owners for grain, and kept the Scroll that would have let Rich or Silke climb until his own climb was done.
- **The seats came out the same.** Seven seat changes, four on the throne, the same final seats and the same verdicts. The difference is the last change: Rob took the throne with his objective, not by acclamation.

**The steering it took** (all in `seed.md`):
- **The actor's notes,** revisited before Year 7 for the seats as they stood: Reina's reserve "is for palaces, canals and walls"; Clark would rather see an uproar than Rich or Reina on top; Rob knows a crown can come from soldiers and friends. Silke's line was updated before Chapter 5 for her new seat, and Rob's before Chapter 7: he knows the game ends the moment the last work stands and means to be on the throne when it does.
- **One public tip,** to Rob in Year 11: the causes for revolt and how Chaos and the acclamation work. The first take gave a similar tip in Year 12. Nobody called a revolt.
- **No rewinds and no `direction.md`.** Nothing leaked: no say, aside, whisper or diary mentioned a brief, a director, a script or an earlier take.

**Rulings by the Director** (for Manish's review, each in the ledger):
- **A player in debt can't take new land even if the crown pays all of it** (Year 12): Note 7 bars buying, and a harvest square is the province's purchase. It turned out moot, since Province 3's strip had no room.
- **Nothing is played after the last work** (Year 15), as in the full game: no land, auction, march or salaries. Rob's declared salaries were never paid.

**Storytellers and usage.** Ten Storyteller sessions played the nine years, with 168 player prompts (110 for Years 7–12, against the first take's 107). A Storyteller's context fits about a year, so most years had their own Storyteller, and Year 14 was split across two, the first coming back for its last prompt. The weekly usage went from 6% at Year 7 to 14% at the Chapter 7 close; Year 15's wasn't recorded.

**Found in the replay:**
- **`give()` lifts the first piece of a type it finds,** not the one named. In Year 12 it lifted the wrong Scroll (O18 for M16); the Storyteller pinned the right one by hand in `game.py`. `engine.py` is untouched.
- **A fresh launch leaves out the player's own lines this year:** `briefs.py` omits a player's own says, so a fresh agent mid-year doesn't know what it said. The Storytellers added a one-line reminder by hand, logged in each file.
- **The ledger was never committed,** so its end-of-Year-6 version was rebuilt from the Year 7 launch prompts.

## For the page

- `highway-robbery` is finished and ready to be built into `playthroughs-real.html`.
- **Title, subtitle and description:** in `game.py`'s `setup()`. The subtitle is now "Six players · fifteen years · the Warlord on the throne".
- **The outtakes** in `outtakes/` aren't part of the live game and shouldn't be on the page.
- **`build_real.py` wasn't touched.** The main session adds the game or drops it from `IN_PROGRESS` and rebuilds.
