# REDI Overall Execution Plan

- Plan ID: REDI-PLAN-001
- Version: 1.0
- Status: ACTIVE
- Authority: The only overall execution plan for REDI
- Current phase: P1 overall architecture design — READY TO START
- Next phase: P1 overall architecture design
- Production engineering: NOT AUTHORIZED

## 1. Plan purpose

This is the single authoritative plan for REDI phases, tasks, dependencies, gates, and execution status. No parallel overall plan may be created.

The approved sequence is:

**Overall architecture direction V1.1 → P0 governance baseline → P1 overall architecture design → subsequent business deepening and engineering preparation → separately authorized implementation.**

The V1.1 direction is incorporated into PROJECT_CHARTER.md, PRODUCT_PRINCIPLES.md, and DECISION_REGISTER.md. This plan governs its execution, not its unilateral reinterpretation.

## 2. Current project baseline

### Confirmed project constraints
- REDI is an independent real-estate development intelligence platform.
- Multi-agent collaboration is a foundational architecture requirement.
- Typology leads business organization; professions are defined within typologies.
- Reusable capability components do not force identical professional systems.
- The platform provides unified management mechanisms; typologies define their management rules.
- Initial MVP: residential development × landscape discipline.
- Overall architecture comprises five logical layers and eight architecture domains.
- Architecture design precedes production engineering implementation.

Authoritative sources:
- AGENTS.md
- 00_GOVERNANCE/PROJECT_CHARTER.md
- 00_GOVERNANCE/PRODUCT_PRINCIPLES.md
- 00_GOVERNANCE/DOCUMENT_AUTHORITY.md
- 00_GOVERNANCE/DECISION_REGISTER.md

## 3. Phase map

| Phase | Name | Purpose | Status |
|---|---|---|---|
| P0 | Project governance baseline | Establish governance, authority, decisions, and this plan | VERIFIED — exit criteria passed |
| P1 | Overall architecture design | Produce overall architecture and A01–A08 domain contracts | NOT_STARTED — READY TO START |
| P2 | Residential-landscape business and professional deepening | Define the MVP business and professional baseline | NOT_STARTED |
| P3 | MVP product and technical design | Define experience, data, agent, workflow, and technical contracts | NOT_STARTED |
| P4 | Engineering readiness | Complete implementation package, task breakdown, and acceptance criteria | NOT_STARTED |
| P5 | MVP implementation | Build the authorized MVP | NOT_AUTHORIZED |
| P6 | Validation and expansion decision | Validate outcomes and decide next typology/professional expansion | NOT_STARTED |

P5 cannot begin solely because P0–P4 documents exist. It requires explicit owner authorization and a passed engineering-readiness gate.

## 4. P0 — Project governance baseline

### Objective
Establish a consistent, minimal, authoritative governance baseline before architecture research begins.

### Deliverables
- AGENTS.md
- 00_GOVERNANCE/PROJECT_CHARTER.md
- 00_GOVERNANCE/PRODUCT_PRINCIPLES.md
- 00_GOVERNANCE/DOCUMENT_AUTHORITY.md
- 00_GOVERNANCE/DECISION_REGISTER.md
- 10_EXECUTION/PLAN.md

### Tasks
| Task | Description | Status |
|---|---|---|
| P0-01 | Verify target repository, default branch, and initial state | VERIFIED |
| P0-02 | Establish repository working rules and authority hierarchy | VERIFIED |
| P0-03 | Establish project charter and product principles | VERIFIED |
| P0-04 | Record approved decisions and distinguish open P1 questions | VERIFIED |
| P0-05 | Establish this unique overall execution plan | VERIFIED |
| P0-06 | Read back all P0 files and check consistency, completeness, and unauthorized scope | VERIFIED |
| P0-07 | Record P0 completion evidence and transition P1 to ready status | VERIFIED |

### P0 exit criteria
- All six deliverables exist on the intended default branch.
- The approved decisions are recorded with stable IDs and are consistent across governance documents.
- Confirmed decisions are distinguishable from unresolved P1 research questions.
- The plan is the only overall execution plan.
- The plan explicitly prohibits production implementation during P1 unless separately authorized.
- Cross-document consistency and repository state have been checked against actual committed files.
- P0 completion is reported with commit references and evidence.

P1 exit criteria have been met for phase entry. P1 remains NOT_STARTED until its first authorized task is explicitly started.

## 5. P1 — Overall architecture design

### Objective
Translate the approved overall architecture direction into a coherent, extensible architecture baseline and cross-domain contracts. P1 is architecture research and specification, not production implementation.

### Required architecture outputs
1. Overall architecture overview and logical architecture model.
2. A01 Product and Experience Architecture.
3. A02 Typology Business Architecture.
4. A03 Professional Capability Architecture.
5. A04 Management and Workflow Architecture.
6. A05 Multi-Agent Collaboration Architecture.
7. A06 Knowledge and Experience Architecture.
8. A07 Data and Technology Architecture.
9. A08 Governance and Quality Architecture.
10. Cross-domain relationship, interface, dependency, and traceability matrix.
11. Architecture decision records for material technical and structural choices.
12. P1 verification report and P1 exit recommendation.

The architecture documentation directory and exact filenames are to be established as a bounded P1 planning task after P0, avoiding premature empty placeholders.

### Mandatory P1 research topics

