# aws-samples/sample-image-mover

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-image-mover](https://github.com/aws-samples/sample-image-mover)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-image-mover/blob/main/README.md)
- README blob SHA: a90f94e61e99b5d588cbe1cd32a78b921332733e
- README bytes captured: 17274
- README truncated at capture limit: False
- Repository ID: 1266570697
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:46:51+00:00

### Short excerpt (up to 300 words)

> The chart's htpasswd auth

### README headings

- image-mover
- Repo layout
- Quick starts
- Run the controller against a local cluster
- Generate CRDs + run the unit/integration suite (envtest-driven).
- Build the manager binary and run it against your current kubeconfig.
- Build the bulk CLI
- End-to-end smoke test
- 1. Build and push the operator image
- Defaults: account 820537372947, region us-east-2, repo image-mover-operator,
- platform linux/amd64, GOPROXY=direct.
- Override any of ECR_ACCOUNT / ECR_REGION / ECR_REPO / ECR_TAG / ECR_PLATFORM /
- GOPROXY at the command line:
- 2. Provision the operator-side AWS resources
- Edit terraform.tfvars (minimum: summary_bucket_name; uncomment the
- pod_identity block if you want Terraform to wire the EKS association).
- 3. Provision the source registry's AWS resources
- Edit terraform.tfvars (minimum: bucket_name; region defaults to us-east-2).
- 4. Install the Distribution registry
- Generate a bcrypt-hashed entry. Save the password — you'll need it again
- in step 6.
- 5. Seed an image into Distribution
- Or use kubectl port-forward + a localhost crane copy if you don't have an
- externally-resolvable Ingress yet.
- 6. Install the operator
- 7. Submit the sample MigrationRun
- Edit before applying:
- - source-creds-secret.yaml: set username/password to match the htpasswd
- line you generated in step 4 (alice / s3cret if you used the example).
- - imagemover_v1alpha1_migrationrun.yaml: adjust source.url if your

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 4. Install the Distribution registry

> The chart's htpasswd auth

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 624,270 |
| TypeScript | 203,599 |
| Shell | 70,908 |
| HCL | 35,684 |
| Makefile | 25,253 |
| Go Template | 6,580 |
| JavaScript | 4,112 |
| Dockerfile | 3,890 |
| CSS | 2,305 |
| HTML | 709 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- go.mod (capture: captured) — dependency clues: cel.dev/expr, github.com/antlr4-go/antlr/v4, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/dynamodb/attributevalue, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/dynamodb, github.com/aws/aws-sdk-go-v2/service/dynamodbstreams, github.com/aws/aws-sdk-go-v2/service/ecr, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/endpoint-discovery, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/s3
- Makefile (capture: captured)
- dashboard/Dockerfile (capture: captured)
- dashboard/frontend/package.json (capture: captured) — dependency clues: @fontsource/geist-sans, @fontsource/inter, @fontsource/jetbrains-mono, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, chart.js, chartjs-adapter-date-fns, date-fns, material-symbols, postcss, react, react-chartjs-2, react-dom, react-router-dom, tailwindcss, typescript, vite, vitest
- deploy/helm/distribution/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-07-07T21:02:33Z
- Last pushed: 2026-09-09T18:28:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-image-mover)
- [README](https://github.com/aws-samples/sample-image-mover/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-image-mover/issues)
- [Releases](https://github.com/aws-samples/sample-image-mover/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
