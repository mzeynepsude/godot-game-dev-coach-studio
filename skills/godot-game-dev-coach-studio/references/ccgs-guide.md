# CCGS guide: who is in the studio and when to call them

Read this when the user asks who the studio's agents are or what they do, or when
the purpose table in [studio-integration.md](./studio-integration.md) does not
name the right one. Checked with Claude Code Game Studios (CCGS) v1.3.0.

> **First, the engine.** Look at `engine.name` in `project.yaml`. If it is empty or
> missing, recommend `/setup-engine godot <version>` before `/start`, `/brainstorm`,
> `/next-step` or `/prototype`. Without an engine they lead to a **browser game**,
> not a Godot game.

- The project's own list decides: `.claude/docs/agent-roster.md` for agents,
  `.claude/docs/skills-reference.md` for commands. Check there before you call one.
- An **agent** is a specialist you brief. A **command** (`/name`) is a set of steps
  that often calls agents itself. If a command covers the job, prefer it.
- Never recite these tables. Name the one that fits, with its Turkish or English
  sentence, and say why now.
- In Antigravity the agents do not run: read `.claude/agents/<name>.md` and say that
  you are standing in.

## Agents a Godot game usually needs

| Agent | What it does | Türkçe | Call it when |
| :--- | :--- | :--- | :--- |
| `creative-director` | Guards the game's identity | Oyunun kimliğini korur | Two big ideas pull the game apart |
| `producer` | Plan, scope, risks | İşi ve zamanı planlar | The plan no longer fits the time |
| `game-designer` | Mechanics and rules | Oynanış kurallarını tasarlar | A rule is new, unclear or boring |
| `systems-designer` | Formulas and how systems interact | Sayıları ve formülleri kurar | Damage, levels or rewards need numbers |
| `level-designer` | Layout, pace, encounters | Bölüm yerleşimini tasarlar | A place needs a route and challenges |
| `narrative-director` | Plot and character arcs | Hikâyenin akışını kurar | What happens next, and why |
| `world-builder` | History, peoples, rules of the world | Dünyanın geçmişini ve kurallarını yazar | A place or people needs a background |
| `writer` | Dialogue, names, item text | Replikleri ve yazıları yazar | The player will read or hear it |
| `art-director` | Style, colour, asset standards | Görsel tarzı belirler | Before making many assets |
| `technical-artist` | Effects, shaders, art performance | Efektleri ve sanat-kod bağını kurar | An effect is needed or art is heavy |
| `audio-director` | Direction of music and sound | Müzik ve sesin yönünü belirler | Before choosing music |
| `sound-designer` | List and details of sound effects | Ses efektlerini planlar | An action needs a sound |
| `ux-designer` | Screens, flow, input | Menü ve ekran akışını tasarlar | Players get lost in a menu |
| `ui-programmer` | Builds menus and HUD | Menüyü ve HUD'u kodlar | The screen design is agreed |
| `gameplay-programmer` | Codes gameplay features | Oynanışı kodlar | The rule is agreed and needs code |
| `ai-programmer` | Enemy and NPC behaviour | Düşman ve NPC davranışını kodlar | Someone must patrol, chase or react |
| `godot-specialist` | Nodes, scenes, Godot decisions | Godot yapısına karar verir | "How should this be built in Godot?" |
| `godot-gdscript-specialist` | Clean, typed GDScript | GDScript yazar ve düzeltir | GDScript is written or reviewed |
| `godot-shader-specialist` | Godot shaders and particles | Godot shader'larını yazar | Water, glow, dissolve |
| `technical-director` | Large technical decisions | Büyük teknik kararları verir | A choice is costly to undo |
| `qa-lead` | Test plan, is it ready? | Testi planlar | Before others play |
| `qa-tester` | Test cases and bug reports | Test adımlarını yazar | A feature needs checking step by step |
| `performance-analyst` | Finds what is slow | Yavaşlığın nedenini bulur | The game stutters |

## Only when the game needs it

| Agent | For |
| :--- | :--- |
| `prototyper` | A throwaway test of one idea |
| `lead-programmer` | Code structure and review across several systems |
| `economy-designer` | Money, loot, shops |
| `accessibility-specialist` | Colour blindness, key remapping, text size |
| `localization-lead` | More than one language |
| `release-manager`, `devops-engineer` | Versions, builds, automatic builds |
| `tools-programmer` | Tools inside the Godot editor |
| `engine-programmer` | Low-level engine work |
| `network-programmer`, `security-engineer` | Online play, protecting saves |
| `godot-csharp-specialist`, `godot-gdextension-specialist` | C#, or C++ / Rust in Godot |
| `community-manager`, `analytics-engineer`, `live-ops-designer` | After release: players, data, events |

**Not for Godot:** agents starting with `unity-`, `unreal-` or `ue-`.

## Commands by stage

| Stage | Commands, in the usual order |
| :--- | :--- |
| Set up | `/setup-engine godot <version>`, then `/start`; a game that already exists: `/adopt` |
| Idea | `/brainstorm`, `/prototype --path engine` |
| Design | `/map-systems`, `/design-system`, `/design-review`; a small change: `/quick-design` |
| Plan | `/create-epics`, `/create-stories`, `/sprint-plan` |
| Build | `/story-readiness`, `/dev-story`, `/code-review`, `/story-done` |
| Test | `/qa-plan`, `/smoke-check`, `/bug-report`, `/playtest-report` |
| Finish | `/scope-check`, `/cut`, `/release-checklist`, `/write-changelog` |
| Lost? | `/next-step`, `/sprint-status` |

**Team commands** (`/team-level`, `/team-narrative`, `/team-ui`, `/team-combat`,
`/team-audio`, `/team-polish`) start several agents for one feature. They use much
more of the user's limit, so say that first and suggest one only when a single
agent is not enough.
