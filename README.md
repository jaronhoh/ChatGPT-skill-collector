# Skill Collector — Skill Catalog

## Overview

Human-maintained catalog; not an automatically loaded Skill. Root AGENTS.md governs execution and SKILL.md routes tasks.

- Router version: [v5.0](SKILL.md)
- Total skills: 15 across 5 categories
- Skill snapshot: 2026-12-22
- Catalog updated: 2026-12-22

Null means unknown or not applicable, not permission to redistribute.

## Skill Catalog

### 01. Product Management (2)

| Skill | Purpose | Local version | Type | Source | Upstream version | Reviewed commit | Upstream license |
|---|---|---|---|---|---|---|---|
| [pm-make](PRD/skill_PM_Make_2026-11-05.md) | Product discovery and requirements analysis | 2.0 | adapted | [IMinnn](https://github.com/IMinnn/PRD-Make-SKILL/blob/main/pm-make/SKILL.md) | null | 1dc0aa48 | null |
| [prd-make](PRD/skill_PRD_Make_2026-11-05.md) | Product requirements documentation | 2.1 | adapted | [IMinnn](https://github.com/IMinnn/PRD-Make-SKILL/blob/main/prd-make/SKILL.md) | null | 1dc0aa48 | null |

### 02. Web Design (2)

| Skill | Purpose | Local version | Type | Source | Upstream version | Reviewed commit | Upstream license |
|---|---|---|---|---|---|---|---|
| [taste-design-adapter](Design/skill_Taste_Design_2026-12-02.md) | Professional website UI/UX design | 1.0 | adapted | [Leonxlnx](https://github.com/Leonxlnx/taste-skill) | 2.5.1 | 952435f6 | MIT |
| [hallmark-design-adapter](Design/skill_Hallmark_Design_2026-12-04.md) | Theme-driven design, redesign and audit | 1.0 | adapted | [Hallmark contributors / Together AI](https://github.com/nutlope/hallmark) | 2.0.0 | 04977e15 | MIT |

### 03. Presentation Design (2)

| Skill | Purpose | Local version | Type | Source | Upstream version | Reviewed commit | Upstream license |
|---|---|---|---|---|---|---|---|
| [dashi-ppt-adapter](Presentation/skill_Dashi_PPT_2026-12-06.md) | Structured business presentations | 1.0 | adapted | [chuspeeism](https://github.com/chuspeeism/dashi-ppt-skill) | 0.4.14 | d2b75389 | AGPL-3.0; proprietary export engine |
| [slidemuse-adapter](Presentation/skill_SlideMuse_2026-12-10.md) | Visual presentations and editable reconstruction | 1.0 | adapted | [风清云影 (helloo1568)](https://github.com/helloo1568/slidemuse) | 2.33.0 | 93e3f0ec | MIT |

### 04. Development & Architecture (5)

| Skill | Purpose | Local version | Type | Source | Upstream version | Reviewed commit | Upstream license |
|---|---|---|---|---|---|---|---|
| [modern-web-guidance-adapter](Development/skill_Modern_Web_Guidance_2026-11-25.md) | Web frontend engineering guidance | 1.1 | adapted | [GoogleChrome](https://github.com/GoogleChrome/modern-web-guidance) | 1.0.2 | 2b4aa13a | Apache-2.0 |
| [enterprise-system-design](System%20Design/skill_Enterprise_System_Design_2026-11-05.md) | Enterprise system architecture | 2.1 | derived | [NocoBase (methodology reference)](https://github.com/nocobase/nocobase) | null | — | null |
| [ponytail-chatgpt](Process%20Rules/skill_Ponytail_ChatGPT_2026-11-05.md) | Code simplification and review | 2.1 | adapted | [Dietrich Gebert](https://github.com/DietrichGebert/ponytail) | null | — | MIT |
| [code-cleanup-helper-adapter](Development/skill_Code_Cleanup_Helper_2026-12-22.md) | Read-only repository, Skill, release and drift audit | 1.0 | adapted | [Hao0321 contributors](https://github.com/Hao0321/claude-skill-code-cleanup) | 0.25.0 | 3e049468 | MIT |
| [benchmark-driven-rd-adapter](Development/skill_Benchmark_Driven_RD_2026-12-22.md) | Falsifiable benchmark-driven experiments and promotion control | 1.0 | adapted | [Hao0321 contributors](https://github.com/Hao0321/claude-skill-code-cleanup) | 0.25.0 | 3e049468 | MIT |

### 05. Workflow & Project Management (4)

| Skill | Purpose | Local version | Type | Source | Upstream version | Reviewed commit | Upstream license |
|---|---|---|---|---|---|---|---|
| [codex-with-chatgpt-chatgpt-side](Process%20Rules/skill_Codex_With_ChatGPT_2026-11-05.md) | Codex and ChatGPT collaboration | 2.0 | adapted | [XiaoDuoYa](https://github.com/XiaoDuoYa/codex-with-chatgpt) | null | — | MIT |
| [continue-conversation](Process%20Rules/skill_Continue_Conversation_2026-11-05.md) | Conversation export and recovery | 2.0 | original | [ChatGPT / user prompt](https://github.com/jaronhoh/ChatGPT-skill-collector/blob/main/Process%20Rules/skill_Continue_Conversation_2026-11-05.md) | null | — | null |
| [development-deployment-recovery](Process%20Rules/skill_Development_Deployment_Recovery_2026-11-08.md) | Development failure recovery | 4.2 | original | [ChatGPT-skill-collector](https://github.com/jaronhoh/ChatGPT-skill-collector/blob/main/Process%20Rules/skill_Development_Deployment_Recovery_2026-11-08.md) | null | — | null |
| [project-handoff](Process%20Rules/skill_Project_Handoff_2026-11-05.md) | Project status and handoff | 3.0 | unknown | [unknown](https://github.com/jaronhoh/ChatGPT-skill-collector/blob/main/Process%20Rules/skill_Project_Handoff_2026-11-05.md) | null | — | null |

## Deployment references
- [Historical deployment reports](References/Sites%20Deployment%20Retrospectives/README.md): reference-only routing in SKILL.md v5.0 for actual Sites deployment failures or explicit historical review; not a deployment Skill.

## Routing Acceptance Cases

- [Routing acceptance cases](References/Routing-Acceptance-Cases.md): manual fixtures, not runtime proof.

## Maintenance
- Update this index when changing versions or provenance. Skill front matter is authoritative.
- PM/PRD: upstream repository declares no license in GitHub metadata; verify permission before redistributing or importing further material. NocoBase reports NOASSERTION; check applicable component licenses. C2C archive identity remains unverified. Recovery and Handoff origins remain unconfirmed.
- Review upstream changes and license before importing; preserve local constraints. Refresh Project copies of changed root files manually.
