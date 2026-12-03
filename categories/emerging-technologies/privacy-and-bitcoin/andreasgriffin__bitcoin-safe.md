---
repository: andreasgriffin/bitcoin-safe
url: https://github.com/andreasgriffin/bitcoin-safe
category: emerging-technologies
subcategory: privacy-and-bitcoin
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, pyproject.toml, GPL-3.0-only LICENSE and hardware signer/Bitcoin wallet integrations inspected
---

# andreasgriffin/bitcoin-safe

**GitHub:** [https://github.com/andreasgriffin/bitcoin-safe](https://github.com/andreasgriffin/bitcoin-safe)  
**Category:** Emerging technologies / Bitcoin cold-storage wallet management  
**Default branch:** `main`  
**Audit status:** Manual static review of the desktop wallet purpose, Python dependency manifest, hardware-wallet support and license. No wallet was created, keys were handled or transaction signed.

## Technology stack

- **Language/runtime:** Python 3.12 to below 3.14.
- **Package/build:** Poetry application `bitcoin-safe`, version 2.4.1 in the inspected `pyproject.toml`.
- **Desktop UI:** PyQt6 and PyQt6 Charts.
- **Bitcoin stack:** BDK Python, btclib and related wallet libraries.
- **Hardware signing/connectivity:** HWI, USB/QR/SD-card workflows and additional project-specific wallet/USB/QR libraries are declared.
- **Other integrations:** PDF report/backup generation, network requests, secure communication and hardware-wallet support libraries.
- **License:** GNU General Public License v3.0 only (GPL-3.0-only).

## Core features

- Provides a desktop application for managing cold-storage Bitcoin wallets.
- Supports multisignature wallet setup and test transactions with supported hardware signers.
- README lists support for hardware wallets including Coldcard, BitBox, Passport, Jade, Trezor, Keystone, Ledger, Specter, SeedSigner and Krux.
- Uses hardware signers for key operations and describes hardware-signer-only wallet storage.
- Supports compact block filter syncing for more private wallet synchronization, with optional Electrum/Esplora server connections.
- Provides PDF backup sheets and multilingual UI/documentation.

## Why and how it is useful

Bitcoin Safe is useful for users who want a desktop interface for coordinating Bitcoin cold-storage and multisignature setups with hardware signers. It combines wallet management, device communication and backup workflows. It is a wallet application, so users should independently understand key custody, device security, recovery procedures and transaction verification before relying on it for funds.

## Evidence and verification status

- [Upstream README](https://github.com/andreasgriffin/bitcoin-safe/blob/main/README.md)
- [Poetry package metadata](https://github.com/andreasgriffin/bitcoin-safe/blob/main/pyproject.toml)
- [GPL-3.0 LICENSE](https://github.com/andreasgriffin/bitcoin-safe/blob/main/LICENSE.md)
- [Project security policy](https://github.com/andreasgriffin/bitcoin-safe/blob/main/SECURITY.md)
- Verified: application type, package version, Python range, PyQt6/BDK/hardware-wallet dependency set, supported device list in README and GPL-3.0-only license.
- **Security caveat:** A wallet's safety depends on the hardware signer, seed backup, host system, firmware, transaction verification and recovery process. The project's README claims hardware-signer-only storage; this audit did not verify the implementation or conduct a security review.
- **Privacy caveat:** Optional Electrum/Esplora connectivity differs from compact-block-filter syncing in privacy properties. Review the selected backend and network privacy assumptions.
- **License caveat:** GPL-3.0-only is copyleft. Review source-sharing obligations before incorporating or distributing modified versions.
- Not verified: key handling, transaction construction/signing, hardware support, backup recovery, network privacy, balance accuracy or production security.
