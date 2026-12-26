# aws/eks-node-monitoring-agent

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/eks-node-monitoring-agent
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:22:51+00:00

## Project purpose

The EKS Node Monitoring Agent detects health issues on Amazon EKS worker nodes by parsing system logs and surfacing status information through Kubernetes NodeConditions. When paired with Amazon EKS node auto repair, detected issues can trigger automatic node replacement or reboot.

## Why this project is used

Agent that detects health issues on Amazon EKS worker nodes

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile, Mustache, Python, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/BurntSushi/toml, github.com/Microsoft/go-winio, github.com/NVIDIA/go-dcgm, github.com/NVIDIA/go-nvml, github.com/aws/amazon-vpc-cni-k8s, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/cloudwatch, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/eks, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/awslabs/operatorpkg, github.com/beorn7/perks, github.com/bits-and-blooms/bitset, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/containernetworking/plugins, github.com/coreos/go-iptables, github.com/coreos/go-systemd/v22, github.com/davecgh/go-spew, github.com/ebitengine/purego, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-ole/go-ole, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonname, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/godbus/dbus/v5, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/nftables, github.com/google/uuid, github.com/gorilla/websocket, github.com/json-iterator/go, github.com/kylelemons/godebug, github.com/lufia/plan9stats, github.com/mdlayher/netlink, github.com/mdlayher/socket, github.com/moby/spdystream, github.com/moby/sys/mountinfo, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/power-devops/perfstat, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/samber/lo, github.com/shirou/gopsutil/v4, github.com/sirupsen/logrus, github.com/spf13/pflag, github.com/stretchr/testify, github.com/tklauser/go-sysconf, github.com/tklauser/numcpus, github.com/vishvananda/netlink, github.com/vishvananda/netns, github.com/vladimirvivien/gexe, github.com/x448/float16, github.com/xlab/treeprint, github.com/yusufpapurcu/wmi, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/chroot/main.go, cmd/eks-node-monitoring-agent/main.go, .github/actions/bot/index.js, hack/generate-instance-info/main.go

## Setup and usage

- Installation: It is recommended to install the EKS Node Health Monitoring Agent as an EKS add-on. For Helm installation instructions, see charts/eks-node-monitoring-agent/README.md.
- Installation: For detailed configuration options and usage documentation, refer to the Amazon EKS Node Health documentation.

## Limitations and caveats

- Security: If you discover a potential security issue, please report it via the AWS vulnerability reporting page. Do not create a public GitHub issue for security vulnerabilities.
- Security: See CONTRIBUTING.md for more information.

## Evidence and provenance

- README: https://github.com/aws/eks-node-monitoring-agent/blob/main/README.md
- README SHA: 0a3579ecebff069183ac6a52906c537512306aaf
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/chroot/main.go, cmd/eks-node-monitoring-agent/main.go, .github/actions/bot/index.js, hack/generate-instance-info/main.go
- Git tree state: captured
- Evidence fingerprint: 44431e957b4fed993f63834cd11b625e6c77e215474d387dfcab9bfeff5eaf3f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
