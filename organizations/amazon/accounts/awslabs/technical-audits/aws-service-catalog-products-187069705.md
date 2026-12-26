# awslabs/aws-service-catalog-products

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-service-catalog-products
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:18:20+00:00

## Project purpose

This repository contains a number of solutions that can be easily deployed by the Service Catalog Tools (aws-service-catalog-factory and aws-service-catalog-puppet). The solutions are grouped by functional area:

## Why this project is used

This repository contains a number of CloudFormation templates which can be used independently or as Products with AWS Service Catalog including the Open Source Tools AWS Service Catalog Factory and AWS Service Catalog Puppet. The templates include a number of the foundational AWS Services you may choose to manage Account Compliance including AWS Config, AWS CloudTrail and GuardDuty

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, HTML, JavaScript, SCSS
- Frameworks/libraries: Unknown / not established
- Dependency names: better-boto, boto3
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: unsorted/service-catalog-tools-dashboard/static-web-app/v4/src/app/_helpers/index.ts, unsorted/service-catalog-tools-dashboard/static-web-app/v4/src/app/_models/index.ts, unsorted/service-catalog-tools-dashboard/static-web-app/v4/src/app/_services/index.ts, foundational/account-vending/stacks/prereqs-puppet-account/v1/src/AccountCreationCustomResourceBacker/handler.py

## Setup and usage

- Getting started: Within the functional area directories you will see a list of solutions:
- Getting started: drwxr-xr-x 8 user group 256 18 Nov 21:49 .
- Getting started: drwxr-xr-x 15 user group 480 29 Nov 09:55 ..
- Getting started: drwxr-xr-x 7 user group 224 19 Nov 14:39 amazon-guardduty-multi-account
- Getting started: drwxr-xr-x 6 user group 192 19 Nov 14:44 aws-securityhub-multi-account
- Getting started: drwxr-xr-x 6 user group 192 19 Nov 12:58 delete-default-networking
- Getting started: Each solution should be deployable independently and each solution should be deployable with all other solutions in this
- Getting started: repository without issue.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-service-catalog-products/blob/main/README.md
- README SHA: 24f8f31695aa51082ff2ca1eb510e3293e32e3e0
- Manifests: unsorted/s3-event-notifier/v1/requirements.txt, unsorted/account-vending/account-bootstrap-shared/v1/requirements.txt, unsorted/account-vending/account-bootstrap-shared/v2/requirements.txt, unsorted/account-vending/account-creation-shared/v1/requirements.txt, unsorted/account-vending/account-creation-shared/v2/requirements.txt, unsorted/account-vending/account-creation-shared/v3/requirements.txt
- Sampled source files: unsorted/service-catalog-tools-dashboard/static-web-app/v4/src/app/_helpers/index.ts, unsorted/service-catalog-tools-dashboard/static-web-app/v4/src/app/_models/index.ts, unsorted/service-catalog-tools-dashboard/static-web-app/v4/src/app/_services/index.ts, foundational/account-vending/stacks/prereqs-puppet-account/v1/src/AccountCreationCustomResourceBacker/handler.py
- Git tree state: captured
- Evidence fingerprint: b751790b62e3c229b24935a9f6886bbac7427bf7ee9bd83579c139d5373a30db

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
