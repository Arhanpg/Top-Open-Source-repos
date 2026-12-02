# SAP/abap-cleaner

- Company: SAP
- GitHub account: [SAP](https://github.com/SAP)
- Repository: https://github.com/SAP/abap-cleaner
- Default branch inspected: main
- Repository ID: 630896010
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package manifest and existing sampled source-file paths inspected; source snippets were not exhaustively traced; no build, tests, service deployment, runtime integration or benchmark run.
- Confidence: high for README-documented features; medium for the stack categories inferred from manifests.

## Project purpose

ABAP Cleaner is a configurable code-cleanup and formatting tool that automates more than 100 rules for improving ABAP source-code style, alignment and modernization.

## Why this project is used

ABAP developers use it to apply consistent cleanup rules to a statement, selection or whole code document from Eclipse ADT, Visual Studio Code or a standalone application, while retaining control over rule profiles and changes.

## Core features

- **Large rule library:** Applies more than 100 configurable cleanup rules covering formatting, alignment, replacing obsolete commands and reducing selected nesting.
- **Configurable profiles:** Ships with default and essential profiles and lets users create custom/team profiles with selected rules, options and thresholds.
- **One-keystroke cleanup:** Can clean a statement, selection or full code document with a single command.
- **Interactive review mode:** Interactive cleanup displays proposed changes so users can accept or revert individual changes.
- **Read-only preview:** Provides a read-only preview that does not lock or modify source code.
- **Multiple editor integrations:** Provides an Eclipse ADT plugin, a VS Code extension and a standalone app workflow that can work with SAP GUI via clipboard.
- **Documented scope and throughput:** The README reports approximately 500 KB/s on its stated example and notes that EML statements are not yet supported.

## Technology stack

- Languages: Java, ABAP, TypeScript, HTML
- Frameworks/libraries: Eclipse/ADT plugin APIs; Visual Studio Code Extension API
- Direct dependency evidence: Eclipse Tycho ecosystem, JUnit, VS Code Node typings and extension tooling
- Build/package tools: Maven, Eclipse Tycho 5.0.4, npm, VS Code Extension packaging (@vscode/vsce)
- Runtimes: Java 21 (Maven compiler/execution environment); VS Code runtime version ^1.109.0 for the extension
- Databases/storage: Not established / not applicable
- Infrastructure: Not established
- Platforms: Eclipse ADT; Visual Studio Code; Standalone app; Windows/macOS/Linux x86_64; macOS ARM64 build target documented in Maven configuration

## Setup and usage

- For Eclipse ADT, install the ABAP Cleaner plugin into an extensible ADT version as documented in the README.
- For VS Code, install the ABAP Cleaner extension and use the Format Document/Selection, Interactive Format or Read-Only Preview commands.
- For standalone/SAP GUI workflows, copy code through the clipboard or enable clipboard watching as documented.
- The root Maven/Tycho project declares JavaSE-21; the VS Code extension package declares its minimum engine version. No build or IDE installation was performed.

## Limitations and caveats

- The README explicitly says automated cleanup cannot replace broader clean-code practices such as modularization, testability and good naming.
- The tool does not make additional backend calls, so cleanup is limited to information available in the current code document; it cannot retrieve additional DDIC information, signatures or includes.
- EML statements are not yet supported and are generally left unchanged by cleanup rules.
- Automation is limited to transformations that can preserve functionality without requiring subsequent user inspection or interaction.
- No plugin package, VS Code extension, standalone app or cleanup test was built/run.

## Evidence and provenance

- Upstream README: https://github.com/SAP/abap-cleaner/blob/main/README.md
- README blob SHA in existing catalogue evidence: `a47f8a0d14d486d947f623456e4c4e37f38550fb`
- Primary manifest inspected: [pom.xml; vscode-extension/package.json](https://github.com/SAP/abap-cleaner/blob/main/pom.xml)
- Existing sampled source paths recorded in the dossier: com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/BackgroundJob.java, com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/BackgroundTask.java, com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/CodeDisplay.java, com.sap.adt.abapcleaner.gui/src/com/sap/adt/abapcleaner/gui/CodeDisplayColors.java
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual documentation-and-manifest review, not an exhaustive source-code, build, test, deployment, security or performance audit.
