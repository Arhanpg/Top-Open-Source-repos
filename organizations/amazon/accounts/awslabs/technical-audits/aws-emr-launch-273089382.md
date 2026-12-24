# awslabs/aws-emr-launch

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-emr-launch
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:04:42+00:00

## Project purpose

> An AWS Professional Service open source initiative | aws-proserve-opensource@amazon.com

## Why this project is used

> An AWS Professional Service open source initiative | aws-proserve-opensource@amazon.com

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk.aws-codecommit, aws-cdk.aws-codedeploy, aws-cdk.aws-codepipeline, aws-cdk.aws-codepipeline_actions, aws-cdk.aws-ec2, aws-cdk.aws-ecr, aws-cdk.aws-ecr_assets, aws-cdk.aws-emr, aws-cdk.aws-events, aws-cdk.aws-events-targets, aws-cdk.aws-iam, aws-cdk.aws-kms, aws-cdk.aws-lambda, aws-cdk.aws-lambda-event-sources, aws-cdk.aws-s3, aws-cdk.aws-s3-deployment, aws-cdk.aws-secretsmanager, aws-cdk.aws-sns, aws-cdk.aws-sqs, aws-cdk.aws-ssm, aws-cdk.aws-stepfunctions, aws-cdk.aws-stepfunctions-tasks, aws-cdk.core, aws_cdk.aws_ec2, aws_cdk.aws_ecr, aws_cdk.aws_ecs, aws_cdk.aws_ecs_patterns, aws_cdk.aws_efs, aws_cdk.aws_emr, aws_cdk.aws_lambda, aws_cdk.aws_lambda_event_sources, aws_cdk.aws_logs, aws_cdk.aws_s3, aws_cdk.aws_s3_deployment, aws_cdk.aws_stepfunctions, aws_cdk.aws_stepfunctions_tasks, aws_cdk.core, aws_emr_launch, boto3, dictor, logzero
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws_emr_launch/__init__.py, aws_emr_launch/constructs/__init__.py, aws_emr_launch/constructs/base.py, aws_emr_launch/constructs/emr_constructs/__init__.py

## Setup and usage

- Usage: This library acts as a plugin to the AWS CDK providing additional L2 Constructs.
- Usage: To avoid circular references with CDK dependencies this package will not install CDK and Boto3. These should be
- Usage: installed manually from one of the requirements.txt files (depending on the version of aws-emr-launch).
- Usage: It is recommended that a Python3 venv be used for all CDK builds and deployments.
- Usage: To get up and running quickly:

## Limitations and caveats

- Security: Care is taken to ensure that emr_launch_functions and emr_profiles can't be used to create clusters with elevated or unintended privileges.
- Security: - IAM policies can be used to restrict the Users and Roles that can create EMR Clusters by granting states:StartExecution to specific State Machine ARNs.
- Security: - By storing the metadata and configuration of emr_profiles, cluster_configurations, and emr_launch_functions in the Systems Manager Parameter Store, IAM Policies can be used to grant or restrict Read/Write access to these
- Security: - Access can be managed for *__ALL__* metadata and configurations, specific __namespaces__, or individual ARNs
- Security: - Each emr_launch_function uses a specific AWS Lambda function to load and combine its specific emr_profile and cluster_configuration. The IAM Policy associated with this Lambda allows it to read only these specific ARNs from the Parameter Store.
- Security: - Each emr_launch_function is granted iam:PassRole to the specific EMR Roles defined in the emr_profile assigned to the launch function. Attempting to change the Roles used by directly modifying the metadata of the emr_profile in the Parameter Store will result in a cluster launch failure.

## Evidence and provenance

- README: https://github.com/awslabs/aws-emr-launch/blob/main/README.md
- README SHA: 9c9a17d10718aa28f19aeaee7d79ec35577822a3
- Manifests: pyproject.toml, setup.py, examples/spark_batch_orchestration/requirements.txt, examples/spark_batch_orchestration/setup.py, aws_emr_launch/lambda_sources/layers/emr_config_utils/requirements.txt, examples/terraform_pipeline/emr_pipeline/emr_launch/infrastructure/requirements.txt
- Sampled source files: aws_emr_launch/__init__.py, aws_emr_launch/constructs/base.py
- Git tree state: captured
- Evidence fingerprint: 346de7ce7247d43f39c57f4bc67168d9e525086f198f5340f2918c2f1e89e06b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
