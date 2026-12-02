---
repository: zama-ai/tfhe-rs
url: https://github.com/zama-ai/tfhe-rs
category: emerging-technologies
subcategory: privacy-preserving-cryptography
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T2 / E2 / Production-oriented.
---

# zama-ai/tfhe-rs

**GitHub:** [https://github.com/zama-ai/tfhe-rs](https://github.com/zama-ai/tfhe-rs)  
**Category:** emerging-technologies / privacy-preserving-cryptography  
**Source-report category:** 20. Other Valuable and Emerging Categories  
**Stars in report (2026-12-02):** 1,700  
**License in report:** BSD-3-Clause-Clear (Commercial Patent License Required)  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Pure-Rust reference implementation of the TFHE Fully Homomorphic Encryption scheme enabling Boolean and exact integer arithmetic directly over encrypted ciphertexts—including programmable bootstrapping—without decrypting user data on untrusted servers.

## Why it is useful

Brings FHE from academic prototypes to an ergonomic Rust, C, and client-side WebAssembly API backed by optional GPU and HPU hardware acceleration.

## Core features

Three abstraction tiers (High-Level Rust API, mid-level Boolean/shortint/integer circuits, low-level Core Crypto API); programmable bootstrapping; size-efficient public-key encryption + ciphertext/server-key compression; C FFI bindings and browser WASM JS API; GPU & HPU acceleration backends.

## Technology stack

Pure Rust (MSRV >= 1.91.1), Cargo.toml feature flags (boolean, shortint, integer), C bindings, WASM/JS (node-tfhe), optional GPU/HPU (setup_hpu.sh).

## Architecture

Layered pure-Rust cryptographic engine implementing Torus FHE over lattice ciphertexts, exposing high-level encrypted integer primitives above core bootstrapping math.

## Installation and quick start

Add tfhe = { version = "*", features = ["boolean", "shortint", "integer"] } to Cargo.toml (Rust >=1.91.1) and compile with cargo run --release.

## Practical use cases and integration

Confidential healthcare/financial scoring, encrypted blockchain smart contracts, private database queries, and zero-trust cloud computation.

## Community and trend evidence

Based on Asiacrypt 2016 Best Paper; reached v1.0.0 stability (Feb 2025) and v1.8 docs (2026); 1.7k stars and active community forum.

## License and security

CRITICAL LICENSING & SECURITY CAVEATS: BSD-3-Clause- Clear is free for research/dev/prototyping, but commercial deployment requires purchasing a separate Zama patent license; additionally, side-channel attack mitigations are NOT yet implemented.

## Limitations and risks

Commercial patent fee; missing side-channel defenses; Windows AArch64 unsupported (missing CSPRNG entropy source); debug builds are prohibitively slow (must use --release).

## Engineering value score

8.91 / 10 (Usefulness: 8.8 | Popularity: P3 (C:7.6) | Trend: T2 (A:9.0) — U:8.8 P:8.0 I:9.8 Q:9.4 D:9.2 C:7.6 A:9.0 N:9.8 G:8.6 R:9.6).

## Evidence and audit status

Directly browsed GitHub repo and docs.zama.org/tfhe-rs (github.com/zama-ai/tfhe-rs). README, Cargo.toml usage, MSRV, patent terms, and side-channel caveat verified; raw Cargo.toml and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
