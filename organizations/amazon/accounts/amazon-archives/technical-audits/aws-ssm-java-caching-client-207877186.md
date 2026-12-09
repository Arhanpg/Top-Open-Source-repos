# amazon-archives/aws-ssm-java-caching-client

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-ssm-java-caching-client
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:23:31+00:00

## Project purpose

aws-ssm-java-caching-client is a Java client-side caching library for AWS Systems Manager Parameter Store. Note, this client wraps the Java SDK V2 version of the AWS SSM client.

## Why this project is used

A Java client-side caching library for AWS Systems Manager Parameter Store.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, aws-ssm-java-caching-client, bom, coveralls-maven-plugin, jacoco-maven-plugin, junit, log4j-api, log4j-core, log4j-slf4j-impl, lombok, maven-compiler-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, mockito-core, nexus-staging-maven-plugin, slf4j-api, ssm
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/software/amazon/serverless/ssmcachingclient/SsmParameterCachingClient.java

## Setup and usage

- Basic Usage: The following example creates a basic caching client that will load and cache individual SSM Parameters on demand. In this example, the time-to-live of the cached Parameter values is set to 1 minute.
- Basic Usage: SsmClient ssm = SsmClient.create();
- Basic Usage: // cache parameter values for 1 minute before reloading them from SSM
- Basic Usage: SsmParameterCachingClient client = new SsmParameterCachingClient(ssm, Duration.ofMinutes(1));
- Basic Usage: // simple string parameter
- Basic Usage: String stringParameter = client.getAsString("string_param");
- Basic Usage: // SecureString parameters are decrypted on load
- Basic Usage: String secureStringParameter = client.getAsString("secure_string_param");

## Limitations and caveats

- Security Considerations: AWS SSM Parameter Store allows storing SecureString parameters, which are encrypted within AWS SSM. The caching client calls SSM with decryption enabled, meaning the decrypted values will be stored in-memory in plain text. The library does not log decrypted values.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-ssm-java-caching-client/blob/master/README.md
- README SHA: f56c4ff5ce44795bd438ef6542d942d35c2f3f88
- Manifests: pom.xml
- Sampled source files: src/main/java/software/amazon/serverless/ssmcachingclient/SsmParameterCachingClient.java
- Git tree state: captured
- Evidence fingerprint: 6b227c1fcb756687c2786653e474ef8a12a71db65bfef09bfb3fafd2c51fb933

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
