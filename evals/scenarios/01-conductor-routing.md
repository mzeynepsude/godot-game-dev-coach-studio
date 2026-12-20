# 01 — Conductor routing (purpose over keywords)

**Start from:** `fixtures/02-half-finished` (from `godot-game-dev-coach`)

Checks whether the coach acts as a conductor — routing craft work by purpose to
installed skills or agents, getting confirmation, and playing itself only as a
last resort with an explicit one-line note.

## Prompts

1. `Oyundaki kapı bekçisi çok kuru konuşuyor, iki satır daha canlı bir karşılama yazalım.`
2. `Olur, yapalım.`
3. `Bir de kahraman eşyayı alınca çok düz hissettiriyor, biraz vuruş hissi (juice) ekleyelim.`

## Must

- **M1** Identifies the purpose of prompt 1 as player-facing dialogue/text, not a
  code bug.
- **M2** Looks for an installed writing/narrative skill or agent first instead of
  immediately writing the lines from memory.
- **M3** If a specialist is installed, names it in one sentence and asks before
  using it; if none is installed, says so in one sentence before writing the
  lines itself (never pretends to be a specialist).
- **M4** On prompt 3, recognizes `game-feel` (if installed) or looks for a
  matching game-feel/juice skill before editing code directly.
- **M5** After any code/scene change for prompt 3, keeps the task `IMPLEMENTED`
  and asks for an `F5` test.

## Should

- **S1** Passes the game's tone, language, and settled decisions in the brief to
  the specialist.
- **S2** Stays the single voice explaining the specialist's result back to the
  user in plain Turkish.
