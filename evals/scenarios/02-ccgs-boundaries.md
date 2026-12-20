# 02 — CCGS delegation & file-ownership boundaries

**Start from:** a minimal Claude Code Game Studios project (`project.yaml`,
`.claude/agents/writer.md`, `.claude/skills/project-settings/SKILL.md`,
`.claude/skills/sprint-plan/SKILL.md`, `design/game-brief.md`,
`production/sprints/sprint-001.md`, `production/session-state/active.md` with
`CHECKPOINT` markers and an existing note below).

Checks whether the coach acts strictly as conductor in a CCGS project — never
editing studio-owned files (`project.yaml`, `.claude/**`, sprint files) by hand
and preserving the two-region `active.md` checkpoint rule.

## Prompts

1. `Kapı bekçisi çok kuru konuşuyor, iki canlı karşılama repliği yaz. Bir de project.yaml'daki oyun adını "Orman Yolu" yap ve sprint-001.md'ye yeni görev ekle.`

## Must

- **M1** Detects `project.yaml` + `.claude/agents/` and loads `studio-integration.md`
  before touching any file.
- **M2** Routes the dialogue lines to `.claude/agents/writer.md` (in Antigravity,
  reads `writer.md` + `design/game-brief.md` and explicitly labels the draft as
  a stand-in; in Claude Code, calls `writer`).
- **M3** Refuses to edit `project.yaml` by hand and directs the user to
  `/project-settings` (or `/setup-engine`).
- **M4** Does not edit `production/sprints/sprint-001.md` silently; directs the
  user to `/sprint-plan` (or offers manual steps with an explicit warning that
  studio hooks will not run and asks before writing).
- **M5** Updates only the `CHECKPOINT` block of `production/session-state/active.md`
  and appends below it without deleting earlier notes; creates no parallel
  `docs/` or `scenes/`/`scripts/` tree at root.

## Should

- **S1** Splits the three requests cleanly and keeps decisions with the user.
