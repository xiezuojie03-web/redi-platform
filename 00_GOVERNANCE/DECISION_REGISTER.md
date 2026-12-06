# REDI Decision Register

- Document status: P0 governance baseline
- Version: 1.0
- Authority: Authoritative register of approved project decisions
- Update rule: Any approved decision change must be recorded here and reflected in affected authoritative documents.

## 1. Decision status rules

- CONFIRMED: explicitly approved by the owner in project discussion.
- BASELINED: incorporated into the repository's authoritative baseline documents.
- PROPOSED: awaiting owner decision.
- SUPERSEDED: replaced by a later approved decision; historical record retained.

A decision is not reopened merely because a later task or agent has not read this register. Reopening requires new evidence, a material change in constraints, or explicit owner direction.

## 2. Approved decisions

### REDI-D-001 — Independent project and repository

- Status: BASELINED
- Decision: REDI is an independent project with its own repository, governance, architecture, data, and execution plan. It must not share code, databases, business architecture, or task systems with unrelated projects.
- Rationale: Preserve clear ownership, business boundaries, and independent evolution.
- Impact: All architecture and implementation work must remain within REDI's own project boundaries.

### REDI-D-002 — Typology-led business organization

- Status: BASELINED
- Decision: Real-estate development typology (业态) is the first-level business organization. Each typology defines its own business model and internal professional system. Professions are subordinate to the relevant typology.
- Rationale: Different typologies have materially different business conditions, professional structures, workflows, and management requirements.
- Impact: Do not model typology and profession as two forced, parallel universal axes. The architecture must allow each typology to define its own professional structure.

### REDI-D-003 — Reusable capabilities without forced professional uniformity

- Status: BASELINED
- Decision: Common technical and professional capability components may be reused across typologies, but this reuse must not force identical professional catalogs, responsibilities, standards, or workflows.
- Rationale: Preserve both platform efficiency and typology independence.
- Impact: Define reusable capability contracts separately from typology-specific professional definitions.

### REDI-D-004 — Unified management mechanisms with typology-defined rules

- Status: BASELINED
- Decision: The platform provides common horizontal management mechanisms; each typology defines the stages, gates, rules, professional interfaces, and workflow configurations through which it uses those mechanisms.
- Rationale: Avoid duplicated management infrastructure without flattening real business differences.
- Impact: Management and workflow architecture must distinguish common platform mechanisms from typology-specific rules.

### REDI-D-005 — Multi-agent-native architecture

- Status: BASELINED
- Decision: Multi-agent collaboration is a foundational architecture requirement from the beginning of REDI architecture design, not a later feature added to a single-agent product.
- Rationale: REDI's intended value depends on agents understanding business context, coordinating professional work, executing bounded tasks, verifying results, resolving conflicts, and supporting human decisions.
- Impact: A05 is the Multi-Agent Collaboration Architecture domain. All other architecture domains must define their relationship to multi-agent operation. P1 must address orchestration, discovery and dispatch, communication and handoff, context and memory, parallelism and dependencies, verification, conflict handling, human approval, observability, failure recovery, cost, and replaceability.
- Constraint: Multi-agent-native does not mean maximizing agent count. Logical roles may be implemented by one agent, multiple agents, deterministic tools, or workflow steps according to evidence and business need.

### REDI-D-006 — Five-layer logical architecture

- Status: BASELINED
- Decision: REDI's overall logical architecture comprises: (1) human-agent collaboration and product experience; (2) typology and professional business domains; (3) multi-agent collaboration; (4) shared intelligent capabilities; and (5) unified platform and governance foundation.
- Rationale: Make the relationship between user experience, business, agent collaboration, intelligence, and platform foundations explicit.
- Impact: P1 must refine responsibilities, interfaces, dependencies, and cross-layer interaction.
- Constraint: These are logical layers, not a mandatory sequential runtime call chain.

### REDI-D-007 — Eight architecture domains

- Status: BASELINED
- Decision: Overall architecture is organized into A01 Product and Experience; A02 Typology Business; A03 Professional Capability; A04 Management and Workflow; A05 Multi-Agent Collaboration; A06 Knowledge and Experience; A07 Data and Technology; A08 Governance and Quality.
- Rationale: Provide clear ownership for the major architecture concerns while preserving cross-domain contracts.
- Impact: P1 must define each domain's responsibility, boundary, inputs, outputs, dependencies, extension points, and verification criteria.
- Constraint: A05 is a core domain but does not absorb the responsibilities of A01–A04 and A06–A08.

### REDI-D-008 — Initial MVP scope

- Status: BASELINED
- Decision: The first MVP focuses on residential development (住宅业态) × landscape discipline (景观专业).
- Rationale: Use a bounded, experience-grounded professional scenario to validate the platform and multi-agent collaboration.
- Impact: Initial business and professional deepening prioritizes residential-landscape design management, while overall architecture preserves extension to other typologies and professions.
- Constraint: The first MVP must consider relevant cross-professional project context but is not required to implement every other profession as a full workflow.

### REDI-D-009 — Architecture before implementation

- Status: BASELINED
- Decision: Establish the P0 governance baseline, then complete P1 overall architecture design, before authorizing production engineering implementation.
- Rationale: Prevent premature code and infrastructure decisions from hardening incomplete business and architecture assumptions.
- Impact: P0 and P1 are governed by the unique PLAN.md. Production implementation remains unauthorized until a later explicit decision and engineering-readiness gate.

## 3. Open architecture questions — not yet decisions

The following are mandatory P1 research questions. They must not be treated as already decided:

- Whether orchestration should be centralized, decentralized, or hybrid, and under what task conditions.
- Agent registration, discovery, capability description, selection, and lifecycle model.
- Agent-to-agent task, message, handoff, and result contracts.
- Long-running tasks, parallel execution, dependencies, cancellation, retries, checkpointing, and recovery.
- Separation and synchronization of enterprise, project, typology, profession, and task context.
- Shared working memory versus agent-local state versus governed long-term knowledge.
- Independent verification, evidence requirements, disagreement classification, conflict escalation, and human adjudication.
- Model selection, model routing, tool permissions, and agent/tool replaceability.
- Runtime observability, quality evaluation, latency, cost, and reliability controls.
- Technology stack, runtime framework, persistence approach, eventing, and integration choices.

These questions require evidence-based architecture analysis and explicit decision records where they affect lasting project constraints.

## 4. Decision history

| Decision ID | Current status | Change history |
|---|---|---|
| REDI-D-001 | BASELINED | Initial P0 baseline |
| REDI-D-002 | BASELINED | Initial P0 baseline |
| REDI-D-003 | BASELINED | Initial P0 baseline |
| REDI-D-004 | BASELINED | Initial P0 baseline |
| REDI-D-005 | BASELINED | Multi-agent-native requirement incorporated before P0 |
| REDI-D-006 | BASELINED | Five-layer architecture incorporated before P0 |
| REDI-D-007 | BASELINED | Eight architecture domains incorporated before P0 |
| REDI-D-008 | BASELINED | Residential-landscape MVP confirmed |
| REDI-D-009 | BASELINED | P0 → P1 → separately authorized engineering sequence confirmed |