# OptiNex v1.0.2

**Clean. Optimize. Perform.**

OptiNex is a lightweight, native C++20 Windows 10/11 (64-bit) system cleaner, hardware monitor, and performance optimization suite built with hardware-accelerated **Direct2D 1.1 & DirectWrite** — zero WebView, Electron, or Node.js overhead.

---

## Installer Information

| Field | Value |
| --- | --- |
| **File** | `OptiNex-Setup-v1.0.2.exe` |
| **Version** | `1.0.2` |
| **Size** | 2.86 MB (`3,003,806` bytes) |
| **Platform** | Windows 10 / Windows 11 (64-bit / x64) |
| **Privileges** | Administrator required (for ETW FPS tracking, RAM optimization & system cleanup) |
| **SHA-256** | `7350B179CED99B57208D0467BAA4F3D1CE93030F5499249B5D8723C82AB7BBB3` |

---

## Key Features

### Cleaning & Storage
- **C: Drive Safe Cleaner & File Inspector (`Quick Clean`)**
  - Scans 15+ safe deletable locations across `C:`: Windows & User Temp, Recycle Bin, Thumbnail/Icon Cache, **NVIDIA/AMD/DirectX Shader Cache**, Web Browser Caches (Brave, Chrome, Edge, Firefox, Opera, Vivaldi — passwords & cookies untouched), App/Game Launcher Caches (Discord, VS Code, Spotify, Steam, Epic Games, Teams, Riot, Battle.net), Developer Package Caches (`pip`, `npm`, `Yarn`, `NuGet`), Windows Update & Delivery Optimization Caches, System/Setup Logs, Crash Dumps & WER, Driver Unpack Leftovers (`C:\NVIDIA`, `C:\AMD`), Prefetch, and `Windows.old`.
  - Expand any category to inspect individual files sorted largest-first, locate files in Explorer (`📂`), and **remove items one by one** or by category.
  - **`Downloads Folder` (`REVIEW FIRST`)** is unchecked by default and removes selected files to the **Recycle Bin** for safety.
  - **`Page File & Virtual Memory` (`ADJUST ONLY`)** opens Windows *Performance Options → Advanced → Virtual Memory* instead of deleting `pagefile.sys` (`hiberfil.sys` offers a safe disable prompt).
- **Deep Junk Cleaner**, **Disk Cleaner** (with Top 10 largest files per drive), **Large Files Finder** (with `Show in Explorer`), and **Privacy Cleaner**.

### Optimization & Gaming
- **RAM Memory Optimizer** — trims inactive working sets of background apps (`EmptyWorkingSet`) while protecting critical Windows processes.
- **Game Mode** — enables 1ms timer resolution, switches to the High Performance power plan, boosts priority, and toggles the HUD overlay.
- **In-Game Performance Overlay (HUD)** — transparent, click-through overlay with customizable hotkey (default `Ctrl + Shift + O`), position, layout (Compact Bar / Detailed Panel), opacity (0%–100%), and real-time metrics (ETW FPS, GPU/CPU load & temperature via **NVML/NVAPI**, RAM, Disk, Network).
- **Startup Manager**, **Process Manager**, and **Background Apps Manager** with live search and mouse-wheel scrolling.

### Monitoring & System Tray
- **Real-Time System Monitor** — 1-second history graphs for CPU, RAM, GPU, **Disk I/O**, Network throughput, and sensor telemetry summary.
- **Custom Dark System Tray Menu** — live color-coded CPU% and RAM% header, compact quick actions, and **silent background Quick Clean** (cleans only your selected `Quick Clean` items without opening the main window, reporting results via tray balloon notification).
- **Customizable Tray Options (`Settings → SYSTEM TRAY MENU OPTIONS`)** — toggle which options appear in the tray menu:
  - *Quick Clean (C:)* (ON by default)
  - *Game Mode* (ON by default)
  - *Optimize RAM Now* (ON by default)
  - *System Monitor*, *Performance Overlay*, *Empty Recycle Bin*, *Settings* (OFF by default)
  - *Open OptiNex* and *Exit OptiNex* are always shown.
- **System Health Diagnostics** & **About Page** with diagnostics copy and **GitHub Releases Update Checker**.

---

## What's New in v1.0.2

- Expanded `Quick Clean` into a full **C: Drive Safe Cleaner & File Inspector** with expandable categories, search filtering, Explorer locate, and one-by-one file removal.
- Added **NVIDIA & DirectX Shader Cache** (`SAFE TO CLEAR`), **Downloads Folder** (`REVIEW FIRST`, unchecked by default), and **Page File / Virtual Memory** (`ADJUST ONLY` shortcut).
- Redesigned **System Tray right-click menu** with a dark rounded UI, live CPU/RAM pills, `ON`/`OFF` toggle badges, and **Settings toggles** to show/hide menu items.
- Tray **`Quick Clean (C:)`** now runs silently in the background on selected items only, with Windows tray balloon notifications.
- Added **NVML + NVAPI** real GPU temperature support and removed hardcoded fallback temperatures on the overlay.
- Added **Disk I/O** and **Sensor & Display Telemetry** cards to `System Monitor`, fixed 60FPS graph over-polling, and fixed Search Bar typing (`WM_CHAR`) plus scrolling across list pages.
- Added **Single-Instance Guard**, `--tray` startup flag support, and **Check for Updates** in `About`.

---

## Installation

1. Run `OptiNex-Setup-v1.0.2.exe` as **Administrator**.
2. Choose your installation directory (default: `C:\Program Files\OptiNex`).
3. Optional tasks:
   - **Create a desktop shortcut**
   - **Launch OptiNex automatically on Windows startup** (minimized to System Tray via `--tray`)
4. Click **Install**, then launch **OptiNex**.

### Uninstall
- Open **Windows Settings → Apps → Installed apps → OptiNex 1.0.2 → Uninstall**, or run the uninstall shortcut from the Start Menu. Running instances are closed automatically before uninstalling.

---

## System Requirements

- **OS:** Windows 10 (1903+) or Windows 11, 64-bit
- **RAM:** 2 GB minimum (uses ~45–55 MB while running)
- **Disk Space:** ~5 MB free for installation
- **Permissions:** Administrator privileges

---

## Safety Notes

- Protected Windows directories (`System32`, `SysWOW64`, `WinSxS`, `Windows Defender`), personal folders (`Desktop`, `Documents`, `Pictures`, `Music`, `Videos`), and critical OS processes are protected by `SafetyValidator`.
- Browser cleanup only targets cache folders — saved passwords, bookmarks, and login cookies are not deleted.
- Config and logs are stored in `%APPDATA%\OptiNex\`.

---

## Building from Source

Prerequisites: Visual Studio 2022 Build Tools (MSVC x64 + Windows 10 SDK + CMake + Ninja) and Inno Setup 6.

```powershell
powershell -ExecutionPolicy Bypass -File .\build_installer.ps1
```

Outputs:
- Release binary: `build\bin\Release\OptiNex.exe`
- Installer package: `dist\OptiNex-Setup-v1.0.2.exe`

---

## License

Copyright © 2026 OptiNex. All rights reserved.
