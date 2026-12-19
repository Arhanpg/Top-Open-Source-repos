# aws/aws-jupyter-proxy

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-jupyter-proxy
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:31:30+00:00

## Project purpose

A Jupyter server extension to proxy requests with AWS SigV4 authentication.

## Why this project is used

A Jupyter server extension to proxy requests with AWS SigV4 authentication

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws_jupyter_proxy/__init__.py, aws_jupyter_proxy/awsconfig.py, aws_jupyter_proxy/awsproxy.py, aws_jupyter_proxy/handlers.py

## Setup and usage

- Usage: Using this requries no additional dependencies in the client-side code. Just use the regular AWS JavaScript/TypeScript SDK methods and add any dummy credentials and change the endpoint to the /awsproxy endpoint.
- Usage: import * as AWS from 'aws-sdk';
- Usage: import SageMaker from 'aws-sdk/clients/sagemaker';
- Usage: // Reusable function to add the XSRF token header to a request
- Usage: function addXsrfToken (request: AWS.Request ) {
- Usage: const cookie = document.cookie.match('\\b' + '_xsrf' + '=([^;]*)\\b');
- Usage: const xsrfToken = cookie ? cookie[1] : undefined;
- Usage: if (xsrfToken !== undefined) {

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-jupyter-proxy/blob/master/README.md
- README SHA: 461bc92accad423762d9cf3db2e834b513197b4d
- Manifests: setup.py
- Sampled source files: aws_jupyter_proxy/__init__.py, aws_jupyter_proxy/awsconfig.py, aws_jupyter_proxy/awsproxy.py, aws_jupyter_proxy/handlers.py
- Git tree state: captured
- Evidence fingerprint: 07ba09b6c2dbb5b7ee93fd2360df2703b88cd0e20b41fb1fb54bcc464e5feb4c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
