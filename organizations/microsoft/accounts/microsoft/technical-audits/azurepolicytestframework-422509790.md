# microsoft/AzurePolicyTestFramework

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzurePolicyTestFramework
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:18:25+00:00

## Project purpose

** Important note: this repository does not have CSS support **

## Why this project is used

A command line tool to test Azure Policy relying on Terraform + Golang

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Go
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/storage, github.com/BurntSushi/toml, github.com/aws/aws-sdk-go, github.com/bgentry/go-netrc, github.com/davecgh/go-spew, github.com/golang/groupcache, github.com/golang/protobuf, github.com/googleapis/gax-go/v2, github.com/gruntwork-io/terratest, github.com/hashicorp/go-checkpoint, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-getter, github.com/hashicorp/go-safetemp, github.com/hashicorp/go-uuid, github.com/hashicorp/go-version, github.com/hashicorp/terraform-exec, github.com/hashicorp/terraform-json, github.com/jmespath/go-jmespath, github.com/jstemmer/go-junit-report, github.com/klauspost/compress, github.com/mitchellh/go-homedir, github.com/mitchellh/go-testing-interface, github.com/pmezard/go-difflib, github.com/stretchr/testify, github.com/ulikunitz/xz, github.com/zclconf/go-cty, go.opencensus.io, golang.org/x/crypto, golang.org/x/exp, golang.org/x/lint, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/text, golang.org/x/tools, google.golang.org/api, google.golang.org/appengine, google.golang.org/genproto, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v2, gopkg.in/yaml.v3, honnef.co/go/tools
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/policyTester/main.go, pkg/tester/config.go, pkg/tester/goTest.go, pkg/tester/runner.go

## Setup and usage

- Usage: For each test case, the following directory structure must be created:
- Usage: | | +-- terraform files to setup the policy
- Usage: | +-- terraform files for test cases
- Usage: Note: the definition of the policy and the content of the terraform test code is up to you. The folders policy_defintions and test aim to be used as examples.
- Usage: You may define policies in Json (see policy_defintions/location), in TF (any other definition), in ARM template or whatever suits your need as long as you are able to wrap it in Terraform.
- Usage: Additionally, a .yaml configuration file must describe the test as following:
- Usage: name: Name of the test
- Usage: - key: variable name in TF

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AzurePolicyTestFramework/blob/main/README.md
- README SHA: f978ed7ecf348d537c12075bcccedc2d67b00aab
- Manifests: go.mod
- Sampled source files: cmd/policyTester/main.go, pkg/tester/config.go, pkg/tester/goTest.go, pkg/tester/runner.go
- Git tree state: captured
- Evidence fingerprint: 57801fd8805de8099cb61d621f7dd2db75cfd341f3aa79c257408640b5056c61

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
