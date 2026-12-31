# SAP/smart-test-picker

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/smart-test-picker
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:50:30+00:00

## Project purpose

STP records which production classes and methods each test exercises, then uses that map and a Git diff to select relevant tests. New, changed and unmapped tests are included conservatively. Runtime coverage describes the observed executions, not every possible path through the application.

## Why this project is used

Selects only the tests affected by your code changes by mapping per-test runtime coverage against Git diffs, cutting regression suite execution time.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: smart-test-picker-cli/src/main/java/com/sap/oss/smarttestpicker/cli/ConsoleLogger.java, smart-test-picker-cli/src/main/java/com/sap/oss/smarttestpicker/cli/ExecToXmlCommand.java, smart-test-picker-cli/src/main/java/com/sap/oss/smarttestpicker/cli/GenerateMapCommand.java, smart-test-picker-cli/src/main/java/com/sap/oss/smarttestpicker/cli/GenerateReportCommand.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Safety and known limitations: Inventory follows the effective provider/Test task selection. An assignment may only narrow it.
- Safety and known limitations: Because provider method filters cannot distinguish parameter types, partial overload assignments
- Safety and known limitations: are rejected before tests. Disabled observations and unstarted tests under skipped or
- Safety and known limitations: assumption-aborted containers count as positive non-execution, including method templates without
- Safety and known limitations: invocations. Both collectors record them as SKIPPED in schema-v3 fragments without replacing the
- Safety and known limitations: outcomes of tests that already ran. Absence alone is not positive non-execution.
- Safety and known limitations: Both ASM finalizers absorb missing assigned identities in an otherwise valid completed fragment as
- Safety and known limitations: COLLECTION_FAILED, with an audit and warning. Those identities remain mandatory while present at

## Evidence and provenance

- README: https://github.com/SAP/smart-test-picker/blob/main/README.md
- README SHA: 90ecce5cc93de80714cb8be7871ac1dde29ecd8f
- Manifests: build.gradle, smart-test-picker-cli/build.gradle, smart-test-picker-common/build.gradle, smart-test-picker-core/build.gradle, smart-test-picker-maven/build.gradle, smart-test-picker/build.gradle
- Sampled source files: smart-test-picker-cli/src/main/java/com/sap/oss/smarttestpicker/cli/ConsoleLogger.java, smart-test-picker-cli/src/main/java/com/sap/oss/smarttestpicker/cli/ExecToXmlCommand.java, smart-test-picker-cli/src/main/java/com/sap/oss/smarttestpicker/cli/GenerateMapCommand.java, smart-test-picker-cli/src/main/java/com/sap/oss/smarttestpicker/cli/GenerateReportCommand.java
- Git tree state: captured
- Evidence fingerprint: d86827c3e7e006e2499d50ffcd98796536bf2a7e8e7c69b55ea163ac71f25777

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
