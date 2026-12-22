# awslabs/aws-config-rdk

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-config-rdk
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:40:55+00:00

## Project purpose

The AWS Config Rules Development Kit

## Why this project is used

The AWS Config Rules Development Kit helps developers set up, author and test custom Config rules. It contains scripts to enable AWS Config, create a Config rule and test it with sample ConfigurationItems.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HCL, Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, botocore, cffi, cryptography, jmespath, platformdirs, pycparser, python-dateutil, pyyaml, s3transfer, six, urllib3
- Build/package tools: Gradle build file, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: rdk/cli.py, rdk/template/runtime/java8/src/main/java/com/rdk/RuleCode.java, rdk/template/runtime/java8/src/main/java/com/rdk/RuleUtil.java, .github/get_config_supported_resources.py

## Setup and usage

- Getting Started: Requires Python 3.11 or greater and is installed via pip. Requires you to have an AWS account and sufficient permissions to manage the Config service, and to create S3 Buckets, Roles, and Lambda Functions. An AWS IAM Policy Document that describes the minimum necessary permissions can be found at policy/rdk-minimum-permissions.json.
- Getting Started: Under the hood, rdk uses boto3 to make API calls to AWS, so you can set your credentials any way that boto3 recognizes (options 3 through 8 here) or pass them in with the command-line parameters --profile, --region, --access-key-id, or --secret-access-key
- Getting Started: If you just want to use the RDK, go ahead and install it using pip.
- Getting Started: pip install rdk rdklib # rdklib is highly-recommended for simplifying rule management.
- Getting Started: Alternately, if you want to see the code and/or contribute you can clone the git repo, and then from the repo directory use pip to install the package. Use the -e flag to generate symlinks so that any edits you make will be reflected when you run the installed package.
- Getting Started: To make sure rdk is installed correctly, running the package from the command line without any arguments should display help information.
- Getting Started: usage: rdk [-h] [-p PROFILE] [-k ACCESS_KEY_ID] [-s SECRET_ACCESS_KEY]
- Getting Started: [-r REGION] [-f REGION_FILE] [--region-set REGION_SET]

## Limitations and caveats

- Security Considerations: By default, RDK creates Lambda functions with permissions which allow the AWS Config service to use the lambda:InvokeFunction action. There are no additional conditions added to the permissions to restrict which source accounts may invoke the function. That is, any Config rule can be configured with the function ARN to invoke the function.
- Security Considerations: In practice, this is not a large security risk:
- Security Considerations: 1. The primary security risk is that the function may be invoked repeatedly, leading to unwanted costs. The attacker would also incur costs for using the Config service. This risk can be further mitigated by adding concurrency configuration to the function.
- Security Considerations: 2. The secondary security risk is that the Lambda function may return evaluations to the calling account that expose unwanted information. Depending on what information is included in the Evaluation messages, this could give an attacker information about how a rule is evaluated. However, it will not reveal information about resources in your accoun
- Security Considerations: In any case, avoid publicizing your Lambda ARNs and don't include sensitive information in your Evaluation responses. You may also choose to use the aws:sourceAccount or aws:SourceOrgID condition keys to restrict the Config rules that are allowed to invoke the Lambda function.

## Evidence and provenance

- README: https://github.com/awslabs/aws-config-rdk/blob/master/README.md
- README SHA: 6d4682a5cf318800232c2e4b58e293b1bceb5ac3
- Manifests: pyproject.toml, docs/requirements.txt, rdk/template/runtime/java8/build.gradle
- Sampled source files: rdk/cli.py, rdk/template/runtime/java8/src/main/java/com/rdk/RuleCode.java, rdk/template/runtime/java8/src/main/java/com/rdk/RuleUtil.java, .github/get_config_supported_resources.py
- Git tree state: captured
- Evidence fingerprint: 9da34ee6a0573681ac5cd4eb0e6618db825dcc8f6b723405bf005c121b76fd5e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
