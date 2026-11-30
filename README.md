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
* **Auto-Refresh**: Automatically
