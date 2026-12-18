# Scoop Bucket

[![Tests](https://github.com/mora1n/scoop-morain/actions/workflows/ci.yml/badge.svg)](https://github.com/mora1n/scoop-morain/actions/workflows/ci.yml)
[![Excavator](https://github.com/mora1n/scoop-morain/actions/workflows/excavator.yml/badge.svg)](https://github.com/mora1n/scoop-morain/actions/workflows/excavator.yml)

A personal Scoop bucket for various applications and tools, with automated CI validation and scheduled updates via GitHub Actions.

## Installation

Add this bucket to your Scoop installation:

```powershell
scoop bucket add scoop-morain https://github.com/mora1n/scoop-morain
```

## Available Apps

| App | Version | Description |
| --- | --- | --- |
| `feishu` | `8.11.12` | Enterprise collaboration and communication platform (Feishu / Lark China) |
| `kanata_wintercept` | `1.13.0` | Cross-platform software keyboard remapper with Interception driver support (GUI variant) |
| `piclist` | `3.7.1` | Cloud storage and image hosting manager based on PicGo (portable mode) |
| `sfw` | `1.14.10` | Official Windows GUI client for sing-box (SFW stable) |
| `sfw-beta` | `1.15.0-beta.2` | Official native Windows GUI client for sing-box (SFW pre-release: alpha/beta/rc) |
| `sing-box` | `1.14.10` | The universal proxy platform (CLI stable) |
| `sing-box-beta` | `1.15.0-beta.2` | The universal proxy platform (CLI pre-release: alpha/beta/rc) |
| `taskwarrior-tui` | `0.27.0` | Terminal user interface for Taskwarrior (`taskwarrior-tui`, `tt`) |
| `weasel` | `0.17.4` | Rime Input Method Engine for Windows |

### Feishu

Enterprise collaboration and communication platform (Feishu / Lark China).

**Install:**
```powershell
scoop install scoop-morain/feishu
```

**Features:**
- Supports 64-bit and 32-bit Windows builds directly from official Feishu CDN
- Automatically stops running tray instances during Scoop upgrades/uninstalls
- Fast automated updates via official Feishu download API and MD5 verification

---

### Kanata Wintercept

A cross-platform software keyboard remapper with Interception driver support (GUI variant).

**Install:**
```powershell
scoop install scoop-morain/kanata_wintercept
```

**Features:**
- GUI wintercept variant (`kanata_windows_gui_wintercept_x64.exe`, alias: `kanata_wintercept`)
- Automatic `interception.dll` extraction and bundling
- Low-level keyboard input interception via the Interception driver
- Configuration file persisted across updates

**Configuration Location:** `$SCOOP/persist/kanata_wintercept/kanata.kbd`

**Note:** The [Interception driver](https://github.com/oblitum/Interception) must be installed once with administrator privileges before using the wintercept variant.

---

### PicList

An efficient cloud storage and image hosting manager based on PicGo.

**Install:**
```powershell
scoop install scoop-morain/piclist
```

**Features:**
- Uses official GitHub Releases portable `.7z` archives (64-bit & ARM64)
- Runs in true portable mode with user config, gallery DB, themes, and scripts persisted at `$SCOOP/persist/piclist/data`
- Built-in updater disabled so updates are cleanly managed by Scoop
- Automatically stops running instances before Scoop updates/uninstalls

---

### SFW & SFW Beta (sing-box for Windows)

Official Windows GUI client for sing-box, distributed alongside [SagerNet/sing-box](https://github.com/SagerNet/sing-box/releases).

**Install:**
```powershell
# Stable (Electron-based, portable extraction)
scoop install scoop-morain/sfw

# Pre-release (alpha/beta/rc, native Windows client with SFW.Service)
scoop install scoop-morain/sfw-beta
```

**Features:**
- Supports 64-bit and ARM64 Windows builds
- `sfw` extracts the embedded payload cleanly via Scoop's 7-Zip integration without creating a conflicting `sing-box` CLI shim
- `sfw-beta` uses the official NSIS silent installer/uninstaller (with UAC elevation, clean Windows PowerShell `PSModulePath` isolation, and exit-code verification) to register `SFW.Service`, TUN support, and protocol handlers while keeping user data across updates, and exposes the `sfw-beta` command and `SFW Beta` Start Menu shortcut

**Note:** `sfw-beta` requires Windows 10 version 2004 or later and administrator privileges.

---

### sing-box & sing-box Beta

The universal proxy platform (CLI).

**Install:**
```powershell
# Stable
scoop install scoop-morain/sing-box

# Pre-release (alpha/beta/rc)
scoop install scoop-morain/sing-box-beta
```

**Features:**
- Supports 64-bit, 32-bit, and ARM64 Windows builds
- Persists `config`, `config.d`, `config.json`, and `cache.db` in `$SCOOP/persist/<app>`
- Automatically stops running `sing-box` CLI instances from the Scoop directory on upgrade/uninstall

**Note:** TUN mode requires administrator privileges.

---

### Taskwarrior TUI

A terminal user interface for Taskwarrior.

**Install:**
```powershell
scoop install scoop-morain/taskwarrior-tui
```

**Features:**
- Fast, keyboard-driven terminal UI for Taskwarrior
- Provides both `taskwarrior-tui` and `tt` commands
- Supports 64-bit and 32-bit Windows builds

**Note:** Requires Taskwarrior to be installed separately:
```powershell
scoop install main/task
```

---

### Weasel

Rime Input Method Engine for Windows - A powerful and customizable Chinese input method.

**Install:**
```powershell
scoop install scoop-morain/weasel
```

**Features:**
- Rime input method engine with extensive YAML customization
- User data persisted automatically at `$SCOOP/persist/weasel/Rime`
- Start Menu shortcuts for Settings, Deploy, Dictionary Manager, Sync, Setup, and Server
- Automatic TSF IME registration/unregistration (prompts for UAC elevation when required) and startup registration
- Built-in auto-update check disabled so updates are managed cleanly by Scoop

**Note:** Please log out or restart Windows after installation if the input method does not take effect immediately.

## Usage

After adding the bucket, install any app with:

```powershell
scoop install scoop-morain/<app-name>
```

Update apps:

```powershell
scoop update
scoop update <app-name>
```

## Repository Structure

```text
scoop-morain/
├── .github/workflows/
│   ├── ci.yml
│   └── excavator.yml
├── bin/
│   ├── auto-pr.ps1
│   ├── checkhashes.ps1
│   ├── checkurls.ps1
│   ├── checkver.ps1
│   ├── formatjson.ps1
│   ├── missing-checkver.ps1
│   └── test.ps1
├── bucket/
│   ├── feishu.json
│   ├── kanata_wintercept.json
│   ├── piclist.json
│   ├── sfw-beta.json
│   ├── sfw.json
│   ├── sing-box-beta.json
│   ├── sing-box.json
│   ├── taskwarrior-tui.json
│   └── weasel.json
├── Scoop-Bucket.Tests.ps1
├── README.md
└── LICENSE
```

## Uninstallation

Remove an app:

```powershell
scoop uninstall <app-name>
```

Remove this bucket:

```powershell
scoop bucket rm scoop-morain
```

## Contributing

This is a personal bucket, but suggestions and bug reports are welcome via Issues.

## License

MIT License

## Links

- [Scoop](https://scoop.sh/) - A command-line installer for Windows
- [Feishu](https://www.feishu.cn/) - Enterprise collaboration platform
- [Kanata](https://github.com/jtroo/kanata) - Keyboard remapper
- [PicList](https://github.com/Kuingsmile/PicList) - Image hosting and cloud storage manager
- [sing-box](https://github.com/SagerNet/sing-box) - Universal proxy platform & SFW client
- [Taskwarrior TUI](https://github.com/kdheepak/taskwarrior-tui) - Terminal UI for Taskwarrior
- [Weasel](https://github.com/rime/weasel) - Rime Input Method Engine for Windows
