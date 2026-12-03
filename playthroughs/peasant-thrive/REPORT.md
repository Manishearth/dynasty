# Peasant thrive: report

An agent-played game of Dynasty at four seats: the Emperor and the three peasants, with no Warlord. It's the third peasant table, with the same cast as Peasant collapse and Peasant draw, but on a deck chosen with Manish so that the table had room to succeed. Each seat was a tool-less `dynasty-player` agent in character. Storyteller sessions refereed through the engine, one per chapter. A Director session chose the deck, wrote the actor's notes, checked every chapter and wrote the handoffs.

**It ended in survival in Year 9.** Every one of the 520 owed in public works was built and no year was rewound. Paddy, who drew the Rice Peasant, ended on the throne and won; Graham, who drew Wheat, ended in the Rice seat and won too. Silke and Reina each ended below the seat they drew.

**Years 7–9 were replayed** after Manish found, on 2026-11-18, that a harvest square covers 2 × 2 squares of the map. The first take had bought 38 single squares by Year 8; the replay, from the end of Year 6 with the same deck, ended with 32 harvest squares, and the coasts of Provinces 5 and 6 were full by the end of Year 7. It ended the same way, in survival in Year 9 with Paddy on the throne, but Graham won where he had held, and Silke lost two seats where she had lost one. See "The replay with 2 × 2 harvest squares" below. Years 1–6 stand as played, their land re-placed as harvest squares with play unchanged.

**The finding:** on a deck where the population doubles before it grows by half, the peasant table thrives with light steering. Land opened in Year 5 at ×2, while every province still fed itself, so land was something to buy ahead rather than a rescue. The crown built a work every year and finished three years before the second doubling. The two earlier tables drew the same deck as each other, where land opened only at ×3 and the third population card made it ×6 in Year 11. Between Peasant draw and this game, the only rule changes (the Harvest Pile never running out, an agreed stop partway through) played no part. The order of the population cards made the difference.

The record:
- `game.py`: 105 log entries, 183 engine entries, `RESULT = export(...)`; run it with `run.py`.
- `log/year1–9/`: every prompt and reply.
- `ledger.md`, `diaries/` and `narration.md`.
- `state/setup.json`, `year1–8.json` and `year9-end.json`.
- `handoff/`: every brief, with `chapter-3-replay.md` for the restart at Year 7. Never staged.
- `seed.md`: the deck, why it was chosen, and the steering log.
- `outtakes/years7-9-one-square-land/`: the first take of Years 7–9, set aside.

## The story in brief

**Chapter 1, "Three Deals Honoured at One Table" (Years 1–2).** Reina taxed at 30% and built the Province 7 Reservoir before any palace, then the Winter Palace. All three peasants proposed not fighting over first copies, then all bid anyway; in Year 2 every promise was kept.

**Chapter 2, "The Set's Made to Be Used" (Years 3–4).** Graham won the Jar and the Bowl by a grain each, completed his set and took Silke's Silk seat, with a grudge from Year 1 he had written down. A year later Paddy bought the Jar from Graham at 60 and took the Silk seat from him. Reina dug both canal sections in Provinces 5 and 6, as she had promised in public.

**Chapter 3, "Paid as I Said I Would" (Years 5–6).** The population doubled, and land opened. The table bought 13 squares, and Reina paid five a square towards everyone's, which emptied the reserve. She repaid a whispered debt to Graham in public, to the half grain. Paddy paid 70 for a Brush and 120 for the Wooden Bowl and took the throne in Year 6.

**Chapter 4, "A Souvenir, Not a Bargain" (Years 7–8, replayed).** Paddy taxed at 30%, finished the Grand Canal and paid fifteen of every twenty on new land. Nine harvest squares went down in Year 7, and the coasts of Provinces 5 and 6 were full. Graham held the Wooden Bowl back and Silke the Vase. After a tip on the works owed, Paddy raised all four Wall links in Year 8 at the crown's cost, so only the Pagoda was left. Graham priced the Bowl at 210 and nobody bought it; he took the Vase for 86, one grain over Reina. Graham and Silke each needed the one piece the other held.

**Chapter 5, "But It's Done" (Year 9, replayed).** Graham, as banker, whispered Silke a Jar-for-Bowl trade aimed at Reina; the Bowl was unsold stock, so it could only be sold at auction, and Silke turned it down: "your trade is just a promise". Paddy taxed at 20% and built the Marble Pagoda, which ended the game in the public-works step, before the Bowl came to auction.

## Verdicts

