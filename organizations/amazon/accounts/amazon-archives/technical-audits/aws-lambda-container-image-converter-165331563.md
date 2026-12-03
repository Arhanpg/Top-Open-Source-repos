# amazon-archives/aws-lambda-container-image-converter

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-lambda-container-image-converter
- Default branch: mainline
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:34:16+00:00

## Project purpose

**Note: this project is now archived!** AWS Lambda now natively supports packaging your function code as a container image and providing the image directly to Lambda. https://aws.amazon.com/about-aws/whats-new/2020/12/aws-lambda-now-supports-container-images-as-a-packaging-format/

## Why this project is used

The AWS Lambda container image converter tool (img2lambda) repackages container images (such as Docker images) into AWS Lambda function deployment packages and Lambda layers.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile, PHP
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go, github.com/containers/image/v5, github.com/dsnet/compress, github.com/frankban/quicktest, github.com/golang/mock, github.com/golang/snappy, github.com/mattn/go-zglob, github.com/mholt/archiver, github.com/nwaples/rardecode, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pierrec/lz4, github.com/pkg/errors, github.com/stretchr/testify, github.com/urfave/cli, github.com/xi2/xz, gopkg.in/yaml.v2
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: img2lambda/cli/main.go, example/function/src/goodbye.php, example/function/src/hello.php, demo.sh

## Setup and usage

- Usage: --image value, -i value Name or path of the source container image. For example, 'my-docker-image:latest' or './my-oci-image-archive'. The image must be pulled locally already.
- Usage: --image-type value, -t value Type of the source container image. Valid values: 'docker' (Docker image from the local Docker daemon), 'oci' (OCI image archive at the given path and optional tag) (default: "docker")
- Usage: --region value, -r value AWS region (default: "us-east-1")
- Usage: --profile value, -p value AWS credentials profile. Credentials will default to the same chain as the AWS CLI: environment variables, default profile, container credentials, EC2 instance credentials
- Usage: --output-directory value, -o value Destination directory for output: function deployment package (function.zip) and list of published layers (layers.json, layers.yaml) (default: "./output")
- Usage: --layer-namespace value, -n value Prefix for the layers published to Lambda (default: "img2lambda")
- Usage: --dry-run, -d Conduct a dry-run: Repackage the image, but only write the Lambda layers to local disk (do not publish to Lambda)
- Usage: --description value, --desc value The description of this layer version (default: "created by img2lambda from image ")

## Limitations and caveats

- Security Disclosures: If you would like to report a potential security issue in this project, please do not create a GitHub issue. Instead, please follow the instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-lambda-container-image-converter/blob/mainline/README.md
- README SHA: e70735f3db51096927d8bc1f173fbb962d0fc640
- Manifests: Dockerfile, go.mod, Makefile, example/Dockerfile
- Sampled source files: img2lambda/cli/main.go, example/function/src/goodbye.php, example/function/src/hello.php, demo.sh
- Git tree state: captured
- Evidence fingerprint: f6b2feb3d3233f1d92fec05bf8d08e58ec54a44b7ac6e8f0c7c5f2c76cfddac8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
