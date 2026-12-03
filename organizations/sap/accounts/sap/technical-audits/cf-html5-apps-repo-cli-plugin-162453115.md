# SAP/cf-html5-apps-repo-cli-plugin

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/cf-html5-apps-repo-cli-plugin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:29:20+00:00

## Project purpose

https://sap.github.io/cf-html5-apps-repo-cli-plugin

## Why this project is used

Cloud Foundry CLI plugin to work with SAP Cloud HTML5 Applications Repository

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cache/memory.go, clients/create_service_instance.go, clients/create_service_instance_destination.go, clients/create_service_key.go

## Setup and usage

- Installation: If you want to __use__ the latest released version and don't want to modify it, you
- Installation: can install the plugin directly from the Cloud Foundry Community plugins repository:
- Installation: cf install-plugin -r CF-Community "html5-plugin"
- Installation: Alternatively, you can install latest release from GitHub Releases with one of the following commands, depending on you operational system:
- Usage: The CF HTML5 Applications Repository CLI Plugin supports the following commands:

## Limitations and caveats

- Limitations: Currently, you can't use the CF HTML5 Applications Repository CLI Plugin with
- Limitations: global -v flag due to limitations of cf curl that is used internally

## Evidence and provenance

- README: https://github.com/SAP/cf-html5-apps-repo-cli-plugin/blob/master/README.md
- README SHA: a7f08b38356539194746cd11fb1f61bf43bedd26
- Manifests: Makefile
- Sampled source files: cache/memory.go, clients/create_service_instance.go, clients/create_service_instance_destination.go, clients/create_service_key.go
- Git tree state: captured
- Evidence fingerprint: 10ef46edcec97340283d2ffc4b84f0a9b8f3890a24a9cbfc4ac28fb0bfaba21a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
