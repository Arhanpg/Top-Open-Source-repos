# google/certificate-maker

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/certificate-maker
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:39:23+00:00

## Project purpose

Certificate Maker is an experimental tool for turning HTML templates into PDF files. It pulls data from a CSV or Google Sheet, updates the data source with references to the generated PDF files, and optionally uploads the PDF files to Google Drive.

## Why this project is used

An experimental tool for turning HTML templates into PDF files.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell, HTML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: camelcase, commander, csv, googleapis, he, npm, nunjucks, puppeteer, puppeteer-core, sanitize-filename, yaml, yarn
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.js, data_source.js, file_generator.js, google_client.js

## Setup and usage

- Getting Started: If things are setup properly, you should be able to run the following command
- Getting Started: ./index.js --csv_file docs/example.csv --no-upload
- Getting Started: After you've configured Certificate Maker to connect with Google Drive, you can
- Getting Started: issue commands such as:
- Getting Started: ./index.js --google_sheet_id [...] --worksheet [...] --google_folder_id [...]
- Getting Started: Once things are running, you can experiment with creating templates, and
- Getting Started: adjusting configuration files!
- Installation on Mac OS X: 1. Clone the repository into your local environment: git clone

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/certificate-maker/blob/master/README.md
- README SHA: 2e1b031b0fbc6c1255fa5cac32b92a98a9a7946a
- Manifests: Dockerfile, package.json
- Sampled source files: index.js, data_source.js, file_generator.js, google_client.js
- Git tree state: captured
- Evidence fingerprint: 5a045046029b898d98beac61fa01c281a5fe5d1beaf05a38d6dec05741df5c2a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
