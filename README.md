# Haiz Computer Monitoring System — Public Signed Updates

Official public distribution feed for **Haiz Computer Monitoring System**.

## Current Release

- **Server Version:** `1.1.58`
- **Client Version Series:** `1.1.26`
- **Channel:** `Official Enterprise Stable`
- **Release Date:** `2026-12-04 11:43`
- **Installer Package:** [`Haiz.Installer.exe`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/Haiz.Installer.exe) (`45,614,232` bytes)
- **SHA-256:** `b54c08893e4262125bdd541e367ab33fdffa3b9c3b441025563c7e982c4b5c59`
- **Signed Manifest:** [`version.json`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/version.json) (Ed25519 `HAIZREL1` signed)

## How Updates Work

1. **Server Checks Public Repo:** `Haiz.Server.exe` fetches [`version.json`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/version.json) directly from this public repository without requiring a GitHub token.
2. **Cryptographic Verification:** Before applying any update, `UpdateService` verifies the Ed25519 `HAIZREL1` signature and the installer `SHA-256` hash (`b54c08893e4262125bdd541e367ab33fdffa3b9c3b441025563c7e982c4b5c59`).
3. **Server-Only Restart + Automatic LAN Client OTA:** Applying the update refreshes Server, Client, Security, and Legacy binaries in the installation folder and restarts **only** `Haiz.Server.exe` on Server-only machines (preserving Client/Security processes only if they were already actively running locally). Once the updated Server starts, connected LAN workstations automatically receive Client OTA updates.

## Release Notes (v1.1.58)

- Configure `UpdateService`, `VersionInfo`, `UpdateCenterForm`, and release metadata to pull signed updates from public `advsajumon/HaizCMSupdates`.
- Fix silent updater (`--silent-update`) so Server updates restart `Haiz.Server.exe` only on Server-only machines while keeping Client and Legacy payloads staged for automatic LAN OTA synchronization.
