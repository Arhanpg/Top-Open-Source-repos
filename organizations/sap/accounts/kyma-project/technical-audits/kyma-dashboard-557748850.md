# kyma-project/kyma-dashboard

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/kyma-dashboard
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:14:14+00:00

## Project purpose

This project contains configuration and extensions neccessary to deploy Busola on dev, stage and prod environments.

## Why this project is used

This is the main repository for the SAP BTP, Kyma runtime Dashboard

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: cypress, cypress-file-upload, gulp, gulp-clean, gulp-concat, husky, js-yaml, lint-staged, node-fetch, prettier
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .githooks/pre-commit.d/01-prepare-extensibility.sh, .github/scripts/check-extensibility.sh, .github/scripts/setup-busola.sh, .github/scripts/setup-kyma.sh

## Setup and usage

- Installation: To install dependencies, run the npm install command.
- Usage: You can run Kyma Dashboard locally with configuration of one of following enviroments: . First prepare extensions for the environment you wish to access: dev, stage or prod.
- Usage: Then build docker image for the same env.
- Usage: Finally run coresponding docker image.
- Usage: TARGET=local ENV=$ENV make build
- Usage: docker run --rm -it -p 3001:3001 -e DOCKER_DESKTOP_CLUSTER=true --pid=host --name kyma-dashboard kyma-dashboard-local-$ENV
- Usage: To run Kyma Dashboard from a PR run this command
- Usage: docker run --rm -it -p 3001:3001 -e DOCKER_DESKTOP_CLUSTER=true --pid=host --name kyma-dashboard europe-docker.pkg.dev/kyma-project/dev/kyma-dashboard-local-dev:PR-$PR_NUMBER

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/kyma-dashboard/blob/main/README.md
- README SHA: 4386eb401dc0b9a296cc64126f9102288e26a650
- Manifests: Makefile, package.json, tests/package.json
- Sampled source files: .githooks/pre-commit.d/01-prepare-extensibility.sh, .github/scripts/check-extensibility.sh, .github/scripts/setup-busola.sh, .github/scripts/setup-kyma.sh
- Git tree state: captured
- Evidence fingerprint: 1138c676e64203f4ac99444a841f75c8502749c05ea138168a65dd7f421ff84d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
