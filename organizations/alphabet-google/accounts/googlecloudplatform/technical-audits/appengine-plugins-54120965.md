# GoogleCloudPlatform/appengine-plugins

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/appengine-plugins
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:50:06+00:00

## Project purpose

This repository hosts the Google App Engine Maven and Gradle plugins:

## Why this project is used

A client Java library to manage App Engine Java applications for any project that performs App Engine Java application management. For example, the Maven, Gradle and Eclipse App Engine plugins, custom user tools, etc.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: *, JUnitParams, appengine-maven-plugin, appengine-plugins, appengine-plugins-core, artifactregistry-maven-wagon, checkstyle, commons-compress, commons-io, commons-lang3, doxia-core, doxia-sink-api, doxia-site-renderer, error_prone_annotations, error_prone_core, exec-maven-plugin, fmt-maven-plugin, google-java-format, gson, guava, hamcrest-core, hamcrest-library, jacoco-maven-plugin, javax.json, jsr305, junit, lifecycle-mapping, linkage-checker-enforcer-rules, maven-bundle-plugin, maven-checkstyle-plugin, maven-compiler-plugin, maven-core, maven-deploy-plugin, maven-enforcer-plugin, maven-failsafe-plugin, maven-gpg-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-plugin-annotations, maven-plugin-api, maven-plugin-plugin, maven-pmd-plugin, maven-reporting-impl, maven-source-plugin, maven-surefire-plugin, maven-verifier, mockito-core, nexus-staging-maven-plugin, nullaway, org.apache.felix.bundlerepository, org.apache.felix.utils, org.osgi.core, plexus-container-default, plexus-i18n, snakeyaml, spotbugs-maven-plugin
- Build/package tools: Gradle build file, Gradle Kotlin build file, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app-gradle-plugin/src/integTest/java/com/google/cloud/tools/gradle/appengine/AppEngineAppYamlPluginIntegrationTest.java, app-gradle-plugin/src/integTest/java/com/google/cloud/tools/gradle/appengine/AppEngineStandardPluginIntegrationTest.java, app-gradle-plugin/src/integTest/java/com/google/cloud/tools/gradle/appengine/AssertConnection.java, app-gradle-plugin/src/integTest/java/com/google/cloud/tools/gradle/appengine/sourcecontext/SourceContextPluginIntegrationTest.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/appengine-plugins/blob/main/README.md
- README SHA: 56d48a3608e34aecc013b9418cbb1a7aa026490a
- Manifests: pom.xml, app-gradle-plugin/build.gradle.kts, app-maven-plugin/pom.xml, appengine-plugins-core/pom.xml, app-gradle-plugin/src/integTest/resources/projects/appyaml-project/build.gradle, app-gradle-plugin/src/integTest/resources/projects/sourcecontext-project/build.gradle
- Sampled source files: app-gradle-plugin/src/integTest/java/com/google/cloud/tools/gradle/appengine/AppEngineAppYamlPluginIntegrationTest.java, app-gradle-plugin/src/integTest/java/com/google/cloud/tools/gradle/appengine/AppEngineStandardPluginIntegrationTest.java, app-gradle-plugin/src/integTest/java/com/google/cloud/tools/gradle/appengine/AssertConnection.java, app-gradle-plugin/src/integTest/java/com/google/cloud/tools/gradle/appengine/sourcecontext/SourceContextPluginIntegrationTest.java
- Git tree state: captured
- Evidence fingerprint: 00dc7f30ae62246f43d893bb96ee0f84796a73758fcd9c70a0ecfcd84687eedf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
