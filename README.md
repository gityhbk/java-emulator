# Java 模拟器（J2ME Emulator）

Gizlet OS 掌机上的 **J2ME（MIDP 2.0 / CLDC）游戏模拟器**，运行玩家自己的老式手机 `.jar` 游戏（不是桌面 Java 运行环境）。基于 [BEILIFEIYUE/EasyJ2me](https://github.com/BEILIFEIYUE/EasyJ2me)（FreeJ2ME 内核）的 GPL-3.0-only 衍生版，新增游戏速度、高清超采样渲染和细腻画面滤镜三项功能，已在 R36S v30 掌机上用多款 J2ME 游戏实测通过。

## 中文说明

### 简介

Java 模拟器面向 Gizlet OS 掌机，运行玩家自己的 `.jar` J2ME 游戏。启动时会自动扫描 `/home/JavaEmulator`、`/media/tf1/JavaEmulator`、`/media/tf2/JavaEmulator` 以及应用可写的 `GIZLET_SHARED_DIR`（TF1 卡中可见的 `shared/io.github.gityhbk.javaemulator`）并合并为游戏库，支持全部 / 收藏 / 历史标签页、翻页与按键重映射。前三个目录对应用只读，想在应用内直接删除 `.jar` 文件请把游戏放进共享目录；对只读目录中游戏执行删除会从游戏库移除并清除存档，原文件仍需手动删除。这些目录与旧版 EasyJ2me / EasyJ2me HD 完全分开；应用使用独立包 ID `io.github.gityhbk.javaemulator`，游戏存档、设置、收藏、历史与日志均独立保存。Java 运行环境使用 Gizlet OS 共享的 `github.com/gizlet/runtime-java`（OpenJDK 21 LTS），安装包内不附带 JRE。本应用是原生 SDL2 + JVM 程序，无法编译为 WebAssembly，因此不提供网页试玩包，仅提供 Gizlet OS（aarch64）安装包。

### 新增加功能

在 **SELECT → 显示设置** 中可设置以下三项，均保存在 `settings.ini`，并支持在游戏的“游戏专属配置”（Y → 游戏专属配置）中单独设置：

1. **游戏速度（1x / 2x / 3x / 4x，默认 2x）**
   通过 `VirtualClock` / `VirtualTimer` 与 `MIDletLoader` 字节码插桩，重定向 MIDlet 的 `System.currentTimeMillis()`、`System.nanoTime()`、`Thread.sleep()`、`Object.wait()` 与 `java.util.Timer`，让游戏逻辑、动画和定时器按倍速运行。运行中可实时切换，默认 2x 让老游戏更流畅；需要原速可切到 1x。

2. **高清渲染（1x / 2x / 3x / 4x，默认 2x）**
   以 `screen size × HD 倍率` 超采样渲染游戏画面：`PlatformImage.renderScale` 让图像按倍率物理化，`PlatformGraphics` / `PlatformFont` 绘制抗锯齿文字、不透明行快拷与半透明 SrcOver 混合，`drawRegion` 支持变换并缓存字体度量；输出纹理线性缩小显示。文字和矢量图形更清晰，下次启动游戏时生效，R36S 上 4x 性能开销较大。

3. **画面滤镜（细腻 / 关，默认细腻）**
   边缘感知放大算法（`app_update_shader_texture`，带 min/max 钳制，非 Windows 平台最多 4 线程），让 LCD 画面更细腻平滑，避免生硬的像素阶梯；超采样生成的高清文字与矢量细节保持原始清晰度。切换后立即生效。

为容纳新增设置，显示设置改为 5 行滚动列表并带滚动条。同时按 Gizlet 技能规范更新了 `gizlet.toml` 描述、按键说明、商店文案与截图，并补充了 Linux 下的构建/预览支持。

### 安装与使用

1. 在本仓库的 [Releases](https://github.com/gityhbk/java-emulator/releases) 下载 `io.github.gityhbk.javaemulator-0.4.1-aarch64-unknown-linux-gnu-lite.gzl`。
2. 在掌机上安装：`gizlet install io.github.gityhbk.javaemulator-0.4.1-aarch64-unknown-linux-gnu-lite.gzl`。
3. 把 `.jar` 游戏放入上述 `JavaEmulator` 目录或 `GIZLET_SHARED_DIR`，启动 Java 模拟器即可在游戏库中游玩。
4. 按 **SELECT** 打开程序菜单 → **显示设置**，调整游戏速度、高清渲染与画面滤镜。

**只有一张 TF 卡时**：使用 Gizlet OS 系统卡（4 分区 storage-v2）时，启动应用后 Launcher 会自动创建 `GIZLET_SHARED_DIR`，在电脑上就是 `GIZLETDATA` 分区里的 `shared/io.github.gityhbk.javaemulator/`。把 `.jar` 放到这里即可在应用内彻底删除游戏；若文件夹不存在，在电脑的 `GIZLETDATA` 分区手动新建即可。老款 3 分区卡的共享目录位于不可见的系统分区，只能把游戏放在 `/home/JavaEmulator`，删除时仅从游戏库隐藏原文件。详见 `store/about.zh-CN.md`。

### 手柄操作

- **方向键**：菜单移动焦点；游戏中发送方向键
- **A**：确认 / 运行；游戏中为右软键
- **B**：返回 / 取消；游戏中为 OK 键
- **X**：全部页刷新、收藏页取消收藏、历史页清除历史；游戏中为数字 0
- **Y**：游戏菜单（收藏、排序、删除 JAR）；游戏中为左软键
- **L1 / R1**：上一页 / 下一页；**L2 / R2**：切换标签页；游戏中默认 L1=1、R1=3、L2=7、R2=9、L3=5
- **左摇杆**：游戏中默认发送 2/4/6/8；**右摇杆左右**：`*` / `#`
- **SELECT**：随时打开 / 关闭程序菜单；**START**：询问是否返回主页

### 测试与来源

- 已在 R36S v30（Gizlet OS）安装多款 J2ME 游戏实测，三项功能均正常。
- 本版本作为独立作品发布，使用独立包 ID 与游戏目录；保留原作者 BEILIFEIYUE 的 GPL-3.0-only 署名与许可声明。
- 许可：EasyJ2me 本体为 GPL-3.0-only；FreeJ2ME 及第三方组件许可见 `LICENSE`、`THIRD_PARTY_NOTICES.md` 与 `licenses/`。

---

## English

J2ME Emulator is a GPL-3.0-only derivative of [BEILIFEIYUE/EasyJ2me](https://github.com/BEILIFEIYUE/EasyJ2me) (based on the FreeJ2ME core) for Gizlet OS handhelds. It keeps the original gamepad-first library and adds three display/performance features: game speed, HD supersampled rendering and a smooth picture filter. All features were tested on a physical R36S v30 with multiple J2ME games.

### Overview

Java 模拟器 plays the player's own `.jar` MIDlets (classic 2000s feature-phone games) — not desktop Java apps. On every start it scans `/home/JavaEmulator`, `/media/tf1/JavaEmulator`, `/media/tf2/JavaEmulator` and the app's writable `GIZLET_SHARED_DIR` (`shared/io.github.gityhbk.javaemulator` on TF1) and merges them into one library with All / Favorites / History tabs, paging and remappable keys. The first three folders are read-only to apps: to delete `.jar` files completely in-app, put them in `GIZLET_SHARED_DIR`; deleting a game from a read-only folder removes it from the library and clears its save data, while the original `.jar` must be deleted manually. These folders and the package ID `io.github.gityhbk.javaemulator` are separate from EasyJ2me / EasyJ2me HD. Java is provided by Gizlet OS through the shared `github.com/gizlet/runtime-java` (OpenJDK 21 LTS) package; no JRE is bundled.

### New features

All three are available under **SELECT → Display settings**, saved in `settings.ini` and also configurable per game (**Y → Game profile**):

1. **Game speed (1x–4x, default 2x)**
   `VirtualClock` / `VirtualTimer` and bytecode rewriting in `MIDletLoader` redirect the MIDlet's `System.currentTimeMillis()`, `System.nanoTime()`, `Thread.sleep()`, `Object.wait()` and `java.util.Timer` call sites to a scaled clock, so game logic, animation and timers run up to 4x faster. Can be changed live while playing; the default 2x makes old games feel smoother, and 1x restores stock speed.

2. **HD supersampled rendering (1x–4x, default 2x)**
   The Java host renders the MIDlet framebuffer at `screen size × HD factor`: `PlatformImage.renderScale` makes images physical at the chosen scale, while `PlatformGraphics` / `PlatformFont` draw anti-aliased text, fast row copies for opaque blits, SrcOver for translucent blits, `drawRegion` transforms and cached font metrics; the output texture is downscaled linearly. Takes effect on the next game start; 4x is the slowest on the R36S.

3. **Picture filter (Smooth / Off, default Smooth)**
   An edge-aware upscaling pass (`app_update_shader_texture`, min/max clamp, up to 4 worker threads on non-Windows) makes the LCD picture smoother and finer instead of hard pixel stairs, while supersampled text and vector detail stay crisp. Applies immediately when toggled.

Display settings is now a 5-row scrolling list with a scrollbar. Gizlet skill conventions were also applied to `gizlet.toml`, store copy, screenshots and docs, and `scripts/dev.py` gained Linux build/preview support.

### Install and use

1. Download `io.github.gityhbk.javaemulator-0.4.1-aarch64-unknown-linux-gnu-lite.gzl` from [Releases](https://github.com/gityhbk/java-emulator/releases).
2. Install on the handheld: `gizlet install io.github.gityhbk.javaemulator-0.4.1-aarch64-unknown-linux-gnu-lite.gzl`.
3. Put `.jar` games in one of the `JavaEmulator` folders above or in `GIZLET_SHARED_DIR`, and launch them from the library.
4. Press **SELECT** → **Display settings** to change game speed, HD render and picture filter.

**With only one TF card:** on a 4-partition storage-v2 Gizlet OS system card, the Launcher creates `GIZLET_SHARED_DIR` automatically; on a PC it is `shared/io.github.gityhbk.javaemulator/` inside the `GIZLETDATA` partition. Put `.jar` games there to delete them completely in-app; if the folder is missing, create it on `GIZLETDATA` from your PC. Legacy 3-partition cards keep the shared folder on a hidden system partition, so use `/home/JavaEmulator` and delete original `.jar` files manually. See `store/about.en.md`.

### Controls

- **D-pad**: move focus; in-game direction keys
- **A**: confirm / run; in-game right softkey
- **B**: back / cancel; in-game OK
- **X**: refresh All / unfavorite / clear history; in-game key 0
- **Y**: game menu (favorites, sort, delete JAR); in-game left softkey
- **L1 / R1**: previous / next page; **L2 / R2**: switch tab; in-game defaults L1=1, R1=3, L2=7, R2=9, L3=5
- **Left stick**: 2/4/6/8; **right stick left/right**: `*` / `#`
- **SELECT**: open/close program menu; **START**: ask to return home

### Testing and upstream

- Built with `scripts/dev.py` and verified on an R36S v30 (Gizlet OS) with multiple games; all three features work without issues.
- Published as an independent Gizlet with its own package ID and game folders; the upstream author's GPL-3.0-only attribution is preserved.
- Licence: EasyJ2me is GPL-3.0-only; see `LICENSE`, `THIRD_PARTY_NOTICES.md` and `licenses/` for third-party components.
