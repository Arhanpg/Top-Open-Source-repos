# awslabs/disaster-recovery-for-aws-iot

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/disaster-recovery-for-aws-iot
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:14:08+00:00

## Project purpose

This AWS Solution has been archived and is no longer maintained by AWS. To discover other solutions, please visit the AWS Solutions Library.

## Why this project is used

This solution provides a failover strategy for your IoT devices. Customers with critical AWS IoT Core workloads can use this solution to store and process their data in a second AWS Region if the primary Region is not available.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Jupyter Notebook, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: awsiotsdk, boto3, dnspython, dynamodb-json
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deployment/build-s3-dist.sh, deployment/run-unit-tests.sh, source/build.sh, source/lambda/iot-dr-create-r53-checker/lambda_function.py

## Setup and usage

- Quickstart link: Use a quickstart link to launch the CloudFormation stacks for the solution. The following command will output the quickstart link for your environment.
- Quickstart link: echo "https://console.aws.amazon.com/cloudformation/home?region=${AWS_REGION}#/stacks/quickcreate?templateUrl=https://s3.amazonaws.com/${BUCKET_NAME_PREFIX}-reference/${SOLUTION_TRADEMARKEDNAME}/${VERSION}/disaster-recovery-for-aws-iot.template&stackName=IoTDRSolution"
- Quickstart link: Open the quickstart link in your Browser and follow the steps below to launch the solution.
- Quickstart link: * By default the stack name is IoTDRSolution. Consider to use a more meaningful name like IoTDRSolution-primary-region-secondary-region. This helps to distinguish DR setups if you launch multiple stacks.
- Quickstart link: * Primary AWS region: us-east-1
- Quickstart link: * Secondary AWS region: us-west-2
- Quickstart link: * Check I acknowledge that AWS CloudFormation might create IAM resources.
- Quickstart link: * This template launches a so called main stack. It launches a CodeBuild project which creates additional stacks in the primary and secondary region.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/disaster-recovery-for-aws-iot/blob/main/README.md
- README SHA: 14c9b99c6c090755b5f10da263e567c9c6a99694
- Manifests: source/tools/requirements.txt, source/lambda/iot-dr-layer/requirements.txt, source/lambda/iot-dr-r53-health-check/requirements.txt, source/lambda/iot-dr-region-syncer/Dockerfile, source/lambda/iot-dr-region-syncer/requirements.txt
- Sampled source files: deployment/build-s3-dist.sh, deployment/run-unit-tests.sh, source/build.sh, source/lambda/iot-dr-create-r53-checker/lambda_function.py
- Git tree state: captured
- Evidence fingerprint: 6135c671b5372f6882f4b614c827dbef0fbc72e067dbd68a174eeea4d4a43862

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
