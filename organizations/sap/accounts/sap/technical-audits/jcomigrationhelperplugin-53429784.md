# SAP/jcomigrationhelperplugin

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/jcomigrationhelperplugin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:29:30+00:00

## Project purpose

The plugin JCo 3 Migration Helper Plugin is an eclipse/NetWeaver Studio plugin which helps developers to adapt the API changes from the Java Connector.

## Why this project is used

The JCo Migration Helper Plugin is an Eclipse plugin to help applications to migrate to the JCo 3 API

## Core features

- Switch Parameters of the setValue calls: Switch Parameters of the setValue calls
  - Evidence: README.md#Feature list
- Find all locations where the setValue calls must be switched: Find all locations where the setValue calls must be switched
  - Evidence: README.md#Feature list
- Migrate JCo 2 imports/variable declarations/casts and much more with one click: Migrate JCo 2 imports/variable declarations/casts and much more with one click
  - Evidence: README.md#Feature list

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: com.sap.ims.isa.jcomigrationhelper, com.sap.ims.isa.jcomigrationhelper.feature, com.sap.ims.isa.jcomigrationhelper.tests, com.sap.ims.isa.jcomigrationhelper.updatesite, maven-assembly-plugin, parent, target-platform-configuration, tycho-maven-plugin, tycho-surefire-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: com.sap.ims.isa.jcomigrationhelper/src/com/sap/ims/isa/jcomigrationhelper/i18n/Messages.java, com.sap.ims.isa.jcomigrationhelper/src/com/sap/ims/isa/jcomigrationhelper/imports/ImportOrganizerTask.java, com.sap.ims.isa.jcomigrationhelper/src/com/sap/ims/isa/jcomigrationhelper/imports/ImportsVisitor.java, com.sap.ims.isa.jcomigrationhelper/src/com/sap/ims/isa/jcomigrationhelper/imports/OrganizeImportsAndVariables.java

## Setup and usage

- Installation: Use the update site from https://github.com/SAP/jcomigrationhelperplugin/wiki/latest_release/ to install the plugin.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/jcomigrationhelperplugin/blob/master/README.md
- README SHA: 32b1eca52ff8823f814dfc82d24ec97b1da267c6
- Manifests: pom.xml, com.sap.ims.isa.jcomigrationhelper.feature/pom.xml, com.sap.ims.isa.jcomigrationhelper.parent/pom.xml, com.sap.ims.isa.jcomigrationhelper.tests/pom.xml, com.sap.ims.isa.jcomigrationhelper.updatesite/pom.xml, com.sap.ims.isa.jcomigrationhelper/pom.xml
- Sampled source files: com.sap.ims.isa.jcomigrationhelper/src/com/sap/ims/isa/jcomigrationhelper/i18n/Messages.java, com.sap.ims.isa.jcomigrationhelper/src/com/sap/ims/isa/jcomigrationhelper/imports/ImportOrganizerTask.java, com.sap.ims.isa.jcomigrationhelper/src/com/sap/ims/isa/jcomigrationhelper/imports/ImportsVisitor.java, com.sap.ims.isa.jcomigrationhelper/src/com/sap/ims/isa/jcomigrationhelper/imports/OrganizeImportsAndVariables.java
- Git tree state: captured
- Evidence fingerprint: be8b2472f6625f54daad448843aae5de0f539bd3b32d788b272d123d2ad4768b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
