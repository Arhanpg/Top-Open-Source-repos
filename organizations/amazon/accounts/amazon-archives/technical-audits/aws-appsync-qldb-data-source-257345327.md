# amazon-archives/aws-appsync-qldb-data-source

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-appsync-qldb-data-source
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:00:10+00:00

## Project purpose

Amazon QLDB is a purpose-built database for use cases that require an authoritative data source. QLDB maintains a complete, immutable history of all changes committed to the database (referred to as a "ledger"). QLDB fits well in finance, eCommerce, inventory, government, and numerous other applications.

## Why this project is used

Building a GraphQL interface to Amazon QLDB with AWS AppSync

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Java
- Frameworks/libraries: Unknown / not established
- Dependency names: QLDBIntegration, amazon-qldb-driver-java, aws-lambda-java-core, crhelper, ion-java, jackson-dataformat-ion, jaxb-api, jmespath-jackson, junit, lambda-logging, lombok, maven-shade-plugin, pyqldb
- Build/package tools: Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: LoadSampleDataResource/lib/connect_to_ledger.py, LoadSampleDataResource/lib/constants.py, LoadSampleDataResource/lib/sample_data.py, QLDBIntegrationFunction/src/main/java/qldb/App.java

## Setup and usage

- Getting Started: To get started with aws-appsync-qldb-sample:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-appsync-qldb-data-source/blob/master/README.md
- README SHA: 65c5f32ff4ade40db6e87a0af0710c5230c5c075
- Manifests: LoadSampleDataResource/requirements.txt, QLDBIntegrationFunction/pom.xml
- Sampled source files: LoadSampleDataResource/lib/connect_to_ledger.py, LoadSampleDataResource/lib/constants.py, LoadSampleDataResource/lib/sample_data.py, QLDBIntegrationFunction/src/main/java/qldb/App.java
- Git tree state: captured
- Evidence fingerprint: e9ce8772300ea7483125f2d1898ddaa7edcee1cfb520ad7ad35e6121af4f9efc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
