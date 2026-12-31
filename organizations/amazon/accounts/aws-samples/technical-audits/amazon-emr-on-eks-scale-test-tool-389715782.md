# aws-samples/amazon-emr-on-eks-scale-test-tool

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-emr-on-eks-scale-test-tool
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:10:36+00:00

## Project purpose

Amazon EMR on EKS Scale Test tool allows users to submit sample/custom Spark jobs at scale to an EMR on EKS Virtual Cluster. Users can customize the job and the job submission rate. The tool summarizes the results of the scale test in a CSV file containing information about every job submitted during test execution.

## Why this project is used

EMR on EKS - Scale testing tool

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scale_test_tool/__init__.py, scale_test_tool/config/__init__.py, scale_test_tool/config/boto_client_config.py, scale_test_tool/config/eks_cluster_config.py

## Setup and usage

- Run the installation script.: 1. Change variable CLUSTER_NAME to the Scale test EKS cluster in the installation.sh file.
- Run the installation script.: 1. Run the installation script
- Run the installation script.: - chmod +x installation.sh (Make the script executable)
- Run the installation script.: - ./installation.sh (Run the installation script)
- Run the installation script.: **Note: This script needs to be run only once before running the scale test to install all the pre-requisite tools required to run the
- Run the installation script.: **This script will download and install the following things:**
- Run the installation script.: 1. Install python3. This is pre-installed in cloud9 environment
- Run the installation script.: 1. Install boto3 client. This is pre-installed in cloud9 environment

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-emr-on-eks-scale-test-tool/blob/main/README.md
- README SHA: 1f28ca2acf821545f6cbe27dba208b58cb26e435
- Manifests: none
- Sampled source files: scale_test_tool/__init__.py, scale_test_tool/config/boto_client_config.py, scale_test_tool/config/eks_cluster_config.py
- Git tree state: captured
- Evidence fingerprint: 5f530b0fc92b0a2480fd02d2a9b68194d1157420fcdc3577b1111ecca79c1f5f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
