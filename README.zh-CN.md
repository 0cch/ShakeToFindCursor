<div align="center">
  <img src="docs/icon.png" width="88" alt="Shake to Find Cursor 应用图标">
  <h1>Shake to Find Cursor</h1>
  <p><strong>摇一摇鼠标，立刻找到光标。</strong></p>
  <p>一个轻巧的 Windows 托盘工具：晃动鼠标时，临时放大系统光标。<br>不用快捷键，不弹窗，不遮挡屏幕。</p>

  <p>
    <a href="https://github.com/0cch/ShakeToFindCursor/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/0cch/ShakeToFindCursor?style=flat-square&amp;label=release"></a>
    <a href="https://github.com/0cch/ShakeToFindCursor/releases"><img alt="总下载量" src="https://img.shields.io/github/downloads/0cch/ShakeToFindCursor/total?style=flat-square&amp;label=downloads"></a>
    <a href="https://github.com/0cch/ShakeToFindCursor/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/0cch/ShakeToFindCursor?style=flat-square"></a>
    <a href="https://github.com/0cch/ShakeToFindCursor/blob/main/LICENSE"><img alt="MIT 许可证" src="https://img.shields.io/github/license/0cch/ShakeToFindCursor?style=flat-square"></a>
    <img alt="Windows 10 和 11" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?style=flat-square">
  </p>

  <p>
    <a href="https://github.com/0cch/ShakeToFindCursor/releases/latest"><strong>下载</strong></a>
    ·
    <a href="#快速开始">快速开始</a>
    ·
    <a href="#工作原理">工作原理</a>
    ·
    <a href="README.md">English</a>
  </p>
</div>

<p align="center">
  <a href="https://github.com/0cch/ShakeToFindCursor/releases/latest">
    <img src="docs/demo.gif" alt="演示：晃动鼠标后 Windows 光标放大约 3 倍，随后自动恢复" width="900">
  </a>
</p>
<p align="center"><sub>效果示意：摇动鼠标，临时将系统光标放大约 3 倍。</sub></p>

## 不再满屏找光标

在高分辨率屏幕、超宽屏和多显示器桌面上，鼠标指针很容易淹没在背景里。为了找它而移动鼠标，看似只是一个小动作，却可能一天打断你很多次。

**Shake to Find Cursor** 会识别快速的左右或上下晃动。触发后，它会把真实的 Windows 光标放大到 **3×**，短暂停留，再平滑恢复；不会打开窗口，也不会覆盖屏幕内容。

```text
找不到光标？  →  晃动鼠标  →  光标放大 3×，持续约 0.8 秒  →  继续工作
```

## 为什么值得常驻

- **没有快捷键要记。** 一个自然的动作就是全部操作。
- **放大真实系统光标。** 支持箭头、文本、手型、忙碌、缩放等 13 种光标角色。
- **兼容自定义光标主题。** 自动读取当前 Windows 光标方案及最高分辨率 `.cur` 帧，切换主题后无需重启。
- **不会永久改变光标。** 放大、停留、缩小、恢复，整个动画约 0.8 秒完成。
- **原生、轻量、纯本地。** Win32/C++ 编写，单个小型 EXE，无 Electron 运行时、无遥测、无网络访问。
- **适合长期驻留。** 常驻系统托盘，可通过托盘菜单启用提权自启动。
- **同时提供 x64 与 x86。** 选择与你的 Windows 版本匹配的构建即可。

## 快速开始

1. 从下方链接**下载程序**。
2. **运行 EXE**，并在 UAC 提示中允许管理员权限。
3. **快速晃动鼠标**（左右或上下均可）。光标会放大约 0.8 秒。
4. **右键点击托盘图标**，可以启用自启动或退出程序。

| 构建版本 | 适用场景 | 下载 |
| :--- | :--- | :--- |
| **x64** | 大多数 Windows 10 / 11 电脑 | [**下载 x64 →**](https://github.com/0cch/ShakeToFindCursor/releases/latest/download/ShakeToFindCursor-x64.exe) |
| **x86** | 32 位 Windows 系统 | [**下载 x86 →**](https://github.com/0cch/ShakeToFindCursor/releases/latest/download/ShakeToFindCursor-x86.exe) |

> **为什么需要管理员权限？** Windows 只允许提权进程替换系统光标。该权限仅用于光标放大效果，以及可选的 Windows 任务计划自启动项。

## 工作原理

1. 底层鼠标钩子识别快速晃动：**500 毫秒内至少改变方向 5 次**。
2. 程序从 Windows 读取当前光标方案，并选择可用的最高分辨率帧。
3. 通过 Windows 系统光标 API 将光标放大到 **3×**。
4. 短暂停留后自动恢复原光标。

没有全屏覆盖层，没有屏幕变暗，没有光标聚光灯，也没有后台服务。

## 常见问题

<details>
<summary><strong>支持自定义光标主题吗？</strong></summary>
<br>
支持。v1.4 及以后版本会从注册表读取当前 Windows 光标方案，并支持高分辨率、多帧 <code>.cur</code> 文件。在 Windows 设置中切换光标主题后，程序会自动刷新，无需重启。
</details>

<details>
<summary><strong>为什么晃动后没有放大？</strong></summary>
<br>
动作需要足够快，并在半秒内多次改变方向。幅度太小或速度太慢可能无法触发。部分全屏应用和游戏会自行绘制软件光标，不经过 Windows 系统光标，因此可能不受影响。
</details>

<details>
<summary><strong>可以调整放大倍数、灵敏度或持续时间吗？</strong></summary>
<br>
目前尚未提供图形界面设置。默认参数位于 <a href="main.cpp"><code>CursorConfig</code></a>，可以修改后自行编译。
</details>

<details>
<summary><strong>会收集数据或联网吗？</strong></summary>
<br>
不会。程序没有遥测，也不会发起网络请求。源代码以 MIT 许可证开放。
</details>

<details>
<summary><strong>会永久修改我的光标吗？</strong></summary>
<br>
不会。放大效果是临时的，程序会自动恢复原系统光标，退出时也会执行恢复。
</details>

<details>
<summary><strong>支持哪些 Windows 版本？</strong></summary>
<br>
主要面向 Windows 10 和 Windows 11，每个版本同时提供 x64 与 x86 可执行文件。项目以 Windows 7 API 级别为目标，但旧系统未进行持续测试。
</details>

## 从源码构建

**环境要求：** Windows、安装“使用 C++ 的桌面开发”工作负载的 Visual Studio 2022、CMake 3.15+。

```powershell
cmake -S . -B build -A x64
cmake --build build --config Release
.\build\Release\ShakeToFindCursor.exe
```

构建 32 位版本时，将 `-A x64` 改为 `-A Win32`。

## 参与贡献

欢迎提交 Bug、兼容性反馈和 Pull Request。提出新功能时，请附上 Windows 版本、显示器配置和光标主题信息。

如果 Shake to Find Cursor 帮你少找了一次光标，欢迎给项目点一个 **Star**，让更多 Windows 用户发现它。

## 许可证

[MIT](LICENSE) © 2024 0CCh
