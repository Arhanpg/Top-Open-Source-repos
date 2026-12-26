# aws/credentials-fetcher

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/credentials-fetcher
- Default branch: mainline
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:58:35+00:00

## Project purpose

credentials-fetcher is a Linux daemon that retrieves gMSA credentials from Active Directory over LDAP. It creates and refreshes kerberos tickets from gMSA credentials. Kerberos tickets can be used by containers to run apps/services that authenticate using Active Directory.

## Why this project is used

Credentials-fetcher is a Linux daemon that retrieves gMSA credentials from Active Directory over LDAP. It creates and refreshes kerberos tickets from gMSA credentials. Kerberos tickets can be used by containers to run apps/services that authenticate using Active Directory.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/secretsmanager, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/coreos/go-systemd/v22, github.com/davecgh/go-spew, github.com/pmezard/go-difflib, github.com/stretchr/objx, github.com/stretchr/testify, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/credentials-fetcher/main.go, configuration/scripts/credentials-fetcher-startup-order.sh, constants/constants.go, internal/auth/decode/gmsa_blob_test.go

## Setup and usage

- Manual Installation: - Binary to /usr/sbin/credentials-fetcher
- Manual Installation: - Service file to /usr/lib/systemd/system/credentials-fetcher.service
- Manual Installation: - Config to /etc/credentials-fetcher.conf
- Manual Installation: Please note the name of the binary is updated to credentials-fetcher
- Verify Installation: systemctl status credentials-fetcher
- Verify Installation: credentials-fetcher --version

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/credentials-fetcher/blob/mainline/README.md
- README SHA: 1d0da21a77ad04d5d0c53bcb4813e28c0a4821b0
- Manifests: go.mod, Makefile
- Sampled source files: cmd/credentials-fetcher/main.go, configuration/scripts/credentials-fetcher-startup-order.sh, constants/constants.go, internal/auth/decode/gmsa_blob_test.go
- Git tree state: captured
- Evidence fingerprint: 142121d10ad29f726c08dc4b833ce6c6208e0b7da7c4ffdeb40e8b0b1fb7a364

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
