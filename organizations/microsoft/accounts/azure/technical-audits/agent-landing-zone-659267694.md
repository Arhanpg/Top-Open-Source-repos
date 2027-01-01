# Azure/agent-landing-zone

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/agent-landing-zone
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:33:37+00:00

## Project purpose

page_type: sample languages: products: urlFragment: agent-landing-zone name: Agent Landing Zone description: Secure, enterprise-ready landing zone for deploying AI agent applications on Microsoft Foundry, with optional network isolation and IaC-first deployment. -->

## Why this project is used

Enterprise-grade landing zone for AI agent applications on Azure. Deploy the secure infrastructure, the agent app, or both — built on Microsoft Foundry and Microsoft Agent Framework, with Zero-Trust networking, observability and IaC.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, PowerShell, HCL, Bicep, Shell, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, azure-ai-projects, azure-appconfiguration, azure-identity, azure-keyvault-secrets, azure-mgmt-appcontainers, azure-mgmt-cognitiveservices, azure-mgmt-cosmosdb, azure-mgmt-resource, click, jinja2, jsonschema, psycopg, python-hcl2, requests, tabulate
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/custom-app/containerapp/src/app.py, samples/custom-app/hosted/src/main.py, config/appdefinition/__main__.py, .github/scripts/issue-triage-label.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/agent-landing-zone/blob/main/README.md
- README SHA: a8255a274588b4592606ccfe7cce0821e49e4c39
- Manifests: config/requirements.txt, util/requirements.txt, .github/scripts/requirements.txt, config/aifoundry/setup.py, config/containerapps/setup.py, config/continuity/setup.py
- Sampled source files: samples/custom-app/containerapp/src/app.py, samples/custom-app/hosted/src/main.py, config/appdefinition/__main__.py, .github/scripts/issue-triage-label.py
- Git tree state: captured
- Evidence fingerprint: fe8424983573571516e04b4d467d504bfdeaf03b6266f91feb17eb1d6a8295df

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
