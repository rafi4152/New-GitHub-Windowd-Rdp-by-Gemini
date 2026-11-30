# 🚀 Gaming-Mode Windows RDP + Telegram Command Center

Ultra-fast, 6-hour (355-minute auto-safe shutdown) Windows Server RDP environment powered by GitHub Actions, tuned for **Ultimate Gaming Performance**, **Low-Bandwidth (2G/3G) Crisp Streaming**, and controlled via a **Single-Screen Telegram Bot**.

---

## 🔐 Default Access Credentials

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| **Username** | `root` | Full Administrator privileges |
| **Password** | `Aziz@2006` | Used for Windows App, RustDesk & File Manager |
| **noVNC Desktop** | **Passwordless (1-Click)** | Direct browser access via `?autoconnect=true` |
| **Session Limit** | `355 Minutes` | Auto-backup at `295m`, Loud Voice Alarm at `325m` |

---

## 🌐 Access Methods & Working Status

### 1. Native Windows App (Fastest — Recommended for Heavy Work & Video)
* **Primary Tunnel:** `bore.pub:<PORT>` (No VPN required, unlimited 6h TCP)
* **Secondary Tunnel:** `100.x.y.z` (Tailscale Direct IP — enable Split Tunneling for Windows App on mobile)
* **Backup Tunnel:** `*.a.pinggy.link:<PORT>`
* **Login:** `root` / `Aziz@2006`

### 2. Browser 1-Click Desktop (noVNC)
* Open the **Bore.pub** (`http://bore.pub:<PORT>/vnc.html?autoconnect=true&resize=scale`) or **Cloudflare** (`https://*.trycloudflare.com/vnc.html?autoconnect=true&resize=scale`) link from Telegram.
* Connects directly without asking for a VNC password.

### 3. Root File Manager & Live Temp Notepad
* **Web Portal & Temp Notepad:** `http://bore.pub:<PORT>` or Cloudflare URL (Syncs notes instantly between Mobile and `C:\rdp\temp_notepad.txt`).
* **Root File Manager:** `/files?path=C%3A%5C` (Login with `root` / `Aziz@2006`).
  * *Supported:* Fast multi-file upload, direct download, folder `.zip` export, and delete across `C:\` and `D:\`.
  * *Limitation:* Lightweight HTTP manager (no in-browser video player—use Windows App RDP for media playback).

---

## ⚙️ Setup Instructions (GitHub Secrets)

Go to **Repository Settings ➔ Secrets and variables ➔ Actions** and add:
1. `TG_BOT_TOKEN` — Your Telegram Bot API Token from `@BotFather`.
2. `TG_CHAT_ID` — Your Telegram User/Chat ID (optional; auto-detected if you send `/start` to the bot).

> **Security Note:** Always keep this repository **Private**. Never log into primary personal Gmail, Binance, or main cloud accounts inside temporary RDP sessions.

---

## 📦 Automated Backup & Safety Features
* **Gaming & Network Boost:** Ultimate Performance power plan, CPU/Network throttling disabled, Windows Defender & heavy indexing services stopped.
* **3-Way Live Backup Monitor:** Tracks `7z` (`-mx=0 -mhe=on`) archiving and GoFile.io upload speed (`MB/s`) simultaneously on PC Desktop GUI, Browser Web Panel, and Telegram Bot with instant Cancel & Cloud Delete controls.
* **Final 30-Min Voice Alarm:** Full-volume text-to-speech alert and popup warning at 325 minutes before graceful shutdown at 355 minutes.
