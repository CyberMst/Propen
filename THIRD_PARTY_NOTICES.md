# Third-Party Notices

This document lists the third-party open-source software, drivers, data assets, and fonts used by **Propen** (`https://github.com/CyberMst/Propen`).

Propen itself is proprietary software. Open-source components remain licensed under their respective licenses listed below.

---

## OpenVPN 3 (MPL-2.0)

- **Component:** OpenVPN 3 C++ client library
- **Upstream:** https://github.com/OpenVPN/openvpn3
- **Dual License:** `MPL-2.0 OR AGPL-3.0-only WITH openvpn3-openssl-exception`
- **Elected License:** **Mozilla Public License Version 2.0 (MPL-2.0)** — full text included at [`licensing/MPL-2.0.txt`](licensing/MPL-2.0.txt).
- **Modified Headers (5 files):**
  1. `openvpn/client/cliopt.hpp`
  2. `openvpn/dco/ovpndcocli.hpp`
  3. `openvpn/dco/ovpndcowincli.hpp`
  4. `openvpn/tun/linux/client/sitnl.hpp`
  5. `openvpn/tun/win/client/tunsetup.hpp`
- **Source Code Availability for Modifications:**
  - Unified diff patch: [`licensing/openvpn3-modifications.patch`](licensing/openvpn3-modifications.patch)
  - Note: OpenVPN 3 is linked with OpenSSL 3.x (Apache-2.0). Per upstream OpenVPN 3 `LICENSE.md`, the legacy OpenSSL linking exception is only needed for OpenSSL versions older than 3.0.

---

## C/C++ Support Libraries

### Asio
- **Copyright:** Copyright (c) 2003–2026 Christopher M. Kohlhoff
- **License:** **Boost Software License 1.0 (BSL-1.0)** — https://www.boost.org/LICENSE_1_0.txt

### {fmt}
- **Copyright:** Copyright (c) 2012–present, Victor Zverovich
- **License:** **MIT License** — https://github.com/fmtlib/fmt

### TAP-Windows Header (`tap-windows.h`)
- **Copyright:** Copyright (C) 2002–2014 OpenVPN Technologies, Inc.
- **License:** Dual-licensed GPL-2.0 or **MIT License** (Propen uses the MIT license option for this header file).

---

## Native Cryptography

### OpenSSL 3.4.1
- **Upstream:** https://github.com/openssl/openssl
- **License:** **Apache License 2.0 (Apache-2.0)** — https://www.apache.org/licenses/LICENSE-2.0
- **Usage:** Statically linked in Windows and Android builds; dynamically linked to the system OpenSSL library on Linux.

---

## Windows Tunnel Drivers (Distributed with Windows Installer)

### Wintun 0.14.1
- **Upstream:** https://www.wintun.net/
- **File:** `wintun.dll` (official signed AMD64 binary)
- **License:** Distributed unmodified as an official binary package from WireGuard LLC. Upstream project licenses the kernel driver under **GPL-2.0** and the user-space library/interface under **MIT** / Wintun prebuilt binary redistribution terms (see https://www.wintun.net/).

### ovpn-dco-win 2.8.15
- **Upstream:** https://github.com/OpenVPN/ovpn-dco-win
- **File:** `sampleinstaller-amd64.msi` (separate official MSI installer, optionally run during Windows setup)
- **License:** **GNU General Public License v2.0 (GPL-2.0)** — shipped as a separate, unmodified driver installer package, not statically linked into Propen binaries.

---

## Data Assets

### GeoLite2-ASN.mmdb
- **Upstream:** https://www.maxmind.com
- **License:** MaxMind **GeoLite2 End User License Agreement** / **CC BY-SA 4.0** attribution terms (https://www.maxmind.com/en/geolite2/eula).
- **Attribution:** This product includes GeoLite2 data created by MaxMind, available from https://www.maxmind.com.

---

## Fonts

- **Plus Jakarta Sans** — **SIL Open Font License 1.1 (OFL-1.1)**
- **JetBrains Mono** — **SIL Open Font License 1.1 (OFL-1.1)**
- **Space Grotesk** — **SIL Open Font License 1.1 (OFL-1.1)**

---

## Go Modules

| Module | Version | License |
| --- | --- | --- |
| `gvisor.dev/gvisor` | `v0.0.0-20261215152238-bb49861972e0` | Apache-2.0 |
| `modernc.org/sqlite` | `v1.64.0` | BSD-3-Clause |
| `github.com/oschwald/maxminddb-golang` | `v1.13.1` | ISC |
| `golang.org/x/net` | `v0.65.0` | BSD-3-Clause |
| `golang.org/x/sys` | `v0.51.0` | BSD-3-Clause |

Each release includes `go-modules-manifest.json` alongside `SHA256SUMS.txt` listing all direct and transitive Go modules used in that build.

---

## Flutter / Dart Dependencies

| Package | Version | License |
| --- | --- | --- |
| `flutter` (SDK) | `3.50.1` | BSD-3-Clause |
| `material_ui` | `1.11.1` | BSD-3-Clause |
| `cupertino_icons` | `1.0.9` | MIT |
| `nativeapi` | `0.6.2` | MIT |
| `window_manager` | `0.7.1` | MIT |

Complete runtime license texts for all Dart/Flutter packages are also available inside the app under **Menu → About → Open Source Licenses**.
