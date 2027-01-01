# aws/neptune-export

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/neptune-export
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:20:59+00:00

## Project purpose

Exports Amazon Neptune property graph data to CSV or JSON, or RDF graph data to Turtle.

## Why this project is used

Exports Amazon Neptune property graph data to CSV or JSON, or RDF graph data to Turtle.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: airline, amazon-kinesis-producer, amazon-neptune-gremlin-java-sigv4, amazon-neptune-sigv4-signer, amazon-neptune-sparql-java-sigv4, apache-rat-plugin, attribution-maven-plugin, aws-crt-client, aws-lambda-java-core, commons-beanutils, commons-compress, commons-configuration2, commons-csv, commons-io, commons-lang3, commons-text, commons-validator, dependency-check-maven, git-commit-id-maven-plugin, gremlin-core, gremlin-driver, gremlin-groovy, jackson-databind, jackson-dataformat-cbor, jacoco-maven-plugin, jakarta.xml.bind-api, janusgraph-driver, jaxb-api, jcl-over-slf4j, json-compare, junit, kinesis, license-maven-plugin, maven-clean-plugin, maven-compiler-plugin, maven-deploy-plugin, maven-failsafe-plugin, maven-install-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-resources-plugin, maven-shade-plugin, maven-site-plugin, maven-source-plugin, maven-surefire-plugin, mockito-inline, neptune, neptune-export, netty-all, okio-fakefilesystem, plexus-utils, protobuf-java, rdf4j-queryresultio-sparqljson, rdf4j-repository-sail, rdf4j-repository-sparql, rdf4j-rio-nquads, rdf4j-rio-turtle, rdf4j-sail-memory, s3, s3-transfer-manager, sdk-core, slf4j-api, slf4j-simple, sts, system-rules, tinkergraph-gremlin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/services/neptune/AddClone.java, src/main/java/com/amazonaws/services/neptune/auth/HandshakeRequestConfig.java, src/main/java/com/amazonaws/services/neptune/auth/LBAwareAwsSigV4ClientHandshaker.java, src/main/java/com/amazonaws/services/neptune/cli/AbstractTargetModule.java

## Setup and usage

- Usage: - export-pg-from-config
- Usage: - export-pg-from-queries
- Standalone usage: _neptune-export_ is also runnable as an adhoc command. See prerequisites.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/neptune-export/blob/develop/README.md
- README SHA: c3be579da0d69c3e46f95a7557d15d89572aff94
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/services/neptune/AddClone.java, src/main/java/com/amazonaws/services/neptune/auth/HandshakeRequestConfig.java, src/main/java/com/amazonaws/services/neptune/auth/LBAwareAwsSigV4ClientHandshaker.java, src/main/java/com/amazonaws/services/neptune/cli/AbstractTargetModule.java
- Git tree state: captured
- Evidence fingerprint: 4bda8cd6457d71dbd576bd5ed040eb4967968a6783e9e59b245aabf76a04b4ec

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
