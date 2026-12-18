# Repository technical-audit progress

Updated: 2026-12-18T15:51:00+05:30

## Latest run

- Processed: 200
- Errors: 0
- Semantic model configured: no

## Catalogue coverage

- Inventory records: 33806
- YAML audit records: 6011
- Markdown dossiers expected: 6011
- evidence_only: 5852
- insufficient_evidence: 59
- manual_reviewed: 100

## Status definitions

- llm_interpreted: model interpretation grounded in inspected evidence; not human sign-off, tests, security scan or exhaustive source review.
- evidence_only: deterministic evidence captured; semantic interpretation pending.
- llm_error: model call failed; evidence-only output retained.
- insufficient_evidence: no usable README or meaningful description located.
- manual_reviewed: curated human-checked record.

Counts describe generated files, not a claim that every repository is fully audited.


## Manual review batch — 2026-12-18 (AI infrastructure and Cosmos)

Four existing project dossiers were manually reviewed against current upstream source, licences, deployment manifests and selected implementation files: ai-dynamo/grove, ai-dynamo/snapshot, nvidia-cosmos/cosmos-rl and nvidia-cosmos/cosmos-reason2. Grove's chart binds a cluster-scoped controller role to an operator service account; automount is disabled by default, while its supplementary managed-resource authorizer is disabled by default and automatic webhook certificates are self-signed unless external provisioning is configured. Snapshot's node agent and PageBroker run privileged with host PID/IPC/network access and host-level mounts by design; the deployment therefore belongs inside the cluster's trusted computing base. Positive safeguards include store-specific Secret/ConfigMap RBAC, pod-bound service-account token verification and signed release artefacts from v0.2.0 onward. Cosmos-RL's dispatcher FastAPI app has no authentication middleware or route dependency visible in the inspected app and binds to 0.0.0.0; its control-plane routes should remain on a trusted private network. Cosmos-RL's README announces migration to Cosmos Framework and limited maintenance. Cosmos-Reason2 likewise directs new development to Cosmos 3; the source repo's Apache-2.0 licence is distinct from the NVIDIA Open Model License governing model weights. The Reason2 online example uses an OpenAI-compatible client over HTTP with an EMPTY API key and should be treated as a local/trusted-server example, not authenticated remote-serving configuration.

The four dossier pairs were upgraded from evidence_only to manual_reviewed; no new dossiers were added. The global inventory remains 6,011 records: 5,852 evidence_only, 59 insufficient_evidence and 100 manual_reviewed. These are selected static source/configuration reviews, not exhaustive audits. No builds, Kubernetes deployment, GPU inference, model download, training, integration suite, benchmark, fuzzing or penetration testing was performed.
