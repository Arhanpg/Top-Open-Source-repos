# cap-java/incidents-app

- Company: SAP
- Account: cap-java
- Repository: https://github.com/cap-java/incidents-app
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-26T07:01:24+00:00

## Project purpose

Incident Management is a reference sample application for SAP Cloud Application Programming Model (CAP) and the SAP BTP Developer Guide. It demonstrates how an application-support team can create and process incidents on behalf of registered customers.

## Why this project is used

Use this application as a learning/reference project for CAP development patterns and as a concrete starting point for an incident-management workflow using the Java CAP stack.

## Core features

- **Incident workflow:** application-support team members can create and process customer incidents.
- **Customer/incident domain model:** the repository includes a domain model for registered customers and their incidents.
- **CAP service layer:** the sample exposes CAP services and the local CAP landing page lists service/UI endpoints.
- **Web UI:** the incident application is served at `/incidents/webapp`.
- **Local development:** Maven compile and `mvn cds:watch` commands are documented to build/run the sample.
- **Deployment guidance:** the README links to SAP BTP Developer Guidelines for deployment.

This is a reference/sample application; production readiness or deployed operational status is not established by the README.

## Technology stack

- Languages: Java, CAP CDS, JavaScript and HTML; Dockerfile configuration is present.
- Frameworks/libraries: SAP Cloud Application Programming Model (CAP), Spring Boot, SAP UI5 tooling and OData V4 adapter dependencies are evidenced in manifests.
- Dependencies: Maven manifests include CAP Java starters and Spring Boot starters; package manifests include UI5 tooling.
- Build/package tools: Maven, npm-compatible manifests and Docker
- Runtimes: Java/Spring Boot application runtime with CAP development tooling
- Databases/storage: H2 and SAP HANA-related `hdb` package names appear in manifest evidence; active backend selection is configuration-dependent
- Infrastructure: SAP BTP deployment guidance is linked; no live deployment was audited
- Platforms: Local development and documented SAP BTP deployment route

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: srv/src/main/java/customer/incident_management/Application.java, app/incidents/webapp/Component.js, srv/src/main/java/customer/incident_management/handler/ProcessorServiceHandler.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/cap-java/incidents-app/blob/main/README.md
- README SHA: 080831f591c380cb41150cf1a02512fe393d40d3
- Manifests: package.json, pom.xml, .devcontainer/Dockerfile, db/package.json, srv/pom.xml, app/incidents/package.json
- Sampled source files: srv/src/main/java/customer/incident_management/Application.java, app/incidents/webapp/Component.js, srv/src/main/java/customer/incident_management/handler/ProcessorServiceHandler.java
- Git tree state: captured
- Evidence fingerprint: da6fab72ff8719208e8d35aa4c5e8e1fc9cc7f21710706a320418f3e792e10e1

## Unverified / unknown

- README-backed feature summaries have been added; complete source-code behaviour has not been exhaustively reviewed.
- Build, runtime, deployment and security testing were not performed; unestablished stack categories remain unknown.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
