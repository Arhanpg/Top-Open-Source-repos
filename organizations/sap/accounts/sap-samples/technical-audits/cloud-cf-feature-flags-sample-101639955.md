# SAP-samples/cloud-cf-feature-flags-sample

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/cloud-cf-feature-flags-sample
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T04:00:04+00:00

## Project purpose

Feature Flags service Demo Application is a simple Spring Boot application that consumes the Feature Flags service on SAP BTP, Cloud Foundry environment. It implements a feature toggle (evaluation call to the Feature Flags service) and exposes this feature toggle through a Web user interface.

## Why this project is used

A sample application that demonstrates the consumption of Feature Flags service on SAP Cloud Platform, Cloud Foundry environment

## Core features

- For a productive account, run:: For a productive account, run:
  - Evidence: README.md#3.2 Create a Service Instance of Feature Flags
- For a trial account, run:: For a trial account, run:
  - Evidence: README.md#3.2 Create a Service Instance of Feature Flags
- Log in to your Cloud Foundry landscape. (The eu20 region is just an example.) Run:: Log in to your Cloud Foundry landscape. (The eu20 region is just an example.) Run:
  - Evidence: README.md#4. Deploy feature-flags-demo on SAP BTP
- Choose your subaccount (org) and space.: Choose your subaccount (org) and space.
  - Evidence: README.md#4. Deploy feature-flags-demo on SAP BTP
- Deploy the application. Run:: Deploy the application. Run:
  - Evidence: README.md#4. Deploy feature-flags-demo on SAP BTP
- Go to the SAP BTP cockpit.: Go to the SAP BTP cockpit.
  - Evidence: README.md#Accessing the Feature Flags Dashboard
- Navigate to your subaccount.: Navigate to your subaccount.
  - Evidence: README.md#Accessing the Feature Flags Dashboard
- Create a subscription to **Feature Flags Dashboard**. To do that, create an instance of the Feature Flags service, with plan dashboard.: Create a subscription to **Feature Flags Dashboard**. To do that, create an instance of the Feature Flags service, with plan dashboard.
  - Evidence: README.md#Accessing the Feature Flags Dashboard
- Access **Feature Flags Dashboard** from the list of subscribed applications.: Access **Feature Flags Dashboard** from the list of subscribed applications.
  - Evidence: README.md#Accessing the Feature Flags Dashboard
- Select the service instance you are currently working with.: Select the service instance you are currently working with.
  - Evidence: README.md#Accessing the Feature Flags Dashboard
- Open the demo application as described here.: Open the demo application as described here.
  - Evidence: README.md#5. Evaluate a Missing Feature Flag
- Enter a feature flag with a random name, for example my-boolean-flag.: Enter a feature flag with a random name, for example my-boolean-flag.
  - Evidence: README.md#5. Evaluate a Missing Feature Flag
- Choose **Evaluate**.: Choose **Evaluate**.
  - Evidence: README.md#5. Evaluate a Missing Feature Flag
- The result should state that a feature flag with this name is missing.: The result should state that a feature flag with this name is missing.
  - Evidence: README.md#5. Evaluate a Missing Feature Flag
- Open the Feature Flags Dashboard as described here.: Open the Feature Flags Dashboard as described here.
  - Evidence: README.md#6. Create a New Boolean Feature Flag

## Technology stack

- Languages: Java, HTML, JavaScript, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: feature-flags-demo, gson, spring-boot-devtools, spring-boot-maven-plugin, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-thymeleaf, spring-boot-starter-web, thymeleaf-layout-dialect
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/resources/static/js/index.js, src/main/java/com/sap/cloud/service/flags/demo/config/CloudConfig.java, src/main/java/com/sap/cloud/service/flags/demo/config/OAuthTokenProvider.java, src/main/java/com/sap/cloud/service/flags/demo/config/SecurityHeadersFilter.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/cloud-cf-feature-flags-sample/blob/main/README.md
- README SHA: d7f84fbd219c6639e74b8012cd777dfb1c9e4c5a
- Manifests: pom.xml
- Sampled source files: src/main/resources/static/js/index.js, src/main/java/com/sap/cloud/service/flags/demo/config/CloudConfig.java, src/main/java/com/sap/cloud/service/flags/demo/config/OAuthTokenProvider.java, src/main/java/com/sap/cloud/service/flags/demo/config/SecurityHeadersFilter.java
- Git tree state: captured
- Evidence fingerprint: d3b469969b45e832d0be84c9462947c32dfd2c92bf8de8952158a108ab25204f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
