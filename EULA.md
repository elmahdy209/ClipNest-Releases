# ClipNest End User License Agreement (EULA) — Draft v2026.1

**Created by Elmahdy Abdallah**  
**Copyright © 2026 Elmahdy Abdallah. All Rights Reserved.**

> **Notice:** This document is a draft commercial EULA containing `[OWNER REVIEW REQUIRED]` legal placeholders intended for review by the owner and qualified legal counsel prior to paid commercial distribution.

## 1. Proprietary Ownership

ClipNest ("Software") is proprietary software licensed, not sold. All copyright, trade secret, trademark, UI/UX design, and source-code ownership remain the exclusive property of **Elmahdy Abdallah** ("Licensor").

## 2. Scope of License

Subject to your acceptance of this Agreement and compliance with any active commercial or evaluation entitlement, Licensor grants you a limited, revocable, non-exclusive, non-transferable license to install and operate the compiled Windows x64 binaries of ClipNest on personal or business workstations owned or controlled by you.

## 3. Restrictions

You may not:

1. Redistribute, sell, lease, rent, sublicense, host as a service bureau, or transfer ClipNest installers or source code to third parties without explicit written authorization.
2. Circumvent, tamper with, or Forge license signatures, Ed25519 release signatures, or security controls.
3. Reverse-engineer, decompile, or disassemble proprietary portions of the Software except strictly to the extent permitted by mandatory applicable law or solely as necessary to debug modifications to dynamically linked LGPL-3.0 libraries.

## 4. Data Storage, Vault Encryption & LAN Privacy

- ClipNest operates local-first on Windows 10/11 (x64). User databases (`Data/`) and exports (`Exported Data/`) reside exclusively at user-selected local or removable paths.
- Accounts Vault credentials are encrypted locally using a random 256-bit AES-GCM key protected by Windows DPAPI CurrentUser (`crypt32.dll`). Backed-up `.clipnest-vault` recovery archives use Scrypt + AES-256-GCM authenticated by your chosen passphrase.
- Local Messenger is disabled by default and operates strictly over your local network via mutual TLS 1.3 paired certificates when explicitly enabled.

## 5. Third-Party Open-Source Components

ClipNest dynamically links **PySide6 / Qt for Python** under **LGPL-3.0-only** and incorporates open-source libraries under permissive licenses (MIT, BSD-3-Clause, Apache-2.0, SIL OFL 1.1). See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for complete attributions, license terms, and Qt LGPL-3.0 upstream source links.

## 6. Updates & Support

Optional auto-update checks query only the official GitHub Releases metadata feed (`clipnest-update.json`) and verify Ed25519 manifest signatures and SHA-256 digests prior to installation. Updates, maintenance, and commercial support tiers are provided `[OWNER REVIEW REQUIRED — DEFINE SUPPORT SLA & PRICING TIERS]`.

## 7. Disclaimer of Warranty & Limitation of Liability

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE" WITHOUT WARRANTIES OF ANY KIND, EXPRESS OR IMPLIED. IN NO EVENT SHALL LICENSOR BE LIABLE FOR INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, OR DATA-LOSS DAMAGES ARISING FROM USE OR INABILITY TO USE THE SOFTWARE. BACK UP IMPORTANT DATA REGULARLY.

## 8. Governing Law & Venue

Governing jurisdiction, venue, and dispute resolution clauses: **`[OWNER REVIEW REQUIRED — INSERT COUNTRY/STATE JURISDICTION]`**.
