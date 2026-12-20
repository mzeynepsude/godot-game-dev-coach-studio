# Changelog

All notable changes to this add-on are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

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
