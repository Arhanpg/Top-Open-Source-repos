# aws-samples/SecurityHub-Multiaccount-UpdateControls

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/SecurityHub-Multiaccount-UpdateControls
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:45:11+00:00

## Project purpose

***** > **Note:** > Security Hub now supports central configuration for security standards and controls across accounts. > > Security Hub's central configration feature addresses many of the scenarios that are covered by the scripts in this repository, reducing or eliminating the need to run these scripts. Please refer to the Security Hub central configuration documentation first before going forward with using these scripts. *****

## Why this project is used

***** > **Note:** > Security Hub now supports central configuration for security standards and controls across accounts. > > Security Hub's central configration feature addresses many of the scenarios that are covered by the scripts in this repository, reducing or eliminating the need to run these scripts. Please refer to the Security Hub central configuration documentation first before going forward with using these scripts. *****

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: SH-UpdateControls.py, utils.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Disabling Security Hub Controls in a Multi Account Environment: > Security Hub now supports central configuration for security standards and controls across accounts.
- Disabling Security Hub Controls in a Multi Account Environment: > Security Hub's central configration feature addresses many of the scenarios that are covered by the scripts in this repository, reducing or eliminating the need to run these scripts. Please refer to the Security Hub central configuration documentation first before going forward with using these scripts.
- Disabling Security Hub Controls in a Multi Account Environment: The 'update Security Hub controls' script is written in Python. It uses
- Disabling Security Hub Controls in a Multi Account Environment: AWS SDK for Python (Boto3) to assume a 'cross account IAM role' in the
- Disabling Security Hub Controls in a Multi Account Environment: accounts passed in the script and uses 'update-standards-control'
- Disabling Security Hub Controls in a Multi Account Environment: Security Hub API to enable or disable controls.
- Disabling Security Hub Controls in a Multi Account Environment: We will review the prerequisites in the next section to understand the
- Disabling Security Hub Controls in a Multi Account Environment: requirements for execution. We will then walk-through the instructions

## Evidence and provenance

- README: https://github.com/aws-samples/SecurityHub-Multiaccount-UpdateControls/blob/main/README.md
- README SHA: ec056a708fe04dfceedd5a6166089def1207d0f0
- Manifests: none
- Sampled source files: SH-UpdateControls.py, utils.py
- Git tree state: captured
- Evidence fingerprint: 8081130c3ac1103d2da489265f1348bcd04de6fd1da47569da05dde3cebb70c9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
