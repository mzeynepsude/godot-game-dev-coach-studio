# Godot Game Dev Coach — Studio Add-on (DLC)

[![Version](https://img.shields.io/badge/version-1.2.0-blue)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Requires](https://img.shields.io/badge/extends-godot--game--dev--coach-478cbf)](https://github.com/mzeynepsude/godot-game-dev-coach)

## 🇹🇷 Türkçe: Nedir ve Kimin İçin?

Bu paket, [**Godot Game Dev Coach**](https://github.com/mzeynepsude/godot-game-dev-coach)
ana koçunun **isteğe bağlı Stüdyo eklentisidir (DLC)**.

- **İlk oyununu yapıyorsan buna ihtiyacın yok** — yalnızca ana koç yeterlidir.
- **Daha büyük bir 3D, hikâye odaklı veya çok aylı Godot 4 projesi** (4.8 ile uyumlu) yönetiyorsan,
  **Blender 3D / yerel müzik (ACE-Step) / piksel efekt / otomatik test** araçlarını
  veya [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)
  (CCGS) akışını koça bağlamak istiyorsan bunu ana koçun üstüne kurabilirsin.
- **Yalnızca Claude Code için değildir:** 3D (MCP for Blender + `blender-skills`),
  müzik (`ACE-Step 1.5`), varlık üretimi (`godogen`, `pixelfx`), Playwright ve
  uzman skill/ajan orkestrasyonu **hem Google Antigravity'de hem Claude Code'da**
  çalışır. Yalnızca CCGS slash komutları ve `GodotPrompter` Claude Code'a özeldir.

Kurduktan sonra yine sadece **"koç"** dersin; ana koç bu paketi görünce stüdyo
kurallarını otomatik devreye alır.

### Kurulum

Önce ana koçun kurulu olduğundan emin ol, sonra bunu ekle:

**Claude Code** (önce [Node.js](https://nodejs.org) kurulu olmalı):

```bash
npx -y skills add mzeynepsude/godot-game-dev-coach-studio --agent claude-code -g -y
```

**Google Antigravity:**

```bash
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach-studio
```

**Yazdırılabilir Rehber (PDF):**
[Blender + Godot 4: Önerilen Ücretsiz Eklentiler Rehberi (TR PDF)](docs/Blender-Onerilen-Eklentiler-Rehberi-TR.pdf) — Blender güncellemesi sonrası eklentilerini hızlıca geri kurmak için tıklanabilir link listesi.

---

## 🇬🇧 English: What It Is & Who It's For

An optional **Studio add-on (DLC)** for
[**Godot Game Dev Coach**](https://github.com/mzeynepsude/godot-game-dev-coach).

- **Making your first game or a jam prototype?** You do not need this — the core
  coach alone is lighter and easier to follow.
- **Managing a larger 3D, story-heavy, or multi-month Godot 4 project (4.8 included)?** Install
  this on top of the core coach to add:
  1. **3D Art, Music & Production Pipelines** — works in **both Antigravity and
     Claude Code**: hardware/VRAM checks and setup for MCP for Blender
     (`ahujasid/mcp-for-blender`), `blender-skills`, `godogen`, ACE-Step 1.5
     music, `pixelfx`, and Playwright.
  2. **Conductor Orchestration** — works in **both Antigravity and Claude Code**:
     discovers installed specialist skills and agents, briefs them with settled
     GDD/canon decisions and your `coach-notes.md`, checks results, and plays
     itself only as a last resort.
  3. **Claude Code Game Studios (CCGS) Studio Mode** — full slash-command/agent
     support in Claude Code, plus a light stand-in mode in Antigravity on the
     same project folder.

### Core Coach vs. Studio Add-on — What Works Where?

Core Godot 4 coding/scene skills (`godot-gdscript-patterns`, `godot-nodes-scenes`,
`godot-signals-groups`, `godot-physics`, `godot-animation`, `godot-resources`,
`godot-ui-control`, `game-feel`) and basic Godot MCP live in the **core coach**.
External production pipelines and studio orchestration live here:

| Tool / Feature | Claude Code | Antigravity | Notes |
| :--- | :---: | :---: | :--- |
| **MCP for Blender + `blender-skills`** | ✅ | ✅ | Works in Claude Code and Antigravity (`mcp_config.json`) |
| **ACE-Step 1.5 (local/web music)** | ✅ | ✅ | Standalone local app or web UI (`acemusic.ai`) |
| **Conductor (specialist skill/agent routing)** | ✅ | ✅ | Routes to installed skills/agents in either tool |
| **`godogen`, `pixelfx`, `Playwright`** | ✅ | ✅ | Works in both tools |
| **Claude Code Game Studios (CCGS)** | ✅ Full | ⚠️ Light | Created in Claude Code; same folder opens in Antigravity |
| **`GodotPrompter`** | ✅ | ❌ | Claude Code plugin marketplace only |

### Installation

Install the core coach first, then add this Studio add-on:

**Claude Code** (install [Node.js](https://nodejs.org) first):

```bash
npx -y skills add mzeynepsude/godot-game-dev-coach-studio --agent claude-code -g -y
```

**Google Antigravity:**

```bash
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach-studio
```

**Printable Guide (PDF):**
[Blender + Godot 4: Recommended Free Add-ons Guide (EN PDF)](docs/Blender-Recommended-Addons-Guide-EN.pdf) — clickable checklist to restore essential free Blender add-ons after Blender updates.

---

## Security & Trust

**This repository contains no executable code.** It ships only Markdown
instructions, `plugin.json` metadata, and printable PDF guides — no install
scripts, hooks, or binaries.

- **Third-party pipelines.** The setup reference documents external tools
  (Claude Code Game Studios, MCP for Blender, `blender-skills`, `godogen`,
  ACE-Step 1.5, `GodotPrompter`, `pixelfx`, Playwright). None are bundled or
  audited here; the coach names each one and asks before installing or making
  paid API calls.

## Credits

- **Core Coach:** [godot-game-dev-coach](https://github.com/mzeynepsude/godot-game-dev-coach)
- **Studio, 3D and music tool list:** started from a list of 20 game repositories shared by [@melekvibes_tr](https://www.instagram.com/melekvibes_tr/) on [Instagram](https://www.instagram.com/p/Dg2Y3Ksz1QY/); each one was then checked for Godot.
- **Visual upgrade guide:** inspired by Instagram videos by [@cizirt](https://www.instagram.com/cizirt/), [@dablabs.ai](https://www.instagram.com/dablabs.ai/) and [@beco.cs1](https://www.instagram.com/beco.cs1/); rewritten for Godot.
- **Movement upgrade guide:** the list of 15 terms is inspired by a video by [@ali.builds.things](https://www.instagram.com/ali.builds.things/) on Instagram; explained in our own words for Godot.
- **Open-Source Ecosystem Referenced:** [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios), [GodotPrompter](https://github.com/jame581/GodotPrompter), [MCP for Blender](https://github.com/ahujasid/mcp-for-blender), [blender-skills](https://github.com/arjun988/blender-skills), [godogen](https://github.com/htdt/godogen), [ACE-Step 1.5](https://github.com/ACE-Music/ACE-Step-1.5), [pixelfx](https://github.com/patch-gg/pixelfx), and [Playwright](https://github.com/microsoft/playwright).

## License

[MIT](LICENSE) © 2026 Zeynep Sude Mutlu (mzeynepsude).
