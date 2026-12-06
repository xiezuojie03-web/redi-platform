# REDI Repository Instructions

## 1. Project identity

REDI (Real Estate Development Intelligence) is an intelligent design-management platform for real-estate development enterprises. Its strategic direction is multi-agent-native: agents collaborate to understand business context, execute professional work, coordinate management workflows, verify results, and support accountable human decisions.

This repository is independent from all other projects. Do not import, share, or assume another project's code, database, business architecture, task system, or authority structure.

## 2. Authority and source of truth

1. This file defines repository-wide working rules.
2. 00_GOVERNANCE/PROJECT_CHARTER.md defines project purpose, scope, and strategic boundaries.
3. 00_GOVERNANCE/PRODUCT_PRINCIPLES.md defines enduring product principles.
4. 00_GOVERNANCE/DOCUMENT_AUTHORITY.md defines document authority, conflict resolution, and change control.
5. 00_GOVERNANCE/DECISION_REGISTER.md is the authoritative register of approved decisions and their status.
6. 10_EXECUTION/PLAN.md is the only overall execution plan and the authoritative source for phases, tasks, dependencies, gates, and current execution status.
7. Approved architecture documents created under the plan govern their respective architecture domains. They must not silently override higher-level approved decisions.

When documents conflict, do not choose whichever is newest or most convenient. Follow DOCUMENT_AUTHORITY.md, record the conflict, and seek an explicit decision where required.

## 3. Current phase and execution boundary

The initial authorized work is:
- establish the P0 governance baseline;
- record already-confirmed architecture decisions;
- use the unique PLAN.md to manage P1 overall architecture design.

P1 is not authorized to become implementation work. Until a later explicit authorization and an approved engineering-readiness gate:
- do not build production application code;
- do not create or modify production database schemas;
- do not configure production authentication, authorization, or tenant isolation;
- do not deploy services or change infrastructure;
- do not implement live Agent Runtime, production tools, or external integrations;
- do not treat prototypes or illustrative examples as approved production contracts.

Architecture research, diagrams, interface contracts, evaluation plans, and documented technical options are permitted within the active plan.

## 4. Multi-agent-native requirements

Treat multi-agent collaboration as a foundational architecture concern, not a future add-on. Architecture work must consider agent identity and capability, orchestration, discovery and dispatch, communication and handoff, shared context and memory, parallelism and dependencies, result verification, conflict handling, human approval, observability, failure recovery, cost, and replaceability.

Do not equate a logical agent role with a separately deployed model or service. Prefer the smallest reliable collaboration topology that satisfies the business task. A deterministic tool or workflow step need not be promoted into an agent.

Agents may assist with analysis and execution, but execution capability does not itself confer business approval authority or professional accountability.

## 5. Business and domain boundaries

- The platform provides common foundations and reusable capabilities.
- Business domains are organized by real-estate development typology (业态).
- Each typology owns its business model, internal professional system, typology-specific management rules, workflows, and domain knowledge.
- Professional systems are subordinate to their typology; professional capability components may be reused across typologies without forcing identical professional rules or workflows.
- Management mechanisms are platform-wide horizontal capabilities; each typology defines the rules and configuration through which it uses them.
- The first MVP scope is residential development (住宅业态) × landscape discipline (景观专业). This scope must not hard-code the platform as residential-landscape-only.

## 6. Working method

- Read the applicable authority documents and the relevant plan task before making changes.
- Work only on the active task and its explicit dependencies. Do not broaden scope without approval.
- Prefer a small number of complete, authoritative documents over duplicated notes, parallel plans, or empty placeholder files.
- Do not create a second overall plan, shadow status document, or competing decision register.
- Distinguish confirmed facts, approved decisions, proposals, assumptions, open questions, and unverified claims.
- Cite evidence and record sources for material architectural claims.
- Do not claim tests, browser checks, deployments, or runtime behavior that were not actually performed.
- Update the unique PLAN.md and DECISION_REGISTER.md when authorized work changes task status or an approved decision.
- Keep secrets, credentials, private customer information, and unauthorized project materials out of this public repository.

## 7. Change discipline

Before changing an approved baseline:
1. identify the exact document and decision affected;
2. explain the reason and downstream impact;
3. identify affected architecture domains and plan tasks;
4. obtain the required approval under DOCUMENT_AUTHORITY.md;
5. update the authoritative document and decision record coherently.

Never silently reinterpret an approved decision. Never mark a gate passed without checking its stated evidence.

## 8. Completion reporting

Every completed task report must state:
- result and status;
- exact repository paths changed;
- commit SHA or other verifiable repository reference;
- checks actually performed and their outcomes;
- unresolved issues or holds;
- next authorized task.

A task is not complete merely because files were written.