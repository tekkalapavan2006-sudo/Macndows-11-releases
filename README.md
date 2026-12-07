<div align="center">
  <img src="branding-assets/Macndows11-Logo.svg" alt="Macndows 11 Logo" width="88" height="88" />
  <h1>Macndows 11</h1>
  <p><strong>A native, macOS-inspired desktop experience for Windows 11 &amp; 10 — built by CoderVerse.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows 10/11" />
    <img src="https://img.shields.io/badge/Desktop-C%23%20%2F%20.NET%20%2B%20Win32%20DWM-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="C# / .NET" />
    <img src="https://img.shields.io/badge/Portal-Node.js%20%2B%20Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js + Express" />
    <img src="https://img.shields.io/badge/Release-v1.0.0-0EA5E9?style=for-the-badge&logo=github&logoColor=white" alt="v1.0.0" />
  </p>

  <p>
    <a href="https://macndows-11.onrender.com"><strong>Live Download Portal</strong></a> &nbsp;·&nbsp;
    <a href="https://github.com/tekkalapavan2006-sudo/Macndows-11-releases/releases/latest"><strong>Download Installer (v1.0.0)</strong></a>
  </p>
</div>

<p align="center">
  <img src="branding-assets/readme-hero.jpg" alt="Macndows 11 Desktop Showcase" width="100%" />
</p>

---

## Overview

**Macndows 11** brings a cohesive, lightweight, macOS-inspired desktop layer to Windows without modifying or replacing any native Windows system files. Engineered with native Win32/DWM composition and paired with a full-stack web distribution portal, it delivers smooth glassmorphism, live window previews, desktop widgets, and zero-admin installation out of the box.

---

## Key Features

| Capability | Highlights |
| :--- | :--- |
| **Liquid & Acrylic Glass Dock** | Real-time Windows 11 DWM Acrylic/Blur backdrop with **Glass ON/OFF**, **Style** (`Frosted`, `Dark`, `Light`, `Clear`), **Blur intensity**, and **Opacity** controls with live preview. |
| **Smart Overflow & Scaling** | Dynamically scales dock icons and spacing to stay centered across any display resolution or multi-monitor setup, even with 20+ running apps. |
| **Top Menu Bar & Control Center** | Global translucent menu bar with live CPU/RAM/Battery telemetry, quick system toggles, media controls, and calendar/weather popovers. |
| **Dynamic Island** | Compact live activity pill for media playback, timers, screen captures, and quick desktop utilities. |
| **Desktop Widgets & Launchpad** | Built-in Analog Clock, Calendar, Weather, Activity Monitor widgets, and a full-screen Launchpad app launcher. |
| **Solar & Aerial Wallpapers** | Time-of-day wallpapers synced to local sunrise/sunset alongside downloadable Aerial video backdrops. |
| **Hover Previews & Folder Stacks** | Live window thumbnail previews on hover plus **Downloads / Documents** folder stacks with Fan, Grid, and List views. |

---

## End-to-End Architecture

```mermaid
flowchart LR
    U["User Browser"] --> P["Render Web Portal<br/>(Node.js + Express)"]
    P -->|"POST /api/register"| T["Install Tracker Store<br/>(Status: registered)"]
    P -->|"GET /download"| R["Public GitHub Releases<br/>(Macndows.11.Setup.exe)"]
    R --> I["Inno Setup 6 Installer<br/>(User-space, Zero Admin)"]
    I -->|"Launches App + Ping"| P2["GET /installed<br/>(Status: installed)"]
    P2 --> A["Live Admin Dashboard<br/>(/admin + CSV Export)"]
```

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Desktop Shell** | C#, .NET Framework, Win32 & DWM APIs | Native glass rendering, window hooking, dock & widget host |
| **Installer** | Inno Setup 6 | Zero-UAC per-user install (`%LOCALAPPDATA%\Programs\Macndows 11`) + post-install verification |
| **Web Portal & API** | Node.js, Express | Public landing page, download registration, install attribution & CSV export |
| **Cloud & CDN** | Render + GitHub Releases | Public web hosting and reliable binary distribution |

