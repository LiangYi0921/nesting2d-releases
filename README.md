<p align="center">
  <img src="assets/Nest2D.svg" alt="Nest2D Logo" width="96" height="96" />
</p>

<h1 align="center">Nest2D</h1>

<p align="center">
  <strong>2D True-Shape Steel Plate Nesting, CAM/CNC Toolpath &amp; Stock/Offcut Manager</strong><br />
  <strong>二维异形钢板真形套料、CAM/CNC 数控切割与原料/余料库存管理系统</strong>
</p>

<p align="center">
  <a href="https://github.com/LiangYi0921/nesting2d-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/LiangYi0921/nesting2d-releases?display_name=tag&style=flat-square" alt="Latest Release" />
  </a>
  <a href="https://github.com/LiangYi0921/nesting2d-releases/releases">
    <img src="https://img.shields.io/github/downloads/LiangYi0921/nesting2d-releases/total?style=flat-square" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-blue?style=flat-square" alt="Platforms" />
</p>

<p align="center">
  <a href="#english">English</a> &nbsp;|&nbsp; <a href="#中文">简体中文</a>
</p>

---

<a id="english"></a>

## English

> **Note:** This repository hosts official pre-built binary releases, documentation, and issue tracking for **Nest2D**. 

### Screenshots

| Main Nesting Workspace (English) | CAM / CNC Toolpath & Pierce Preview |
| :---: | :---: |
| ![Main Workspace](assets/screenshots/main_workspace.png) | ![CAM Toolpath](assets/screenshots/cam_toolpath.png) |

| Stock & Offcut Database Manager | Bilingual UI (简体中文) |
| :---: | :---: |
| ![Stock Manager](assets/screenshots/stock_manager.png) | ![Chinese UI](assets/screenshots/main_workspace_zh.png) |

---

### Download

