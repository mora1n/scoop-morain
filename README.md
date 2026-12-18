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
| `kanata_wintercept` | `1.13.0` | Cross-platform software keyboard remapper with Interception driver support (GUI variant) |
| `taskwarrior-tui` | `0.27.0` | Terminal user interface for Taskwarrior (`taskwarrior-tui`, `tt`) |
| `weasel` | `0.17.4` | Rime Input Method Engine for Windows |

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
│   ├── kanata_wintercept.json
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
- [Weasel](https://github.com/rime/weasel) - Rime Input Method Engine for Windows
- [Taskwarrior TUI](https://github.com/kdheepak/taskwarrior-tui) - Terminal UI for Taskwarrior
- [Kanata](https://github.com/jtroo/kanata) - Keyboard remapper
