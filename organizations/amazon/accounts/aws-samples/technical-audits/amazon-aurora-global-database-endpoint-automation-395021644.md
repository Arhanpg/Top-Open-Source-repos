# aws-samples/amazon-aurora-global-database-endpoint-automation

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-aurora-global-database-endpoint-automation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:30:47+00:00

## Project purpose

This solution includes a cloudformation template and a python script. This document will describe how to use this solution.

## Why this project is used

This sample code can be used to manage Aurora global database endpoints. After failover the global database writer endpoints swap from one region to the other.  This solution automates creation and management of Route 53 based endpoints, so the applications don't have to change the connections strings.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: buildstack.py, create_managed_endpoint.py, delete_gdb_entry.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Current Limitations: * **Partial SSL Support** - Since the solution uses a Route 53 CNAME, the SSL certificate will not be able to validate the aurora servername. For example pgsql client verify-full or mysql client ssl-verify-server-cert will fail to validate server identity.
- Current Limitations: * **Non-failover regional cluster promotion** - Currently there is no way to distinguish between an unplanned failover cluster promotion using detach and promote, and just a regional cluster promotion for non-failover/DR reasons.
- Current Limitations: To address this specific issue, in a situation where you only want to promote a regional cluster, and don't wish the solution to treat it as an unplanned failover event, please use the supplied delete_gdb_entry.py script.
- Current Limitations: For example, if you want to detach and promote a regional cluster named regional-cluster-1 in us-wets-2 without causing an unplanned failover, you would run the command below.
- Current Limitations: python3 delete_gdb_entry.py --regional-cluster-name='regional-cluster-1' --region-name='us-west-2'

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-aurora-global-database-endpoint-automation/blob/main/README.md
- README SHA: 93a6b1aa7d9b1608f435432cd724a9b54f72e073
- Manifests: none
- Sampled source files: buildstack.py, create_managed_endpoint.py, delete_gdb_entry.py
- Git tree state: captured
- Evidence fingerprint: 6bfc8ce750b2df283a133d3283a4e4ea3af9b6c820df8e6e4bd466e593ecbdc4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
