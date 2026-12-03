# The Dark Ages: report

The second attempt at the Dark Ages; the first became `../protection-money/`. An agent-played game of Dynasty with six players: the Emperor, the Official, the Gentry, the Silk and Rice Peasants, and the Warlord. Provinces 4 and 7 were empty. Each seat was a tool-less `dynasty-player` agent in character, each cast member in the province their name puns on. A Storyteller session per chapter refereed through the engine, and a Director session steered. **Unlike any game before it, this one was steered openly towards a chosen arc (Manish's brief): a revolt, a long Chaos, then recovery to survival.** The deck was shuffled with seed `5130` (`seed.md`).

**It ended in Year 14 in survival.** The table revolted in Year 2 and spent four years in Chaos, with the acclamation split three ways. In Year 6, the year the population doubled, it acclaimed Clark, who then built a work every year until the Marble Pagoda, the last, went up in Year 14. It is the first agent game to play a standing revolt, a long Chaos and a contested acclamation.

**Years 9–14 were replayed** (2026-12-02) with harvest squares covering 2 × 2 map squares, as in the box; the first take bought land one square at a time. The ending and every seat's verdict came out the same. See "The replay of Years 9–14" below.

**The record:**
- `game.py`, ending `RESULT = export(...)`; run it with `run.py`.
- `log/year1–14/`: every prompt and reply.
- `ledger.md`, `diaries/`, `narration.md`, `state/`, `handoff/`.
- `direction.md`: the actor's brief, in its last version (earlier versions are described in `seed.md`).
- **The outtakes** are in `outtakes/`, so the history of the steering survives:
  - `attempt-1/`: Years 1–6 of the first run.
  - `year1-rewind/`: a Year 1 revolt, taken back.
  - `year2-rewind/` and `year5-rewind/`: Years 2–5 of the restart.
  - `years9-14-one-square-land/`: the first take of Years 9–14, played with one-square land.

## Verdicts

| Player | Drew | Ended | Grain | Verdict |
|---|---|---|---|---|
| Clark | Official | Emperor | 1,636 | won |
| Paddy | Rice Peasant | Rice Peasant | 1,845 | held |
| Silke | Silk Peasant | Silk Peasant | 1,805 | held |
| Rich | Gentry | Gentry | 207 | held |
| Rob | Warlord | Warlord | 51.5 | held |
| Reina | Emperor | Official | 67 | lost |

**One seat change:** the Year 6 acclamation, Clark to the throne and Reina to his seat as Official.

## The story in brief

- **Chapter 1, "Heaven's Own Share" (Setup–Year 2).**
  - Reina taxed 50% and built the Summer Palace. Clark won a complete set in Year 1 and held it.
  - In Year 2 Reina taxed 50% again. Silke and Rob called "taxes are consistently excessive", and Clark, Rich and Paddy all backed it.
  - Reina's answer was proud, with no cut, and nobody took the revolt back. **Chaos began**, and the reserve was sealed at 195.
  - The first acclamation split: Clark led in friends (Silke), Rich in grain, Rob in soldiers.
- **Chapter 2, "Swords Eat" (Years 3–4).** Chaos as a holiday: no tax, no works. Rob took both Land Deeds, breaking Clark's and Paddy's sets. The sealed treasury grew to 236 on Province 1's own harvests. Clark put his canals into the record.
- **Chapter 3, "A Figure, Not a Speech" (Years 5–6).**
  - Paddy set a public deadline: a real figure for a Province 6 canal.
  - In Year 6, straight after the doubling card, Paddy moved to Clark. Then Reina, Silke, Rich and Rob all backed him, and **Clark was acclaimed**, with the treasury (251) for his reserve.
  - He taxed 30%, built the Winter Palace and paid all of each province's first two squares of land.
  - Rich won the Jar that would have let him take the throne straight back, and held it.
- **Chapter 4, "Fat Year or Thin" (Years 7–8).** The canals in Provinces 6 and 5, each dug whole. The reserve fell to 0.5, then refilled from the new land. Clark moved the Wall back a year, in public.
*Chapters 5–7 as replayed with 2 × 2 harvest squares:*
- **Chapter 5, "The Answer Is a Wall" (Years 9–10).** At a 40% tax, Province 3's four Wall links in Year 9 (crown 120, Rich 40), and the other eight in one work in Year 10 (crown 280, Reina 40). The Great Wall stood whole. The strips it opened had room for a square or two each.
- **Chapter 6, "For Once, in Ink" (Years 11–12).** At 30%, the Province 1 canal from the crown alone, then the Province 3 Reservoir (crown 60, Rich 20). The sea filled up in Year 11; after that only Paddy, on the Warlord's land, could buy. Silke won the pile's Wooden Bowl.
- **Chapter 7, "Not a Grain Short" (Years 13–14).** The Province 2 Irrigation (crown 30), then the Pagoda alone. Survival, with 1,636 in the crown's reserve.

## The steering, and what it shows

All in `seed.md`'s steering log. The short version: **notes and tips couldn't produce a revolt against rational agents. An actor's brief could.**

1. **Attempt 1 (Years 1–6, now an outtake).**
   - **The steering:** seed 5130; actor's notes pushing a hard Emperor and a revolt coalition; a revolt line on every board card; a pay-or-revolt prompt after each tax declaration; and five tips.
   - **No revolt in six years.** Cheap sets moved the throne twice, in Years 3 and 4. Each new Emperor cut the tax to 20% and closed every cause, and Clark's aside said so outright.
   - **One tip backfired:** a public note that Chaos disarms a set was acted on first by the set-holder, who took the throne before any revolt.
2. **The restart from the setup.**
   - **The new notes:** Reina taxed very hard, Rob was wantonly destructive (Manish's idea), and the factions were Clark and Silke against Rich and Paddy.
   - **Year 1:** a revolt was called at once, and Manish had it rewound so that it would come in Year 2.
   - **Years 2, 3, 4 and 5:** a revolt was called every year and dropped every year. In Years 2, 4 and 5 Rich took his agreement back for a price: "agreeing is not deposing", the second time for his 40 for the Reservoir.
3. **The rewind to the end of Year 1, with an actor's brief** (`direction.md`, Manish's idea).
   - **What it is:** the cast are actors and know the story's shape. It's carried in every launch prompt and forbidden at the table.
   - **Year 2:** the revolt stood at once, with all five backing it.
   - **Rewritten between chapters:** first "Chaos holds", then "the table moves when Chaos costs more than it saves, in the year of the doubling", then "the recovery", then "the last works".
   - **The players chose every move.** Not one reply leaked the brief in fourteen years.
4. **Mid-chapter steering:** two notes sent with `note --to`.
   - **Reina, Year 4 (attempt 2):** her monuments before the provinces' canals. It leaked as "the Director in my head" in her diary, so DIRECTOR.md now frames such notes as "a note on playing your character".
   - **Rich, Year 6:** a set is leverage, not a ladder, sent before the auction that could have unseated Clark.

## What the rules did

- **A held set beats a revolt.** A set-holder loses their road to the throne under Chaos, so no upper-class set-holder backed a revolt until the brief told them the story.
- **The Emperor's answer can be a bribe.** Under the calling-off ruling, "pay ... or promise anything", the Emperor can pay one backer personally. Rich sold his agreement back three times.
- **Chaos at x1 is a holiday.** No tax, and every harvest positive. The sealed treasury even grew, from 195 to 251, on Province 1's own harvests.
- **The doubling ends Chaos.** No land can be bought without an Emperor, and that was the lever: the acclamation came in the year of the doubling, with every player backing one claimant.
- **The acclamation's three counts** split exactly as designed while the claims were rival: grain to Rich, soldiers to Rob, friends to Clark. A single claimant with five friends leads every count.
- **The sealed treasury worked:** nobody spent it, Province 1's harvests, raids, disasters and the chest card ran through it, and Clark inherited it whole.
- **A called revolt stopping play** (Manish's ruling) kept the set-holders from jumping onto the throne mid-revolt. It mattered in Year 2.
- **Land paid for most of the recovery, even when it was scarce.** In the replay 67 harvest squares were bought (Province 6 33, Province 5 22, Province 1 9, Province 3 2, Province 2 1), filling the sea and the strips; the first take's one-square land came to 126. The peasants paid almost all the tax either way.
- **One project a year is the clock.** 850 was owed at the acclamation. The game finished in Year 14 only because the Wall went up in two projects: ten links in Year 9 in the first take, the last eight in Year 10 in the replay.
- **The Harvest Pile ended at −3,111.5** (−4,973 in the first take), paying in full below zero, as ruled.

## Rulings made for this game (now in the rulebook, through the main session)

Written up for the main session in the shared notes (`dark-ages-chaos-rulings.md`), for `RULINGS.md` and the rulebook:
- (a) Under Chaos the throne passes only by acclamation; no set, and not the Warlord's objective.
- (b) The sealed treasury.
- (d) The acclamation counts the soldiers a claimant controls, and nobody is their own friend.
- (e) A called revolt stops play until it stands or is dropped.
- (f) Storytellers correct rules misreadings in players' stated reasoning, and the Director may steer mid-chapter.

## Rulings to look at

- **Answered by Manish, no ruling needed:**
  - *Should the Emperor's answer to a revolt have to address its cause, rather than pay off one backer?* No. A backer may sell their agreement back.
  - *Should a revolt give its backers something even when they don't win the acclamation?* No.
- **(Y6, Storyteller 8) Chaos ends mid-round:** the acclaimed Emperor taxed, built and bought land in the same round. Game 7's precedent, played here for real.

## Tool gaps found

**Fixed during the game** (shared tools, with Manish's OK; other games' prompts checked byte-for-byte):
- **Engine:** `revolt_called()`, `revolt_dropped()`, `revolt()`, `acclaim_counts()` and `acclamation()`.
- **Engine guards under Chaos:** on tax, salaries and spending from the treasury, on a seat change onto the throne, and on every step while a revolt is pending.
- **`briefs.py` board card:** the Chaos line, the deposed Emperor's line and the waiting line. `may_replace` drops the throne under Chaos, and the crown and collect menus refuse under Chaos.
- **`briefs.py` prompts:** the `acclaim` prompt kind, the `REVOLT_LINE` flag, and `direction.md` support in launches.
- **Docs:** `STORYTELLER.md` (the revolt procedure, and "Rules misreadings") and `DIRECTOR.md` (mid-chapter steering, notes that never name the Director).

**Fixed after the game** (Manish, 2026-10-28). Every game's script still runs clean, and in other games' prompts the only changes are the ones these fixes intend:
- **The Warlord's tribute** could be placed on another province's bought land on the desert. Now the engine's `_place` refuses it, and `briefs.py`'s march menu no longer lists those squares. Worked round by hand during play.
- **The land lists** offered desert squares holding the Warlord's pieces (Paddy's T23, T24 and U21). Now `land_frontier` leaves them out, and the engine's `buy_land` refuses them.
- **The march menu's "Taking a piece" lines** offered a diagonal step onto a guarded piece. Now they list only soldiers whose step list offers that raid.
- **The crown prompt** now carries the squares Province 1 can buy.
- **The actor's brief** is documented in `DIRECTOR.md`, as an advanced technique for when the other levers have failed.

**Still open:**
- **`warlord_got`** keeps one raid per province, so a later take overwrites an earlier one on the card. It's harmless, since the objective counts provinces.
- **The harness:** Bash drops non-ASCII text and `$VAR`s. Every Storyteller wrote files with Write, Edit or small scripts.

## The replay of Years 9–14 (2 × 2 harvest squares)

**Why.** On 2026-11-18 Manish found that a harvest square in the box covers 2 × 2 squares of the map. This table had bought 126 one-square squares, about three times what the board holds, and its survival rested on that land. The 33 squares bought by Year 8 re-placed cleanly (`tools/replace_land.py --until 9`, play unchanged), so the game was cut at Year 9 and Years 9–14 were replayed from the end of Year 8, with fresh agents, the same deck and the same cast. The first take is in `outtakes/years9-14-one-square-land/`.

**What happened.** The same ending: every work built in Year 14, Clark on the throne, Reina deposed, the other four holding their seats. The order of the works changed a little: the Province 1 canal before the Reservoir.

**What scarce land changed:**

| | First take | Replay |
|---|---|---|
| Land bought, Years 9–14 | 93 one-square squares | 34 harvest squares |
| Land held at the end, by province (1 / 2 / 3 / 5 / 6) | 14 / 11 / 8 / 54 / 39 | 9 / 1 / 2 / 22 / 33 |
| Tax, Years 9–14 | 50, 30, 30, 20, 20, 20% | 40, 40, 30, 30, 30, 30% |
| Crown's reserve, end of Year 10 / 12 / 14 | 17.5 / 426.5 / 1,365.5 | 62 / 730 / 1,636 |
| Grain at the end: Silke, Paddy, Rich, Reina | 2,991.5, 2,170.5, 530, 354 | 1,805, 1,845, 207, 67 |
| Harvest Pile at the end | −4,973 | −3,111.5 |

- **The land ran out where the first take said it would bind.** Each strip below the Wall had room for a square or two once its links stood: Rich got two, Reina one, where they had bought 8 and 11. The sea was full by Year 11, with Silke on 22 and Province 1 on 9. Only the Warlord's land stayed open, and only to Province 6, so Paddy ended as the richest player and Silke second.
- **At ×2 it wasn't a crisis.** The peasants' incomes stayed far above break-even, and the tax carried the rest. Clark taxed 30–40% instead of falling to 20%, spent far less subsidising land, and ended with a larger reserve than the first take. The players who lost most were the ones the strips were meant to rescue: Rich ended with 207 against 530, and Reina with 67 against 354. Nobody went into debt except Reina, by 1, for one step in Year 10, cleared by her salary.
- **The game ended before the ×3 years.** The deck's next population card is Year 15. With the land they hold, every province but Reina's would still clear an average year at ×3 (Province 2: −15, with one square and no room for another); at ×6 the strip provinces would starve. This replay doesn't test that.
- **The clock, not the money, was the risk.** With one project a year, 690 owed after Year 8 needs the Wall in at most two projects to finish by Year 14. In Year 9 Clark built only Province 3's four links, at 40%, leaving eight. That was his choice, not a shortage: the purse had grown by Year 10 to pay 280 at once.

**The steering it took** (all in `seed.md`):
- **The actor's brief, restored** to the Year 9 version, with one added line: the board is filling up, so the tax and the works carry the recovery. Manish directed that the game still end in survival with every work built, and the brief said so. Rewritten for Chapters 6–7 as in the first take.
- **One mid-chapter note, to Clark, before his Year 10 crown prompt** (`note --to`, framed as a note on playing his character): the Wall is one work and his promise, and he means to finish every missing link in one season. He built all eight. Without it the works would have needed Years 10–15, into the ×3 years.
- **No tips, no rewinds,** no notes beyond that. Nothing leaked: no say, aside, whisper or diary mentioned a brief, a director or a script.
- **Four Storytellers** played the six years. A Storyteller's context fits about a year and a set of diaries, so Chapter 5's diaries were collected by fresh agents at the start of Chapter 6, and Chapter 6 was split across two Storytellers. 67 player prompts against the first take's 75.

**Found in the replay:**
- The restore left `seen.json` one entry ahead (185 for a talk log ending at 184), which would have dropped Year 9's first line from every prompt. The Storyteller caught it. The `seen` value is the last talk index already seen, not the talk log's length.
- The Harvest Pile went below zero again, paying in full (RULINGS, "The Harvest Pile never runs out").

## For the page

- **Title, subtitle and description:** in `game.py`'s `setup()`. The description now says the land ran out and the tax carried the rest.
- **The outtakes** in `outtakes/` aren't part of the live game and shouldn't be on the page.
- **Reina's Years 3–4 diary in `outtakes/year2-rewind/`** contains the "Director in my head" leak. It isn't in the live diaries.
- **`build_real.py` wasn't touched.** The main session adds the game and rebuilds.
