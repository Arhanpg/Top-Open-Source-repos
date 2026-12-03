---
repository: cathrynlavery/diagram-design
url: https://github.com/cathrynlavery/diagram-design
category: ai-coding-software-engineering
subcategory: diagramming-tools
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, skill manifest/SKILL.md, LICENSE and privacy/security documentation inventory inspected
---

# cathrynlavery/diagram-design

**GitHub:** [https://github.com/cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)  
**Category:** AI coding and software engineering / agent-assisted diagramming  
**Default branch:** `main`  
**Audit status:** Manual static review of the Agent Skill contract, supported visual types, import/export workflows and MIT license. No agent host or diagram-rendering script was executed.

## Technology stack

- **Project type:** Agent Skills-standard plugin/skill for generating branded diagrams; not a standalone graphical editor or hosted diagram model.
- **Output format:** Self-contained HTML with inline SVG; README documents PNG and SVG export.
- **Import formats:** Draw.io, Mermaid, Excalidraw and PlantUML.
- **Skill distribution:** `npx skills`, Claude Code plugin marketplace and other Agent Skills-compatible hosts including Cursor, Codex, Qoder, GitHub Copilot, Gemini CLI, Cline, Windsurf and Amp.
- **Skill manifest:** `skills/diagram-design/SKILL.md` declares MIT license and version 2.6.
- **License:** MIT.

## Core features

- Generates 54 documented diagram/chart types, including architecture, sequence, state machine, ER/data model, swimlane, Gantt, Sankey, Wardley map, deployment, dependency, schedule and procedure diagrams.
- Creates one self-contained HTML file with inline SVG and an editorial design system.
- Supports a first-use style-guide gate, project-specific branding, saved style profiles and website/design-system palette extraction.
- Imports existing Draw.io, Mermaid, Excalidraw and PlantUML diagrams for redesign workflows.
- Exports diagrams as PNG or SVG and provides examples/templates.
- Provides agent commands and prompt guidance for creating, revising and maintaining diagrams.

## Why and how it is useful

Diagram Design is useful when a coding agent needs to turn an architecture or process description into a polished, editable diagram without relying solely on generic Mermaid output. It also helps maintain consistent branding across diagrams by reading or storing a project's design tokens. The output is HTML/SVG that the user can inspect and open, not a proprietary diagram file format.

## Evidence and verification status

- [Upstream README](https://github.com/cathrynlavery/diagram-design/blob/main/README.md)
- [Diagram Design skill](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/SKILL.md)
- [LICENSE](https://github.com/cathrynlavery/diagram-design/blob/main/LICENSE)
- Verified: documented 54 types, output/import/export formats, skill version/license metadata and MIT license.
- **Host dependency:** The repository supplies instructions and assets; a compatible agent host must load the skill and perform the generation. No independent AI model or rendering service is bundled as the primary product.
- **Network/privacy caveat:** The README points to `PRIVACY.md` for network data sent by the skill. Review that document before using the website/palette onboarding or any external import workflow on sensitive design material.
- Not verified: rendering quality, accuracy of generated relationships, export fidelity, compatibility with each listed host or data-handling behavior in a live session.
