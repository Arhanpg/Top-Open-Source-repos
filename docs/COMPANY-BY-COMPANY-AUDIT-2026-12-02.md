# Company-by-company technical audit baseline

Updated: 2026-12-02

## Scope and verified baseline

The repository's recursive Git tree was inspected on 2026-12-02. It contains **2,744 repository Markdown dossiers** beneath `organizations/<company>/accounts/<account>/technical-audits/` (excluding per-account index files), covering **21 company directories**. The remaining **130 of the 151 company directories** currently have no generated technical-audit Markdown dossiers.

This baseline count is based on committed Markdown files, not an assertion that all are semantically verified or manually reviewed. The existing audit progress file reports 2,724 YAML audit records, of which 2,680 are `evidence_only`, 41 are `insufficient_evidence`, and 3 are `manual_reviewed`. The pipeline documentation explicitly says bounded source samples are not exhaustive and model-generated records are not human sign-off.

## Company coverage

| Company directory | Dossier count | Coverage note |
|---|---:|---|
| [Alibaba](../organizations/alibaba/README.md) | 2 | One README + Maven-manifest manual dossier; company-account mapping still unverified |
| [Anthropic](../organizations/anthropic/README.md) | 2 | One README-based manual dossier; company-account mapping still unverified |
| [IBM](../organizations/ibm/README.md) | 2 | Two README-backed manual dossiers; pyproject manifest inspected for ContextForge; company-account mapping still unverified |
| [Intel](../organizations/intel/README.md) | 1 | One README + CMake manual dossier; company-account mapping still unverified |
| [Netflix](../organizations/netflix/README.md) | 2 | One README + Go module manual dossier; company-account mapping still unverified |
| [Oracle](../organizations/oracle/README.md) | 2 | Two README-backed manual dossiers; one package.json manifest inspected; company-account mapping still unverified |
| [Palantir](../organizations/palantir/README.md) | 1 | One README + package.json manual dossier; company-account mapping still unverified |
| [Qualcomm](../organizations/qualcomm/README.md) | 1 | One README + pyproject manual dossier; company-account mapping still unverified |
| [Salesforce](../organizations/salesforce/README.md) | 2 | One README-based manual dossier; company-account mapping still unverified |
| [Shopify](../organizations/shopify/README.md) | 2 | One README + gemspec manual dossier; company-account mapping still unverified |
| [Spotify](../organizations/spotify/README.md) | 1 | One README.rst-based manual dossier; company-account mapping still unverified |
| [Uber](../organizations/uber/README.md) | 2 | One README + CMake manual dossier; company-account mapping still unverified |
| [Alphabet (Google)](../organizations/alphabet-google/README.md) | 181 | Generated dossiers exist; inspect per-account statuses |
| [Amazon](../organizations/amazon/README.md) | 1,180 | Generated dossiers exist; inspect per-account statuses |
| [Apple](../organizations/apple/README.md) | 130 | Generated dossiers exist; inspect per-account statuses |
| [Baidu](../organizations/baidu/README.md) | 188 | Generated dossiers exist; inspect per-account statuses |
| [Microsoft](../organizations/microsoft/README.md) | 251 | Generated dossiers exist; inspect per-account statuses |
| [NVIDIA](../organizations/nvidia/README.md) | 245 | Generated dossiers exist; inspect per-account statuses |
| [SAP](../organizations/sap/README.md) | 351 | Generated dossiers exist; inspect per-account statuses |
| [Siemens](../organizations/siemens/README.md) | 144 | Generated dossiers exist; inspect per-account statuses |
| [Tencent](../organizations/tencent/README.md) | 54 | Generated dossiers exist; inspect per-account statuses |

The other 130 company directories have no generated technical-audit Markdown dossiers in the current tree. Their company landing pages and inventories should be inspected before treating this as proof that the companies have no public repositories.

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

## New manual repository audits — 2026-12-02

Twenty additional repositories were inspected from their upstream README documentation and, where available, a key build/dependency manifest. Each has a paired Markdown/YAML dossier, an account-level audit index and a company repository-index entry.

