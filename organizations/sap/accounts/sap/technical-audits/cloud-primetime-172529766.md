# SAP/cloud-primetime

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/cloud-primetime
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:07:46+00:00

## Project purpose

PrimeTime is a digital signage solution. It helps you to easily manage contents for screens of all types - supporting many different formats, custom templates as well as public and secured content where a prior login is required. It also acts as a technical showcase of how SAP Cloud Platform can be utilized.

## Why this project is used

PrimeTime is a free digital signage solution originating from SAP. It helps you to easily manage contents for screens of all types - supporting many different formats, custom templates as well as public and secured content.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, JavaScript, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @sap/approuter, api, app, app-cf, approuter-html5repo, approuter-proxy-only, chemistry-opencmis-client-impl, exec-maven-plugin, frontend-maven-plugin, maven-antrun-plugin, maven-assembly-plugin, maven-clean-plugin, maven-compiler-plugin, maven-enforcer-plugin, maven-war-plugin, npm, parent, slf4j-api, tomcat-dbcp
- Build/package tools: npm-compatible manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cf/app-cf/src/main/java/com/sap/primetime/adapters/CFCMISProvider.java, cf/app-cf/src/main/java/com/sap/primetime/adapters/CFDataSourceProvider.java, cf/app-cf/src/main/java/com/sap/primetime/adapters/CFFeatureFlagsProvider.java, cf/app-cf/src/main/java/com/sap/primetime/adapters/CFTenantProvider.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: - Deployment to cloud platforms other than SAP BTE is not supported.
- Limitations: - The document service is not yet available in the Cloud Foundry environment and file support is deactivated when deploying there.

## Evidence and provenance

- README: https://github.com/SAP/cloud-primetime/blob/master/README.md
- README SHA: 23d1c5718f57b718fbd9e52f06487843d4f3353d
- Manifests: pom.xml, cf/app-cf/pom.xml, cf/approuter-html5repo/package.json, cf/approuter-html5repo/pom.xml, cf/approuter-proxy-only/package.json, cf/approuter-proxy-only/pom.xml
- Sampled source files: cf/app-cf/src/main/java/com/sap/primetime/adapters/CFCMISProvider.java, cf/app-cf/src/main/java/com/sap/primetime/adapters/CFDataSourceProvider.java, cf/app-cf/src/main/java/com/sap/primetime/adapters/CFFeatureFlagsProvider.java, cf/app-cf/src/main/java/com/sap/primetime/adapters/CFTenantProvider.java
- Git tree state: captured
- Evidence fingerprint: 2874bdb56d5248e244c286410fe14fc966531cd0e94a056b7f3016cbe6976a05

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
