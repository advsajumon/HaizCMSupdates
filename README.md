# Haiz Computer Monitoring System — Public Signed Updates

Official public distribution feed for **Haiz Computer Monitoring System**.

## Current Release

- **Server Version:** `2.1` (Series 2)
- **Client Version Series:** `2.1` (`2.1-legacy` for Windows XP / 7 / 8 / 8.1)
- **Channel:** `Official Enterprise Stable`
- **Installer Package:** [`Haiz.Installer.exe`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/Haiz.Installer.exe) (`48,128,152` bytes)
- **SHA-256:** `695d83aadd3ea2475e8379871478936e189913b78b75250667b7c1b0a084aa7e`
- **Signed Manifest:** [`version.json`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/version.json) (Ed25519 `HAIZREL1` signed)

## How Updates Work

1. **Server Checks Public Repo:** `Haiz.Server.exe` fetches [`version.json`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/version.json) directly from this public repository without requiring a GitHub token.
2. **Cryptographic Verification:** Before applying any update, `UpdateService` verifies the Ed25519 `HAIZREL1` signature and the installer `SHA-256` hash (`695d83aadd3ea2475e8379871478936e189913b78b75250667b7c1b0a084aa7e`).
3. **Server-Only Restart + Automatic LAN Client OTA:** Applying the update refreshes Server, Client, Security, and Legacy binaries in the installation folder and restarts `Haiz.Server.exe` cleanly while connected LAN workstations — including Windows XP / 7 / 8 / 8.1 (`-legacy`) endpoints — automatically receive Client OTA updates.

## Release Notes (v2.1 — Series 2)

- Series-2 sequential versioning (`v2.1..v2.100 -> v3.0`) and date-free Software Update catalog
- ECDH P-256 + HKDF-SHA256 + AES-256-GCM encrypted TCP wire protocol (`HZE2`) with pre-2.1 compatibility
- 64x64 Dirty-Rect JPEG tile delta screen streaming (`HZD2`) and jitter-free Camera/Media recording timers
- Legacy Windows XP/7/8/8.1 `.NET 4.0` agent refactored to native Win32/WMI (zero PowerShell spawns)
- Active Directory / Intune GPO silent headless installer CLI (`/quiet --role --server --port --group --dry-run`)
- Cross-platform Linux/macOS parity plus Windows built-in `winsqlite3` WAL fleet database
- Enterprise RBAC + SQLite Audit Log, Scheduled/Threshold Automation, Multi-PC Bulk Patch Deploy & Batch Terminal
- Browser Web Admin Console, Executive PDF 1.4 Reports, Hardware Asset Change Diff, Alerts & Topology Map