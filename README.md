# 🎹 RDK X5 Super Piano (特效钢琴可视化与双向 BLE MIDI 系统)

[English](#english) | [中文说明](#中文说明)

![Version](https://img.shields.io/badge/version-v11.0-00e5ff.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20RDK%20X5-blue.svg)
![Tech](https://img.shields.io/badge/Web%20Bluetooth-BLE%20MIDI-blueviolet.svg)
![No Build](https://img.shields.io/badge/build-none-22c55e.svg)

<p align="center">
  <a href="assets/preview.jpg" target="_blank">
    <img src="assets/preview.jpg" alt="RDK X5 Super Piano v11 运行效果：五线谱瀑布流与 36 键联动" width="900">
  </a>
</p>
<p align="center"><sub>点击缩略图查看大图 · 五线谱 + 瀑布流 + 36 键联动效果</sub></p>

---

<a name="中文说明"></a>
## 📖 中文说明

### 这是什么？
**RDK X5 Super Piano** 是一个基于**单文件 HTML** 实现的**网页端特效钢琴可视化与双向 BLE MIDI 互动系统**。

无需安装任何客户端或配置复杂的开发环境，只需用浏览器打开，即可通过**蓝牙（Web Bluetooth）**直接连接你的蓝牙电子琴，实现**边弹边看炫酷瀑布流特效、导入 `.mid` 曲谱跟弹纠错、甚至让网页动画自动驱动你的电子琴发声演奏**。

### 核心功能
- **双向 BLE MIDI 通信**：
  - **接收 (RX)**：你在电子琴上弹奏，网页实时显示五线谱、下落光效、粒子爆裂并计分。
  - **发送 (TX)**：网页点击琴键、电脑键盘弹奏或「自动演奏」动画，都会向电子琴发送 MIDI 指令使其**真实发声**。
  - **防回环与串行队列**：内置来源标记（`fromBle`）防止信号死循环回环；采用串行发送队列（TX Queue，4ms 间隔）避免多音和弦并发冲突。
- **抗断连与自愈机制**：
  - 每 4 秒主动发送 `Active Sensing (0xFE)` 保活心跳，防止电子琴长时间无操作自动休眠断连。
  - 意外断线后自动进行指数退避静默重连（最多 5 次，间隔 `attempt × 800ms`）。
  - 暂停、重置、切歌、切换模式或断连时自动发送 `All Notes Off (CC 123)` 防止卡键长音。
- **五种演奏与练习模式**：
  - `自由视觉`：随心弹奏，实时触发粒子与键盘动画。
  - `🤖 自动演奏`：瀑布流动画自动驱动并向蓝牙电子琴发送 MIDI 使其发声。
  - `✨ 超级钢琴`：发光圆角瀑布流 + 琴键高亮引导，等待你按下正确琴键。
  - `音游下落`：节奏下落判定模式，计算得分（SCORE）与连击（COMBO）。
  - `等待纠错`：按错提示并暂停等待，直到按下正确音符。
- **曲库与节奏控制**：
  - 内置 3 首示例曲目，支持导入本地 `.mid` / `.midi` 文件并自动八度折叠至 `C3–B5`（36 键）。
  - 支持 BPM 滑块实时变速（40–200 BPM）与强弱拍节拍器。
- **内置调试日志抽屉**：实时查看蓝牙连接状态、RX/TX 原始十六进制数据包与保活日志（最多保留 350 行），支持一键复制与清空。

### 仓库结构
```
rdkx5-super-piano/
├── README.md                       # 本文件（中英双语说明 + 排障 + 协议）
├── LICENSE                         # MIT License
├── .gitignore
├── CHANGELOG.md                    # 版本与改动记录
├── assets/
│   └── preview.jpg                 # 运行效果缩略图（点击放大）
└── rdkx5_super_piano_v11.html      # 全部源码（单文件，零依赖，直接拖入浏览器运行）
```

### 快速开始
**方式一：直接拖进浏览器（最简单，推荐）**
1. 从仓库下载 `rdkx5_super_piano_v11.html`（或在 GitHub 文件页点 **Raw** → 右键另存为）。
2. 把 HTML 文件**直接拖入 Chrome / Edge 窗口**，或双击用 Chrome / Edge 打开，无需安装、无需起服务。
3. **打开电脑的蓝牙**，点击右上角 **「未连接（点击扫描蓝牙）」**，选择你的 BLE MIDI 电子琴即可开始双向通信。
4. 若电子琴需要，先在其设置中开启 BLE MIDI 功能；连接后即可边弹边看特效，或用「自动演奏」驱动电子琴发声。

**方式二：本地服务（若浏览器在 `file://` 下限制蓝牙权限时的备选）**
```bash
# macOS / Linux / Git Bash
python3 -m http.server 8000
# Windows (Python Launcher)
py -m http.server 8000
```
再用 **Chrome / Edge** 访问 `http://localhost:8000/rdkx5_super_piano_v11.html`，开蓝牙后点击右上角扫描连接。

> **提示**：没有实体电子琴也能玩！页面内置 Web Audio 三角波合成器，直接使用电脑键盘（`Z`–`M`、`Q`–`U`、`I`–`P`）或鼠标即可弹奏。

### 电脑键盘映射（覆盖 C3–E5，共 29 键）
页面琴键音域为 `C3 (MIDI 48)` – `B5 (MIDI 83)`，共 36 键（21 白键 + 15 黑键）；电脑键盘映射覆盖低两个半八度：

| 音区 | 白键 | 黑键 |
|---|---|---|
| C3 – B3 | `Z`(C3) `X`(D3) `C`(E3) `V`(F3) `B`(G3) `N`(A3) `M`(B3) | `S`(C#3) `D`(D#3) `G`(F#3) `H`(G#3) `J`(A#3) |
| C4 – B4 | `Q`(C4) `W`(D4) `E`(E4) `R`(F4) `T`(G4) `Y`(A4) `U`(B4) | `2`(C#4) `3`(D#4) `5`(F#4) `6`(G#4) `7`(A#4) |
| C5 – E5 | `I`(C5) `O`(D5) `P`(E5) | `9`(C#5) `0`(D#5) |

### BLE MIDI 协议实现细节
| 项目 | 值 / 实现 |
|---|---|
| BLE MIDI Service UUID | `03b80e5a-ede8-4b33-a751-6ce34ec4c700` |
| BLE MIDI Characteristic UUID | `7772e5db-3868-4112-a1a9-f2669d106bf3` |
| 发包格式（5 字节） | `[0x80 \| ts_high6, 0x80 \| ts_low7, status, data1, data2]`，13-bit 毫秒时间戳 |
| Note On / Note Off | `0x90 note velocity` / `0x80 note 0x00` |
| 防休眠保活 | 每 4s 发送 `[0x80, 0x80, 0xFE]`（Active Sensing，需特征支持 `writeWithoutResponse`） |
| 防卡键 | `0xB0 123 0x00`（All Notes Off / CC 123） |
| TX 队列 | 串行发送，包间隔 4ms，避免 GATT 并发写冲突 |

### 浏览器兼容性
| 浏览器 | Web Bluetooth | 备注 |
|---|---|---|
| Chrome / Edge（Windows / macOS / Linux） | ✅ | 推荐；Windows 需开启蓝牙 LE 适配器 |
| Chrome（Android） | ✅ | 需 HTTPS 或 localhost |
| Safari（macOS / iOS） | ❌ | 目前不支持 Web Bluetooth |
| Firefox | ❌ | 默认不支持 Web Bluetooth |

### 常见问题排查（可点右上角「📋 调试日志」辅助定位）
| 现象 | 排查方向 |
|---|---|
| 提示 `navigator.bluetooth 不存在` | 请使用 Chrome / Edge（Safari、Firefox 不支持 Web Bluetooth）；若 `file://` 直接打开被浏览器安全策略拦截，改用方式二的 `http://localhost` 打开 |
| `getAvailability() = false` | 系统蓝牙未开启、适配器不可用或驱动异常；先在操作系统设置里打开蓝牙 |
| 扫描不到电子琴 | 确认琴已开启 **BLE MIDI** 功能（部分型号需在 MIDI/Bluetooth 菜单中显式打开）；设备需Broadcast 标准 BLE MIDI Service UUID；尽量靠近电脑 |
| 连上了但琴不发声 | 确认右上角 `🔊 MIDI输出:开`；确认琴的 MIDI IN / 音源开关开启；先用鼠标点页面琴键，若页面本身无声请点击页面以解除浏览器自动播放限制 |
| 长时间不弹自动断连 | 保活心跳仅在特征支持 `writeWithoutResponse` 时发送；断连后程序会自动静默重连最多 5 次 |
| 出现卡键长音 | 暂停 / 重置 / 切歌会发 `CC 123`；若仍长鸣，按电子琴的 Panic / All Notes Off |
| 导入 `.mid` 后无音符 | 仅解析标准 SMF（`MThd`/`MTrk`）的 Note On/Off 事件；导入后自动加 0.8s 前导时间，需点击「▶ 开始曲目」播放；导入曲目会按八度折叠至 `C3–B5` |
| 和弦偶发丢音或 TX 异常 | 查看日志中的 `TX 写入异常`；确认蓝牙信号质量，TX 队列已按 4ms 串行发送 |

### 已知限制与后续优化方向
- 键盘事件未屏蔽 `Ctrl`/`Alt`/`Win` 组合键，使用 `Ctrl+Z` 等快捷键时可能误触发 C3 音符。
- `.mid` 解析中 `Tempo (0x51)` 为全局共享变量，若速度元事件出现在第二个音轨、且第一音轨已有音符，首轨时间轴会按默认 500000 µs/拍计算；先全量预扫 Tempo 更稳妥。
- Canvas 未适配 `devicePixelRatio`，高分屏下线条略模糊；`roundRect` 依赖较新版本浏览器。
- RX 收到的音符也会经 Web Audio 本地合成一次，与电子琴本体发声叠加（仅影响试听音色，不影响 MIDI 通信）。

欢迎 Issue / PR 一起完善。

### 开源协议
本项目采用 [MIT License](LICENSE) 开源。

> **版权提示**：内置 3 首曲目为演示用简化音符序列，仅作功能展示；导入或演奏受版权保护的曲谱时请自行确认授权范围。

---

<a name="english"></a>
## 📖 English

### What is this?
**RDK X5 Super Piano** is a **single-file HTML interactive piano visualizer and bidirectional BLE MIDI system**.

With zero installation required, you can open it in a browser, connect your Bluetooth MIDI keyboard via **Web Bluetooth**, and enjoy **real-time waterfall visuals, `.mid` file practice with error-waiting, and even an Auto-Play mode that drives your physical piano to play sound automatically**.

### Key Features
- **Bidirectional BLE MIDI Communication**:
  - **RX (Keyboard → Web)**: Play on your physical MIDI keyboard to trigger real-time scrolling staff, waterfall bars, particle bursts, and scoring.
  - **TX (Web → Keyboard)**: Clicking keys, typing on your PC keyboard, or running Auto-Play sends standard BLE MIDI Note On/Off messages so your **physical keyboard plays sound**.
  - **Loopback Prevention & Serial TX Queue**: `fromBle` source tagging prevents echoed MIDI loops; a serial TX queue (4ms spacing) handles concurrent chord messages safely.
- **Anti-Disconnect & Auto-Reconnect**:
  - Sends an `Active Sensing (0xFE)` keep-alive heartbeat every 4 seconds to prevent keyboard sleep.
  - Automatic silent exponential-backoff reconnection (up to 5 attempts, `attempt × 800ms`) on unexpected drops.
  - Sends `All Notes Off (CC 123)` on pause, reset, song switch, mode switch, or disconnect to prevent stuck notes.
- **5 Play & Practice Modes**:
  - `Free Visual` – Play freely with real-time lights and particles.
  - `Auto Play` – Automatically animates and sends MIDI to your physical keyboard.
  - `Super Piano` – Glowing waterfall + key-guide highlighting that waits for your input.
  - `Rhythm Fall` – Falling-note rhythm game with Score & Combo tracking.
  - `Wait & Correct` – Pauses until you press the correct highlighted keys.
- **Built-in Songs, MIDI Import & Metronome**:
  - Includes 3 demo songs and supports importing local `.mid` / `.midi` files (auto-octave-folded to `C3–B5`, 36 keys).
  - Adjustable BPM slider (`40–200 BPM`) and visual/audio metronome.
- **Built-in Web Audio Synth**: A triangle-wave synthesizer ensures you can still hear notes without a physical keyboard.
- **Debug Log Drawer**: Inspect live BLE connection events, raw RX/TX hex packets, and keep-alive heartbeats (350-line buffer) with one-click copy.

### Quick Start
**Option 1 — Drag & drop (easiest)**
1. Download `rdkx5_super_piano_v11.html` from this repository.
2. **Drag the HTML file into a Chrome / Edge window** (or double-click to open it). No install, no local server needed.
3. **Turn on your PC's Bluetooth**, then click the top-right **Bluetooth button** to scan and pair your BLE MIDI keyboard.

**Option 2 — Local server (fallback if your browser restricts Bluetooth on `file://`)**
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000/rdkx5_super_piano_v11.html` in **Chrome / Edge**, enable Bluetooth, and click the top-right Bluetooth button.

> **Tip**: No MIDI keyboard? Play directly using your mouse or PC keyboard (`Z`–`M`, `Q`–`U`, `I`–`P`); the built-in Web Audio synth produces sound.

### BLE MIDI Protocol
- Service: `03b80e5a-ede8-4b33-a751-6ce34ec4c700`
- Characteristic: `7772e5db-3868-4112-a1a9-f2669d106bf3`
- Packet: `[0x80|ts_hi6, 0x80|ts_lo7, status, data1, data2]` (13-bit ms timestamp)
- Keep-alive: `[0x80, 0x80, 0xFE]` every 4s; Panic: `0xB0 123 0x00`

### Compatibility
Chrome / Edge (desktop) and Chrome (Android) support Web Bluetooth; Safari and Firefox do not.

### License
Distributed under the [MIT License](LICENSE).
