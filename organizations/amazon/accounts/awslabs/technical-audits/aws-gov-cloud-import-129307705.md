# awslabs/aws-gov-cloud-import

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-gov-cloud-import
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:10:19+00:00

## Project purpose

AWS has multiple Identity partitions; AWS, AWS GovCloud (US), and AWS China. You can see these represented in their ARNs. Respectively; arn:aws, arn:aws-us-gov, arn:aws-cn. For security, services like Amazon Simple Storage Service (Amazon S3) do not have access to credentials beyond their boundary, which can make it difficult to transfer information from inside one Identity boundary to another. With the tool GovCloud Import Tool, you have a web-based UI that allows you to import an AMI or Snapshot ID from Commercial to GovCloud (up to 100GiB). Within the same tool you can input a Commercial S3 bucket and a GovCloud Destination Bucket and perform one way synchronizations(up to 1TiB).

## Why this project is used

GovCloud Import Tool allows you to import AMI, Snapshots, and S3 Buckets from AWS into AWS GovCloud (US).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, HTML, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/appStatus/index.js, lambda/cleanUp/index.js, lambda/ec2Run/index.js, lambda/importImage/index.js

## Setup and usage

- Installation: The installation script deploys two CloudFormation Templates, one in Commercial and one in GovCloud. In GovCloud, an S3 Bucket(for Importing Images only) and IAM resources to make the necessary API Calls for importing. In Commercial, we deploy Step Functions, EC2, Lambda, SSM, S3, and SNS. Step Functions will control the workflow as well as show pr
- Installation: Prior to install, please remove vmimport role from GovCloud if currently created. Script should be able to install on any BASH shell(tested on MacOS and Amzn Linux). You'll need API Keys with admin privileges for Commercial and GovCloud. Installation takes a few minutes and will give progress during that time. When finished, it will give you a URL 
- Installation: Please note the errors. These are from checking if cloudformation stack exists. If they don't exist, the AWS CLI doesn't allow to suppress the errors.
- Installation: git clone https://github.com/awslabs/aws-gov-cloud-import.git
- Installation: cd aws-gov-cloud-import
- Installation: chmod +x gov-cloud-import-install.sh
- Installation: ./gov-cloud-import-install.sh
- Usage gov-cloud-import-image: Browse to the URL output by the installation script. You need keys that allow for lambda-invoke, lambda-list, and e2-describeRegions. Browse to the API Key page, enter keys, and click validate. Then click notifications if you like to add your email or phone(sms) alerts.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-gov-cloud-import/blob/master/README.md
- README SHA: 6f7315f67fb04deb9ec5a20ebc674e1244e9cc19
- Manifests: none
- Sampled source files: lambda/appStatus/index.js, lambda/cleanUp/index.js, lambda/ec2Run/index.js, lambda/importImage/index.js
- Git tree state: captured
- Evidence fingerprint: b6b376f468758868a5cd9b575a7f5ed0df449c34a88a10a0f3104095218d1ef3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
