# aws/fiat-extension-for-x402-py

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/fiat-extension-for-x402-py
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:00:05+00:00

## Project purpose

Accept fiat payments for HTTP APIs through the x402 protocol with **AWS Marketplace Agentic Commerce**.

## Why this project is used

AWS Marketplace Agentic Commerce payment schemes for the x402 protocol (Python)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, cryptography, httpx, mangum, pyjwt, x402
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/fiat_extension_x402/agentic_commerce/exact/server.py, src/fiat_extension_x402/__init__.py, src/fiat_extension_x402/agentic_commerce/__init__.py, src/fiat_extension_x402/agentic_commerce/exact/__init__.py

## Setup and usage

- Quick start (FastAPI): from fastapi import FastAPI
- Quick start (FastAPI): from x402 import x402Facilitator, x402ResourceServer
- Quick start (FastAPI): from x402.http.middleware.fastapi import payment_middleware
- Quick start (FastAPI): from x402.http.types import PaymentOption, RouteConfig
- Quick start (FastAPI): from fiat_extension_x402 import (
- Quick start (FastAPI): AgenticCommerceVerifier,
- Quick start (FastAPI): KmsQuoteSignerConfig,
- Quick start (FastAPI): KmsSellerKeyResolver,

## Limitations and caveats

- Security: Verification is stateless: a payment is accepted again until it expires unless
- Security: the seller records the payment_id claim of each verified payment token in a
- Security: store shared by all its instances. Never key on a paymentId the buyer sends in
- Security: the payment payload: the buyer sets it and nothing checks it.
- Security: Read docs/security.md before going to production. To report
- Security: a vulnerability, see CONTRIBUTING.

## Evidence and provenance

- README: https://github.com/aws/fiat-extension-for-x402-py/blob/main/README.md
- README SHA: c99c4b45fa27bbbd5bf9a9fc4dcc5fc6bd6c7d7e
- Manifests: pyproject.toml, examples/lambda_seller/requirements.txt
- Sampled source files: src/fiat_extension_x402/agentic_commerce/exact/server.py, src/fiat_extension_x402/__init__.py, src/fiat_extension_x402/agentic_commerce/__init__.py, src/fiat_extension_x402/agentic_commerce/exact/__init__.py
- Git tree state: captured
- Evidence fingerprint: aa1282d8b92b994c3126c55f241cc9ef29c9cb31b64e201e3473402f42d29e69

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
