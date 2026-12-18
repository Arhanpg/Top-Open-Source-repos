# aws/aws-emulator

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-emulator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:15:30+00:00

## Project purpose

AWS Emulator is a local emulator of the AWS APIs. You use it to test your software without calling AWS, on your own machine, on a development server, or in continuous integration (CI). You don’t need an AWS account. Your requests go to the emulator, not to AWS. So you work with emulated resources instead of AWS resources. AWS Emulator has no additional service fee. You pay only for AWS resources when you deploy on AWS.

## Why this project is used

AWS Emulator is a local emulator of the AWS APIs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: aes, apache-avro, automod, awk, aws-credential-types, aws-emulator-router, aws-lc-rs, aws-sdk-cloudwatch, aws-sdk-cloudwatchlogs, aws-sdk-dynamodbstreams, aws-sdk-eksauth, aws-sdk-eventbridge, aws-sdk-firehose, aws-sdk-iam, aws-sdk-kinesis, aws-sdk-kinesisvideo, aws-sdk-kms, aws-sdk-organizations, aws-sdk-s3, aws-sdk-sns, aws-sdk-sqs, aws-sdk-ssm, aws-sdk-sts, aws-sdk-xray, aws-sigv4, aws-smithy-cbor, aws-smithy-eventstream, aws-smithy-runtime-api, aws-smithy-schema, aws-smithy-schema-server, aws-smithy-types, base64, brush-parser, bumpalo, bytes, chrono, chrono-tz, cron, csv, emulator-core-build-support, emulator-server, emulator-telemetry, engine, fancy-regex, flate2, getrandom, globset, hex, http, http-body-util, httparse, hyper, hyper-util, infer, ipnet, iso8601-duration, jmespath, jsonata-rs, mailparse, malachite-bigint, md-5, mime_guess, mp4, mqttbytes, nix, oxrdf, oxttl, percent-encoding, pkcs1, pkcs8, png, quick-xml, rand, rcgen, regex, regex-syntax, reqwest, ring, rml_rtmp, rusqlite, rustls, rustls-pemfile, rustls-webpki, rustpython-pylib, rustpython-ruff_python_ast, rustpython-ruff_python_parser, rustpython-ruff_python_trivia, rustpython-ruff_source_file, rustpython-ruff_text_size, rustpython-stdlib, rustpython-vm, serde, serde_json, serde_json_path, service-com-amazonaws-abusesignal-abusereportapi, service-com-amazonaws-accessanalyzer-accessanalyzer, service-com-amazonaws-account-account, service-com-amazonaws-accountaccess-awsaccountaccess, service-com-amazonaws-accountaccessruntime-awsaccountaccessruntime, service-com-amazonaws-acm-certificatemanager, service-com-amazonaws-acmpca-acmprivateca, service-com-amazonaws-agentdiscovery-belfryglobaldp, service-com-amazonaws-agentregistry-agentregistry, service-com-amazonaws-agentregistrycontrol-agentregistrycontrol, service-com-amazonaws-aiops-aiops, service-com-amazonaws-amp-amazonprometheusservice, service-com-amazonaws-amplify-amplify, service-com-amazonaws-amplifybackend-amplifybackend, service-com-amazonaws-amplifygen3-omega, service-com-amazonaws-amplifyuibuilder-amplifyuibuilder, service-com-amazonaws-apigateway-backplanecontrolservice, service-com-amazonaws-apigatewaymanagementapi-apigatewaymanagementapi, service-com-amazonaws-apigatewayv2-apigatewayv2, service-com-amazonaws-apiportal-apiportalcontrolservice, service-com-amazonaws-appconfig-amazonappconfig, service-com-amazonaws-appconfigcloudextension-appconfig, service-com-amazonaws-appconfigdata-appconfigdata, service-com-amazonaws-appfabric-fabricfrontendservice, service-com-amazonaws-appflow-sandstoneconfigurationservicelambda, service-com-amazonaws-appintegrations-amazonappintegrationservice
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: core/embedded/src/lib.rs, core/router/src/lib.rs, core/router/src/main.rs, services/python-guest-substrate/src/lib.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Known issues: To see how closely each service matches AWS, check the fidelity scores published with each release on the releases page. To check whether your own project is expected to work, see Checking whether your project works with AWS Emulator.
- Known issues: Individual gaps are tracked in the repository's issues/ directory. APIs and behaviors that don't work yet are under issues/things-that-do-not-work/, and ones that have since been fixed move to issues/things-that-now-work/.

## Evidence and provenance

- README: https://github.com/aws/aws-emulator/blob/main/README.md
- README SHA: a9da2b52b83990d15bc4ecd64f9bf9598f9e2d0a
- Manifests: Cargo.toml, core/embedded/Cargo.toml, core/router/Cargo.toml, services/common/Cargo.toml, services/python-guest-substrate/Cargo.toml, services/service-com-amazonaws-abusesignal-abusereportapi/Cargo.toml
- Sampled source files: core/embedded/src/lib.rs, core/router/src/lib.rs, core/router/src/main.rs, services/python-guest-substrate/src/lib.rs
- Git tree state: captured
- Evidence fingerprint: 341af5852868c6980c1d51e2f03cea68e61ab25b306d56cc4a09f62c94b97ffb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
