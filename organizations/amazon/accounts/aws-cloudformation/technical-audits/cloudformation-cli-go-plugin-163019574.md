# aws-cloudformation/cloudformation-cli-go-plugin

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/cloudformation-cli-go-plugin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T15:50:17+00:00

## Project purpose

The CloudFormation CLI (cfn) allows you to author your own resource providers that can be used by CloudFormation.

## Why this project is used

The CloudFormation Provider Development Toolkit Go Plugin allows you to autogenerate Go code based on an input schema.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/avast/retry-go, github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go, github.com/golang/protobuf, github.com/google/go-cmp, github.com/google/go-github, github.com/google/go-querystring, github.com/google/uuid, github.com/jmespath/go-jmespath, github.com/segmentio/ksuid, golang.org/x/net, golang.org/x/oauth2, google.golang.org/appengine, google.golang.org/protobuf, gopkg.in/validator.v2
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cfn/callback/callback.go, cfn/callback/callback_notag.go, cfn/callback/callback_test.go, cfn/callback/status.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/cloudformation-cli-go-plugin/blob/master/README.md
- README SHA: e6328a34b582e0613bc0f0d207ce9e0448b9c7e0
- Manifests: go.mod, setup.py, examples/github-repo/Makefile, python/rpdk/go/templates/Makefile
- Sampled source files: cfn/callback/callback.go, cfn/callback/callback_notag.go, cfn/callback/callback_test.go, cfn/callback/status.go
- Git tree state: captured
- Evidence fingerprint: 399a5d92cf0b8781ae63ab0a9a9bc065e6f603b91e7ed9b7db4fd2b35a50593a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
