# REDI Document Authority and Change Control

- Document status: P0 governance baseline
- Version: 1.0
- Authority: Document roles, precedence, conflict handling, and baseline changes

## 1. Purpose

This document establishes one unambiguous source of truth for project governance, decisions, execution planning, architecture, engineering contracts, and verification evidence. It prevents parallel plans, duplicated authority, and silent changes to approved baselines.

## 2. Document classes and authority

| Class | Authoritative location | Responsibility |
|---|---|---|
| Repository rules | AGENTS.md | Repository-wide working rules and execution boundaries |
| Project charter | 00_GOVERNANCE/PROJECT_CHARTER.md | Mission, scope, strategic commitments, project boundaries |
| Product principles | 00_GOVERNANCE/PRODUCT_PRINCIPLES.md | Enduring product principles |
| Document authority | 00_GOVERNANCE/DOCUMENT_AUTHORITY.md | Document hierarchy and change control |
| Decision register | 00_GOVERNANCE/DECISION_REGISTER.md | Approved decisions, status, rationale, impact |
| Overall plan | 10_EXECUTION/PLAN.md | The only overall execution plan and current phase/task status |
| Architecture baseline | Approved architecture documents under the architecture documentation area defined by PLAN.md | Architecture domain definitions and cross-domain contracts |
| Engineering contracts | Explicitly designated engineering specifications produced under an approved plan task | Implementable technical requirements and interfaces |
| Implementation | Source code and configuration in the repository | Actual system behavior, subject to approved contracts |
| Verification evidence | Task-specific reports, tests, and recorded evidence | What was actually checked and its result |

A document's existence does not automatically make it authoritative. Its status and authority must be explicitly identified.

## 3. Precedence and conflict resolution

Apply the following order according to subject matter:

1. Explicit owner decisions recorded in DECISION_REGISTER.md govern approved project decisions.
2. PROJECT_CHARTER.md governs project mission, scope, and strategic boundaries.
3. PRODUCT_PRINCIPLES.md governs enduring product principles.
4. This document governs document authority and change control.
5. PLAN.md governs execution order, task authorization, dependencies, and gates; it cannot silently revise strategic or architecture decisions.
6. Approved architecture documents govern their assigned architecture domains and must conform to higher-level decisions.
7. Engineering contracts govern implementation details within approved architecture.
8. Code and runtime behavior show what is implemented, not what was approved or intended.
9. Reports and working notes provide evidence or proposals but do not independently override an approved baseline.

If two sources conflict, identify the exact statements, classify the conflict, assess impact, and record a decision request. Do not resolve material conflicts by silently preferring a newer timestamp, implementation convenience, or an agent's interpretation.

## 4. Status vocabulary

Use explicit status labels:
- PROPOSED: a suggestion awaiting decision.
- CONFIRMED: explicitly approved by the owner.
- BASELINED: incorporated into the authoritative project document set.
- IN_PROGRESS: authorized work is underway.
- VERIFIED: checked against stated evidence and criteria.
- ACCEPTED: formally accepted by the authorized decision-maker.
- SUPERSEDED: replaced by a later approved baseline; retain its history.
- HOLD: blocked pending a named decision, input, or condition.
- NOT_STARTED: no execution has begun.

Do not use VERIFIED or ACCEPTED as synonyms for merely written or self-reported.

## 5. Decision change control

For any proposed change to a confirmed or baselined decision:
1. identify the decision ID and current wording;
2. explain the reason and supporting evidence;
3. identify affected charter, principles, architecture domains, contracts, and plan tasks;
4. assess compatibility and migration impact;
5. obtain explicit owner approval where the change affects an approved baseline;
6. update DECISION_REGISTER.md and all affected authoritative documents coherently;
7. mark replaced decisions SUPERSEDED and preserve their history.

A discussion, suggestion, or assistant response alone does not change a decision's status.

## 6. Plan authority

There must be exactly one overall execution plan: 10_EXECUTION/PLAN.md.

Subtasks may have bounded task specifications or reports where justified, but they must not create competing overall schedules, duplicate phase status, or independent sources of truth. PLAN.md links to or identifies task artifacts and records their authoritative status.

Only tasks authorized by PLAN.md and the relevant owner decision may be executed.

## 7. Architecture and engineering separation

Architecture documents define business concepts, responsibilities, constraints, domain boundaries, and contracts. Engineering specifications translate approved architecture into implementable requirements. Source code implements those requirements.

Do not use code-first implementation choices to silently redefine business or architecture decisions. Do not treat illustrative diagrams, pseudo-code, or technology examples as approved implementation requirements unless explicitly designated as such.

## 8. Evidence and verification

Every material claim of completion or compliance must identify the evidence used. Distinguish:
- document review;
- repository inspection;
- static analysis;
- automated tests;
- manual product review;
- browser or runtime verification;
- deployment verification.

Never claim a verification method was performed when it was not. Record unavailable verification capabilities as limitations rather than silently waiving the requirement.

## 9. Public repository protection

Do not commit secrets, credentials, personal data, confidential customer information, unauthorized project drawings, or commercially sensitive materials. Use synthetic or explicitly authorized examples in public documentation and tests.