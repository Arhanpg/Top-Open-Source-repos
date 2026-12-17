# SAP-samples/integration-suite-partner-directory-accelerator-for-pipeline-concept

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/integration-suite-partner-directory-accelerator-for-pipeline-concept
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:18:42+00:00

## Project purpose

This tool supports the Pipeline for Cloud Integration (formerly Pipeline Concept), which helps customers to migrate from their on-premise Process Integration / Process Orchestration systems to the cloud-based SAP Integration Suite. The Pipeline relies on the Partner Directory, which contains configuration on message processing behavior, and dynamically reads the Partner Directory content at runtime.

## Why this project is used

Accelerator for creation and maintenance of content in the Partner Directory which is needed for the Pipeline Concept, including XSLT generation and replication of content in different tenants of a landscape.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, FreeMarker, Batchfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: PartnerDirectoryAcceleratorUI, Saxon-HE, commons-codec, dom4j, freemarker, json, junit, log4j-api, log4j-core, maven-assembly-plugin, maven-compiler-plugin, maven-surefire-plugin, mockito-core, rsyntaxtextarea
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/org/example/Main.java, src/main/java/org/example/api/HttpRequestHandler.java, src/main/java/org/example/api/JsonApiHandler.java, src/main/java/org/example/exceptions/DefaultReceiverMissingException.java

## Setup and usage

- Download and Installation: Please download the latest version of the tool from the releases section.
- Download and Installation: The runnable file is called PartnerDirectoryAcceleratorUI-1.1-jar-with-dependencies.jar. Additionally, there is a start script called start.bat / start.sh. Download these files to your local device, locate them in the same folder and open this folder in the terminal.
- Download and Installation: Depending on your operating system, run one of the following commands from the terminal or command prompt:
- Usage of the Tool: To ensure you always see the latest data, this tool sends HTTP requests each time a new page is displayed or another tab is selected. Therefore, depending on your network connection and the number of Partner Directory entries in your tenant, you might need to be a bit patient...
- Usage of the Tool: The following images show the tool with sample scenarios available in a GitHub repository by Alexander Bundschuh.

## Limitations and caveats

- Error when configuring API: (certificate_unknown) PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target: This error can occur when you try to send the initial HTTP request but a certificate is missing. To resolve the error, you need to import the SSL certificate of the SAP Integration Suite into the local JRE keystore. To do so, download the certificate from SAP Integration Suite URL and store it on your local device. Then, import the certificate into
- Known Issues: Currently, there are some limits which the tool is not capable of:
- Known Issues: * Individual binary parameters still cannot be deleted directly from the UI. However, alternative partners can now be deleted from the Parameters Page, and a complete scenario of one Partner ID can also be deleted there including its related binary and string parameters.
- Known Issues: * The special case "Bypass Receiver Determination" (which uses a string parameter for receiver determination and an XSLT for interface determination) is not supported.
- Known Issues: * For the community extension Process Integration Pipeline Extension - Restart via Data Store, the restart job profiles are currently not supported. In contrast, the scenario-specific restart configuration settings (string parameters RetryDataStore, restartMode, and MaxDataStoreRetries) are supported.
- Known Issues: To find or to report an issue, please refer to section How to obtain support.

## Evidence and provenance

- README: https://github.com/SAP-samples/integration-suite-partner-directory-accelerator-for-pipeline-concept/blob/main/README.md
- README SHA: 1c5a0b924307a9d9292c86f0a0a640e92a099cf7
- Manifests: pom.xml
- Sampled source files: src/main/java/org/example/Main.java, src/main/java/org/example/api/HttpRequestHandler.java, src/main/java/org/example/api/JsonApiHandler.java, src/main/java/org/example/exceptions/DefaultReceiverMissingException.java
- Git tree state: captured
- Evidence fingerprint: 921dacb02194d0c81e3fd89ed65bfb93d2ee6fde3770ce4a6eb5a042190fdb68

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
