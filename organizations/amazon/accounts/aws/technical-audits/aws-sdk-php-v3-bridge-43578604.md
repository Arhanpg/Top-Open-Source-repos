# aws/aws-sdk-php-v3-bridge

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sdk-php-v3-bridge
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:38:25+00:00

## Project purpose

This package provides support for using Amazon SimpleDB with version 3 of the AWS SDK for PHP. It depends on the AWS SDK for PHP v3 and allows users to construct SimpleDb clients as they would any other v3 service: php

## Why this project is used

A compatibility pack for services no longer supported in V3 of the AWS SDK for PHP

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PHP, Gherkin
- Frameworks/libraries: Unknown / not established
- Dependency names: aws/aws-sdk-php, behat/behat, phpunit/phpunit
- Build/package tools: Composer manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Api/BridgeApiProvider.php, src/AwsCompatibilityClient.php, src/data/manifest.json.php, src/data/sdb/2009-04-15/api-2.json.php

## Setup and usage

- Getting Started: Please note that you cannot use the Aws\Sdk service locator with SimpleDb.
- Getting Started: You must create clients using the new keyword.
- Installation: This package can be installed via Composer by requiring the
- Installation: aws/aws-sdk-php-v3-bridge package in your project's composer.json.
- Installation: "aws/aws-sdk-php-v3-bridge": "^0.2.0"
- Installation: Then run a composer update
- Installation: php composer.phar update

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sdk-php-v3-bridge/blob/master/README.md
- README SHA: 5c9722451ffe2f465432712da72390e7713dae8a
- Manifests: composer.json
- Sampled source files: src/Api/BridgeApiProvider.php, src/AwsCompatibilityClient.php, src/data/manifest.json.php, src/data/sdb/2009-04-15/api-2.json.php
- Git tree state: captured
- Evidence fingerprint: c265fd12bd5fba99f520667d4dc0b1d048ac4ce9ef26f46ade9e83396d9e3b56

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
