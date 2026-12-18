# awslabs/amazonq.nvim

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazonq.nvim
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:52:12+00:00

## Project purpose

This plugin integrates Amazon Q Developer with Neovim, providing Chat functionality, Inline Code Suggestions, and other Amazon Q capabilities. After installation, authenticate through IAM Identity Center or AWS Builder ID. You can use Amazon Q for free without an AWS account by authenticating with Builder ID.

## Why this project is used

Neovim Plugin for Amazon Q Developer

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Lua, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Quick Start: 1. Install the plugin using your preferred method (see Installation Options)
- Quick Start: 2. Configure the plugin in your Neovim config:
- Quick Start: require('amazonq').setup({
- Quick Start: ssoStartUrl = 'https://view.awsapps.com/start', -- Authenticate with Amazon Q Free Tier
- Quick Start: 3. Run :AmazonQ from any file to start using the plugin
- Minimal Manual Installation: To install and use the plugin, you only need to clone this repo and add in to Neovim runtimepath location:
- Minimal Manual Installation: -- Add the plugin to Neovim's runtimepath
- Minimal Manual Installation: vim.cmd[[set runtimepath+=/path/to/amazonq.nvim]]

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/amazonq.nvim/blob/main/README.md
- README SHA: fd46fdb97a524ed0221dc9f260f8febecd2f9acb
- Manifests: Makefile
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 26efde052930e77657ddb79a2e3b9f8f7512967590e344d4288d6e0bc27017b4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
