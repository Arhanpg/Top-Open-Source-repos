# SAP/sap-build-forms-extension

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/sap-build-forms-extension
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:21:03+00:00

## Project purpose

SAP Build Forms Extension is a framework for extended forms in SAP's Build Process Automation. It is a hybrid Maven/Node.js monorepo: Java Spring Boot modules provide the backend framework, and React/TypeScript frontend with UI5 apps are built separately and embedded as static assets into the Java modules.

## Why this project is used

This repository provides a framework for extended forms for SAP's build process automation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, TypeScript, JavaScript, FreeMarker, HTML, Makefile, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: cockpit, core, forms, lombok, maven-compiler-plugin, p13n
- Build/package tools: npm-compatible manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: frontends/apps/framework/src/features/localstore/index.ts, frontends/apps/framework/src/features/valuehelps/index.ts, frontends/packages/commons/lib/index.ts, cockpit/framework/src/main/java/com/sap/bfx/cockpit/api/FrontendController.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions
- Security / Disclosure: at in our security policy
- Security / Disclosure: on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/sap-build-forms-extension/blob/main/README.md
- README SHA: 0bd33739c3f76598d0c3c6710b2bb257c3f5d152
- Manifests: Makefile, pom.xml, cockpit/pom.xml, core/pom.xml, frontends/package.json, p13n/pom.xml
- Sampled source files: frontends/apps/framework/src/features/localstore/index.ts, frontends/apps/framework/src/features/valuehelps/index.ts, frontends/packages/commons/lib/index.ts, cockpit/framework/src/main/java/com/sap/bfx/cockpit/api/FrontendController.java
- Git tree state: captured
- Evidence fingerprint: e24c56d5d63aaa186250a567b7f2bf7d1b679c171556b508b932ed629388314d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
