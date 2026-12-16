# Haiz Computer Monitoring System — Public Signed Updates

Official public distribution feed for **Haiz Computer Monitoring System**.

## Current Release

- **Server Version:** `2.1` (Series 2)
- **Client Version Series:** `20.1` (`20.1-legacy` for Windows XP / 7 / 8 / 8.1)
- **Channel:** `Official Enterprise Stable`
- **Installer Package:** [`Haiz.Installer.exe`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/Haiz.Installer.exe) (`48,131,224` bytes)
- **SHA-256:** `095500507dcfbb080adb7d88185ba6406497d95abae405cb0737f3753f55eccc`
- **Signed Manifest:** [`version.json`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/version.json) (Ed25519 `HAIZREL1` signed)

## Versioning Separation

- **Server (`2.1`, `2.2`, ..., `2.100` → `3.0`):** Admin Console, Master TCP Server, Security Server
- **Client (`20.1`, `20.2`, ..., `20.100` → `21.0` | Legacy: `20.1-legacy`):** Managed Endpoint Agents (Windows, Linux, macOS)

This ensures Server (`v2.1`) and Client (`v20.1`) badges, status bars, IP Scanner columns, and OTA feeds remain instantly distinguishable without overlap.