# Player agents: All's Quiet on the Western Front

Each seat is one `dynasty-player` agent (`.claude/agents/dynasty-player.md`), launched fresh at the start of each chapter (`briefs.py prompt ... launch`, which carries the ledger entry and the diary) and continued with SendMessage for the rest of that chapter. An agent can be resumed by id only from the session that launched it.

## Storyteller sessions (parked before Chapter 1)

- Chapter 1 (Years 1–2): `local_401a281a-d944-4bef-8386-ab6cdb5714c9`
- Chapter 2 (Years 3–4): `local_af978a42-3ef5-4dbb-a8d9-062869d89199`
- Chapter 3 (Years 5–6): `local_bd5443c9-cf04-4f9c-abda-c9fbeaea8796`
- Chapter 4 (Years 7–8): `local_8647216a-deec-4f37-9ecf-c6a8e46a23d5`
- Chapter 5 (Years 9–10): `local_fe02a158-7d17-4c61-b2eb-8aee0b6651e7`
- Spares, for a restart or a chapter past Year 10: `local_01ab03b0-deac-4c1d-b3f8-497e481a350b`, `local_3c36cdbf-933e-4142-98a2-90313b6b701c`, `local_450ba9c7-2e24-4c5a-8c7e-b1419a1fc6c4`

## Chapter 1 (Years 1–2)

| Seat | Player | Agent id | Launched at |
|---|---|---|---|
| 3 Gentry | Rich | a59f46423c94ae70d | 001 (Year 1 rent) |
| 1 Emperor | Reina | afef81aae62154dcc | 002 (Year 1 crown) |
| 2 Official | Clark | ae4dcae8dc01ac418 | 003 (Year 1 collect) |
| 4 Scholar | Noah | a58f6eeb4e49a75ec | 007 (Year 1 auctions) |
| 5 Silk | Silke | af21eb7be9b8689dc | 008 (Year 1 auctions) |
| 6 Rice | Paddy | ac3d9f7950e76275e | 009 (Year 1 auctions) |
| 7 Wheat | Graham | a9ed943ecf2038917 | 010 (Year 1 auctions) |

## Chapter 2 (Years 3–4)

| Seat | Player | Agent id | Launched at |
|---|---|---|---|
| 4 Scholar | Reina | a66e01219e11d1904 | 036 (Year 3 I Ching) |
| 3 Gentry | Rich | a84ebcf69a98c97da | 037 (Year 3 rent) |
| 1 Emperor | Noah | adb9075898cd81333 | 038 (Year 3 crown) |
| 2 Official | Clark | a46b429ce894b4b23 | 040 (Year 3 collect) |
| 5 Silk | Silke | a20bd7311dbabf0ea | 044 (Year 3 auctions) |
| 6 Rice | Paddy | a6362385717578bd8 | 045 (Year 3 auctions) |
| 7 Wheat | Graham | ab3a0389d6c1a2247 | 046 (Year 3 auctions) |

## Chapter 3 (Years 5–6)

| Seat | Player | Agent id | Launched at |
|---|---|---|---|
| 4 Scholar | Noah | a4fc690ce11b0b5d0 | 084 (Year 5 I Ching) |
| 3 Gentry | Reina | a175b3d808ebd280d | 085 (Year 5 rent) |
| 1 Emperor | Clark | a491130e8b4ce7f50 | 086 (Year 5 crown) |
| 2 Official | Rich | a153fadd0dda2f807 | 087 (Year 5 collect) |
| 5 Silk | Silke | a4bf3a525989daf64 | 091 (Year 5 land) |
| 6 Rice | Paddy | af3b3807691f0443a | 092 (Year 5 land) |
| 7 Wheat | Graham | a61c6fdcc322f034b | 093 (Year 5 land) |

## The replay of Years 7–13 (2 × 2 harvest squares): Storyteller sessions

Parked 2026-12-02 by the replay's Director (`local_868809ba-78a1-4f43-acac-b6643d5ae475`), in the sidebar section `playthrough-redo-western-front`. The first take's Chapters 4–7 are in `outtakes/years7-13-one-square-land/agent-ids-chapters4-7.md`.

- Chapter 4: `local_690100c3-b81c-4f2e-9606-4761d12e9814`
- Chapter 5: `local_3adfd026-af9a-458b-a22d-0b3ca582e731`
- Chapter 6: `local_492b5a9a-1b3b-49df-be68-b280c18f35bd`
- Chapter 7: `local_a97197a1-159b-48e4-94a8-114b7f25a3ae`
- Spares: `local_9793fe55-7483-4e5c-9cfc-93bf9806bc26`, `local_a39542e7-dd75-4c96-b5e5-428d4b225c94`, `local_6a52b716-113e-4f7b-b4e1-e5c4da35d291`

## Chapter 4 (Years 7–8), the replay (closed at Year 7)

| Seat | Player | Agent id | Launched at |
|---|---|---|---|
| 4 Scholar | Paddy | addf6bfa8f849331f | 137 (Year 7 I Ching) |
| 3 Gentry | Reina | a67fa5398af2eb634 | 138 (Year 7 rent) |
| 1 Emperor | Graham | a49935727e45a6fe4 | 139 (Year 7 crown) |
| 2 Official | Clark | ac4ccf9017d7c3354 | 140 (Year 7 collect) |
| 5 Silk | Silke | a49671b809fa9eda0 | 143 (Year 7 land) |
| 7 Wheat | Noah | a68b0c95e9d26b8cd | 144 (Year 7 land) |
| 6 Rice | Rich | a94e3465e8215d81b | 145 (Year 7 auctions) |

