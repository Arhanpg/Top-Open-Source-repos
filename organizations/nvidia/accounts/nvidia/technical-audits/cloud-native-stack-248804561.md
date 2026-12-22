# NVIDIA/cloud-native-stack

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cloud-native-stack
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:45:43+00:00

## Project purpose

NVIDIA Cloud Native Stack (CNS) is a collection of software to run cloud native workloads on NVIDIA GPUs. NVIDIA Cloud Native Stack is based on Ubuntu/RHEL, Kubernetes, Helm and the NVIDIA GPU and Network Operator.

## Why this project is used

Run cloud native workloads on NVIDIA GPUs

## Core features

No separately supported feature list extracted.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: optimizations/update_versions.sh, playbooks/files/conf_compu_snp_install.sh, playbooks/files/redfish.py, playbooks/setup.sh

## Setup and usage

- Installation: Run the below commands to clone the NVIDIA Cloud Native Stack.
- Installation: git clone -b 26.6.0 https://github.com/NVIDIA/cloud-native-stack.git
- Installation: cd cloud-native-stack/playbooks
- Installation: Update the hosts file in playbooks directory with master and worker nodes(if you have) IP's with username and password like below
- Installation: ansible_ssh_user=nvidia ansible_ssh_pass=nvidipass ansible_sudo_pass=nvidiapass ansible_ssh_common_args='-o StrictHostKeyChecking=no'
- Installation: ansible_ssh_user=nvidia ansible_ssh_pass=nvidiapass ansible_sudo_pass=nvidiapass ansible_ssh_common_args='-o StrictHostKeyChecking=no'
- Installation: Install the NVIDIA Cloud Native Stack stack by running the below command. "Skipping" in the ansible output refers to the Kubernetes cluster is up and running.
- Installation: bash setup.sh install

## Limitations and caveats

- Advanced Settings for NVIDIA Platforms: - Optimizations for NVIDIA GB200 NVL72

## Evidence and provenance

- README: https://github.com/NVIDIA/cloud-native-stack/blob/master/README.md
- README SHA: 0be70cd81ef6c7c9587af47c77026e8bf7e7b512
- Manifests: none
- Sampled source files: optimizations/update_versions.sh, playbooks/files/conf_compu_snp_install.sh, playbooks/files/redfish.py, playbooks/setup.sh
- Git tree state: captured
- Evidence fingerprint: c08b1ffacc903bbdffb94af3628a9a6e01df9d05c2b5d652267968dffb6650eb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
