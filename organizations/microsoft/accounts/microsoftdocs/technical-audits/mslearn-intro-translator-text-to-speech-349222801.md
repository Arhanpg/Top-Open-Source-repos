# MicrosoftDocs/mslearn-intro-translator-text-to-speech

- Company: Microsoft
- Account: MicrosoftDocs
- Repository: https://github.com/MicrosoftDocs/mslearn-intro-translator-text-to-speech
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:49:22+00:00

## Project purpose

This repo contains the code for the MS Learn Text to speech, translator demo.

## Why this project is used

This repo contains the code for the MS Learn Text to speech, translator demo.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, C#, CSS, Shell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, classnames, react, react-dom, react-scripts, react-typing-effect, react-typist, use-onclickoutside, web-vitals
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/ClientApp/src/api/index.js, src/ClientApp/src/App.js, src/ClientApp/src/components/formControls/index.js, src/ClientApp/src/components/index.js

## Setup and usage

- Getting started: The first thing you need to do is add various secrets to your app replacing the values in {} from the Azure Portal:
- Getting started: dotnet user-secrets set SpeechService:Region "{speechServiceRegion}"
- Getting started: dotnet user-secrets set SpeechService:ApiKey "{speechServiceApiKey}"
- Getting started: dotnet user-secrets set BlobStorage:ConnectionString "{blobStorageConnectionString}"
- Getting started: dotnet user-secrets set BlobStorage:ContainerName "{blobStorageContainerName}"
- Getting started: dotnet user-secrets set Translator:Region "{translatorRegion}"
- Getting started: dotnet user-secrets set Translator:ApiKey "{translatorServiceApiKey}"
- Getting started: To run the app with live reload run the following:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/MicrosoftDocs/mslearn-intro-translator-text-to-speech/blob/main/README.md
- README SHA: 7a2cad6cd7a69ad8e3c416f485eb4c759df9b39b
- Manifests: src/ClientApp/package.json
- Sampled source files: src/ClientApp/src/api/index.js, src/ClientApp/src/App.js, src/ClientApp/src/components/formControls/index.js, src/ClientApp/src/components/index.js
- Git tree state: captured
- Evidence fingerprint: 00d0bfd5da94c664ded3c0affaca6f42695bba1f6582a9f2f6c5e1bb0153c0ac

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
