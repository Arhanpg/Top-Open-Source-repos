# google/aaos-sdv-telemetry-simulator

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/aaos-sdv-telemetry-simulator
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T04:00:45+00:00

## Project purpose

Copyright 2025 Google LLC

## Why this project is used

Copyright 2025 Google LLC

## Core features

- **Initialization**: Reads simulation parameters (e.g., simulation_id, document_id, finish_function_url) from the Compute Engine instance metadata.: **Initialization**: Reads simulation parameters (e.g., simulation_id, document_id, finish_function_url) from the Compute Engine instance metadata.
  - Evidence: README.md#Key Features
- **Setup**: Downloads simulation input files from Cloud Storage.: **Setup**: Downloads simulation input files from Cloud Storage.
  - Evidence: README.md#Key Features
- **Execution**: Launches a Cuttlefish Virtual Device (CVD) and runs the telemetry simulation.: **Execution**: Launches a Cuttlefish Virtual Device (CVD) and runs the telemetry simulation.
  - Evidence: README.md#Key Features
- **Output Handling**: Uploads simulation results and logcat output back to Cloud Storage.: **Output Handling**: Uploads simulation results and logcat output back to Cloud Storage.
  - Evidence: README.md#Key Features
- **Finalization**: Calls the finish-simulation Cloud Function to report the final status and trigger VM cleanup.: **Finalization**: Calls the finish-simulation Cloud Function to report the final status and trigger VM cleanup.
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Go, Dart, Starlark, HCL, Shell, Python, Dockerfile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, Flask-Cors, cel.dev/expr, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute, cloud.google.com/go/compute/metadata, cloud.google.com/go/firestore, cloud.google.com/go/functions, cloud.google.com/go/iam, cloud.google.com/go/longrunning, cloud.google.com/go/monitoring, cloud.google.com/go/pubsub, cloud.google.com/go/pubsub/v2, cloud.google.com/go/storage, github.com/GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/bazelbuild/buildtools, github.com/bazelbuild/rules_go, github.com/cespare/xxhash/v2, github.com/cncf/xds/go, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/felixge/httpsnoop, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/golang/groupcache, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/planetscale/vtprotobuf, github.com/spiffe/go-spiffe/v2, github.com/stretchr/testify, go.opencensus.io, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/detectors/gcp, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, go.uber.org/mock, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google-auth, google-cloud-storage, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gunicorn, requests
- Build/package tools: Docker build configuration, Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cloud_simulation/orchestrator/schedule-simulation/compute/cmd/update_golden/main.go, cloud_simulation/simulation-agent/agent/main.go, cloud_simulation/web_demo/backend/main.py, cloud_simulation/web_demo/frontend/main.py

## Setup and usage

- Installation: 1. Place cvd-host_package.tar.gz and sdv_core_cf-img-*.zip in the simulation-agent/sdv-image-resources directory
- Installation: 2. In the simulation-agent directory:
- Installation: docker build -t :latest .
- Usage: The Simulation Agent is not run directly by a user. It is packaged into a Docker container and runs automatically on a Compute Engine VM created by the schedule-simulation orchestrator function. The agent's behavior is configured entirely through metadata passed to the VM upon creation.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/aaos-sdv-telemetry-simulator/blob/develop/README.md
- README SHA: c8a535706fe9b8a7b9e135a2be6a9234d39a1a40
- Manifests: tools/go.mod, cloud_simulation/orchestrator/go.mod, cloud_simulation/simulation-agent/Dockerfile, pipeline_scripts/deployment_validation/go.mod, cloud_simulation/simulation-agent/agent/go.mod, cloud_simulation/web_demo/backend/requirements.txt
- Sampled source files: cloud_simulation/orchestrator/schedule-simulation/compute/cmd/update_golden/main.go, cloud_simulation/simulation-agent/agent/main.go, cloud_simulation/web_demo/backend/main.py, cloud_simulation/web_demo/frontend/main.py
- Git tree state: captured
- Evidence fingerprint: e72e12d48354315f0041a4c5a90e26c5fd4c1c0fb7f484ab8fe95de72b32b404

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
