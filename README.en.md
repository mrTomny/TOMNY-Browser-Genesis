<div align="center">
  <img src="assets/tomny-logo.png" width="136" alt="TOMNY Browser logo">
  <h1>TOMNY Browser — Genesis</h1>
  <p><strong>Your browser. Your space. Your rules.</strong></p>
  <p><a href="README.md">Русский</a> · English</p>
  <p>
    <img src="https://img.shields.io/badge/Windows-x64-70529B?style=flat-square" alt="Windows x64">
    <img src="https://img.shields.io/badge/C%2B%2B-20-70529B?style=flat-square" alt="C++20">
    <img src="https://img.shields.io/badge/Chromium-158-C38C60?style=flat-square" alt="Chromium 158">
    <img src="https://img.shields.io/badge/TOMNY%20CEF-0.2.0-C38C60?style=flat-square" alt="TOMNY CEF 0.2.0">
    <img src="https://img.shields.io/badge/Status-Public%20Release-70529B?style=flat-square" alt="Public Release">
  </p>
  <p><a href="https://github.com/mrTomny/TOMNY-Browser-Genesis/releases/download/0.5.0/Genesis_0.5.0_Setup.exe"><img src="https://img.shields.io/badge/Download-Windows%20x64-70529B?style=for-the-badge&logo=windows&logoColor=white" alt="Download Genesis"></a></p>
  <p><sub>Installer: 0.5.0 · 303.5 MB · Windows x64</sub></p>
  <p><img src="https://img.shields.io/github/downloads/mrTomny/TOMNY-Browser-Genesis/total?style=flat-square&color=70529B" alt="Downloads"> <img src="https://img.shields.io/github/stars/mrTomny/TOMNY-Browser-Genesis?style=flat-square&color=C38C60" alt="Stars"></p>
</div>

**[Genesis 0.5.0](https://github.com/mrTomny/TOMNY-Browser-Genesis/releases/tag/0.5.0)** is the public Windows x64 release based on TOMNY CEF 0.2.0 and Chromium 158.0.8127.108.

## About

Genesis is a personal TOMNY Labs project (a project name, not a registered company), built in C++20 with Chromium Embedded Framework. TOMNY CEF is a modification of CEF/Chromium, not a standalone web engine written from scratch.

## Features

| Component | Available in Genesis 0.5.0 |
| --- | --- |
| Prism | Tabs, history, bookmarks, Dual View, session restoration, customizable appearance and quick controls |
| Profiles | Independent site data and settings, Cinema and Incognito modes |
| Networking | Per-profile adapter selection, Network Matrix, DNS/DoH, sing-box and Xray; per-tab routes in supported routing mode |
| TOMNY Shields 0.3.2.1 | Network and cosmetic filtering, local acquisition and validation of original AdGuard lists |
| Passwords | Chromium password saving and autofill with Genesis UI |
| Notifications | Genesis-style site notifications and permission management |
| Prism Audio | Independent profile output, volume and tab audio controls |
| Resources | Task manager, CPU, memory and networking monitoring, Smart Discard |
| Downloads | Destination selection, transfer controls and supported route options |
| Media | H.264/AAC through Windows system decoders in supported configurations; WebM |

VPN is browser-scoped and requires a compatible user-provided subscription. Shields does not guarantee blocking every advertisement or threat.

## Installation

1. Download [Genesis_0.5.0_Setup.exe](https://github.com/mrTomny/TOMNY-Browser-Genesis/releases/download/0.5.0/Genesis_0.5.0_Setup.exe) (303.5 MB).
2. Install and start Genesis using its shortcut. The profile manager opens first.
3. For Shields, allow list downloads in Settings and enable protection. For VPN, install the desired core and add a compatible subscription.

Fresh installations default to `C:\Program Files\TOMNY Browser Genesis`. Profile data stays separately in `%LOCALAPPDATA%\TOMNY Labs\TOMNY Browser Genesis`; updating an existing installation preserves its installation location.

SHA-256: `2588D503CA2C610554C51C8776D1BA95036A7B9C194B08C64B534AEC16C99F17`.

Installation was tested in clean Windows Sandbox, and a profile-preserving upgrade was tested on the author's workstation. Linux, macOS and ARM64 support is not claimed. The installer has no publisher digital signature.

## Known limitations

- The first PRISM DNS switch after installation or upgrade may require a browser restart. If affected, check VPN core updates.
- When system proxy policy is active, Chromium compatibility mode preserves it and offers profile-level DoH; custom plain DNS by IP and per-tab DNS require Genesis routing.
- Shields rule updates require the ordinary route and system DNS; protected routes are not bypassed. The previous working list remains available if an update fails.
- Full extension store compatibility and the complete Windows compatibility matrix are future work. Do not disable OS security to bypass warnings.

## Roadmap

Next: first-switch DNS fixes, route-aware Shields updates, stability improvements and Chromium extensions. See [Roadmap (RU)](ROADMAP.md) and [Changelog](CHANGELOG.md). Release schedules may change.

## Technology and licenses

C++20, Win32, TOMNY CEF 0.2.0 / Chromium 158, HTML/CSS/JavaScript, MSVC, CMake, Ninja, Windows Core Audio, sing-box, Xray, Node.js and PowerShell.

Genesis is free, closed-source software. [TOMNY CEF 0.2.0](https://github.com/mrTomny/TOMNY-CEF/releases/tag/v0.2.0) is published separately. Third-party notices and corresponding FFmpeg source are included in the installer. Original [AdGuard lists](https://github.com/AdguardTeam/AdguardFilters) are acquired locally by the user, not bundled.

## Feedback and security

[Issues](https://github.com/mrTomny/TOMNY-Browser-Genesis/issues) · [FAQ (RU)](FAQ.md) · [SECURITY](SECURITY.md). Include product and Windows versions, reproduction steps and expected/actual behavior. Never attach credentials, cookies, tokens or VPN subscriptions.

## Support the project

[Optional support for TOMNY Labs on Boosty](https://boosty.to/tomnylabs).

## Acknowledgments

Special thanks to [Common Network](https://t.me/CommonNetwork) for enabling real-world VPN testing. This is an acknowledgment, not a claim of official partnership.

---

<div align="center"><strong>TOMNY Labs</strong><br>Your browser. Your space. Your rules.</div>