---

## Quick Start

1. Open the **[Macndows 11 Download Portal](https://macndows-11.onrender.com)** (or download directly from **[GitHub Releases](https://github.com/tekkalapavan2006-sudo/Macndows-11-releases/releases/latest)**).
2. Run **`Macndows 11 Setup.exe`** — installs cleanly in user space without administrator privileges.
3. Launch **Macndows 11** from the installer finish screen, Start Menu, or Desktop shortcut.

---

## Controls & Shortcuts

| Action | Shortcut / Gesture |
| :--- | :--- |
| **Open / Focus / Minimize App** | `Left-Click` any dock icon |
| **Launch New App Window** | `Shift + Click` any dock icon |
| **Pin / Unpin & Customize Icon** | `Right-Click` icon → **Customize → Icon** (`Default`, `Mac Icon`, `Original`, or custom image) |
| **Rearrange Dock Items** | `Drag & Drop` along the dock (or drag to **Recycle Bin** to unpin) |
| **Keyboard Navigation** | `Ctrl + Alt + Shift + D`, then `Left` / `Right` / `Home` / `End` + `Enter` |
| **Dock Glass & Auto-Hide** | Open **Settings → Dock** for blur, opacity, auto-hide, and Windows taskbar toggle |
| **Folder Stacks & Previews** | Click **Downloads / Documents** stacks (`Right-Click → View As` for Fan / Grid / List) |

---

## Engineering Highlights & Challenges Solved

- **Zero-Flicker Windows 11 DWM Glass Composition:** Integrated Win32 Desktop Window Manager (DWM) Acrylic/Blur APIs with live opacity and blur-intensity controls so glass effects remain responsive across light, dark, and clear presets.
- **Responsive Multi-Monitor Overflow Scaling:** Built dynamic icon and spacing recalculation so the dock stays centered and crisp across 1080p, 1440p, and 4K displays—even with 20+ active windows.
- **Non-Invasive User-Space Architecture:** Runs completely alongside Windows Explorer without patching system DLLs or requiring administrator privileges, and uninstalls cleanly via **Windows Settings → Apps**.
- **End-to-End Distribution & Attribution:** Connected a Render-hosted Node.js/Express portal to public GitHub Releases with cookie-backed install verification and an authenticated CSV-exportable admin dashboard.

---

## System Requirements

| Requirement | Specification |
| :--- | :--- |
| **Operating System** | Windows 10 (1903+) or Windows 11 (64-bit) |
| **Runtime** | .NET Framework 4.x (pre-installed on Windows 10/11) |
| **Memory Footprint** | ~30 MB RAM idle |
| **Permissions** | Standard user account (no administrator/UAC prompt required) |
| **Uninstall** | Standard uninstall via **Windows Settings → Installed Apps → Macndows 11** |

---

## Roadmap

- [x] **v1.0.0** — Liquid & Acrylic Glass Dock, Top Menu Bar, Control Center, Dynamic Island, Desktop Widgets, Launchpad, Solar/Aerial Wallpapers, and Public Download Portal
- [ ] **v1.1.0** — Auto-updater check via GitHub Releases API & custom theme pack import/export
- [ ] **v1.2.0** — Plugin SDK for community desktop widgets and dock applets

---

## Author & Connect

<div align="center">
  <p><strong>Built by Pavan Tekkala (CoderVerse)</strong></p>
  <p>
    <a href="https://macndows-11.onrender.com"><img src="https://img.shields.io/badge/Live%20Portal-macndows--11.onrender.com-2563EB?style=for-the-badge&logo=render&logoColor=white" alt="Live Portal" /></a>
    <a href="https://github.com/tekkalapavan2006-sudo"><img src="https://img.shields.io/badge/GitHub-tekkalapavan2006--sudo-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
    <a href="mailto:pavantekkala29@gmail.com"><img src="https://img.shields.io/badge/Email-pavantekkala29%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  </p>
  <sub>If you found this project impressive, consider giving it a ⭐ on GitHub! · Not affiliated with Apple Inc. or Microsoft Corporation.</sub>
</div>
