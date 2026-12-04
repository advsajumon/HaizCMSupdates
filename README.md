# Haiz Computer Monitoring System — Public Signed Updates

Official public distribution feed for **Haiz Computer Monitoring System**.

## Current Release

- **Server Version:** `1.1.64`
- **Client Version Series:** `1.1.32` (`1.1.32-legacy` for Windows 7 / 8.1)
- **Channel:** `Official Enterprise Stable`
- **Release Date:** `2026-12-04 16:44`
- **Installer Package:** [`Haiz.Installer.exe`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/Haiz.Installer.exe) (`45,836,440` bytes)
- **SHA-256:** `db6b88421065afc4b56db2fe7eba6edce9b9805632eb94b5c5ca0f7e585c3679`
- **Signed Manifest:** [`version.json`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/version.json) (Ed25519 `HAIZREL1` signed)

## How Updates Work

1. **Server Checks Public Repo:** `Haiz.Server.exe` fetches [`version.json`](https://raw.githubusercontent.com/advsajumon/HaizCMSupdates/main/version.json) directly from this public repository without requiring a GitHub token.
2. **Cryptographic Verification:** Before applying any update, `UpdateService` verifies the Ed25519 `HAIZREL1` signature and the installer `SHA-256` hash (`db6b88421065afc4b56db2fe7eba6edce9b9805632eb94b5c5ca0f7e585c3679`).
3. **Server-Only Restart + Automatic LAN Client OTA:** Applying the update refreshes Server, Client, Security, and Legacy binaries in the installation folder and restarts **only** `Haiz.Server.exe` on Server-only machines (preserving Client/Security processes only if they were already actively running locally). Once the updated Server starts, connected LAN workstations—including Windows 7 / 8.1 (`-legacy`) endpoints—automatically receive Client OTA updates.

## Release Notes (v1.1.64)

- **PDF Dropper False-Positive Fix:** Fixed `HaizAV.Dropper.PDF.EmbeddedExecutable` false detections on clean PDF documents (`JERISH_ANI_J_R_130749.pdf`) by stripping binary/image `stream...endstream` blocks before PDF structural token inspection, while keeping real auto-triggered `/Filespec` / FlateDecode PE dropper detection intact.
- **Apple Frosted White Glass Toast (`Haiz Security`):** Replaced the legacy dark Windows BalloonTip and warning triangle with a crisp translucent white frosted-glass notification card (`376x114`) featuring a small frosted glass icon box displaying only the **Haiz Eye** brand symbol.
- **Strict Manual-Add Server Policy:** Removed automatic cross-server LAN workstation admission so clients belonging to other Haiz Servers NEVER auto-add into your Online Workstation Wall (`_allNodes`). Only PCs explicitly added by the Admin connect to Live Wall.
- **New Client Ready Notification Bell Alerts:** Unlisted or newly installed Haiz Clients detected on the LAN (`HAIZ_CLIENT_READY`, UDP discovery, or unlisted TCP probe) now appear under a dedicated **New Client Ready** tab in the Notification Bell drawer with one-click **`+ Add to Live Wall`** and persistent **`Dismiss` / `Clear All`** controls.
