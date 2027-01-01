# Azure/agw-pep-custom-names

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/agw-pep-custom-names
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:38:52+00:00

## Project purpose

> All backend pools are configured with the service FQDN.

## Why this project is used

Azure Application Gateway: Private Endpoint Custom Name Solution Reference Architecture and Tests

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, C#, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-core, azure-core-amqp, azure-identity, azure-messaging-eventhubs, demo, maven-clean-plugin, maven-compiler-plugin, maven-deploy-plugin, maven-install-plugin, maven-jar-plugin, maven-project-info-reports-plugin, maven-resources-plugin, maven-site-plugin, maven-surefire-plugin
- Build/package tools: Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/java/src/main/java/com/sample/App.java, samples/python/connectPostgreSQL.py, samples/python/sendEventHubs.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/agw-pep-custom-names/blob/main/README.md
- README SHA: 44f564b72f81470f6880df6a0489b15f12ebda6c
- Manifests: tests/Dockerfile, samples/java/pom.xml, modules/bind_dns/bind/Dockerfile
- Sampled source files: samples/java/src/main/java/com/sample/App.java, samples/python/connectPostgreSQL.py, samples/python/sendEventHubs.py
- Git tree state: captured
- Evidence fingerprint: 50582596aa89ef11b4c312374366040bd9d809ac6ee97e63a646a6e0465e4296

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
