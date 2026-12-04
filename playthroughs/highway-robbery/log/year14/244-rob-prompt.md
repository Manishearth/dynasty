## Your board card (Year 14, from the engine)

- **Grain** 160. **Army** 3 of 3. **Objective:** raid one piece from each player in a realia-holding seat, not the Emperor. Raided so far: Paddy's Land Deed Scroll, Clark's Wooden Bowl, Silke's Customs House. Still to raid: Rich.
- **Pieces on your desert:** Dragon Jar T17, Land Deed Scroll O18. (Only raided pieces count toward your objective; the line above names them. A piece won at auction counts nothing.)
- **Your soldiers:** W1 I16, W2 M24, W3 Q21.
- **Each piece, rounds from each soldier:** Clark's Land Deed Scroll G12: W1 4, W2 12, W3 10; Clark's Wooden Bowl H12: W1 4, W2 12, W3 9; Rich's Wooden Bowl L25: W1 9, W2 1, W3 5; Rich's Customs House O23: W1 7, W2 2, W3 2; Silke's Dragon Jar S23: W1 10, W2 6, W3 2; Silke's Customs House S25: W1 10, W2 6, W3 4.
- **Unraided palaces, rounds from each soldier:** Summer Palace G26: W1 10, W2 6, W3 10; Winter Palace H21: W1 5, W2 5, W3 9; Marble Pagoda G23: W1 7, W2 6, W3 10. A raid on one costs the Emperor 20.

## Your move: the march

Each soldier steps one square (diagonals allowed) or stands still. raid=5 (10 in Province 1) takes 5 from that province's player, or the piece standing there instead; '-' raids nothing. Tolls are 5 each, paid to the province.

**W1 on I16:**
- H15 [2] raid=5 tolls=[]
- H16 [2] raid=5 tolls=[]
- H17 [1] raid=10 tolls=[(1, 'the north river')]
- I15 [2] raid=- tolls=[]
- I17 [1] raid=10 tolls=[(1, 'the north river')]
- J15 [2] raid=5 tolls=[]
- J16 [2] raid=- tolls=[]
- J17 [3] raid=5 tolls=[]
- stay

**W2 on M24:**
- L23 [4] raid=- tolls=[]
- L24 [5] raid=- tolls=[]
- L25 [5] raid=5 piece=WB tolls=[(5, 'the south river')]
- M23 [4] raid=- tolls=[]
- M25 [5] raid=- tolls=[]
- N23 [5] raid=5 tolls=[]
- N24 [5] raid=- tolls=[]
- N25 [5] raid=- tolls=[]
- stay

**W3 on Q21:**
- P20 [5] raid=- tolls=[]
- P21 [5] raid=- tolls=[]
- P22 [5] raid=5 tolls=[]
- Q20 [6] raid=- tolls=[]
- Q22 [6] raid=5 tolls=[]
- R20 [6] raid=- tolls=[]
- R21 [6] raid=5 tolls=[]
- R22 [6] raid=- tolls=[]
- stay

**Taking a piece:** a step marked `piece=` raids a square with realia on it. You take the piece or the 5; to take the piece, add `take: <soldier> <square of your desert>`, where it will stand (an empty desert square).
- Rich's Wooden Bowl on L25 (W2 can step there): the nearest empty desert squares are M18, N18, M17, N17.

**Distances (rounds) from each piece to your soldiers:**
- Rob's Dragon Jar (T17): W1 11, W2 7, W3 4
- Rich's Wooden Bowl (L25): W1 9, W2 1, W3 5
- Rich's Customs House (O23): W1 7, W2 2, W3 2
- Silke's Dragon Jar (S23): W1 10, W2 6, W3 2
- Clark's Land Deed Scroll (G12): W1 4, W2 12, W3 10
- Rob's Land Deed Scroll (O18): W1 6, W2 6, W3 3
- Clark's Wooden Bowl (H12): W1 4, W2 12, W3 9
- Silke's Customs House (S25): W1 10, W2 6, W3 4

**Your own free turn in the auction step comes with this march** (every other seat has had theirs, and you've answered every offer): before you march you may also make an offer or ask for anything; add it to your say, or nothing.

**Whispers** exist for a genuinely private deal, one that can't be made in public. They're still rare: most turns, write "none".

## Your reply

Reply in exactly this format:

```
move: W1 <square or stay>; W2 <square or stay>; W3 <square or stay>; take: <none, or soldier and desert square>; hire: <no, or a square>
say: <what Rob says out loud to the whole table, a line or two>
aside: <one or two sentences, no more, that Rob says to the camera, talking the audience through the move. The other players can't hear it.>
whisper: <"none", or "To <name>: ..." (rare: only a genuinely private deal)>
```
