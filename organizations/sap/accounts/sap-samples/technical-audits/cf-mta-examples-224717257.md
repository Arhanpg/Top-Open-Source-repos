# SAP-samples/cf-mta-examples

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/cf-mta-examples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T08:00:24+00:00

## Project purpose

image:https://api.reuse.software/badge/github.com/SAP-samples/cf-mta-examples["REUSE status", link="https://api.reuse.software/info/github.com/SAP-samples/cf-mta-examples"]

## Why this project is used

The repository contains multitarget application (MTA) examples for SAP BTP, Cloud Foundry environment. Examples demonstrate how to achieve different goals using MTAs and show the capabilities of MTA deployment service in the Cloud Foundry environment.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: hello-router, jakarta.servlet-api, maven-compiler-plugin, maven-war-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: blue-green-deploy-legacy/hello-blue/backend/src/main/java/backend/Content.java, blue-green-deploy-legacy/hello-blue/router/src/main/java/router/Hello.java, blue-green-deploy-legacy/hello-green/backend/src/main/java/backend/Content.java, blue-green-deploy-legacy/hello-green/router/src/main/java/router/Hello.java

## Setup and usage

- Download and Installation: Clone the repository, following the link:https://help.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository[instructions].

## Limitations and caveats

- Limitations: Most examples are generic for link:https://github.com/cloudfoundry-incubator/multiapps-controller[MultiApps Controller] that is the standard MTA Deployment service for Cloud Foundry. Some, however are runnable only on SAP Business Technology Platform Cloud Foundry, because of speciffic service offerings or functionalities available only there.

## Evidence and provenance

- README: https://github.com/SAP-samples/cf-mta-examples/blob/main/README.adoc
- README SHA: 7b47fc5903ea3fb294ac04bdfd0e1f47104b54ff
- Manifests: blue-green-deploy-legacy/hello-blue/backend/pom.xml, blue-green-deploy-legacy/hello-blue/router/pom.xml, blue-green-deploy-legacy/hello-green/backend/pom.xml, blue-green-deploy-legacy/hello-green/router/pom.xml, blue-green-deploy-strategy/hello-blue/backend/pom.xml, blue-green-deploy-strategy/hello-blue/router/pom.xml
- Sampled source files: blue-green-deploy-legacy/hello-blue/backend/src/main/java/backend/Content.java, blue-green-deploy-legacy/hello-blue/router/src/main/java/router/Hello.java, blue-green-deploy-legacy/hello-green/backend/src/main/java/backend/Content.java, blue-green-deploy-legacy/hello-green/router/src/main/java/router/Hello.java
- Git tree state: captured
- Evidence fingerprint: bf9f6695275da2cdcf00d9b66a3ad67daa594bac26828a7b95b9a5f8a18a1e53

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
