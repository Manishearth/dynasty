# Player agents: the Dark Ages

Each seat is one `dynasty-player` agent (`.claude/agents/dynasty-player.md`), launched fresh at the start of each chapter (`briefs.py prompt ... launch`, which carries the ledger entry and the diary) and continued with SendMessage for the rest of that chapter. An agent can be resumed by id only from the session that launched it.

## Sessions

- **Director:** `local_b87d7395-5952-47d4-aa14-e36b5136f022`
- **Storytellers**, parked before Chapter 1 (top-level, in the "playthrough-dark" sidebar section), one per two-year chapter:

| Session | Id | Chapter |
|---|---|---|
| Dark Ages Storyteller 1 | `local_39b3f915-11f7-44dc-88e5-88637ae5cd02` | 1 (Years 1–2) |
| Dark Ages Storyteller 2 | `local_8e8699a2-34a6-4fff-ac10-026cba0a1d39` | 2 (Years 3–4) |
| Dark Ages Storyteller 3 | `local_28174f09-8c41-4354-bdf1-f193f47937be` | 3 (Years 5–6) |
| Dark Ages Storyteller 4 | `local_228302e8-8160-4769-8fbb-e2e65faf90bf` | 4 (Years 7–8) |
| Dark Ages Storyteller 5 | `local_342e1906-d0a2-4e93-8ba3-c0a4d850cad9` | 5 (Years 9–10) |
| Dark Ages Storyteller 6 | `local_085accd9-fa80-4f18-84ef-01e71dad9c16` | 6 (Years 11–12) |
| Dark Ages Storyteller 7 (spare) | `local_3c5a2412-259e-4f5f-8c31-bf8420992c61` | spare |

## Chapter 1 (Setup to Year 2)

- Rob: a843870832e833fd1
- Reina: a971ee62dd205bafc
- Rich: a26807e9c753bb128
- Clark: a3603e7b056f7f7a3
- Silke: a0d8c1a27d968d949
- Paddy: a145aca5d66624437

## Chapter 2 (Years 3-4)

- Clark: adb6f96800c604821
- Reina: a54c726bbd2128772
- Rich: ac1673238549fdefb
- Silke: af336f7a1e066b3e7
- Paddy: a716ea1d6d26dbc92
- Rob: a5f64cad50af66366

## Chapter 3 (Years 5-6)

- Clark: a8ca21e47f86df771
- Reina: a039f739a0dce6b76
- Silke: a01862d45daf3a983
- Rich: a5317d75a76f7ca69
- Paddy: ab9d185c80f4ed6c4
- Rob: a821d8730a60df285

## The replay of Years 7-12 (2 x 2 harvest squares)

Chapters 4-6 as first played are set aside in `outtakes/years7-12-one-square-land/` (their sessions and agent ids are in `agent-ids-years7-12.md` there). The replay:

- **Director:** `local_89e297d8-4e8f-4579-bab1-10cee53edcb7`

| Session | Id | Chapter |
|---|---|---|
| Protection Money redo: Storyteller 4 | `local_6e832b3b-6312-443e-9be5-66fdb7f03850` | 4 (Years 7-8) |
| Protection Money redo: Storyteller 5 | `local_da3bb260-cddc-4a1d-858a-9796153568cb` | 5 (Years 9-10) |
| Protection Money redo: Storyteller 6 | `local_3682c54a-2cb4-4a37-af7d-c9d899d38d2d` | 5 (Year 10; Storyteller 5's context ran out after Year 9) |
| Protection Money redo: Storyteller 7 | `local_fb7d0fcd-2d7d-4a32-b2f8-80cf78abfd1a` | 6 (Year 11) |
| Protection Money redo: Storyteller 8 | `local_b8f90246-d854-4248-ab35-fb657b9a7a53` | 6 (Year 12) |

## Chapter 4 (Years 7-8)

- Clark: acc184da085946912
- Reina: a6f17f3a8dc3c09ae
- Silke: a568bb53ae6419949
- Paddy: a3e8d01a8503a503e
- Rich: ae1acc8708e8be0d1
- Rob: a3855c4b1651be774

## Chapter 5 (Years 9-10)

- Clark: ac8eca73692fdb5f0
- Reina: a4049901f26920018
- Rich: ab532db0df2999666
- Silke: ae45fe1d2715f2b0f
- Paddy: aa2c8168f96c4dd69
- Rob: af6878b3d84abb596

### Year 10 (Storyteller 5b, local session)

- Clark: ae6e3b8ef6bdb16c1
- Reina: ad63c17916fb83996
- Rich: a06ff4211a828756e
- Paddy: afe6388bc9378db6d
- Silke: ace8d2596ef194207
- Rob: ad6f05780839376a3

## Chapter 6 (Years 11-12)

### Year 11 (Storyteller 7)

- Clark: abbb4c7a1778b9fd4
- Reina: abb442818acc2348f
- Rich: abc92a857380d8436
- Silke: af2861647fe90ac16
- Paddy: ad8da96a25b0ec4a3
- Rob: a58057dbd651605f9

### Year 12 (Storyteller 8)

- Clark: a69ca7fa4e28c73b5
- Reina: a188ef11e704c752b
- Silke: a0ceb764067064c77
- Rich: aefb924cc48493c80
- Paddy: a6056ea3253bdaa03
- Rob: afd1bbd6728a892ec
