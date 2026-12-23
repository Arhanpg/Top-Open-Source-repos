# GoogleCloudPlatform/cloud-opensource-java

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-opensource-java
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:04:42+00:00

## Project purpose

This project explores common infrastructure and best practices for open source Java projects for the Google Cloud Platform (GCP).

## Why this project is used

Tools for detecting and avoiding linkage errors in GCP open source projects

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Groovy, Shell, HCL, PowerShell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aether-util, bcel, cloud-tools-opensource-boms, commons-cli, dependencies, dependencies-parent, enforcer-api, enforcer-rules, error_prone_core, exec-maven-plugin, guava, guava-testlib, httpclient, isorelax, jacoco-maven-plugin, javac, jcl-over-slf4j, jing, junit, license-maven-plugin, linkage-checker-enforcer-rules, maven, maven-compat, maven-compiler-plugin, maven-core, maven-enforcer-plugin, maven-gpg-plugin, maven-invoker-plugin, maven-javadoc-plugin, maven-resolver-api, maven-resolver-connector-basic, maven-resolver-provider, maven-resolver-transport-file, maven-resolver-transport-http, maven-shared-utils, maven-source-plugin, maven-surefire-plugin, mockito-core, sisu-maven-plugin, truth, truth-java8-extension
- Build/package tools: Gradle build file, Bundler manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: dependencies/src/main/java/com/google/cloud/tools/opensource/classpath/AbstractMethodProblem.java, dependencies/src/main/java/com/google/cloud/tools/opensource/classpath/AccessModifier.java, dependencies/src/main/java/com/google/cloud/tools/opensource/classpath/AnnotatedClassPath.java, dependencies/src/main/java/com/google/cloud/tools/opensource/classpath/ClassDumper.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-opensource-java/blob/master/README.md
- README SHA: a4c78f000d1191fcb3b7c030777ba5fd7d38f385
- Manifests: pom.xml, boms/pom.xml, dependencies/pom.xml, docs/Gemfile, enforcer-rules/pom.xml, gradle-plugin/build.gradle
- Sampled source files: dependencies/src/main/java/com/google/cloud/tools/opensource/classpath/AbstractMethodProblem.java, dependencies/src/main/java/com/google/cloud/tools/opensource/classpath/AccessModifier.java, dependencies/src/main/java/com/google/cloud/tools/opensource/classpath/AnnotatedClassPath.java, dependencies/src/main/java/com/google/cloud/tools/opensource/classpath/ClassDumper.java
- Git tree state: captured
- Evidence fingerprint: a269afaa4d909d9c2d8992348b0af56abd9fc01a87b5499943a658709e5a4519

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
