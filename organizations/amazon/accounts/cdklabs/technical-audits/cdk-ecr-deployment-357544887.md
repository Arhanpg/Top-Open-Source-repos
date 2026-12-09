# cdklabs/cdk-ecr-deployment

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-ecr-deployment
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:18:00+00:00

## Project purpose

CDK construct to synchronize single docker image between docker registries.

## Why this project is used

A CDK construct to deploy docker image to Amazon ECR

## Core features

- Copy image or multi-architecture image index from ECR/external registry to (another) ECR/external registry: Copy image or multi-architecture image index from ECR/external registry to (another) ECR/external registry
  - Evidence: README.md#Features
- Copy an archive tarball image from s3 to ECR/external registry: Copy an archive tarball image from s3 to ECR/external registry
  - Evidence: README.md#Features

## Technology stack

- Languages: Go, TypeScript, Makefile, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/integ-runner, @aws-cdk/integ-tests-alpha, @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, cdklabs-projen-project-types, commit-and-tag-version, constructs, cyphar.com/go-pathrs, dario.cat/mergo, eslint, eslint-import-resolver-typescript, eslint-plugin-import, github.com/BurntSushi/toml, github.com/Microsoft/go-winio, github.com/ProtonMail/go-crypto, github.com/VividCortex/ewma, github.com/acarl005/stripansi, github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/ecr, github.com/aws/aws-sdk-go-v2/service/ecrpublic, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/secretsmanager, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/cespare/xxhash/v2, github.com/clipperhouse/uax29/v2, github.com/cloudflare/circl, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/containerd/stargz-snapshotter/estargz, github.com/containers/libtrust, github.com/containers/ocicrypt, github.com/cyberphone/json-canonicalization, github.com/cyphar/filepath-securejoin, github.com/distribution/reference, github.com/docker/distribution, github.com/docker/docker-credential-helpers, github.com/docker/go-connections, github.com/docker/go-units, github.com/felixge/httpsnoop, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/golang/groupcache, github.com/google/go-containerregistry, github.com/google/go-intervals, github.com/google/uuid, github.com/gorilla/mux, github.com/json-iterator/go, github.com/klauspost/compress, github.com/klauspost/pgzip, github.com/mattn/go-runewidth, github.com/mattn/go-sqlite3, github.com/miekg/pkcs11, github.com/mistifyio/go-zfs/v4, github.com/moby/docker-image-spec, github.com/moby/moby/api, github.com/moby/moby/client, github.com/moby/sys/capability, github.com/moby/sys/mountinfo, github.com/moby/sys/user, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/opencontainers/runtime-spec, github.com/opencontainers/selinux, github.com/pkg/errors, github.com/proglottis/gpgme, github.com/secure-systems-lab/go-securesystemslib, github.com/sigstore/fulcio, github.com/sigstore/protobuf-specs, github.com/sigstore/sigstore, github.com/sirupsen/logrus, github.com/smallstep/pkcs7, github.com/stefanberger/go-pkcs11uri, github.com/stretchr/testify, github.com/sylabs/sif/v2, github.com/tchap/go-patricia/v2, github.com/ulikunitz/xz, github.com/varlink/go, github.com/vbatts/tar-split, github.com/vbauerster/cupwriter, github.com/vbauerster/mpb/v8, github.com/youmark/pkcs8, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, go.podman.io/image/v5, go.podman.io/storage, go.yaml.in/yaml/v3, golang.org/x/crypto, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, lambda-src/main.go, .projenrc.ts, build-lambda.sh

## Setup and usage

- Usage: import { DockerImageAsset } from 'aws-cdk-lib/aws-ecr-assets';
- Usage: const image = new DockerImageAsset(this, 'CDKDockerImage', {
- Usage: directory: path.join(__dirname, 'docker'),
- Usage: // Copy from cdk docker image asset to another ECR.
- Usage: new ecrdeploy.ECRDeployment(this, 'DeployDockerImage1', {
- Usage: src: new ecrdeploy.DockerImageName(image.imageUri),
- Usage: dest: new ecrdeploy.DockerImageName(${cdk.Aws.ACCOUNT_ID}.dkr.ecr.us-west-2.amazonaws.com/my-nginx:latest),
- Usage: // Copy from docker registry to ECR.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-ecr-deployment/blob/main/README.md
- README SHA: 76c2902348c83ec683ca55db00e7a95a57f89b0b
- Manifests: package.json, examples/Dockerfile, lambda-src/Dockerfile, lambda-src/go.mod, lambda-src/Makefile
- Sampled source files: src/index.ts, lambda-src/main.go, .projenrc.ts, build-lambda.sh
- Git tree state: captured
- Evidence fingerprint: 2b98bab65a6800d8cd29b0f952db0de7e3491fe8e86ed739124d16cbe26ad3da

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
