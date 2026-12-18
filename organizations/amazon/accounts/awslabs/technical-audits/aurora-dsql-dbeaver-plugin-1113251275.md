# awslabs/aurora-dsql-dbeaver-plugin

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aurora-dsql-dbeaver-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:09:32+00:00

## Project purpose

A DBeaver plugin that enables connectivity to Amazon Aurora DSQL databases with IAM authentication support.

## Why this project is used

Aurora DSQL Plugin for DBeaver

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: community-plugin, feature, parent, tycho-maven-plugin, ui, updatesite
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: software.aws.aurora.dsql.dbeaver.community-plugin/src/software/aws/aurora/dsql/dbeaver/DSQLDataSourceProvider.java, software.aws.aurora.dsql.dbeaver.ui/src/software/aws/aurora/dsql/dbeaver/ui/DSQLActivator.java, software.aws.aurora.dsql.dbeaver.ui/src/software/aws/aurora/dsql/dbeaver/ui/internal/DSQLMessages.java, software.aws.aurora.dsql.dbeaver.ui/src/software/aws/aurora/dsql/dbeaver/ui/views/DSQLConnectionPage.java

## Setup and usage

- Windows Installation: Windows users may encounter issues downloading the Aurora DSQL Connector for JDBC driver from Maven Central. To resolve this:
- Windows Installation: 1. Run DBeaver as "Administrator"
- Windows Installation: 2. Uncheck this setting - Windows > Preferences > Connections > "Use Windows Trust store"
- Windows Installation: Then proceed with the installation steps below.
- Installation: 2. Go to **Help** → **Install New Software**
- Installation: 3. Click **Add** to add a new repository
- Installation: - **Name**: Aurora DSQL Plugin
- Installation: - **Location**: https://awslabs.github.io/aurora-dsql-dbeaver-plugin/update-site/

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aurora-dsql-dbeaver-plugin/blob/main/README.md
- README SHA: f1b1511526720fe9aaa47fadfa148fb1a2fefbd1
- Manifests: pom.xml, software.aws.aurora.dsql.dbeaver.community-plugin/pom.xml, software.aws.aurora.dsql.dbeaver.feature/pom.xml, software.aws.aurora.dsql.dbeaver.ui/pom.xml, software.aws.aurora.dsql.dbeaver.updatesite/pom.xml
- Sampled source files: software.aws.aurora.dsql.dbeaver.community-plugin/src/software/aws/aurora/dsql/dbeaver/DSQLDataSourceProvider.java, software.aws.aurora.dsql.dbeaver.ui/src/software/aws/aurora/dsql/dbeaver/ui/DSQLActivator.java, software.aws.aurora.dsql.dbeaver.ui/src/software/aws/aurora/dsql/dbeaver/ui/internal/DSQLMessages.java, software.aws.aurora.dsql.dbeaver.ui/src/software/aws/aurora/dsql/dbeaver/ui/views/DSQLConnectionPage.java
- Git tree state: captured
- Evidence fingerprint: 6acdaf417f2d5fcfee53041829ff31d3a46a999654eba0bb855ab20247044c20

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
