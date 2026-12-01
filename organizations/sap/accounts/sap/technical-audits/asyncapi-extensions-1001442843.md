# SAP/asyncapi-extensions

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/asyncapi-extensions
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:41:23+00:00

## Project purpose

The document describes events that comply with the _CloudEvents specification for SAP ecosystem_ and additional SAP-specific extensions.

## Why this project is used

The AsyncAPI specification for SAP ecosystem describes events that comply with the CloudEvents specification for SAP ecosystem. The goal of this specification is to describe a standardized event catalog format that enables a central and uniform event publication and event discovery. This will be used e.g. by the SAP Business Accelerator Hub.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: markdown-link-check
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

- Event Catalog Compatibility, Versioning and Lifecycle: Event catalog documents MUST be treated with the same compatibility, versioning, and lifecycle requirements as API descriptions in general.
- Compatibility and Versioning: The version of the event catalog document MUST be incremented according to the semantic versioning changes of the events it includes. The following rules apply:
- Compatibility and Versioning: |Event Change|Impacts on the event catalog document|
- Compatibility and Versioning: |Patch version increment|Patch version increment|
- Compatibility and Versioning: |Minor version increment|Minor version increment|
- Compatibility and Versioning: |Major version increment (new event)|Minor version increment (+ new event in the catalog)|
- Compatibility and Versioning: |Event deprecated|Minor version increment|
- Compatibility and Versioning: |Event decommissioned|Major version increment|

## Evidence and provenance

- README: https://github.com/SAP/asyncapi-extensions/blob/main/README.md
- README SHA: 170d85f0b63f77ba2482505bef326df0363526d9
- Manifests: package.json
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: f2ba1723aafb3fa00221994a0c23934aaf63047be8b7f2f93227c814aebea79e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
