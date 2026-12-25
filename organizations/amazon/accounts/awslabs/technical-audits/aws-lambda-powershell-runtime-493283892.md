# awslabs/aws-lambda-powershell-runtime

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-lambda-powershell-runtime
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:23:32+00:00

## Project purpose

This PowerShell custom runtime for AWS Lambda enables running Lambda functions written in PowerShell to process events.

## Why this project is used

This new PowerShell custom runtime for AWS Lambda makes it even easier to run Lambda functions written in PowerShell to process events.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell, C#, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: powershell-runtime/source/PowerShellLambdaContext.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-lambda-powershell-runtime/blob/main/README.md
- README SHA: 9cdef24c49caef16569ef80d019d9c1ccf4b46a4
- Manifests: examples/demo-container-image-all-aws-sdk/Dockerfile, examples/demo-container-images-shared/Dockerfile, powershell-modules/VMwarePowerCLI/Makefile, powershell-runtime/source/Makefile, examples/demo-container-images-shared/powershell-modules-aws-tools/Dockerfile, examples/demo-container-images-shared/powershell-runtime/Dockerfile
- Sampled source files: powershell-runtime/source/PowerShellLambdaContext.cs
- Git tree state: captured
- Evidence fingerprint: eed6bb33b026e25e73ef5087f44dd785f34a35a1009190362018710000c54805

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
