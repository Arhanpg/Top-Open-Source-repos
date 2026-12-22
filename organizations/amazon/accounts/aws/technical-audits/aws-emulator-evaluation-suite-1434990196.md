# aws/aws-emulator-evaluation-suite

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-emulator-evaluation-suite
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:48:42+00:00

## Project purpose

Fidelity tests for AWS Emulator, recorded against AWS, and a command-line tool that runs them against an emulator endpoint.

## Why this project is used

Evaluation Suite for AWS Emulator.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: behavioral/cloudformation__lambda__s3/deployments/sam_cli_build_deploy/src/app.py, behavioral/cloudformation__lambda__s3/deployments/sam_cli_parameters/src/app.py, behavioral/cloudformation__lambda__s3/deployments/sam_cli_sync/src/app.py, behavioral/cloudformation__s3/deployments/sam_cli_minimal/src/app.py

## Setup and usage

- Quickstart: Requires uv and an AWS Emulator serving AWS on a local HTTPS
- Quickstart: endpoint. The emulator writes its access keys and CA certificate under its HOME, and
- Quickstart: --emulator-home points the runner at them.
- Quickstart: uv sync --locked --extra checks
- Quickstart: home=$(mktemp -d); HOME=$home aws-emulator -p 4566 & pid=$!
- Quickstart: until curl -sk -o /dev/null https://127.0.0.1:4566; do sleep 1; done
- Quickstart: uv run fidelity-tests-runner run behavioral/dynamodb/check_update_item_set_list_preserves_element_order.py \
- Quickstart: --endpoint https://127.0.0.1:4566 --emulator-home "$home" \

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-emulator-evaluation-suite/blob/main/README.md
- README SHA: d68312b073b83525164358df3d20f57717b3ba67
- Manifests: behavioral/cloudwatch__ecr__ecs__elbv2__logs/deployments/container_service_cdk/container/Dockerfile, behavioral/apigateway__cloudfront__ecs__elbv2__lambda__opensearch__redshift__stepfunctions/deployments/cdk_api_observability_estate/assets/motion-detection-task/Dockerfile, behavioral/apigateway__cloudfront__ecs__elbv2__lambda__opensearch__redshift__stepfunctions/deployments/cdk_api_observability_estate/assets/tigris-api/Dockerfile, behavioral/apigateway__cloudfront__ecs__elbv2__lambda__opensearch__redshift__stepfunctions/deployments/cdk_api_observability_estate/assets/tigris-client/Dockerfile
- Sampled source files: behavioral/cloudformation__lambda__s3/deployments/sam_cli_build_deploy/src/app.py, behavioral/cloudformation__lambda__s3/deployments/sam_cli_parameters/src/app.py, behavioral/cloudformation__lambda__s3/deployments/sam_cli_sync/src/app.py, behavioral/cloudformation__s3/deployments/sam_cli_minimal/src/app.py
- Git tree state: captured
- Evidence fingerprint: 986e24ccbf2b7dbeca3e3ac3793ead18116dd8ef4bf503f5f588949e492d9668

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
