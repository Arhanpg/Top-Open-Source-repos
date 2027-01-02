# GoogleCloudPlatform/flink-on-k8s-operator

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/flink-on-k8s-operator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:36:24+00:00

## Project purpose

**This is not an officially supported Google product.**

## Why this project is used

[DEPRECATED] Kubernetes operator for managing the lifecycle of Apache Flink and Beam applications.

## Core features

- Support for both Flink job cluster and: Support for both Flink job cluster and
  - Evidence: README.md#Features
- Custom Flink images: Custom Flink images
  - Evidence: README.md#Features
- Flink and Hadoop configs and container environment variables: Flink and Hadoop configs and container environment variables
  - Evidence: README.md#Features
- Init containers and sidecar containers: Init containers and sidecar containers
  - Evidence: README.md#Features
- Remote job jar: Remote job jar
  - Evidence: README.md#Features
- Configurable namespace to run the operator in: Configurable namespace to run the operator in
  - Evidence: README.md#Features
- Configurable namespace to watch custom resources in: Configurable namespace to watch custom resources in
  - Evidence: README.md#Features
- Configurable access scope for JobManager service: Configurable access scope for JobManager service
  - Evidence: README.md#Features
- Taking savepoints periodically: Taking savepoints periodically
  - Evidence: README.md#Features
- Taking savepoints on demand: Taking savepoints on demand
  - Evidence: README.md#Features
- Restarting failed job from the latest savepoint automatically: Restarting failed job from the latest savepoint automatically
  - Evidence: README.md#Features
- Cancelling job with savepoint: Cancelling job with savepoint
  - Evidence: README.md#Features
- Cleanup policy on job success and failure: Cleanup policy on job success and failure
  - Evidence: README.md#Features
- Updating cluster or job: Updating cluster or job
  - Evidence: README.md#Features
- Batch scheduling for JobManager and TaskManager Pods: Batch scheduling for JobManager and TaskManager Pods
  - Evidence: README.md#Features

## Technology stack

- Languages: Go, Shell, Makefile, Mustache, Dockerfile, Ruby
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/davecgh/go-spew, github.com/go-logr/logr, github.com/google/go-cmp, github.com/onsi/ginkgo, github.com/onsi/gomega, golang.org/x/net, gopkg.in/yaml.v2, gotest.tools, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog, sigs.k8s.io/controller-runtime, volcano.sh/volcano
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, .circleci/install_tools.sh, .circleci/release.sh, api/v1alpha1/flinkcluster_default.go

## Setup and usage

- Installation: The operator is still under active development, there is no Helm chart available yet. You can follow either
- Installation: * User Guide to deploy a released operator image on gcr.io/flink-operator to your Kubernetes
- Installation: * Developer Guide to build an operator image first then deploy it to the cluster.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/flink-on-k8s-operator/blob/master/README.md
- README SHA: 320c4aee6bdb0ac92f62d928d2cd4d49339b810d
- Manifests: Dockerfile, go.mod, Makefile, images/flink/Makefile, images/flink/docker/Dockerfile
- Sampled source files: main.go, .circleci/install_tools.sh, .circleci/release.sh, api/v1alpha1/flinkcluster_default.go
- Git tree state: captured
- Evidence fingerprint: 5588f048fc8349c9a3a68033921eb228942829ee7f2431f4bf6b8004cfba668a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
