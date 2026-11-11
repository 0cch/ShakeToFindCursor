<div align="center">
  <img src="docs/icon.png" width="88" alt="Shake to Find Cursor app icon">
  <h1>Shake to Find Cursor</h1>
  <p><strong>Shake your mouse. Find your cursor. Instantly.</strong></p>
  <p>A tiny Windows tray utility that magnifies the cursor for a moment when you shake the mouse.<br>No hotkey. No overlay. No interruption.</p>

  <p>
    <a href="https://github.com/0cch/ShakeToFindCursor/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/0cch/ShakeToFindCursor?style=flat-square&amp;label=release"></a>
    <a href="https://github.com/0cch/ShakeToFindCursor/releases"><img alt="Total downloads" src="https://img.shields.io/github/downloads/0cch/ShakeToFindCursor/total?style=flat-square&amp;label=downloads"></a>
    <a href="https://github.com/0cch/ShakeToFindCursor/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/0cch/ShakeToFindCursor?style=flat-square"></a>
    <a href="https://github.com/0cch/ShakeToFindCursor/blob/main/LICENSE"><img alt="MIT License" src="https://img.shields.io/github/license/0cch/ShakeToFindCursor?style=flat-square"></a>
    <img alt="Windows 10 and 11" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?style=flat-square">
  </p>

  <p>
    <a href="https://github.com/0cch/ShakeToFindCursor/releases/latest"><strong>Download</strong></a>
    ·
    <a href="#quick-start">Quick start</a>
    ·
    <a href="#how-it-works">How it works</a>
    ·
    <a href="README.zh-CN.md">简体中文</a>
  </p>
</div>

<p align="center">
  <a href="https://github.com/0cch/ShakeToFindCursor/releases/latest">
    <img src="docs/demo.gif" alt="Demo: shaking the mouse enlarges the Windows cursor 3 times, then restores it automatically" width="900">
  </a>
</p>
<p align="center"><sub>Illustrative demo: shake to temporarily enlarge the system cursor 3×.</sub></p>

## The cursor problem, solved

On high-resolution displays, ultrawide monitors, and multi-monitor desks, the pointer can disappear into the background. Moving the mouse to find it is a small interruption that happens all day.

**Shake to Find Cursor** watches for a quick back-and-forth mouse gesture. When it recognizes a shake, it enlarges your real Windows cursor to **3×**, holds it for a moment, and smoothly restores it—without opening a window or covering your screen.

```text
Can't find the pointer?  →  Shake the mouse  →  3× cursor for 0.8 s  →  Back to work
```

## Why people keep it running

- **No shortcut to remember.** One natural gesture is the entire interface.
- **Uses the real system cursor.** It scales all 13 cursor roles, including Arrow, I-beam, Hand, busy, and resize cursors.
- **Works with your cursor theme.** Loads the active Windows cursor scheme and its highest-resolution `.cur` frames, then reloads automatically when you change themes.
- **Nothing stays enlarged.** The cursor grows, holds, shrinks, and restores itself in about 0.8 seconds.
- **Tiny and local.** Native Win32/C++, a single small EXE, no Electron runtime, no telemetry, and no network access.
- **Designed to live in the tray.** Optional elevated auto-start is available from the tray menu.
- **x64 and x86 builds.** Download the build that matches your Windows installation.

## Quick start

1. **Download the app** from the table below.
2. **Run the EXE** and approve the administrator prompt.
3. **Shake the mouse quickly** left and right (or up and down). The cursor enlarges for about 0.8 seconds.
4. **Right-click the tray icon** to enable auto-start or exit the app.

| Build | Recommended for | Download |
| :--- | :--- | :--- |
| **x64** | Most Windows 10 and 11 PCs | [**Download x64 →**](https://github.com/0cch/ShakeToFindCursor/releases/latest/download/ShakeToFindCursor-x64.exe) |
| **x86** | 32-bit Windows installations | [**Download x86 →**](https://github.com/0cch/ShakeToFindCursor/releases/latest/download/ShakeToFindCursor-x86.exe) |

> **Why does it need administrator access?** Windows only allows applications to replace system cursors from an elevated process. Shake to Find Cursor uses that permission solely for the cursor magnification effect and the optional Windows Task Scheduler auto-start entry.

## How it works

1. The app tracks cursor movement and recognizes a fast shake: at least **5 direction changes within 500 ms** while exceeding the minimum movement speed.
2. It reads the active cursor scheme from Windows and selects the highest-resolution frame available.
3. The current cursor is scaled to **3×** using the Windows system cursor API.
4. After a short hold, the original cursor is restored automatically.

There is no full-screen overlay, screen dimming, cursor spotlight, or background service.

<details>
<summary><strong>Advanced: mouse tracking mode</strong></summary>
<br>
The app uses timer-based polling by default. If shake detection feels inconsistent in your environment, launch it with <code>--hook</code> to use a low-level Windows mouse hook instead.
</details>

## FAQ

<details>
<summary><strong>Does it work with custom cursor themes?</strong></summary>
<br>
Yes. Version 1.4 and later reads the active Windows cursor scheme from the registry and supports high-resolution, multi-frame <code>.cur</code> files. Changing the cursor theme in Windows Settings is picked up without restarting the app.
</details>

<details>
<summary><strong>Why did the cursor not enlarge?</strong></summary>
<br>
The shake motion should be quick and include several direction changes within half a second. Very small or slow movements may not trigger it. Some full-screen applications and games draw a software cursor instead of using the Windows system cursor, so they may not be affected.
</details>

<details>
<summary><strong>Can I change the scale, sensitivity, or duration?</strong></summary>
<br>
Not from the UI yet. The default values are defined in <a href="main.cpp"><code>CursorConfig</code></a> and can be changed when building from source.
</details>

<details>
<summary><strong>Does it collect data or require internet access?</strong></summary>
<br>
No. The app has no telemetry and makes no network requests. The source code is available under the MIT license.
</details>

<details>
<summary><strong>Does it permanently change my cursor?</strong></summary>
<br>
No. The enlarged cursor is temporary and the previous system cursor is restored automatically. The app restores the normal cursor on exit as well.
</details>

<details>
<summary><strong>Which versions of Windows are supported?</strong></summary>
<br>
Windows 10 and Windows 11 are the primary targets. Both x64 and x86 executables are published for each release. The project also targets the Windows 7 API level, but older systems are not actively tested.
</details>

## Build from source

**Requirements:** Windows, Visual Studio 2022 with the Desktop development with C++ workload, and CMake 3.15+.

```powershell
cmake -S . -B build -A x64
cmake --build build --config Release
.\build\Release\ShakeToFindCursor.exe
```

For a 32-bit build, replace `-A x64` with `-A Win32`.

## Contributing

Bug reports, compatibility notes, and pull requests are welcome. If you have a feature idea, open an issue and describe your Windows version, display setup, and cursor theme.

If Shake to Find Cursor saves you from one more cursor hunt, **give the project a star**. It helps more Windows users discover the tool.

## License

[MIT](LICENSE) © 2024 0CCh
