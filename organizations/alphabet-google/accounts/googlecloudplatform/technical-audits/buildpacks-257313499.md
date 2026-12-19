# GoogleCloudPlatform/buildpacks

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/buildpacks
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:30:24+00:00

## Project purpose

This repository contains a set of builders and buildpacks designed to run on Google Cloud's container platforms: Cloud Run, GKE, Anthos, and Compute Engine running Container-Optimized OS. They are also used as the build system for App Engine and Cloud Functions. They are 100% compatible with Cloud Native Buildpacks.

## Why this project is used

Builders and buildpacks designed to run on Google Cloud's container platforms

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Starlark, JavaScript, Dockerfile, Shell, Go Template, CMake, Ruby
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, Jinja2, MarkupSafe, PyYAML, Werkzeug, aiohttp, aiosignal, anyio, async-timeout, attrs, blinker, cachetools, certifi, chardet, charset-normalizer, click, cloud.google.com/go/compute, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/secretmanager, cloudevents, deprecation, exceptiongroup, frozenlist, functions-framework, github.com/BurntSushi/toml, github.com/Masterminds/semver, github.com/Masterminds/semver/v3, github.com/buildpacks/libcnb/v2, github.com/containerd/stargz-snapshotter/estargz, github.com/docker/cli, github.com/docker/distribution, github.com/docker/docker, github.com/docker/docker-credential-helpers, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/go-cmp, github.com/google/go-containerregistry, github.com/google/s2a-go, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-retryablehttp, github.com/klauspost/compress, github.com/klauspost/pgzip, github.com/kr/pretty, github.com/mitchellh/go-homedir, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pkg/errors, github.com/rs/xid, github.com/sirupsen/logrus, github.com/vbatts/tar-split, go.opencensus.io, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, google-api-core, google-api-python-client, google-auth, google-auth-httplib2, google-cloud-core, google-cloud-trace, google.golang.org/api, google.golang.org/appengine, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, google/cloud-functions-framework, googleapis-common-protos, gopkg.in/yaml.v2, grpcio, grpcio-status, gunicorn, h11, httplib2, idna, importlib_metadata, itsdangerous, multidict, opencensus, opencensus-context, packaging, proto-plus, protobuf, pyasn1, pyasn1-modules, pyparsing, pytz, requests, rsa, setuptools, six, sniffio, starlette, typing_extensions, uritemplate, urllib3, uvicorn, uvicorn-worker, watchdog, wrapt, yarl, zipp
- Build/package tools: CMake configuration, Composer manifest, Docker build configuration, Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: builders/testdata/go/generic/entrypoints/cmd/first/main.go, builders/testdata/go/generic/entrypoints/cmd/second/main.go, builders/testdata/go/generic/gomod_package/cmd/main.go, builders/testdata/java/appengine/gradle_micronaut/src/main/java/example/Application.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: For information on reporting security vulnerabilities, see SECURITY.md.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/buildpacks/blob/main/README.md
- README SHA: 7472ef3e981d67af72cd94a5edd1a496e3543420
- Manifests: go.mod, tools/cloudbuild/Dockerfile, cmd/cpp/functions_framework/converter/CMakeLists.txt, cmd/php/functions_framework/converter/composer.json, cmd/python/functions_framework/converter/requirements.txt, cmd/python/functions_framework_compat/converter/requirements.txt
- Sampled source files: builders/testdata/go/generic/entrypoints/cmd/first/main.go, builders/testdata/go/generic/entrypoints/cmd/second/main.go, builders/testdata/go/generic/gomod_package/cmd/main.go, builders/testdata/java/appengine/gradle_micronaut/src/main/java/example/Application.java
- Git tree state: captured
- Evidence fingerprint: 1421c14581be6a23f841aadea50929038c317816b40b5b0848e0f78356e4d3b9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
