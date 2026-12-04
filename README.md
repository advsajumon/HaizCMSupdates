# Haiz Computer Monitoring System — Public Signed Updates

Official public distribution feed for **Haiz Computer Monitoring System**.

## Current Release

- **Server Version:** `1.1.63`
- **Client Version Series:** `1.1.31` (`1.1.31-legacy` for Windows 7 / 8.1)
- **Channel:** `Official Enterprise Stable`
- **Release Date:** `2026-12-04 16:10`
- **Installer Package:** [`Haiz.Installer.exe`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/Haiz.Installer.exe) (`45,826,200` bytes)
- **SHA-256:** `2477c20e2d579198bc2ac6974ea86a7b5ec83a50c17a5ec1a38f1582e4befbcb`
- **Signed Manifest:** [`version.json`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/version.json) (Ed25519 `HAIZREL1` signed)

## How Updates Work

1. **Server Checks Public Repo:** `Haiz.Server.exe` fetches [`version.json`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/version.json) directly from this public repository without requiring a GitHub token.
2. **Cryptographic Verification:** Before applying any update, `UpdateService` verifies the Ed25519 `HAIZREL1` signature and the installer `SHA-256` hash (`2477c20e2d579198bc2ac6974ea86a7b5ec83a50c17a5ec1a38f1582e4befbcb`).
3. **Server-Only Restart + Automatic LAN Client OTA:** Applying the update refreshes Server, Client, Security, and Legacy binaries in the installation folder and restarts **only** `Haiz.Server.exe` on Server-only machines (preserving Client/Security processes only if they were already actively running locally). Once the updated Server starts, connected LAN workstations—including Windows 7 / 8.1 (`-legacy`) endpoints—automatically receive Client OTA updates.

## Release Notes (v1.1.63)

- Unified **Software Update Center**, **Release Notes Changelog**, **Hardware Licensing**, and **Software Registration** dialogs to the **Haiz Studio Light** theme (`#EEF5FD` ice-blue workspace, elevated white cards, and sky-blue Studio glyphs).
- Added portable SHA-256 + AES-GCM **Workstation Fleet Backup Export & Import** (`.haizfleet`) preserving Custom Names, Workstation Groups, Ports, Passwords/Verifiers & Antivirus policy flags, plus throttled 48-way batch auto-reconnect for 1,000–2,000+ PCs.
- Added **Client Offline Reason** detection (`Windows Shutting Down`, `User Logoff`, `Applying OTA Update`, `Client Agent Closed`, plus Server ICMP Ping / Port 49555 crash diagnostics) with persistent logs (`client_offline_logs.log` / `.json`), Bento card & Directory Tree tooltips, and tabbed Offline Alert notifications.
