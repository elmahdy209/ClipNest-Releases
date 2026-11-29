# ClipNest Privacy Policy

**Effective:** Release v3.3.0+ · **Controller:** Elmahdy Abdallah  
**Architecture:** Offline-First Cross-Platform Productivity Suite (Windows & Android)

## 1. Zero Telemetry & Zero Cloud Data Collection

ClipNest does **not** include analytics SDKs, advertising trackers, crash telemetry uploads, or mandatory cloud accounts. Your clipboard history, notes, snippets, file library records, screenshots, browser tabs, Accounts Vault credentials, sticky notes, and sync metadata stay strictly inside your personal Windows workstation and personal Android device.

## 2. Credentials & Platform Privacy Boundaries

- **Accounts Vault:** Uses Windows DPAPI CurrentUser + AES-256-GCM on Windows (`accounts.db` + `vault.key`) and Android Keystore Hardware/OS-backed AES-256-GCM on Android (`clipnest_vault.db`). **Vault synchronization over LAN is disabled by default** until explicitly confirmed by the user.
- **Chrome Tabs Collector (Windows) / Share Intake (Android):** Never reads browser cookies, Saved Logins, passwords, or autofill data.
- **Android Storage:** Uninstalling ClipNest Android automatically removes app-internal Room databases and Keystore keys; files explicitly saved into your chosen SAF export folder stay intact under your control.

## 3. Optional Local & Update Connections Only

1. **Free Auto-Updater (`Settings → Automatic Updates`):** Sends HTTPS GET requests only to the official GitHub Releases `clipnest-update.json` manifest with zero personal identifiers.
2. **Direct LAN Sync (`Devices & Sync → Sync Now`) & Local Messenger:** Disabled until triggered or paired; communicates strictly over private Wi-Fi/LAN TCP using mutually authenticated **TLS 1.3**, SHA-256 certificate fingerprint pinning, and Ed25519 signatures — never through cloud relays.
