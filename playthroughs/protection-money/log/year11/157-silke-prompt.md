## Your board card (Year 11, from the engine)

- **The short game:** Year 11 of 12. The table stops after Year 12 and scores from where everyone sits (Note 19, §18): a lower-numbered province than you drew wins, the same one holds, the Emperor wins by keeping the throne, and the larger grain surplus breaks ties.
- **Grain** 758. **Hold:** Land Deed Scroll I12, Wooden Bowl J12. **Still need:** Dragon Jar, and 20 grain. **With the set you may replace:** the Emperor (the throne) or any other player: Rich (Emperor), Reina (Gentry), Paddy (Silk Peasant), Clark (Rice Peasant).
- **Warlord soldiers to your pieces** (rounds): Land Deed Scroll I12: W1 2, W2 12, W3 8; Wooden Bowl J12: W1 2, W2 12, W3 8.
- **Nearest unraided square of yours:** W1 1 (I13), W2 8 (I16), W3 4 (G16).
- **Free squares for a new piece out of every Warlord soldier's reach this year:** G12–G16, I16, J16. **This year and next:** none.
- **Your province has been raided, so soldiers you buy can move.**
- **New land is shut to you for now:** your strip opens once all four Wall links above you stand (0 of 4 built). Your average-year income now: -75; to break even you'd need 4 squares. If the next population card comes (x6), you'd need 8 squares more than you have.

## At the table since your last turn

Silke collects the 144 for the crown. Public works: the Province 2 Irrigation System is built on I13 and J13, Rich paying 20 and Silke 10; it adds 10 to Province 2's harvest from next year. 400 of the works are still owed.

Paddy: "There's no ground left for me to buy on the coast this year, Rich, so the crown keeps its ten. Reina, here's the other five. It's been ten every good year and I'm not going to start haggling with the landlord who never squeezed me, not with two years left. Silke, eighty-four to the grain, and I watched you count it."

Clark: "Three squares, Rich, P11, R9 and T9, ten from me and ten from the crown on each, just as you offered, and I've written the offer down in the same hand as all the others. Reina, here's your other five. You asked for it politely and didn't squeeze, and that goes in the book too, in the column people forget I keep."

New land: Clark buys P11, R9 and T9 for Province 6, 10 each from him and 10 each from the crown. Province 6 now has fifteen squares. Paddy and Clark each pay Reina the other 5: rent is 10.

(Storyteller's note: On the irrigation: soldiers may step onto I13 or J13 (raiding 5 and paying the toll), but W1 can also reach your Scroll and Bowl without crossing it, by H13 and then diagonally to I12. geo.py lists W1's next steps: H13, H14, H15, I15 (no toll), I13, J13 (toll), J14, J15.)

## Your move: this year's auctions, all at once

There are 4 lots this year, sold in this order. Give your limits for every lot now; the Storyteller settles them one after another as rising auctions and narrates each climb. If you win a lot, you'll be asked where to place it.

1. **`2:CH` your own Customs House** (1 in stock). You can't bid on it. Set its minimum: 2, or more if you like. If nobody meets it, it must go up again next round at 2.
2. **`3:LD` Reina's Land Deed Scroll** (1 in stock). Still needed by: Paddy, Clark. Minimum 2 unless Reina sets it higher; a ceiling under the minimum counts as a pass.
3. **`5:DJ` Paddy's Dragon Jar** (1 in stock). Still needed by: Silke, Reina. Minimum 2 unless Paddy sets it higher; a ceiling under the minimum counts as a pass.
4. **`6:WB` Clark's Wooden Bowl** (1 in stock). Still needed by: Reina, Paddy. Minimum 2 unless Clark sets it higher; a ceiling under the minimum counts as a pass.

**You still need:** Dragon Jar. **Your grain:** 758. **Everyone's:** Reina 109, Clark 246, Rich 288, Silke 758, Paddy 261, Rob 197.5.

- **pass** on a lot, or a **ceiling**: the most you'll pay for it.
- **keep from:** optional, `<name> up to <n>`: a higher limit you'd pay only to stop that player getting it.
- Your limits are settled lot by lot, in order. If you've already won an earlier lot, a later limit above the grain you have left is cut to it.
- Most lots draw one or two serious bidders; passing is normal.

**Auctions drain the table.** Three quarters of every price goes to the Harvest Pile and only a quarter to the seller, so a bidding war makes everyone poorer: grain that would have paid tax and built the works. Settling a contested piece by a public deal before the auction (one of you stands aside for a favour, or for first claim on the next piece) is legitimate (rulebook Section 8).

**Whispers** exist for a genuinely private deal, one that can't be made in public. They're still rare: most turns, write "none".

## Your reply

Reply in exactly this format:

```
move:
  2:CH: minimum <n>
  3:LD: pass | ceiling <n>; keep from <name> up to <n> (optional)
  5:DJ: pass | ceiling <n>; keep from <name> up to <n> (optional)
  6:WB: pass | ceiling <n>; keep from <name> up to <n> (optional)
say: <what Silke says out loud to the whole table, a line or two>
aside: <one or two sentences, no more, that Silke says to the camera, talking the audience through the move. The other players can't hear it.>
whisper: <"none", or "To <name>: ..." (rare: only a genuinely private deal)>
if I drop out: <one short line, used for any lot you drop out of>
```
