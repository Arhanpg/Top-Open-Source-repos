# microsoft/AzureStackHCIJumpstart

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureStackHCIJumpstart
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:31:32+00:00

## Project purpose

This module is intended to deploy a **lab environment** for testing Azure Stack HCI - specifically using the deployment UI in Windows Admin Center. With this module, you can test your Azure Stack HCI deployment in VMs, on a single host, and **emulate** various configurations including:

## Why this project is used

This repo contains the Azure Stack HCI Jumpstart lab environment setup

## Core features

- Run prerequisite checks on the host: Run prerequisite checks on the host
  - Evidence: README.md#What it does in a little more depth
- {long} Create a new base disk. This is the parent disk initially used by the VMs and uses a basic unattend file. This is only necessary if you specify the Serve: {long} Create a new base disk. This is the parent disk initially used by the VMs and uses a basic unattend file. This is only necessary if you specify the ServerISO property
  - Evidence: README.md#What it does in a little more depth
- Creates an internal virtual switch and a NAT network for the VMs to attach to: Creates an internal virtual switch and a NAT network for the VMs to attach to
  - Evidence: README.md#What it does in a little more depth
- Create any missing VMs: Create any missing VMs
  - Evidence: README.md#What it does in a little more depth
- Rename VMs guest OS to match the name in Hyper-V and (once domain is created) join the VMs to the domain: Rename VMs guest OS to match the name in Hyper-V and (once domain is created) join the VMs to the domain
  - Evidence: README.md#What it does in a little more depth
- Removes old VMHardware (NICs and Disks) then recreates them. Ensures everything is clean and predictable/identical inside the VMs.: Removes old VMHardware (NICs and Disks) then recreates them. Ensures everything is clean and predictable/identical inside the VMs.
  - Evidence: README.md#What it does in a little more depth
- Enables inbound SMB and ICMP firewall rules.: Enables inbound SMB and ICMP firewall rules.
  - Evidence: README.md#What it does in a little more depth
- {long} Make copies of the base disk for each VM. Once copies are complete, reparent the VHDX to the copy. This serves two purposes:: {long} Make copies of the base disk for each VM. Once copies are complete, reparent the VHDX to the copy. This serves two purposes:
  - Evidence: README.md#What it does in a little more depth
- Allows for immediate startup of virtual machines.: Allows for immediate startup of virtual machines.
  - Evidence: README.md#What it does in a little more depth
- Improves VM performance once reparented: Improves VM performance once reparented
  - Evidence: README.md#What it does in a little more depth
- {long} Create the AD Domain; configures DHCP used to program the rest of the VMs; configures DNS to resolve internet-based resources.: {long} Create the AD Domain; configures DHCP used to program the rest of the VMs; configures DNS to resolve internet-based resources.
  - Evidence: README.md#What it does in a little more depth

## Technology stack

- Languages: PowerShell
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

- Installation: Install this module from the PowerShell Gallery using Install-Module AzureStackHCIJumpstart
- Installation: or for disconnected systems: Save-Module -Name AzureStackHCIJumpstart -Path c:\somefolderpath

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AzureStackHCIJumpstart/blob/master/README.md
- README SHA: d562c6f380f3cede63dbeb8216eb0dbd4877ea2f
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 156e5df692f26fb2c88cf0cc08f37cc837286b00b3155414119f0b99f7a95a42

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
