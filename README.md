<p align="center">
  <img src="resources/readme/logo.png" alt="Octopus Desk" width="380" />
</p>

<p align="center">
  <b>Workforce monitoring for Windows and macOS, and the web console to manage it.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.5-0b7bff?style=flat-square" alt="Version 1.0.5" />
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS-0a3a9e?style=flat-square" alt="Windows and macOS" />
  <img src="https://img.shields.io/badge/agent-Electron%20%2B%20FastAPI-0b7bff?style=flat-square" alt="Electron and FastAPI" />
  <img src="https://img.shields.io/badge/database-SQLite-061f5c?style=flat-square" alt="SQLite" />
  <img src="https://img.shields.io/badge/license-proprietary-5b6b8c?style=flat-square" alt="Proprietary" />
</p>

<p align="center">
  <a href="#-the-platform">Platform</a> ·
  <a href="#-octopus-desk-agent">Agent</a> ·
  <a href="#-octopus-desk-web-console">Web console</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-quick-start-for-codes-and-executables">Install</a>
</p>

<p align="center">
  <img src="resources/readme/agent-features.jpg" alt="Octopus Desk: Ultimate Monitoring" width="100%" />
</p>

---

## 🌊 The platform

Octopus Desk is two products that work together.

| | 🖥️ **Agent** (this repository) | 🌐 **Web Console** |
|---|---|---|
| **What it is** | A desktop app that runs quietly on each employee PC | A dark-themed admin dashboard for the whole organisation |
| **Runs on** | Windows 10/11 and macOS 12+ | Any modern browser |
| **Who uses it** | The local administrator of that PC | Office admins and super admins |
| **Shows** | That PC's activity: apps, screenshots, recordings, logs | Every workstation, user, office and live status in one place |
| **Built with** | Electron, TypeScript, Python, FastAPI, SQLite | Maintained outside this repository |

---

## 🖥️ Octopus Desk Agent

<p align="center">
  <img src="resources/readme/agent-features.jpg" alt="Octopus Desk Agent features" width="100%" />
</p>

A light blue dashboard that gives you the full picture of one workstation.

<table>
  <tr>
    <td width="50%"><b>📊 Live activity</b><br/>Active hours, apps tracked, screenshots and clipboard events, with an app-usage donut and an hourly timeline.</td>
    <td width="50%"><b>🪟 App and browser tracking</b><br/>Foreground window, title and duration. Browser URLs from 12+ browsers, with no extension needed.</td>
  </tr>
  <tr>
    <td><b>📸 Automatic screenshots</b><br/>Periodic, multi-monitor WebP captures with sync status on every thumbnail.</td>
    <td><b>🎥 Screen recording</b><br/>MP4 recording through FFmpeg, with GPU encoders (NVIDIA, Intel, AMD) picked automatically.</td>
  </tr>
  <tr>
    <td><b>⌨️ Keystrokes and clipboard</b><br/>Per-application text capture and copy events, with type and preview.</td>
    <td><b>🔄 Server sync</b><br/>Ingests data and takes remote control commands. Reports device status: active, paused, sleep, shutdown.</td>
  </tr>
  <tr>
    <td><b>📍 Identity</b><br/>Device name, user name and office location, confirmed once per device. A hardware UUID survives reinstalls.</td>
    <td><b>🛡️ Tamper resistance</b><br/>Quitting needs the admin password. Runs from the tray and starts at login.</td>
  </tr>
</table>

### 📷 Screenshots

<p align="center">
  <img src="resources/readme/agent-splash.png" alt="Splash screen" height="300" />
  &nbsp;&nbsp;
  <img src="resources/readme/agent-login.png" alt="Login page" height="300" />
</p>
<p align="center"><sub>Splash and sign-in</sub></p>

<p align="center">
  <img src="resources/readme/agent-dashboard.png" alt="Dashboard overview" width="100%" />
</p>
<p align="center"><sub>Dashboard overview: identity cards, stats, app usage and activity timeline</sub></p>

<details>
<summary><b>More: Monitor Data and Screenshots tabs</b></summary>
<br/>
<p align="center">
  <img src="resources/readme/agent-monitor.png" alt="Monitor data tab" width="100%" />
