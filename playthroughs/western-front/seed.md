# Chance and steering in All's Quiet on the Western Front

The Director nudges this game towards the arc in `scenario.md`. Any steering is the Director's, made before the game or between chapters through a handoff, and is listed below when it happens. A Storyteller never steers on its own.

- **Seed:** `74`, recommended in `scenario.md` and confirmed by the Director before Chapter 1 (see the steering log).
- **How the deck is shuffled:** the twenty card keys from `cards.py`, sorted alphabetically, then `random.Random(74).shuffle(keys)` (Python 3).
- **Deck order, top first** (Year 1 draws no card, so the first of these is Year 2's):

  1. blight · 2. utility · 3. double2 · 4. dribble2 · 5. goodevil · 6. heaven · 7. half2 · 8. dribble1 · 9. double3 · 10. breach · 11. double1 · 12. rainflood · 13. canal · 14. chest · 15. half1 · 16. share · 17. dribble3 · 18. careless · 19. repairs · 20. winds

  The players are never shown this list, and the narrator never hints at it. Population cards past their caps are still drawn in order; the engine treats a capped one as a good harvest.

- **Booklets:** not drawn by chance. Each player sits in the province their name puns on: Reina 1, Clark 2, Rich 3, Noah 4, Silke 5, Paddy 6, Graham 7.

## Steering log

- **Before Chapter 1, the deck:** seed 74 stands. `deck_scout.py 74 --seats 1,2,3,4,5,6,7 --years 10`: average harvests in Years 2–3 (+35 bare for 2–7, +15 for the Emperor), so there are two years to buy pieces before anything bites. ×2 arrives in Year 4 (land opens), followed by a bad harvest in Year 5 (every seat −30 or worse), Good and Evil in Year 6 (disasters for 2, 4, 6), Heaven Has Favourites in Year 7 (bad for 1, 3, 6, 7, good for 2, 4, 5), ×3 in Year 8, a bad harvest in Year 9 and ×6 in Year 10. Only three personal disasters in ten years. Bare income goes negative from Year 4 and stays there, so land bought in Years 4–7 pays and a province without it slides. That is the slow grain squeeze the arc needs.
  - The alternatives were scouted and set aside. **10** goes to ×4 in Year 5 and stays −60 or worse for every seat: too fast for two climbs. **113** opens land only in Year 5, at ×3, and has three lean years after that. **116** is at ×3 by Year 4, and every seat plays a disaster in Year 3 or 6, which is chance doing the arc's work.
- **Before Chapter 1, the actor's notes:** each `ledger.md` entry's **Playing it** line, a stance taken from `scenario.md`'s suggestions:
  - Reina favours the loyal with the crown's land money;
  - Rich is a landlord who means the rent to rise with the land;
  - Silke knows every other set needs one of her Jars, and hers needs none;
  - Clark has a price;
  - Noah keeps his word and says the arithmetic out loud;
  - Paddy would sooner own than owe;
  - Graham climbs patiently, one rung at a time.

  None gives a move, a number or a result.
- **Manish, before Chapter 1:** the arc has few story beats, so let the game proceed however it goes. Steering stays light: the notes, and tips only where the plan below calls for them. Then, also from Manish: the Director judges the levers chapter by chapter and tries to keep the game interesting. He has a small preference for a satisfying ending over a table that's simply stuck, but not a large one. The likely levers:
  - re-notes that follow whoever climbs, and whoever they displace;
  - the climb-ladder tip;
  - a hold-back tip to Silke;
  - the cheapest-set tip if nobody has climbed by Year 6.

  The rent, revolts and debt are left alone.
- **Before Chapter 2 (after Year 2), the actor's notes:**
  - Noah, now Emperor: the fairest sovereign, who keeps every promise and knows the crown may fund land.
  - Reina, now Scholar: the deposed Empress, working back to the chair on a thin purse.
  - Graham: "buys when a thing is cheap" became "pays what a piece really costs at this table". Nothing has been cheap, and none of the peasants has won any of the twelve lots, so the old wording held him back from the climb.

  Silke, Paddy, Clark and Rich are unchanged.
- **Before Chapter 2, one tip, to Silke, in her Year 3 auctions prompt** (public; everything in it is on the board): twelve lots, no peasant has won one; a peasant's set can replace the Official, Gentry or Scholar, not the Emperor; and at the end of Year 2 the Scholar's seat was held by the poorest player. **Why:** the arc needs a peasant to climb. The peasants hold nothing, and the board card's ladder alone hasn't moved them. The Scholar seat (Reina, 40) is the cheapest rung to take, and the table can see that.
- **Before Chapter 3 (after Year 4), the actor's notes:** new lines for the four who changed seats in Year 4's auction:
  - Clark: an Emperor who treats every grain the crown spends as a favour to be repaid.
  - Rich: the fallen landlord, an Official openly for sale (the booklet's bribable Official).
  - Reina: twice an Empress, now the Gentry, setting the rent by loyalty. This tests the Gentry's rent as a weapon.
  - Noah: back on the Scholar's stool, keeping his old promises.

  The peasants are unchanged.
- **Before Chapter 3, one conditional tip:** at the start of Year 6's auctions, if no peasant has changed seats, the peasant holding the most pieces gets a public tip. It says: a peasant's set replaces the Official, Gentry or Scholar, and the climber keeps the displaced player's grain; the board card shows what those three hold. **Why:** after Year 4 the peasants (Paddy and Graham, two pieces each) are the furthest along, but nobody has said aloud that a climb takes the displaced player's grain. The tip uses only the rules and the board.
- **Year 6: the arc happened without a tip.** Graham climbed Wheat → Scholar (Year 5) → Emperor (Year 6). Paddy climbed Rice → Official → Emperor within the Year 6 auction, then lost the throne to Graham. The conditional Year 6 tip lapsed.
- **Before Chapter 4 (after Year 6), the actor's notes:** new lines for the five who changed seats: Graham (Emperor), Clark (Official again), Paddy (Scholar), Rich (Rice) and Noah (Wheat). Silke and Reina are unchanged.
- **Before Chapter 4, one tip, to Graham, in his Year 7 crown prompt:** the 690 owed, as five projects, so the earliest survival ending is Year 11. **Why:** Manish prefers, slightly, a game that ends satisfyingly over a stuck one. The deck reaches ×6 in Year 10, so the table needs to see early how long the works will take. All public arithmetic.
- **Year 7:** Graham's tip given as briefed. Silke climbed Silk → Gentry without a tip.
- **Before Chapter 5 (after Year 8), the actor's notes:** new lines for Reina (now Silk Peasant: the richest harvest and the last Jars) and Silke (now Gentry, one set from the throne). The others are unchanged.
- **Before Chapter 5, one conditional tip:** if Year 9 builds no work, Year 10's Emperor gets a public tip that the Province 2 Irrigation, Province 3 Reservoir and Province 4 canal are negotiated works the province may pay for in full. **Why:** the crown has been at 0.5 two years running, and ×6 arrives in Year 10. The tip keeps the ending reachable without telling anyone what to do. It's only the rules.
- **Year 9:** the conditional tip lapsed, since the Province 6 canal was built. Chapter 5 closed at Year 9 for context. Noah climbed Wheat → Scholar → Emperor in one auction, the second peasant to climb twice to the throne.
- **Before Chapter 6 (after Year 9), the actor's notes:** new lines for Noah (Emperor), Silke (Scholar), Graham (Gentry) and Paddy (Wheat). The others are unchanged.
- **Before Chapter 6, one tip, to Noah, in his Year 10 crown prompt:** the 290 owed, as four projects, so the earliest survival ending is Year 13. **Why:** the same as Graham's Year 7 tip, updated (that one's Year 11 assumed the Wall in one year). It keeps the ending in view at ×6.
- **Provisional rules reading (Director, Year 9), awaiting Manish:** if the Harvest Pile can't pay a harvest, it pays in full and goes below zero as its own debt. Year 10 can be replayed from `state/year9.json` if Manish rules otherwise. **Settled after the game (2026-10-28):** the 2,500 cap is the engine's assumption, not a rule (§8 only lists the bags), and Manish said "I think we don't need a ruling here, so this game is done". Years 10–13 stand.
- **Year 10:** Noah's tip given as briefed. **Year 11:** the provisional Pile reading was extended to a displaced player's 60 draw, which wasn't needed in the end (the Pile was positive at the seat change).
- **Before Chapter 7 (after Year 11), the actor's notes:** new lines for Rich (back on the throne), Reina (Rice) and Graham (holding a complete set). No tips in the last chapter.
- **Steering planned:** no tips in Chapter 1. From Chapter 2 (Years 3–4, when land opens), at most one public Storyteller's tip per player per chapter, from what the table can see. The climb ladder (a peasant needs an upper-class seat before the throne) and the hold-back rule are the likely ones. If no peasant holds an upper-class seat by Year 6, a tip on the cheapest upper-class set is fair. Every tip is logged here when it's given.

## The replay of Years 7–13 (2 × 2 harvest squares)

On 2026-11-18 Manish found that a harvest square covers 2 × 2 squares of the map. This table had bought 199 one-square squares, the most of any game and far more than the board holds, and its survival rested on them. So Years 7–13 are replayed under the real rule (2026-12-02, a new Director, at Manish's request; `design/harvest-replays.md`). The first take of Years 7–13 is in `outtakes/years7-13-one-square-land/`; its steering is listed above, from "Before Chapter 4" on. The deck is unchanged.

- **Before Chapter 4 (replay), the land:** the 34 squares bought in Years 4–6 re-placed as 2 × 2 squares with play unchanged (`tools/replace_land.py --until 7`). What's left, by the engine: about 2 harvest squares in the sea (Provinces 1 and 5), about 6 on the strip below the Wall (Provinces 1–3, each once its Wall stands), about 38 on Province 8's land (Province 7 only). Provinces 4 and 6 can't buy any.
- **Before Chapter 4 (replay), the aim (Manish, via the main session):** keep the arc (peasants climb through grain politics, the throne changes hands often, the unsold-lot rule gets its test) and end in survival with every work built. With so little land the tax and the works must carry the recovery. Levers in order: actor's notes, tips, and an actor's brief only if those fail. A year that shuts off survival may be rewound; play may run past Year 13 if the works need it.
- **Before Chapter 4 (replay), the actor's notes:** the first take's Chapter 4 notes, with three changes for the scarce land. Graham (Emperor) knows the new fields are nearly all bought, so the dynasty will be carried by the tax and the stone. Paddy (Scholar, Province 4, nothing to buy) knows a Scholar with no field lives on his salary. Rich's coast has no room left to grow. The others as in the first take.
- **Before Chapter 4 (replay), one tip, to Graham, in his Year 7 crown prompt:** word for word the first take's (690 owed in five projects; survival in Year 11 at the earliest). Why: the same as then, and it keeps the two takes comparable.
- **Before Chapter 4 (replay), procedure:** fresh agents for every seat; the restart handoff is `handoff/chapter-4-replay.md`. Seven Storytellers parked in the sidebar section `playthrough-redo-western-front` (four chapters and three spares), since a Storyteller at seven seats fits only about a year.
- **Year 7 (replay):** Graham's tip given as briefed. Silke climbed Silk → Gentry without a tip. Chapter 4 closed at Year 7 for context; a parked Storyteller plays Year 8. **The land ran out in Year 7:** Graham's crown bought seven squares, the last of the sea and most of the strip (Province 1 now 15 squares); after Year 7 only Province 7 has room (Province 8's land, about 34). Province 2 never got a square.
- **Year 8 (replay, Chapter 5):** new actor's notes for Reina, Silke and Clark in ledger.md; no tips. Two climbs, both untipped: Silke Gentry → Emperor (Jar, after lot 5) and Noah Wheat → Scholar (Bowl, after lot 6). The Wall above Province 2 stood but opened no land (Province 1 owns the strip); only Province 7 still has squares.
- **Before Year 8 (replay), Chapter 5, the actor's notes:** Reina (now Silk): the Jars every climber needs, priced at what the chair is worth. Silke (now Gentry): one Jar from the throne, sold by the woman she displaced. Clark: his price has gone up now that every field his province could have farmed is bought. The others unchanged. No tips. Why: the two who changed seats need notes for their new seats; Reina's keeps the unsold-lot test in reach without naming a price.
- **Before Year 9 (replay), Chapter 6, the actor's notes:** new lines for the four who moved in Year 8: Silke (Emperor: means to be the Emperor the game ends under, which takes stone every year and a table nobody wants to revolt against), Noah (Scholar, one Vase from the throne), Graham (Gentry, who has climbed from the bottom once), Paddy (Wheat, the one province with open ground). Reina, Rich and Clark unchanged.
- **Before Year 9 (replay), one tip, to Silke, in her Year 9 crown prompt:** 370 owed in four projects (the canals in 4, 5 and 6 as one project if built in one year, the Province 2 Irrigation System, the Province 3 Reservoir, the Marble Pagoda alone); one project a year, so survival in Year 12 at the earliest. **Why:** the same tip each new Emperor got in the first take; ×6 is close, and with no land left the works are the only lasting income the table can still add. All public arithmetic.
- **Year 9 (replay, Chapter 6):** Silke's tip given. She taxed 20% and built the Province 3 Reservoir alone; the crown paid all 20 on Paddy's seven squares. **Reina's Jar at 150 went unsold** and opens at 2 in Year 10 (Rich needs only a Jar): the unsold-lot rule's test. **Noah bought the Vase and took the throne from Silke** after the last lot (Silke to Scholar). 290 owed in three projects. No debt or revolt.
- **Before Year 10 (replay), Chapter 7, the actor's notes:** Noah (Emperor: keeps every promise, and knows a crown that lets anyone sink into debt invites a revolt) and Silke (Scholar of a province with no field: means to make the crown pay what it owes its Scholar). The others unchanged. **Why:** ×6 is due, and Provinces 2 and 4 have no land, so their seats (Clark, Silke) go into debt at the harvest unless the crown's salaries carry them; a standing revolt would stop the works. The notes give the stance, never an amount.
- **Before Year 10 (replay), one tip, to Noah, in his Year 10 crown prompt:** 290 owed in three projects (the canals in 4, 5 and 6 as one, the Province 2 Irrigation System, the Pagoda alone); survival in Year 12 at the earliest. Why: as each Emperor's.
- **Year 10 (replay, Chapter 7):** ×6. Clark and Silke (no land) went into debt at the harvest and sat out the auctions; Noah declared salaries of 95 and 70 to clear them, paid by Paddy as the last Emperor. No revolt was called. Noah's tip given; he built all six canal sections at once (240, crown alone). **Paddy climbed twice in one auction**, Wheat → Gentry → Emperor. 50 owed. (The Year 10 handoff called the card average; it was a good harvest. The Storyteller used the card.)
- **Before Year 11 (replay), Chapter 8, the actor's notes:** Paddy (Emperor: the game can end under him if the stone goes up and nobody is left in debt), Noah (Gentry: wants the last stone laid whoever sits in the chair), Graham (Wheat, the widest fields and the Vases Reina needs). The others unchanged. **Why:** the three who moved; the ending needs the Irrigation this year and the Pagoda next, and the no-land seats carried by salaries again.
- **Before Year 11 (replay), one tip, to Paddy, in his Year 11 crown prompt:** 50 owed in two projects (the Province 2 Irrigation System, then the Pagoda alone); survival in Year 12 at the earliest.
- **Year 11 (replay, Chapter 8):** Paddy's tip given as briefed. He taxed 20%, built the Province 2 Irrigation (crown alone) and paid salaries of 140 and 125, which cleared Clark's and Silke's harvest debts at year's end. Graham bought a whole set (150) and kept it; Reina bought his Vase at 100 and climbed Silk → Wheat, taking his 41 squares. Only the Pagoda (20) is owed, so survival can come in Year 12. No revolt, and nobody is in debt.
- **Before Year 12 (replay), Chapter 9, the actor's notes:** Reina (Wheat, every piece but a Jar, not given up on finishing above her seat) and Graham (Silk, who lost a held set standing still, now selling the Jars two climbers need, priced at what the chair is worth). The others unchanged. **No tip:** the board card's endgame line already says the Pagoda can end the game this year. **Why:** the two who moved; the Jar prices keep the unsold-lot rule in play if the game runs on.
- **Year 12 (replay, Chapter 9):** no tip, as briefed. Paddy declared the Pagoda with salaries of 125/115; a public note said the game ends in the works step before any salary, Clark read it back to him, and Paddy paid grants of 125, 115 and 25 from the reserve before laying the Pagoda on I23. **The game ends in survival in Year 12**, every work built, nobody in debt. Wins: Paddy (Rice to Emperor), Noah, Silke, Graham; hold: Clark; losses: Rich, Reina (1,125.5 grain). No Jar sold; Rich and Reina each one piece short.
