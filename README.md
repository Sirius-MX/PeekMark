<div align="center">

# PeekMark

**A fast photo & video culling tool for Windows 11 x64**  
**Windows 11 x64 照片与视频粗筛工具**

![Version](https://img.shields.io/badge/Version-1.5.1-blue)
![Platform](https://img.shields.io/badge/Platform-Windows%2011%20x64-0078D6)
![Engine](https://img.shields.io/badge/Playback-libVLC-orange)

[English](#english) | [简体中文](#简体中文)

</div>

---

<a id="english"></a>

## English

### Quick Start

1. Extract the full archive into the same directory.
2. Make sure the `Playback` folder stays in the **same directory** as `PeekMark.exe`.
3. Double-click `PeekMark.exe` to launch.
4. Click **Open Folder** in the top-left corner, or press <kbd>Ctrl</kbd>+<kbd>O</kbd>.

> **Note:** PeekMark remembers the last opened folder and item. Ratings, color labels, and sorting preferences are stored in local user settings.

### Browsing & Tagging

* **Adaptive Thumbnails**: Drag the **Thumbnail** slider in the top-right corner of the grid view to resize cards. Column counts adjust automatically so cards in each row evenly fill the available width. Your setting is saved automatically.
* **Hover Scrubbing for Videos**: Click a video thumbnail, then move the mouse left or right within the same card to scrub through muted frames. Move the cursor out of the card to restore the cover.
* **Full Preview**: Double-click a thumbnail or press <kbd>Space</kbd> to enter photo/video preview. Videos display the cover frame first; press <kbd>Space</kbd> to play/pause and drag the bottom progress bar to seek.
* **Rating & Color Labels**: Select items in the thumbnail grid (single click or drag-select) and click the star/color buttons at the bottom, or use shortcuts in both grid and preview views.
  * When all selected items share the same rating or color label, the corresponding button highlights—click it again or press the same shortcut to clear.
  * When a multi-selection contains mixed tags, clicking a button applies that tag uniformly. Star ratings and color labels are saved independently.

### Sorting, Filtering & Batch Actions

* **Smart Sorting**: Sorted chronologically by capture time (oldest to newest) by default, updating automatically once capture timestamps are loaded. Switch between **Date Taken**, **Date Created**, **Date Modified**, and **File Name** via the top-right menu or right-click menu.
* **Fallback Timestamp**: Items missing capture metadata fall back to file modification time. Right-click and choose **Properties** to inspect the timestamp source.
* **Combined Filtering**: Combine star ratings and color labels to filter assets.
* **Multi-Selection & File Operations**: Drag to box-select, or use <kbd>Ctrl</kbd>+Click / <kbd>Shift</kbd>+Click. Copy or cut selected files and paste them directly into File Explorer.
* **Safe Deletion**: Pressing <kbd>Delete</kbd> prompts for confirmation before requesting Windows to move files to the Recycle Bin (applies to local fixed drives that support the Recycle Bin).
* **Auto-Refresh**: Folder changes are detected automatically; you can also press <kbd>F5</kbd> in the thumbnail view to refresh manually.

### Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| <kbd>Ctrl</kbd>+<kbd>O</kbd> | Open folder |
| <kbd>1</kbd> / <kbd>2</kbd> / <kbd>3</kbd> | Set / clear star rating (grid & preview) |
| <kbd>R</kbd> / <kbd>T</kbd> / <kbd>Y</kbd> | Set / clear Red, Green, or Blue color label (grid & preview) |
| <kbd>Space</kbd> | Enter preview (grid) / Play or pause video (preview) |
| <kbd>←</kbd> / <kbd>→</kbd> | Previous / next item |
| <kbd>Esc</kbd> | Return to thumbnail view (or click `×` in the top-right) |
| <kbd>F11</kbd> | Toggle fullscreen |
| <kbd>Ctrl</kbd>+<kbd>A</kbd> | Select all items in the current filter |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>Ctrl</kbd>+<kbd>X</kbd> | Copy / cut files to paste in File Explorer |
| <kbd>Delete</kbd> | Move selected files to Recycle Bin (with confirmation) |
| <kbd>F5</kbd> | Manually refresh thumbnail grid |

### Formats & Playback Engine

* **Verified Formats**: JPEG, H.264 MP4, H.264 MOV, iPhone Live Photos, and 4K HEVC MOV.
* **Native libVLC Playback**: The `Playback` directory bundles the native libVLC engine, rendering directly in-window with hardware decoding enabled when supported.
* **Smooth Playback & Caching**: Uses a 500 ms file buffer when playing original video files while prioritizing preserving every frame. Thumbnails load lazily by visible viewport priority and are cached locally.
* **Extended Image Formats**: Formats such as HEIC and ARW rely on Windows' built-in image decoding pipeline and may require the corresponding Windows codec extensions.
* **Graceful Fallback**: Even if a specific format cannot be decoded, you can still rate, color-label, and organize the file using its filename or system thumbnail.

### Source & Build

The source code is located in the `Source` folder and includes the `Build.ps1` PowerShell build script.

---

<a id="简体中文"></a>

## 简体中文

> [返回顶部 / English](#english)

### 快速开始

1. 将压缩包完整解压到同一目录。
2. 请确保 `Playback` 文件夹与 `PeekMark.exe` 放在**同一目录**下。
3. 双击 `PeekMark.exe` 运行程序。
4. 点击左上角的「打开文件夹」，或按 <kbd>Ctrl</kbd>+<kbd>O</kbd> 选择素材目录。

> **提示：** 软件会自动记住上次打开的文件夹和素材。评分、色标和排序设置保存在本机用户设置中。

### 浏览和打标

* **自适应缩略图**：拖动缩略图页右上角的「缩略图」滑块调整尺寸。列数随尺寸自动调整，同一行的卡片均分可用宽度，软件会记住当前设置。
* **视频滑动速览**：单击视频缩略图后，在同一张卡片内左右移动鼠标，即可查看对应位置的静音画面；移出卡片恢复封面。
* **大图与视频预览**：双击缩略图或选中后按 <kbd>Space</kbd> 进入预览。视频默认先显示封面，按 <kbd>Space</kbd> 播放或暂停，底部进度条可自由拖动。
* **星级与色标**：在缩略图页单击或拖框选中素材后，点击底部星级或色标按钮即可打标；缩略图页和大图预览页均支持快捷键操作。
  * 所选素材已有同一星级或色标时，对应按钮会高亮；再次点击或按同一个快捷键即可清除。
  * 多选素材包含不同标记时，点击按钮可统一标记。星级与色标各自独立保存。

### 排序、筛选和批量处理

* **智能排序**：默认按拍摄时间从早到晚排列，读取拍摄时间后自动更新顺序。可通过缩略图页右上角或右键菜单切换为**文件创建时间**、**修改时间**或**文件名**。
* **时间回退机制**：素材缺少拍摄时间时自动使用文件修改时间；右键点击「属性」可查看具体的时间依据。
* **组合筛选**：支持评分与色标自由组合筛选。
* **多选与文件操作**：支持鼠标拖框选择，以及 <kbd>Ctrl</kbd>+单击、<kbd>Shift</kbd>+单击多选。复制或剪切后可直接粘贴到 Windows 资源管理器。
* **安全删除**：按 <kbd>Delete</kbd> 经确认后请求 Windows 将文件移入回收站（适用于系统支持回收站的本地固定驱动器）。
* **自动刷新**：文件夹内容变动后会自动刷新，也可在缩略图页按 <kbd>F5</kbd> 手动刷新。

### 快捷键一览

| 快捷键 | 功能 |
| :--- | :--- |
| <kbd>Ctrl</kbd>+<kbd>O</kbd> | 打开文件夹 |
| <kbd>1</kbd> / <kbd>2</kbd> / <kbd>3</kbd> | 打星 / 清除星级（缩略图与大图通用） |
| <kbd>R</kbd> / <kbd>T</kbd> / <kbd>Y</kbd> | 标红 / 标绿 / 标蓝或清除色标（缩略图与大图通用） |
| <kbd>Space</kbd> | 进入预览（缩略图页）/ 播放或暂停视频（预览页） |
| <kbd>←</kbd> / <kbd>→</kbd> | 切换上一张 / 下一张素材 |
| <kbd>Esc</kbd> | 返回缩略图页（或点击右上角 `×`） |
| <kbd>F11</kbd> | 切换全屏 |
| <kbd>Ctrl</kbd>+<kbd>A</kbd> | 全选当前筛选结果 |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>Ctrl</kbd>+<kbd>X</kbd> | 复制 / 剪切素材（可粘贴至资源管理器） |
| <kbd>Delete</kbd> | 确认后移入回收站 |
| <kbd>F5</kbd> | 手动刷新缩略图页 |

### 格式与播放引擎

* **已验证格式**：JPEG、H.264 MP4、H.264 MOV，以及 iPhone 实况照片和 4K HEVC MOV。
* **libVLC 原生播放**：`Playback` 内含 libVLC 原生播放引擎，直接在窗口内渲染，并在设备支持时启用硬件解码。
* **缓冲与缓存优化**：播放原片时使用 500 毫秒文件缓冲并优先保留每一帧画面；缩略图按屏幕可见范围优先加载，并将生成结果缓存到本机。
* **系统扩展支持**：HEIC、ARW 等照片格式调用 Windows 系统图片解码能力，可能需要安装对应的系统扩展。
* **容错整理**：个别格式无法解码时，仍可通过文件名或系统缩略图进行评分、色标和整理。

### 源码与构建

源码位于 `Source` 文件夹，内含 `Build.ps1` 构建脚本。
