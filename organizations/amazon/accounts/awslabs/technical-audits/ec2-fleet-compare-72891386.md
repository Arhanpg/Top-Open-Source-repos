# awslabs/ec2-fleet-compare

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/ec2-fleet-compare
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:41:56+00:00

## Project purpose

Is a small / fast command-line tool which determine the instance types that fulfil your needs. Filter the output based on fleet size (both specific, or min number of instances), # of vcpu's, GB's of memory, network and disk requirements. The tool will compare all instance variations that meet your criteria and then output a table showing instance/hour cost and total cost per Month.

## Why this project is used

A small command line utility to find the most effective EC2 instances that match a set of requirements.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/ec2FleetCompare/ec2FleetCompare.go

## Setup and usage

- Usage: To view help / option information. All options have defaults, the various options over-ride them.
- Usage: ./ec2FleetCompare --help
- Example Usage: Find linux based ec2 instances with over 8GB ram and at least 4 VCPU's
- Example Usage: ./ec2FleetCompare -c 4 -m 8
- Example Usage: Find cost of 70 c3.xlarge instances with a 3 year partial RI
- Example Usage: ./ec2FleetCompare -n 70 -i c3.xlarge -ri partial3
- Example Usage: Find Windows based ec2 instances that have at least 1TB of SSD instance store disk available.
- Example Usage: ./ec2FleetCompare -os win -dt ssd -d 1024

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/ec2-fleet-compare/blob/master/README.md
- README SHA: a437c12f02dcb39009b6c403fef3db7290188b71
- Manifests: none
- Sampled source files: src/ec2FleetCompare/ec2FleetCompare.go
- Git tree state: captured
- Evidence fingerprint: 43aa6de4983aa36e24f5bafcc1eb96cfc08891cc49ac6abfbd76b6185d054389

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
