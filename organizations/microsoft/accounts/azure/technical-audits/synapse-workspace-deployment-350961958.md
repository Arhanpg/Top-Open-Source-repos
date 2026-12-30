# Azure/Synapse-workspace-deployment

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Synapse-workspace-deployment
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:46:27+00:00

## Project purpose

A GitHub Action to deploy Synapse artifacts using templates. With this action you can automate your workflow to deploy artifacts and manage synapse resources.

## Why this project is used

A GitHub Action to deploy Synapse artifacts using templates. With this action you can automate your workflow to deploy artifacts and manage synapse resources.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @actions/github, @types/chai, @types/chai-as-promised, @types/js-yaml, @types/mocha, @types/mockery, @types/node, @types/q, @types/uuid, actions-secret-parser, adm-zip, azure-pipelines-task-lib, azure-pipelines-tasks-azure-arm-rest-v2, chai, chai-as-promised, mocha, mockery, node-stream-zip, nyc, sinon, sync-request, ts-mockito, ts-node, tsconfig-paths, typed-rest-client, typescript, uuid
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: build_and_deploy/clients/arm_client.ts, build_and_deploy/clients/artifacts_client.ts, build_and_deploy/main.ts, build_and_deploy/Operations/BundleManager.ts

## Setup and usage

- Usage: Synapse Workspace Deployment action supports 3 operations :
- Usage: uses: Azure/synapse-workspace-deployment
- Usage: TargetWorkspaceName: 'targetworkspace'
- Usage: TemplateFile: './TemplateForWorkspace.json'
- Usage: ParametersFile: './TemplateParametersForWorkspace.json'
- Usage: environment: 'Azure Public'
- Usage: resourceGroup: 'myresourcegroup'
- Usage: clientId: ${{ secrets.CLIENTID }}

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Synapse-workspace-deployment/blob/master/README.md
- README SHA: baa067e677b8e897d5b6976e1259d6478a33397f
- Manifests: build_and_deploy/package.json
- Sampled source files: build_and_deploy/clients/arm_client.ts, build_and_deploy/clients/artifacts_client.ts, build_and_deploy/main.ts, build_and_deploy/Operations/BundleManager.ts
- Git tree state: captured
- Evidence fingerprint: e2abb3c9dcc47e21d5b75fff9d63b24f42c92195c3ae9e3409a1f1e55d2cf9c0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
