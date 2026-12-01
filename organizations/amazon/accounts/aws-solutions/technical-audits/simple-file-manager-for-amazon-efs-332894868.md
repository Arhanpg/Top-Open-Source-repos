# aws-solutions/simple-file-manager-for-amazon-efs

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/simple-file-manager-for-amazon-efs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:14:21+00:00

## Project purpose

⚠️🚨⚠️ Simple File Manager for Amazon EFS has been deprecated. Customers assume responsibility for maintenance and API-related updates. You can find other AWS Solutions in the AWS Solutions Library. ⚠️🚨⚠️

## Why this project is used

Serverless web application to manage data in your Amazon EFS Filesystem

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Vue, Shell, JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-amplify/api, @aws-amplify/core, @vue/cli-plugin-babel, @vue/cli-plugin-eslint, @vue/cli-service, @vue/compat, @vue/compiler-sfc, aws-amplify, aws-amplify-vue, babel-eslint, bootstrap, bootstrap-icons, boto3, botocore, chalice, core-js, eslint, eslint-plugin-vue, http-proxy-middleware, pytest, pytest-cov, pytest-mock, pyyaml, requests_toolbelt, selenium, urllib3, vue, vue-router, webpack, webpack-subresource-integrity
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/api/app.py, source/web/src/common/file-events.js, source/web/src/common/mixins.js, source/web/src/common/utils.js

## Setup and usage

- Getting Started: 1. Launch the solution by following the steps in the Install section.
- Getting Started: * *Make sure to review the installation parameters section.*
- Getting Started: 2. Follow the stack creation prompts in CloudFormation.
- Getting Started: 3. When the deployment is completed, you will find the URL to the application in the "Outputs" tab of the stack.
- Getting Started: 4. Navigate to the application URL in a web browser.
- Getting Started: *During stack creation, you will have received an email containing your initial login credentials.*
- Getting Started: 5. Use the inital credentials to sign in. You will be required to create a new password.
- Getting Started: 6. Upon successful authentication, the application will route you to the home page, where you will see all the EFS Filesystems in your account for the selected region.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-solutions/simple-file-manager-for-amazon-efs/blob/main/README.md
- README SHA: ed935903f823a91e56aaffe31368a01c1e48567a
- Manifests: source/api/requirements.txt, source/web/package.json, test/e2e/requirements.txt, test/unit/requirements.txt
- Sampled source files: source/api/app.py, source/web/src/common/file-events.js, source/web/src/common/mixins.js, source/web/src/common/utils.js
- Git tree state: captured
- Evidence fingerprint: 8ca7c45f7221ba0b2ed7a649dded58fd1e5ac8548b2747297cfbeadbe5a01981

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
