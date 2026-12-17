# google/amt-forensics

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/amt-forensics
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:21:53+00:00

## Project purpose

This README contains instructions on how to use the scripts in this repository to retrieve Intel AMT's Audit Log from a Linux machine without knowing the **admin** user's password. The ideas from the script can be used to retrieve other pertinent information from Intel AMT via the ME Interface (MEI).

## Why this project is used

Retrieve Intel AMT's Audit Log from a Linux machine without knowing the admin user's password.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: all_api_calls/getallinfo.sh, amt_local_sys_account.py, decode_amt_auditlog.py, gather_audit_logs.sh

## Setup and usage

- Usage: Once LMS is successfully running as per above, start a new shell:
- Usage: user@host:~$ cd amt-forensics/
- Usage: user@host:~/amt-forensics$ chmod u+x gather_audit_logs.sh
- Usage: user@host:~/amt-forensics$ sudo ls # gather_audit_logs.sh does a hidden sudo
- Usage: user@host:~/amt-forensics$ ./gather_audit_logs.sh
- Usage: user@host:~/amt-forensics$ python ./decode_amt_auditlog.py > decoded_log.txt
- Usage: user@host:~/amt-forensics$ cat decoded_log.txt # Sample Output as example.
- Usage: "AuditAppID": "NETWORK_TIME_APPID",

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/amt-forensics/blob/master/README.md
- README SHA: 707fc8f2f8d4898d2b413d2990711e4160552112
- Manifests: none
- Sampled source files: all_api_calls/getallinfo.sh, amt_local_sys_account.py, decode_amt_auditlog.py, gather_audit_logs.sh
- Git tree state: captured
- Evidence fingerprint: ceca813ffbbe3a3d6a5158ffe25e7b16a0fa969e0a64bc7b5ce32a0a86ff7e02

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
