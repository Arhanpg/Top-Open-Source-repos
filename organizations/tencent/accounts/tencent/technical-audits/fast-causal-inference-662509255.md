# Tencent/fast-causal-inference

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/fast-causal-inference
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:21:22+00:00

## Project purpose

Fast Causal Inference is Tencent's first open-source causal inference project. It is an OLAP-based high-performance causal inference (statistical model) computing library, which solves the performance bottleneck of existing statistical model libraries (R/Python) under big data, and provides causal inference capabilities for massive data execution in seconds and sub-seconds. At the same time, the threshold for using statistical models is lowered through the SQL language, making it easy to use in production environments. At present, it has supported the causal analysis of WeChat-Search, WeChat-Video-Account and other businesses, greatly improving the work efficiency of data scientists.

## Why this project is used

It is a high-performance causal inference (statistical model) computing library based on OLAP, which solves the performance bottleneck of the existing statistical model library (R/Python) under big data

## Core features

- ttest based on deltamethod, support CUPED: ttest based on deltamethod, support CUPED
  - Evidence: README.md#The first version already supports the following features:
- OLS, 100 million rows of data, sub-second level: OLS, 100 million rows of data, sub-second level
  - Evidence: README.md#The first version already supports the following features:
- OLS-based IV, WLS, and other GLS, DID, synthetic control, CUPED, mediation are incubating: OLS-based IV, WLS, and other GLS, DID, synthetic control, CUPED, mediation are incubating
  - Evidence: README.md#The first version already supports the following features:
- uplift: minute-level calculation of tens of millions of data: uplift: minute-level calculation of tens of millions of data
  - Evidence: README.md#The first version already supports the following features:
- Data simulation frameworks such as bootstrap/permutation are being developed to solve the problem of variance estimation without a displayed solution: Data simulation frameworks such as bootstrap/permutation are being developed to solve the problem of variance estimation without a displayed solution
  - Evidence: README.md#The first version already supports the following features:

## Technology stack

- Languages: Java, C++, Python, HTML, SCSS, Kotlin, FreeMarker, Shell, Batchfile, Dockerfile, Ruby, CMake, PigLatin, Makefile, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: avatica-core, bqplot, clickhouse-jdbc, commons-lang, core, fastjson, gson, guava, ipycanvas, ipyevents, ipyleaflet, ipympl, ipywidgets, jackson-core, junit, jupyterlab, jupyterlab-fasta, jupyterlab-geojson, jupyterlab-language-pack-fr-FR, jupyterlab-language-pack-zh-CN, jupyterlab-night, jupyterlab_miami_nights, jupyterlite-core, jupyterlite-javascript-kernel, jupyterlite-p5-kernel, jupyterlite-pyodide-kernel, linq4j, lombok, mybatis-spring-boot-starter, mysql-connector-j, notebook, okhttp, pagehelper-spring-boot-starter, plotly, protobuf-java, protobuf-java-util, spring-boot-configuration-processor, spring-boot-devtools, spring-boot-maven-plugin, spring-boot-starter-aop, spring-boot-starter-jdbc, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-validation, spring-boot-starter-web, spring-boot-starter-webflux, springdoc-openapi-ui, sql-formatter, sqlgateway
- Build/package tools: Gradle Kotlin build file, Docker build configuration, Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/package_util/python/causal_inference/bin/build.sh, src/package_util/python/causal_inference/fast_causal_inference/__init__.py, src/package_util/python/causal_inference/fast_causal_inference/common/__init__.py, src/package_util/python/causal_inference/fast_causal_inference/common/context.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/fast-causal-inference/blob/main/README.md
- README SHA: 1b6ca000bc6e9d120ca1cc9a1a7873e6a78d4c18
- Manifests: requirements.txt, docs/Makefile, docker/notebook/Dockerfile, docker/sqlgateway/Dockerfile, src/sql_gateway/calcite/build.gradle.kts, src/sql_gateway/sqlgateway/pom.xml
- Sampled source files: src/package_util/python/causal_inference/bin/build.sh, src/package_util/python/causal_inference/fast_causal_inference/__init__.py, src/package_util/python/causal_inference/fast_causal_inference/common/__init__.py, src/package_util/python/causal_inference/fast_causal_inference/common/context.py
- Git tree state: captured
- Evidence fingerprint: ce9744ff0c4374035ca92f4632a1a9a26870d98ad98097cb667e1b8867d0f21b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
