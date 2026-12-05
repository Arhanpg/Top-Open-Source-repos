# aws-samples/deploy-datahub-using-aws-managed-services-ingest-metadata

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/deploy-datahub-using-aws-managed-services-ingest-metadata](https://github.com/aws-samples/deploy-datahub-using-aws-managed-services-ingest-metadata)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/deploy-datahub-using-aws-managed-services-ingest-metadata/blob/main/README.md)
- README blob SHA: 7b076d075455a1f6a463ccd8e436ccb82a29e623
- README bytes captured: 12085
- README truncated at capture limit: False
- Repository ID: 547280791
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T23:00:52+00:00

### Short excerpt (up to 300 words)

> __kubectl__ - to manage We need kubectl,helm and

### README headings

- Deploy DataHub using AWS managed services and ingest metadata from AWS Glue and Amazon Redshift
- Section A :  Prerequisites​
- If you are using Cloud9
- This guide requires the installation of following cli tools, with following version:
- Service-linked role
- Section B : install cdk 2 /upgrade cdk 1 to cdk 2
- Installing and updating CDK
- Welcome to your CDK Python project!
- Important : Change cdk.json config values (ACCOUNT_ID, REGION) , cdk.json is present in the root directory of the code repo
- Useful commands
- Section C : Check Cfn output and service console to get the following credentials and URL
- EKS Details
- Navigate to "Secrets Manager" and find the secret with name "MySqlInstancedatahubSecret****" and click "Retrieve secret value" button from "Secret value" section to get following
- Navigate to "ES/OpenSearch" CFN Stack and get the following details from its output
- Navigate to OpenSearch service and get the Domain endpoint, which is in below format:
- Navigate to MSK Service in AWS console and click your cluster i.e. "MSK-datahub"
- Section D:  installing datahub containers to provisioned EKS cluster
- 1 - create K8S secrets
- Assuming kubectl context points to the correct kubernetes cluster, first create kubernetes secrets that contain MySQL and Elasticsearch passwords.
- Add datahub helm repo by running the following
- 2- Change two config files to add the service information
- Modify "kafka:" -> "bootstrapServers:" value in "./charts/prerequisites/values.yaml" with MSK broker URL copied from Section B
- Modify MySQL host, ES Domain and Kafka detail in "./charts/datahub/values.yaml" file copied from Section B
- 3- Helm deploy
- If installation failed, the debug with below commands to check the status of EKS cluster pods
- Confirm kubectl points to the EKS cluster:
- Get Status of Pods
- If any service has error from above command, then execute below command for the error service
- After identifying issue from above log and fixing manually, try to setup DataHub with following Upgrade command
- For updating the helm chart

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: This guide requires the installation of following cli tools, with following version:

> __kubectl__ - to manage

### Technology and requirements: Section A :  Prerequisites​

> We need kubectl,helm and

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 20,314 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: cdk-nag
- requirements.txt (capture: captured) — dependency clues: PyYAML, aws-cdk-lib, aws_cdk.aws_msk_alpha, cdk-nag, constructs
- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 12
- Forks at capture: 6
- Last updated: 2025-09-15T05:47:46Z
- Last pushed: 2024-08-05T03:56:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/deploy-datahub-using-aws-managed-services-ingest-metadata)
- [README](https://github.com/aws-samples/deploy-datahub-using-aws-managed-services-ingest-metadata/blob/main/README.md)
- [Issues](https://github.com/aws-samples/deploy-datahub-using-aws-managed-services-ingest-metadata/issues)
- [Releases](https://github.com/aws-samples/deploy-datahub-using-aws-managed-services-ingest-metadata/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
