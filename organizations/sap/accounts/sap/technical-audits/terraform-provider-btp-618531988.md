# SAP/terraform-provider-btp

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/terraform-provider-btp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:39:21+00:00

## Project purpose

The Terraform provider for SAP BTP allows the management of resources on the SAP Business Technology Platform via Terraform.

## Why this project is used

Terraform provider for SAP BTP

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL, Go Template, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/ProtonMail/go-crypto, github.com/agext/levenshtein, github.com/apparentlymart/go-textseg/v15, github.com/cloudflare/circl, github.com/danieljoos/wincred, github.com/fatih/color, github.com/godbus/dbus/v5, github.com/golang/protobuf, github.com/google/go-cmp, github.com/hashicorp/errwrap, github.com/hashicorp/go-checkpoint, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-cty, github.com/hashicorp/go-hclog, github.com/hashicorp/go-multierror, github.com/hashicorp/go-plugin, github.com/hashicorp/go-retryablehttp, github.com/hashicorp/go-uuid, github.com/hashicorp/go-version, github.com/hashicorp/hc-install, github.com/hashicorp/hcl/v2, github.com/hashicorp/logutils, github.com/hashicorp/terraform-exec, github.com/hashicorp/terraform-json, github.com/hashicorp/terraform-plugin-framework, github.com/hashicorp/terraform-plugin-framework-jsontypes, github.com/hashicorp/terraform-plugin-framework-timeouts, github.com/hashicorp/terraform-plugin-framework-validators, github.com/hashicorp/terraform-plugin-go, github.com/hashicorp/terraform-plugin-log, github.com/hashicorp/terraform-plugin-sdk/v2, github.com/hashicorp/terraform-plugin-testing, github.com/hashicorp/terraform-registry-address, github.com/hashicorp/terraform-svchost, github.com/hashicorp/yamux, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mitchellh/copystructure, github.com/mitchellh/go-testing-interface, github.com/mitchellh/go-wordwrap, github.com/mitchellh/mapstructure, github.com/mitchellh/reflectwalk, github.com/oklog/run, github.com/stretchr/testify, github.com/vmihailenco/msgpack, github.com/vmihailenco/msgpack/v5, github.com/vmihailenco/tagparser/v2, github.com/zalando/go-keyring, github.com/zclconf/go-cty, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/tools, google.golang.org/appengine, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/dnaeon/go-vcr.v3, gopkg.in/yaml.v3, software.sslmate.com/src/go-pkcs12
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, .devcontainer/scripts/install-tflint.sh, .devcontainer/scripts/install-xdg.sh, .github/scripts/fixtureDriftDetect.sh

## Setup and usage

- Usage of the Provider: Refer to the Quick Start Guide for instructions to efficiently begin utilizing the Terraform Provider for BTP. For the best experience using the Terraform Provider for SAP BTP, we recommend applying the common best practices for Terraform adoption as described in the Hashicorp documentation.

## Limitations and caveats

- OpenTofu Compatibility: The Terraform Provider for SAP BTP supports OpenTofu under the following conditions:
- OpenTofu Compatibility: 1. **Drop-In Replacement**: The provider can be used with OpenTofu CLI as a direct replacement for HashiCorp Terraform CLI without modifications.
- OpenTofu Compatibility: 2. **Feature Limitations**: The provider does not support OpenTofu specific features or functions outside the standard Terraform functionality.
- OpenTofu Compatibility: 3. **Issue Reporting**: Any issues reported for the Terraform Provider for SAP BTP will only be addressed if they are reproducible using the Terraform CLI.

## Evidence and provenance

- README: https://github.com/SAP/terraform-provider-btp/blob/main/README.md
- README SHA: 3d745c7fad55612de735c087017b9266360d0f59
- Manifests: go.mod, Makefile
- Sampled source files: main.go, .devcontainer/scripts/install-tflint.sh, .devcontainer/scripts/install-xdg.sh, .github/scripts/fixtureDriftDetect.sh
- Git tree state: captured
- Evidence fingerprint: ecc46081aa8f73c4c083c161af2eabca3e80ca04fa0e891def4df3ff6364b506

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