| Player | Drew | Ends | Result | Grain |
|---|---|---|---|---|
| Reina Osorio | Emperor (1) | Silk Peasant (5) | lost | 339 |
| Silke Weber | Silk Peasant (5) | Wheat Peasant (7) | lost | 438.5 |
| Paddy Doyle | Rice Peasant (6) | Emperor (1) | won | 305.5 (the crown) |
| Graham Garner | Wheat Peasant (7) | Rice Peasant (6) | won | 317 |

Three seat changes, all in Years 1–6: Graham Wheat → Silk (Year 3), Paddy Rice → Silk (Year 4), Paddy Silk → throne (Year 6).

## Against the scenario

- **Target arc: a peasant table that ends in survival. Met.** All 520 built by Year 9; no rewinds.
- **Whether a fair deck is enough. Yes, with room to spare.** The crown built a work in every one of the nine years. It finished three years before the second doubling (Year 12) and ten before ×6 (Year 19).
- **Land in proportion. Yes, in the replay.** In the first take, once Paddy paid half of every square, the peasants kept buying past need (38 squares against roughly 20). With 2 × 2 squares the board did the restraining: 32 harvest squares, and Provinces 5 and 6 had nowhere left to buy after Year 7, though the crown paid three quarters of every square.
- **The works as the clock. Yes.** The game ended because the works were done, not because anyone agreed to stop.

## Steering

All logged in `seed.md`.
- **The deck:** seed 8535, Manish's choice from a shortlist of three (8535, 17152, 19860). See "The deck search" below.
- **Actor's notes:** written before Chapter 1 and rewritten before Chapters 3 and 4, after seat changes. Land was named only as one use of grain among several, and from Chapter 4 not at all. The Chapter 4 notes stood through the replay's Chapter 5.
- **Tips:** three in the game as it stands. Year 1, to Reina, on the works owed. Year 5, to all four, on the rules of land. Year 8 (the replay), to Paddy, on the works owed: 180, the Wall as one project however many links go up, two years, and the provinces may share the Wall.
- **Manish's direction for the replay:** steer towards the scenario's arc rather than let the game go. The tip to Paddy was the only lever needed.
- **Not steering, but…** the Year 9 rule note quoting the Emperor's booklet on the Pagoda (a rule statement, as in the first take), and the Director's call that the table jobs get their holders' prompts from Year 9, so Graham and Silke had a turn before the Pagoda ended the game.

## The replay with 2 × 2 harvest squares: what scarce land did

The replay began from the end of Year 6, with 19 squares re-placed as harvest squares (15 of them moved off the square first named) and fresh agents. The deck was the same, so the same cards came: Utility Tax, Careless Prosperity, Imperial Charity.

| | One-square take (set aside) | 2 × 2 replay |
|---|---|---|
| Land bought, Years 7–8 | 19 squares (38 in all) | 13 harvest squares (32 in all) |
| Room left at the end of Year 8 | Plenty everywhere | None for Provinces 5 and 6; the strip for 1; desert for 7 |
| Crown's share of land | Half (10 of 20) | Three quarters (15 of 20) |
| Wall | Year 8, all four links | Year 8, all four links (after a tip) |
| Tax | 30%, 30%, 30% | 30%, 20%, 20% |
| Seat changes in Years 7–9 | Silke Wheat → Rice (Year 8) | None |
| The Wooden Bowl | Sold to Silke for 111 (Year 8) | Unsold at Graham's 210; never came up again |
| Result | Paddy won, Graham held, Silke and Reina lost | Paddy and Graham won, Silke and Reina lost |
| Final grain | Silke 570, crown 454, Graham 217.5, Reina 168 | Silke 438.5, Reina 339, Graham 317, crown 305.5 |

- **Land ran out where the table lived.** Provinces 5 and 6 share a coast. At ×2 one harvest square is 20 a year, so the shortage didn't hurt anyone yet; it would have at ×4 from Year 12, when the game was already over.
- **The crown paid three quarters of every square,** and still had the 160 for the Wall in Year 8 alone. Paddy taxed lower in Years 8 and 9 than in the first take, and the peasants ended richer.
- **The pieces, not the land, decided the seats.** Graham held back the last Bowl at a price no one would pay, which stopped Silke's climb into his seat (the first take's Year 8) and Reina's into the throne. With the Pagoda ending the game before Year 9's auction, holding the Bowl was worth a win to him.
- **What it says about the rules.** On a deck where land opens early at ×2, scarce land is a mild constraint: it stops the over-buying the one-square take showed, without starving anyone. It bites only after a second doubling. A game that ends early never meets it.

## The deck search

