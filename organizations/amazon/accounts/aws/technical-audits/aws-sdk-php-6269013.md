# aws/aws-sdk-php

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sdk-php
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:19:40+00:00

## Project purpose

The **AWS SDK for PHP** makes it easy for developers to access [Amazon Web Services][aws] in their PHP code, and build robust applications and software using services like Amazon S3, Amazon DynamoDB, Amazon Glacier, etc. You can get started in minutes by [installing the SDK through Composer][docs-installation] or by downloading a single zip or phar file from our [latest release][latest-release].

## Why this project is used

Official repository of the AWS SDK for PHP (@awsforphp)

## Core features

- Provides easy-to-use HTTP clients for all supported AWS: Provides easy-to-use HTTP clients for all supported AWS
  - Evidence: README.md#Features
- Is built on [Guzzle][guzzle-docs], and utilizes many of its features,: Is built on [Guzzle][guzzle-docs], and utilizes many of its features,
  - Evidence: README.md#Features
- Provides convenience features including easy result pagination via: Provides convenience features including easy result pagination via
  - Evidence: README.md#Features
- Provides a [multipart uploader tool][docs-s3-multipart] for Amazon S3 and: Provides a [multipart uploader tool][docs-s3-multipart] for Amazon S3 and
  - Evidence: README.md#Features
- Provides an [Amazon S3 Stream Wrapper][docs-streamwrapper], so that you can: Provides an [Amazon S3 Stream Wrapper][docs-streamwrapper], so that you can
  - Evidence: README.md#Features
- Provides an [Amazon S3 Encryption Client][docs-s3-encryption] for creating and interacting with encrypted objects in your S3 buckets.: Provides an [Amazon S3 Encryption Client][docs-s3-encryption] for creating and interacting with encrypted objects in your S3 buckets.
  - Evidence: README.md#Features
- Provides the [Amazon DynamoDB Session Handler][docs-ddbsh] for easily scaling: Provides the [Amazon DynamoDB Session Handler][docs-ddbsh] for easily scaling
  - Evidence: README.md#Features
- Automatically uses [IAM Instance Profile Credentials][aws-iam-credentials] on: Automatically uses [IAM Instance Profile Credentials][aws-iam-credentials] on
  - Evidence: README.md#Features

## Technology stack

- Languages: PHP, Gherkin, Twig, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: andrewsville/php-token-reflection, aws/aws-crt-php, aws/aws-php-sns-message-validator, behat/behat, composer/composer, dms/phpunit-arraysubset-asserts, doctrine/cache, ext-dom, ext-json, ext-openssl, ext-pcre, ext-simplexml, ext-sockets, guzzlehttp/guzzle, guzzlehttp/promises, guzzlehttp/psr7, mtdowling/jmespath.php, phpunit/phpunit, psr/cache, psr/http-message, psr/simple-cache, sebastian/comparator, symfony/filesystem, yoast/phpunit-polyfills
- Build/package tools: Composer manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/AbstractConfigurationProvider.php, src/AbuseSignal/AbuseSignalClient.php, src/AbuseSignal/Exception/AbuseSignalException.php, src/AccessAnalyzer/AccessAnalyzerClient.php

## Setup and usage

- Getting Started: 1. **Sign up for AWS** – Before you begin, you need to
- Getting Started: sign up for an AWS account and retrieve your [AWS credentials][docs-signup].
- Getting Started: 2. **Minimum requirements** – To run the SDK, your system will need to meet the
- Getting Started: [minimum requirements][docs-requirements], including having **PHP >= 8.2**.
- Getting Started: For security, we recommend using **PHP 8.2.35+, PHP 8.3.36+, PHP 8.4.27+,
- Getting Started: We highly recommend having it compiled with the cURL extension and cURL
- Getting Started: 7.16.2+ compiled with a TLS backend (e.g., NSS or OpenSSL).
- Getting Started: 3. **Install the SDK** – Using [Composer] is the recommended way to install the

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sdk-php/blob/master/README.md
- README SHA: d272a53b4d13c2f2bb5e73dd4a303877f281afd4
- Manifests: composer.json, Makefile
- Sampled source files: src/AbstractConfigurationProvider.php, src/AbuseSignal/AbuseSignalClient.php, src/AbuseSignal/Exception/AbuseSignalException.php, src/AccessAnalyzer/AccessAnalyzerClient.php
- Git tree state: captured
- Evidence fingerprint: 4f1f5addaa5a2e5cdcad5908af9040d982eb7c2692bf4c87ca3f3a6bcd219a3f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
