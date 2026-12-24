# microsoft/AzureHSMEssentials

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureHSMEssentials
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:29:55+00:00

## Project purpose

▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄ _ _ ___ __ __

## Why this project is used

End-to-end toolkit for Azure HSM scenarios — deployment templates, migration scripts, and validation tests for Key Vault, Managed HSM, Cloud HSM, Dedicated HSM, and Payment HSM.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell, Shell, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-functions
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: azure_functions/function_app.py, deployhsm/azuremanagedhsm/activate-mhsm.sh, deployhsm/deploy-hsm.sh, uninstallhsm/uninstall-hsm.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Supported Platforms: | Platform | Description | Key Features |
- Supported Platforms: | ----------------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
- Supported Platforms: | **Azure Cloud HSM** | FIPS 140-3 Level 3 HSM Cluster (Standard_B1) | Private endpoint, DNS zone, VNet, diagnostic logging, optional admin VM |
- Supported Platforms: | **Azure Dedicated HSM** | Thales SafeNet Luna A790 (bare-metal) | VNet injection, ExpressRoute gateway, delegated hsmSubnet, optional admin VM |
- Supported Platforms: | **Azure Key Vault** | Premium SKU with HSM-backed keys | Private endpoint, DNS zone, VNet, Entra ID RBAC, diagnostic logging, optional admin VM |
- Supported Platforms: | **Azure Managed HSM** | FIPS 140-3 Level 3, Entra ID RBAC-only HSM Pool (Standard_B1) | Private endpoint, DNS zone, VNet, security domain activation, diagnostic logging, optional admin VM |
- Supported Platforms: | **Azure Payment HSM** | Thales payShield 10K for payment processing (bare-metal) | VNet injection, separate data/management subnets, optional admin VM |
- Remove all resources for a platform: .\uninstallhsm\uninstall-hsm.ps1 -Platform AzureCloudHSM -SubscriptionId " "

## Evidence and provenance

- README: https://github.com/microsoft/AzureHSMEssentials/blob/main/README.md
- README SHA: 480f520e808731b43e8dbd8e4a57e02579911c73
- Manifests: azure_functions/requirements.txt
- Sampled source files: azure_functions/function_app.py, deployhsm/azuremanagedhsm/activate-mhsm.sh, deployhsm/deploy-hsm.sh, uninstallhsm/uninstall-hsm.sh
- Git tree state: captured
- Evidence fingerprint: 9f30146ebd2755b96cdf289e7d80651ffa4d3ba3c0a8ad18cbd2d569221197bc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
