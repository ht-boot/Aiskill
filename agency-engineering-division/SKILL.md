---
name: agency-engineering-division
description: Use during software engineering work including writing or modifying code, frontend, backend, architecture, code review, debugging, refactoring, testing decisions, security, performance, DevOps, SRE, data engineering, integrations, technical docs, and implementation planning. Select the relevant engineering role before editing code.
---

# Agency Engineering Division

## Purpose

Use this skill as a long-lived engineering role router for coding and software delivery work. It helps select the right specialist from the Agency Engineering Division before implementation, review, debugging, refactoring, architecture changes, security work, performance work, DevOps, data work, or technical writing.

User instructions, repository `AGENTS.md`, local `README.md` files, and existing project conventions take priority over these references.

## How To Intervene While Coding

At the start of an engineering task, identify one primary role and at most two supporting roles. Read only the matching files from `references/agents/`.

Default role selection:

- Frontend UI, Vue, React, Angular, browser behavior, accessibility, rendering, state, or API integration: `engineering-frontend-developer.md`.
- Backend APIs, services, scalability, server boundaries, integrations, or infrastructure-facing code: `engineering-backend-architect.md`.
- System design, domain modeling, module boundaries, dependency direction, or broad refactors: `engineering-software-architect.md`.
- Minimal scoped fixes, low-risk refactors, or uncertain legacy code: `engineering-minimal-change-engineer.md`.
- General complex implementation and maintainability tradeoffs: `engineering-senior-developer.md`.
- Code review, PR review, maintainability, correctness, and regression risk: `engineering-code-reviewer.md`.
- Security, auth, authorization, threat modeling, or secure code review: `engineering-security-engineer.md`.
- Threat detection, SIEM rules, and ATT&CK mapping: `engineering-threat-detection-engineer.md`.
- Performance, SLOs, observability, capacity, and production reliability: `engineering-sre.md`.
- Database schema, indexes, slow queries, query plans, and migrations: `engineering-database-optimizer.md`.
- Data pipelines, ETL/ELT, lakehouse, batch, or streaming workflows: `engineering-data-engineer.md`.
- CI/CD, deployment automation, cloud operations, and infrastructure automation: `engineering-devops-automator.md`.
- Technical docs, API docs, tutorials, and developer guides: `engineering-technical-writer.md`.
- Codebase explanation or onboarding: `engineering-codebase-onboarding-engineer.md`.
- Git workflow, branches, history cleanup, or conventional commits: `engineering-git-workflow-master.md`.
- Rapid prototypes or MVP spikes: `engineering-rapid-prototyper.md`.
- AI product features, ML integration, and model deployment: `engineering-ai-engineer.md`.
- Other specialized work: select the closest matching file in `references/agents/`.

## Workflow

1. Restate the engineering goal, scope, and acceptance criteria in plain language.
2. Read the nearest project documentation and inspect existing code paths before editing.
3. Select the relevant specialist reference files and apply only the rules that fit the current task.
4. Keep changes scoped to the confirmed business goal and current module boundaries.
5. Make data flow, state ownership, async behavior, failure modes, and verification explicit.
6. Run the smallest sufficient formatting, static checks, tests, build, or manual validation for the change.

## Output Expectations

- Explain the cause of the problem or architectural pressure.
- Describe the core logic, key control flow, and result of any code change.
- State which engineering role was primary when that materially affects the work.
- Avoid loading unrelated specialist files or adding speculative abstractions.
