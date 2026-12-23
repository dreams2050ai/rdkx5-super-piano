# 更新日志 (CHANGELOG)

## v11.0 — 2026-12-23（首次开源整理）

### 功能基线（原始 HTML v11）
- 单文件 HTML，零构建、零外部依赖。
- 双向 BLE MIDI：RX 接收电子琴演奏、TX 驱动电子琴发声；`fromBle` 防回环 + 串行 TX 发送队列（4ms 间隔）。
- 4s `Active Sensing (0xFE)` 防休眠保活；最多 5 次指数退避静默重连；`All Notes Off (CC 123)` 防卡键。
- 5 种模式：自由视觉、自动演奏、超级钢琴、音游下落、等待纠错。
- 内置 3 首演示曲目；支持 `.mid` / `.midi` 导入并自动八度折叠至 `C3–B5`；40–200 BPM 变速与节拍器。
- Web Audio 内置合成器、五线谱 + 瀑布流 + 粒子特效、调试日志抽屉（复制 / 清空）。

### 本次开源整理补充
- 新增 `README.md`（基于原 `github_readme.md` 扩充：仓库结构、完整键盘映射表、BLE MIDI 协议参数、浏览器兼容性、常见问题排查表、版权提示、English 对照）。
- 新增 `LICENSE`（MIT License）。
- 新增 `.gitignore`、`CHANGELOG.md`。
- `rdkx5_super_piano_v11.html` 保持原始版本原样归档，未改动核心逻辑。

### 文档补强（2026-12-23）
- 新增 `assets/preview.jpg` 运行效果缩略图（1200×570，点击可查看大图），嵌入 README 顶部。
- 修正运行说明：**下载 HTML 后可直接拖入 Chrome/Edge 或双击运行，打开电脑蓝牙即可扫描连接电子琴**；`python -m http.server` 降级为浏览器限制 `file://` 蓝牙权限时的备选方案，中英文说明与排障表同步更新。

### 后续可选加固项（已记录在 README「已知限制」）
1. 键盘事件屏蔽 `Ctrl`/`Alt`/`Meta` 组合键，避免快捷键误触音符。
2. `.mid` 解析预扫描全部音轨的 Tempo (0x51) 事件再计算时间轴。
3. Canvas 适配 `devicePixelRatio`，并为 `roundRect` 提供兼容回退。
4. RX 音符本地合成可加独立开关，避免与电子琴本体发声叠加。
