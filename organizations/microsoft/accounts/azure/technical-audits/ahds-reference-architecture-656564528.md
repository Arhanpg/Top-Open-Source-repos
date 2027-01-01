# Azure/ahds-reference-architecture

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/ahds-reference-architecture
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:39:56+00:00

## Project purpose

This repo provides sample architecture and sample implementation on how to deploy Azure Health Data Services securely on Azure and integrate with various Azure services.

## Why this project is used

This repo is for building Azure Health Data Services reference architecture and to integrate with various Azure Services.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Bicep, PowerShell, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Scenarios/Baseline/bicep/cleanup.sh, Scenarios/Baseline/bicep/deployment.sh

## Setup and usage

- Getting Started: - There is an accompanying AHDS architecture guide under Azure Architecture Center. Please review the same before proceeding with the deployment.
- Getting Started: git clone https://github.com/Azure/ahds-reference-architecture
- Getting Started: - Optionally open the cloned repo folder in Visual Studio Code to review all the "parameters-\*" files under three folders (01-Network-Hub, 02-Network-LZ & 03-AHDS) to review the values and change as needed per your environment.
- Getting Started: - For example under 01-Network-Hub folder you have following three "parameters-\*" files, make sure to review and update them as needed.
- Getting Started: - parameters-deploy-vm.json
- Getting Started: - parameters-main.json
- Getting Started: - parameters-updateUDR.json
- Getting Started: - By default the script will auto generate a self-signed certificate for the domain name and will upload it to KeyVault. If you already have a certificate, you can upload it to folder 03-ADHS/modules/vnet/certs/ with the name appgw.pfx and update the parameter appGatewayCertType to _custom_ at 03-ADHS/parameters-main.json accordingly.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/ahds-reference-architecture/blob/main/README.md
- README SHA: 33fc2f4f67ecb6dd7f01ab112599b5ae30674d78
- Manifests: none
- Sampled source files: Scenarios/Baseline/bicep/cleanup.sh, Scenarios/Baseline/bicep/deployment.sh
- Git tree state: captured
- Evidence fingerprint: 153bf567f64b2e0b47ccc1e50166d7cec6d3c2335f72a3d0025ff159ca211445

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
