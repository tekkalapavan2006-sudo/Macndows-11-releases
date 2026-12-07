<div align="center">
  <img src="branding-assets/Macndows11-Logo.svg" alt="Macndows 11 Logo" width="84" height="84" />
  <h1>Macndows 11</h1>
  <p><strong>A macOS-inspired desktop experience for Windows 11 &amp; 10 — built by CoderVerse.</strong></p>

  <p>
    <a href="https://macndows-11.onrender.com"><strong>Download Portal</strong></a> ·
    <a href="https://github.com/tekkalapavan2006-sudo/Macndows-11-releases/releases/latest"><strong>Latest Release (v1.0.0)</strong></a>
  </p>
</div>

---

## Overview

**Macndows 11** brings a cohesive, lightweight, macOS-style desktop layer to Windows without replacing or modifying your native Windows system files. It runs as a fast native desktop app alongside Windows 11 and Windows 10.

## Key Features

- **Liquid & Acrylic Glass Dock**
  - Live Windows 11 DWM Acrylic/Blur backdrop with customizable **Glass ON/OFF**, **Style** (`Frosted`, `Dark`, `Light`, `Clear`), **Blur intensity**, and **Opacity** — all with real-time preview in **Settings → Dock**.
- **Smart Overflow & Alignment**
  - Automatically scales icons and spacing smoothly to stay centered across any screen resolution or multi-monitor setup, even with 20+ open applications.
- **Top Menu Bar & Control Center**
  - Global menu bar with live CPU/RAM/Battery indicators, quick system toggles, media controls, and calendar/weather popovers.
- **Dynamic Island**
  - Compact live activity pill for media playback, timers, screen captures, and quick utilities.
- **Desktop Widgets & Launchpad**
  - Analog Clock, Calendar, Weather, Activity Monitor, and a full-screen Launchpad app launcher.
- **Solar & Aerial Wallpapers**
  - Time-of-day wallpapers synced to your local sunrise/sunset, plus downloadable Apple Aerial video backdrops.
- **Hover Window Previews & Folder Stacks**
  - Hover open apps on the dock for live window thumbnails, or click **Downloads / Documents** stacks to browse files in a fan or open them in Explorer.

---

## How to Install

1. Visit the **[Macndows 11 Download Portal](https://macndows-11.onrender.com)** (or grab the installer from **[GitHub Releases](https://github.com/tekkalapavan2006-sudo/Macndows-11-releases/releases/latest)**).
2. Run **`Macndows 11 Setup.exe`**.
   - Installs cleanly into `%LOCALAPPDATA%\Programs\Macndows 11` without requiring administrator rights.
3. Launch **Macndows 11** from the installer finish screen, Start Menu, or Desktop shortcut.

---

## How to Use

### Dock Basics
- **Open / Focus / Minimize:** Left-click any pinned or running app icon on the dock.
- **Open a New Window:** `Shift + Click` an app icon.
- **Rearrange Pins:** Drag and drop pinned icons along the dock (or drag onto the **Recycle Bin** to unpin).
- **Context Menu:** Right-click any icon to **Pin / Unpin**, **Customize → Icon** (`Default`, `Mac Icon`, `Original Icon`, or custom image), **Open Windows Settings**, or **Force Close**.
- **Keyboard Navigation:** Press `Ctrl + Alt + Shift + D`, then use `Left` / `Right` / `Home` / `End` and `Enter`.

### Customizing Dock Glass & Layout
1. Click the **Settings** gear icon on the dock to open **Macndows 11 Settings**.
2. Go to **Dock**:
   - **Size and magnification:** Adjust icon size and hover zoom amount.
   - **Glass & appearance:** Toggle **Dock glass effect**, choose **Frosted / Dark / Light / Clear**, and tune **Blur intensity** and **Opacity** with live preview.
   - **Visibility:** Toggle **Auto-hide Dock** or **Hide the Windows taskbar while Macndows 11 runs**.

### Folder Stacks & Window Previews
- **Downloads / Documents:** Click a folder stack on the dock to open its fan view (right-click **View As** to switch between **Fan / Grid / List** or **Open on Click / Hover**).
- **Window Previews:** Hover over any running app on the dock to preview or close its open windows (configurable in **Settings → Windows & Previews**).

---

## Building From Source

Requires **.NET Framework 4.x (`csc.exe`)** on Windows 10/11 (and **Inno Setup 6** for the installer):

```powershell
# Compile Macndows11.exe
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe @build-test\Macndows11-build.rsp

# Build Macndows 11 Setup.exe (optional)
ISCC.exe Macndows11-Setup.iss
```

---

## Project Structure

- `vendor/MacDock-source/mac-dock/` — Core C# application source (`MacDock.cs`, `LiveBlur.cs`, `Settings.cs`, `WindowPreview.cs`, `Aerial.cs`, `WpSun.cs`, etc.)
- `branding-assets/` & `installer-assets/` — Application icons, logos, and installer wizard artwork
- `Macndows11-Setup.iss` — Inno Setup 6 installer script
- `server.js` & `public/index.html` — Render web portal and install tracker

---

*Built by **CoderVerse** · Not affiliated with Apple Inc. or Microsoft Corporation.*
