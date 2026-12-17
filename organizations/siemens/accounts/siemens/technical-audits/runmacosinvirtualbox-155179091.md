# siemens/runMacOSinVirtualBox

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/runMacOSinVirtualBox
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:32:46+00:00

## Project purpose

Simple script to automatically download, install and run macOS 10.14 Mojave (and other versions) in VirtualBox on macOS. Since VirtualBox 5.2 does not support booting from APFS volumes, this script is using the Clover EFI bootloader as a workaround.

## Why this project is used

Run macOS 10.14 Mojave (and other versions) in VirtualBox on macOS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/RunMojaveVirtualbox.app/Contents/Resources/runMojaveVirtualbox.sh, moveCloverToEFI.sh, runMojaveVirtualbox.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/runMacOSinVirtualBox/blob/master/README.md
- README SHA: 0ab349fb4f88ceec794a3277d35682d0c6ede784
- Manifests: Makefile
- Sampled source files: app/RunMojaveVirtualbox.app/Contents/Resources/runMojaveVirtualbox.sh, moveCloverToEFI.sh, runMojaveVirtualbox.sh
- Git tree state: captured
- Evidence fingerprint: 8b5312985fb906917b3407059fcd96bfbf3aec3fe014ac28af88cad9f074481c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
