# ArmBridge

**English** | [简体中文](README.zh-CN.md)

**ArmBridge** is a cross-platform iOS / iPadOS compatibility layer and mobile touch adaptation toolkit built on the MIT-licensed [Slashplayed](https://github.com/paulstraw/slashplayed) project (`Copyright (c) 2026 Straw Dynamics`).

> **[Download Latest Release (`v1.10.0-cn.44`) →](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)**

---

## Downloads

Every release ships all three platform packages built from the same sealed iOS device kit, defaulting to **Built-in Wireless JIT** (`SPJitHelper.appex`) with one-tap fallback to **External JIT** (StikDebug / SideStore):

| Platform | File | Notes |
| --- | --- | --- |
| **macOS (Apple Silicon & Intel)** | `armbridge-compat-macos-universal-<version>.pkg` | Universal installer (`arm64` + `x86_64`), macOS 13+. Automatically uses **Clash Mi** loopback on free Personal Apple IDs and enables the optional built-in **ArmBridge VPN** (`SPTunnel.appex`, no third-party app needed) on paid Apple Developer teams. No Xcode required. |
| **Windows (64-bit)** | `armbridge-compat-windows-x64-setup-<version>.exe` | Windows 10/11 x64 installer (when published for a release). Same automatic free/paid signing, pairing, and DDI setup. |
| **iOS / iPadOS (Default Self-Sign IPA — Free / Clash Mi)** | `armbridge-compat-ios-selfsign-<version>.ipa` | **Default standalone `.ipa`** for SideStore, AltStore, Sideloadly, or free Apple IDs (2 App IDs, uses built-in **Clash Mi** one-tap loopback — supports both Wi-Fi and pure 4G/5G cellular). |
| **iOS / iPadOS (Optional Paid-Cert IPA — Built-in VPN)** | `armbridge-compat-ios-paid-vpn-<version>.ipa` | **Optional standalone `.ipa`** for paid Apple Developer / personal certificates with `packet-tunnel-provider` entitlement. Bundles **ArmBridge VPN** (`SPTunnel.appex`) so no third-party loopback app is required; you can still switch to Clash Mi anytime in Settings. |
| **Checksums** | `SHA256SUMS.txt` | SHA-256 verification hashes for all release packages. |

---

## Prerequisites (iPhone / iPad)

Complete these two steps on your iPhone or iPad before installing:

1. **Install `Clash Mi` (Required for Free Apple IDs; Optional for Paid Developer Teams)**
   - **Free Personal Apple IDs (Default)**: Install free **`Clash Mi`** from the App Store. Inside ArmBridge (**Settings → Compatibility engine & connection** or the launch wait screen), tap **Import to Clash Mi** (keep *No Overwrite* enabled, save, and tap Connect). Keyless loopback for `10.7.0.1` only — zero game traffic proxying, and supports pure 4G/5G cellular launch via a brief 5-second Airplane Mode toggle.
   - **Paid Apple Developer Teams (Optional Built-in VPN)**: When installed via the Desktop Companion with a paid Apple Developer account (or signed using `armbridge-compat-ios-paid-vpn-<version>.ipa`), ArmBridge embeds its own **ArmBridge VPN** loopback tunnel (`SPTunnel.appex`) — no third-party Clash Mi app is required, and you can switch between Built-in VPN and Clash Mi anytime in Settings.
   - *Note for Mainland China App Store accounts*: If `Clash Mi` is not listed in your storefront, sign out of the **App Store only** (App Store → top-right avatar → Sign Out — **never** sign out of iCloud in Settings) and temporarily sign in with a US / HK / JP / KR App Store account to download it.
2. **Enable Developer Mode**
   - Connect your iPhone / iPad to your computer once (or wait until the first app install completes), then open **Settings → Privacy & Security → Developer Mode**.
   - Toggle **Developer Mode** on, confirm the reboot prompt, and tap **Turn On** after restarting.

---

## Installation Guide

### Option A: One-Click Desktop Installer (Recommended — macOS & Windows)

No Xcode or manual pairing tools needed.

1. Download the latest `.pkg` (macOS) or `.exe` (Windows) from **[Releases](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)** and install it.
2. Connect your iPhone or iPad to your computer via USB cable, unlock the screen, and tap **Trust** if prompted.
3. Launch **ArmBridge** on your computer.
4. Sign in with your Apple ID (free Apple IDs work) and enter the 2FA verification code. Your credentials are sent only to Apple's developer services to sign the app onto your own device and are never saved to disk.
5. Wait for ArmBridge to automatically generate your personal signing certificate, sign and install the iOS app, write the pairing record, and mount the Developer Disk Image (DDI).
6. On your iPhone / iPad, go to **Settings → General → VPN & Device Management**, tap your Apple ID under *Developer App*, and tap **Trust**.

### Option B: Standalone Self-Signed `.ipa` (SideStore / AltStore / Sideloadly / Personal Cert)

Download from **[Releases](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)**:
- **Free Apple ID / Default**: `armbridge-compat-ios-selfsign-<version>.ipa` (2 App IDs, Clash Mi loopback).
- **Paid Personal Cert (Optional Built-in VPN)**: `armbridge-compat-ios-paid-vpn-<version>.ipa` (3 App IDs, requires `com.apple.developer.networking.networkextension` `packet-tunnel-provider`; includes built-in **ArmBridge VPN** with Clash Mi toggle in Settings).

- **Built-in Wireless JIT (Default)**
  - Keep `PlugIns/SPJitHelper.appex` intact when signing (uses 2 App IDs on a free Apple ID, or any paid/personal certificate).
  - Pair once (via the desktop companion or iOS 27+ on-device pairing) and turn on the **Clash Mi** loopback profile (`Import to Clash Mi`) before launching.
- **External JIT Mode (Single App ID / StikDebug / SideStore)**
  - If your signing tool strips `PlugIns/` (1-App-ID free signing), ArmBridge automatically falls back to **External JIT** mode. You can also toggle **External JIT** manually inside ArmBridge Settings at any time.
  - Enable the **Clash Mi** loopback profile, attach JIT with **StikDebug**, and launch ArmBridge.

---

## First Launch & Daily Usage

1. **Enable the `Clash Mi` Loopback Profile**
   - Tap **Import to Clash Mi** inside ArmBridge (keep *No Overwrite*, save, and connect) before starting a session. On pure 4G/5G cellular without Wi-Fi, follow the on-screen prompt to toggle **Airplane Mode** ON for ~5 seconds, then turn it OFF when prompted *"JIT Ready — Restore Network"* to play over 4G/5G.
2. **First-Time Client Setup & Multi-Threaded Pre-Download**
   - On installed container cards under **Sources**, you can optionally tap **Core Pack** or **Full Pack** to pre-download assets in parallel (8 concurrent connections with live GB & MB/s speed, instant pause/resume, and automatic skip of already-cached volumes) before launching.
   - During cold launch, ArmBridge keeps the loading screen up with live cached-volume progress until sustained frames begin rendering (screen auto-lock is paused automatically).
3. **7-Day Certificate Renewal (Free Apple IDs)**
   - Free Apple ID signatures expire after 7 days.
   - To keep your app running without a computer, enable on-device renewal in ArmBridge Settings while your Apple token is active — or simply re-run the Desktop Companion / SideStore refresh **over the existing app**.
   - **Never uninstall ArmBridge to renew or update** — uninstalling deletes all locally downloaded game data and addons.
4. **Usage Quota & Activation**
   - Free daily usage resets automatically at `00:00` (UTC+8).
   - Check remaining daily time or enter an activation code in **Settings → Authorization & Activation**.
5. **Touch Controls, Caster Ground Aiming & Recommended Addons**
   - **Built-in `SPMobileUI`**: Provides mobile touch controls, **ground-targeted caster aiming** (tapping any ground-targeted AoE spell automatically activates tap/drag ground aiming with **At Self** and **Cancel** controls while keeping left-joystick movement live, plus optional instant MOBA wheel drag-to-aim in Helper settings), enlarged auto-docked bags (drag title bar to move, double-tap to reset, long-press items for right-click), and enlarged Flight Map / NPC / Quest / Mail / Bank / Talent panels.
   - **Desktop OpenGL-to-Metal & ARPG Overlay**: Includes a generic Desktop OpenGL-to-Metal translation layer and dedicated ARPG touch controls.
   - **One-Tap Mobile Addons**: Open **Settings → Addons** inside ArmBridge to install lightweight mobile-friendly addons (`Dialogue UI` for all editions, `Waypoint UI` for Retail & Forever) directly from their authors' official GitHub releases.

---

## Updating ArmBridge

- **Desktop Companion**: Click **Check for Updates** inside ArmBridge (or visit [Releases](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)), download the latest `.pkg` / `.exe`, and install directly over the existing app.
- **Standalone `.ipa`**: Re-sign and install the new `.ipa` directly over your existing installation — do **not** uninstall first.

---

## Troubleshooting

### Apple Sign-In Fails with `503 Service Temporarily Unavailable` (`gsa.apple.com`)
- Starting in `v1.10.0-cn.37`, ArmBridge automatically retries transient `503 / 502 / 504 / 429` responses (including post-2FA token exchange).
- If it still fails when using a proxy or VPN, add a **DIRECT** rule for `gsa.apple.com` (or `apple.com`), or switch to a less congested proxy node and click **Retry**. You do not need to change Apple IDs or uninstall the app.

### "Development Certificate Limit Reached" (Free Apple ID)
- Free Apple IDs have a limited number of active signing certificates.
- Click **Retry**; in Step 4, select one unused certificate (e.g., from an older computer or tool) and click **Revoke & Continue**.

### App Crashes Immediately After 7 Days / "Untrusted Developer"
- Verify the certificate is trusted under **Settings → General → VPN & Device Management**.
- If 7 days have passed, re-install directly over the existing app using the Desktop Companion or SideStore (do **not** uninstall).

### Verifying Package Integrity (`SHA256SUMS.txt`)

**macOS**:
```bash
shasum -a 256 armbridge-compat-macos-universal-*.pkg
```

**Windows (PowerShell)**:
```powershell
Get-FileHash .\armbridge-compat-windows-x64-setup-*.exe -Algorithm SHA256
```

---

## License & Notice

- Built on [Slashplayed](https://github.com/paulstraw/slashplayed) (`MIT License`, `Copyright (c) 2026 Straw Dynamics`). Full third-party notices and license texts are bundled inside every release package.
- ArmBridge does **not** include, host, or distribute any copyrighted game clients, game data files, or proprietary third-party SDKs. Users must supply and run their own legally owned software on their own devices.
