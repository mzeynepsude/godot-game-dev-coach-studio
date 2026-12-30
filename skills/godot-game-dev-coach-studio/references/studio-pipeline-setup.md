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
libraries (Kenney, Poly Pizza, Quaternius) or cloud generation (may be paid) instead.

## Optional Studio, 3D & Music Tools

Offer these only when the game actually needs them:

| Need | Repository | How, and notes |
| :--- | :--- | :--- |
| Studio workflow | `Donchitos/Claude-Code-Game-Studios` | A project template, not a plugin: `git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git <game-folder>`, open Claude Code **in that folder**, run `/setup-engine godot <version>` **first**, then `/start` (without an engine it leads to a browser game, not Godot). Needs Python 3, and Git Bash on Windows for its hooks. For multi-month or team games; overkill for jams. |
| Engine traps & asset generation | `htdt/godogen` | Skills `engine-guide` and `asset-gen`: `npx skills add htdt/godogen`. **`asset-gen` may be paid:** generation uses the user's own API keys as environment variables. |
| 3D modeling in Blender | `ahujasid/mcp-for-blender` (MCP for Blender) | Needs Blender installed (the Steam copy works; do not install a second one). **Install Blender addon:** `uvx mcp-for-blender install-addon`, then in Blender press `N` → **MCP for Blender** → **Start MCP Server**. **Claude Code:** `claude mcp add blender uvx mcp-for-blender`. **Antigravity:** show the user this entry for their `mcp_config.json` (ask before editing): `{"mcpServers": {"blender": {"command": "uvx", "args": ["mcp-for-blender"]}}}`. Free models from Poly Haven, Sketchfab and Poly Pizza; AI-generated models through Meshy, Tripo or Hyper3D (**may be paid:** API key or credits). |
| Blender pipeline skills | `arjun988/blender-skills` | 95 skills under `.claude/skills/`; copy only what the game needs (e.g. `references`, `blender-director`, `fantasy-worlds`, `prop-artist`, `godot-export`). Export to Godot as GLB. |
| Ready-made character animations | [Mixamo](https://www.mixamo.com) (Adobe website, not a repository) | Walk, run, jump, dance and more, plus an automatic rig for a two-legged character. Free with an Adobe ID. See **Mixamo** below. |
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

## Mixamo: ready-made animations for a humanoid character

Offer it first when a **two-legged, human-shaped** character needs common moves: it is
faster than animating by hand. Not for animals, creatures with wings, tails or extra
limbs, or a story-specific gesture: use the `rigging` and `animation` skills there.

The user does the website part, because it needs their own Adobe account:

1. Sign in at [mixamo.com](https://www.mixamo.com), upload the character as FBX and place
   the markers for the automatic rig. A clear T-pose, without large hair, a cape or loose
   clothes, works best.
2. Pick a move. For walking and running tick **In Place** if it is offered, so that the
   code moves the character and not the animation.
3. Download FBX: the character once **with skin**, every other move **without skin**.
4. Clean up in Blender if needed (scale, names) and export as GLB, or import the FBX into
   Godot directly.
5. In Godot's advanced import settings select the `Skeleton3D`, make a new `BoneMap` with
   `SkeletonProfileHumanoid`, and check that no bone is marked red or magenta. Do the same
   for every file, so that the moves fit one skeleton
   ([Godot guide](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/retargeting_3d_skeletons.html)).
6. Try **one** move in the game with `F5` before downloading the rest.

**Licence, checked on 2026-12-24:** Adobe's FAQ allows royalty-free use in personal and
commercial games. The raw character and animation files may not be shared as files or as
an asset pack. So warn before they are committed to a **public** GitHub repository: use a
private one or keep them out of Git. It is not offered to Enterprise and Federated IDs or
to accounts from China. It is a free service without support that may change: keep a
backup of downloaded files and look at the
[current FAQ](https://helpx.adobe.com/creative-cloud/faq/mixamo-faq.html) before a release.

## Recommended Free Blender Add-ons (Post-Update Checklist)

When the user asks for Blender modeling add-ons or needs to restore them after a
Blender update, point them to the printable 2-page PDFs in `docs/`:
[English PDF](https://github.com/mzeynepsude/godot-game-dev-coach-studio/blob/main/docs/Blender-Recommended-Addons-Guide-EN.pdf) ·
[Türkçe PDF](https://github.com/mzeynepsude/godot-game-dev-coach-studio/blob/main/docs/Blender-Onerilen-Eklentiler-Rehberi-TR.pdf).

- **Built-in (`Edit → Preferences → Add-ons`):** **Node Wrangler** (PBR shader shortcuts, `Ctrl+Shift+T`), **Rigify** (character rigging).
- **Official Blender Extensions (`Edit → Preferences → Get Extensions`):**
  - [LoopTools](https://extensions.blender.org/add-ons/looptools/) — Circle, Flatten, Relax, Bridge edge-loop modeling tools.
  - [F2](https://extensions.blender.org/add-ons/f2/) — fast face creation with `F` for low-poly & retopology.
  - [Bool Tool](https://extensions.blender.org/add-ons/bool-tool/) — shortcut-driven boolean modeling for hard-surface & props.
  - [Extra Mesh Objects](https://extensions.blender.org/add-ons/extra-mesh-objects/) — gears, pipes, rocks, single vertex, and extra mesh primitives.
  - [Extra Curve Objects](https://extensions.blender.org/add-ons/extra-curve-objectes/) — spirals, profiles, arcs, and knots.
  - [Collection Manager](https://extensions.blender.org/add-ons/collection-manager/) — scene collection & visibility management.
  - [Magic UV](https://extensions.blender.org/add-ons/magic-uv/) — copy/paste UVs and world-scale UV matching.
  - [Texel Density Checker](https://extensions.blender.org/add-ons/texel-density-checker/) — consistent texture resolution (px/cm) across game props.
  - [Screencast Keys](https://extensions.blender.org/add-ons/screencast-keys/) — on-screen hotkey display for tutorials/recordings.
- **External GitHub (`.zip` via `Install from Disk`):**
  - [QuickSnap](https://github.com/JulienHeijmans/quicksnap) — fast Maya/3ds Max–style vertex/edge/origin snapping for modular level pieces.
- **Optional External Asset Libraries & Version Manager** *(skip asset libraries if modeling from scratch to avoid distraction):*
  - [BlenderKit](https://www.blenderkit.com/get-blenderkit/) — search and drop ready-made 3D models, materials, and HDRIs directly inside Blender.
  - [Poly Haven Assets](https://github.com/Poly-Haven/polyhavenassets) — connects CC0 (royalty-free) PBR textures, HDRIs, and 3D models straight into Blender's Asset Browser.
  - [Blender Launcher V2](https://github.com/Victor-IX/Blender-Launcher-V2) — optional standalone desktop app to manage multiple Blender versions side by side (not needed for beginners; useful if you want to keep an older version alongside a new update).

*Update tip:* Remind the user to click **Load X.X Settings** on the first launch of a new Blender version, prefer **Get Extensions** over old local `.zip` files (use the **Installed** filter or **Enabled Add-ons Only** to easily review/remove add-ons), and apply transforms (`Ctrl+A`) before exporting `.glb` for Godot 4.

## Documents in a Claude Code Game Studios project

Do not create the core coach's `docs/` planning tree in a CCGS project. The
studio has its own places:

| Time | Where |
| :--- | :--- |
| Now | `design/gdd/`, `design/game-brief.md`, `production/sprints/`, `production/session-state/active.md` |
| Next | `production/milestones/`, `production/epics/` |
| Past | Technical decisions with their reasons in `docs/architecture/` (ADRs), `production/retrospectives/`, `/write-changelog` for a version (`/changelog` before v1.3.0) |

What CCGS lacks is a lasting day-by-day log with design decisions (`active.md`
and `production/session-logs/` are not saved in Git). Keep one in
`production/devlog.md`, as in every project: the core coach adds the day's entry
at each closing and starts the log if there is none. Where it lives and how an
entry looks: the core coach's `project-documents.md`.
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
