# aws/amazon-ssm-agent

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-ssm-agent
- Default branch: mainline
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:11:31+00:00

## Project purpose

The Amazon EC2 Simple Systems Manager (SSM) Agent is software developed for the Simple Systems Manager Service. The SSM Agent is the primary component of a feature called Run Command.

## Why this project is used

An agent to enable remote management of your EC2 instances, on-premises servers, or virtual machines (VMs).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Java, Shell, Makefile, PowerShell, Smithy, Batchfile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: dario.cat/mergo, github.com/Jeffail/gabs, github.com/Microsoft/go-winio, github.com/ProtonMail/go-crypto, github.com/Workiva/go-datastructures, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/feature/s3/manager, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/cloudwatch, github.com/aws/aws-sdk-go-v2/service/cloudwatchlogs, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/kms, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/ssm, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/carlescere/scheduler, github.com/cenkalti/backoff/v4, github.com/cihub/seelog, github.com/cloudflare/circl, github.com/coreos/go-semver, github.com/creack/pty, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/digitalocean/go-smbios, github.com/emirpasic/gods, github.com/fsnotify/fsnotify, github.com/go-git/gcfg, github.com/go-git/go-billy/v5, github.com/go-git/go-git/v5, github.com/go-ole/go-ole, github.com/golang/groupcache, github.com/google/go-github/v61, github.com/google/go-querystring, github.com/google/shlex, github.com/google/uuid, github.com/gorhill/cronexpr, github.com/gorilla/websocket, github.com/hectane/go-acl, github.com/jbenet/go-context, github.com/kevinburke/ssh_config, github.com/klauspost/cpuid/v2, github.com/mitchellh/go-ps, github.com/nightlyone/lockfile, github.com/pjbgf/sha1cd, github.com/pmezard/go-difflib, github.com/sergi/go-diff, github.com/skeema/knownhosts, github.com/smartystreets/goconvey, github.com/stretchr/objx, github.com/stretchr/testify, github.com/xanzy/ssh-agent, github.com/xtaci/smux, github.com/yusufpapurcu/wmi, go.nanomsg.org/mangos/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, gopkg.in/ini.v1, gopkg.in/warnings.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: extra/aws-sdk-go-v2/internal/codegen/cmd/defaultsconfig/main.go, extra/aws-sdk-go-v2/internal/codegen/cmd/defaultsmode/main.go, extra/aws-sdk-go-v2/internal/repotools/cmd/docextractor/main.go, extra/aws-sdk-go-v2/internal/repotools/cmd/eachmodule/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-ssm-agent/blob/mainline/README.md
- README SHA: e8cbf9b6cecfbdf4542dab9689ce5e602b8ffc45
- Manifests: Dockerfile, go.mod, makefile, extra/aws-sdk-go-v2/go.mod, extra/aws-sdk-go-v2/Makefile, extra/lockfile/go.mod
- Sampled source files: extra/aws-sdk-go-v2/internal/codegen/cmd/defaultsconfig/main.go, extra/aws-sdk-go-v2/internal/codegen/cmd/defaultsmode/main.go, extra/aws-sdk-go-v2/internal/repotools/cmd/docextractor/main.go, extra/aws-sdk-go-v2/internal/repotools/cmd/eachmodule/main.go
- Git tree state: captured
- Evidence fingerprint: 3df19b8f8f225a07e0138e6798e896e6feed82b1baaed66dfbeef722213d0c74

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
