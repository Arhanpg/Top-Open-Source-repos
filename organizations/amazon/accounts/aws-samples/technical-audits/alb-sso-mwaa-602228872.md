# aws-samples/alb-sso-mwaa

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/alb-sso-mwaa
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:04:30+00:00

## Project purpose

This is the accompanying solution to the AWS blogpost "Automating secure access to multiple Amazon MWAA environments using existing OpenID Connect (OIDC) single-sign-on (SSO) authentication and authorization"

## Why this project is used

This is the accompanying solution to the AWS blogpost "Automating secure access to multiple Amazon MWAA environments using existing OpenID Connect (OIDC) single-sign-on (SSO) authentication and authorization"

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Batchfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk-lib, boto3, cdk_nag, cffi, constructs, cryptography, pyjwt, pytest, requests, urllib3
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cdk/app.py, cdk/customer_alb_stack/__init__.py, cdk/customer_alb_stack/alb_stack.py, cdk/customer_vpc_stack/__init__.py

## Setup and usage

- Architecture for Quickstart: The solution architecture diagram with numbered call flow sequence to integrate with an existing Amazon MWAA environment with Public Access mode is shown below:
- Architecture for Quickstart: 1. User-agent resolves ALB DNS domain name from DNS resolver.
- Architecture for Quickstart: 2. User-agent sends login request to the ALB path /aws_mwaa/aws-console-sso.
- Architecture for Quickstart: 3. ALB redirects the user-agent to the OIDC identity provider (Idp) authentication endpoint, and the user-agent authenticates with the OIDC Idp.
- Architecture for Quickstart: 4. If user authentication is successful, the OIDC Idp redirects the user-agent to the configured ALB redirect_url with authorization code included in the redirect URL.
- Architecture for Quickstart: 5. ALB uses the authorization code to get access_token and OpenID JWT token with "openid email" scope from the OIDC Idp, and forwards the login request to the Amazon MWAA Authenticator Lambda target with the JWT token included in the request header x-amzn-oidc-data.
- Architecture for Quickstart: 6. Amazon MWAA Authenticator Lambda verifies the JWT token in the request header using ALB public keys, and uses the configured fixed rbac_role to login to the requested mwaa_env environment. Quick start option does not perform any user authorization for the configured rbac_role.
- Architecture for Quickstart: 7. Amazon MWAA Authenticator Lambda routes the user-agent to the Apache Airflow console in the requested Amazon MWAA Environment with login token through the ALB.

## Limitations and caveats

- Security: See CONTRIBUTING and CODE OF CONDUCT for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/alb-sso-mwaa/blob/main/README.md
- README SHA: 92dc25f85d0a67e6d1cf39d1ddb28f05d8e9524f
- Manifests: cdk/package.json, cdk/requirements.txt, cdk/mwaa_authx_lambda_code/requirements.txt, cdk/quickstart_mwaa_authx_lambda_code/requirements.txt
- Sampled source files: cdk/app.py, cdk/customer_alb_stack/alb_stack.py
- Git tree state: captured
- Evidence fingerprint: 4cc71ada3718c2a8f5e83f9c51511cac07e518c0561049e6bc4672c501522844

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
