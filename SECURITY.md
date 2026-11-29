# ClipNest Security Architecture & Vulnerability Disclosure

## 1. Cryptographic Controls & Storage Protection

| Component | Mechanism | Notes |
| --- | --- | --- |
| **Accounts Vault DEK** | Windows DPAPI `CurrentUser` (`CryptProtectData` / `CryptUnprotectData`) | Binds wrapping key to the active Windows user account; refuses silent key reset on missing/corrupt `vault.key`. |
| **Vault Field Encryption** | `AES-256-GCM` with distinct 96-bit random nonces + AAD | Encrypts `username`, `email`, `password`, and `notes` independently; verifies integrity tag on every read. |
| **Portable Vault Recovery** | `Scrypt` (`N=32768, r=8, p=1`) + `AES-256-GCM` | Authenticated `.clipnest-vault` archive export for recovery across clean Windows installations. |
| **Release Manifests** | `Ed25519` detached signature verification (`clipnest-update.json`) + `SHA-256` | Fail-closed: unsigned, untrusted, or mismatched assets are rejected before disk execution. |
| **Local Messenger Transport** | `TLS 1.3` only + `ECDSA P-256` self-signed device identity + cert fingerprint pinning | Explicit 6-digit visual pairing verification required before accepting messages or file attachments. |
| **Installer File & Data Isolation** | Tight NTFS ACLs (`SYSTEM`, `Administrators`, active interactive desktop user SID only) | Removes broad `Users`, `Everyone`, and `Authenticated Users` write ACEs during elevated per-user setup. |
| **Database Durability** | SQLite `WAL`, `foreign_keys=ON`, `synchronous=FULL` on critical DBs, `Connection.backup()` | 16 isolated `.db` files verified by `PRAGMA integrity_check` and `PRAGMA foreign_key_check`. |

## 2. Reporting Security Issues

If you discover a security vulnerability in ClipNest:

- **Do not** open a public issue on the public releases repository with exploit details.
- Report privately to the maintainer: **`[OWNER SECURITY CONTACT EMAIL — INSERT BEFORE PUBLIC RELEASE]`** or GitHub Private Vulnerability Reporting on the private source repository.
