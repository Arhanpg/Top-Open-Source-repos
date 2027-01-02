# NVIDIA/nvidia-kernel-patches-verification

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nvidia-kernel-patches-verification
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:25:28+00:00

## Project purpose

A script to check if a list of upstream Linux kernel commit SHAs are present (cherry-picked, backported, or otherwise) in a target branch, or to identify their status in your local repository.

## Why this project is used

A script to check if a list of upstream Linux kernel commit SHAs are present (cherry-picked, backported, or otherwise) in a target branch, or to identify their status in your local repository.

## Core features

- Checks if each upstream SHA is present in the target branch (or current branch by default).: Checks if each upstream SHA is present in the target branch (or current branch by default).
  - Evidence: README.md#Features
- Detects cherry-picked or backported commits by matching commit titles and trailers.: Detects cherry-picked or backported commits by matching commit titles and trailers.
  - Evidence: README.md#Features
- Compares patch content, ignoring commit message trailers and context-only changes.: Compares patch content, ignoring commit message trailers and context-only changes.
  - Evidence: README.md#Features
- **Match by title (-t)**: find the reference commit on upstream by title instead of list SHA; useful when the branch was rebased and list SHAs are no longer in u: **Match by title (-t)**: find the reference commit on upstream by title instead of list SHA; useful when the branch was rebased and list SHAs are no longer in upstream history.
  - Evidence: README.md#Features
- Outputs a summary of results: EXISTS, REVIEW, ABSENT, BADSHA.: Outputs a summary of results: EXISTS, REVIEW, ABSENT, BADSHA.
  - Evidence: README.md#Features
- Sections the summary so the attention-needed entries (REVIEW, ABSENT, BADSHA) are listed out individually and are easy to reference — shown even in quiet mode.: Sections the summary so the attention-needed entries (REVIEW, ABSENT, BADSHA) are listed out individually and are easy to reference — shown even in quiet mode.
  - Evidence: README.md#Features
- Supports quiet mode, dry run, and verbose (debug) output.: Supports quiet mode, dry run, and verbose (debug) output.
  - Evidence: README.md#Features
- Flexible: can specify branch and upstream (URL or remote/branch).: Flexible: can specify branch and upstream (URL or remote/branch).
  - Evidence: README.md#Features

## Technology stack

- Languages: Shell, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: check_kernel_config.py

## Setup and usage

- Usage: For a machine supporting both Grace and Vera, including the Vera non-upstream
- Usage: and hardware-workaround addendum, run:
- Usage: $ python3 check_kernel_config.py -c /boot/config-$(uname -r) grace-baremetal-kernel-config.txt vera-baremetal-kernel-config.txt vera-baremetal-kernel-config-addendum.txt
- Usage: The checker groups results by specification table and reports only failures by
- Usage: default. Add -v to include passing options. It accepts a kernel build
- Usage: configuration such as .config in place of /boot/config-$(uname -r).

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nvidia-kernel-patches-verification/blob/main/README.md
- README SHA: 606e2039de73c2c4f361d8392de2082488ec8a09
- Manifests: none
- Sampled source files: check_kernel_config.py
- Git tree state: captured
- Evidence fingerprint: a74d35c1cebd8dd456873f4cfcfd6a62d290a72ebd4ff08ed642633c60e690d4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
