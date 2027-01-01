# aws-samples/amazon-eventbridge-resource-policy-samples

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eventbridge-resource-policy-samples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:04:24+00:00

## Project purpose

Amazon EventBridge resource policies that make it easier to build applications that work across accounts. Resource policies provide you with a powerful mechanism for modeling your event buses across multiple accounts, and give you fine-grained control over EventBridge API invocations.

## Why this project is used

Learn more about Amazon EventBridge resource policies and multi-account event bus topologies. This repo contains sample code for the AWS re:Invent 2020 session "Building event-driven applications with Amazon EventBridge" (https://youtu.be/Wk0FoXTUEjo) and the AWS Compute blog post "Simplifying cross-account access with Amazon EventBridge" (https://amzn.to/3o0Dcz4)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, regex, requests, six
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: blog/account-a-web-store/order_function/app.py, blog/account-c-invoice-processing/invoice_processing/invoice_processing_function/app.py, patterns/multi-bus-multi-account-pattern/blue-service-account/blue-service-app/blue_p_e1/app.py, patterns/multi-bus-multi-account-pattern/blue-service-account/blue-service-app/blue_s_e2/app.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Application integration for platform builders: Modern distributed applications leverage diverse integration components such as queues, event brokers, and workflows. To enhance developer productivity and enforce best practices, platform architects automate the management of these components, incorporating robust logging, monitoring, and security measures. In this session, explore the implementat
- Application integration for platform builders: [](https://youtu.be/4lejvOd42_M?si=UiulkXSIj69FF_hN)
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eventbridge-resource-policy-samples/blob/main/README.md
- README SHA: 889abd6f6f7a2b1e0bad7012b161286a54ba9e52
- Manifests: blog/pyproject.toml, patterns/cross-region-cross-account-pattern/Makefile, patterns/multi-bus-multi-account-pattern/Makefile, patterns/single-bus-multi-account-pattern/Makefile, blog/account-a-web-store/order_function/requirements.txt, blog/account-c-invoice-processing/invoice_processing/requirements.txt
- Sampled source files: blog/account-a-web-store/order_function/app.py, blog/account-c-invoice-processing/invoice_processing/invoice_processing_function/app.py, patterns/multi-bus-multi-account-pattern/blue-service-account/blue-service-app/blue_p_e1/app.py, patterns/multi-bus-multi-account-pattern/blue-service-account/blue-service-app/blue_s_e2/app.py
- Git tree state: captured
- Evidence fingerprint: 74f605f33a855c8f93c4c1c13adce460e7424ed78ef6a9b532f6cc043e20849f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
