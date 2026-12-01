# aws/amazon-ecs-service-connect-agent

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-ecs-service-connect-agent
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:51:18+00:00

## Project purpose

The Amazon ECS Service Connect Agent is a primary component of Amazon ECS Service Connect and AWS App Mesh. It monitors the Envoy proxy and provides a management interface. This management interface serves as a safe endpoint to interact with the Envoy proxy and provides several APIs for health checks, telemetry data and summarizes the operating condition of the proxy. It is used in both ECS Service Connect proxy and App Mesh Envoy Docker Image.

## Why this project is used

Amazon ECS Service Connect Agent

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/aws-xray-sdk-go, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/census-instrumentation/opencensus-proto, github.com/cespare/xxhash/v2, github.com/cncf/xds/go, github.com/davecgh/go-spew, github.com/envoyproxy/go-control-plane, github.com/envoyproxy/protoc-gen-validate, github.com/fsnotify/fsnotify, github.com/ghodss/yaml, github.com/golang/protobuf, github.com/gorilla/mux, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-retryablehttp, github.com/jmespath/go-jmespath, github.com/kr/text, github.com/munnerz/goautoneg, github.com/nsf/jsondiff, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/sirupsen/logrus, github.com/stoewer/go-strcase, github.com/stretchr/testify, github.com/tidwall/gjson, github.com/tidwall/match, github.com/tidwall/pretty, golang.org/x/sys, golang.org/x/time, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/protobuf, gopkg.in/yaml.v2, gopkg.in/yaml.v3, kernel.org/pub/linux/libs/security/libcap/cap, kernel.org/pub/linux/libs/security/libcap/psx
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: agent/server/agent_http_server.go, agent/agent.go, agent/agent_test.go, agent/client/agent_http_client.go

## Setup and usage

- Advanced Usage: The Amazon ECS Service Connect Agent supports using a few environment variables to alter some aspects of the Envoy's behavior. These variables are outlined below, and documented in the AWS App Mesh User Guide. These environment variables can be configured when used with AWS App Mesh, and they are not configurable when used with ECS Service Connect.
- Advanced Usage: **Required Variables**
- Advanced Usage: |Environment Key |Example Value(s) |Description |Default Value |
- Advanced Usage: |--- |--- |--- |--- |
- Advanced Usage: |APPMESH_RESOURCE_ARN | |When you add the Envoy container to a task group, set this environment variable to the ARN of the virtual node or the virtual gateway that the task group represents | |
- Advanced Usage: **Envoy Bootstrap Environment Variables**
- Advanced Usage: These environment variables offer controls for the bootstrap config generation for Envoy when it's started.
- Advanced Usage: |Environment Key |Example Value(s) |Description |Default Value |

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/amazon-ecs-service-connect-agent/blob/main/README.md
- README SHA: cd0a8c904e3ca73b4d55df07d67d0c251010ab23
- Manifests: agent/go.mod, agent/Makefile, agent/vendor/github.com/aws/smithy-go/Makefile, agent/vendor/github.com/gorilla/mux/Makefile, agent/vendor/github.com/hashicorp/go-retryablehttp/Makefile, agent/vendor/github.com/jmespath/go-jmespath/Makefile
- Sampled source files: agent/server/agent_http_server.go, agent/agent.go, agent/agent_test.go, agent/client/agent_http_client.go
- Git tree state: captured
- Evidence fingerprint: cd2e711ab451050be3303ad033acf152669878ef93da97e8ff2e918984a8e2f2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
