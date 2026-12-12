# aws-ia/terraform-aws-datasync

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-datasync
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:57:31+00:00

## Project purpose

This repository contains Terraform code which creates resources required to run a DataSync task to sync data within AWS and from on premises to AWS or vise-versa.

## Why this project is used

This repository contains Terraform code which creates resources required to run a DataSync task to sync data within AWS and from on premises to AWS or vise-versa.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Shell, Dockerfile, Go
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/compute, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/storage, github.com/agext/levenshtein, github.com/apparentlymart/go-textseg/v13, github.com/aws/aws-sdk-go, github.com/bgentry/go-netrc, github.com/davecgh/go-spew, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/go-cmp, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/hashicorp/errwrap, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-getter, github.com/hashicorp/go-multierror, github.com/hashicorp/go-safetemp, github.com/hashicorp/go-version, github.com/hashicorp/hcl/v2, github.com/hashicorp/terraform-json, github.com/jinzhu/copier, github.com/jmespath/go-jmespath, github.com/klauspost/compress, github.com/mattn/go-zglob, github.com/mitchellh/go-homedir, github.com/mitchellh/go-testing-interface, github.com/mitchellh/go-wordwrap, github.com/pmezard/go-difflib, github.com/stretchr/testify, github.com/tmccombs/hcl2json, github.com/ulikunitz/xz, github.com/zclconf/go-cty, go.opencensus.io, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/text, golang.org/x/xerrors, google.golang.org/api, google.golang.org/appengine, google.golang.org/genproto, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v3
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh

## Setup and usage

- Usage with DataSync Locations and Task Module: - Link to EFS to S3 same account sync example for in-cloud transfers : efs-to-s3
- Other usage examples with DataSync Locations and Task module: - Link to S3 to S3 same account sync example for in-cloud transfers : s3-to-s3

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-datasync/blob/main/README.md
- README SHA: 3b19c66cf6257f8fe352c09ce417fc43947b1c3b
- Manifests: test/go.mod, .project_automation/functional_tests/Dockerfile, .project_automation/publication/Dockerfile, .project_automation/static_tests/Dockerfile
- Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh
- Git tree state: captured
- Evidence fingerprint: fdcf2e7602479369d10aeed5994bbed7cb2179269af8d4a759d99acdbbbbd343

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
