# aws/amazon-neptune-sigv4-signer

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-neptune-sigv4-signer
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:07:50+00:00

## Project purpose

A library for sending AWS Signature Version 4 signed requests over HTTP to Amazon Neptune. This package provides signers that can be used with various implementations of HttpRequests:

## Why this project is used

A library for Amazon Neptune that enables AWS Signature Version 4 signing for HTTP using Netty.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-neptune-sigv4-signer, auth, central-publishing-maven-plugin, commons-io, http-auth-aws, httpclient, httpclient5, junit, maven-compiler-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, netty-all, utils
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/neptune/auth/NeptuneApacheHttpSigV4Signer.java, src/main/java/com/amazonaws/neptune/auth/NeptuneJavaHttpSigV4Signer.java, src/main/java/com/amazonaws/neptune/auth/NeptuneNettyHttpSigV4Signer.java, src/main/java/com/amazonaws/neptune/auth/NeptuneRequestMetadataSigV4Signer.java

## Setup and usage

- Usage: This library requires **AWS SDK for Java v2** credentials. Use any AwsCredentialsProvider implementation from the SDK v2 auth module.
- Usage: import software.amazon.awssdk.auth.credentials.DefaultCredentialsProvider;
- Usage: import com.amazonaws.neptune.auth.NeptuneJavaHttpSigV4Signer;
- Usage: NeptuneJavaHttpSigV4Signer signer = new NeptuneJavaHttpSigV4Signer(
- Usage: DefaultCredentialsProvider.create());
- Usage: // Sign a java.net.http request
- Usage: HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
- Usage: .uri(URI.create("https://your-neptune-endpoint:8182/sparql?query=..."))

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-neptune-sigv4-signer/blob/master/README.md
- README SHA: 4f3b1d796dadc25ee818724c15694c9c4f6f838e
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/neptune/auth/NeptuneApacheHttpSigV4Signer.java, src/main/java/com/amazonaws/neptune/auth/NeptuneJavaHttpSigV4Signer.java, src/main/java/com/amazonaws/neptune/auth/NeptuneNettyHttpSigV4Signer.java, src/main/java/com/amazonaws/neptune/auth/NeptuneRequestMetadataSigV4Signer.java
- Git tree state: captured
- Evidence fingerprint: e9f01a34c0ab79a3821dc442a67f63e428606f177caaaa967e37395cd29a4cad

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
