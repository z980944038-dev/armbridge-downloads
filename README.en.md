# ArmBridge — Illustrated Setup & Download Guide

[简体中文](README.md) | **English**

> **[Download Latest Release (`v1.10.0-cn.49`) →](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)**

**ArmBridge** is a cross-platform iOS / iPadOS compatibility runtime and PC-free on-device IPA self-signing toolkit built on the MIT-licensed [Slashplayed](https://github.com/paulstraw/slashplayed) project (`Copyright (c) 2026 Straw Dynamics`).

![ArmBridge 4-Step Quick Setup Overview](docs/images/01-quick-flow.png)

---

## 1. Choose Your Download

Visit **[Latest Releases](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)** and download **one** package matching your setup:

| Platform / Use Case | File | Notes |
| :--- | :--- | :--- |
| **Windows 10/11 (64-bit, Recommended)** | `armbridge-compat-windows-x64-setup-1.10.0-cn.49.exe` | One-click desktop installer; automatically handles free/paid signing, pairing, and DDI. |
| **macOS 13+ (Apple Silicon & Intel)** | `armbridge-compat-macos-universal-1.10.0-cn.49.pkg` | Universal installer (`arm64` + `x86_64`), no Xcode required. |
| **iOS / iPadOS (Default Free Self-Sign IPA)** | `armbridge-compat-ios-selfsign-1.10.0-cn.49.ipa` | For SideStore / AltStore / Sideloadly / free Apple IDs (2 App IDs, uses **Clash Mi** loopback). |
| **iOS / iPadOS (Optional Paid-Cert IPA)** | `armbridge-compat-ios-paid-vpn-1.10.0-cn.49.ipa` | For paid Apple Developer / personal certs with `packet-tunnel-provider` (bundles **ArmBridge VPN**, no third-party app needed). |
| **Checksums** | `SHA256SUMS.txt` | Official SHA-256 verification hashes for all release packages. |

---

## 2. Install onto iPhone / iPad

### Option A: Desktop Companion (Recommended, No Xcode)
1. Install the `.exe` (Windows) or `.pkg` (macOS) from Releases.
2. Connect your iPhone / iPad with a **data-capable USB cable**, unlock the screen, and tap **Trust**.
3. Open **ArmBridge** on your computer and sign in with your Apple ID (free Personal Apple ID works) + 2FA code.
4. Wait ~1 minute while it signs, installs, pairs, and mounts the Developer Disk Image (DDI) automatically.

### Option B: Standalone `.ipa` (SideStore / AltStore / Sideloadly)
- Keep `PlugIns/SPJitHelper.appex` intact to enable **Built-in Wireless JIT** and **On-Device IPA Sideloading**.
- If stripped (1-App-ID signing), ArmBridge automatically switches to **External JIT** mode (`Clash Mi + StikDebug`).

---

## 3. One-Time Phone Setup

![iPhone 3-Step First-Time Setup](docs/images/02-phone-setup.png)

1. **Trust Certificate**: **Settings → General → VPN & Device Management** → tap your Apple ID → **Trust**.
2. **Enable Developer Mode**: **Settings → Privacy & Security → Developer Mode** → toggle ON and reboot.
3. **One-Tap `Clash Mi` Loopback (Free Apple IDs; skip if using Paid Built-in VPN)**:
   - Install free **`Clash Mi`** from the App Store (if unavailable in your region, switch **App Store account only** — never sign out of iCloud in Settings).
   - Open ArmBridge → tap the top **Setup** banner (or **Settings → Game Channel**) → tap **Import to Clash Mi**.
   - Keep **No Overwrite** enabled, tap **Save**, and turn ON the connection switch in Clash Mi.

---

## 4. Playing on Wi-Fi or Pure 4G/5G Cellular

- **Wi-Fi**: Ensure **Clash Mi** is connected, open ArmBridge **Library**, and tap **Run**.
- **Pure 4G/5G Cellular (No Wi-Fi)**:
  1. Ensure **Clash Mi** is connected (`VPN` icon visible).
  2. Tap **Run** in ArmBridge, then briefly toggle **Airplane Mode ON for ~5 seconds** when prompted.
  3. As soon as **"JIT Ready — Restore Network"** appears, toggle **Airplane Mode OFF**. Game traffic stays 100% direct (`10.7.0.1` loopback only).

![Pure 4G/5G Cellular Launch Guide](docs/images/03-cellular-5s.png)

- **First-Time Core Pack Pre-Download**: On installed Battle.net cards under **Sources → Battle.net**, tap **Core Pack** to pre-download essential data across 8 concurrent streams (pause/resume supported) for smooth zone transitions.

---

## 5. On-Device PC-Free IPA Sideloading & Game Store (`v1.10.0-cn.46`)

![v1.10.0-cn.46 Library, Curated IPA Store & One-Tap Signing](docs/images/04-sideload-ipa.png)

- **Built-in 6 Curated AltStore/SideStore Sources** (**Sources → IPA Store**): SideStore Community (PPSSPP, RetroArch, StikNES, etc.), PojavLauncher, Provenance EMU, Manic EMU, DolphiniOS, and UTM — with category filters, search, and custom JSON source support.
- **One-Tap Install & Auto-JIT**: Tap **GET** (or import any local `.ipa` via Library **`+`** / Files "Open In") → tap **Sign & Install**. Known emulators automatically enable **One-Tap JIT Launch** from Library; expand **Customize** for `.dylib` injection, custom icon, File Sharing, or removing device/OS limits.
- **Dual-Mode Signing & Auto-Renewal**: Supports **Apple ID auto-sign** (automatic background 7-day renewal at `<= 5 days` + 24h expiry notification) and **offline custom `.p12` + `.mobileprovision`** (secrets stored strictly in iOS Keychain).

---

## 6. Updating & 7-Day Renewal

> [!WARNING]
> **Never uninstall ArmBridge to update or renew!** Uninstalling permanently deletes all local game containers and addons. Always **install over** the existing app.

---

## Troubleshooting

- **`NSURLErrorDomain (-1009 / -1020)`**: Enable **WLAN & Cellular Data** under iOS **Settings → ArmBridge → Wireless Data**, and verify **No Overwrite** stayed ON when importing Clash Mi.
- **`503 Service Temporarily Unavailable` on Apple Sign-In**: ArmBridge retries automatically; if behind a proxy, route `gsa.apple.com` / `apple.com` **DIRECT** and retry.
- **Certificate Limit Reached (`7460`)**: Select one unused old certificate in the prompt and tap **Revoke & Continue**.
- **Verify `SHA256SUMS.txt`**:
  - macOS: `shasum -a 256 armbridge-compat-macos-universal-*.pkg`
  - Windows (PowerShell): `Get-FileHash .\armbridge-compat-windows-x64-setup-*.exe -Algorithm SHA256`

---

## License & Disclaimer

Built on [Slashplayed](https://github.com/paulstraw/slashplayed) (`MIT License`, `Copyright (c) 2026 Straw Dynamics`). ArmBridge does not bundle, host, or distribute any copyrighted game clients or third-party proprietary data.
