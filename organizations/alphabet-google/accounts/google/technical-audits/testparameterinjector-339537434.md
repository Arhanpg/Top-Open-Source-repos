# google/TestParameterInjector

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/TestParameterInjector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T14:52:20+00:00

## Project purpose

TestParameterInjector =====================

## Why this project is used

A simple yet powerful parameterized test runner for Java.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: auto-value, auto-value-annotations, central-publishing-maven-plugin, guava, jsr305, junit, junit-jupiter, junit-jupiter-engine, junit-jupiter-params, junit-platform-launcher, kotlin-maven-plugin, kotlin-reflect, kotlin-stdlib, maven-compiler-plugin, maven-gpg-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, protobuf-javalite, snakeyaml, test-parameter-injector, test-parameter-injector-junit5, test-parameter-injector-parent, truth
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: junit4/src/main/java/com/google/testing/junit/testparameterinjector/ByteStringReflection.java, junit4/src/main/java/com/google/testing/junit/testparameterinjector/DurationParsing.java, junit4/src/main/java/com/google/testing/junit/testparameterinjector/ExecutableValidationResult.java, junit4/src/main/java/com/google/testing/junit/testparameterinjector/GenericParameterContext.java

## Setup and usage

- Getting started: To start using TestParameterInjector right away, copy the following snippet:
- Getting started: import com.google.testing.junit.testparameterinjector.TestParameterInjector;
- Getting started: import com.google.testing.junit.testparameterinjector.TestParameter;
- Getting started: import com.google.testing.junit.testparameterinjector.TestParameters;
- Getting started: @RunWith(TestParameterInjector.class)
- Getting started: public class MyTest {
- Getting started: @TestParameter boolean isDryRun;
- Getting started: enum FetchResponseCode { FOUND, NOT_FOUND, ERROR }

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/TestParameterInjector/blob/main/README.md
- README SHA: c2d7b976bcacbb9cefbdf6f61bba00228972d330
- Manifests: pom.xml, junit4/pom.xml, junit5/pom.xml
- Sampled source files: junit4/src/main/java/com/google/testing/junit/testparameterinjector/ByteStringReflection.java, junit4/src/main/java/com/google/testing/junit/testparameterinjector/DurationParsing.java, junit4/src/main/java/com/google/testing/junit/testparameterinjector/ExecutableValidationResult.java, junit4/src/main/java/com/google/testing/junit/testparameterinjector/GenericParameterContext.java
- Git tree state: captured
- Evidence fingerprint: 4c68be7c1006de84461ef7e526f033849ec0cda68e21efd3063dd475929c09fc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
