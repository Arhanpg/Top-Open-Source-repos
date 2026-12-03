---
repository: xiaoyouchr/ghost-downloader-3
url: https://github.com/xiaoyouchr/ghost-downloader-3
category: desktop-self-hosted
subcategory: download-managers
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, GPL-3.0 LICENSE and platform/runtime dependencies inspected
---

# xiaoyouchr/ghost-downloader-3

**GitHub:** [https://github.com/xiaoyouchr/ghost-downloader-3](https://github.com/xiaoyouchr/ghost-downloader-3)  
**Category:** Desktop and self-hosted software / cross-platform download manager  
**Default branch:** `main`  
**Audit status:** Manual static review of the download-manager UI, supported protocols, Python package metadata and license. No download, browser extension or external service was tested.

## Technology stack

- **Language/runtime:** Python 3.13+; package version 4.6.2 in the inspected `pyproject.toml`.
- **Desktop UI:** PySide6 6.10 and PySide6 Fluent Widgets.
- **Networking/download engines:** aioftp, libtorrent, WebSockets and a project-specific request/TLS dependency.
- **Packaging:** Nuitka and platform-specific integrations for Windows, macOS and non-Windows platforms.
- **Supported clients:** README describes desktop application and browser-extension workflows, with Android support also mentioned.
- **License:** GNU General Public License v3.0 (GPL-3.0).

## Core features

- Combines multiple download workflows in one desktop application, including HTTP, magnet/torrent, FTP, M3U8, MPEG-DASH and eD2k.
- README lists YouTube and Bilibili video/audio downloads with quality, playlist, subtitle and clip-selection options.
- Includes GitHub and Hugging Face download/mirror workflows.
- Browser extension can discover media on a page and hand the selected resource to the desktop app.
- Offers chunked downloads, bandwidth detection, pause/resume and an aria2-compatible RPC interface.
- README describes native experiences across four platform families.

## Why and how it is useful

Ghost Downloader 3 is useful for users who need a unified GUI for multiple download protocols and media sources. It can also be studied as a sizeable Python/Qt desktop application with browser integration, native packaging and concurrent download management.

## Evidence and verification status

- [Upstream README](https://github.com/XiaoYouChR/Ghost-Downloader-3/blob/main/README.md)
- [Python package metadata](https://github.com/XiaoYouChR/Ghost-Downloader-3/blob/main/pyproject.toml)
- [GPL-3.0 LICENSE](https://github.com/XiaoYouChR/Ghost-Downloader-3/blob/main/LICENSE)
- [Application/browser extension source](https://github.com/XiaoYouChR/Ghost-Downloader-3/tree/main)
- Verified: package version/Python floor, Qt UI dependencies, named protocols, browser extension and GPL-3.0 license.
- **Compatibility caveat:** Python 3.13+ is required by the inspected manifest. Several dependencies are platform-specific; use the project's supported release/build instructions for the target OS.
- **Service/legal caveat:** Support for a site or protocol does not grant permission to download copyrighted content or disregard a site's terms. Users are responsible for applicable law, copyright and service policies.
- **Security caveat:** Browser extension integration and authentication/session handoff require careful permission review. Do not share credentials or session data with untrusted extensions or download endpoints.
- Not verified: actual site compatibility, download integrity, speed, TLS behavior, browser-extension permissions, installer safety or runtime reliability.
