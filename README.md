# PeekMark

**Windows 11 x64 Photo & Video Culling Tool / Windows 11 x64 照片与视频粗筛工具**

[English](#english) | [简体中文](#简体中文)

---

## English

A lightweight, fast local photo and video culling tool built for quick browsing, tagging, filtering, and batch media organization.

### Quick Start

1. **Extract the entire archive into the same directory**, then double-click `PeekMark.exe`.
2. Click **"Open Folder"** in the top-left corner, or press `Ctrl + O` to load a media folder.

> **Note**: The `Playback` folder contains the bundled playback engine and **must stay in the same directory as `PeekMark.exe`**.

### Core Features

#### 1. Browsing & Tagging

* **Preview & Navigation**: Double-click a thumbnail or select one and press `Space` to enter photo or video preview. Use `←` / `→` to switch items, press `Esc` or click `×` in the top-right corner to return to thumbnails, and press `F11` to toggle fullscreen.
* **Video Playback**: Videos display a cover frame first. Press `Space` to play or pause, and drag the bottom progress bar to scrub.
* **Quick Tagging**:
  * In thumbnail view, click or drag-select items, then click the **star rating** or **color label** buttons at the bottom.
  * Keyboard shortcuts work in both thumbnail and preview views: `1` / `2` / `3` for star ratings; `R` for red, `T` for green, and `Y` for blue labels.
* **Tagging Behavior**:
  * **Highlight & Clear**: When all selected items share the same rating or color label, the corresponding button highlights. Click it again or press the same shortcut to clear.
  * **Batch Unify**: When selected items have mixed tags, clicking a button applies that tag uniformly across the selection.
  * **Independent Persistence**: Star ratings and color labels are **saved independently**. The app remembers your last opened folder and item; all ratings, labels, and sort preferences are stored in local user settings.

#### 2. Sorting, Filtering & Batch Operations

* **Smart Sorting**: Sorted by **capture time (oldest to newest)** by default and automatically updated once metadata is read. Switch to **file creation time, modified time, or filename** from the top-right menu or right-click menu in thumbnail view.
* **Timestamp Fallback**: Falls back to the file modified time when capture time is missing. Right-click and select **"Properties"** to inspect the timestamp source.
* **Filtering & Multi-Select**: Combine **star ratings and color labels** to filter items. Supports marquee drag-select, `Ctrl + Click`, `Shift + Click`, and `Ctrl + A` to select all currently filtered results.
* **File Operations**:
  * Use `Ctrl + C` / `Ctrl + X` to copy or cut selected files, then paste directly into Windows File Explorer.
  * Press `Delete` (with confirmation) to request Windows to **move files to the Recycle Bin** (supported on local fixed drives with Recycle Bin enabled).
* **Auto-Refresh**: Automatically refreshes when folder contents change, or press `F5` in thumbnail view to refresh manually.

### Keyboard Shortcuts

| Shortcut | Action | Scope |
| :--- | :--- | :--- |
| `Ctrl + O` | Open folder | Global |
| `F11` | Toggle fullscreen | Global |
| `Space` | Enter preview / Play or pause video | Thumbnail / Video Preview |
| `←` / `→` | Previous / Next item | Preview |
| `Esc` | Exit preview and return to thumbnails | Preview |
| `1` / `2` / `3` | Set or clear star rating | Thumbnail / Preview |
| `R` / `T` / `Y` | Set or clear Red / Green / Blue color label | Thumbnail / Preview |
| `Ctrl + A` | Select all currently filtered items | Thumbnail |
| `Ctrl + C` / `Ctrl + X` | Copy / Cut selected files (paste in File Explorer) | Thumbnail |
| `Delete` | Move to Recycle Bin (after confirmation) | Thumbnail |
| `F5` | Manually refresh current folder | Thumbnail |

### Supported Formats & Technical Details

* **Verified Formats**: `JPEG`, `H.264 MP4`, `H.264 MOV`, **iPhone Live Photos**, and **4K HEVC MOV**.
* **Native Playback Engine**: The `Playback` folder includes the **libVLC** native engine, rendering directly inside the window with **hardware decoding** when supported. Original video playback uses a **500 ms file buffer** and prioritizes preserving every frame.
* **Thumbnail Optimization**: Prioritizes loading thumbnails within the **visible viewport** and caches generated thumbnails locally.
* **System Codecs & Fallback**: Formats such as `HEIC` and `ARW` use Windows native image decoding (corresponding system codec extensions may be required). Even if a specific format cannot be decoded, you can still rate, color-label, and organize files via **filenames or system thumbnails**.

### Source Code & Build

Source code is included in the `Source` folder alongside the `Build.ps1` build script.

---

## 简体中文

轻量高效的本地照片与视频粗筛工具，专为快速浏览、打标、筛选与批量整理素材设计。

### 快速开始

1. 将压缩包**完整解压到同一目录**，双击运行 `PeekMark.exe`。
2. 点击左上角的 **「打开文件夹」**，或按 `Ctrl + O` 导入素材目录。

> **注意**：`Playback` 文件夹为内置播放引擎依赖，**必须与 `PeekMark.exe` 保持在同一目录下**。

### 核心功能

#### 1. 浏览与打标

* **预览与切换**：双击缩略图或选中后按 `Space`（空格）进入大图/视频预览；使用 `←` / `→` 切换素材，按 `Esc` 或点击右上角 `×` 返回缩略图，`F11` 切换全屏。
* **视频播放**：预览视频时先显示封面，按 `Space` 播放或暂停，底部进度条支持自由拖动。
* **快捷打标**：
  * 缩略图页单击或框选素材后，点击底部**星级**或**色标**按钮即可打标。
  * 缩略图与大图预览模式均支持键盘打标：`1` / `2` / `3` 打星，`R` 标红、`T` 标绿、`Y` 标蓝。
* **标记逻辑**：
  * **高亮与清除**：所选素材已有同一星级或色标时，对应按钮会高亮；再次点击或按同一快捷键即可清除。
  * **批量统一**：多选素材存在不同标记时，点击按钮可统一覆盖为同一标记。
  * **独立持久化**：星级与色标**各自独立保存**；软件会自动记住上次打开的文件夹和素材，所有评分、色标与排序设置均保存在本机用户设置中。

#### 2. 排序、筛选与批量处理

* **智能排序**：默认按**拍摄时间从早到晚**排列，读取到拍摄时间后会自动更新顺序；也可在缩略图页右上角或右键菜单切换为**文件创建时间、修改时间或文件名**。
* **时间回退机制**：素材缺少拍摄时间时，自动回退使用文件修改时间；右键点击 **「属性」** 可查看具体时间依据。
* **筛选与多选**：支持**评分与色标组合筛选**；支持鼠标拖动框选、`Ctrl + 单击`、`Shift + 单击` 多选，以及 `Ctrl + A` 全选当前筛选结果。
* **文件操作**：
  * 使用 `Ctrl + C` / `Ctrl + X` 复制或剪切后，可直接到 Windows 资源管理器粘贴。
  * 按 `Delete` 经确认后会请求 Windows **移入回收站**（适用于系统支持回收站的本地固定驱动器）。
* **目录同步**：文件夹内容发生变动时自动刷新，也可在缩略图页按 `F5` 手动刷新。

### 快捷键速查

| 快捷键 | 功能说明 | 适用范围 |
| :--- | :--- | :--- |
| `Ctrl + O` | 打开文件夹 | 全局 |
| `F11` | 切换全屏 | 全局 |
| `Space` | 进入预览 / 视频播放与暂停 | 缩略图 / 视频预览 |
| `←` / `→` | 切换上一张 / 下一张素材 | 预览 |
| `Esc` | 退出预览，返回缩略图 | 预览 |
| `1` / `2` / `3` | 设置或清除星级评分 | 缩略图 / 预览 |
| `R` / `T` / `Y` | 设置或清除 红 / 绿 / 蓝 色标 | 缩略图 / 预览 |
| `Ctrl + A` | 全选当前筛选结果 | 缩略图 |
| `Ctrl + C` / `Ctrl + X` | 复制 / 剪切选中文件（可粘贴至资源管理器） | 缩略图 |
| `Delete` | 确认后移入回收站 | 缩略图 |
| `F5` | 手动刷新当前文件夹 | 缩略图 |

### 格式支持与技术特性

* **已验证格式**：`JPEG`、`H.264 MP4`、`H.264 MOV`，以及 **iPhone 实况照片（Live Photo）** 和 **4K HEVC MOV**。
* **原生播放引擎**：`Playback` 目录内置 **libVLC** 原生播放引擎，窗口内直接渲染，设备支持时自动启用**硬件解码**；播放原片时采用 **500 毫秒文件缓冲**，并优先保留每一帧画面。
* **缩略图优化**：按屏幕可见区域**优先加载**，并将生成的缩略图缓存至本机。
* **系统解码与兜底**：`HEIC`、`ARW` 等格式调用 Windows 系统图片解码能力（可能需要安装对应的系统编解码器扩展）；即使个别格式无法解码，仍可通过**文件名或系统缩略图**正常进行评分、色标与整理。

### 源码与构建

项目源码位于 `Source` 文件夹，目录内附带 `Build.ps1` 构建脚本，可按需自行编译。
