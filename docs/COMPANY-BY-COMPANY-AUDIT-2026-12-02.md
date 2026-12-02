# Company-by-company technical audit baseline

Updated: 2026-12-02

## Scope and verified baseline

The repository's recursive Git tree was inspected on 2026-12-02. It contains **2,724 repository Markdown dossiers** beneath `organizations/<company>/accounts/<account>/technical-audits/` (excluding per-account index files), covering **9 company directories**. The remaining **142 of the 151 company directories** currently have no generated technical-audit Markdown dossiers.

This baseline count is based on committed Markdown files, not an assertion that all are semantically verified or manually reviewed. The existing audit progress file reports 2,724 YAML audit records, of which 2,680 are `evidence_only`, 41 are `insufficient_evidence`, and 3 are `manual_reviewed`. The pipeline documentation explicitly says bounded source samples are not exhaustive and model-generated records are not human sign-off.

## Company coverage

| Company directory | Dossier count | Coverage note |
|---|---:|---|
| [Alphabet (Google)](../organizations/alphabet-google/README.md) | 181 | Generated dossiers exist; inspect per-account statuses |
| [Amazon](../organizations/amazon/README.md) | 1,180 | Generated dossiers exist; inspect per-account statuses |
| [Apple](../organizations/apple/README.md) | 130 | Generated dossiers exist; inspect per-account statuses |
| [Baidu](../organizations/baidu/README.md) | 188 | Generated dossiers exist; inspect per-account statuses |
| [Microsoft](../organizations/microsoft/README.md) | 251 | Generated dossiers exist; inspect per-account statuses |
| [NVIDIA](../organizations/nvidia/README.md) | 245 | Generated dossiers exist; inspect per-account statuses |
| [SAP](../organizations/sap/README.md) | 351 | Generated dossiers exist; inspect per-account statuses |
| [Siemens](../organizations/siemens/README.md) | 144 | Generated dossiers exist; inspect per-account statuses |
| [Tencent](../organizations/tencent/README.md) | 54 | Generated dossiers exist; inspect per-account statuses |

The other 142 company directories have no generated technical-audit Markdown dossiers in the current tree. Their company landing pages and inventories should be inspected before treating this as proof that the companies have no public repositories.

## Sampled dossier quality findings

The following nine dossier samples were opened directly from the committed Markdown files, one from each currently covered company group:

| Company | Repository | Evidence-based finding |
|---|---|---|
| Microsoft | [Azure/2020-machine-learning-security-evasion-competition](../organizations/microsoft/accounts/azure/technical-audits/2020-machine-learning-security-evasion-competition-264048012.md) | Python/Docker; dependency clues include Flask, LightGBM, NumPy, Hyperopt and LIEF. Competition sample repository; registration/terms are mentioned in extracted README text. |
| Alphabet (Google) | [google-gemini/aistudio-showcase](../organizations/alphabet-google/accounts/google-gemini/technical-audits/aistudio-showcase-963078449.md) | TypeScript/JavaScript/HTML/CSS and Node-oriented dependencies such as Express, Axios, dotenv and ws. README purpose is not present in the extracted evidence, so purpose remains unknown. |
| Apple | [app-store-server-library-java](../organizations/apple/accounts/apple/technical-audits/app-store-server-library-java-647515601.md) | Java server library for App Store Server API, Server Notifications, Retention Messaging API and Advanced Commerce API; Gradle build. |
| NVIDIA | [ai-dynamo/dynamo](../organizations/nvidia/accounts/ai-dynamo/technical-audits/dynamo-942206898.md) | README description identifies a datacenter-scale distributed inference serving framework; repository evidence includes Rust, Python, Go, C++ and manifests for Cargo/Python/Docker. |
| Amazon catalogue account | [ajaxorg/ace](../organizations/amazon/accounts/ajaxorg/technical-audits/ace-1028340.md) | Ace code editor; JavaScript, HTML, CSS and npm manifest evidence. The `ajaxorg` account is marked `official-directory-listed` in the AWS account inventory; this account-level listing is not, by itself, proof that Ace was developed by AWS. |
| Baidu | [ApolloAuto/apollo](../organizations/baidu/accounts/apolloauto/technical-audits/apollo-96246170.md) | README calls it an open autonomous-driving platform; broad C++/Python/TypeScript and CMake/npm ecosystem evidenced. The extracted purpose field itself contains a README parsing artefact and should be corrected in a semantic rerun. |
| SAP | [cap-java/incidents-app](../organizations/sap/accounts/cap-java/technical-audits/incidents-app-919974179.md) | CAP incident-management reference app; Java, CAP CDS, Spring Boot/Maven dependencies, UI5/JavaScript and Docker manifests. |
| Siemens | [industrial-edge/ai-sdk](../organizations/siemens/accounts/industrial-edge/technical-audits/ai-sdk-971402227.md) | Purpose field describes a Python SDK to create, package and test inference pipelines; captured language stats under-represent Python, showing why manifests and README content need semantic review. |
| Tencent | [Tencent/AI-Infra-Guard](../organizations/tencent/accounts/tencent/technical-audits/ai-infra-guard-908108028.md) | Full-stack AI red-teaming / security-assessment platform described as covering agent, skills, MCP, AI infrastructure and jailbreak evaluation; Python, TypeScript, Go, Docker, Go modules and Python manifests evidenced. |

