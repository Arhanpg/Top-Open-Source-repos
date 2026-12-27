# microsoft/BotFramework-Hubot

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BotFramework-Hubot
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:05:20+00:00

## Project purpose

1. Install hubot. Make sure to npm install --save hubot-botframework to add this module.

## Why this project is used

Hubot adapter for botframework

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: CoffeeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: botbuilder, botbuilder-teams, chai, coffee-coverage, coffee-script, coveralls, hubot, istanbul, mocha, mocha-lcov-reporter, parent-require, rewiremock
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

- Common Differences in Hubot running in Slack, Hipchat, other chat platforms and MS Teams: 1. Microsoft Teams uses a push model to send messages. This means that hubots that want to communicate in Teams MUST expose themselves via a public HTTPS endpoint that Microsoft Teams services can push messages to.
- Common Differences in Hubot running in Slack, Hipchat, other chat platforms and MS Teams: 2. The bot MUST be @ mentioned in a channel to receive a message. Microsoft Teams does NOT send all messages to the bot.

## Evidence and provenance

- README: https://github.com/microsoft/BotFramework-Hubot/blob/master/README.md
- README SHA: 6fb744c6212187df342728291b1a3c7abc90241d
- Manifests: package.json
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: c2a1ac81878abe1140f771abf30523c933a74d62cbb0640aad35694642eb63e1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
