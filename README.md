# Haiz Computer Monitoring System — Public Signed Updates

Official public distribution feed for **Haiz Computer Monitoring System**.

## Current Release

- **Server Version:** `1.1.59`
- **Client Version Series:** `1.1.27` (`1.1.27-legacy` for Windows 7 / 8.1)
- **Channel:** `Official Enterprise Stable`
- **Release Date:** `2026-12-04 12:42`
- **Installer Package:** [`Haiz.Installer.exe`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/Haiz.Installer.exe) (`45,684,376` bytes)
- **SHA-256:** `66142cb407d00c5b1991aa860a6d0ac215303881889f908a75127f4a5447983a`
- **Signed Manifest:** [`version.json`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/version.json) (Ed25519 `HAIZREL1` signed)

## How Updates Work

1. **Server Checks Public Repo:** `Haiz.Server.exe` fetches [`version.json`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/version.json) directly from this public repository without requiring a GitHub token.
2. **Cryptographic Verification:** Before applying any update, `UpdateService` verifies the Ed25519 `HAIZREL1` signature and the installer `SHA-256` hash (`66142cb407d00c5b1991aa860a6d0ac215303881889f908a75127f4a5447983a`).
3. **Server-Only Restart + Automatic LAN Client OTA:** Applying the update refreshes Server, Client, Security, and Legacy binaries in the installation folder and restarts **only** `Haiz.Server.exe` on Server-only machines (preserving Client/Security processes only if they were already actively running locally). Once the updated Server starts, connected LAN workstations—including Windows 7 / 8.1 (`-legacy`) endpoints—automatically receive Client OTA updates.

## Release Notes (v1.1.59)

- Deliver signed `Haiz.LegacySetup.exe` OTA updates to Windows 7 and Windows 8.1 (`-legacy`) clients via IP Scanner and Auto-Sync without manual setup.
- Suppress false-positive `Ransomware.Behavior.MassFileEncryptSpike` alerts on build cache files such as `Haiz.Shared.AssemblyInfoInputs.cache` (`\obj\`, `\bin\`, `.cache`), including automatic startup purge.
- Add right-click context menus in **Windows User Accounts** (`Edit User Account`, `Change Group`, `Change User Rights`, `Change Password`, `Reset Password`, `Enable/Disable`, `Delete User`).
- Show On-Board vs External connection hardware devices in **Device Control** with per-device Right-Click **Enable / Disable**, plus verified Windows System Restore Point creation (`WMI` + `Checkpoint-Computer` + sequence verification).
