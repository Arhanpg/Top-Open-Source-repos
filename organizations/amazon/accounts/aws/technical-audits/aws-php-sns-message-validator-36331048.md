# aws/aws-php-sns-message-validator

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-php-sns-message-validator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:51:29+00:00

## Project purpose

The **Amazon SNS Message Validator for PHP** library allows you to validate that incoming HTTP(S) POST messages are valid Amazon SNS notifications. This library is standalone and does not depend on the AWS SDK for PHP or Guzzle; however, it does require PHP 8.1+ and that the OpenSSL PHP extension is installed.

## Why this project is used

Amazon SNS message validation for PHP

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PHP
- Frameworks/libraries: Unknown / not established
- Dependency names: ext-openssl, guzzlehttp/psr7, phpunit/phpunit, psr/http-message, squizlabs/php_codesniffer, yoast/phpunit-polyfills
- Build/package tools: Composer manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Exception/InvalidSnsMessageException.php, src/Message.php, src/MessageValidator.php

## Setup and usage

- Basic Usage: To validate a message, you can instantiate a Message object from the POST
- Basic Usage: data using the Message::fromRawPostData. This reads the raw POST data from
- Basic Usage: the [php://input stream][php-input], decodes the JSON data, and validates
- Basic Usage: the message's type and structure.
- Basic Usage: Next, you must create an instance of MessageValidator, and then use either
- Basic Usage: the isValid() or validate(), methods to validate the message. The
- Basic Usage: message validator checks the SigningCertURL, SignatureVersion, and
- Basic Usage: Signature to make sure they are valid and consistent with the message data.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-php-sns-message-validator/blob/master/README.md
- README SHA: 5f6c56d83b8dd91845c6fc41e8eb509dddc99ea9
- Manifests: composer.json
- Sampled source files: src/Exception/InvalidSnsMessageException.php, src/Message.php, src/MessageValidator.php
- Git tree state: captured
- Evidence fingerprint: 55e9d08fe849d54c03a8bd23662c74246bd9e890e3c5400f9825c7fc30fc84c9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
