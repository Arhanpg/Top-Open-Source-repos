# aws/aws-lambda-web-adapter

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-lambda-web-adapter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T19:01:04+00:00

## Project purpose

A tool to run web applications on AWS Lambda

## Why this project is used

Run web applications on AWS Lambda

## Core features

- Run web applications on AWS Lambda: Run web applications on AWS Lambda
  - Evidence: README.md#Features
- Supports Amazon API Gateway Rest API and Http API endpoints, Lambda Function URLs, and Application Load Balancer: Supports Amazon API Gateway Rest API and Http API endpoints, Lambda Function URLs, and Application Load Balancer
  - Evidence: README.md#Features
- Supports VPC Lattice Lambda event structure version V2 with target-group configuration; V1 events are treated as non-HTTP events and passed through to AWS_LWA_P: Supports VPC Lattice Lambda event structure version V2 with target-group configuration; V1 events are treated as non-HTTP events and passed through to AWS_LWA_PASS_THROUGH_PATH (default /events)
  - Evidence: README.md#Features
- Supports Lambda managed runtimes, custom runtimes and docker OCI images: Supports Lambda managed runtimes, custom runtimes and docker OCI images
  - Evidence: README.md#Features
- Supports Lambda Managed Instances for multi-concurrent request handling: Supports Lambda Managed Instances for multi-concurrent request handling
  - Evidence: README.md#Features
- Supports Lambda SnapStart with before-checkpoint and after-restore hooks: Supports Lambda SnapStart with before-checkpoint and after-restore hooks
  - Evidence: README.md#Features
- Supports any web frameworks and languages, no new code dependency to include: Supports any web frameworks and languages, no new code dependency to include
  - Evidence: README.md#Features
- Automatic encode binary response: Automatic encode binary response
  - Evidence: README.md#Features
- Enables graceful shutdown: Enables graceful shutdown
  - Evidence: README.md#Features
- Supports response payload compression: Supports response payload compression
  - Evidence: README.md#Features
- Supports response streaming: Supports response streaming
  - Evidence: README.md#Features
- Supports multi-tenancy via tenant ID propagation: Supports multi-tenancy via tenant ID propagation
  - Evidence: README.md#Features
- Supports non-http event triggers: Supports non-http event triggers
  - Evidence: README.md#Features

## Technology stack

- Languages: Rust, Makefile, JavaScript, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @heroicons/react, @tailwindcss/forms, @tailwindcss/line-clamp, @tailwindcss/typography, @types/ms, @types/node, @types/react, @types/react-dom, @vercel/git-hooks, autoprefixer, aws-credential-types, aws-sigv4, base64, bytes, clsx, criterion, date-fns, dinero.js, eslint, eslint-config-next, flate2, http, http-body, http-body-util, httpmock, hyper, hyper-rustls, hyper-util, lambda_http, lint-staged, ms, next, postcss, prettier, prettier-plugin-tailwindcss, react, react-dom, serde_json, sharp, tailwindcss, tokio, tokio-retry, tower, tower-http, tracing, typescript, url
- Build/package tools: Cargo manifest, Docker build configuration, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.rs, benches/common/mod.rs, src/readiness.rs, src/snapstart.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See SECURITY for vulnerability reporting and CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-lambda-web-adapter/blob/main/README.md
- README SHA: c1940fb204405942090a59a615ce356ad31cf598
- Manifests: Cargo.toml, Makefile, examples/go-http-zip/go.mod, examples/nextjs-response-streaming/Dockerfile, examples/nextjs-response-streaming/package.json, examples/nginx-zip/Makefile
- Sampled source files: src/main.rs, benches/common/mod.rs, src/readiness.rs, src/snapstart.rs
- Git tree state: captured
- Evidence fingerprint: 6c6f7bc183a0295e3ec45fcfd5a2d643fc0a7844f6089b2aab5777b9f4b887d5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
