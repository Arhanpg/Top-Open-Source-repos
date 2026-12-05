# aws/amazon-neptune-sparql-java-sigv4

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-neptune-sparql-java-sigv4
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:11:42+00:00

## Project purpose

A SPARQL client for Amazon Neptune that includes AWS Signature Version 4 signing. Implemented as an RDF4J repository and Jena HTTP Client. This library relies on amazon-neptune-sigv4-signer.

## Why this project is used

A SPARQL client for Amazon Neptune that includes AWS Signature Version 4 signing. Implemented as an RDF4J repository.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-neptune-sigv4-signer, amazon-neptune-sparql-java-sigv4, auth, central-publishing-maven-plugin, httpclient5, jackson-core, jackson-databind, jackson-dataformat-cbor, jena-arq, jena-rdfconnection, junit-jupiter, maven-compiler-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, rdf4j-repository-sparql, regions, slf4j-simple
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/neptune/client/jena/AwsSigningHttpClient.java, src/main/java/com/amazonaws/neptune/client/jena/NeptuneJenaSigV4Example.java, src/main/java/com/amazonaws/neptune/client/rdf4j/NeptuneRdf4JSigV4Example.java, src/main/java/com/amazonaws/neptune/client/rdf4j/NeptuneSparqlRepository.java

## Setup and usage

- Usage: Version 5.0.0 of this library requires **AWS SDK for Java v2** credentials (software.amazon.awssdk.auth.credentials.AwsCredentialsProvider). Use DefaultCredentialsProvider.create() or any other SDK v2 credentials provider.
- Usage: For example usage refer to:
- Usage: - NeptuneJenaSigV4Example.java
- Usage: - NeptuneRdf4JSigV4Example.java
- Usage: For the official Amazon Neptune page refer to: https://aws.amazon.com/neptune

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-neptune-sparql-java-sigv4/blob/master/README.md
- README SHA: 57afd233a6ddbb38dbb6e52f223f63e1e9fa054f
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/neptune/client/jena/AwsSigningHttpClient.java, src/main/java/com/amazonaws/neptune/client/jena/NeptuneJenaSigV4Example.java, src/main/java/com/amazonaws/neptune/client/rdf4j/NeptuneRdf4JSigV4Example.java, src/main/java/com/amazonaws/neptune/client/rdf4j/NeptuneSparqlRepository.java
- Git tree state: captured
- Evidence fingerprint: 0adaf7218292935471e3de2ba14886cb2b7445141a1667a47127d7b855a6894d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