`deck_scout.py` shows what a deck does to each year but not whether the works can be built. The Director wrote a scratch model, outside the repo, that plays a deck with a plain policy: tax, one project a year, land up to bad-harvest break-even once it opens, a crown in debt shutting land, and knobs for grain lost at auction, tax rate, the crown's reserve and lending. On seed 20261027, the two earlier games' deck, it stalls at 120–240 built, as both games did.

Of seeds 1–20000, about a fifth finish the works under a harsh policy. Most of those finish only because no population card arrives before Year 7, which would make a dull game. 721 have the doubling first in Years 4–6, fail without land and finish with it; five finished by Year 10 at every stress setting. 8535 was the safest of those.

The model was close on the timing (it predicted Year 9–10) and, with 2 × 2 squares, on the land too: it bought about 11 squares, and the board held 32 harvest squares by Year 8, against 38 single squares in the first take.

**Worth considering for the scout:** a "works finished by year N" measure, under a plain policy like the model's, would let a Director find decks like this without a scratch script. The scout is shared, so that's Manish's call.

## Rules findings

- **The last work ends the game at the moment it stands, before the auctions** (§18). With the Pagoda compulsory in any round nothing else is built, the Emperor who holds the throne when only the Pagoda is left can end the game, and win, in the public-works step. In both takes that cut off a set: in the first, Reina's one piece; in the replay, Silke's and Graham's. Nobody objected, and it's the rules as written, but it hands the ending to the sitting Emperor. If that's unwanted, a ruling could have the round finish, or the Pagoda go up last.
- **The table jobs need their prompts.** This table ran the harvest and the tax as plain narration from Chapter 1, so in a year that ends at the public-works step only the I Ching reader and the Emperor would have had a turn. From Year 9 each job got its holder's prompt, as `STORYTELLER.md` asks.
- **The Wall in one project.** All four links above Province 1 went up in one year (N13), 160 at once, in both takes.
- **A crown subsidy drives land,** where there is room: five a square (Year 5) and ten (Years 7–8, first take) were enough to make land the obvious buy for every peasant, past need. With 2 × 2 squares, room ran out before need did.
- **No ruling needed during play.** The Storyteller's precedents are in the ledger.

## Tools

No shared tool was changed. For the guides (the Storytellers' notes, kept in the shared notes folders):
- **`build()` needs `key=` and `at=` for a palace or the Pagoda,** or `all_built()` doesn't count it.
- **`briefs.py ... launch --menu f --land` drops the land block;** `launch:free --menu f --land` keeps it.
- **After a seat change, salary keys are the appointee's new seat.** One salary went to the wrong seat in Year 4 and was corrected in the engine and the snapshot. The two diaries that quote the wrong figures stand word for word.
- **An en dash in a Bash command fails outright** in this shell; diary prompts and ledger edits went through Python files.
- **A prompt built too early** was caught before sending, deleted, and rebuilt with the player's `seen.json` index reset (twice in the first take, twice in the replay).
- **`briefs.py heard` strips a leading quote** from a say that starts with a quoted card name, and addresses a whisper wrapped in quotes to `" Silke`; fixed by hand in `talk.jsonl` (replay, Year 9).
- **`tools/replace_land.py --until 7`** cut the script and re-placed Years 5–6's land cleanly.

## Usage

| Chapter | 5-hour window | Weekly | Storyteller context, start → end |
|---|---|---|---|
| 1 (Years 1–2) | 14% → 16% | 30% → 31% | 112k → 271k |
| 2 (Years 3–4) | 16% → 18% | 31% | 116k → 303k |
| 3 (Years 5–6) | 19% → 21% | 31% → 32% | 108k → 380k |
| 4 (Years 7–8, replay) | not shown | 2% → 3% | 144k → 320k |
| 5 (Year 9, replay) | not shown | 3% → 4% | 105k → 238k |

The figures are for the whole account, so they include the other games running at the same time; the replay ran on a later weekly window. The replay parked three Storytellers; the spare was never needed.

## Continuity and drift

- **Voices held** through three seat changes and a cast of fresh agents for the replay. Paddy stayed earnest and kept every promise. Graham counted and wrote things down. Silke remembered and paid back. Reina managed, and praised the man who took her throne.
- **Grudges.** Graham took Silke's seat in Year 3 over a Year 1 grudge. In the replay Silke never got hers back: she turned down his Jar-for-Bowl trade because "I've had his promises before".
- **Promises.** Every public promise was kept, including the Emperor's works promises; Paddy's Year 9 salaries were never due, since the game ended first. The one whispered debt (Year 6) was repaid in public.
- **Safeguards.** None tripped. No agent was asked for its reasoning, and no transcript was read.
