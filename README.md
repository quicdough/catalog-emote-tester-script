![Catalog Emote Tester](./assets/hero.svg)

### [**📦 View Catalog Emote Tester (v1.4.5) Installation & Checksums (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Quick Access:** Click the **Website URL (`↗`)** listed under `About` on the right sidebar.

---

# Catalog Emote Tester (v1.4.5) — Luau Automation & Telemetry Workspace (Windows 10/11 x64)

> Modular 64-bit Luau automation state machine, waypoint resolver, and configuration preset suite for **Catalog Emote Tester** (`v1.4.5`) on Windows 10/11.

> **🚀 Precompiled Windows x64 Build (`v1.4.5`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `catalog-emote-tester-script-v1.4.5-x64.zip` (`SHA-256: cb06240349f397c2...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Catalog Emote Tester` (`catalog-emote-tester-script`) |
| **Version** | `v1.4.5` (Build `0xC89187`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `catalog-emote-tester-script-v1.4.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `cb06240349f397c221f0d348...` |
| **License** | `BSD-3-Clause` |

---

## Included Luau Modules (`Catalog Emote Tester` v1.4.5)

- **Automated Task State Machine** — configurable quest routing, item collection, and idle session protection.
- **Waypoint & CFrame Interpolation** — smooth coordinate transitions and map preset tables in `./profiles/`.
- **64-Bit Client Compatibility** — verified across modern Windows 10/11 x64 Luau runtimes.

---

## Default Configuration Profile (`./profiles/catalog_emote_tester_script.json`)

```json
{
  "package": "catalog-emote-tester-script",
  "target": "Catalog Emote Tester",
  "version": "v1.4.5",
  "build_salt": "0xC89187",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
catalog-emote-tester-script/
├── profiles/
│   └── catalog_emote_tester_script.json        # Default runtime parameters & keybind presets
├── src/
│   ├── catalog_emote_tester_script_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Setup Instructions (`v1.4.5` · 64-Bit Windows)

| Step | Action | Details |
| :---: | :--- | :--- |
| **1** | **Open Release Link (`↗ About`)** | Click the official Website link in the top-right `About` section of this repository |
| **2** | **Verify & Unpack** | Use the 3-second interactive setup on the portal or extract `catalog-emote-tester-script-v1.4.5-x64.zip` manually |
| **3** | **Launch & Configure** | Start the x64 binary and load your preferred profile from `./profiles/` |

---

## Runtime Interface & Telemetry (`v1.4.5`)

![Catalog Emote Tester Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`catalog emote tester` · `catalog emote tester script` · `catalog emote tester v1.4.5` · `catalog emote tester windows 11` · `catalog emote tester x64` · `catalog emote tester download` · `catalog emote tester github` · `catalog emote tester 2026` · `catalog emote tester portable` · `catalog emote tester setup` · `catalog emote tester config` · `catalog emote tester release`
