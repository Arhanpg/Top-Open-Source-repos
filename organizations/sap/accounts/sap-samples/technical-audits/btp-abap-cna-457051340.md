# SAP-samples/btp-abap-cna

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/btp-abap-cna
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:58:32+00:00

## Project purpose

This is a reference application to demonstrate the cloud native capabilities of the ABAP RESTfull Application Programming Model (RAP) leveraging all available runtimes from SAP Business Technology Platform (Cloud Foundry, ABAP and Kyma) and some additional services such as Destination and Event Mesh.

## Why this project is used

A sample bonus calculation app,  written in RAP on SAP BTP ABAP Environment, consuming SAP Kyma and Cloud Foundry services.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: ABAP CDS, ABAP, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: axios, body-parser, cors, express, moment
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: whproxy/app.js, serverless/bonus-calc.js

## Setup and usage

- Download and Installation: * Connect to Cloud Project to BTP ABAP Environment
- Download and Installation: * Link this Git Repo to the abapGit in Eclipse, checking the "Pull after link" option
- Download and Installation: * Activate all artifacts from the packge into which you pulled the code in your ABAP Environment
- Download and Installation: * Open the service binding: Z_SB_BONUS_CALCULATION_SA and click "Publish"
- Download and Installation: * Right clikc the BonusCalculation entity and select Open "Open Fiori Elements App Preview"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/btp-abap-cna/blob/main/README.md
- README SHA: 069531fc71bb30b2d7822cc258a48fb66873c68f
- Manifests: whproxy/package.json
- Sampled source files: whproxy/app.js, serverless/bonus-calc.js
- Git tree state: captured
- Evidence fingerprint: 461914d265e81a7ead8bd44443c6536cc69b9ae3cb3950aed8dd0f86bcd0ca1b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
