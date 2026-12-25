# google/build-debian-cloud

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/build-debian-cloud
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:36:33+00:00

## Project purpose

This script bootstraps a vanilla Debian installation to create either an Amazon machine image or a Google Compute Engine image. The image contains no latent logfiles no .bash\_history or even the apt package cache. The machine configuration this script creates has been thoroughly tested.

## Why this project is used

Script to create Debian Squeeze & Wheezy Amazon Machine Images (AMIs) and Google Compute Engine images

## Core features

- Base installation uses only 289MB: Base installation uses only 289MB
  - Evidence: README.md#AMI features
- Base installation bootup time ~45s* (from AMI launch to SSH connectivity): Base installation bootup time ~45s* (from AMI launch to SSH connectivity)
  - Evidence: README.md#AMI features
- Support for both ext* and xfs: Support for both ext* and xfs
  - Evidence: README.md#AMI features
- Uses standard Debian Xen kernel from apt: Uses standard Debian Xen kernel from apt
  - Evidence: README.md#AMI features
- update-grub creates an actual menu.lst which pvGrub can read: update-grub creates an actual menu.lst which pvGrub can read
  - Evidence: README.md#AMI features
- ec2 system log is not cluttered by grub menu: ec2 system log is not cluttered by grub menu
  - Evidence: README.md#AMI features
- ec2 startup scripts:: ec2 startup scripts:
  - Evidence: README.md#AMI features
- ec2-get-credentials: Copies the ec2 keypair to ~/.ssh/authorized_keys: ec2-get-credentials: Copies the ec2 keypair to ~/.ssh/authorized_keys
  - Evidence: README.md#AMI features
- ec2-run-user-data: If the userdata starts with #! it will be executed: ec2-run-user-data: If the userdata starts with #! it will be executed
  - Evidence: README.md#AMI features
- generate-ssh-hostkeys: Generates hostkeys for sshd on first boot: generate-ssh-hostkeys: Generates hostkeys for sshd on first boot
  - Evidence: README.md#AMI features
- expand-volume: Expands the root partition to the volume size: expand-volume: Expands the root partition to the volume size
  - Evidence: README.md#AMI features
- EBS volume is automatically created, mounted, formatted, unmounted, "snapshotted" and deleted: EBS volume is automatically created, mounted, formatted, unmounted, "snapshotted" and deleted
  - Evidence: README.md#Bootstrapper (AMI) features
- AMI is automatically registered with the right kernels for the current region of the host machine: AMI is automatically registered with the right kernels for the current region of the host machine
  - Evidence: README.md#Bootstrapper (AMI) features
- Supports Debian squeeze and wheezy: Supports Debian squeeze and wheezy
  - Evidence: README.md#Bootstrapper (AMI) features
- Can create both 32-bit and 64-bit AMIs: Can create both 32-bit and 64-bit AMIs
  - Evidence: README.md#Bootstrapper (AMI) features

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Usage: The script is started with ./build-debian-cloud.
- Usage: You can choose to either bootstrap a Debian AMI (./build-debian-cloud ec2)
- Usage: or a Google Compute Engine image (./build-debian-cloud gce).
- Usage: Both modes have sensible defaults and can be configured with options and plugins.
- Usage: To see a list of options use --help.
- Usage: When creating an AMI the script at least needs to know your AWS credentials.
- Usage: There are no interactive prompts, the bootstrapping can run entirely unattended
- Usage: from start till finish.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/build-debian-cloud/blob/master/README.md
- README SHA: 734eeb45b7b64cdd0908e3af717e55ab823a0674
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 71457862c95d1a8b7c5d6ba09fc71ef123d09a02f3554e9adf4e4bba90813d44

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
