# SAP/generative-ai-toolkit-for-sap-hana-cloud

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/generative-ai-toolkit-for-sap-hana-cloud
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:10:27+00:00

## Project purpose

Generative AI Client for SAP HANA Cloud is an extension of the existing HANA ML Python client library, mainly focusing on GenAI and related use cases. It includes many leading-edge GenAI related open source libraries and provides seamless integration with HANA ML, HANA vector engine, and other SAP GenAI Hub SDK, see our Introduction, Notebook and Documentation.

## Why this project is used

Generative AI Client for SAP HANA Cloud is an extension of the existing HANA ML Python client library, mainly focusing on GenAI and related use cases. It includes many leading-edge GenAI related open source libraries and provides seamless integration with HANA ML, HANA vector engine, and other SAP GenAI Hub SDK.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, TypeScript, CAP CDS, Batchfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: @dprint/formatter, @dprint/typescript, @esfx/canceltoken, @eslint/js, @octokit/rest, @types/chai, @types/diff, @types/minimist, @types/mocha, @types/ms, @types/node, @types/source-map-support, @types/which, @typescript-eslint/rule-tester, @typescript-eslint/type-utils, @typescript-eslint/utils, azure-devops-node-api, c8, chai, chalk, chokidar, diff, dprint, esbuild, eslint, eslint-formatter-autolinkable-stylish, eslint-plugin-regexp, fast-xml-parser, fastmcp, glob, globals, hana-ml, hereby, jsonc-parser, knip, langchain-community, langchain-hana, langchain-text-splitters, minimist, mocha, mocha-fivemat-progress-reporter, monocart-coverage-reports, ms, numpy, pandas, playwright, pydantic, source-map-support, tslib, typescript, typescript-eslint, which
- Build/package tools: npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: nutest/testscripts/bas/src/qa_bot.ts, nutest/testscripts/bas/src/test.ts, src/hana_ai/__init__.py, src/hana_ai/agents/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- MCP transport and vector-store security defaults: Environment-built HANA connections and runtime connection updates explicitly enable
- MCP transport and vector-store security defaults: TLS encryption and certificate validation by default, including omitted/null update
- MCP transport and vector-store security defaults: options. Configure the required trust material. Runtime admin tools remain host-opt-in
- MCP transport and vector-store security defaults: and require authentication over HTTP; remote MCP also requires HTTPS termination.
- MCP transport and vector-store security defaults: The HTTP client's insecure-network override requires the actual Boolean
- MCP transport and vector-store security defaults: allow_insecure_http=True, not a string such as "false". Stdio profiles must point
- MCP transport and vector-store security defaults: to trusted executables and arguments; shell interpreters and Windows batch/PowerShell
- MCP transport and vector-store security defaults: scripts are rejected even when listed in a profile. Keep those executables, scripts,

## Evidence and provenance

- README: https://github.com/SAP/generative-ai-toolkit-for-sap-hana-cloud/blob/main/README.md
- README SHA: cae1cf057f247ca8ced99dbb8d9d873acee0ea16
- Manifests: Makefile, pyproject.toml, requirements.txt, nutest/testscripts/bas/package.json, nutest/testscripts/bas/cap/my_project/package.json, nutest/testscripts/bas/node_modules/typescript/package.json
- Sampled source files: nutest/testscripts/bas/src/qa_bot.ts, nutest/testscripts/bas/src/test.ts, src/hana_ai/__init__.py
- Git tree state: captured
- Evidence fingerprint: 349a1539d2e78fe451ab94ace1ba312bf45b5abd7ec8d18765d5566996f12f7e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