## Dossier enrichment committed in this batch

Eight existing repository dossier pairs (Markdown plus YAML) were updated with corrected purpose text, README-backed core features, more precise technology-stack categories and explicit verification limits:

| Catalogue company/account | Repository dossier |
|---|---|
| Microsoft / Azure | [2020 Machine Learning Security Evasion Competition](../organizations/microsoft/accounts/azure/technical-audits/2020-machine-learning-security-evasion-competition-264048012.md) |
| Apple | [App Store Server Library for Java](../organizations/apple/accounts/apple/technical-audits/app-store-server-library-java-647515601.md) |
| NVIDIA / ai-dynamo | [Dynamo](../organizations/nvidia/accounts/ai-dynamo/technical-audits/dynamo-942206898.md) |
| AWS catalogue / ajaxorg | [Ace editor](../organizations/amazon/accounts/ajaxorg/technical-audits/ace-1028340.md) |
| Baidu / ApolloAuto | [Apollo](../organizations/baidu/accounts/apolloauto/technical-audits/apollo-96246170.md) |
| SAP / cap-java | [Incident Management sample](../organizations/sap/accounts/cap-java/technical-audits/incidents-app-919974179.md) |
| Siemens / industrial-edge | [AI Software Development Kit](../organizations/siemens/accounts/industrial-edge/technical-audits/ai-sdk-971402227.md) |
| Tencent | [AI-Infra-Guard](../organizations/tencent/accounts/tencent/technical-audits/ai-infra-guard-908108028.md) |

The paired YAML records now carry feature summaries and upstream README URLs in their evidence fields. All eight retain `audit_status: evidence_only`; they have not been changed to human-reviewed or fully audited. The Google AI Studio Showcase dossier was not enriched because its current upstream README consists only of a title, so the purpose and features remain unknown rather than inferred.

## Recommendations for the next audit cycle

1. Upgrade current evidence-only dossiers with semantic interpretation configured; do not silently convert evidence-only into verified.
2. Perform manual review of high-value repositories across **all 151 companies**, rather than spending the next batch only on companies already holding thousands of dossiers.
3. For each dossier, summarize feature claims in plain language and cite README sections or implementation files that support them.
4. Separate language statistics from frameworks, direct dependencies, build tools, runtime, database, cloud infrastructure and platforms.
5. Keep missing purpose, feature evidence and stack categories explicitly unknown. Do not infer a database or framework from a company or repository name.
6. Correct README parsing artefacts (front matter, HTML comments, SPDX headers, generic slogans and malformed bullets) before treating purpose/features as factual.
7. Track the review unit precisely: README reviewed, manifest inspected, selected source inspected, build/tests executed, or human-reviewed. These are distinct levels.

## Scope limitation

This commit records a baseline and a representative sample audit. It does **not** claim that 100–200 repositories were individually source-audited in this operation. The connector's per-turn call limit prevented fetching and interpreting the full requested batch safely. The existing collector and technical-audit workflow remain the scalable mechanism for generating additional evidence records; subsequent semantic/manual work should be performed in bounded, reviewable batches.
