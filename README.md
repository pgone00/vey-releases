# Vey — Official Releases

**Direct Remote Desktop & Multi-Tab SSH — No Subscription, No Forced Cloud Account.**

Official website: **[withvey.com](https://withvey.com/?utm_source=github_releases)** · Setup Guide: **[withvey.com/guide](https://withvey.com/guide/?utm_source=github_releases)** · 18-Second Demo: **[YouTube (@withvey)](https://youtu.be/3A-tf1TJWiE)**

---

## Official Downloads

| Platform | Product | Version | Signing & Verification | Download |
|---|---|---|---|---|
| **macOS** *(Apple Silicon, macOS 14+)* | **Vey Host** *(Free)* | `1.0 (215)` | Developer ID signed & Apple notarized | [Download Mac Host ZIP](https://withvey.com/downloads/mac-host/215) |
| **Windows** *(Windows 10 / 11 x64)* | **Vey** *(Free)* | `1.0.0.185` | Authenticode signed | [Download Vey for Windows](https://withvey.com/downloads/windows-client/185) |
| **Windows** *(Windows 10 / 11 x64)* | **Vey Host** *(Free)* | `1.0.0.185` | Authenticode signed | [Download Windows Host](https://withvey.com/downloads/windows-host/185) |
| **iOS & iPadOS** *(iOS / iPadOS 16+)* | **Vey** *($6.99 one-time)* | `1.0` | Apple App Store *(Universal Purchase)* | [App Store](https://apps.apple.com/app/id6836623215) |
| **Android** *(Android 10+)* | **Vey** *($1.69 one-time)* | `1.0` | Google Play | [Google Play](https://play.google.com/store/apps/details?id=com.vey.remote) |

> **macOS Client:** Apple Universal Purchase (iPhone · iPad · Mac, $6.99 one-time) — releasing on the Mac App Store following App Store review. Regional store pricing may vary.
>
> **Homebrew (macOS Host):** `brew install --cask pgone00/vey/vey-host`

---

## SHA-256 Checksums (Current Official Installers)

Every release includes a `SHA256SUMS.txt` file alongside the signed installer binaries.

- `Vey-Host-1.0-215-macOS-arm64.zip`
  `8fcfb5c9628f22235e468537a1a5d91cb630aa2e6d216cccc29ee35b85f59341`
- `Vey-1.0.0.185-Windows-x64-Setup.exe`
  `c163f9079a7fdc8ca37bbf37e23c472f456c335108e2d5b0b98dc3db8c15efca`
- `Vey-Host-1.0.0.185-Windows-x64-Setup.exe`
  `4748b13c3de0561e7a668a1cd5c23174ff6309abacd379a4cfa0f33a0b30a69d`

Verify on macOS / Linux:
```sh
shasum -a 256 Vey-Host-1.0-215-macOS-arm64.zip
```

Verify on Windows PowerShell:
```powershell
Get-FileHash .\Vey-1.0.0.185-Windows-x64-Setup.exe -Algorithm SHA256
```

---

## Key Capabilities

- **Direct Connections & Explicit Approval:** Connect directly to your own Mac or Windows computers without creating a mandatory Vey cloud account. Every client device is approved explicitly on the Host with SHA-256 trust pinning.
- **Remote Window View:** Isolate a single application window on a 4K desktop at full viewport clarity on phones, tablets, and laptops.
- **Vey Prism Lossless Streaming:** Built for sharp code and small UI text (with Progressive and Raster options).
- **Built-in Multi-Tab SSH:** Keep remote desktop tabs and standalone SSH server tabs in one workspace (SSH works without installing Vey Host).
- **On-Premises Enterprise Pilot:** Centralized Host enrollment, selective single-session termination, reconnect block policies, RBAC/SSO, and audit logs — see [withvey.com/enterprise](https://withvey.com/enterprise/?utm_source=github_releases).

---

## Links & Support

- **Download Hub (OS-aware):** https://withvey.com/download/
- **Setup & Connection Guide:** https://withvey.com/guide/
- **Privacy Policy:** https://withvey.com/privacy/
- **Support Email:** support@withvey.com