| Company / GitHub repository | Manual dossier |
|---|---|
| IBM / [mcp-context-forge](https://github.com/IBM/mcp-context-forge) | [ContextForge](../organizations/ibm/accounts/ibm/technical-audits/mcp-context-forge-979886407.md) |
| Intel / [hyperscan](https://github.com/intel/hyperscan) | [Hyperscan](../organizations/intel/accounts/intel/technical-audits/hyperscan-42895929.md) |
| Netflix / [chaosmonkey](https://github.com/Netflix/chaosmonkey) | [Chaos Monkey](../organizations/netflix/accounts/netflix/technical-audits/chaosmonkey-71297170.md) |
| Spotify / [luigi](https://github.com/spotify/luigi) | [Luigi](../organizations/spotify/accounts/spotify/technical-audits/luigi-5888353.md) |
| Uber / [h3](https://github.com/uber/h3) | [H3](../organizations/uber/accounts/uber/technical-audits/h3-114948816.md) |
| Shopify / [liquid](https://github.com/Shopify/liquid) | [Liquid](../organizations/shopify/accounts/shopify/technical-audits/liquid-15435.md) |
| Anthropic / [skills](https://github.com/anthropics/skills) | [Skills](../organizations/anthropic/accounts/anthropics/technical-audits/skills-1061953414.md) |
| Oracle / [node-oracledb](https://github.com/oracle/node-oracledb) | [node-oracledb](../organizations/oracle/accounts/oracle/technical-audits/node-oracledb-28612154.md) |
| Salesforce / [CodeGen](https://github.com/salesforce/CodeGen) | [CodeGen](../organizations/salesforce/accounts/salesforce/technical-audits/codegen-475174123.md) |
| Alibaba / [nacos](https://github.com/alibaba/nacos) | [Nacos](../organizations/alibaba/accounts/alibaba/technical-audits/nacos-137451403.md) |
| Netflix / [eureka](https://github.com/Netflix/eureka) | [Eureka](../organizations/netflix/accounts/netflix/technical-audits/eureka-5198041.md) |
| Shopify / [toxiproxy](https://github.com/Shopify/toxiproxy) | [Toxiproxy](../organizations/shopify/accounts/shopify/technical-audits/toxiproxy-23664475.md) |
| Uber / [causalml](https://github.com/uber/causalml) | [CausalML](../organizations/uber/accounts/uber/technical-audits/causalml-195914972.md) |
| Anthropic / [claude-cookbooks](https://github.com/anthropics/claude-cookbooks) | [Claude Cookbooks](../organizations/anthropic/accounts/anthropics/technical-audits/claude-cookbooks-678973052.md) |
| Oracle / [graal](https://github.com/oracle/graal) | [GraalVM](../organizations/oracle/accounts/oracle/technical-audits/graal-49662222.md) |
| Salesforce / [BLIP](https://github.com/salesforce/BLIP) | [BLIP](../organizations/salesforce/accounts/salesforce/technical-audits/blip-451691984.md) |
| Alibaba / [arthas](https://github.com/alibaba/arthas) | [Arthas](../organizations/alibaba/accounts/alibaba/technical-audits/arthas-146633589.md) |
| Palantir / [blueprint](https://github.com/palantir/blueprint) | [Blueprint](../organizations/palantir/accounts/palantir/technical-audits/blueprint-71939872.md) |
| Qualcomm / [aimet](https://github.com/qualcomm/aimet) | [AIMET](../organizations/qualcomm/accounts/qualcomm/technical-audits/aimet-257688216.md) |
| IBM / [Project_CodeNet](https://github.com/IBM/Project_CodeNet) | [Project CodeNet](../organizations/ibm/accounts/ibm/technical-audits/project-codenet-363800912.md) |

All twenty have `audit_status: manual_reviewed` with scope limitations embedded in the dossier. Nine were README-only; eleven also had one key build/dependency manifest inspected. The associated company-account mappings remain marked unverified in the catalogue configuration, so the documentation does not claim that this review independently verified corporate ownership of each GitHub account.
## Recommendations for the next audit cycle

1. Upgrade current evidence-only dossiers with semantic interpretation configured; do not silently convert evidence-only into verified.
2. Perform manual review of high-value repositories across **all 151 companies**, rather than spending the next batch only on companies already holding thousands of dossiers.
3. For each dossier, summarize feature claims in plain language and cite README sections or implementation files that support them.
4. Separate language statistics from frameworks, direct dependencies, build tools, runtime, database, cloud infrastructure and platforms.
5. Keep missing purpose, feature evidence and stack categories explicitly unknown. Do not infer a database or framework from a company or repository name.
6. Correct README parsing artefacts (front matter, HTML comments, SPDX headers, generic slogans and malformed bullets) before treating purpose/features as factual.
7. Track the review unit precisely: README reviewed, manifest inspected, selected source inspected, build/tests executed, or human-reviewed. These are distinct levels.

## Scope limitation

This report now covers 2,734 committed dossier pairs across 19 company directories. Twenty additional repositories were manually reviewed in two batches. It does **not** claim that 500 repositories have been manually audited: that target remains outstanding. Manual review here means documented README/manifest inspection, not an exhaustive source-code, build, runtime, performance or security audit.
