# aws-cloudformation/cloudformation-cli-java-plugin

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/cloudformation-cli-java-plugin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T16:00:36+00:00

## Project purpose

The CloudFormation CLI (cfn) allows you to author your own resource providers that can be used by CloudFormation.

## Why this project is used

The CloudFormation Provider Development Toolkit Java Plugin allows you to autogenerate java code based on an input schema.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: annotations, apache-client, assertj-core, aws-cloudformation-resource-schema, aws-cloudformation-rpdk-java-plugin, aws-encryption-sdk-java, aws-java-sdk-cloudformation, aws-java-sdk-core, aws-java-sdk-kms, aws-java-sdk-sts, aws-lambda-java-core, aws-lambda-java-log4j2, bom, build-helper-maven-plugin, checkstyle, cloudformation, cloudwatch, cloudwatchevents, cloudwatchlogs, commons-codec, commons-collections4, commons-io, commons-lang3, exec-maven-plugin, guava, jackson-databind, jackson-dataformat-cbor, jackson-datatype-jsr310, jackson-modules-java8, jacoco-maven-plugin, json, junit, junit-jupiter, kendra, log4j-api, log4j-core, log4j-slf4j-impl, lombok, maven-checkstyle-plugin, maven-compiler-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-resources-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, maven-war-plugin, mockito-core, mockito-junit-jupiter, nexus-staging-maven-plugin, s3, sdk-core, spotbugs-maven-plugin, spotless-maven-plugin, utils, {{ artifact_id }}
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/software/amazon/cloudformation/AbstractWrapper.java, src/main/java/software/amazon/cloudformation/Action.java, src/main/java/software/amazon/cloudformation/encryption/Cipher.java, src/main/java/software/amazon/cloudformation/encryption/KMSCipher.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/cloudformation-cli-java-plugin/blob/master/README.md
- README SHA: dedf980733d7076e9dfe2876bea1682d732d311a
- Manifests: pom.xml, setup.py, python/rpdk/java/templates/init/shared/pom.xml
- Sampled source files: src/main/java/software/amazon/cloudformation/AbstractWrapper.java, src/main/java/software/amazon/cloudformation/Action.java, src/main/java/software/amazon/cloudformation/encryption/Cipher.java, src/main/java/software/amazon/cloudformation/encryption/KMSCipher.java
- Git tree state: captured
- Evidence fingerprint: 6e966a76b819196dea5be0b6c7462cb8df99b142ac9c14115b745746bc5c9cc5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
