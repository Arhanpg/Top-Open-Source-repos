# aws/aws-sigv4-auth-cassandra-python-driver-plugin

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sigv4-auth-cassandra-python-driver-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:32:29+00:00

## Project purpose

The current version is 4.0.2. Please see the changelog for details on version history.

## Why this project is used

A SigV4 authentication plugin for the open-source Python Driver for Apache Cassandra. Allows use of IAM users and roles.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cassandra_sigv4/__init__.py, cassandra_sigv4/auth.py, setup.py

## Setup and usage

- Example Usage: ssl_context = SSLContext(PROTOCOL_TLSv1_2)
- Example Usage: ssl_context.load_verify_locations('./AmazonRootCA1.pem')
- Example Usage: ssl_context.verify_mode = CERT_REQUIRED
- Example Usage: boto_session = boto3.Session(aws_access_key_id="AKIAIOSFODNN7EXAMPLE",
- Example Usage: aws_secret_access_key="wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
- Example Usage: aws_session_token="AQoDYXdzEJr... ",
- Example Usage: region_name="us-east-2")
- Example Usage: auth_provider = SigV4AuthProvider(boto_session)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sigv4-auth-cassandra-python-driver-plugin/blob/main/README.md
- README SHA: 31546a5bb07a9e97d39239355132a4293788281c
- Manifests: setup.py
- Sampled source files: cassandra_sigv4/__init__.py, cassandra_sigv4/auth.py, setup.py
- Git tree state: captured
- Evidence fingerprint: 3aa04af1e436cbd920db0b02e6b07fb13e2bfd0f6ca186891f8e08aeee1a969f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
