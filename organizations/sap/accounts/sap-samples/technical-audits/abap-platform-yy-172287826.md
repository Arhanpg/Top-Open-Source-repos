# SAP-samples/abap-platform-yy

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/abap-platform-yy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T02:09:12+00:00

## Project purpose

**Attention: This is sample code!**

## Why this project is used

YY Data Service: A Poor Man's RTTI for the ABAP Environment on SAP Cloud Platform

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: ABAP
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

- Download and Installation: Use the abapGit plug-in to install the YY Data Service by executing the following steps:
- Download and Installation: * In ADT create the package /DMO/YY as a subpackage under /DMO/SAP (keep the defaulted values)
- Download and Installation: * In ADT click on Window > Show View > Other... and choose the entry abapGit Repositories to open the abapGit view
- Download and Installation: * Make sure to have the correct ABAP Cloud Project selected (See the little headline in the abapGit view for the current project)
- Download and Installation: * Click on the + icon to clone an abapGit repository
- Download and Installation: * Provide the URL of this repository: https://github.com/SAP/abap-platform-yy.git
- Download and Installation: * On the next page choose the master branch and provide the package /DMO/YY
- Download and Installation: * Provide a valid transport request and choose Finish. This starts the cloning of the repository - which might take a few minutes

## Limitations and caveats

- Limitations: Currently no support for objects (reference types), only simple data types, structures and tables. And it's not even guaranteed that it works for them as you might expect... It's sample code!
- Known Issues: As mentioned before, after cloning a abapGit repository some objects might not be active. Use the mass activation feature in ADT to activate those artifacts.

## Evidence and provenance

- README: https://github.com/SAP-samples/abap-platform-yy/blob/main/README.md
- README SHA: 1fcb762d880608a19abd10af02e65a952837c2e1
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 457fdf98192c71215df14c6037c77cb6ea3bfa61da40274087cd8f74967d0311

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
