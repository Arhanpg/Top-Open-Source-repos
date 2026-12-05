# Azure/AppConfiguration-GoProvider

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AppConfiguration-GoProvider
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:21:18+00:00

## Project purpose

Azure App Configuration provides centralized configuration storage and management, allowing users to update their configurations without the need to rebuild and redeploy their applications. The App Configuration provider for Go is built on top of the Azure Go SDK and is designed to simplify data consumption in App Configuration with rich features. Users can consume App Configuration key-values as strongly-typed structs with data binding or load them into popular third-party configuration libraries, minimizing code changes. The Go provider offers features such as configuration composition from multiple labels, key prefix trimming, automatic resolution of Key Vault references, feature flags, failover with geo-replication for enhanced reliability, and many more.

## Why this project is used

The configuration provider for consuming data in Azure App Configuration from Go applications.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/Azure/azure-sdk-for-go/sdk/security/keyvault/azsecrets, github.com/Azure/azure-sdk-for-go/sdk/security/keyvault/internal, github.com/go-viper/mapstructure/v2, github.com/stretchr/objx, github.com/stretchr/testify, go.yaml.in/yaml/v3, golang.org/x/net, golang.org/x/sync, golang.org/x/text
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: example/console_app/console_example/main.go, example/console_app/console_example_refresh/main.go, example/gin_web_app/gin-example-refresh/main.go, example/gin_web_app/gin-example/main.go

## Setup and usage

- Installation: go get github.com/Azure/AppConfiguration-GoProvider/azureappconfiguration
- Getting Started: Official documentation on how to use the Azure App Configuration provider is available in the following quickstarts:
- Getting Started: - Create a Go console app with Azure App Configuration
- Getting Started: - Enable dynamic configuration refresh in a Go console app
- Getting Started: - Create a Go web app with Azure App Configuration
- Getting Started: - Use dynamic configuration in a Gin web app

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/AppConfiguration-GoProvider/blob/main/README.md
- README SHA: d898c08043da7c0696604a8a726fd99ab98ffd9c
- Manifests: azureappconfiguration/go.mod
- Sampled source files: example/console_app/console_example/main.go, example/console_app/console_example_refresh/main.go, example/gin_web_app/gin-example-refresh/main.go, example/gin_web_app/gin-example/main.go
- Git tree state: captured
- Evidence fingerprint: 136357bf150dfdcac3554997c6664337c494917ed60a3e473cbeaa10d6bc6e16

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
