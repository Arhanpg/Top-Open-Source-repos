# aws/nova-act-extension

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/nova-act-extension
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:28:40+00:00

## Project purpose

Amazon Nova Act is available as an AWS service to build and manage fleets of reliable AI agents for automating production UI workflows at scale. Nova Act completes repetitive UI workflows in the browser and escalates to a human supervisor when appropriate. You can define workflows by combining the flexibility of natural language with Python code. Start by exploring in the web playground at nova.amazon.com/act, develop and debug in your IDE, deploy to AWS, and monitor your workflows in the AWS Console, all in just a few steps.

## Why this project is used

Amazon Nova Act is an AWS service for building and deploying highly reliable AI agents that automate UI-based workflows at scale.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, CSS, Python, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-sts, @aws-sdk/credential-providers, @eslint/js, @monaco-editor/loader, @pmmmwh/react-refresh-webpack-plugin, @trivago/prettier-plugin-sort-imports, @types/lodash, @types/mocha, @types/node, @types/react, @types/react-dom, @types/sinon, @types/vscode, @types/vscode-webview, @types/which, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vscode/test-cli, @vscode/test-electron, @vscode/vsce, bufferutil, css-loader, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier, eslint-plugin-promise, eslint-plugin-sonarjs, eslint-plugin-sort-keys-fix, eslint-plugin-unicorn, eslint-plugin-unused-imports, glob, globals, husky, lint-staged, lodash, mocha, monaco-editor, nyc, prettier, react, react-dom, react-refresh, react-refresh-typescript, sinon, style-loader, ts-loader, typescript, utf-8-validate, webpack, webpack-cli, webpack-dev-server, which, ws
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/components/index.ts, src/core/commands/index.ts, src/core/integration/index.ts, src/chatTemplate/novaActV1.ts

## Setup and usage

- Installation: Install the extension and open the welcome page for an interactive walkthrough. You can also run Nova Act: Start Walkthrough from the Command Palette (Cmd+Shift+P / Ctrl+Shift+P) anytime.
- Installation: The extension auto-detects Python 3.10+. If needed, manually configure your Python interpreter through your IDE's settings. See Setting Python Interpreter for details.
- UV Python Installation Issues: If you installed Python using uv (a fast Python package installer), you may encounter virtual environment creation errors during Nova Act setup.
- UV Python Installation Issues: - Error message: Command '[.../.nova-act-env/bin/python', '-m', 'ensurepip', ...]' returned non-zero exit status 1
- UV Python Installation Issues: - Fresh installation fails during "Creating virtual environment" step
- UV Python Installation Issues: UV-installed Python distributions are optimized for UV's workflow and may lack the ensurepip module required for standard Python virtual environment creation.
- UV Python Installation Issues: The Nova Act extension currently requires Python installed via Homebrew, system package managers, or python.org installers. UV-installed Python is not yet supported.
- UV Python Installation Issues: **Recommended Solutions:**

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/nova-act-extension/blob/main/README.md
- README SHA: 6f3e1ed1f367133cb0162f7da22905fc5ce45a1a
- Manifests: package.json
- Sampled source files: src/components/index.ts, src/core/commands/index.ts, src/core/integration/index.ts, src/chatTemplate/novaActV1.ts
- Git tree state: captured
- Evidence fingerprint: 439f4060e6d31efb0ddd7f491613694a13f04aa15b423a224e94197262b81ddf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
