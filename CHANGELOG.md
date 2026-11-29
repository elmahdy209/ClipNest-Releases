# Changelog

## 3.3.0 — 2026-11-28

- **Commercial Release Architecture & Security (`cryptography 50.0.2`)**: Added `clipnest.security` (`WindowsDpapiBackend`, `VaultKeyManager`, `.clipnest-vault` Scrypt + AES-256-GCM recovery, `Ed25519` manifest/license signatures, `ECDSA P-256` X.509 & TLS 1.3 cert pinning, and commercial EULA / `THIRD_PARTY_NOTICES.md` LGPLv3 compliance).
- **16-Database Durability & Integrity Health Monitoring**: Upgraded critical SQLite repositories to `synchronous=FULL`, added UTC ISO timestamps alongside local timestamps, enriched `schema_migrations` (`migration_id`, `from_version`, `migration_checksum`, `applied_at_utc`, `app_version`, `status`), added `DatabaseHealthService` verifying integrity & foreign keys across all 16 canonical DBs, and added automatic snapshot retention (`Data/Backups/AutoSnapshots/`) plus Backup Format v2 covering Vault & Messenger state.
- **Accounts Vault (`accounts.db`)**: Added encrypted credential workspace with masked fields, auto-hide reveal timeout, safe clipboard auto-clear bypassing clipboard history, and refusing silent key replacement when `vault.key` is missing.
- **Sticker Wall (`stickers.db`)**: Added 8-palette corkboard workspace with one-click color switching, ordering controls, pinning, and layout persistence.
- **Local Messenger (`messages.db`)**: Added opt-in LAN-only P2P chat and file sharing (zero threads/sockets until enabled) over TLS 1.3 with visual 6-digit pairing confirmation and SHA-256 verified attachment storage under `Data/Messenger/Attachments/`.
- **Universal Chrome Profiles (`Browser Tabs`)**: Replaced legacy hardcoded profile assumptions with dynamic `discover_chrome_profiles` across Chrome/Beta/Canary, user-selected profile target, Chrome 136+ guidance, and clear Live CDP vs Read-Only SNSS badges.
- **Product-Wide Responsive UI & Navigation**: Ordered main sidebar bottom links strictly **`Text Snippets -> Browser Tabs -> Settings`** with compact **`About`** footer link below Settings; upgraded to `12px` Starry Night scrollbars, responsive wrapping `FlowLayout` toolbars down to `800×600`, unfocused combo/spin wheel guards, screen-clamped dialogs, and searchable 10-section `SettingsPage`.
- **Elevated Per-User Installer & Free GitHub Auto-Updater**: Elevated `ClipNest-Setup.exe` (`PrivilegesRequired=admin` + PE `requireAdministrator`) resolves interactive desktop user shell paths across Over-the-Shoulder UAC, defaults install to `<UserLocalAppData>\Programs\ClipNest`, enforces strict `(SYSTEM, Administrators, UserSID)` NTFS ACLs via `install_security.py`, defaults shortcuts to Standard `ClipNest.exe` (`asInvoker`), and introduces signed `clipnest-update.json` GitHub Releases updates (`updater/`) with atomic rollback-safe binary swaps.

## 3.2.0 — 2026-11-28

- **Custom Data & Export Locations in Installer (`ClipNest_Setup.iss`)**: Added Page B ("Personal Data & Export Locations") for independent `Data/` and `Exported Data/` directories, standard-user write protection guards, existing data migration (`--migrate-storage`), and explicit uninstall confirmation.
- **In-App Data Location Manager & Migration Engine (`data_migration.py`)**: Transactional WAL-checkpointed storage relocation across `Default`, `Adjacent`, `Custom`, and `Portable` modes with rollback and crash recovery.

## 3.1.0 — 2026-11-27

- **Workspace Separation & Pure PySide6 6.12 Starry Night UI**: Isolated `Code/` from `Output/` releases, removed legacy Tkinter dependencies, and added Workspace Manager (`quick_access.db` v2) & Full Application Backup/Restore (`.clipnest-backup`).
