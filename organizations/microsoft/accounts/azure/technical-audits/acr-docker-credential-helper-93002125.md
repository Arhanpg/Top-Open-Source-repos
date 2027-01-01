# Azure/acr-docker-credential-helper

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/acr-docker-credential-helper
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T09:59:51+00:00

## Project purpose

The ACR Docker Credential Helper allows users to sign-in to the Azure Container Registry service using their Azure Active Directory (AAD) credentials. This credential helper is in charge of ensuring that the stored credentials are valid, and when required it also renews the credentials for a repository.

## Why this project is used

This is a wrapper for Docker Credential helpers created by Azure Container Registry (ACR) team. This tool allows Azure Active Directory (AAD) based login

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, PowerShell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/config-edit/program.go, src/config-edit/program_test.go, src/docker-credential-acr/acr_login.go, src/docker-credential-acr/helper_osxkeychain.go

## Setup and usage

- Installation: For Windows, run the powershell installation script in administrator mode:
- Installation: iex ([System.Text.Encoding]::UTF8.GetString((Invoke-WebRequest -Uri https://aka.ms/acr/installaad/win).Content))
- Installation: For Linux and macOS, run the bash installation script:
- Installation: curl -L https://aka.ms/acr/installaad/bash | /bin/bash
- Usage: After installing the ACR Docker Credential Helper, login to an Azure Container Registry using the Azure CLI:
- Usage: After that, you will be able to use docker normally. This credential helper will help maintaining your credentials.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/acr-docker-credential-helper/blob/master/README.md
- README SHA: 7a94237fa4c283b119977a11e159452107b05e35
- Manifests: Dockerfile, Makefile
- Sampled source files: src/config-edit/program.go, src/config-edit/program_test.go, src/docker-credential-acr/acr_login.go, src/docker-credential-acr/helper_osxkeychain.go
- Git tree state: captured
- Evidence fingerprint: 5d256a405ad02919f8444e4a66621b3084734f1292243eaa8063ee9450c6c829

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
