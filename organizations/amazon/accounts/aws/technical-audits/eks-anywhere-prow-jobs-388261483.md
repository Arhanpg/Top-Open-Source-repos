# aws/eks-anywhere-prow-jobs

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/eks-anywhere-prow-jobs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:13:15+00:00

## Project purpose

This repository contains Prowjob configuration for the Amazon EKS Anywhere project, which includes the eks-anywhere and eks-anywhere-build-tooling repositories. Jobs can be viewed on the EKS installation of Prow, which is available at https://prow.eks.amazonaws.com/.

## Why this project is used

This repository contains Prowjob configurations for Amazon EKS Anywhere. You can view the jobs at https://prow.eks.amazonaws.com.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/storage, contrib.go.opencensus.io/exporter/ocagent, contrib.go.opencensus.io/exporter/prometheus, github.com/GoogleCloudPlatform/testgrid, github.com/andygrunwald/go-jira, github.com/antlr4-go/antlr/v4, github.com/aws/aws-sdk-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/feature/s3/manager, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/eks-distro-prow-jobs, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/blendle/zapdriver, github.com/bombsimon/logrusr/v4, github.com/census-instrumentation/opencensus-proto, github.com/cespare/xxhash/v2, github.com/cjwagner/httpcache, github.com/danwakefield/fnmatch, github.com/davecgh/go-spew, github.com/denormal/go-gitignore, github.com/dgrijalva/jwt-go/v4, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fatih/structs, github.com/felixge/fgprof, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fvbommel/sortorder, github.com/fxamacker/cbor/v2, github.com/ghodss/yaml, github.com/go-kit/log, github.com/go-logfmt/logfmt, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gogo/protobuf, github.com/golang-jwt/jwt, github.com/golang/groupcache, github.com/golang/protobuf, github.com/gomodule/redigo, github.com/google/btree, github.com/google/cel-go, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/go-querystring, github.com/google/gofuzz, github.com/google/pprof, github.com/google/s2a-go, github.com/google/uuid, github.com/google/wire, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-retryablehttp, github.com/hashicorp/golang-lru, github.com/jmespath/go-jmespath, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/mattn/go-zglob, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/peterbourgon/diskv, github.com/pkg/errors, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/prometheus/statsd_exporter, github.com/shurcooL/githubv4, github.com/shurcooL/graphql, github.com/sirupsen/logrus, github.com/spf13/pflag, github.com/stoewer/go-strcase, github.com/tektoncd/pipeline
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/lint_prowjobs/main.go, templater/main.go, scripts/go.sh, templater/jobs/jobs.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: If you discover a potential security issue in this project, or think you may
- Security: have discovered a security issue, we ask that you notify AWS Security via our
- Security: [vulnerability reporting
- Security: page](http://aws.amazon.com/security/vulnerability-reporting/). Please do
- Security: **not** create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/aws/eks-anywhere-prow-jobs/blob/main/README.md
- README SHA: 7cb119806b00c5a3f59bde25bbacb7341439e266
- Manifests: go.mod, Makefile, templater/Makefile
- Sampled source files: scripts/lint_prowjobs/main.go, templater/main.go, scripts/go.sh, templater/jobs/jobs.go
- Git tree state: captured
- Evidence fingerprint: 10f547b0936129f93b088d41c2fd42afb081a4d329f59210962e97044c6a04f3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