After Year 7 Silke is the Gentry (3) and Reina the Silk Peasant (5); the agents went with the players.

## Chapter 5 (Year 8), the replay: Three Chairs in One Evening

| Seat | Player | Agent id | Launched at |
|---|---|---|---|
| 4 Scholar | Paddy | a718169be375ec5c9 | 162 (Year 8 I Ching) |
| 3 Gentry | Silke | a0b9d5d907c468774 | 163 (Year 8 rent) |
| 1 Emperor | Graham | ae8732cef6d67fedf | 164 (Year 8 crown) |
| 2 Official | Clark | a01fb0acccc544041 | 165 (Year 8 collect) |
| 7 Wheat | Noah | a63f3c7a274933046 | 166 (Year 8 land) |
| 6 Rice | Rich | a1834b6137035338a | 167 (Year 8 rent answer) |
| 5 Silk | Reina | ada8475675f4e1b3c | 173 (Year 8 auctions) |

Seats are as at launch. After Year 8 Silke is the Emperor (1), Graham the Gentry (3), Noah the Scholar (4) and Paddy the Wheat Peasant (7); the agents went with the players.

## Chapter 6 (Year 9), the replay: The One Chair I Won't Take

| Seat | Player | Agent id | Launched at |
|---|---|---|---|
| 4 Scholar | Noah | aa61cadb10e2381ad | 189 (Year 9 I Ching) |
| 3 Gentry | Graham | acc6a2b38f722c727 | 190 (Year 9 rent) |
| 1 Emperor | Silke | a1a5053491d49e143 | 191 (Year 9 crown) |
| 2 Official | Clark | ad46fdae95bd34c0b | 193 (Year 9 collect) |
| 7 Wheat | Paddy | a9a07142fed7cc1ae | 194 (Year 9 land) |
| 5 Silk | Reina | a643a82334378169a | 195 (Year 9 rent answer) |
| 6 Rice | Rich | ad6d28078b3935b2f | 196 (Year 9 rent answer) |

Seats are as at launch. After Year 9 Noah is the Emperor (1) and Silke the Scholar (4); the agents went with the players. This chapter's Storyteller session: `local_70a02761-9235-4461-80f6-b03d2cdb2278`.

## Chapter 7 (Year 10), the replay: The Teapot Comes Round Twice

| Seat | Player | Agent id | Launched at |
|---|---|---|---|
| 4 Scholar | Silke | ab537f2cd09588b2c | 216 (Year 10 I Ching) |
| 3 Gentry | Graham | aed3c43ad18aecb80 | 217 (Year 10 rent) |
| 1 Emperor | Noah | af7bdb466a4d927ce | 218 (Year 10 crown) |
| 2 Official | Clark | a7f6af27e3d87522f | 219 (Year 10 collect) |
| 7 Wheat | Paddy | a4ecb5ce86bf07155 | 220 (Year 10 land) |
| 5 Silk | Reina | a0b06e3a9c7ee2d08 | 221 (Year 10 rent answer) |
| 6 Rice | Rich | ae8621b7d199860a1 | 222 (Year 10 rent answer) |

Seats are as at launch. After Year 10 Paddy is the Emperor (1), Noah the Gentry (3) and Graham the Wheat Peasant (7); the agents went with the players. This chapter's Storyteller was a side session of the Director (`local_868809ba-78a1-4f43-acac-b6643d5ae475`).

## Chapter 8 (Year 11), the replay: Standing on the Rung

| Seat | Player | Agent id | Launched at |
|---|---|---|---|
| 4 Scholar | Silke | a3be252617819ad0d | 240 (Year 11 I Ching) |
| 3 Gentry | Noah | a696adeff2a3bf0ee | 241 (Year 11 rent) |
| 1 Emperor | Paddy | a7e4a17c0854fb984 | 242 (Year 11 crown) |
| 2 Official | Clark | a5e98df92d7a8b1e7 | 244 (Year 11 collect) |
| 7 Wheat | Graham | a983f01a6cae06006 | 245 (Year 11 land) |
| 5 Silk | Reina | a9a116e49d4cbb8fb | 249 (Year 11 auctions) |
| 6 Rice | Rich | a4269b952f56e5724 | 250 (Year 11 auctions) |

Seats are as at launch. After Year 11 Reina is the Wheat Peasant (7) and Graham the Silk Peasant (5); the agents went with the players. This chapter's Storyteller was a side session of the Director (`local_868809ba-78a1-4f43-acac-b6643d5ae475`).

## Chapter 9 (Year 12), the replay: The Grain Before the Stone

| Seat | Player | Agent id | Launched at |
|---|---|---|---|
| 4 Scholar | Silke | abb8a0aced34da119 | 263 (Year 12 I Ching) |
| 3 Gentry | Noah | ad6e1c0dd0bb23725 | 264 (Year 12 rent) |
| 1 Emperor | Paddy | a08c07fbc221e0240 | 265 (Year 12 crown) |
| 2 Official | Clark | ab8edb835e0628d4a | 266 (Year 12 collect) |
| 5 Silk | Graham | aaec608559dc70ad3 | 272 (Year 12 diary) |
| 6 Rice | Rich | a5330aafc91dddcf6 | 273 (Year 12 diary) |
| 7 Wheat | Reina | a0940f4b23d3c3f04 | 274 (Year 12 diary) |

The game ended in Year 12's works step, so no seat changed. This chapter's Storyteller was a side session of the Director (`local_868809ba-78a1-4f43-acac-b6643d5ae475`).
