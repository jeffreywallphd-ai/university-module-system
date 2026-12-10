# University Product Portfolio — Architecture Documentation

## Purpose

This directory contains the architectural and technical governance documentation for the University Product Portfolio.

The portfolio seeks to improve access to University services, simplify workflows, reduce unnecessary effort, and promote responsible, accessible, and sustainable product development.

The architecture establishes common technical and governance expectations while allowing individual products to adopt implementation approaches based on validated stakeholder needs, technical feasibility, institutional requirements, and lifecycle costs.

Products may involve improvements to existing University systems, business process improvements, lightweight supporting tools, newly developed software, or a combination of these approaches.

A modular monolith remains a potential software implementation pattern where justified by validated requirements. However, common application infrastructure, shared databases, and dedicated software development are not required across all products.

## Architecture Status

**Current Stage:** Fall 2026 Final Handoff — Continued Validation and Portfolio Transition

The Fall 2026 development cycle established common architectural principles, governance expectations, potential technical approaches, and product-specific validation requirements.

The current architecture reflects the following recommended portfolio directions:

| Product | Recommended Direction |
|---|---|
| Parking | Continue focused stakeholder and technical validation before committing to implementation. |
| Grading | Stop/Replace — preserve existing documentation, prototypes, architectural findings, and lessons learned. |
| Campus Aid Compass | Continue bounded discovery and comparative evaluation of existing and improved institutional guidance. |
| Replacement and Future Products | Establish independent architectural requirements through product discovery and solution validation. |

The architecture remains a working framework rather than an approved production system design.

- Product concepts, functionality, and technical requirements remain subject to validation.
- Shared capabilities and integration requirements should be established through demonstrated needs.
- Technical implementation decisions should reflect stakeholder value, feasibility, risks, available resources, and lifecycle costs.
- Requirements associated with retired products should not remain active architectural dependencies unless independently justified.
- Institutional information access, system integrations, and operational implementation remain subject to applicable authorization requirements.
- Architecture documentation should evolve as product requirements and portfolio composition change.

## Architecture Documentation

The following documents establish the portfolio's architectural framework, technical expectations, and governance requirements.

| Document | Description |
|---|---|
| [Architecture Overview](overview.md) | Overall architectural direction, portfolio logical architecture, and conditional software reference architecture. |
| [Key Architecture Principles](principles.md) | The ten guiding principles for architectural decisions, information protection, proportionate design, evidence-based reuse, and maintainability. |
| [Product Architecture](products.md) | Product-specific architectural considerations, technical boundaries, dependencies, prototype findings, and outstanding validation requirements. |
| [Data Architecture](data-architecture.md) | Information requirements, ownership, classification, data quality, controlled access, integration, and lifecycle management. |
| [Shared Capabilities](shared-capabilities.md) | Evaluation, selection, reuse, implementation, and ownership of potential shared technical capabilities. |
| [Security & Governance](security-governance.md) | Security, privacy, accessibility, responsible AI, institutional requirements, product-specific safeguards, risk management, and review responsibilities. |

## Recommended Reading Order

New IT/AI leadership personnel and product IT/AI Leads should begin by reviewing the architecture documentation in the following order:

1. [Architecture Overview](overview.md) — Understand the overall architectural direction and the distinction between portfolio architecture and product-specific implementations.
2. [Key Architecture Principles](principles.md) — Understand the guiding expectations for architectural decisions.
3. [Product Architecture](products.md) — Review current product directions, technical considerations, and outstanding validation requirements.
4. [Data Architecture](data-architecture.md) — Understand information requirements, ownership, protection, and integration boundaries.
5. [Shared Capabilities](shared-capabilities.md) — Evaluate opportunities for institutional reuse and justified shared technical functionality.
6. [Security & Governance](security-governance.md) — Review applicable safeguards, governance responsibilities, and evaluation requirements.

These documents should be reviewed alongside the Portfolio Strategy Brief, portfolio roadmap, product-specific deliverables, accessibility evaluation resources, and leadership startup guides.

## Architectural Approach

