# baidu/baiducloud-sdk-go

- Company: Baidu
- Account: baidu
- Repository: https://github.com/baidu/baiducloud-sdk-go
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-29T09:39:41+00:00

## Project purpose

> This sdk is still under development and may be changed frequently.

## Why this project is used

Go SDK for Baidu Cloud

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bcc/client.go, bcc/config_test.go, bcc/instance.go, bcc/instance_test.go

## Setup and usage

- Usage: This example shows a complete example to list all eips in some region.
- Usage: "github.com/baidu/baiducloud-sdk-go/bce"
- Usage: "github.com/baidu/baiducloud-sdk-go/eip"
- Usage: cred, err := bce.NewCredentialsFromFile("example/main/aksk.json")
- Usage: bceConf := &bce.Config{
- Usage: Timeout: 5 * time.Second,
- Usage: eipClient := eip.NewEIPClient(bceConf)
- Usage: eipClient.SetDebug(true)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/baidu/baiducloud-sdk-go/blob/master/README.md
- README SHA: 5a933c6aa0e41db698ff7d8ec5ac400a9f9dce27
- Manifests: none
- Sampled source files: bcc/client.go, bcc/config_test.go, bcc/instance.go, bcc/instance_test.go
- Git tree state: captured
- Evidence fingerprint: cd571c608018a38f18fdc7ede08e4a9c7b7b29e6b0f7f4ff1f128db4223bd2a2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
