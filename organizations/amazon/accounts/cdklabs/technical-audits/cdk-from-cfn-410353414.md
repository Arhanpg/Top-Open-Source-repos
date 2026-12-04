# cdklabs/cdk-from-cfn

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-from-cfn
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:44:50+00:00

## Project purpose

cdk-from-cfn is a command-line tool that converts AWS CloudFormation templates into AWS CDK code. It supports multiple programming languages including TypeScript, Python, Java, Go, and C#.

## Why this project is used

A cloudformation json -> cdk typescript transpiler.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, C#, Java, Go, TypeScript, Python, Just
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, aws-config, aws-sdk-cloudformation, aws-sdk-s3, aws-smithy-runtime-api, aws-smithy-types, base64, cdk-from-cfn-macros, cdk-from-cfn-testing, cdk-from-cfn-testing-end-to-end, clap, futures, github.com/Masterminds/semver/v3, github.com/aws/aws-cdk-go/awscdk/v2, github.com/aws/constructs-go/constructs/v10, github.com/aws/jsii-runtime-go, github.com/cdklabs/awscdk-asset-awscli-go/awscliv1/v2, github.com/cdklabs/awscdk-asset-kubectl-go/kubectlv20/v2, github.com/cdklabs/awscdk-asset-node-proxy-agent-go/nodeproxyagentv5/v2, github.com/mattn/go-isatty, github.com/yuin/goldmark, golang.org/x/lint, golang.org/x/mod, golang.org/x/sys, golang.org/x/tools, indexmap, nom, phf, phf_codegen, pretty_assertions, proc-macro2, quote, serde, serde-enum-str, serde_json, serde_yaml, serial_test, similar, syn, thiserror, tokio, topological-sort, tsx, typescript, voca_rs, walkdir, zip
- Build/package tools: Cargo manifest, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cdk-from-cfn-macros/src/lib.rs, cdk-from-cfn-testing-end-to-end/src/client/mod.rs, cdk-from-cfn-testing-end-to-end/src/controller/helpers/mod.rs, cdk-from-cfn-testing-end-to-end/src/controller/mod.rs

## Setup and usage

- Installation: cargo install cdk-from-cfn
- Usage: cdk-from-cfn [INPUT] [OUTPUT] --language --name [--as ]
- Usage: - INPUT is the input file path (STDIN by default).
- Usage: - OUTPUT is the output file path; if not specified, output will be printed on your command line (STDOUT by default).
- Usage: - --name (optional, -s for short) sets the name of the generated stack or construct class (NoctStack by default). --stack-name is a deprecated alias of --name and prints a warning.
- Usage: - --as (optional) specifies the output type: stack (default) or construct. Use construct to generate a reusable CDK construct instead of a standalone stack.
- Node.js Module Usage: cdk-from-cfn leverages WebAssembly (WASM) bindings to provide a cross-platform npm module, which exposes apis to be used in Node.js projects. Simply take a dependency on cdk-from-cfn in your package.json and utilize it as you would a normal module. i.e.
- Node.js Module Usage: import * as cdk_from_cfn from 'cdk-from-cfn';

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-from-cfn/blob/main/README.md
- README SHA: 465e3e1b87e6971e3ebc1619535da7e2bd99addc
- Manifests: Cargo.toml, cdk-from-cfn-macros/Cargo.toml, cdk-from-cfn-testing-end-to-end/Cargo.toml, cdk-from-cfn-testing/Cargo.toml, wasm-tests/package.json, cdk-from-cfn-testing/boilerplate/golang/go.mod
- Sampled source files: cdk-from-cfn-macros/src/lib.rs, cdk-from-cfn-testing-end-to-end/src/client/mod.rs, cdk-from-cfn-testing-end-to-end/src/controller/helpers/mod.rs, cdk-from-cfn-testing-end-to-end/src/controller/mod.rs
- Git tree state: captured
- Evidence fingerprint: f9a4251978fe4e48d00664069a37fd10e34a0a39bb3c7c2607ca31b968ca4dc7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
