# awslabs/aws-cloudformation-controller-for-flux

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-cloudformation-controller-for-flux
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T19:01:20+00:00

## Project purpose

**Note: this project is now archived!** AWS CloudFormation now natively supports syncing stacks with source code stored in a Git repository. https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/git-sync.html

## Why this project is used

AWS CloudFormation template sync controller for Flux

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Gherkin, Shell, Makefile, Smarty, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/MakeNowJust/heredoc, github.com/Microsoft/go-winio, github.com/ProtonMail/go-crypto, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/feature/s3/manager, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/cloudformation, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/secretsmanager, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/awslabs/aws-cloudformation-controller-for-flux/api, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/cloudflare/circl, github.com/cucumber/gherkin/go/v26, github.com/cucumber/godog, github.com/cucumber/messages/go/v21, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/emirpasic/gods, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/fluxcd/cli-utils, github.com/fluxcd/pkg/apis/acl, github.com/fluxcd/pkg/apis/event, github.com/fluxcd/pkg/apis/meta, github.com/fluxcd/pkg/runtime, github.com/fluxcd/pkg/tar, github.com/fluxcd/pkg/untar, github.com/fluxcd/source-controller/api, github.com/fsnotify/fsnotify, github.com/go-errors/errors, github.com/go-git/gcfg, github.com/go-git/go-billy/v5, github.com/go-git/go-git/v5, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gofrs/uuid, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/golang/mock, github.com/golang/protobuf, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/shlex, github.com/google/uuid, github.com/gregjones/httpcache, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-immutable-radix, github.com/hashicorp/go-memdb, github.com/hashicorp/go-retryablehttp, github.com/hashicorp/golang-lru, github.com/imdario/mergo, github.com/inconshreveable/mousetrap, github.com/jbenet/go-context, github.com/jmespath/go-jmespath, github.com/josharian/intern, github.com/json-iterator/go, github.com/kevinburke/ssh_config, github.com/klauspost/cpuid/v2, github.com/liggitt/tabwriter, github.com/mailru/easyjson, github.com/matttproud/golang_protobuf_extensions/v2, github.com/mitchellh/go-wordwrap, github.com/moby/spdystream, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/opencontainers/go-digest/blake3, github.com/peterbourgon/diskv, github.com/pjbgf/sha1cd, github.com/pkg/errors, golang.org/x/net, golang.org/x/text, gopkg.in/inf.v0, gopkg.in/yaml.v2, k8s.io/apimachinery, k8s.io/klog/v2, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/structured-merge-diff/v4
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, api/v1alpha1/cloudformation_stack_types.go, api/v1alpha1/doc.go, api/v1alpha1/groupversion_info.go

## Setup and usage

- Installation: See the AWS CloudFormation Template Sync Controller for Flux installation guide.

## Limitations and caveats

- Security: See CONTRIBUTING for more information on reporting security issues.

## Evidence and provenance

- README: https://github.com/awslabs/aws-cloudformation-controller-for-flux/blob/main/README.md
- README SHA: f8b4097d13b5cfb39d40ae8b10a59f5c6599f711
- Manifests: Dockerfile, go.mod, Makefile, api/go.mod
- Sampled source files: main.go, api/v1alpha1/cloudformation_stack_types.go, api/v1alpha1/doc.go, api/v1alpha1/groupversion_info.go
- Git tree state: captured
- Evidence fingerprint: ca49b8f36de41b033370710ef4180e511b51a19ee2a0413484dcf3d6250671de

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
