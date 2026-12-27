# google/cloudprober

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cloudprober
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:16:13+00:00

## Project purpose

[Moved to cloudprober/cloudprober] An active monitoring software to detect failures before your customers do.

## Why this project is used

[Moved to cloudprober/cloudprober] An active monitoring software to detect failures before your customers do.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/bigquery, cloud.google.com/go/logging, cloud.google.com/go/pubsub, github.com/DataDog/datadog-api-client-go, github.com/aws/aws-sdk-go, github.com/golang/glog, github.com/golang/protobuf, github.com/google/shlex, github.com/hashicorp/golang-lru, github.com/hoisie/redis, github.com/jstemmer/go-junit-report, github.com/kylelemons/godebug, github.com/lib/pq, github.com/miekg/dns, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, google.golang.org/api, google.golang.org/appengine, google.golang.org/genproto, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/cloudprober.go, contrib/gcp/cmd/bigquery_probe.go, prober/cmd/client.go, probes/dns/cmd/dns.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/cloudprober/blob/master/README.md
- README SHA: 25b99ad4cbc27a7124ca3372ef7956412eb005eb
- Manifests: Dockerfile, go.mod, Makefile, contrib/Dockerfile, contrib/Makefile, docs/Makefile
- Sampled source files: cmd/cloudprober.go, contrib/gcp/cmd/bigquery_probe.go, prober/cmd/client.go, probes/dns/cmd/dns.go
- Git tree state: captured
- Evidence fingerprint: bc1c549c5313e35ed158fea03eccdb0cad6ce692d93f13f4ece6b4869f0d3202

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
