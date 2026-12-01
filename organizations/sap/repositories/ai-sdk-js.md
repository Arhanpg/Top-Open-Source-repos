# SAP Cloud SDK for AI — JavaScript / TypeScript

- **Company association:** SAP
- **Upstream:** [SAP/ai-sdk-js](https://github.com/SAP/ai-sdk-js)
- **Default branch inspected:** `main`
- **Review status:** Manual README and package manifest review
- **License:** Apache-2.0
- **Evidence:** [README](https://github.com/SAP/ai-sdk-js/blob/main/README.md) · [package.json](https://github.com/SAP/ai-sdk-js/blob/main/package.json)

## What the repository is about

SAP Cloud SDK for AI (JavaScript) is the official SAP SDK for SAP AI Core, SAP Generative AI Hub and the Orchestration Service. It publishes multiple JavaScript/TypeScript packages so business applications can call SAP's AI platform capabilities.

## Why developers use it

Applications built around SAP business systems can use the SDK to connect to SAP AI Core and incorporate model inference and related orchestration functions without implementing every platform API integration themselves.

## Core features and package capabilities documented upstream

1. **AI Core API integration:** manage scenarios and workflows in SAP AI Core.
2. **Training and inference workflows:** the AI API package documents preprocessing and training pipelines, batch inference jobs and deployment of inference endpoints for trained models.
3. **AI content and storage registration:** README documents custom Docker registry registration, syncing AI content from Git repositories and registering object storage for training data and model artifacts.
4. **Foundation-model clients:** the foundation-models package integrates generative AI foundation models into SAP AI Core and SAP AI Launchpad activities.
5. **LangChain integration:** a separate package provides LangChain model clients built on foundation-model clients.
6. **Orchestration:** a package exposes SAP AI Core / AI Launchpad generative-AI orchestration capabilities.
7. **Document grounding:** package covers the SAP document-grounding Pipeline API, Vector API and Retrieval API.
8. **Prompt registry:** a dedicated package exposes prompt-registry functionality.
9. **Sample application:** README links a project demonstrating SDK client usage.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Languages | JavaScript / TypeScript ecosystem |
| Package manager | pnpm (README and `devEngines` in package.json) |
| Workspace | Monorepo with multiple `@sap-ai-sdk/*` packages |
| Build / orchestration | pnpm recursive scripts; package tests use Vitest |
| Type checking | TypeScript |
| Validation / schemas | Zod appears in development dependencies |
| Runtime | Node.js toolchain for package development |
| Platform integrations | SAP AI Core, Generative AI Hub, Orchestration Service, SAP AI Launchpad |

The root package.json is a workspace package and its listed devDependencies include workspace package references. This table does not imply every listed development tool is a runtime dependency of each published package.

## Getting started

The README gives package-specific npm installation commands, for example `npm install @sap-ai-sdk/foundation-models` and `npm install @sap-ai-sdk/orchestration`. The correct package depends on which SAP AI Core capability the application needs.

## Practical fit

This SDK is relevant to JavaScript/TypeScript applications integrating enterprise workflows with SAP AI Core or Generative AI Hub, especially where model access, document grounding, orchestration or prompt management is required.

## Review boundary

This brief is based on the upstream README and root package manifest. It does not validate SAP tenant credentials, deploy AI Core resources, execute inference calls or inspect the internal source for every workspace package.

## Upstream references

- [Repository](https://github.com/SAP/ai-sdk-js)
- [README](https://github.com/SAP/ai-sdk-js/blob/main/README.md)
- [Root package.json](https://github.com/SAP/ai-sdk-js/blob/main/package.json)
- [JavaScript SDK documentation](https://sap.github.io/ai-sdk/docs/js/overview-cloud-sdk-for-ai-js)
