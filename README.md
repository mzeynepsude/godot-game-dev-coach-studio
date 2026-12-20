# Godot Game Dev Coach — Studio Add-on (DLC)

[![Version](https://img.shields.io/badge/version-1.0.0-blue)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Requires](https://img.shields.io/badge/extends-godot--game--dev--coach-478cbf)](https://github.com/mzeynepsude/godot-game-dev-coach)

## 🇹🇷 Türkçe: Nedir ve Kimin İçin?

Bu paket, [**Godot Game Dev Coach**](https://github.com/mzeynepsude/godot-game-dev-coach)
ana koçunun **isteğe bağlı Stüdyo eklentisidir (DLC)**.

- **İlk oyununu yapıyorsan buna ihtiyacın yok** — yalnızca ana koç yeterlidir.
- **Daha büyük bir 3D, hikâye odaklı veya çok aylı Godot 4 projesi** yönetiyorsan,
  [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)
  (CCGS) kullanıyorsan ya da Blender / müzik / uzman ajan akışlarını koça
  bağlamak istiyorsan bunu ana koçun üstüne kurabilirsin.

Kurduktan sonra yine sadece **"koç"** dersin; ana koç bu paketi görünce stüdyo
kurallarını otomatik devreye alır.

### Kurulum

Önce ana koçun kurulu olduğundan emin ol, sonra bunu ekle:

**Google Antigravity:**

```bash
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach-studio
```

**Claude Code:**

```bash
npx -y skills add mzeynepsude/godot-game-dev-coach-studio --agent claude-code -g -y
```

---

## 🇬🇧 English: What It Is & Who It's For

An optional **Studio add-on (DLC)** for
[**Godot Game Dev Coach**](https://github.com/mzeynepsude/godot-game-dev-coach).

- **Making your first game or a jam prototype?** You do not need this — the core
  coach alone is lighter and easier to follow.
- **Managing a larger 3D, story-heavy, or multi-month Godot 4 project?** Install
  this on top of the core coach to add:
  1. **Claude Code Game Studios (CCGS) Studio Mode** — purpose-based routing across
     the studio's 49 agents and 70+ commands, adopted vs. template folder-tree
     protection, file ownership rules, and seamless switching between Claude Code
     and Antigravity.
  2. **Conductor Orchestration** — discovers installed specialist skills and agents,
     briefs them with settled GDD/canon decisions and your `coach-notes.md`,
     checks results, and plays itself only as a last resort.
  3. **3D Art, Music & Pipeline Setup** — hardware/VRAM checks and setup steps for
     MCP for Blender, `blender-skills`, `godogen`, ACE-Step 1.5, `GodotPrompter`,
     `pixelfx`, and Playwright.

### Installation

Install the core coach first, then add this Studio add-on:

**Google Antigravity:**

```bash
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach-studio
```

**Claude Code:**

```bash
npx -y skills add mzeynepsude/godot-game-dev-coach-studio --agent claude-code -g -y
```

---

## Security & Trust

**This repository contains no executable code.** It ships only Markdown
instructions and `plugin.json` metadata — no install scripts, hooks, or binaries.

- **Third-party pipelines.** The setup reference documents external tools
  (Claude Code Game Studios, MCP for Blender, `blender-skills`, `godogen`,
  ACE-Step 1.5, `GodotPrompter`, `pixelfx`, Playwright). None are bundled or
  audited here; the coach names each one and asks before installing or making
  paid API calls.

## Credits

- **Core Coach:** [godot-game-dev-coach](https://github.com/mzeynepsude/godot-game-dev-coach)
- **Open-Source Ecosystem Referenced:** [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios), [GodotPrompter](https://github.com/jame581/GodotPrompter), [MCP for Blender](https://github.com/ahujasid/blender-mcp), [blender-skills](https://github.com/arjun988/blender-skills), [godogen](https://github.com/htdt/godogen), [ACE-Step 1.5](https://github.com/ACE-Music/ACE-Step-1.5), [pixelfx](https://github.com/patch-gg/pixelfx), and [Playwright](https://github.com/microsoft/playwright).

## License

[MIT](LICENSE) © 2026 Zeynep Sude Mutlu (mzeynepsude).
