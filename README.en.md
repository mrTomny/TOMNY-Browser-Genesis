<div align="center">
  <img src="assets/tomny-logo.png" width="136" alt="TOMNY Browser logo">
  <h1>TOMNY Browser — Genesis</h1>
  <p><strong>Your browser. Your space. Your rules.</strong></p>
  <p><a href="README.md">Русский</a> · English</p>
  <p>
    <img src="https://img.shields.io/badge/Windows-x64-70529B?style=flat-square" alt="Windows x64">
    <img src="https://img.shields.io/badge/C%2B%2B-20-70529B?style=flat-square" alt="C++20">
    <img src="https://img.shields.io/badge/Chromium-154-C38C60?style=flat-square" alt="Chromium 154">
    <img src="https://img.shields.io/badge/Status-Public%20Preview-70529B?style=flat-square" alt="Public Preview">
  </p>
  <p><a href="https://github.com/mrTomny/TOMNY-Browser-Genesis/releases/download/0.3.0-rc.3/TOMNYBrowserGenesisSetup.exe"><img src="https://img.shields.io/badge/Download-Windows%20x64-70529B?style=for-the-badge&logo=windows&logoColor=white" alt="Download Genesis"></a></p>
  <p><sub>0.3.0-rc.3 · 166.2 MiB · Public Preview</sub></p>
  <p><img src="https://img.shields.io/github/downloads/mrTomny/TOMNY-Browser-Genesis/total?style=flat-square&color=70529B" alt="Downloads"> <img src="https://img.shields.io/github/stars/mrTomny/TOMNY-Browser-Genesis?style=flat-square&color=C38C60" alt="Stars"></p>
</div>

> Early public preview, not a stable release. Some features are still under development.

## About

TOMNY Browser — Genesis is a native Windows browser from TOMNY Labs, built with C++20 and Chromium Embedded Framework (CEF). It evolves the original Python-based TOMNY Browser into a new native application. Genesis uses Chromium rather than a web engine built from scratch.

## What makes Genesis different?

- **Independent environments:** separate profiles for work, personal accounts and entertainment, with their own site data and settings.
- **Network control:** choose Direct, VPN or Block rules for domains within a profile.
- **Independent audio:** watch a movie on a TV while another profile uses headphones or speakers on the same PC.

## Features

| Module | Available in the preview |
| --- | --- |
| Prism UI | Custom start page, tabs, address bar, history, bookmarks, downloads, quick controls, colors and scaling |
| Prism Switch | Separate profiles and windows, Cinema and Incognito modes |
| TOMNY VPN | sing-box and Xray, installation and update checks for VPN cores, compatible subscriptions, provider metadata, compatible HWID subscriptions, URLTest, connection diagnostics and limited recovery |
| Network Matrix | Per-profile domain rules (Direct / VPN / Block), DNS and DoH settings, restrictions on non-proxied WebRTC UDP |
| TOMNY Shields | Network and supported cosmetic filtering, exceptions and blocked-request counter |
| Prism Audio | Per-profile Windows audio output, live switching, volume, mute, device availability and saved settings for normal profiles |
| Resource Governor | Resource monitoring, configurable memory policies and Smart Discard for eligible inactive tabs |
| Downloads | Standard CEF downloads, progress, history, destination selection, cancellation and retry |
| Session and storage | Saved ordinary-profile settings, bookmarks, history and session state |

VPN is browser-scoped; it is not a system VPN or firewall. A compatible user-provided subscription is required. Not all formats or protocols are supported. Shields does not guarantee blocking all ads or malicious resources. Performance advantages over other browsers and the absence of all network leaks have not been established.

## Install

1. Download the Windows x64 installer from [Releases](https://github.com/mrTomny/TOMNY-Browser-Genesis/releases).
2. Install and start Genesis from its shortcut.
3. For VPN, install the desired core in the browser and add a compatible subscription.

The rc.3 installer was tested by the author in Windows Sandbox. Python, a development environment and a separately installed Node.js are not required; the VPN updater uses Windows PowerShell 5.1. The full Windows compatibility matrix is not yet established. Linux, macOS and ARM64 support is not claimed.

User data is stored in `%LOCALAPPDATA%\TOMNY Labs\TOMNY Browser Genesis`, separately from the installed application.

**SHA-256 of the published rc.3 installer (GitHub asset metadata):**

`b3613ff233d88a01fe186db10106cb50494c6e93c1b97797ce475609dbfd3563`

A checksum is not a substitute for a digital signature.

## Known limitations

- Windows Sandbox testing confirmed installation, shortcut launch, profiles, AppData storage, VPN core downloads, subscription setup, VPN connection and Shields.
- Direct executable launch was marked as failed in a separate rc.3 acceptance test; its cause is unresolved. Shortcut launch succeeded.
- Audio routing and extended playback were tested on earlier development builds.
- A dedicated password manager, advanced Transfer Engine and full Chromium extension compatibility are not yet available.
- Digital signing and full platform compatibility testing remain unfinished. Do not disable OS security to bypass warnings.

## Roadmap

| Version | Planned milestone |
| --- | --- |
| 0.3.0 | Standalone distribution and stabilization |
| 0.4.0 | TOMNY Password Vault |
| 0.5.0 | TOMNY Transfer Engine |
| 0.5.1 | Personal Edition stabilization |
| 0.6.0 | Everyday features and Settings 2.0 |
| 0.7.0 | Extensions, networking, Shields, AltheraCore and modularity |
| 0.8.0 | Functional parity with the Python edition |
| 0.9.0 | Genesis Next |
| 1.0.0 | First stable public release |

Plans are not release-date commitments. See [Roadmap (RU)](ROADMAP.md), [Changelog (RU)](CHANGELOG.md) and [FAQ (RU)](FAQ.md).

## Technology

C++20, Win32, CEF 154.0.34 / Chromium 154.0.8037.98, HTML/CSS/JavaScript, MSVC, CMake, Ninja, Windows Core Audio / WASAPI, sing-box, Xray, bundled Node.js and Windows PowerShell.

## Feedback and security

Report ordinary bugs or suggestions in [Issues](https://github.com/mrTomny/TOMNY-Browser-Genesis/issues). Include the browser version, Windows version, steps to reproduce and expected/actual behavior. Never attach passwords, cookies, tokens, VPN subscriptions or private logs. For potential security vulnerabilities, see [SECURITY.md](SECURITY.md).

## Support the project

[Support TOMNY Labs via YooMoney](https://yoomoney.ru/fundraise/1J6VD9DG74P.260723).

## Acknowledgments and third-party components

**Special thanks to the [Common Network](https://t.me/CommonNetwork) team.** Their VPN subscription enabled us to develop, configure and test the integrated VPN client in TOMNY Browser — Genesis under real-world conditions. Thank you for your work and contribution to the project's development!

This acknowledgment reflects the role of their service in testing; it does not imply an official partnership.

Genesis uses [Chromium](https://www.chromium.org/), [CEF](https://github.com/chromiumembedded/cef), [sing-box](https://github.com/SagerNet/sing-box), [Xray-core](https://github.com/XTLS/Xray-core) and [Node.js](https://nodejs.org/). These projects have their own licenses and distribution terms. Genesis is independent of those projects. No open-source license for Genesis itself is asserted here.

---

<div align="center"><strong>TOMNY Labs</strong><br>Your browser. Your space. Your rules.</div>
