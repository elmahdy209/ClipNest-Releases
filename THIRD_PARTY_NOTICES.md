# Third-Party Software & Font Notices (ClipNest v3.4.0)

ClipNest is commercial proprietary software by **Elmahdy Abdallah** that bundles or links the open-source libraries and typefaces listed below. All bundled runtime dependencies were audited against the isolated build environment using `pip-licenses` and `pip-audit`.

---

## 1. Runtime Packaged Dependencies (Distributed in Application Binaries)

| Package | Version | License | Upstream Project / Source |
| --- | --- | --- | --- |
| **PySide6** | 6.12.0 | `LGPL-3.0-only` (or GPL/Commercial) | <https://pyside.org> / <https://code.qt.io/cgit/pyside/pyside-setup.git/> |
| **PySide6_Essentials** | 6.12.0 | `LGPL-3.0-only` (or GPL/Commercial) | <https://pyside.org> / <https://download.qt.io/official_releases/qt/> |
| **PySide6_Addons** | 6.12.0 | `LGPL-3.0-only` (or GPL/Commercial) | <https://pyside.org> |
| **shiboken6** | 6.12.0 | `LGPL-3.0-only` (or GPL/Commercial) | <https://pyside.org> |
| **QtAwesome** | 1.4.2 | MIT License | <https://github.com/spyder-ide/qtawesome> |
| **QtPy** | 2.4.3 | MIT License | <https://github.com/spyder-ide/qtpy> |
| **cryptography** | 50.0.2 | Apache-2.0 OR BSD-3-Clause | <https://github.com/pyca/cryptography> |
| **cffi** | 2.1.1 | MIT-0 | <https://cffi.readthedocs.io/> |
| **pycparser** | 3.12 | BSD-3-Clause | <https://github.com/eliben/pycparser> |

### PySide6 / Qt LGPL-3.0 Compliance Notice

- ClipNest uses **PySide6** and **Qt 6.12** dynamically linked as separate shared libraries (`.dll` / `.pyd` modules located inside the `_internal\PySide6\` and `_internal\shiboken6\` runtime directories).
- ClipNest excludes unused `QtWebEngine*`, `QtPdf*`, `Qt3D*`, `QtQml*`, and `QtMultimedia*` binaries from packaged distributions.
- Pursuant to **GNU Lesser General Public License version 3 (LGPL-3.0)**:
  1. Complete corresponding Qt and PySide6 upstream source code is publicly available at <https://download.qt.io/official_releases/qt/> and <https://code.qt.io/cgit/pyside/pyside-setup.git/>.
  2. Users retain the right under LGPL-3.0 to modify the bundled PySide6 / Qt dynamic libraries and replace those `.dll`/`.pyd` files inside their installation folder for their own use (reverse-engineering restrictions in ClipNest's EULA explicitly carve out activities required to debug user modifications to LGPL-3.0 libraries).

---

## 2. Bundled Fonts (`assets/fonts/`)

| Font Family | License | Usage |
| --- | --- | --- |
| **Inter** | SIL Open Font License 1.1 (`SIL OFL 1.1`) | Primary Latin UI typography |
| **Noto Sans Arabic** | SIL Open Font License 1.1 (`SIL OFL 1.1`) | Arabic & RTL mixed BiDi typography |
| **JetBrains Mono** | SIL Open Font License 1.1 (`SIL OFL 1.1`) | Code, URLs, paths, pairing codes & monospace metrics |

---

## 3. Build, Packaging & Audit Tooling (Development / CI Only — Not Packaged in Runtime App)

The following tools are used strictly at build/test/audit time and are excluded from end-user executables:

- **PyInstaller** (`6.22.3`, GPLv2 with PyInstaller bootloader exception permitting proprietary builds) — <https://pyinstaller.org>
- **pefile** (`2024.8.26`, MIT) — <https://github.com/erocarrera/pefile>
- **Pillow** (`13.0.0`, MIT-CMU) — build-time icon & installer BMP artwork generation
- **pytest** (`9.2.0`, MIT), **pip-audit** (`2.10.1`, Apache-2.0), **pip-licenses** (`5.5.5`, MIT)
- **Inno Setup 6** (Modified BSD-style Inno Setup License) — Windows installer packaging (<https://jrsoftware.org/isinfo.php>)
