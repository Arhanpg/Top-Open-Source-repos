# awslabs/aws-config-resource-schema

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-config-resource-schema
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:44:54+00:00

## Project purpose

AWS Config resource property files define the properties and types of the AWS Config resource configuration items (CIs) that are searchable using the SelectResources API. These files ease discovery of searchable properties and allow API users to more accurately craft queries suited for specific resource types.

## Why this project is used

AWS Config resource schema define the properties and types of AWS Config resource configuration items (CIs). Resource CI schema are used by developers when performing advanced resource queries and when processing CI data.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Example Usage 1: Assume we want to search for all S3 buckets having tag key CostCenter, and tag value 12345 in region ap-northeast-1 with a name starting with quicksilver. To find the corresponding properties, first open the resource properties file for the resource type AWS::S3::Bucket. Therein, find the relevant properties:
- Example Usage 1: "awsRegion": "string",
- Example Usage 1: "resourceName": "string",
- Example Usage 1: "resourceType": "string",
- Example Usage 1: "tags.tag": "string",
- Example Usage 1: Then use them to craft the query:
- Example Usage 1: SELECT resourceId WHERE resourceType='AWS::S3::Bucket' AND awsRegion='ap-northeast-1' AND resourceName LIKE 'quicksilver%' AND tags.tag='CostCenter=12345'
- Example Usage 1: (Note that the tags.tag property is a concatenation of the tags.key and tags.value properties and makes it possible to search using both tag key and value components simultaneously. For instance, if tags.key has the value Stage and tags.value has the value Production, tags.tag will have the value Stage=Production (concatenated with an = sign).)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-config-resource-schema/blob/master/README.md
- README SHA: 02e83030103be7f41cb609ae5ab957cf4f6e1b0d
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 945768f1cb9d59f2db2f7099474204c9d0a973c12c1d08199061c59abf78407c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
