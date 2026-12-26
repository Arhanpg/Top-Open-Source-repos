# awslabs/aws-marketplace-catalog-api-shapes-for-java

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-marketplace-catalog-api-shapes-for-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:26:44+00:00

## Project purpose

AWS Marketplace Catalog API Shape Library for Java contains a collection of change type and entity type shapes used in AWS Marketplace Catalog API, modeled using Java objects. You can use this library to serialize to, and deserialize from the JSON payloads needed to programmatically call Catalog API.

## Why this project is used

AWS Marketplace Catalog API Shape Library for Java contains a collection of change type and entity type shapes used in AWS Marketplace Catalog API, modeled using Java objects. You can use this library to serialize to, and deserialize from the JSON payloads needed to programmatically call Catalog API.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/services/marketplacecatalog/model/amiproduct_1_0/changetypes/AccessEndpointUrl.java, src/main/java/com/amazonaws/services/marketplacecatalog/model/amiproduct_1_0/changetypes/AddAmiDeliveryOptionDetails.java, src/main/java/com/amazonaws/services/marketplacecatalog/model/amiproduct_1_0/changetypes/AddDeliveryOption.java, src/main/java/com/amazonaws/services/marketplacecatalog/model/amiproduct_1_0/changetypes/AddDeliveryOptionsChangeDetail.java

## Setup and usage

- Usage with AWS SDK for Java: This library is intended to be used with AWS SDK for Java. See the link for
- Usage with AWS SDK for Java: documentations on how to download and use the SDK.
- Usage with AWS SDK for Java: To work with AWS Marketplace Catalog API, ensure you have the
- Usage with AWS SDK for Java: marketplacecatalog SDK module.
- Usage with AWS SDK for Java: Below is some sample code to make an StartChangeSet call with AddDeliveryOptions change on an Ami product
- Usage with AWS SDK for Java: and to deserialize the results of a DescribeEntity call into an object:
- Usage with AWS SDK for Java: import com.amazonaws.services.marketplacecatalog.model.amiproduct_1_0.changetypes.*;
- Usage with AWS SDK for Java: import com.amazonaws.services.marketplacecatalog.model.saasproduct_1_0.entitytype.SaaSProductEntityDetail;

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-marketplace-catalog-api-shapes-for-java/blob/main/README.md
- README SHA: ba31527fbaf50578516126d5985be438971d2ce1
- Manifests: build.gradle.kts
- Sampled source files: src/main/java/com/amazonaws/services/marketplacecatalog/model/amiproduct_1_0/changetypes/AccessEndpointUrl.java, src/main/java/com/amazonaws/services/marketplacecatalog/model/amiproduct_1_0/changetypes/AddAmiDeliveryOptionDetails.java, src/main/java/com/amazonaws/services/marketplacecatalog/model/amiproduct_1_0/changetypes/AddDeliveryOption.java, src/main/java/com/amazonaws/services/marketplacecatalog/model/amiproduct_1_0/changetypes/AddDeliveryOptionsChangeDetail.java
- Git tree state: captured
- Evidence fingerprint: a7fa106c57f7dfb8112e1d4b315989d8249096a770fa07e2c97a7470ef7b320b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
