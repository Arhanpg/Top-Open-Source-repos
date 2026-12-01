# aws-solutions/verifiable-controls-evidence-store

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/verifiable-controls-evidence-store
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:30:56+00:00

## Project purpose

**You can find other AWS Solutions in the AWS Solutions Library.**

## Why this project is used

This repository contains the source code of the Verifiable Controls Evidence Store solution

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @ags-cdk/ags-service-template, @ags-cdk/ags-solution-metrics, @ags-cdk/ags-synthetics-canary, @ags/webclient-application-release, @ags/webclient-business-units, @ags/webclient-core, @ags/webclient-estates, @ags/webclient-evidence, @ags/webclient-governance-hub-view, @ags/webclient-governed-entity, @ags/webclient-risk-compliance-dashboard-view, @ags/webclient-risks, @aws-sdk/client-ssm, @craco/craco, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/jest, @types/jest-when, @types/js-yaml, @types/node, @types/uuid, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, aws-sdk, aws4, axios, cdk-nag, constructs, cypress, esbuild, eslint, eslint-config-prettier, eslint-config-typescript, eslint-plugin-cypress, eslint-plugin-header, git-conventional-commits, husky, jest, jest-junit, jest-when, js-yaml, lerna, lint-staged, loglevel, nanoid, npm-run-all, prettier, react-scripts, source-map-support, start-server-and-test, ts-jest, ts-node, typescript, uuid
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/AGSEvidenceStore/app/lambda/canary/index.ts, source/AGSEvidenceStore/app/lambda/evidences-stream-processor/index.ts, source/AGSEvidenceStore/app/lambda/s3-evidence-collector/index.ts, source/AGSEvidenceStore/app/lambda/src/App.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Collecting AWS Security Hub and AWS Config findings from other AWS accounts: The provided AWS Security Hub and AWS Config Evidence Collector (source code in source/SecurityHubEvidenceCollector) can record and store findings from other AWS accounts as evidences. To enable this feature, deploy the evidence-collection-setup.yaml CloudFormation template located in source/SecurityHubEvidenceCollector/app/deployment-prerequisites
- Collecting AWS Security Hub and AWS Config findings from other AWS accounts: - eventBridgeARN: arn:aws:events: : :event-bus/shec-event-bus
- Collecting AWS Security Hub and AWS Config findings from other AWS accounts: - lambdaARN: arn:aws:iam:: :role/SecurityHubEvidenceCollectorRole
- Collecting AWS Security Hub and AWS Config findings from other AWS accounts: This CloudFormation creates a new event bus rule that forwards all findings to the evidence collection event hub in the evidence store account, as well as allowing the security hub evidence collector lambda to retrieve information about the findings' resources such as tags.

## Evidence and provenance

- README: https://github.com/aws-solutions/verifiable-controls-evidence-store/blob/main/README.md
- README SHA: 382fa95d1c89580dbec5a7690486482a11d0eddf
- Manifests: source/package.json, source/AGSWebClient/package.json, source/AGSEvidenceStore/infra/package.json, source/AGSSecurityHubEvidenceCollector/infra/package.json, source/AGSSharedInfra/infra/package.json, source/AGSWebClient/app/package.json
- Sampled source files: source/AGSEvidenceStore/app/lambda/canary/index.ts, source/AGSEvidenceStore/app/lambda/evidences-stream-processor/index.ts, source/AGSEvidenceStore/app/lambda/s3-evidence-collector/index.ts, source/AGSEvidenceStore/app/lambda/src/App.ts
- Git tree state: captured
- Evidence fingerprint: 3322e795488f369807b8931709a1c4ccf328f832885f539209cad2f8573f6ff3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
