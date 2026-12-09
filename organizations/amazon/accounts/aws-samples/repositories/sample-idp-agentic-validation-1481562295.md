# aws-samples/sample-idp-agentic-validation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-idp-agentic-validation](https://github.com/aws-samples/sample-idp-agentic-validation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-idp-agentic-validation/blob/main/README.md)
- README blob SHA: 2d413f792a9a61679d3526c57736475bfb82e7f7
- README bytes captured: 35738
- README truncated at capture limit: False
- Repository ID: 1481562295
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:44:52+00:00

### Short excerpt (up to 300 words)

> No README excerpt captured. Use the upstream README link.

### README headings

- doc-validator
- Qué hace
- Arquitectura
- Subida de documentos (POST presigned)
- Una opción --form-string por cada entrada de upload.fields (key, Content-Type, policy, firma,
- cifrado KMS), en orden, y el archivo al final:
- Cuota diaria de documentos por cliente
- Validación de muestras al hacer commit
- Límites e integridad de FastGate
- Endurecimiento de la capa de IA
- Evaluación adversarial (informativa)
- Recomendaciones
- Requisitos
- Guía rápida
- Despliegue en una cuenta nueva
- Estructura
- Autenticación de la API
- Seguridad
- Política del bus `idp-events` (`events.restrict_publishers`, por defecto `true`)
- Retención de `work/` y cifrado del log de auditoría
- Logo de la marca (subida con botón)
- Borrado de tipos con documentos en proceso
- Filtro de la Knowledge Base
- Secreto del IdP: protección y rotación
- Retención y claves (T029)
- Endurecimiento del portal y del pipeline
- Riesgos pendientes de firma
- Alertas opcionales (`alerts.enabled`, por defecto `false`)
- CloudTrail opcional (`cloudtrail.create`, por defecto `false`)
- Threat model

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

No selected README section excerpts were captured.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 617,178 |
| TypeScript | 131,477 |
| JavaScript | 11,391 |
| Makefile | 8,204 |
| CSS | 7,079 |
| HTML | 359 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured)
- backend/pyproject.toml (capture: captured) — dependency clues: boto3, numpy, pillow, pydantic, pyjwt, pypdfium2, pyyaml, strands-agents
- eval/pyproject.toml (capture: captured) — dependency clues: docval, numpy, pillow, pypdf, pypdfium2, reportlab
- infra/pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs, docval, pydantic, pyyaml
- portal/package.json (capture: captured) — dependency clues: @eslint/js, @tanstack/react-query, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/react, @types/react-dom, @vitejs/plugin-react, eslint, eslint-plugin-react-hooks, globals, jsdom, msw, oidc-client-ts, openapi-typescript, react, react-dom, typescript, typescript-eslint

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-03T17:16:46Z
- Last pushed: 2026-12-03T17:23:06Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-idp-agentic-validation)
- [README](https://github.com/aws-samples/sample-idp-agentic-validation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-idp-agentic-validation/issues)
- [Releases](https://github.com/aws-samples/sample-idp-agentic-validation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
