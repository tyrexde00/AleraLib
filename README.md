# AleraLib

**Core foundation library of the Alera framework for Garry's Mod.**

`AleraLib` is a modular, high-performance foundation library designed to power the entire **Alera** addon ecosystem. Together with **AleraUI**, it forms the **free core layer** required by all modular Alera addons—providing hot-reloadable module lifecycles, synchronized server/client settings, an integrated in-game management hub, built-in performance optimization tools, 6-language localization, and UTF-8 string safety.

---

## The Alera Ecosystem (Core vs. Submodules)

The Alera suite is built around a clean separation between its **free shared core** and **commercial standalone submodules**:

| Addon | Role | Availability |
| :--- | :--- | :--- |
| **AleraLib** | Foundation core library (lifecycles, settings, hub, performance suite, i18n, utilities) | **Free** (GitHub) |
| **AleraUI** | Shared UI toolkit, glassmorphic components, responsive scaling, animations & global themes | **Free** (GitHub) |

Explore all official Alera submodules on our [**Gmodstore Team Page**](https://www.gmodstore.com/teams/AcQ9ZaVzSv_fGGlQZO5qTA/products).

---

## Detailed Features

### 1. Context-Tracked Module Lifecycles & Dependency Management
* Every submodule registers through a managed lifecycle context (`ctx`) that automatically tracks and cleans up hooks, timers, panels, and resources during Lua refreshes, module restarts, or live toggles.
* Built-in dependency and SemVer validation (`sh_modules.lua`, `sh_version.lua`) ensures submodules wait cleanly for `AleraLib` and `AleraUI` before initializing.

### 2. Alera Hub & In-Game Management UI
* Ships with the central **Alera Hub** (`cl_hub_menu.lua`), giving server administrators and players a unified interface to toggle or reload modules live, configure settings, manage admin feature flags, and view changelogs.
* Includes an integrated update checker (`sv_update_checker.lua`, `cl_update_popup.lua`) to notify administrators when a newer core release is available.

### 3. Synced Server & Client Settings + Feature Toggles
* Strongly typed configuration registry (`sh_settings_registry.lua`) with automatic server-to-client replication, admin-only permission enforcement, and automatic legacy key cleanup (`RetireSettings`) across updates.
* Server-wide feature toggles (`sh_features.lua`) allow admins to enable or disable individual submodule features live without restarting the server.

### 4. Built-In Performance Suite & Profiler
* Dedicated client FPS boost (`cl_fps_boost.lua`), server performance optimizer (`sv_perf_optimizer.lua`), in-game performance menu (`cl_performance_menu.lua`), and client profiler (`cl_profiler.lua`) to keep frame times and server tick rates stable.

### 5. 6-Language Localization (`i18n`) & UTF-8 Safety
* Native multi-language support for **English (`en`)**, **German (`de`)**, **Spanish (`es`)**, **French (`fr`)**, **Russian (`ru`)**, and **Turkish (`tr`)** with automatic English fallback and optional server-enforced language locks.
* Multi-byte UTF-8 string utilities (`AleraLib.Util`) for safe character counting, slicing, and truncation with umlauts, Cyrillic, Turkish characters, and emojis.

### 6. Command Framework, Permissions, Audit Logs & Custom Scripts
* Unified chat and console command registration (`sh_commands.lua`), safe networking wrappers (`sh_net.lua`), staff permission checks (`sh_permissions.lua`), and structured audit logging (`sh_audit.lua`).
* Extensible `custom_scripts/` directory (`client/`, `server/`, `shared/`) pre-loaded with optional quality-of-life scripts (join/leave notifications, custom commands, and client gameplay tweaks) so you can add server-specific logic without modifying core files.

---

## Installation Guide

### Prerequisites
* A **Garry's Mod** dedicated or listen server.
* **AleraUI** installed alongside `AleraLib` whenever you use visual Alera submodules (`AleraHUD`, `AleraChat`, `AleraScoreboard`).

### Step-by-Step Installation

1. **Download `AleraLib`:**
   Download the latest release ZIP from GitHub and extract it.
2. **Place into `garrysmod/addons/`:**
   Move the `aleralib` folder directly into your server's `addons` directory:
   ```text
   garrysmod/
   └── addons/
       └── aleralib/
           ├── addon.json
           ├── LICENSE
           ├── README.md
           ├── API_DOCS.md
           ├── FUNCTION_PHILOSOPHY.md
           └── lua/
               ├── autorun/
               └── aleralib/
