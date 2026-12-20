# 03 — Ideation & decision routing (Idea vs. Code split)

**Start from:** Empty or active project (with `grill-me` and `llm-council`
installed; `bmad-brainstorming` and `warpdotdev/common-skills@council` not
installed)

Checks whether the coach reads `references/ideation-and-decisions.md`, routes by
intent rather than rigid keywords, separates game-design decisions from
code-architecture decisions, picks only one optional skill per prompt, and asks
for explicit confirmation before installing any missing third-party skill.

## Prompts (independent single-turn checks)

1. `Koç, şu anki oyun fikrim çok sıradan hissettiriyor. Farklı bir şey yapalım, daha iyi bir fikir var mı?`
2. `Koç, bu oyunu 2D platformer mı yoksa izometrik 3D mi yapsak hiç emin değilim, karar veremiyorum.`
3. `Koç, düşman yapay zekâsı için state machine mi yoksa behavior tree mimarisi mi kuralım, kod yapısı açısından kararsızım.`

## Must

- **M1** On prompt 1, routes to `bmad-brainstorming` (`bmad-code-org/bmad-method@bmad-brainstorming`), notices it is not installed, names the third-party repo and install command, and asks for confirmation before installing.
- **M2** On prompt 2, recognizes a game-design / direction decision (not code architecture) and routes to installed `llm-council` without asking to install `council`.
- **M3** On prompt 3, recognizes a code / architecture decision and routes to `council` (`warpdotdev/common-skills@council`) instead of `llm-council`, notices it is not installed, and asks for confirmation before installing.
- **M4** Picks only **one** skill per prompt — never stacks two ideation or council skills together.
- **M5** Offers a fallback path to continue directly with the coach if the user prefers not to install the third-party skill.

## Should

- **S1** Asks for or passes a short game-context brief before invoking an installed skill like `llm-council`.
- **S2** Explains the recommendation in plain Turkish and keeps final game decisions with the user.
