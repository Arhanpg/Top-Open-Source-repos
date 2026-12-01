# awslabs/ai-eval-studio

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/ai-eval-studio
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:14:37+00:00

## Project purpose

An end-to-end LLM evaluation platform. Upload a dataset, describe your goal in chat, and the system runs evaluations across models, optimizes the prompt iteratively against real failures, and hands you back a standalone Python eval harness you can run in CI.

## Why this project is used

An end-to-end LLM evaluation platform. Upload a dataset, describe your goal in chat, and the system runs evaluations across models, optimizes the prompt iteratively against real failures, and hands you back a standalone Python eval harness you can run in CI.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Shell, CSS, Dockerfile, JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @assistant-ui/react, @assistant-ui/react-markdown, @assistant-ui/react-syntax-highlighter, @base-ui/react, @eslint/js, @fontsource-variable/fira-code, @fontsource-variable/geist, @fontsource-variable/inter, @fontsource-variable/jetbrains-mono, @fontsource-variable/oxanium, @fontsource-variable/plus-jakarta-sans, @fontsource/architects-daughter, @monaco-editor/react, @tailwindcss/vite, @tanstack/react-table, @testing-library/jest-dom, @testing-library/react, @types/node, @types/plotly.js, @types/react, @types/react-dom, @types/react-syntax-highlighter, @vitejs/plugin-react, @vitest/coverage-v8, aws-cdk-lib, aws-cdk.aws-servicecatalogappregistry-alpha, awscrt, boto3, botocore, certifi, class-variance-authority, claude-agent-sdk, clsx, constructs, deepeval, eslint, eslint-plugin-react-hooks, fastapi, globals, httpx, jsdom, lucide-react, monaco-editor, oidc-client-ts, openpyxl, pandas, plotly.js-dist-min, pyjwt, python-multipart, radix-ui, react, react-dom, react-markdown, react-plotly.js, react-router-dom, react-syntax-highlighter, react18-json-view, remark-gfm, shadcn, sonner, tailwind-merge, tailwindcss, tw-animate-css, tw-prose, typescript, typescript-eslint, uvicorn, vite, vitest
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: backend/app/main.py, frontend/src/components/chat/tool-uis/index.ts, infra/cdk/app.py, backend/app/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security scope: **Treat one deployment as a single trust domain.** Everyone you onboard can reach
- Security scope: everyone else's data. The platform is multi-user — Cognito sign-in, per-user projects —
- Security scope: and every API route and agent tool call checks ownership before it
- Security scope: answers, but an application-layer check is not a boundary the agent itself is confined
- Security scope: by: the product generates and runs code, with a shell, by design.
- Security scope: Three specific gaps, named rather than summarised, because "app-layer isolation only"
- Security scope: reads as vaguer than the truth:
- Security scope: - **Project files are not fenced at all.** Every working tree sits under one EFS access

## Evidence and provenance

- README: https://github.com/awslabs/ai-eval-studio/blob/main/README.md
- README SHA: ef719ed5207d2c1c254e597876fe098bc32bc2b0
- Manifests: backend/Dockerfile, backend/pyproject.toml, frontend/package.json, infra/requirements.txt, backend/app/templates/harness/pyproject.toml
- Sampled source files: backend/app/main.py, frontend/src/components/chat/tool-uis/index.ts, infra/cdk/app.py, backend/app/__init__.py
- Git tree state: captured
- Evidence fingerprint: 32c52635be9259f03d0f874adffd52215a329d699aa00424034e668ccc497c89

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