#### P1-A — Overall architecture and boundaries
- Refine the five logical layers and eight architecture domains.
- Define responsibilities, boundaries, dependencies, and cross-domain contracts.
- Distinguish business concepts, architecture concepts, implementation choices, and illustrative examples.

#### P1-B — Typology and professional architecture
- Define typology as the first-level business domain.
- Define how each typology owns its business model and internal professional system.
- Define extension contracts for typology-specific objects, stages, professional catalogs, rules, workflows, and knowledge.
- Define reusable capability boundaries without forcing professional uniformity.

#### P1-C — Management and workflow architecture
- Define common platform management mechanisms.
- Define how typologies configure stages, gates, approvals, professional interfaces, and workflows.
- Cover mixed human-agent tasks, delegation, escalation, and accountability.

#### P1-D — Multi-agent collaboration architecture (core)
- Agent categories, logical roles, identity, capabilities, lifecycle, and boundaries.
- Orchestration patterns and dispatch strategy; compare centralized, decentralized, and hybrid approaches.
- Agent discovery, capability registry, selection, and routing.
- Task, message, handoff, result, and evidence contracts.
- Parallel execution, dependencies, long-running tasks, checkpoints, cancellation, retries, and recovery.
- Context propagation and isolation.
- Shared working memory, agent-local state, and governed long-term knowledge.
- Independent verification, disagreement handling, conflict resolution, and human adjudication.
- Model/tool selection, permission boundaries, replaceability, and versioning.
- Observability, traceability, evaluation, cost, latency, and reliability.

#### P1-E — Knowledge and context architecture
- Separate enterprise, project, typology, profession, task, and long-term knowledge contexts.
- Define source provenance, version, applicability, approval, and trust status.
- Prevent unverified agent outputs from silently entering governed knowledge.

#### P1-F — Data and technology architecture
- Define business objects and context contracts before physical schema decisions.
- Evaluate Agent Runtime, persistence, eventing, tool integration, model routing, and deployment options.
- Document trade-offs and avoid premature technology lock-in.

#### P1-G — Governance and quality architecture
- Define agent and tool authorization, human authority, audit, safety, quality evaluation, and failure handling.
- Define evidence requirements and verification methods.
- Establish measurable multi-agent collaboration and business-quality criteria.

#### P1-H — Cross-domain integration and verification
- Check that every cross-domain dependency has an owner and explicit contract.
- Check that no architecture domain duplicates another domain's authority.
- Trace each approved decision to architecture outputs and validation criteria.
- Identify unresolved decisions and their downstream consequences.

### P1 execution controls
- P1 may create architecture documents, diagrams, comparison analyses, decision records, and technical contracts.
- P1 may evaluate technology options but must not implement production code or alter production infrastructure.
- Do not assume every logical agent requires an independent deployed service or model.
- Do not select a technology solely because it is popular; assess fit, replaceability, reliability, cost, and operational complexity.
- Do not deepen all future typologies to the same level as the MVP. Define extension contracts and deepen residential-landscape later in P2.
- Material architecture decisions must be recorded in DECISION_REGISTER.md or linked decision records with their status made explicit.

### P1 exit criteria
- Overall architecture and all eight domain responsibilities are defined.
- Multi-agent collaboration is designed end-to-end, including runtime lifecycle, context, handoff, verification, conflict handling, human authority, and operations.
- Typology independence, professional subordination, reusable capability, and unified management mechanisms are supported by explicit contracts.
- Knowledge, data, security, governance, and quality boundaries are coherent.
- Cross-domain interfaces and dependencies are documented and checked.
- Material unresolved questions are explicitly listed with impact and recommended next decision.
- Architecture is reviewed for completeness, consistency, extensibility, and implementability.
- A P1 exit report recommends whether P2 can begin.

## 6. P2–P6 overview

### P2 — Residential-landscape business and professional deepening
Define the residential typology, landscape professional system, project context, design-management lifecycle, professional standards, review workflows, and cross-professional dependencies needed for the MVP.

### P3 — MVP product and technical design
Define product journeys and interaction, agent roles and collaboration scenarios, workflow contracts, knowledge and data contracts, integration requirements, quality evaluation, and technical design.

### P4 — Engineering readiness
Produce a bounded implementation package with task dependencies, repository structure, environment requirements, security and data controls, test strategy, acceptance criteria, and deployment plan.

### P5 — MVP implementation
Starts only after explicit owner authorization. Implement only the approved scope and contracts.

### P6 — Validation and expansion decision
Evaluate real workflow usefulness, agent collaboration reliability, professional output quality, human oversight, cost, and operational performance. Decide whether and how to expand.

## 7. Change and status discipline

- This file is the only overall execution plan.
- Update phase and task status here; do not create competing status documents.
- A task status change must be supported by evidence.
- A change to an approved architecture decision must follow DOCUMENT_AUTHORITY.md and be recorded in DECISION_REGISTER.md.
- A plan edit cannot itself authorize production implementation.
- If a task is blocked, record the exact missing input, owner decision, or dependency.

## 8. Current status

P0 governance baseline is VERIFIED. All six deliverables were committed to main and read back from the repository. Cross-document checks confirmed the nine approved decision IDs, separation of approved decisions from open P1 questions, multi-agent-native requirements, typology-profession relationships, unified management mechanisms, unique-plan authority, and the prohibition on production engineering. No production code, database, runtime, or deployment work was performed. P1 is READY TO START but remains NOT_STARTED.

P1 is NOT_STARTED. Production engineering is NOT_AUTHORIZED.