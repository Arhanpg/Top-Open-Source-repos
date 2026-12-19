# SAP/project-foxhound-zap-addon

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/project-foxhound-zap-addon
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:58:24+00:00

## Project purpose

An addon to integrate Project Foxhound with the Zed Attack Proxy (ZAP), enabling precision detection of client-side injection vulnerabilities during dynamic testing.

## Why this project is used

An addon to integrate Project Foxhound with the Zed Attack Proxy (ZAP), enabling precision detection of client-side injection vulnerabilities during dynamic testing.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/org/zaproxy/zap/extension/foxhound/alerts/FoxhoundAlertHelper.java, src/main/java/org/zaproxy/zap/extension/foxhound/alerts/FoxhoundBaseCheck.java, src/main/java/org/zaproxy/zap/extension/foxhound/alerts/FoxhoundCsrfCheck.java, src/main/java/org/zaproxy/zap/extension/foxhound/alerts/FoxhoundStoredXssCheck.java

## Setup and usage

- Installation: The build stage will produce a zap addon file in the build/zapAddOn/bin directory.
- Installation: This file can be installed by opening ZAP:
- Installation: File -> Load Add-on File -> Choose ZAP file

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/project-foxhound-zap-addon/blob/main/README.md
- README SHA: 466d409b02813ed20985cfc672985196782d0a89
- Manifests: build.gradle.kts
- Sampled source files: src/main/java/org/zaproxy/zap/extension/foxhound/alerts/FoxhoundAlertHelper.java, src/main/java/org/zaproxy/zap/extension/foxhound/alerts/FoxhoundBaseCheck.java, src/main/java/org/zaproxy/zap/extension/foxhound/alerts/FoxhoundCsrfCheck.java, src/main/java/org/zaproxy/zap/extension/foxhound/alerts/FoxhoundStoredXssCheck.java
- Git tree state: captured
- Evidence fingerprint: df1cf18eb03e36bd925752206a8d40ca717ad5a0b138deabf100b927a181dd3a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
