# aws/aws-encryption-sdk-java

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-encryption-sdk-java
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T08:57:31+00:00

## Project purpose

The AWS Encryption SDK enables secure client-side encryption. It uses cryptography best practices to protect your data and protect the encryption keys that protect your data. Each data object is protected with a unique data encryption key, and the data encryption key is protected with a key encryption key called a *wrapping key* or *master key*. The encryption method returns a single, portable encrypted message that contains the encrypted data and the encrypted data key, so you don't need to keep track of the data encryption keys for your data. You can use KMS keys in AWS Key Management Service (AWS KMS) as wrapping keys. The AWS Encryption SDK also provides APIs to define and use encryption keys from other key providers.

## Why this project is used

AWS Encryption SDK

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Makefile, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: TestAwsCryptographicMaterialProviders, aws-cryptographic-material-providers, aws-encryption-sdk-java, aws-java-sdk-kms, bcprov-jdk18on, bom, build-helper-maven-plugin, central-publishing-maven-plugin, commons-io, commons-lang3, fmt-maven-plugin, hamcrest-all, jacoco-maven-plugin, junit-jupiter-api, junit-vintage-engine, kms, maven-compiler-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-surefire-plugin, mockito-core, spotbugs-annotations, validate-consumer
- Build/package tools: Gradle Kotlin build file, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: codebuild/ci/validate-consumer/src/main/java/validate/EsdkSmokeTest.java, src/main/java/com/amazonaws/encryptionsdk/AwsCrypto.java, src/main/java/com/amazonaws/encryptionsdk/caching/CachingCryptoMaterialsManager.java, src/main/java/com/amazonaws/encryptionsdk/caching/CryptoMaterialsCache.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-encryption-sdk-java/blob/master/README.md
- README SHA: 0955c2292ceabda42ff18c66b1c16bd816a94c9e
- Manifests: pom.xml, test-server/Makefile, test-server/server/build.gradle.kts, codebuild/ci/validate-consumer/pom.xml
- Sampled source files: codebuild/ci/validate-consumer/src/main/java/validate/EsdkSmokeTest.java, src/main/java/com/amazonaws/encryptionsdk/AwsCrypto.java, src/main/java/com/amazonaws/encryptionsdk/caching/CachingCryptoMaterialsManager.java, src/main/java/com/amazonaws/encryptionsdk/caching/CryptoMaterialsCache.java
- Git tree state: captured
- Evidence fingerprint: f770d459b42d57fd4bcce4c2356cef3258693bee42a70fc365e75f50069d4f9d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
