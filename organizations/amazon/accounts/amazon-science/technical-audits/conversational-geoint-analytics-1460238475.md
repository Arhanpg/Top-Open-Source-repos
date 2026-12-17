# amazon-science/conversational-geoint-analytics

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/conversational-geoint-analytics
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:40:26+00:00

## Project purpose

An intelligence analytics ecosystem for geospatial analysis workflows.

## Why this project is used

An intelligence analytics ecosystem for geospatial analysis workflows.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Shell, PLpgSQL, Go Template, JavaScript, Dockerfile, Makefile, CSS, Jinja, Smarty, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @axe-core/playwright, @deck.gl/core, @deck.gl/layers, @deck.gl/react, @eslint/js, @next/eslint-plugin-next, @playwright/test, @tailwindcss/postcss, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/jest, @types/jest-axe, @types/js-yaml, @types/node, @types/react, @types/react-dom, @types/react-syntax-highlighter, @vitest/coverage-v8, ajv, asyncpg, autoprefixer, aws-cdk, boto3, claude, claude-code, cloudpickle, croniter, cyclonedx-bom, eslint, eslint-plugin-react-hooks, fangorn-heartwood, fangorn-warden, fastapi, globals, httpx, jest, jest-axe, jest-environment-jsdom, jinja2, js-yaml, jsdom, maplibre-gl, mcp, networkx, openapi-typescript, postcss, pydantic, pyyaml, react, react-dom, react-map-gl, redis, source-map-support, strands-agents, tailwindcss, ts-jest, ts-node, tsx, typescript, typescript-eslint, uvicorn, vite, vitest
- Build/package tools: npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/infrastructure/aws/lib/index.ts, packages/ui/app/hooks/auth/index.ts, packages/ui/app/lib/api/index.ts, packages/ui/app/lib/logging/index.ts

## Setup and usage

- Quick start: Fangorn runs as a whole platform in a local k3s cluster — that is the primary
- Quick start: development environment, not an optional extra.
- Quick start: **Linux x86_64 with passwordless sudo.** make build imports images via
- Quick start: sudo k3s ctr and the port-forward helper uses setsid, so macOS needs a Linux
- Quick start: VM or an EC2 instance.
- Quick start: uv sync --all-packages --all-groups # both flags, always
- Quick start: aws s3 mb s3://fangorn-dev-local-$USER # local dev uses REAL S3
- Quick start: make setup-env # copies .env.template to .env

## Limitations and caveats

- Fangorn Platform: An intelligence analytics ecosystem for geospatial analysis workflows.
- Fangorn Platform: This repository accompanies the paper
- Fangorn Platform: Fangorn: A Conversational Platform for Geospatial Intelligence Analytics
- Fangorn Platform: (ACM SIGSPATIAL 2026, Demo Track).
- Fangorn Platform: This code is being released solely for academic and scientific reproducibility purposes, in support of the methods and findings described in the associated publication. Pull requests are not being accepted in order to maintain the code exactly as it was used in the paper.
- Fangorn Platform: The code is licensed under CC-BY-NC-4.0 (see LICENSE).

## Evidence and provenance

- README: https://github.com/amazon-science/conversational-geoint-analytics/blob/main/README.md
- README SHA: 1fb1926545c8d78a635864c5627b305715202f2c
- Manifests: Makefile, package.json, pyproject.toml, requirements.txt, packages/sbom-generator/pyproject.toml, src/entmoot/pyproject.toml
- Sampled source files: packages/infrastructure/aws/lib/index.ts, packages/ui/app/hooks/auth/index.ts, packages/ui/app/lib/api/index.ts, packages/ui/app/lib/logging/index.ts
- Git tree state: captured
- Evidence fingerprint: d6488183d5063ca6569aa3b27e06d5bb443f2c2a612bc09d26c559f13678eaa1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