The portfolio emphasizes the following architectural priorities:

- **Appropriate and Proportionate Architecture:** Select the simplest feasible implementation approach that addresses validated product requirements.
- **Clear Product Boundaries:** Maintain distinct business responsibilities, workflows, information requirements, and technical functionality.
- **Evidence-Based Shared Capabilities:** Reuse existing institutional resources and introduce shared technical components only where justified.
- **Controlled Data Access:** Maintain authoritative information sources, appropriate access boundaries, and responsible information management.
- **Security, Privacy, and Accessibility:** Apply common governance expectations while addressing product-specific risks and requirements.
- **Responsible AI:** Introduce AI functionality only where justified, with appropriate evaluation, information protection, authority boundaries, and accountable human oversight.
- **Maintainability and Operational Sustainability:** Establish practical technical designs, accountable ownership, and appropriate lifecycle requirements.
- **Architectural Flexibility:** Support product refinement, replacement, retirement, and justified expansion without unnecessary technical dependencies.

Common architectural and governance expectations do not require identical technical implementations across products.

Further details are maintained in the architecture documentation linked above.

## Collaboration and Documentation

Architecture development and governance are coordinated by the CTO/CIO in collaboration with relevant architects, product IT/AI Leads, development teams, portfolio leadership, and authorized institutional personnel.

### Leadership Responsibilities

- The CTO/CIO coordinates portfolio-level architecture, technical direction, and significant cross-product dependencies.
- The Data Architect, where assigned, supports data management, information ownership, data quality, and integration design.
- The Software Architect, where assigned, supports software architecture, technical feasibility, implementation design, and maintainability.
- The Security/AI Architect supports security, privacy, accessibility, responsible AI, and governance considerations.
- Product IT/AI Leads and development teams identify and validate product-specific technical requirements, risks, and dependencies.
- Portfolio leadership evaluates architectural findings alongside stakeholder evidence, financial considerations, risks, and available capacity.
- University data owners and authorized institutional personnel retain applicable authority over institutional information, systems, and operational approvals.

### Documentation Expectations

- Maintain architecture documentation that reflects current product directions and validated requirements.
- Distinguish confirmed requirements, demonstrated functionality, simulated functionality, proposed capabilities, and unresolved assumptions.
- Document significant architectural decisions, technical limitations, risks, dependencies, and supporting evidence.
- Coordinate changes affecting shared capabilities, institutional systems, protected information, or other products.
- Maintain appropriate version control, technical review, and testing practices.
- Preserve relevant findings and decision records when products are redirected, retired, or replaced.
- Avoid storing credentials, protected institutional information, or other sensitive operational details in unauthorized repositories.

GitHub serves as a shared technical reference and supports architectural traceability, collaboration, change management, and continuity between development cohorts.

## Next-Cohort Priorities

The incoming IT/AI leadership team should:

- Review the final Fall 2026 portfolio and product deliverables before establishing new architectural commitments.
- Confirm current portfolio decisions, continuing product directions, and replacement opportunities.
- Review outstanding product-specific technical requirements, risks, and validation priorities.
- Evaluate existing institutional capabilities before introducing new software, integrations, or infrastructure.
- Reassess whether continuing and newly selected products justify shared technical capabilities.
- Maintain applicable security, privacy, accessibility, data management, and responsible AI expectations.
- Establish accountable ownership, evaluation requirements, and operational responsibilities where appropriate.
- Update architectural documentation as new evidence, product requirements, and technical decisions emerge.

The architecture should continue to support evidence-based portfolio decisions rather than prescribe development commitments before stakeholder value and technical feasibility have been established.

## Important Limitations

This documentation establishes portfolio-level architectural guidance and potential implementation approaches.

It does not constitute:

- An approved production architecture.
- A finalized software or infrastructure implementation specification.
- A committed technical development backlog.
- Authorization to access protected institutional information.
- Approval to integrate with or modify existing University systems.
- Verification of institutional compliance or production readiness.

Course-level architectural and portfolio decisions do not replace applicable institutional reviews, authorization requirements, or operational approvals.
