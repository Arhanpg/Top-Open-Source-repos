# amazon-connect/terraform-provider-acxd

- Company: Amazon
- Account: amazon-connect
- Repository: https://github.com/amazon-connect/terraform-provider-acxd
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T02:10:16+00:00

## Project purpose

Manage **agentic CX designer** (ACXD) conversational applications in **Amazon Connect Customer** as code.

## Why this project is used

Manage agentic CX designer (ACXD) conversational applications in Amazon Connect Customer as code with Terraform.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Go Template, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/ProtonMail/go-crypto, github.com/agext/levenshtein, github.com/apparentlymart/go-textseg/v15, github.com/cloudflare/circl, github.com/fatih/color, github.com/golang/protobuf, github.com/google/go-cmp, github.com/hashicorp/errwrap, github.com/hashicorp/go-checkpoint, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-cty, github.com/hashicorp/go-hclog, github.com/hashicorp/go-multierror, github.com/hashicorp/go-plugin, github.com/hashicorp/go-retryablehttp, github.com/hashicorp/go-uuid, github.com/hashicorp/go-version, github.com/hashicorp/hc-install, github.com/hashicorp/hcl/v2, github.com/hashicorp/logutils, github.com/hashicorp/terraform-exec, github.com/hashicorp/terraform-json, github.com/hashicorp/terraform-plugin-framework, github.com/hashicorp/terraform-plugin-go, github.com/hashicorp/terraform-plugin-log, github.com/hashicorp/terraform-plugin-sdk/v2, github.com/hashicorp/terraform-plugin-testing, github.com/hashicorp/terraform-registry-address, github.com/hashicorp/terraform-svchost, github.com/hashicorp/yamux, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mitchellh/copystructure, github.com/mitchellh/go-testing-interface, github.com/mitchellh/go-wordwrap, github.com/mitchellh/mapstructure, github.com/mitchellh/reflectwalk, github.com/oklog/run, github.com/vmihailenco/msgpack, github.com/vmihailenco/msgpack/v5, github.com/vmihailenco/tagparser/v2, github.com/zclconf/go-cty, golang.org/x/crypto, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/tools, google.golang.org/appengine, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, internal/client/client.go, internal/client/client_test.go, internal/client/credential_leak_test.go

## Setup and usage

- Quick start: You need an ACXD **API token** (acxd_live_…) and Go 1.21 or newer. Getting the token is a one-time
- Quick start: console step: SUPPORT.md. No AWS credentials are involved.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-connect/terraform-provider-acxd/blob/main/README.md
- README SHA: cd6017cdecfe158d5cfb439e0c90ec887e8b89f4
- Manifests: go.mod
- Sampled source files: main.go, internal/client/client.go, internal/client/client_test.go, internal/client/credential_leak_test.go
- Git tree state: captured
- Evidence fingerprint: 0495b2213b57e52172cbf8e126c2b9b3eca71dfa774c64a5c5e2dd37fb172366

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