</p>
<p align="center"><sub>Monitor Data: app activity, browser, clipboard and keystrokes</sub></p>
<p align="center">
  <img src="resources/readme/agent-screenshots.png" alt="Screenshots tab" width="100%" />
</p>
<p align="center"><sub>Screenshot logs with capture toggle and per-image sync state</sub></p>
</details>

---

## 🌐 Octopus Desk Web Console

<p align="center">
  <img src="resources/readme/web-features.jpg" alt="Octopus Desk Web Console features" width="100%" />
</p>

One dark, fast dashboard to see every workstation and control who can see what.

| | |
|---|---|
| **Centralised management** | Total users, workstations, who is online now, who is recording, admins, and screenshot and video storage at a glance. |
| **Workstation list** | Search by user, PC or MAC. Filter by location and status (live, idle, offline, shutdown). Daily usage per machine. Monitoring and screenshot toggles. |
| **Live activity telemetry** | Most active workstations of the day, with active time and activity events. Pick any date. |
| **Access and roles** | Office admins and super admins, with one or more assigned offices each, an active toggle and creation dates. |
| **Integrations** | FollowHR integration, plus Jobs and Billing sections. |

<p align="center">
  <img src="resources/readme/web-dashboard.jpg" alt="Web console dashboard" width="100%" />
</p>

<details>
<summary><b>More: Workstations and User Management</b></summary>
<br/>
<p align="center">
  <img src="resources/readme/web-workstations.jpg" alt="Web console workstations" width="100%" />
</p>
<p align="center">
  <img src="resources/readme/web-users.jpg" alt="Web console user management" width="100%" />
</p>
</details>

> The web console is a separate product from the desktop Agent.

---

## 🧭 How it works

```mermaid
flowchart LR
  subgraph PC["Employee PC (Windows or macOS)"]
    UI["Electron UI<br/>Octopus Desk"] -- "IPC + HTTP<br/>127.0.0.1" --> BE["Python FastAPI<br/>backend"]
    BE --> MON["Monitors<br/>apps · browser · screenshots<br/>recording · keystrokes · clipboard"]
    MON --> DB[("SQLite<br/>WAL")]
    DB --> SYNC["Sync service"]
  end
  SYNC -- "HTTPS endpoints" --> SRV["Server / ERP"]
  SRV --> WEB["Web Console"]
```

- **Master / child model.** Electron starts the Python backend, waits for it to publish its port, then talks to it over loopback HTTP with a JWT.
- **Local first.** Everything is written to SQLite on the PC. Sync retries, so nothing is lost while the server is unreachable.

---

## 🚀 Quick start for codes and executables.

| | Windows | macOS |
|---|---|---|
| **OS** | Windows 10/11 | macOS 12+ (Apple Silicon or Intel) |

<details open>
<summary><b>Windows</b></summary>

Download the installer (`.exe`) and run it as administrator.
</details>

<details open>
<summary><b>macOS</b></summary>

Download the `.dmg`, install it, and grant the requested permissions.

On first launch macOS asks for four permissions. Grant them all.

| Permission | Enables |
|---|---|
| Screen Recording | Screenshots and recording |
| Accessibility | Window titles |
| Input Monitoring | Keystroke logging |
| Automation | Browser URL capture |
</details>



## 🔐 Security at a glance

- Passwords are hashed with **bcrypt**. Sessions are short-lived **JWTs and pyarmor**.
- Login and password reset are rate limited (5 tries in 5 minutes). Local API CORS is closed.
- Electron runs with **context isolation** and no Node integration.
- Quitting the app requires the admin password, and Cmd+Q is intercepted on macOS.
- One backend per machine, enforced by a Windows mutex or a POSIX lock.

---

## 🆕 What's new in 1.0.5

- New **Octopus Desk** brand: logo, app icon, wordmark, light blue UI.
- Compact responsive header, with the date picker loading a day as soon as you pick it.
- Blue loading animation and a "Loading Complete" splash.
- Removed the in-app credential change and server config screens.

---

<p align="center">
  <sub>Octopus Desk v1.0.5 · Windows and macOS · Linux is under development<br/>Developed by <b>Ashraful Anik</b></sub>
</p>
