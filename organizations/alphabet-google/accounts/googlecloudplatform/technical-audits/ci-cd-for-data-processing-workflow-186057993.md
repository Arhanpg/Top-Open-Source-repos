# GoogleCloudPlatform/ci-cd-for-data-processing-workflow

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/ci-cd-for-data-processing-workflow
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T19:02:40+00:00

## Project purpose

This repository contains source code for the guide on how to use Cloud Build and Cloud Composer to create a CI/CD pipeline for building, deployment and testing of a data processing workflow.

## Why this project is used

This repository contains source code for the guide on how to use Cloud Build and Cloud Composer to create a CI/CD pipeline for building, deployment and testing of a data processing workflow.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: beam-runners-direct-java, beam-runners-google-cloud-dataflow-java, beam-sdks-java-core, beam-sdks-java-io-google-cloud-platform, exec-maven-plugin, google-api-client, google-http-client, guava, guava-jdk5, hamcrest-core, joda-time, junit, maven-compiler-plugin, maven-jar-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, slf4j-api, slf4j-jdk14, surefire-junit47, word-count-beam
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: env-setup/create_buckets.sh, env-setup/set_composer_variables.sh, env-setup/set_env.sh, source-code/build-pipeline/wait_for_dag_deployed.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/ci-cd-for-data-processing-workflow/blob/master/README.md
- README SHA: ceaff0bede3696d395d50b1230b15314c38becb7
- Manifests: source-code/data-processing-code/pom.xml
- Sampled source files: env-setup/create_buckets.sh, env-setup/set_composer_variables.sh, env-setup/set_env.sh, source-code/build-pipeline/wait_for_dag_deployed.sh
- Git tree state: captured
- Evidence fingerprint: 72d7823497a89e3b8e5691529c9a7b86d498308b8bf1a9f439bb76af3dbea2b7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
