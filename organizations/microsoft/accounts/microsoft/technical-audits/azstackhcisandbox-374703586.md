# microsoft/AzStackHCISandbox

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzStackHCISandbox
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:41:27+00:00

## Project purpose

Newly announced at Microsoft Ignite 2022 is a new partnership with the Arc Jumpstart team. Now you can build out the next generation of HCI-Sandbox in the newly announced Public Preview of Jumpstart HCIBox.

## Why this project is used

Welcome to the easiest deployment of Azure Stack HCI, full stack of your life! With this ARM Template you will be able to deploy a working, nested Azure Stack HCI cluster with Hyper-V, Storage Spaces Direct and Software Defined Networking, all managed by Windows Admin Center. It's so simple!

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell, C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: DSC/DSCR_Shortcut/2.1.1/Libs/ShellLink/ShellLink.cs, DSC/DSCR_Shortcut/2.1.1/Libs/VKeyUtil/VKeyUtil.cs

## Setup and usage

- Prefer a video, no problem! Watch this Getting Started video to well...Get Started with the Azure Stack HCI Sandbox, and within about 2 hours you will be ready to test out Azure Stack HCI: [](https://youtu.be/nmQ12Ma1pD4 "AzStackHCISandbox-Getting Started")

## Limitations and caveats

- Easiest Method to Connect-Enable RDP on the Network Security Group.: In the Azure Portal, naviage to the Resource Group that you created in the Deployment.
- Easiest Method to Connect-Enable RDP on the Network Security Group.: Select the Network Security Group; named AzSHCILabNSG.
- Easiest Method to Connect-Enable RDP on the Network Security Group.: In the Inbound Security Rules you will see a rule labeled RDP and with a Priority of 1000. That rule has a default setting for "Action" to be Denied. The fasteds way to enable RDP to your Azure VM is to change this setting to "Allow."

## Evidence and provenance

- README: https://github.com/microsoft/AzStackHCISandbox/blob/main/README.md
- README SHA: ffbf8987f2f4d7b3ecad527eccbd1943567f0d74
- Manifests: none
- Sampled source files: DSC/DSCR_Shortcut/2.1.1/Libs/ShellLink/ShellLink.cs, DSC/DSCR_Shortcut/2.1.1/Libs/VKeyUtil/VKeyUtil.cs
- Git tree state: captured
- Evidence fingerprint: 274944387604d8b78124ce91be992c4208b7c3dd5dc8c57a08e6c7c4fb97f709

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