Download the latest version from the [**Releases**](https://github.com/LiangYi0921/nesting2d-releases/releases/latest) page:

| Platform | Architecture | Package | Highlights |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11** | x64 | `Nest2D_v*_Win64_Portable.zip` | Portable (no install), Direct3D 11 GPU compute, **Tekla Structures 19 & 2023 live bridge** |
| **macOS 12+** | Apple Silicon (`arm64`) | `Nest2D_v*_macOS_arm64.tar.gz` | Self-contained `Nest2D.app` (bundled libs), **Metal GPU compute** |
| **Linux** | `x86_64` (Ubuntu 24.04) | `Nest2D_v*_Linux_x86_64.tar.gz` | Portable tarball, OpenGL 3 + multi-core CPU engine |

#### Quick Installation & First Launch

- **Windows:**
  1. Extract `Nest2D_v*_Win64_Portable.zip` to any writable folder (e.g., `D:\Nest2D`).
  2. Double-click `Nest2D.exe`.
  3. Data (`nesting_stock.db` and `nest_settings.json`) is stored next to `Nest2D.exe`.
- **macOS:**
  1. Extract and move `Nest2D.app` to `/Applications` (or any folder).
  2. Because this build is ad-hoc signed (not Apple-notarized), if Gatekeeper blocks the first launch, run once in Terminal:
     ```bash
     xattr -cr /Applications/Nest2D.app
     ```
  3. Data is stored in `~/Library/Application Support/Nest2D/`.
- **Linux (Ubuntu 24.04 / WSL2):**
  1. Install runtime dependencies:
     ```bash
     sudo apt update
     sudo apt install -y libglfw3 libgl1 libsqlite3-0 libboost-json1.83.0 zenity xdg-utils fonts-noto-cjk
     ```
  2. Extract and run `./Nest2D`.

> **Try it in 1 click:** Launch Nest2D and click **Sample Demo** (or press `F5`) to load the bundled steel workshop plates and run true-shape 2D nesting immediately.
>
> **Large Sample Dataset:** Download [**BIG_SAMPLES.zip**](https://github.com/LiangYi0921/nesting2d-releases/raw/main/BIG_SAMPLES.zip) (~2.8 MB, 6,696 files) for real-world stress testing — includes `dxf_parts/`, `nc1_plates/`, and `all_plates.dxf`.

---

### Features

- **BIM & CAD Plate Importers**
  - **Live Active Tekla Structures Bridge** *(Windows only)*: Directly reads active Tekla Structures 19.0 & 2023 models (all or selected parts) with zero redistributed Trimble DLLs.
  - **Tekla JSON**: Contour plates (`kind == "plate"`, chamfer types `0..4`) and flat-plate beams (`PL<t>*<w>`), automatically deduplicated and grouped by `(Material, Thickness)`.
  - **DSTV NC1**: Batch-import folders of `.nc1` plate files with holes, slots, and arc contours.
  - **DXF**: Batch DXF folder + `parts_list.txt`, or single multi-plate **Big DXF** with automatic bounding-box label matching and interactive confirmation dialog.
- **True-Shape 2D Nesting Engine**
  - Convex decomposition and Minkowski sum, with NFP/IFP caching.
  - Arbitrary contours & inner cutouts, multi-angle rotation, **part-in-hole nesting**, and complementary pairing.
  - Plus optional **GPU compute acceleration** (Direct3D 11 on Windows, Metal on macOS).
- **CAM / CNC Cutting Toolpath & Post-Processor**
  - Built-in **Laser / Plasma / Oxy-Fuel** cutting presets.
  - Lead-in / lead-out, Common-Line Cutting (CLC), Bridge Cutting, Chain-Linking, Thermal Distortion Sequencing, and Micro-Joints (Tabs).
  - Interactive toolpath playback preview, plus **R12 DXF** and **ISO G-code (`.nc` / `.gcode`)** export.
- **SQLite Stock, Remnant & Shop Reports**
  - Manages raw plates, irregular polygon offcuts, nesting jobs, and full stock audit transactions.
  - Prioritizes available offcuts first and automatically extracts & saves usable guillotine / irregular remnants on job commit.
  - Exports printable **HTML / PDF reports** (with embedded vector SVG cutting layouts) and **Excel CSV** cut lists & stock inventories.
- **Modern Interactive UI**
  - Fast C++20 native GUI (Dear ImGui), smooth pan/zoom 2D canvas, manual drag-to-move and `R`-to-rotate with live collision checks.
  - Multiple themes (Dark CAD, Light, Slate, Blueprint, Sakura Pink, System), DPI scaling, and **English / 简体中文** live switching.

---

### Author & Contact

- **Author:** LiangYi (Hangzhou, China) / 梁意（杭州）
- **Email / Business Cooperation:** `16848615@qq.com`
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/LiangYi0921/nesting2d-releases/issues)

### Disclaimer

Operators **must** inspect and verify generated G-code, kerf compensation, lead-ins/lead-outs, and part clearances before cutting on production CNC equipment.

---

<a id="中文"></a>

## 简体中文

> **说明：** 本仓库仅用于发布 **Nest2D** 的官方预编译安装包、使用说明与问题反馈（Issues）。

### 界面截图

| 主套料工作区（简体中文） | CAM / CNC 切割刀路与穿孔预览 |
| :---: | :---: |
| ![主工作区](assets/screenshots/main_workspace_zh.png) | ![刀路预览](assets/screenshots/cam_toolpath.png) |

| 原料与余料库存管理 | 双语界面（English） |
| :---: | :---: |
| ![库存管理](assets/screenshots/stock_manager.png) | ![英文界面](assets/screenshots/main_workspace.png) |

---

### 下载安装

请前往 [**Releases**](https://github.com/LiangYi0921/nesting2d-releases/releases/latest) 页面下载对应平台的最新版本：

| 平台 | 架构 | 安装包 | 特性说明 |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11** | x64 | `Nest2D_v*_Win64_Portable.zip` | 绿色免安装，支持 Direct3D 11 GPU 加速，**支持 Tekla Structures 19 / 2023 实时直连** |
| **macOS 12+** | Apple Silicon (`arm64`) | `Nest2D_v*_macOS_arm64.tar.gz` | 独立 `Nest2D.app`（已内置依赖库），**支持 Metal GPU 加速** |
| **Linux** | `x86_64` (Ubuntu 24.04) | `Nest2D_v*_Linux_x86_64.tar.gz` | 绿色压缩包，OpenGL 3 + 多核 CPU 引擎 |

#### 快速安装与首次启动

- **Windows：**
  1. 将 `Nest2D_v*_Win64_Portable.zip` 解压至任意可写目录（如 `D:\Nest2D`）。
  2. 双击运行 `Nest2D.exe`。
  3. 库存数据库（`nesting_stock.db`）与配置文件（`nest_settings.json`）保存在程序同级目录。
- **macOS：**
  1. 解压并将 `Nest2D.app` 拖入 `/Applications`（或任意目录）。
  2. 由于本包采用临时签名（未经过 Apple 公证），首次打开若提示“无法验证开发者”，请在终端执行一次：
     ```bash
     xattr -cr /Applications/Nest2D.app
     ```
  3. 数据库与配置文件保存在 `~/Library/Application Support/Nest2D/`。
- **Linux（Ubuntu 24.04 / WSL2）：**
  1. 安装运行依赖：
     ```bash
     sudo apt update
     sudo apt install -y libglfw3 libgl1 libsqlite3-0 libboost-json1.83.0 zenity xdg-utils fonts-noto-cjk
     ```
  2. 解压后执行 `./Nest2D`。

> **一键快速体验：** 启动软件后点击工具栏 **示例体验**（或按 `F5`），即可自动加载内置钢结构异形板件并运行真形套料。
>
> **大型测试样例包：** 下载 [**BIG_SAMPLES.zip**](https://github.com/LiangYi0921/nesting2d-releases/raw/main/BIG_SAMPLES.zip)（约 2.8 MB，共 6,696 个文件），包含 `dxf_parts/`、`nc1_plates/` 与 `all_plates.dxf`，可用于真实工程压力测试。

---

### 核心功能

- **BIM 与 CAD 钢板导入**
  - **Tekla Structures 实时直连** *（仅 Windows）*：直接读取当前打开的 Tekla 19.0 / 2023 模型（全部或仅选中零件），不随包分发任何 Trimble 专有 DLL。
  - **Tekla JSON**：支持轮廓钢板（`kind == "plate"`，倒角类型 `0..4`）与钢板梁（`PL<t>*<w>`），自动去重并按 `(材质, 厚度)` 分组。
  - **DSTV NC1**：支持批量导入 `.nc1` 文件夹（含圆孔、长圆孔与圆弧轮廓）。
  - **DXF**：支持批量零件 DXF + `parts_list.txt` 清单，以及多零件**总图 DXF** 自动文字匹配与交互式人工校核。
- **二维真形自动套料引擎**
  - 基于凸分解与 Minkowski 和的精确 NFP/IFP 计算与缓存。
  - 支持任意异形轮廓与内孔、多角度旋转、**孔内套料**、异形件成对拼合。
  - 充分利用多核 CPU，并支持 **GPU 硬件加速**（Windows: Direct3D 11，macOS: Metal）。
- **CAM / CNC 切割工艺与后处理**
  - 内置**激光 / 等离子 / 火焰**切割工艺预设。
  - 支持引入/引出线、共边切割（CLC）、桥接切割、废料连割、热变形分散排序、微连接留筋（Tabs）。
  - 支持刀路动态回放预览，以及 **R12 DXF** 与 **ISO G 代码（`.nc` / `.gcode`）** 导出。
- **SQLite 库存、余料与车间报表**
  - 完整管理原料板、异形余料、套料任务与库存流水记录。
  - 自动优先排布可用余料；确认下料时自动扣减原料并提取保存直线剪断/异形可用余料。
  - 支持导出带矢量 SVG 排版图的可打印 **HTML / PDF 报告**，以及 **Excel CSV** 下料清单与库存盘点表。
- **流畅的交互界面**
  - 原生 C++20（Dear ImGui），流畅平移/缩放画布，支持手动拖拽移动与按 `R` 旋转（带实时碰撞检测）。
  - 内置多套主题（Dark CAD、Light、Slate、Blueprint、Sakura Pink、跟随系统）、DPI 缩放与 **中文 / English** 实时切换。

---

### 作者与联系

- **作者：** 梁意（浙江杭州）/ LiangYi (Hangzhou)
- **邮箱 / 商务合作：** `16848615@qq.com`
- **问题反馈与建议：** [GitHub Issues](https://github.com/LiangYi0921/nesting2d-releases/issues)

### 免责声明

操作员在实际数控下料切割前，**必须**人工核验生成的 G 代码、割缝补偿、引入/引出线及零件安全间距。
