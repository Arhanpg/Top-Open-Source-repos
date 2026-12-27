# awslabs/aws-support-tools

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-support-tools
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:05:05+00:00

## Project purpose

A curated collection of diagnostic and troubleshooting tools for AWS services. Each tool lives in its own folder, organized by the AWS service it targets. Most are scripts (Python, Bash, PowerShell) that help you investigate, fix, or automate something specific.

## Why this project is used

Tools and sample code provided by AWS Premium Support.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, PowerShell, C, TSQL, Ruby, Makefile, HTML, TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-xray-sdk, boto3
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: OpsWorks/sample-cookbooks/cpulimit-ruby/files/default/cpulimit-master/src/cpulimit.c, OpsWorks/sample-cookbooks/cpulimit-ruby/files/default/cpulimit-master/src/list.c, OpsWorks/sample-cookbooks/cpulimit-ruby/files/default/cpulimit-master/src/list.h, OpsWorks/sample-cookbooks/cpulimit-ruby/files/default/cpulimit-master/src/memrchr.c

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See SECURITY.md for reporting vulnerabilities.

## Evidence and provenance

- README: https://github.com/awslabs/aws-support-tools/blob/master/README.md
- README SHA: c6f2d97d22157bc680d5583a3df12d4a09ab7756
- Manifests: WAF/WAF-Enhanced-Replicator/requirements.txt, Lambda/BuildLambdaLayers/nodejs/requirements.txt, Lambda/BuildLambdaLayers/python/requirements.txt, OpsWorks/sample-cookbooks/cpulimit-ruby/files/default/cpulimit-master/Makefile, OpsWorks/sample-cookbooks/cpulimit-ruby/files/default/cpulimit-master/src/Makefile, OpsWorks/sample-cookbooks/cpulimit-ruby/files/default/cpulimit-master/tests/Makefile
- Sampled source files: OpsWorks/sample-cookbooks/cpulimit-ruby/files/default/cpulimit-master/src/cpulimit.c, OpsWorks/sample-cookbooks/cpulimit-ruby/files/default/cpulimit-master/src/list.c, OpsWorks/sample-cookbooks/cpulimit-ruby/files/default/cpulimit-master/src/list.h, OpsWorks/sample-cookbooks/cpulimit-ruby/files/default/cpulimit-master/src/memrchr.c
- Git tree state: captured
- Evidence fingerprint: d005d8429b69aac1a18036de33ffbda834873617988b7a091705bb7c406f54b5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
