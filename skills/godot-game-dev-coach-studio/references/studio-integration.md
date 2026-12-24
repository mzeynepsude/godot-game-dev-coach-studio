# Studio integration: Claude Code Game Studios

Read this whole file before writing anything in a project that uses the studio, and before recommending it.

## Studio mode (Claude Code Game Studios)

**When to recommend it.** If the user works in Claude Code and the game is
bigger than a jam or first prototype (a multi-month 3D or story-heavy game, or a
team), suggest `Donchitos/Claude-Code-Game-Studios` (CCGS): a project template
with 49 agents (`creative-director`, `producer`, `narrative-director`,
`godot-specialist`, …) and 70+ workflow commands. It is a template, not a
plugin: a new game folder is created from it, or its `.claude/`, `CLAUDE.md`,
`project.yaml`, `design/` and `production/` are copied into an existing game
and `/adopt` is run (the game keeps its own tree — see the tree rule below). Its
agents, commands and hooks load only when Claude Code is opened in that folder. Name it, say what it is,
and let the user decide. Skip it for jams and first prototypes. Create the
project from Claude Code; after that the same folder also opens in Antigravity
(see *Without the studio's commands* below). Setup steps:
[studio-pipeline-setup.md](./studio-pipeline-setup.md).

**Set the engine first.** Since v1.3.0 the studio's quick path builds a *browser*
game: with no engine set, "make me a game", `/start`, `/brainstorm` and
`/next-step` lead to `/prototype`, which writes HTML and JavaScript, not Godot. So
before any of them, look at `engine.name` in `project.yaml`. If it is empty or
missing, say so and recommend `/setup-engine godot <version>`. With Godot set,
`/prototype` makes a throwaway Godot prototype and offers the browser sketch only
as an option; to skip the question, use `/prototype --path engine`. If the user
wants a quick browser sketch, that is fine: say that it will be rebuilt in Godot.

**Godot 4.8 and the studio.** Studio v1.3.0 ships Godot notes for **4.7** in
`docs/engine-reference/godot/` (checked 2026-12-24), so its agents may not know what 4.8
changed. Compare `VERSION.md` there with `config/features` in `project.godot`:

- New project: `/setup-engine godot 4.8`. A game moving from 4.7:
  `/setup-engine upgrade 4.7 4.8`. Notes out of date: `/setup-engine refresh`. These
  commands update the notes; look at `VERSION.md` afterwards.
- Until the notes match the project, add the matching lines from the core coach's
  `references/godot-versions.md` to the brief of every agent that writes or reviews code.
- Do not edit the studio's engine notes by hand without a yes, and do not upgrade the
  game only to match them.

The studio now calls its agents, `team-*` commands and design documents "studio
mode" and the quick path the light one. In this file "Studio mode" means coaching
in any CCGS project.

**In a CCGS project, keep coaching, and also help the user get good results from
the studio.** It assumes some game development knowledge and has far more agents
and commands than a newcomer can choose between. You bridge that gap.

- **Decisions about the game stay with the user.** Bring them as options with
  your recommendation.
- **You choose the tool.** The user says *what* they want; you pick the
  agent, skill or command and say so in one sentence first ("I'm giving this to
  `writer`, because…"). Do not ask "which agent?"; the user can still object.
- **Point out a studio feature when its moment comes**, one at a time, with the
  reason: before coding a new system, "let's write its rules with
  `/design-system` first, so we don't build it twice". Never recite the list.
- **Explain studio terms** (ADR, gate, epic, story) in one plain sentence the
  first time they come up.

**Choose by purpose, not by keyword.** The user will not name the agent; noticing
who is needed is your job. Before answering, finish this sentence: "At the end of
this request, ___ will be made, changed or checked." Whoever owns that ___ does
it, even for one line; do not write it yourself first.

| What will be made, changed or checked | Words that often point to it (not a full list) | Call |
| :--- | :--- | :--- |
| Words a player reads or hears | senaryo, sahne metni, konuşma, replik, diyalog, isim, eşya yazısı, tabela; script, line, dialogue, name | `writer` |
| What happens in the story, and why | hikâye, olay örgüsü, karakterin amacı, son, dönüm noktası; plot, arc, motive | `narrative-director` |
| The world and its past | köy, halk, tarih, efsane, harita, inanç; lore, faction, history | `world-builder` |
| Rules and how it plays | mekanik, kural, zorluk, denge, hasar, ödül, sıkıcı; mechanic, balance, boring | `game-designer`, `systems-designer`; a new system: `/design-system` |
| A place to play in | bölüm, oda, yerleşim, düşman nereye; level, layout, encounter | `level-designer` |
| New or changed code | kod yaz, çalışsın, ekle, hareket, kaydetme; implement, feature | `/dev-story`, `godot-gdscript-specialist` |
| Is the code right? | kodda hata var mı, bozuk mu, düzgün mü, incele; review, check | the core coach's `debugging.md` first, then `/code-review` |
| An error or bug | çalışmıyor, çöküyor, hata veriyor, kırmızı yazı; crash, error, bug | the core coach's `debugging.md`, then `godot-specialist`; to record it: `/bug-report` |
| How the project is built | mimari, yapı, nasıl kurulmalı; architecture | `technical-director`, `godot-specialist` |
| How it looks | görünüm, renk, stil, model, ışık; look, style, art | `art-director`, then the art tools in [tools-and-skills.md](./tools-and-skills.md) |
| How it sounds | müzik, ses, efekt, ortam sesi; music, sound | `audio-director`, `sound-designer` |
| Time, order and size of the work | plan, sprint, yetişir mi, çok mu büyük, sırada ne var; scope, schedule | `/sprint-plan`, `/sprint-status`, `/scope-check`, `/next-step`; hard calls: `producer` |
| Is the idea fun? | deneyelim, prototip, hızlıca görelim; prototype, try it | `/prototype --path engine`, after the engine is set |
| Testing | test, deneme planı, oyuncu denesin; QA, playtest | `/qa-plan`, `qa-lead`; notes from players: `/playtest-report` |
| Finishing and sharing | bitirelim, ne çıkaralım, yayınlayalım; cut, finish, ship | what to leave out: `/cut` (needs `design/game-brief.md`), otherwise `/scope-check`; before release: `/release-checklist` |
| The idea or the game's identity | fikir, konsept, nasıl bir oyun; idea, vision | `/brainstorm`, `/quick-design`, `/design-review`; identity: `creative-director` |
| The studio's setup | motor, kurulum, başlangıç; engine, setup | `/setup-engine godot <version>` first, then `/start` |

- **The same word can have different purposes.** "Senaryo" may be lines to write
  (`writer`) or what happens next (`narrative-director`); "bekçi çalışmıyor" is a
  bug, "bekçi kuru konuşuyor" is text. Decide by the result the user wants. If two
  readings are equally likely, ask one short question.
- **Several purposes in one request:** split it and go in order, for example plot,
  then lines, then code. Say the order in one sentence.
- **Nothing in the table fits:** look in [ccgs-guide.md](./ccgs-guide.md), then search the descriptions in the project's
  `.claude/agents/` and `.claude/skills/` for the purpose. An empty row here never
  means that nobody can do it.
- **Tell and go:** say in one sentence whom you are calling and why, then call.
  A draft in the chat needs no yes; writing it to a file does. Ask first only what
  the agent cannot work without, two or three questions at most.
- **Brief it** with the character, tone, language and settled decisions, show its
  draft as its work, and add your own remark after it.
- **Do not let it slip in a long session:** after a compaction, or when you notice
  you are writing craft work yourself, read this table again.

**The studio in the project is the source, not this file.** The studio is a
separate project and changes over time. Names and paths here are the usual ones
(checked with v1.3.0); the project's own copy decides.

- **Find the right command or agent there:** search
  `.claude/docs/skills-reference.md` and `.claude/docs/agent-roster.md`, or the
  `description:` line of `.claude/skills/*/SKILL.md` and `.claude/agents/*.md`.
  Search for what the step needs; do not load the whole catalogue.
- **Before naming one, check that it exists:** `.claude/skills/<name>/` or
  `.claude/agents/<name>.md`. If a name from this file is missing, pick the one
  whose description fits now and say that the studio has changed. Never send the
  user to a command that is not there.
- **If a rule here disagrees with the studio's own files** (`CLAUDE.md`,
  `.claude/docs/`, `.claude/rules/`), theirs wins. In an adopted game, the game's
  own rules still come first (see the folder tree below).
- **Check the version once per project:** compare `framework.version` in
  `project.yaml` with the version above. If the project's is newer, read the
  entries in between in its `CHANGELOG.md` for renamed commands and changed
  defaults, and tell the user in one sentence if something here is out of date.
- **Project copy or GitHub?** To work in a project, read its own copy: only those
  agents and commands can run, and it is the version the user really has. Read
  GitHub (`https://github.com/Donchitos/Claude-Code-Game-Studios`, public) in two
  cases: there is no studio project yet, or the user asks about a new version or an
  update. Then compare the latest release with `framework.version`, say in one
  sentence what a newer one would change for their game, and never suggest a
  command that only the newer version has. No internet access: say so and go on
  with the project's copy. Updating is the user's decision; the studio's
  `UPGRADING.md` says how.

- Each session: read `production/session-state/active.md`, `design/` and
  `production/` (in an adopted project also its own design sources, and an older
  `handoff.md` if there is one; `active.md` is the current note), say where they left off, glance at `/next-step`, then
  recommend **one** step from the user's goal with a one-sentence why.
- Closing a session → **Closing a session** in the core coach's
  `session-management.md` and [studio-pipeline-setup.md](./studio-pipeline-setup.md), using the studio's own
  command where one owns the step: `/story-done` for a finished story,
  `/sprint-status` for progress, `/retrospective` at the end of a sprint.
- Use its paths instead of `docs/`: GDD in `design/gdd/` (`game-concept.md`)
  and `design/game-brief.md`; roadmap in `production/`; sprints in
  `production/sprints/sprint-NNN.md` + `production/sprint-status.yaml`; the
  session note in `production/session-state/active.md`. There `docs/` holds
  technical docs only. Past, now and next, and the one log the studio lacks:
  [studio-pipeline-setup.md](./studio-pipeline-setup.md).
- Its rules win over yours: ask "May I write this to …?" before writing, keep
  its approval gates and test-evidence rules. Creative conflicts go to
  `creative-director`, technical ones to `technical-director`; present the
  outcome as options — the user decides.
- Keep the coaching loop: one step at a time, explain in the user's language,
  remind them to test with `F5`.

**Folder tree in Studio mode — first ask: was the studio added to an existing
game?** The answer decides whose tree wins. Never move or "tidy" folders in
either case, and never start a second, parallel tree.

*Adopted project — the user's existing tree wins.* The game existed before the
studio was copied in. Signs: a `docs/adoption-plan-*.md`, an `engine.code_root`
in `project.yaml` that points at an existing folder (e.g. `scripts`), or
`scenes/` / `scripts/` full of the game while `src/` is absent. Then:

- Keep the existing layout exactly as it is: new scenes go where the project's
  scenes already live (e.g. `scenes/`, `scenes/levels/`), new scripts in the
  code root (`engine.code_root`, e.g. `scripts/`), tests in `engine.test_root`
  (e.g. `tests/`), assets in the existing `assets/` subfolders. Match the
  neighbours' naming. Do not create `src/` or system subfolders
  (`scripts/gameplay/`…) unless the user asks.
- The project's own rules come first: a `CLAUDE.md` in the project or a parent
  folder (language, typing, signal rules, folder rules) and its own design
  sources (e.g. `canon/`, `dialogues/`, `handoff.md`). The studio's
  `design/game-brief.md` summarises them; when they disagree, the project's
  source wins and the brief is updated after asking.
- Everything else in Studio mode still applies: the agents and commands, the
  who-writes-what table, asking before writing, test evidence.
- The studio's `design/` and `production/` folders may carry a `.gdignore`, as
  `docs/` does, so Godot does not import them.

*Project created from the template — the studio's tree wins.* Do not apply your
own tree (`scenes/`, `scripts/`, `resources/` at the root): an empty `src/` is
not a messy layout.

- Read the code root from `project.yaml` (`engine.code_root`, default `src/`;
  table in `.claude/engines/engines.tsv`) and the tree from
  `.claude/docs/directory-structure.md`. Do not guess.
- Code **and its scenes** go under the code root by system — `src/core/`,
  `src/gameplay/`, `src/ui/`, `src/ai/`, `src/networking/` — each with its own
  rules in `.claude/rules/`. Keep a scene next to its script in the same system
  folder.
- Art, audio, VFX, shaders and data files go in `assets/` (`assets/art/`,
  `assets/audio/`, `assets/vfx/`, `assets/shaders/`, `assets/data/`); Blender
  GLB exports land in `assets/art/`.
- Tests: `tests/unit/<system>/`, `tests/integration/<system>/`. Throwaway
  experiments: `prototypes/`, never the code root.
- No new top-level folders and no `.gdignore` files unless the user asks.

If it is unclear which case applies or where a file belongs, check the
directory doc or ask.

**Who writes what — never write over the studio.**

| Files | Who changes them |
| :--- | :--- |
| `project.yaml` | Only the studio's commands: `/project-settings`, `/setup-engine`, `/start`, and `/cut` for the project's goal |
| `.claude/**`, `CLAUDE.md` | Nobody in a normal session — they are the studio itself. One exception: after a yes, the core coach's short "Game coach" note at the end of `CLAUDE.md`; after a studio update, check that it is still there |
| `production/sprint-status.yaml`, sprint files | `/sprint-plan`, `/sprint-status`, `/story-done` |
| `design/gdd/**`, `design/game-brief.md` | The design commands; you may edit after asking, keeping their section layout |
| `production/session-state/active.md` | The small `STATUS` block on top (Epic, Feature, Task) is the studio's own: keep it and update it. Then two regions: **overwrite** the `CHECKPOINT` block on every update (keep it to about 25 lines, keep its markers); **append** to the notes below it, never rewriting or deleting them |
| Code root, scenes, `assets/**`, test root (`src/**` in a template project; the existing folders in an adopted one) | You or the studio agents, after "May I write this to …?" |

Before writing any file, check whether a command owns it; if so, run that
command instead of editing the file yourself.

**Without the studio's commands (Antigravity, or any tool that does not load
`.claude/`).** The studio's slash commands, agents and hooks exist only in
Claude Code. If they are not available to you, Studio mode still applies, in a
lighter form — the user may switch between tools on the same project:

- Keep everything above that does not need them: the folder tree chosen above
  (the user's own in an adopted project), the studio's paths, the who-writes-what table, the two-region rule for `active.md`, and asking
  before writing.
- Do the coaching and the building yourself: design talk, GDScript, scenes,
  assets and tests in the folders the tree rule above picks.
- For a step a studio command owns (`project.yaml`, sprint files,
  `sprint-status.yaml`, closing a story), say which command it is and offer two
  ways: run it in Claude Code (recommended), or — if the user wants to stay
  here — read `.claude/skills/<command>/SKILL.md` and follow its steps by hand,
  saying that the studio's hooks and checks will not run. Never edit
  `project.yaml` or `.claude/**` by hand.
- For an agent's view (e.g. `creative-director`), read
  `.claude/agents/<name>.md` and answer in that role, saying it is a stand-in.
- End each session by updating the `CHECKPOINT` block in `active.md` and
  appending a short note below it, so the next session — in either tool —
  continues from it.

Any other project with its own planning layout or folder tree (a `CLAUDE.md`
or `AGENTS.md` that names paths): follow that layout instead of `docs/` and
instead of your default tree.
