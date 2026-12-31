# google/containerdbg

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/containerdbg
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:40:02+00:00

## Project purpose

[ARCHIVED] containerdbg: Automate container debugging tasks ============

## Why this project is used

[ARCHIVED] containerdbg: Automate container debugging tasks ============

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Go, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aspectjrt, aspectjweaver, assertj-core, bootstrap, github.com/Azure/go-ansiterm, github.com/GoogleContainerTools/kpt, github.com/MakeNowJust/heredoc, github.com/Microsoft/go-winio, github.com/PuerkitoBio/purell, github.com/PuerkitoBio/urlesc, github.com/chai2010/gettext-go, github.com/cilium/ebpf, github.com/containerd/stargz-snapshotter/estargz, github.com/cpuguy83/go-md2man/v2, github.com/davecgh/go-spew, github.com/docker/cli, github.com/docker/distribution, github.com/docker/docker, github.com/docker/docker-credential-helpers, github.com/docker/go-connections, github.com/docker/go-units, github.com/evanphx/json-patch, github.com/exponent-io/jsonpath, github.com/fvbommel/sortorder, github.com/go-errors/errors, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gogo/protobuf, github.com/golang/protobuf, github.com/google/btree, github.com/google/go-cmp, github.com/google/go-containerregistry, github.com/google/gofuzz, github.com/google/shlex, github.com/google/uuid, github.com/googleapis/gnostic, github.com/gregjones/httpcache, github.com/imdario/mergo, github.com/inconshreveable/mousetrap, github.com/jonboulle/clockwork, github.com/josharian/intern, github.com/json-iterator/go, github.com/klauspost/compress, github.com/liggitt/tabwriter, github.com/mailru/easyjson, github.com/miekg/dns, github.com/mitchellh/go-homedir, github.com/mitchellh/go-wordwrap, github.com/moby/spdystream, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/peterbourgon/diskv, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/russross/blackfriday, github.com/russross/blackfriday/v2, github.com/sirupsen/logrus, github.com/spf13/cobra, github.com/spf13/pflag, github.com/spyzhov/ajson, github.com/stretchr/testify, github.com/vbatts/tar-split, github.com/vladimirvivien/gexe, github.com/xlab/treeprint, go.starlark.net, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, google.golang.org/appengine, google.golang.org/genproto, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3, h2, hamcrest, hibernate-ehcache, hibernate-entitymanager, hibernate-validator, hsqldb, jackson-bom, jackson-core, jackson-databind, jacoco-maven-plugin, javax.activation-api, jaxb-api, jaxb-runtime, jetty-maven-plugin, jib-maven-plugin, jquery, jquery-ui, json-path, junit-jupiter-engine, k8s.io/api, k8s.io/apimachinery, k8s.io/cli-runtime, k8s.io/client-go, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/kubectl, k8s.io/utils, logback-classic, maven-assembly-plugin, maven-compiler-plugin, maven-eclipse-plugin, maven-resources-plugin
- Build/package tools: Docker build configuration, Go module manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/containerdbg/main.go, cmd/dnsproxy/main.go, cmd/entrypoint/main.go, cmd/node-daemon/main.go

## Setup and usage

- Installation: Download the pre-compiled binaries:
- Installation: tar xf containerdbg_${VERSION}_${OS}_${ARCH}.tar.gz
- Installation: chmod +x containerdbg
- Installation: sudo mv containerdbg /usr/local/bin

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/containerdbg/blob/main/README.md
- README SHA: 72872d6b44c7f8b035e025d89191598eaa298b12
- Manifests: go.mod, Makefile, btf-install/Dockerfile, examples/spring-framework-petclinic/pom.xml, test/image/Dockerfile, examples/petclinic/db/Dockerfile
- Sampled source files: cmd/containerdbg/main.go, cmd/dnsproxy/main.go, cmd/entrypoint/main.go, cmd/node-daemon/main.go
- Git tree state: captured
- Evidence fingerprint: d45da2dd8b8ccb19c53d6f20c23ac5e35512fd9900abd22a714bb073cbd4cf55

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
