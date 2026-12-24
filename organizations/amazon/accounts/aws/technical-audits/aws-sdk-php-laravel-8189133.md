# aws/aws-sdk-php-laravel

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sdk-php-laravel
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:29:15+00:00

## Project purpose

This is a simple Laravel service provider for making it easy to include the official AWS SDK for PHP in your Laravel and Lumen applications.

## Why this project is used

A Laravel 6+ service provider for the AWS SDK for PHP

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PHP, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws/aws-sdk-php, illuminate/support, phpunit/phpunit, vlucas/phpdotenv, yoast/phpunit-polyfills
- Build/package tools: Composer manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/AwsFacade.php, src/AwsServiceProvider.php, config/aws_default.php, config/aws_publish.php

## Setup and usage

- Installation: The AWS Service Provider can be installed via Composer by requiring the
- Installation: aws/aws-sdk-php-laravel package in your project's composer.json.
- Installation: "aws/aws-sdk-php-laravel": "~3.0"
- Installation: Then run a composer update
- Installation: php composer.phar update
- Installation: To use the AWS Service Provider, you must register the provider when bootstrapping your application.
- Usage: In order to use the AWS SDK for PHP within your app, you need to retrieve it from the [Laravel Service
- Usage: Container](https://laravel.com/docs/container#binding). The following example uses the Amazon S3 client to upload a file.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sdk-php-laravel/blob/master/README.md
- README SHA: c7fbebbf838f5385a79fb3219649e3b67d7bbaa4
- Manifests: composer.json, Makefile
- Sampled source files: src/AwsFacade.php, src/AwsServiceProvider.php, config/aws_default.php, config/aws_publish.php
- Git tree state: captured
- Evidence fingerprint: c7484ba02a8391c682627cd9e2371544b900d25d3602ee854b0fdc0e1c554739

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
