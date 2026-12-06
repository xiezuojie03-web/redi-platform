# REDI Project Charter

- Project: REDI — Real Estate Development Intelligence
- Document status: P0 governance baseline
- Version: 1.0
- Authority: Project purpose, strategic scope, and project-level boundaries
- Current execution phase: P0 governance baseline; P1 overall architecture design follows P0

## 1. Project vision

REDI is an intelligent design-management and professional-collaboration platform for real-estate development enterprises.

Its purpose is not merely to add a chatbot to conventional project-management software, nor to provide isolated document or drawing review. REDI is intended to understand real-estate development business contexts, coordinate specialized knowledge and work, execute professional and management tasks through intelligent agents, support cross-disciplinary collaboration, and preserve validated organizational experience.

The platform is multi-agent-native: multi-agent collaboration is a foundational design concern from the beginning of architecture work.

## 2. Product mission

Help real-estate development enterprises:
- organize project conditions, typology-specific business knowledge, professional standards, enterprise rules, and expert experience;
- improve design review, coordination, decision support, and deliverable management;
- use agents to understand context, plan and execute bounded tasks, collaborate across disciplines, and produce traceable results;
- convert validated project experience into governed, reusable enterprise knowledge;
- retain accountable human authority for professional judgments and business decisions that require it.

## 3. Target users and organizational setting

The primary organizational setting is a real-estate development enterprise. Relevant users may include design-management leaders and staff, project teams, professional reviewers, cost and engineering counterparts, enterprise knowledge owners, and authorized decision-makers.

The initial product must be useful to design-management work while preserving a path toward broader professional and management collaboration.

## 4. Strategic architecture commitments

The following relationships are approved project-level constraints:

1. **Platform unity:** a common platform foundation supports multiple real-estate development typologies.
2. **Typology-led business organization:** each typology is a first-class business domain and defines its own business model and internal professional system.
3. **Profession subordinate to typology:** professional structures, responsibilities, standards, and workflows are defined within the relevant typology.
4. **Reusable capabilities:** common technical and professional capability components may be reused across typologies, but reuse does not force identical business rules or professional systems.
5. **Unified management mechanisms:** the platform provides common management mechanisms; each typology defines the rules, stages, gates, and workflow configurations through which it uses them.
6. **Multi-agent-native architecture:** agent collaboration is designed into the platform foundation, not retrofitted after a single-agent MVP.
7. **Human accountability:** agent execution authority does not automatically grant professional approval or business decision authority.
8. **Extensible architecture:** new typologies, professions, workflows, knowledge packages, agents, and tools must have defined extension points and contracts.

## 5. Initial MVP

The first MVP is **residential development (住宅业态) × landscape discipline (景观专业)**.

The MVP should validate a meaningful business loop, including:
- residential project context and design-task context;
- landscape professional knowledge and enterprise standards;
- landscape design deliverable analysis and review;
- review findings, evidence, rectification, re-review, and delivery;
- validated expert-experience capture;
- relevant cross-professional context, including architectural, planning, cost, and engineering constraints where they affect landscape decisions;
- multi-agent collaboration sufficient to demonstrate coordinated work, independent verification, traceable handoffs, and human decision points.

The MVP is a validation scope, not the boundary of the platform architecture. Other typologies and professions are not required to be fully implemented in the first release.

## 6. Scope boundaries

### In scope for architecture and product research
- overall product and platform architecture;
- typology and professional business architecture;
- multi-agent collaboration architecture;
- management and workflow architecture;
- knowledge, context, and experience architecture;
- data and technical architecture;
- governance, security, quality, and evaluation architecture;
- residential-landscape MVP definition and validation design.

### Not authorized by this charter alone
- production application implementation;
- production database or schema changes;
- production Agent Runtime implementation;
- production deployment or infrastructure changes;
- use of real customer or project data without authorization;
- expansion of the MVP into a complete multi-typology platform implementation.

Engineering implementation requires a later explicit authorization based on approved architecture and engineering-readiness criteria.

## 7. Architecture framing

The approved logical architecture has five layers:

1. Human-agent collaboration and product experience.
2. Typology and professional business domains.
3. Multi-agent collaboration.
4. Shared intelligent capabilities.
5. Unified platform and governance foundation.

These are logical architecture layers, not a mandatory sequential runtime call chain.

The overall architecture is organized into eight domains:
- A01 Product and Experience Architecture
- A02 Typology Business Architecture
- A03 Professional Capability Architecture
- A04 Management and Workflow Architecture
- A05 Multi-Agent Collaboration Architecture
- A06 Knowledge and Experience Architecture
- A07 Data and Technology Architecture
- A08 Governance and Quality Architecture

A05 is a core architecture domain. It does not absorb the responsibilities of the other domains; cross-domain contracts must be defined jointly where necessary.

## 8. Success criteria

The project should ultimately demonstrate:
- a coherent, extensible platform architecture;
- independent typology business definitions supported by shared platform mechanisms;
- professional capabilities that can be reused without erasing domain differences;
- reliable multi-agent collaboration with explicit context, handoffs, verification, conflict handling, and human authority;
- an end-to-end residential-landscape design-management MVP with traceable evidence and outcomes;
- validated usefulness to real design-management work;
- a governed path for adding further typologies and professions.

## 9. Project independence and repository

This project has its own repository, architecture, governance, data, and execution plan. It must not share implementation or business architecture with unrelated projects.

Repository: https://github.com/xiezuojie03-web/redi-platform
Default branch: main

This public repository must not contain secrets, credentials, unauthorized customer data, confidential project drawings, or private commercial information.