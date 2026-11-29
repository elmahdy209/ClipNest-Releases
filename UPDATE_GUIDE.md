# Free Cross-Platform Auto-Updates Guide (ClipNest)

ClipNest uses a free, privacy-respecting auto-update client backed directly by GitHub Releases (`clipnest-update.json` v2) for both **Windows Desktop** and **Android APK** releases — with zero third-party SaaS update servers.

## Security Design (Fail-Closed)

1. Every release manifest requires HTTPS GitHub release URLs, 64-char SHA-256 digests + byte sizes, `sync_protocol_version`, and a detached **Ed25519 signature** (`signature_ed25519_b64`).
2. Verification is strictly **fail-closed**: missing public key, invalid signature, HTTP URLs, version downgrades, or SHA-256 mismatches reject updates cleanly.
3. **Windows**: Unprivileged per-user installs (`%LOCALAPPDATA%\Programs\ClipNest`) apply verified ZIP updates cleanly with rollback protection; `C:\Program Files\ClipNest` installs invoke verified UAC `ClipNest-Setup.exe`.
4. **Android**: Android checks `platforms.android_apk` cleanly; release APKs must maintain consistent keystore signing identity (`com.elmahdy.clipnest`), distinct from `.preview` debug CI builds.

## Generating Keys & Signing Multi-Platform Releases

```powershell
cd <CLIPNEST_REPO>\Windows\Code
.\.venv\Scripts\python.exe scripts\sign_release_manifest.py --generate-keypair
```

Store `PRIVATE_KEY_B64` in CI Secret `CLIPNEST_UPDATE_ED25519_PRIVATE_KEY` and verify locally or on CI via:

```powershell
.\.venv\Scripts\python.exe scripts\sign_release_manifest.py --manifest <path-to-clipnest-update.json> --private-key-env CLIPNEST_UPDATE_ED25519_PRIVATE_KEY --owner <OWNER> --repo <REPOSITORY> --verify
```
