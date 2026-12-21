# SAP-samples/frun-csa-policies-best-practices

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/frun-csa-policies-best-practices
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T10:58:44+00:00

## Project purpose

This project provides policies for Focused Run - Advanced Configuration Monitoring - Configuration and Security Analytics. Those policies are the basis for validating configuration items of systems which are stored centrally in Focused Run. Policies comprise a set of rules which are ideally derived from a hardening guide or a system baseline documention. Those policies are used to calculate compliance status of configuration items using application FRUN CSA Validation.

## Why this project is used

Best practices check examples for creating CSA policies in SAP Focused Run

## Core features

No separately supported feature list extracted.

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

- Download and Installation: Installation steps will be found at the SAP Focused Run web site.
- Download and Installation: Review the information in the tabs on that page titled, "Get SAP Focused Run" and "Implement SAP Focused Run".
- Download and Installation: Usually a SAP Focused Run Architecture and Project Setup Workshop is performed to install and configure the Focused Run infrastructure in close cooperation with the customer team: technical deployment, landscape discovery, as well as network settings will need to be covered in such meetings. Some managed systems will be connected to SAP Focused Run
- Download and Installation: After connecting the managed systems to SAP Focused Run (FRUN), you can start to configure FRUN CSA Validation using policies provided in this repository. Those policies could be uploaded in FRUN CSA Policy Management (start FRUN Launchpad / Advanced Configuration Monitoring / tile Configuration and Security Analytics - Policy Management) and gener
- Download and Installation: If you are using an editor of your choice to create and edit a policy, you may use the XSF file in Schema to support you with further XML syntax checks and input help. Also here you need to copy and paste the file content into the editor of FRUN CSA policy management finally.

## Limitations and caveats

- Limitations: The number of check items is not limited per policy, however, as a rule of thumb you should not add more than approximately 100 check items to a single policy.
- Known Issues: Within the compliant and non-compliant element text you need to escape the operators ">" and "<"
- Known Issues: Example (ABAP password length parameter rule - compliant if greater equal 8)
- Known Issues: NAME = 'login/min_password_lng' and VALUE &gt;= 8

## Evidence and provenance

- README: https://github.com/SAP-samples/frun-csa-policies-best-practices/blob/main/README.md
- README SHA: f12964133699e67ab84c482ab871625e58ab0d13
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 9bcd89945a0772e7a4a3ae8637c500c8293c470d3df1dd885abd1f96b15b8545

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
