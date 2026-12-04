# aws/amazon-neptune-gremlin-java-sigv4

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-neptune-gremlin-java-sigv4
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T13:03:05+00:00

## Project purpose

**This library is deprecated and no longer needed.** It was built in 2018 to work around a limitation in Apache TinkerPop's Gremlin Java driver: there was no public extension point for injecting custom (e.g. SigV4-signed) headers into the WebSocket handshake, so this package shipped a custom Channelizer and WebSocketClientHandshaker to do it.

## Why this project is used

A Gremlin client for Amazon Neptune that includes AWS Signature Version 4 signing.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-neptune-gremlin-java-sigv4, amazon-neptune-sigv4-signer, auth, aws-java-sdk-core, commons-cli, gremlin-driver, http-auth-aws, jackson-databind, jackson-dataformat-cbor, junit, lombok, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, nexus-staging-maven-plugin, slf4j-api, utils
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazon/neptune/gremlin/driver/example/NeptuneGremlinSigV4Example.java, src/main/java/com/amazon/neptune/gremlin/driver/example/package-info.java, src/main/java/com/amazon/neptune/gremlin/driver/exception/package-info.java, src/main/java/com/amazon/neptune/gremlin/driver/exception/SigV4PropertiesNotFoundException.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-neptune-gremlin-java-sigv4/blob/master/README.md
- README SHA: 40030baf8a080ec12212bcd0fe2324516ebdcaf9
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazon/neptune/gremlin/driver/example/NeptuneGremlinSigV4Example.java, src/main/java/com/amazon/neptune/gremlin/driver/example/package-info.java, src/main/java/com/amazon/neptune/gremlin/driver/exception/package-info.java, src/main/java/com/amazon/neptune/gremlin/driver/exception/SigV4PropertiesNotFoundException.java
- Git tree state: captured
- Evidence fingerprint: 4ad7797d8b3d7f391b1ce85d88916d2a22ffc20170a4cdc4a44b076c94a8a911

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
