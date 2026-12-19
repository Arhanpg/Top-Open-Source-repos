# microsoft/ApplicationInsights-PHP

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInsights-PHP
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:09:09+00:00

## Project purpose

This project extends the Application Insights API surface to support PHP. [Application Insights](https://azure.microsoft.com/services/application-insights/) is a service that allows developers to keep their application available, performing and succeeding. This PHP module will allow you to send telemetry of various kinds (event, trace, exception, etc.) to the Application Insights service where they can be visualized in the Azure Portal.

## Why this project is used

Azure Application Insights SDK for PHP

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PHP, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: evert/phpdoc-md, guzzlehttp/guzzle, phpunit/phpunit
- Build/package tools: Composer manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ApplicationInsights/Channel/Contracts/Application.php, ApplicationInsights/Channel/Contracts/Availability_Data.php, ApplicationInsights/Channel/Contracts/Base_Data.php, ApplicationInsights/Channel/Contracts/Cloud.php

## Setup and usage

- Installation: We've published a package you can find on Packagist. In order to use it, first, you'll need to get Composer.
- Installation: Once you've setup your project to use Composer, just add a reference to our package with whichever version you'd like to use to your composer.json file.
- Installation: require: "microsoft/application-insights": "*"
- Installation: Or you can use the composer command to automatically add the package to your composer.json file.
- Installation: composer require microsoft/application-insights
- Installation: Make sure you add the require statement to pull in the library:
- Installation: require_once 'vendor/autoload.php';
- Usage: Once installed, you can send telemetry to Application Insights. Here are a few samples.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInsights-PHP/blob/master/README.md
- README SHA: 14c752cd274672a61357be5ba1aa14edc866370f
- Manifests: composer.json
- Sampled source files: ApplicationInsights/Channel/Contracts/Application.php, ApplicationInsights/Channel/Contracts/Availability_Data.php, ApplicationInsights/Channel/Contracts/Base_Data.php, ApplicationInsights/Channel/Contracts/Cloud.php
- Git tree state: captured
- Evidence fingerprint: 30afc8414ac1b7929d40961e135a5e73ee79c1a0c6d305205aabaf496e4a2b41

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
