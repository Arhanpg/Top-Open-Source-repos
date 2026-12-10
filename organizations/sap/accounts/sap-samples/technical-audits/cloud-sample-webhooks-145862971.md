# SAP-samples/cloud-sample-webhooks

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/cloud-sample-webhooks
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T12:58:42+00:00

## Project purpose

The cloud to on-premise project helps you configure a connection so that you can receive your alerts locally. This project contains two servlets, one used for the webhook functionality that is uploaded on the cloud, and another for the on-premise processing of the received alerts. For the connection between SAP BTP, Neo environment and the on-premise backend system, you need to configure a cloud connector and a destination.

## Why this project is used

Webhooks functionality to send SAP Cloud Platform (now SAP BTP) alerts to an on-premise system.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: httpclient, httpcore, javax.servlet-api, log4j, maven-compiler-plugin, maven-war-plugin, neo-java-web-api, webhooks.cloud.to.onpremise
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/sap/cloud/samples/web/hooks/http/BackendSystemClient.java, src/main/java/com/sap/cloud/samples/web/hooks/http/SCCHttpClient.java, src/main/java/com/sap/cloud/samples/web/hooks/web/BackendSystemServlet.java, src/main/java/com/sap/cloud/samples/web/hooks/web/WebHookServlet.java

## Setup and usage

- Download and Installation: Download the project as a ZIP file and then extract it into a local folder. Finally, import the folder into Eclipse as a Maven project. See Tutorial: Receive Alerts in Your On-Premise System Using Java Web Tomcat 9.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/cloud-sample-webhooks/blob/main/README.md
- README SHA: 2fc383f0463ff2ab7271eb54d24a64384c462466
- Manifests: pom.xml
- Sampled source files: src/main/java/com/sap/cloud/samples/web/hooks/http/BackendSystemClient.java, src/main/java/com/sap/cloud/samples/web/hooks/http/SCCHttpClient.java, src/main/java/com/sap/cloud/samples/web/hooks/web/BackendSystemServlet.java, src/main/java/com/sap/cloud/samples/web/hooks/web/WebHookServlet.java
- Git tree state: captured
- Evidence fingerprint: fb8cd68106337a36cc96b136a3b9799163bee11b3f258433e6fc71a35a3a4e75

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
