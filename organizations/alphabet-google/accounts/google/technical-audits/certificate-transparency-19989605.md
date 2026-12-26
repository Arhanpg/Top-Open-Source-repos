# google/certificate-transparency

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/certificate-transparency
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:40:36+00:00

## Project purpose

certificate-transparency: Auditing for TLS certificates =======================================================

## Why this project is used

Auditing for TLS certificates.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, Shell, M4, Makefile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Twisted, absl-py, bitstring, cryptography, dnspython, ecdsa, jsonschema, mock, protobuf, requests
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: autogen.sh, cpp/base/notification.cc, cpp/base/notification.h, cpp/base/notification_test.cc

## Setup and usage

No setup information established.

## Limitations and caveats

- substitute gmake or gnumake below if that's what your platform calls it:: make -C certificate-transparency check # build the CT software & self-test
- substitute gmake or gnumake below if that's what your platform calls it:: The source code is generally arranged according to implementation language, in
- substitute gmake or gnumake below if that's what your platform calls it:: the cpp and python subdirectories. (Java
- substitute gmake or gnumake below if that's what your platform calls it:: code are in separate repositories.)
- substitute gmake or gnumake below if that's what your platform calls it:: The key subdirectories are:
- substitute gmake or gnumake below if that's what your platform calls it:: - For the main distributed CT Log itself:
- substitute gmake or gnumake below if that's what your platform calls it:: - cpp/log: Main distributed CT Log implementation.
- substitute gmake or gnumake below if that's what your platform calls it:: - cpp/merkletree: Merkle tree implementation.

## Evidence and provenance

- README: https://github.com/google/certificate-transparency/blob/master/README.md
- README SHA: ace3d22a711586722ba23df59a14a0888101aa35
- Manifests: python/Makefile, python/requirements.txt, python/setup.py, test/Makefile
- Sampled source files: autogen.sh, cpp/base/notification.cc, cpp/base/notification.h, cpp/base/notification_test.cc
- Git tree state: captured
- Evidence fingerprint: ce9923289f8e2770a8c2c1cffaaa9c58b50582c9132c068137c04cead84b9d4d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
