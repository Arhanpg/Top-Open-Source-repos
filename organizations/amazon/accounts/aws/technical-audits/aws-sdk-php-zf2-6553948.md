# aws/aws-sdk-php-zf2

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sdk-php-zf2
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:39:53+00:00

## Project purpose

This module provides a simple wrapper for the AWS SDK for PHP. It registers the AWS service builder as a service in the ZF2 service manager, making it easily accessible anywhere in your application.

## Why this project is used

ZF2 module for using the AWS SDK for PHP to interact with AWS services like S3, DynamoDB, SQS, EC2, etc.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PHP, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws/aws-sdk-php, laminas/laminas-filter, laminas/laminas-modulemanager, laminas/laminas-servicemanager, laminas/laminas-session, laminas/laminas-view, phpunit/phpunit
- Build/package tools: Composer manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Factory/AwsFactory.php, src/Factory/CloudFrontLinkViewHelperFactory.php, src/Factory/DynamoDbSessionSaveHandlerFactory.php, src/Factory/S3LinkViewHelperFactory.php

## Setup and usage

- Installation: Install the module using Composer into your application's vendor directory. Add the following line to your
- Installation: composer.json. This will also install the AWS SDK for PHP.
- Installation: If you want to use ZF3 and your PHP version >= 5.6, use
- Installation: "aws/aws-sdk-php-zf2": "4.*"
- Installation: "aws/aws-sdk-php-zf2": "3.*"
- Installation: > If you are using ZF2 service manager < 2.7, please use the 2.0.* version.
- Installation: > If you are using AWS SDK v2, please use the 1.2.* version of the ZF2 module.
- Usage: You can get the AWS service builder object from anywhere that the ZF2 service locator is available (e.g. controller

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sdk-php-zf2/blob/master/README.md
- README SHA: 02aaaeaaec8593b16dd277b59989c6f054c4d5cd
- Manifests: composer.json, Makefile
- Sampled source files: src/Factory/AwsFactory.php, src/Factory/CloudFrontLinkViewHelperFactory.php, src/Factory/DynamoDbSessionSaveHandlerFactory.php, src/Factory/S3LinkViewHelperFactory.php
- Git tree state: captured
- Evidence fingerprint: d1c8b4c38f1de74177d2682ef0987064e20e2cca60d65fe86af144f396db88c9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
