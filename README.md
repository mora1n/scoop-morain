<div align="center">

# scoop-morain

*A curated personal [Scoop](https://scoop.sh/) bucket with automated CI validation and scheduled updates.*

[![CI](https://img.shields.io/github/actions/workflow/status/mora1n/scoop-morain/ci.yml?style=flat-square&label=CI)](https://github.com/mora1n/scoop-morain/actions/workflows/ci.yml)
[![Excavator](https://img.shields.io/github/actions/workflow/status/mora1n/scoop-morain/excavator.yml?style=flat-square&label=Excavator)](https://github.com/mora1n/scoop-morain/actions/workflows/excavator.yml)
[![License](https://img.shields.io/github/license/mora1n/scoop-morain?style=flat-square)](LICENSE)

[Quick Start](#quick-start) · [Apps](#apps) · [App Notes](#app-notes)

</div>

## Quick Start

```powershell
# Add the bucket
scoop bucket add scoop-morain https://github.com/mora1n/scoop-morain

# Install an app
scoop install scoop-morain/<app>
```

<details>
<summary>Update & Uninstall</summary>

```powershell
scoop update <app>
scoop uninstall <app>
scoop bucket rm scoop-morain
```

</details>

## Apps

| App | Arch | Description |
| --- | --- | --- |
| [`feishu`](bucket/feishu.json) | `x64`, `x86` | [Feishu](https://www.feishu.cn/) enterprise collaboration and communication platform (Lark China) |
| [`kanata_wintercept`](bucket/kanata_wintercept.json) | `x64` | [Kanata](https://github.com/jtroo/kanata) keyboard remapper with Interception driver support (GUI variant) |
| [`piclist`](bucket/piclist.json) | `x64`, `arm64` | [PicList](https://piclist.cn/) cloud storage and image hosting manager (portable mode) |
| [`sfw`](bucket/sfw.json) | `x64`, `arm64` | Official Windows GUI client for [sing-box](https://sing-box.sagernet.org/clients/desktop/) (stable, portable) |
| [`sfw-beta`](bucket/sfw-beta.json) | `x64`, `arm64` | Official native Windows GUI client for [sing-box](https://sing-box.sagernet.org/clients/desktop/) (pre-release, `SFW.Service`) |
| [`sing-box`](bucket/sing-box.json) | `x64`, `x86`, `arm64` | [sing-box](https://sing-box.sagernet.org/) universal proxy platform CLI (stable) |
| [`sing-box-beta`](bucket/sing-box-beta.json) | `x64`, `x86`, `arm64` | [sing-box](https://sing-box.sagernet.org/) universal proxy platform CLI (pre-release) |
| [`taskwarrior-tui`](bucket/taskwarrior-tui.json) | `x64`, `x86` | Terminal UI for [Taskwarrior](https://github.com/kdheepak/taskwarrior-tui) (`taskwarrior-tui`, `tt`) |
| [`weasel`](bucket/weasel.json) | `x64`, `x86` | [Rime](https://rime.im/) input method engine for Windows |
| [`windbg`](bucket/windbg.json) | `x64`, `x86`, `arm64` | Modern [WinDbg](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/) debugger for crash dumps, user-mode, and kernel-mode debugging (`windbg`, `windbgx`) |

> [!TIP]
> Manifests are updated automatically every 4 hours by [Excavator](.github/workflows/excavator.yml). Check each manifest link above for the latest version.

## App Notes

- **`kanata_wintercept`** — Config persists at `$SCOOP/persist/kanata_wintercept/kanata.kbd`. Install the [Interception driver](https://github.com/oblitum/Interception) once as administrator before first use.
- **`piclist`** — Runs in portable mode with data persisted at `$SCOOP/persist/piclist/data` and built-in auto-update disabled.
- **`sfw` / `sfw-beta`** — `sfw` extracts portably without creating a `sing-box` CLI shim; `sfw-beta` runs the official NSIS installer (requires Windows 10 2004+ and administrator privileges) to register `SFW.Service` and TUN support.
- **`sing-box` / `sing-box-beta`** — Persists `config`, `config.d`, `config.json`, and `cache.db` under `$SCOOP/persist/<app>`. TUN mode requires administrator privileges.
- **`taskwarrior-tui`** — Requires Taskwarrior installed separately (`scoop install main/task`).
- **`weasel`** — Persists user data at `$SCOOP/persist/weasel/Rime` and registers TSF IME + startup automatically. Log out or restart if the IME does not appear immediately.
- **`windbg`** — Extracts the architecture-matched MSIX payload portably (requires Windows 10 build 17763 / 1809+) and exposes `windbg`, `windbgx`, and the **WinDbg** Start Menu shortcut.
