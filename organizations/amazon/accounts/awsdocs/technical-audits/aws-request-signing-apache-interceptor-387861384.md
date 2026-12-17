# awsdocs/aws-request-signing-apache-interceptor

- Company: Amazon
- Account: awsdocs
- Repository: https://github.com/awsdocs/aws-request-signing-apache-interceptor
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:31:53+00:00

## Project purpose

This repository has been archived and is no longer maintained. Proceed with caution.

## Why this project is used

This project provides an request signing interceptor for Amazon or AWS services making HttpRequests.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: auth, aws-request-signing-apache-interceptor, bom, httpclient, junit-bom, junit-jupiter-api, junit-jupiter-engine, maven-jar-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, versions-maven-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/io/github/acm19/aws/interceptor/http/AwsRequestSigningApacheInterceptor.java

## Setup and usage

- Usage: Aws4Signer signer = Aws4Signer.create();
- Usage: HttpRequestInterceptor interceptor = new AwsRequestSigningApacheInterceptor(serviceName, signer, credentialsProvider, AWS_REGION);
- Usage: .addInterceptorLast(interceptor)

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awsdocs/aws-request-signing-apache-interceptor/blob/main/README.md
- README SHA: e4772a4a0c55b4c81cabea3bb569f667205f4f0d
- Manifests: pom.xml
- Sampled source files: src/main/java/io/github/acm19/aws/interceptor/http/AwsRequestSigningApacheInterceptor.java
- Git tree state: captured
- Evidence fingerprint: 288d96db2f864015771efec41246b8a9702654e689a09e02c5cd0676fd25433b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
