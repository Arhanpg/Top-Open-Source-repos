---
repository: mjmirza/app-store-compliance
url: https://github.com/mjmirza/app-store-compliance
category: android-mobile-development
subcategory: compliance-tools
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, guard script and custom LICENSE inspected
---

# mjmirza/app-store-compliance

**GitHub:** [https://github.com/mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance)  
**Category:** Android and mobile development / app-store submission readiness  
**Default branch:** `main`  
**Audit status:** Manual static review of the checklist, scanner/guard workflow and license. The guard was not run against an app project, and no store submission was tested.

## Technology stack

- **Project type:** Documentation playbook plus a pre-submission source scanner and agent-hook integration.
- **Primary implementation:** Bash guard script, Markdown checklists/reference documents and agent configuration under `agent-os/`.
- **Platforms covered:** Apple App Store and Google Play, with README references to native and cross-platform app projects including Flutter, React Native/Expo and Ionic/Capacitor.
- **Agent integrations:** README describes use from Claude Code and other coding tools, including submit-command guard/hook workflows.
- **License:** OpenRoots Agent License 2.3 (`LicenseRef-OpenRoots-ORA-2.3`), a custom license; it is not an ordinary MIT/Apache project license.

## Core features

- Provides policy/checklist material intended to catch likely App Store and Google Play rejection causes before submission.
- Includes a shell guard that scans an app directory and prints findings, severity and file/line context where available.
- Documents integration as a pre-submit guard for supported coding-agent tools.
- Explains what the scan can and cannot prove, and directs developers to complete account/listing checks that require human review.
- Provides remediation guidance and an appeal playbook for developers responding to store rejections.

## Why and how it is useful

This repository is useful as a pre-submission checklist and static guard for mobile app projects. It can surface some code/configuration risks early, while also helping developers track review requirements that cannot be inferred from source code alone. It is not a substitute for reading the current store policies, manually checking account/listing information or submitting the app for review.

## Evidence and verification status

- [Upstream README](https://github.com/mjmirza/app-store-compliance/blob/main/README.md)
- [Guard script](https://github.com/mjmirza/app-store-compliance/blob/main/agent-os/hooks/app-store-compliance-guard.sh)
- [LICENSE](https://github.com/mjmirza/app-store-compliance/blob/main/LICENSE)
- [Canonical OpenRoots ORA 2.3 license text](https://openroots.org/licenses/ora/2.3/legalcode.txt)
- Verified: repository purpose, guard entry point, supported use patterns, explicit “scan does not guarantee approval” boundary and license summary file.
- **License caveat:** The repository's LICENSE identifies ORA 2.3 and summarizes a revenue-based Root/Canopy model. It says AI training is not granted by those tiers and needs a separate Compute license. The file itself says it is a pointer to the canonical license; consult the linked operative text before use or redistribution. This dossier does not interpret the license legally.
- **Coverage caveat:** A clean scan is not a statement that Apple or Google will approve an app. Policy interpretation, account standing, store listing metadata, privacy disclosures and reviewer judgment are outside the guarantees of a source scanner.
- **Security caveat:** A pre-submit hook can influence whether a submit command proceeds. Review the hook's behavior and local configuration before enabling it in a production workflow.
- Not verified: scanner accuracy/recall, false-positive rate, policy freshness, supported project coverage, hook installation, or any real store-review outcome.
