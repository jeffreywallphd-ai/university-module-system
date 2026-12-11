# University Product Portfolio — Key Architecture Principles

## Purpose

This document establishes the guiding architecture principles for the University Product Portfolio. These principles support consistent technical decisions, responsible data management, secure and accessible design, operational sustainability, and coordination across product teams.

The principles apply to all portfolio products, including newly developed software, enhancements to existing University systems, business process improvements, and combinations of these approaches.

Common architectural principles do not require identical technical implementations, shared software infrastructure, or common data storage across products.

Architectural decisions should remain proportional to validated stakeholder needs, technical requirements, risks, available resources, and lifecycle costs.

For the overall architectural direction, see the [Architecture Overview](overview.md).

---

## AP-1: Privacy by Design

- Incorporate privacy and data protection throughout discovery, design, development, implementation, and operation.
- Protect sensitive information according to applicable University policies and regulatory requirements.
- Minimize unnecessary exposure of personal and institutional information.
- Evaluate privacy implications before introducing new data sources, integrations, technologies, or processing activities.
- Apply appropriate privacy safeguards throughout the information lifecycle.

## AP-2: Data Minimization

- Collect, process, disclose, and retain only information necessary for validated and authorized functionality.
- Avoid unnecessary collection, storage, and duplication of information across products.
- Use synthetic or approved public data during prototype development unless additional access has been explicitly authorized.
- Reassess information requirements when product scope or functionality changes.

## AP-3: Least Privilege Access

- Grant users, applications, and services only the permissions necessary for their authorized responsibilities.
- Enforce authentication and authorization where required by product functionality and information sensitivity.
- Maintain clear access boundaries between products, shared capabilities, institutional systems, and protected information.
- Review and adjust access permissions when responsibilities, product requirements, or operational needs change.

## AP-4: Single Source of Truth

- Identify and maintain authoritative information sources to support consistency, accuracy, and reliability.
- Access existing University systems of record through approved interfaces where appropriate.
- Avoid creating competing authoritative records or unnecessarily duplicating institutional information.
- Use consistent identifiers and data definitions where validated cross-product requirements exist.
- Establish appropriate information ownership, maintenance, and correction responsibilities.

## AP-5: Appropriate and Proportionate Architecture

- Select architectural and implementation approaches based on validated product requirements, technical feasibility, stakeholder value, and lifecycle costs.
- Evaluate existing institutional capabilities, business process improvements, and simpler technical alternatives before introducing new software or infrastructure.
- Maintain clear boundaries between business responsibilities, technical components, and information resources where applicable.
- Consider a modular monolith when validated software requirements justify a common application foundation with logically separated business domains.
- Avoid unnecessary architectural complexity, infrastructure, integrations, and technical dependencies.
- Reevaluate architectural decisions as product requirements and portfolio composition evolve.

No single software architecture is required across the entire portfolio.

## AP-6: User Experience Separation

- Provide user experience tailored to each product's stakeholders, workflows, and validated functionality.
- Reuse or improve existing institutional interfaces where appropriate rather than introducing unnecessary dedicated application.
- Maintain consistent accessibility, usability, and security expectations across product experiences.
- Support public or authenticated access based on validated functionality and information sensitivity.
- Avoid imposing common interface designs where they do not support stakeholder needs.

## AP-7: Compliance by Design

- Incorporate applicable University policies, laws, regulations, accessibility requirements, and security standards throughout the product lifecycle.
- Address FERPA, accessibility, privacy, responsible AI, and other relevant requirements based on product functionality, information sensitivity, and intended use.
- Establish appropriate human oversight and accountability for consequential decisions and AI-assisted functionality.
- Document applicable compliance considerations, safeguards, risks, and unresolved concerns throughout discovery and development.
- Obtain required institutional reviews and authorizations before operational implementation.

Course-level approval does not replace applicable institutional authorization or compliance obligations.

## AP-8: Evidence-Based Shared Capabilities

- Evaluate opportunities to reuse common functions such as authentication, authorization, notifications, auditing, analytics, and data integration where appropriate.
- Prioritize existing institutional capabilities before developing additional shared services.
- Introduce shared technical capabilities only when validated requirements demonstrate meaningful cross-product or operational benefits.
- Preserve product-specific business rules, responsibilities, and access boundaries.
- Evaluate shared capabilities for development costs, maintainability, security, operational ownership, and potential dependencies.
- Reassess shared-capability requirements when products are introduced, redirected, retired, or replaced.

Common governance expectations do not necessarily require common software infrastructure or shared technical services.

## AP-9: Controlled Data Access

- Access institutional information through authorized interfaces, integration methods, and information sources.
- Maintain appropriate separation of product information based on ownership, classification, intended use, and permissions.
- Prevent unrestricted access to sensitive information or unrelated product data.
- Document significant information sources, access requirements, integrations, and processing activities.
- Obtain appropriate authorization before introducing protected information or external data-processing services.

## AP-10: Maintainability and Change Management

- Design products and technical components with clear responsibilities, appropriate documentation, and controlled interfaces where applicable.
- Evaluate significant changes for impacts on shared capabilities, integrations, institutional systems, and other products.
- Support appropriate version control, testing, documentation, and traceability of architectural decisions.
- Establish accountable ownership, maintenance responsibilities, and lifecycle requirements before operational implementation.
- Accommodate product refinement, replacement, retirement, and justified future expansion without unnecessary architectural redesign.
- Preserve relevant architectural findings and decision records when products are discontinued.

---

## Application and Review

These principles guide architectural planning, product discovery, solution validation, prototype development, technical documentation, design reviews, and operational implementation where applicable.

- Product teams should consider relevant principles when evaluating alternatives, proposing functionality, and selecting implementation approaches.
- The CTO/CIO coordinates architectural consistency, portfolio-level technical decisions, and shared-capability requirements.
- The Data Architect, where assigned, supports the application of data management, ownership, quality, integration, and lifecycle principles.
- The Software Architect, where assigned, supports appropriate software architecture, technical feasibility, implementation design, and maintainability.
- The Security/AI Architect supports the evaluation of security, privacy, accessibility, compliance, and AI-related architectural concerns.
- Product IT/AI Leads support the application of architectural principles within their assigned products.
- Significant architectural decisions, deviations, and unresolved risks should be documented and reviewed with the appropriate stakeholders.
- Applicable institutional requirements and authorization boundaries must be respected regardless of portfolio-level architectural decisions.
- Principles may be refined as product requirements, technical constraints, institutional requirements, and portfolio composition evolve.

These principles should be applied proportionally to product complexity, information sensitivity, implementation requirements, and associated risks.

For additional architectural and governance guidance, see:

- [Architecture Overview](overview.md)
- [Product Architecture](products.md)
- [Shared Capabilities](shared-capabilities.md)
- [Data Architecture](data-architecture.md)
- [Security & Governance](security-governance.md)

**Status:** Fall 2026 final handoff - portfolio architectural guidance subject to ongoing review and refinement.
