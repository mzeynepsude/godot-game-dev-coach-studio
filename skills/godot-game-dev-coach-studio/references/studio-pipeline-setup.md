# Studio, 3D Art & Music Pipeline Setup

Read this before installing studio templates, 3D/Blender tools, local music
models, or deciding where studio documents live.

> **Safety check before installing.** Everything below is a third-party package,
> template, or repository. None of them are audited or endorsed by this project.
> Name each repository, say what it does and what it can run on the computer,
> and get explicit confirmation before installing.

## What works in Antigravity vs. Claude Code

Do **not** treat this add-on as Claude Code–only. Basic Godot 4 coding/scene
skills (`godot-gdscript-patterns`, `godot-nodes-scenes`, `godot-signals-groups`,
`godot-physics`, `godot-animation`, `godot-resources`, `godot-ui-control`,
`game-feel`) belong in the core coach; external 3D, music, asset, testing, and
studio workflows live here:

| Tool / Workflow | Antigravity | Claude Code | Notes |
| :--- | :---: | :---: | :--- |
| **MCP for Blender (`ahujasid/mcp-for-blender`) + `blender-skills`** | ✅ | ✅ | Antigravity uses `mcp_config.json`; Claude Code uses `claude mcp add` |
| **ACE-Step 1.5 (music)** | ✅ | ✅ | Standalone local web UI or `acemusic.ai` |
| **`godogen`, `pixelfx`, `Playwright`** | ✅ | ✅ | Works in both tools |
| **Conductor orchestration** | ✅ | ✅ | Routes to installed skills/agents in either tool |
| **Claude Code Game Studios (CCGS)** | ⚠️ Light | ✅ Full | Template & hooks run in Claude Code; Antigravity uses light stand-in mode |
| **`GodotPrompter`** | ❌ | ✅ | Claude Code plugin marketplace only |

## Check the hardware first

Run `nvidia-smi` to see the GPU and its VRAM before suggesting any local AI
model. `microsoft/TRELLIS.2` (image → 3D) needs a 24 GB NVIDIA GPU;
`htdt/godogen_assets` targets 12 GB on Linux. On smaller GPUs, use free asset
libraries (Kenney, Poly Pizza, Quaternius) or cloud generation instead.

## Optional Studio, 3D & Music Tools

Offer these only when the game actually needs them:

| Need | Repository | How, and notes |
| :--- | :--- | :--- |
| Studio workflow | `Donchitos/Claude-Code-Game-Studios` | A project template, not a plugin: `git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git <game-folder>`, open Claude Code **in that folder**, run `/setup-engine godot <version>`, then `/start`. Needs Python 3, and Git Bash on Windows for its hooks. For multi-month or team games; overkill for jams. |
| Engine traps & asset generation | `htdt/godogen` | Skills `engine-guide` and `asset-gen`: `npx skills add htdt/godogen`. Paid generation uses the user's own API keys as environment variables. |
| 3D modeling in Blender | `ahujasid/mcp-for-blender` (MCP for Blender) | Needs Blender installed (the Steam copy works; do not install a second one). **Install Blender addon:** `uvx mcp-for-blender install-addon`, then in Blender press `N` → **MCP for Blender** → **Start MCP Server**. **Claude Code:** `claude mcp add blender uvx mcp-for-blender`. **Antigravity:** show the user this entry for their `mcp_config.json` (ask before editing): `{"mcpServers": {"blender": {"command": "uvx", "args": ["mcp-for-blender"]}}}`. Free models from Poly Haven, Sketchfab and Poly Pizza; AI-generated models through Meshy, Tripo or Hyper3D (API key or credits). |
| Blender pipeline skills | `arjun988/blender-skills` | 95 skills under `.claude/skills/`; copy only what the game needs (e.g. `references`, `blender-director`, `fantasy-worlds`, `prop-artist`, `godot-export`). Export to Godot as GLB. |
| Music | `ACE-Music/ACE-Step-1.5` | Local and free. Clone, `uv sync`, `uv run acestep` (web UI). With ≤6 GB VRAM it runs the 2B turbo model only (LM off, INT8 + CPU offload). Downloads several GB. No GPU: the free web version at acemusic.ai. |
| Pixel effects | `patch-gg/pixelfx` | 244 pixel-art effects plus a skill — 2D pixel-art games only. |
| Automated play-testing | `microsoft/playwright` | Lets the assistant open and test a game in the browser; mainly for web exports. |
| GodotPrompter *(Claude Code)* | `jame581/GodotPrompter` (`jame581/skillsmith`) | 50+ Godot 4.x skills and 9 specialized agents (`game-architect`, `game-dev`, `code-reviewer`, `ui-designer`, `shader-author`, etc.). Review the repository first and install from Claude Code's plugin marketplace. |
| Alternative Godot MCP | `hi-godot/godot-ai` | Use one Godot MCP server, not two (the core coach setup already configures one). |

**Not for Godot projects** (mention only if the user asks): `CoplayDev/unity-mcp`
(Unity), `EpicGames/unreal-engine-skills-for-claude-code-plugin` (Unreal),
`mrdoob/three.js` + `majidmanzarpour/threejs-game-skills` and `phaserjs/phaser`
(browser games), `dimforge/rapier` (Rust/JS physics; Godot has its own).
`WhiteTowerAI/ohmygame` and `ZSeven-W/dsh-game-studio` are standalone AI game
studio apps; `rehan-remade/universal-modder` modifies existing PC games.

## Documents in a Claude Code Game Studios project

Do not create the core coach's `docs/` planning tree in a CCGS project. The
studio has its own places:

| Time | Where |
| :--- | :--- |
| Now | `design/gdd/`, `design/game-brief.md`, `production/sprints/`, `production/session-state/active.md` |
| Next | `production/milestones/`, `production/epics/` |
| Past | Technical decisions with their reasons in `docs/architecture/` (ADRs), `production/retrospectives/`, `/changelog` for a version |

What CCGS lacks is a lasting day-by-day log with design decisions (`active.md`
and `production/session-logs/` are not saved in Git). Ask once whether to keep
one in `production/devlog.md`, using the core coach's development log format.
For a technical decision that has an ADR, write only a link to it.

## Closing a session in Studio mode

Follow the core coach's closing steps (`session-management.md`), using the
studio's own commands where one owns the step:

- `/story-done` for a finished story
- `/sprint-status` for sprint progress
- `/retrospective` at the end of a sprint
- Update the `CHECKPOINT` block (~25 lines) in
  `production/session-state/active.md` and append a short note below it (never
  rewrite or delete earlier notes), so the next session in either Claude Code or
  Antigravity picks up cleanly.
