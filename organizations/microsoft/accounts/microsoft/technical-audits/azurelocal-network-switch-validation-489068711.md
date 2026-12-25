# microsoft/AzureLocal-Network-Switch-Validation

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureLocal-Network-Switch-Validation
- Default branch: release
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:33:05+00:00

## Project purpose

This tool is intended to be used as a device testing tool for Azure Local. For more information on the requirements, please see: Physical network requirements for Azure Local

## Why this project is used

Validates network switch according to the MSFT definitions and Switch Requirements for AzureStack

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/go-pdf/fpdf, github.com/google/gopacket, golang.org/x/image, golang.org/x/net, golang.org/x/sys, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.go, src/featureBGP.go, src/featureDHCP.go, src/featureLLDP.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Host not able to run the tool or alert security scan required: Current version is still beta version, so hasn't been signed, so that cause the alert, but it will be passed if running with administrator level.

## Evidence and provenance

- README: https://github.com/microsoft/AzureLocal-Network-Switch-Validation/blob/release/README.md
- README SHA: 21d02cf469d9f825deb2633e4a69f9129545cc9f
- Manifests: src/go.mod
- Sampled source files: src/main.go, src/featureBGP.go, src/featureDHCP.go, src/featureLLDP.go
- Git tree state: captured
- Evidence fingerprint: ffe37c5c6a31b288b26398170ff57323c8adfd492bf48ca67206944a2688a63f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
