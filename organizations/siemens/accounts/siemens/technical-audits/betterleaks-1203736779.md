# siemens/betterleaks

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/betterleaks
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T02:15:22+00:00

## Project purpose

▾

## Why this project is used

A Better Secrets Scanner built for configurability and speed

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Rust, JavaScript, HTML, C, Python, Go Template, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: betterleaks, betterleaks-sys, dario.cat/mergo, github.com/Microsoft/go-winio, github.com/ProtonMail/go-crypto, github.com/STARRY-S/zip, github.com/alecthomas/kong, github.com/andybalholm/brotli, github.com/betterleaks/go-re2, github.com/bodgit/plumbing, github.com/bodgit/sevenzip, github.com/bodgit/windows, github.com/charlievieth/fastwalk, github.com/cloudflare/circl, github.com/cyphar/filepath-securejoin, github.com/dlclark/regexp2, github.com/docker/cli, github.com/docker/docker-credential-helpers, github.com/dsnet/compress, github.com/dustin/go-humanize, github.com/emirpasic/gods, github.com/expr-lang/expr, github.com/go-git/gcfg, github.com/go-git/gcfg/v2, github.com/go-git/go-billy/v5, github.com/go-git/go-git/v5, github.com/golang/groupcache, github.com/google/go-cmp, github.com/google/go-containerregistry, github.com/google/go-github/v72, github.com/google/go-querystring, github.com/hashicorp/go-version, github.com/hashicorp/golang-lru/v2, github.com/jbenet/go-context, github.com/kevinburke/ssh_config, github.com/klauspost/compress, github.com/klauspost/pgzip, github.com/lucasjones/reggen, github.com/mattn/go-isatty, github.com/mholt/archives, github.com/mikelolasagasti/xz, github.com/minio/minlz, github.com/nwaples/rardecode/v2, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pelletier/go-toml/v2, github.com/pierrec/lz4/v4, github.com/pjbgf/sha1cd, github.com/rrethy/ahocorasick, github.com/sergi/go-diff, github.com/shurcooL/githubv4, github.com/shurcooL/graphql, github.com/sirupsen/logrus, github.com/skeema/knownhosts, github.com/sorairolake/lzip-go, github.com/spf13/afero, github.com/stretchr/testify, github.com/tetratelabs/wazero, github.com/ulikunitz/xz, github.com/wasilibs/wazero-helpers, github.com/xanzy/ssh-agent, go.yaml.in/yaml/v3, go4.org, golang.org/x/crypto, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, gopkg.in/warnings.v0, gotest.tools/v3, serde, serde_json
- Build/package tools: Cargo manifest, Docker build configuration, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bindings/cmd/build-native/main.go, bindings/rust/src/lib.rs, bindings/rust/sys/src/lib.rs, bindings/c/main.go

## Setup and usage

- Installation: The main branch is for v2 development. V1 maintenance and documentation live on the v1.x branch.
- Installation: Upgrading from v1? See the v2 migration guide for CLI, config, report, and SDK changes.
- Installation: Until the first stable v2 release, package managers and the Docker latest tag
- Installation: may still provide v1. Use the migration guide's release candidate instructions
- Installation: to try v2 before then.
- Usage: Scans detect secrets without credential provider requests by default. Use
- Usage: -v / --validate to check credentials, or -a / --analyze to also resolve
- Usage: identity and permissions. Analysis implies validation. Set BETTERLEAKS_VALIDATE=true or BETTERLEAKS_ANALYZE=true to enable these stages through the environment. Explicit flags override the corresponding variable.

## Limitations and caveats

- Scan a registry image: every platform, historical layer, and image metadata: betterleaks container ghcr.io/owner/app:latest
- Scan one platform of a public image without saved registry credentials: betterleaks container ubuntu:24.04 --platform linux/amd64 --anonymous

## Evidence and provenance

- README: https://github.com/siemens/betterleaks/blob/main/README.md
- README SHA: 465873d2c9934dd6e4c6717e04cf5b252563f820
- Manifests: Dockerfile, go.mod, Makefile, bindings/node/package.json, bindings/rust/Cargo.toml, examples/rust/Cargo.toml
- Sampled source files: bindings/cmd/build-native/main.go, bindings/rust/src/lib.rs, bindings/rust/sys/src/lib.rs, bindings/c/main.go
- Git tree state: captured
- Evidence fingerprint: 19d55b3f7a6198786b6c67ea72e43b75386343829347d9d3579c27c182299c41

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
