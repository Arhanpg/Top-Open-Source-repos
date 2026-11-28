# aws-amplify/discord-bot

- Company: Amazon
- Account: aws-amplify
- Repository: https://github.com/aws-amplify/discord-bot
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:00:10+00:00

## Project purpose

This repository contains the source code for the AWS Amplify Discord Server's bot!

## Why this project is used

Discord bot for the AWS Amplify Discord Server

## Core features

- auto-threads "help" channels; if a channel follows the -help naming convention messages will automatically get converted into threads: auto-threads "help" channels; if a channel follows the -help naming convention messages will automatically get converted into threads
  - Evidence: README.md#Features
- thread data is tracked by title, original poster ID, and whether the thread is solved (GET /api/questions): thread data is tracked by title, original poster ID, and whether the thread is solved (GET /api/questions)
  - Evidence: README.md#Features
- dashboard component to visualize questions and channel "health": dashboard component to visualize questions and channel "health"
  - Evidence: README.md#Features
- support for GitHub to Discord webhooks (used for posting release notes): support for GitHub to Discord webhooks (used for posting release notes)
  - Evidence: README.md#Features
- command: /admin mirror accepts a REPOSITORY and posts the thread to GitHub Discussions: command: /admin mirror accepts a REPOSITORY and posts the thread to GitHub Discussions
  - Evidence: README.md#Features
- command: /contribute - accepts an Amplify project argument and returns the GitHub contribution URL: command: /contribute - accepts an Amplify project argument and returns the GitHub contribution URL
  - Evidence: README.md#Features
- command: /github - accepts an Amplify project argument and returns the GitHub repository URL: command: /github - accepts an Amplify project argument and returns the GitHub repository URL
  - Evidence: README.md#Features
- command: /giverole - accepts a ROLE and USER argument to grant a role (NOTE: this command is disabled by default for @everyone): command: /giverole - accepts a ROLE and USER argument to grant a role (NOTE: this command is disabled by default for @everyone)
  - Evidence: README.md#Features
- command: /login sends an ephemeral link to login to GitHub and link accounts: command: /login sends an ephemeral link to login to GitHub and link accounts
  - Evidence: README.md#Features
- command: /thread - command suite for thread owners: command: /thread - command suite for thread owners
  - Evidence: README.md#Features
- /thread rename - allows thread owners to rename their threads: /thread rename - allows thread owners to rename their threads
  - Evidence: README.md#Features
- /thread archive - allows thread owners to optionally archive their thread: /thread archive - allows thread owners to optionally archive their thread
  - Evidence: README.md#Features
- /thread solved - allows thread owners to mark their question (thread) as "solved", which changes prepended ? with ✅: /thread solved - allows thread owners to mark their question (thread) as "solved", which changes prepended ? with ✅
  - Evidence: README.md#Features
- /thread reopen - allows thread owners to "reopen" their question (thread), which changes prepended ✅ with ?: /thread reopen - allows thread owners to "reopen" their question (thread), which changes prepended ✅ with ?
  - Evidence: README.md#Features
- supports multiple guilds: supports multiple guilds
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, Svelte, JavaScript, Dockerfile, CSS, Shell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @auth/core, @auth/sveltekit, @aws-amplify/discord-bot-scripts, @aws-amplify/discord-bot-support, @aws-amplify/discord-bot-tsconfig, @aws-crypto/sha256-js, @aws-sdk/client-ssm, @carbon/charts, @carbon/charts-svelte, @carbon/styles, @discordjs/builders, @discordjs/rest, @faker-js/faker, @next-auth/prisma-adapter, @octokit/auth-app, @octokit/graphql, @octokit/rest, @playwright/test, @prisma/client, @sveltejs/adapter-node, @sveltejs/kit, @sveltejs/vite-plugin-svelte, @types/cookie, @types/express, @types/node, @types/prettier, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, carbon-components-svelte, carbon-icons-svelte, carbon-preprocess-svelte, command-line-args, command-line-commands, command-line-usage, constructs, cookie, d3, d3-cloud, d3-sankey, discord-api-types, discord.js, esbuild, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-svelte3, express, fast-glob, jsdom, lint-staged, picocolors, prettier, prettier-plugin-svelte, prisma, rimraf, source-map-support, svelte, svelte-check, tasuku, tslib, typescript, uuid, vite, vite-node, vitest, zod
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: apps/discord-bot-frontend/src/lib/discord/index.ts, apps/discord-bot-frontend/src/lib/features/index.ts, apps/discord-bot-frontend/src/server.ts, cdk/src/app.ts

## Setup and usage

- Quick Start: 1. gh repo fork aws-amplify/discord-bot
- Quick Start: 3. Using .env.sample as a template, create a .env file and add necessary Discord environment values
- Quick Start: 4. Run the application with pnpm dev
- Quick Start: 5. As the server owner navigate to http://localhost:3000/, log in, and visit /admin to configure the instance

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-amplify/discord-bot/blob/main/README.md
- README SHA: eba97ac4fe9dff51e1306300ec56ba3df75cc5bc
- Manifests: Dockerfile, package.json, cdk/package.json, apps/discord-bot-frontend/package.json, packages/scripts/package.json, packages/support/package.json
- Sampled source files: apps/discord-bot-frontend/src/lib/discord/index.ts, apps/discord-bot-frontend/src/lib/features/index.ts, apps/discord-bot-frontend/src/server.ts, cdk/src/app.ts
- Git tree state: captured
- Evidence fingerprint: a43ee1eaae2481d26298b0c80ac1dd62defc3e58c3239eaddb37bcc810300d0f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
