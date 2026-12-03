---
repository: rustdesk/rustdesk
url: https://github.com/rustdesk/rustdesk
category: desktop-self-hosted
subcategory: remote-desktop
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Cargo.toml, AGPL-3.0 LICENCE and build/submodule structure inspected
---

# rustdesk/rustdesk

**GitHub:** [https://github.com/rustdesk/rustdesk](https://github.com/rustdesk/rustdesk)  
**Category:** Desktop and self-hosted software / remote desktop and remote support  
**Default branch:** `master`  
**Audit status:** Manual static review of the Rust remote desktop client, Flutter UI, relay/rendezvous architecture and license. No remote session, relay server or client build was run.

## Technology stack

- **Core implementation:** Rust 2021; `Cargo.toml` declares package version 1.5.3 and Rust 1.75.
- **UI:** Flutter for desktop and mobile client interfaces.
- **Remote-control components:** Rust libraries for screen capture/video codecs, keyboard/mouse control, clipboard, networking and platform-specific code.
- **Connectivity:** README describes rendezvous and relay server support, including self-hosted server deployment.
- **Build:** Cargo, git submodules, Docker builder and platform-specific native dependencies.
- **License:** GNU Affero General Public License v3.0 (AGPL-3.0) in the inspected `LICENCE` file.

## Core features

- Provides cross-platform remote desktop access and control.
- Supports remote screen, keyboard/mouse, clipboard and file-transfer functions through its client/server architecture.
- Can use the project's rendezvous/relay servers or a user-operated server.
- Provides desktop and mobile clients through the Rust core and Flutter UI.
- Offers Docker-based build instructions and an extensible component layout.

## Why and how it is useful

RustDesk is useful for remote support, remote access and managing one's own remote-desktop infrastructure. The ability to operate a self-hosted rendezvous/relay service can provide more control over connection routing than relying exclusively on a third-party hosted service.

## Evidence and verification status

- [Upstream README](https://github.com/rustdesk/rustdesk/blob/master/README.md)
- [Cargo manifest](https://github.com/rustdesk/rustdesk/blob/master/Cargo.toml)
- [AGPL-3.0 LICENCE](https://github.com/rustdesk/rustdesk/blob/master/LICENCE)
- [RustDesk server](https://github.com/rustdesk/rustdesk-server)
- Verified: version, Rust edition/toolchain, Flutter UI location, main remote-control modules, self-hosted relay/rendezvous options and AGPL-3.0 license.
- **Security caveat:** Remote desktop software grants substantial control over a machine. Use strong authentication, restrict relay/server exposure, validate access policies and only connect to systems where you are authorized.
- **Build caveat:** Source builds require recursive submodules, Rust and platform-specific libraries. The root Docker builder is one documented route but was not run here.
- Not verified: encryption implementation, relay security, unattended-access permissions, file-transfer safety, platform compatibility or production security.
