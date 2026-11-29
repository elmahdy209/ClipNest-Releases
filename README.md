# ClipNest (Windows & Android) — Official Releases & Legal Documentation

**Created by Elmahdy Abdallah** · `Copyright © 2026 Elmahdy Abdallah. All Rights Reserved.`  
**Platforms:** Windows 10/11 (x64) & Android 8.0+ (API 26+) · **Architecture:** 100% Offline-First + Direct Wi-Fi/LAN Sync

> This public repository distributes official **ClipNest** compiled installers (`ClipNest-Setup.exe`), portable ZIPs, signed Android APK/AAB releases, signed multi-platform update manifests (`clipnest-update.json`), checksums, and legal/privacy documentation. ClipNest's proprietary source code is maintained privately.

## What Is ClipNest?

ClipNest unifies daily clipboard capture, notes, snippets, browser tabs, workspace shortcuts, personal files, screenshots, and an encrypted Accounts Vault on both Windows and Android — synchronizing directly between paired personal devices over Wi-Fi/LAN (`Devices & Sync → Sync Now`) with zero cloud servers or subscriptions.

- **Windows Desktop:** PySide6 6.12 Starry Night UI, 16+2 isolated SQLite WAL databases (`Data/` & `Exported Data/`), Windows DPAPI + AES-256-GCM Accounts Vault, Sticker Wall, Universal Chrome Profiles, Direct LAN Sync + Local Messenger.
- **Native Android:** Kotlin + Jetpack Compose Material 3 Starry Night UI, Android Room + DataStore + Android Keystore `AES-256-GCM`, Android Share-Sheet intake (`Save to ClipNest`), Storage Access Framework (SAF) exports, and QR/PIN direct LAN `Sync Now`.

## Installation & Free Verified Updates

1. Download **`ClipNest-Setup.exe`**, **`ClipNest-vX.Y.Z-Portable-Win64.zip`**, or the signed **Android APK** from [Releases](../../releases).
2. Verify the downloaded SHA-256 hash against `SHA256SUMS.txt`.
3. Built-in update checks read only the Ed25519-signed `clipnest-update.json` manifest cleanly with zero tracking.

## Documentation & Legal Notices

- Proprietary License: [`LICENSE`](LICENSE)
- End User License Agreement: [`EULA.md`](EULA.md)
- Privacy Policy: [`PRIVACY.md`](PRIVACY.md)
- Security Architecture & Reporting: [`SECURITY.md`](SECURITY.md)
- Third-Party Notices: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)
- Changelog: [`CHANGELOG.md`](CHANGELOG.md)
- Auto-Update Specification: [`UPDATE_GUIDE.md`](UPDATE_GUIDE.md)
