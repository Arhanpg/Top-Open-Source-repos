# aws/random-cut-forest-by-aws

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/random-cut-forest-by-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:52:17+00:00

## Project purpose

This repository contains implementations of the Random Cut Forest (RCF) probabilistic data structure. RCFs were originally developed at Amazon to use in a nonparametric anomaly detection algorithm for streaming data. Later new algorithms based on RCFs were developed for density estimation, imputation, and forecasting.

## Why this project is used

An implementation of the Random Cut Forest data structure for sketching streaming data, with support for anomaly detection, density estimation, imputation, and more.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Rust, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: findbugs-maven-plugin, hamcrest, jackson-core, jackson-databind, jacoco-maven-plugin, jamm, jmh-core, jmh-generator-annprocess, junit-jupiter-engine, junit-jupiter-params, lombok, maven-assembly-plugin, maven-deploy-plugin, maven-failsafe-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-site-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, nexus-staging-maven-plugin, num, parameterized_test, powermock-api-easymock, protostuff-core, protostuff-runtime, rand, rand_chacha, rand_core, randomcutforest-benchmark, randomcutforest-core, randomcutforest-examples, randomcutforest-parent, randomcutforest-parkservices, randomcutforest-serialization, randomcutforest-testutils, rayon, spotless-maven-plugin
- Build/package tools: Cargo manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Rust/src/common/mod.rs, Rust/src/lib.rs, Rust/src/samplerplustree/mod.rs, Rust/src/trcf/mod.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Security issue notifications: If you discover a potential security issue in this project we ask that you notify AWS/Amazon Security via our vulnerability reporting page. Please do **not** create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/aws/random-cut-forest-by-aws/blob/main/README.md
- README SHA: 5d66198972deb5fa48fdda7b6990bff1a4ca515d
- Manifests: Java/pom.xml, Rust/Cargo.toml, Java/benchmark/pom.xml, Java/core/pom.xml, Java/examples/pom.xml, Java/parkservices/pom.xml
- Sampled source files: Rust/src/common/mod.rs, Rust/src/lib.rs, Rust/src/samplerplustree/mod.rs, Rust/src/trcf/mod.rs
- Git tree state: captured
- Evidence fingerprint: f545f71f88d8921c01740bec19d172862627cdb9356ad0a8333fc9e0ee80731e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
