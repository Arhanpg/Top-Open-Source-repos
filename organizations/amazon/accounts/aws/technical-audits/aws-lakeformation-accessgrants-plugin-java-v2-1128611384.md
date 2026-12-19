# aws/aws-lakeformation-accessgrants-plugin-java-v2

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-lakeformation-accessgrants-plugin-java-v2
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:42:43+00:00

## Project purpose

A Java implementation of the Lake Formation Access Grants Plugin for AWS S3 Access Grants integration with Lake Formation.

## Why this project is used

A Java implementation of the Lake Formation Access Grants Plugin for AWS S3 Access Grants integration with Lake Formation.

## Core features

- **Access Grants Resolution**: Automatically resolves Lake Formation temporary credentials for S3 operations: **Access Grants Resolution**: Automatically resolves Lake Formation temporary credentials for S3 operations
  - Evidence: README.md#Features
- **Intelligent Caching**: Implements multi-level caching for both successful credentials and access denied responses using Caffeine cache: **Intelligent Caching**: Implements multi-level caching for both successful credentials and access denied responses using Caffeine cache
  - Evidence: README.md#Features
- **Fallback Support**: Falls back to S3 Access Grants when Lake Formation access is denied: **Fallback Support**: Falls back to S3 Access Grants when Lake Formation access is denied
  - Evidence: README.md#Features
- **Operation Mapping**: Maps S3 operations to appropriate permissions (READ, WRITE, READWRITE) using S3AccessGrantsStaticOperationToPermissionMapper: **Operation Mapping**: Maps S3 operations to appropriate permissions (READ, WRITE, READWRITE) using S3AccessGrantsStaticOperationToPermissionMapper
  - Evidence: README.md#Features
- **SdkPlugin Integration**: Integrates with AWS SDK v2 using SdkPlugin interface for seamless client configuration: **SdkPlugin Integration**: Integrates with AWS SDK v2 using SdkPlugin interface for seamless client configuration
  - Evidence: README.md#Features

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: auth, aws-lakeformation-accessgrants-java-plugin, aws-s3-accessgrants-java-plugin, caffeine, central-publishing-maven-plugin, jqwik, junit-jupiter, lakeformation, maven-compiler-plugin, maven-gpg-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, s3, s3control
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/software/amazon/lakeformation/plugin/accessgrants/cache/AccessDeniedCache.java, src/main/java/software/amazon/lakeformation/plugin/accessgrants/cache/AccessGrantsCache.java, src/main/java/software/amazon/lakeformation/plugin/accessgrants/cache/CacheKey.java, src/main/java/software/amazon/lakeformation/plugin/accessgrants/cache/ExceptionCache.java

## Setup and usage

- Usage: import software.amazon.lakeformation.plugin.accessgrants.plugin.LakeFormationAccessGrantsPlugin;
- Usage: import software.amazon.awssdk.services.s3.S3Client;
- Usage: // Initialize S3 client with plugin
- Usage: // Note: The plugin is DISABLED by default - you must explicitly enable it
- Usage: S3Client s3Client = S3Client.builder()
- Usage: .region(Region.US_WEST_2)
- Usage: .addPlugin(LakeFormationAccessGrantsPlugin.builder()
- Usage: .enabled(true) // Required: plugin is disabled by default

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-lakeformation-accessgrants-plugin-java-v2/blob/main/README.md
- README SHA: 8159fbd4b7b9a0359d71a14f28bb8417fbb6bb55
- Manifests: pom.xml
- Sampled source files: src/main/java/software/amazon/lakeformation/plugin/accessgrants/cache/AccessDeniedCache.java, src/main/java/software/amazon/lakeformation/plugin/accessgrants/cache/AccessGrantsCache.java, src/main/java/software/amazon/lakeformation/plugin/accessgrants/cache/CacheKey.java, src/main/java/software/amazon/lakeformation/plugin/accessgrants/cache/ExceptionCache.java
- Git tree state: captured
- Evidence fingerprint: 2ab53c08d174eda9c5a8c1bb12cbf606b83dad1e0be2631d88c87246ffe0df18

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
