---
repository: janhq/jan
url: https://github.com/janhq/jan
category: llm-foundation-models
subcategory: local-model-platforms
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, src-tauri/Cargo.toml and LICENSE inspected
---

# janhq/jan

**GitHub:** [https://github.com/janhq/jan](https://github.com/janhq/jan)  
**Category:** LLM and foundation-model ecosystem / local model platforms  
**Default branch:** `main`  
**Audit status:** Manual static review of desktop/mobile app documentation, JavaScript workspace, Rust/Tauri configuration and license. No installer, local model or API server was run.

## Technology stack

- **Desktop/mobile shell:** Tauri 2 with a Rust backend; `src-tauri/Cargo.toml` declares Rust 1.88 and native application features.
- **Frontend/tooling:** Node.js 20+, Yarn 4.5.3 and a JavaScript/TypeScript monorepo with `core`, `web-app`, extensions and packages workspaces.
- **Local inference:** llama.cpp integration; MLX integration is a macOS/Apple-Silicon-specific dependency.
- **Agent integration:** Model Context Protocol (MCP), Agent Client Protocol (ACP), extension runtime and local agent/tool plugins.
- **Additional native features:** Vector database, RAG, web search, shell/HTTP and model-management plugins.
- **Build:** Tauri CLI, Cargo, platform-specific engine variants (CPU, Vulkan, Metal, CUDA and ROCm/HIP options documented in the README).
- **License:** Apache-2.0, with attribution requested in user-facing documentation by the root LICENSE.

## Core features

- Desktop application for downloading and running open-weight local LLMs.
- Cloud connections to hosted model providers such as OpenAI, Anthropic, Mistral, Groq and others.
- Custom assistants and local model management.
- OpenAI-compatible local API server documented at `localhost:1337`.
- MCP integration and agent/extension capabilities.
- Desktop builds for Windows, macOS and Linux; repository scripts also expose iOS and Android Tauri development/build targets.
- Supports multiple local engine variants, including CPU, Vulkan, Metal, CUDA and ROCm/HIP where built for the host.

## Why and how it is useful

Jan is useful for users who want a graphical local-model environment with control over downloaded models, while still being able to connect hosted providers and expose a local API to other applications. Its extension, RAG, MCP and agent protocols make it a local AI workspace rather than only a chat front end.

## Evidence and verification status

- [Upstream README](https://github.com/janhq/jan/blob/main/README.md)
- [Workspace package manifest](https://github.com/janhq/jan/blob/main/package.json)
- [Rust/Tauri application manifest](https://github.com/janhq/jan/blob/main/src-tauri/Cargo.toml)
- [LICENSE](https://github.com/janhq/jan/blob/main/LICENSE)
- Verified: desktop/local/cloud feature descriptions, workspace/build tools, Tauri/Rust architecture, MCP/ACP dependencies, engine/plugin declarations and Apache-2.0 license.
- **Platform caveat:** MLX is explicitly Apple-Silicon-only in the Rust manifest. CUDA/ROCm/Vulkan engine variants have separate native build requirements; the presence of a variant name does not guarantee a prebuilt binary for every platform.
- **Model licensing caveat:** Jan's application license does not automatically license the model checkpoints it downloads or connects to.
- Not verified: downloaded model quality, local privacy guarantees, installer integrity, engine performance, API security, mobile build success or production deployment.
