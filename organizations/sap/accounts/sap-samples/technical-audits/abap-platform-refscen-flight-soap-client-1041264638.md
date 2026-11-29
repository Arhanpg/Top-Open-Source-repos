# SAP-samples/abap-platform-refscen-flight-soap-client

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/abap-platform-refscen-flight-soap-client
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-29T15:04:35+00:00

## Project purpose

This repository contains the client-side implementation of the SOAP-based ABAP Flight Reference Scenario. The sample scenario demonstrates how to consume and expose SOAP services in ABAP Cloud (SAP BTP ABAP Environment).

## Why this project is used

Flight Reference Scenario for SOAP Communication with ABAP Cloud: Ticket Client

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

No setup information established.

## Limitations and caveats

- Known Issues: * During the abapGit repository pull, the status may show **Pulled with Errors** because Service Consumption Models and the SOAP Provider Model have not yet been created. After creating these artifacts, activate all inactive objects in package /DMO/SP_TKTFLIGHT and try to pull objects with Action **Add local object** again. Repeat these steps until
- Known Issues: * Uploading the same WDSL file twice will cause an error. Ensure that all file names, object names, and properties match this documentation.
- Known Issues: * Activation warnings for unsupported object types in abapGit (e.g., AIFD, AIFI, SPRV, SPRX, SUSI, WEBI, SRVC) can be ignored.
- Known Issues: * Communication scenarios are not published automatically after import using abapGit → Publish locally.
- Known Issues: * If the connection of the communication arrangement for flight ticket cancellation confirmation is not successful, update the logical port by updating the user and password. To do this, in the server system call transaction **SOAMANAGER**, search for the consumer proxy, and edit the corresponding outbound logical port. Then save the communication 
- Known Issues: > ℹ️ Connectivity issues related to Cloud Connector configuration are tracked in SAP Note 3583377.
- Known Issues: For more information, see the Known Issues section in the SAP Help Portal documentation for this sample scenario.

## Evidence and provenance

- README: https://github.com/SAP-samples/abap-platform-refscen-flight-soap-client/blob/main/README.md
- README SHA: 25dd103151642ad2cb33943b32f8280e05e5f635
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 894304c781019e94fed9148eeef61c0ce985989bbbab045027c269d705514467

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
