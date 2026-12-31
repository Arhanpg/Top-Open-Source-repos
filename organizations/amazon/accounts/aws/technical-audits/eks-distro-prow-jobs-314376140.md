# aws/eks-distro-prow-jobs

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/eks-distro-prow-jobs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:07:52+00:00

## Project purpose

This repository contains Prow Job configuration for the EKS installation of Prow, which is available at https://prow.eks.amazonaws.com/.

## Why this project is used

This repository contains Prow Job configuration for the EKS Distro installation of Prow, which is available at https://prow.eks.amazonaws.com/.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/storage, contrib.go.opencensus.io/exporter/ocagent, contrib.go.opencensus.io/exporter/prometheus, github.com/GoogleCloudPlatform/testgrid, github.com/andygrunwald/go-jira, github.com/aws/aws-sdk-go, github.com/beorn7/perks, github.com/blendle/zapdriver, github.com/census-instrumentation/opencensus-proto, github.com/cespare/xxhash/v2, github.com/danwakefield/fnmatch, github.com/davecgh/go-spew, github.com/denormal/go-gitignore, github.com/dgrijalva/jwt-go/v4, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fatih/structs, github.com/felixge/fgprof, github.com/fsnotify/fsnotify, github.com/fvbommel/sortorder, github.com/ghodss/yaml, github.com/go-kit/log, github.com/go-logfmt/logfmt, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gogo/protobuf, github.com/golang-jwt/jwt, github.com/golang/groupcache, github.com/golang/protobuf, github.com/gomodule/redigo, github.com/google/btree, github.com/google/gnostic, github.com/google/go-cmp, github.com/google/go-containerregistry, github.com/google/go-querystring, github.com/google/gofuzz, github.com/google/pprof, github.com/google/s2a-go, github.com/google/uuid, github.com/google/wire, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go, github.com/googleapis/gax-go/v2, github.com/gopherjs/gopherjs, github.com/gregjones/httpcache, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/errwrap, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-multierror, github.com/hashicorp/go-retryablehttp, github.com/hashicorp/golang-lru, github.com/imdario/mergo, github.com/jmespath/go-jmespath, github.com/josharian/intern, github.com/json-iterator/go, github.com/jtolds/gls, github.com/mailru/easyjson, github.com/mattn/go-zglob, github.com/matttproud/golang_protobuf_extensions, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/opencontainers/go-digest, github.com/peterbourgon/diskv, github.com/pkg/errors, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/prometheus/statsd_exporter, github.com/shurcooL/githubv4, github.com/shurcooL/graphql, github.com/sirupsen/logrus, github.com/smarty/assertions, github.com/spf13/pflag, github.com/tektoncd/pipeline, github.com/trivago/tgo, go.opencensus.io, go.uber.org/atomic, go.uber.org/multierr, go.uber.org/zap, go4.org, gocloud.dev, golang.org/x/crypto, golang.org/x/exp, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/xerrors, gomodules.xyz/jsonpatch/v2, google.golang.org/api
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: linter/main.go, templater/main.go, scripts/buildkitd-entrypoint.sh, scripts/disk-usage-entrypoint.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: If you discover a potential security issue in this project, or think you may
- Security: have discovered a security issue, we ask that you notify AWS Security via our
- Security: [vulnerability reporting
- Security: page](http://aws.amazon.com/security/vulnerability-reporting/). Please do
- Security: **not** create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/aws/eks-distro-prow-jobs/blob/main/README.md
- README SHA: bfe8e66272b70ae7aaaf3e71f5a25c26a3b7b27a
- Manifests: go.mod, linter/Makefile, templater/Makefile
- Sampled source files: linter/main.go, templater/main.go, scripts/buildkitd-entrypoint.sh, scripts/disk-usage-entrypoint.sh
- Git tree state: captured
- Evidence fingerprint: 236fa733df71e2fc418d3908aa7b285c76be588d92024d5b91e4fff90241579d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
