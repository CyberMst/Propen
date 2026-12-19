<div align="center">

<img src="assets/propen_logo.png" alt="Propen Logo" width="112" height="112" />

# Propen

**An unofficial, closed-source OpenVPN client for ProtonVPN — built to test real connections and pick the fastest working server on your network.**

[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux%20%7C%20Android-1f6feb?style=flat-square)](#download)
[![Access](https://img.shields.io/badge/Access-Invite--Only-6e7681?style=flat-square)](#quick-setup)
[![Status](https://img.shields.io/badge/Status-Beta%20%28v1.0.0--beta%29-d97706?style=flat-square)](#download)

<br />

<img src="assets/icons/windows.svg" alt="Windows" width="20" height="20" /> &nbsp;&nbsp;
<img src="assets/icons/linux.svg" alt="Linux" width="20" height="20" /> &nbsp;&nbsp;
<img src="assets/icons/android.svg" alt="Android" width="20" height="20" />

<br />

[Download](#download) · [Features](#features) · [Quick Setup](#quick-setup) · [FAQ](#faq)

</div>

---

Propen is **not affiliated with Proton AG**. Unlike the official app, it runs real connection tests across an expanded server list to find routes that actually work well on your network — and still lets you pick servers manually whenever you prefer.

Access is currently **invite-only**. On first launch, copy your Device ID and send it to `@CyberMst` to receive an activation key.

## Download

> **Beta release:** Download installers for invited testers from [Propen v1.0.0-beta](https://github.com/CyberMst/Propen/releases/tag/v1.0.0-beta). Verify integrity with `SHA256SUMS.txt` below.

| Platform | Package | Compatibility |
| :--- | :--- | :--- |
| <img src="assets/icons/windows.svg" alt="" width="16" height="16" align="absmiddle" /> &nbsp;**Windows** (`EXE`) | [`propen-1.0.0-beta-windows-setup.exe`](https://github.com/CyberMst/Propen/releases/download/v1.0.0-beta/propen-1.0.0-beta-windows-setup.exe) | 64-bit (`x86_64`) · Windows 10 / 11 |
| <img src="assets/icons/redhat.svg" alt="" width="16" height="16" align="absmiddle" /> &nbsp;**Linux** (`RPM`) | [`propen-1.0.0-beta.x86_64.rpm`](https://github.com/CyberMst/Propen/releases/download/v1.0.0-beta/propen-1.0.0-beta.x86_64.rpm) | 64-bit (`x86_64`) · Fedora, RHEL, openSUSE & similar distros |
| <img src="assets/icons/debian.svg" alt="" width="16" height="16" align="absmiddle" /> &nbsp;**Linux** (`DEB`) | [`propen_1.0.0.beta-1_amd64.deb`](https://github.com/CyberMst/Propen/releases/download/v1.0.0-beta/propen_1.0.0.beta-1_amd64.deb) | 64-bit (`amd64`) · Debian, Ubuntu, Mint, Pop!_OS & similar distros |
| <img src="assets/icons/archlinux.svg" alt="" width="16" height="16" align="absmiddle" /> &nbsp;**Linux** (`PKG`) | [`propen-1.0.0beta-x86_64.pkg.tar.zst`](https://github.com/CyberMst/Propen/releases/download/v1.0.0-beta/propen-1.0.0beta-x86_64.pkg.tar.zst) | 64-bit (`x86_64`) · Arch, Manjaro, EndeavourOS, CachyOS & similar distros |
| <img src="assets/icons/android.svg" alt="" width="16" height="16" align="absmiddle" /> &nbsp;**Android** (`APK`) | [`propen-1.0.0-beta-android-arm64.apk`](https://github.com/CyberMst/Propen/releases/download/v1.0.0-beta/propen-1.0.0-beta-android-arm64.apk) | 64-bit (`arm64-v8a`) · Android 7.0 or newer |

---

## Features

- **Automatic Server Testing:** Quickly filters reachable servers, then runs real OpenVPN trial connections to rank them by actual response speed — plus manual server selection anytime.
- **Per-Network Memory:** Remembers the best-performing servers separately for each network (such as home Wi-Fi vs. mobile data), stored locally on your device.
- **Background Route Check:** Optionally checks for faster routes while you stay connected and lets you switch when one is found.
- **Modern Tunnel Offloading (`DCO`):** Uses kernel Data Channel Offload on supported Linux kernels and Windows 10/11 for faster throughput and lower CPU usage, falling back automatically when unavailable.
- **Kill Switch & Lockdown Mode:** Standard **Kill Switch** blocks internet traffic if the VPN drops unexpectedly. **Lockdown mode** blocks traffic whenever the VPN is not connected (managed via Android's Always-on VPN settings on mobile).
- **Split Tunneling:** Supports **Bypass** and **Allow-Only** modes with domain rules, IP/address rules, and per-app routing on Android.
- **Flexible DNS & Optional IPv6:** Choose tunnel default DNS, custom DNS servers, or DNS-over-HTTPS (Cloudflare, Quad9, AdGuard, or custom). **IPv6** is off by default to prevent leaks and can be enabled for servers that support it.
- **Built-In Server List & Updates:** Ships with an expanded server list out of the box and supports in-app updates under **Menu → General**.

---

## Quick Setup

### 1. Install for Your Platform

<details>
<summary><img src="assets/icons/windows.svg" alt="" width="16" height="16" align="absmiddle" /> &nbsp;<b>Windows (<code>EXE</code> — 64-bit)</b></summary>

Download and run `propen-1.0.0-beta-windows-setup.exe`. The installer works completely offline (no extra downloads needed during setup) and will ask for Administrator permission to set up the background service and tunnel driver.

- If Windows displays **"Windows protected your PC"** (SmartScreen), click **More info → Run anyway** (the installer is not yet signed with a paid Windows certificate).
- If prompted for the optional faster-tunnel driver (`ovpn-dco-win`), keeping it enabled gives better performance on supported systems; Propen automatically falls back if your system cannot use it.

</details>

<details>
<summary><img src="assets/icons/redhat.svg" alt="" width="16" height="16" align="absmiddle" /> &nbsp;<b>Linux (<code>RPM</code>)</b></summary>

```bash
sudo dnf install ./propen-1.0.0-beta.x86_64.rpm
```

</details>

<details>
<summary><img src="assets/icons/debian.svg" alt="" width="16" height="16" align="absmiddle" /> &nbsp;<b>Linux (<code>DEB</code>)</b></summary>

```bash
sudo apt install ./propen_1.0.0.beta-1_amd64.deb
```

</details>

<details>
<summary><img src="assets/icons/archlinux.svg" alt="" width="16" height="16" align="absmiddle" /> &nbsp;<b>Linux (<code>PKG</code>)</b></summary>

```bash
sudo pacman -U ./propen-1.0.0beta-x86_64.pkg.tar.zst
```

</details>

<details>
<summary><img src="assets/icons/android.svg" alt="" width="16" height="16" align="absmiddle" /> &nbsp;<b>Android (<code>APK</code> — arm64-v8a)</b></summary>

Download `propen-1.0.0-beta-android-arm64.apk` and allow installation from your browser or file manager if Android asks.

</details>

### 2. Launch & Activate

1. Open **Propen** and click **Get Started**. *(On Linux, your desktop will ask for your administrator password once so Propen can manage VPN connections without prompting again.)*
2. Copy the **Device ID** shown in the app and send it to `@CyberMst` to receive your activation key.
3. Paste your activation key into Propen to unlock the app.

### 3. Add Your Proton OpenVPN Credentials & Connect

Propen uses your **OpenVPN username and password**, which are **separate from your main Proton login password**. If you do not have a Proton account yet, create one first.

1. Sign in at [account.proton.me](https://account.proton.me).
2. Open the **VPN** dashboard at [account.proton.me/vpn](https://account.proton.me/vpn).
3. Go to **OpenVPN** ([account.proton.me/vpn/OpenVpn](https://account.proton.me/vpn/OpenVpn)).
4. Copy the **OpenVPN username and password** into Propen (also editable later under **Menu → Account**).
5. **Hold to run your first benchmark** — on a new network, Propen automatically tests candidate servers to find the fastest working route and remembers the results for future connections.

---

## FAQ

**Why does Windows show "Windows protected your PC" (SmartScreen)?**  
Propen is not yet signed with a paid Windows code-signing certificate. Click **More info → Run anyway** to proceed.

**Linux authorization prompt fails or does not appear?**  
Make sure your desktop has a PolicyKit (`polkit`) authentication agent running (standard on GNOME, KDE, and XFCE; minimal window managers may need one installed). On systems without POSIX ACL support on `/run`, authorization cannot be saved.

**Why is the VPN slow or unstable on a server?**  
Connection speed and stability depend entirely on your ISP, local network filtering, and ProtonVPN's server infrastructure. Propen is a client that tests and selects the best available endpoint — it does not operate VPN servers itself.

**How do I uninstall cleanly?**  
- **Windows:** Settings → Apps → Installed apps → **Propen** → Uninstall  
- **Linux:** `sudo dnf remove propen` / `sudo apt remove propen` / `sudo pacman -R propen`  
- **Android:** Uninstall Propen like any other app

---

<details>
<summary><b>Optional: Verify Downloads (Advanced)</b></summary>

Download `SHA256SUMS.txt` from the same release into the same folder as your installer, then run:

- **Linux:**
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
  ```
  Look for `: OK` next to your filename.
- **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\propen-1.0.0-beta-windows-setup.exe -Algorithm SHA256
  ```
  Confirm the printed hash matches the line in `SHA256SUMS.txt`.

If a checksum does not match, delete the file and download it again. *(Desktop verification commands only.)*

</details>

---

## Attribution & Open-Source Notices (`MPL-2.0`)

Propen is proprietary software developed by **Mostafa Saberi** (`CyberMst`) and is **not affiliated with Proton AG**. It connects to ProtonVPN's server network using publicly available OpenVPN endpoint configurations and your own Proton OpenVPN credentials.

Third-party open-source components remain under their respective licenses. OpenVPN 3 is embedded under the **Mozilla Public License Version 2.0 (MPL-2.0)**.

- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) — third-party libraries, drivers, data assets, and fonts
- [licensing/MPL-2.0.txt](licensing/MPL-2.0.txt) — Mozilla Public License Version 2.0 text
- [licensing/openvpn3-modifications.patch](licensing/openvpn3-modifications.patch) — source modifications made to OpenVPN 3 headers
