# REDI Product Principles

- Document status: P0 governance baseline
- Version: 1.0
- Authority: Enduring product and architecture principles

## 1. Agent-native, not chatbot-added

REDI is designed around agents that understand context, plan work, use tools, collaborate, verify results, and support accountable decisions. A conversational interface may be one interaction mode, but it is not the product's defining architecture.

Multi-agent collaboration is a foundational requirement. The architecture must support coordinated work without assuming that every function requires a separate agent.

## 2. Business outcomes before agent count

Organize agents around meaningful business responsibilities and collaboration boundaries. Do not create agents merely to increase their number or mirror every menu, feature, or professional label.

Use deterministic tools and workflow steps where they are more reliable, economical, and auditable than autonomous agents.

## 3. Shared context, bounded access

Agents should work from governed enterprise and project context rather than isolated, manually repeated prompts. Context must be scoped by enterprise, project, typology, profession, and task, with access controlled by authorization.

Shared task context, agent-local execution state, and approved long-term knowledge are distinct information classes.

## 4. Evidence before confident conclusions

Material professional findings and recommendations should be traceable to source documents, project conditions, standards, calculations, or other identifiable evidence. Agents must distinguish facts, interpretations, assumptions, uncertainty, and missing information.

An agent's assertion is not evidence merely because another agent repeats or agrees with it.

## 5. Independent verification and disagreement handling

Important outputs should be subject to proportionate verification. The architecture must support independent checking, conflicting evidence, professional disagreement, escalation, and human adjudication.

Consensus among agents must not be treated as proof of correctness.

## 6. Human authority and accountability

Agents may analyze, recommend, prepare, and execute explicitly authorized tasks. They do not automatically acquire authority to approve professional conclusions, accept project risks, approve changes, or make business decisions.

Human approval points and accountable roles must be explicit wherever the business or professional context requires them.

## 7. Typology independence with platform consistency

The platform provides common identity, project, task, permission, context, workflow, evidence, and governance mechanisms.

Each typology defines its own business model, professional structure, stages, rules, and workflow configuration. Platform consistency must not erase meaningful typology differences.

## 8. Profession belongs to its typology

A profession's responsibilities, standards, deliverables, and workflows are defined in the context of the typology in which it operates. Reusable capabilities and methods may be shared across typologies, but shared capability does not imply identical professional rules.

## 9. Management mechanisms are horizontal

Common management mechanisms are platform capabilities. Typologies configure their own management rules, stages, gates, approvals, and professional interfaces using those mechanisms.

Do not hard-code one typology's management process as the universal platform process.

## 10. Knowledge is governed, not merely accumulated

Separate industry knowledge, typology knowledge, professional knowledge, enterprise standards, project materials, and expert experience. Preserve source, version, applicability, approval status, and provenance.

Unverified agent output must not silently become approved enterprise knowledge.

## 11. Extensible and replaceable architecture

New typologies, professions, agents, models, tools, workflows, and knowledge packages should connect through explicit contracts. Replaceability must be considered at architecture time, while avoiding premature abstraction unsupported by real use cases.

## 12. Reliability, cost, and observability are product qualities

Multi-agent orchestration must account for latency, model and tool costs, retries, partial failure, cancellation, resumability, traceability, and operational monitoring. More agent calls are not inherently better.

## 13. Start narrow, architect for extension

The initial MVP is residential development × landscape. Build enough architecture to protect future extension, but do not implement every future typology or profession before validating the first business loop.

## 14. Practical value over technical spectacle

Evaluate REDI by whether it improves real design-management work: better context understanding, more useful professional analysis, clearer coordination, fewer missed issues, faster traceable review, and better preservation of organizational experience.