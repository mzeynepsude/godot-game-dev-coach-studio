# Changelog

All notable changes to this add-on are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed
- Tools that can cost money are marked "may be paid", and the coach says so when it suggests one.

### Added
- **Movement upgrade guide (`references/movement-upgrade.md`):** when a 3D character looks stiff, the coach names the fault out of fifteen, says whether the clip or the game needs the fix, and gives the Godot 4.8 node. Says which terms have no ready-made node. Inspired by a video by [@ali.builds.things](https://www.instagram.com/ali.builds.things/).
- **Visual upgrade guide:** four more steps, now sixteen: procedural texture, emissive, reflections and volumetric fog, with their renderer limits (Godot 4.8 docs). Inspired by videos by [@dablabs.ai](https://www.instagram.com/dablabs.ai/).
- **Visual upgrade guide, "Also exists":** motion blur, spline animation, speed ramping and rain, with what Godot has for each and what it lacks. Inspired by a video by [@beco.cs1](https://www.instagram.com/beco.cs1/).

## [1.2.0] - 2026-12-29

### Added
- **Visual upgrade guide (`references/visual-upgrade.md`):** when a 3D scene looks plain, the coach finds the missing step out of twelve, from shape to colour, and applies one at a time with a before/after picture. Includes the Godot 4.8 settings and which renderer supports what. Inspired by a video by [@cizirt](https://www.instagram.com/cizirt/).

### Changed
- **Credits:** the README now names [@melekvibes_tr](https://www.instagram.com/melekvibes_tr/), whose list of game repositories the studio tool list started from.

## [1.1.0] - 2026-12-24

### Added
- **Godot 4.8:** the studio's own engine notes (v1.3.0) stop at 4.7, so the coach compares versions and gives the agents the 4.8 changes in their brief.
- **Mixamo:** when to use Adobe's free ready-made animations, the steps into Godot, and the licence limits. Also in the Turkish and English Blender PDFs.
- **CCGS guide (`references/ccgs-guide.md`):** what each studio agent does, in English and Turkish, when to call it in a Godot game, and the commands by stage. Unity and Unreal agents are left out.

### Changed
- After a yes, the core coach's short note may be added at the end of the studio's `CLAUDE.md`, so that the coach and this add-on open for every request.
- **Always on in a CCGS project:** the add-on applies to every message there, not only to messages about the studio. Simple questions are still answered directly, without an agent.
- The coach reads the studio's GitHub repository when there is no studio project yet or the user asks about a new version; in a project, its own copy still decides.
- The "read only that one file" rule is gone, as in the core coach.
- **Checked against Claude Code Game Studios v1.3.0:** the coach now makes sure that Godot is set as the engine before `/start`, `/brainstorm` or `/prototype`, because without an engine the studio builds a browser game.
- Added `/prototype`, `/playtest-report`, `/cut` and `/release-checklist` to the purpose table, and replaced the old name `/changelog` with `/write-changelog`.
- The coach compares the project's studio version with the version these notes were checked against, and says so when they are out of date.

### Fixed
- **Same Git rule as the core coach:** closing a session is the yes to the commit, the push and the PR; a merge still needs its own yes. Before, this add-on asked for separate approvals and contradicted the core coach.

## [1.0.1] - 2026-12-20

### Changed
- Clarified in `README.md` and `references/studio-pipeline-setup.md` that 3D (MCP for Blender + `blender-skills`), music (ACE-Step 1.5), `godogen`, `pixelfx`, Playwright, and conductor routing work in **both Google Antigravity and Claude Code** — not Claude Code only.
- Added an **Antigravity vs. Claude Code** compatibility table and clarified the boundary between core Godot 4 skills (in `godot-game-dev-coach`) and external production/studio pipelines (in this add-on).
- Added Antigravity `mcp_config.json` setup steps for MCP for Blender and updated its repository reference to the canonical `ahujasid/mcp-for-blender`.

## [1.0.0] - 2026-12-20

### Added
- Extracted optional Studio features from `godot-game-dev-coach` v1.8.0 into a standalone add-on (DLC) so first-time users install only the lightweight core coach:
  - **Studio mode (`references/studio-integration.md`)**: Claude Code Game Studios (CCGS) purpose-based routing, adopted vs. template folder-tree rules, file ownership table, and Antigravity stand-in mode.
  - **Conductor orchestration (`references/tools-and-skills.md`)**: discovering, briefing, and checking specialist skills and agents in `P0 → P1 → P2` priority order.
  - **3D, music & studio pipeline setup (`references/studio-pipeline-setup.md`)**: GPU/VRAM checks, MCP for Blender, `blender-skills`, `godogen`, ACE-Step 1.5, `GodotPrompter`, and CCGS document paths.
  - **Behaviour eval (`evals/scenarios/01-conductor-routing.md`)**: verifies purpose-based specialist routing.
