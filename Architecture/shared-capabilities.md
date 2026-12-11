# University Product Portfolio — Shared Capabilities

## 1. Purpose

The University Product Portfolio established common architectural and governance expectations while supporting the reuse of technical capabilities where justified by validated product requirements.

Shared capabilities may reduce unnecessary duplication, development costs, maintenance complexity, and inconsistencies in technical controls. However, common software infrastructures and centralized technical services should. not be assumed to be necessary across all products.

Shared capabilities should:

- Provide reusable functionality where meaningful common requirements exist.
- Support consistent security, authorization, information management, and integration practices.
- Maintain clear boundaries between shared functionality and product-specific business logic.
- Prioritize existing institutional capabilities before introducing additional technical services.
- Reduce unnecessary development and lifecycle costs without introducing disproportionate complexity or dependencies.
- Support portfolio evolution as products are introduced, refined, retired, or replaced.

The identification of a potential shared capability does not establish a requirement to develop or deploy that capability.

For the overall architecture direction, see the [Architecture Overview](overview.md). For guiding design expectations, including AP-5: Appropriate and Proportionate Architecture and AP-8: Evidence-Based Shared Capabilities, see the [Key Architecture Principles](principles.md).

### Types of Common Capabilities

The portfolio distinguishes between the following approaches:

| Approach | Description |
|---|---|
| Shared Standards and Governance | Common architectural, security, privacy, accessibility, data management, and responsible AI expectations applied across products. |
| Existing Institutional Capabilities | University systems, services, infrastructure, or information resources that may address validated product requirements. |
| Shared Technical Capabilities | Reusable software components or services introduced where validated requirements demonstrate meaningful common benefits. |
| Product-Specific Capabilities | Functionality maintained within an individual product when sharing is unnecessary, infeasible, or introduces disproportionate risks or dependencies. |

Common standards and governance expectations apply across the portfolio where relevant. The reuse or development of technical capabilities remains conditional on validated requirements, feasibility, institutional authorization, and operational sustainability.

## 2. Shared Services Overview

The following capabilities represent potential opportunities for technical reuse or coordinated implementation. Their necessity, scope, and implementation approach should be determined through product discovery and architectural validation.

### Authentication

**Purpose:** Verify user identities when access to protected functionality or functionality is required.

- Support approved authentication mechanisms and potential University identity-system integration where justified.
- Provide consistent identity verification across participating product where common authentication requirements exist.
- Allow approved public functionality to remain accessible without login where appropriate.
- Prioritize existing institutional authentication capabilities before introducing additional identity infrastructure.
- Avoid independently implementing authentication mechanisms when approved and suitable capabilities are available.
- Evaluate authentication requirements based on validated functionality, information sensitivity, and operational risks.

Authentication is not required solely because a product belongs to the portfolio.

### Authorization

**Purpose:** Control access to information and functionality according to user permissions and responsibilities.

- Apply the principle of least privilege.
- Use role-based access control (RBAC) or other appropriate authorization approaches based on validated requirements.
- Establish permissions for students, faculty, staff, administrators, and other authorized users where applicable.
- Restrict sensitive operations and protected information to appropriately authorized users.
- Require products to enforce their own business-specific and record-level access rules.
- Reevaluate permissions when user responsibilities or product requirements change.

Authentication confirms identity; authorization determines which actions and information that identity may access.

Common authorization standards do not require all products to use identical role definitions or access-control implementations.

### Notifications

**Purpose:** Support communication of relevant product information, alerts, and status updates.

- Support notifications based on validated stakeholder and operational requirements.
- Evaluate existing institutional communication capabilities before introducing additional notification infrastructure.
- Establish consistent notification practices where multiple products require similar functionality.
- Protect sensitive information from unauthorized disclosure through notification content or delivery.
- Maintain appropriate accessibility, accuracy, and reliability expectations.
- Allow products to determine when notifications should be generated based on their business rules.
- Establish appropriate ownership and maintenance responsibilities for notification content and delivery.

A dedicated notification service should only be introduced where validated requirements demonstrate sufficient value.

### Audit Logging

**Purpose:** Support accountability, monitoring, troubleshooting, security review, and traceability.

- Record significant system activities, including relevant data access, administrative actions, and modifications where applicable.
- Maintain appropriate records of sensitive operations and security-related events.
- Support traceability of significant AI-assisted or automated operations where justified by associated risks.
- Protect audit information from unauthorized access, alteration, or deletion.
- Avoid unnecessarily including confidential information, credentials, or sensitive content in logs.
- Apply appropriate retention, access, and information protection requirements.
- Evaluate existing institutional logging and monitoring capabilities before introducing additional infrastructure.

Products should maintain appropriate auditability based on their functionality, information sensitivity, and operational risks.

A centralized logging platform should not be assumed to be necessary across the entire portfolio.

### Analytics and Reporting

**Purpose:** Support evidence-based evaluation, operational measurement, and appropriate reporting.

- Establish product-specific measures aligned with validated stakeholder needs and intended outcomes.
- Provide common analytical functionality where meaningful benefits exist across multiple products.
- Support consistent reporting definitions and data-quality expectations where comparable measures are required.
- Restrict access to sensitive reports and underlying information.
- Use aggregated or appropriately de-identified information where suitable.
- Preserve product-specific analytics functionality when sharing provides no clear benefit.
- Distinguish prototype evaluation results, simulated information, projected outcomes, and verified operational measures.
- Evaluate existing reporting and analytical capabilities before introducing new infrastructure.

Common evaluation practices may support portfolio-level decision-making without requiring a shared analytics platform or centralized data repository.

### Data Access and Integration

**Purpose:** Provide controlled access to approved information sources and external systems where required.

- Support authorized integration with existing University information systems and approved external resources.
- Maintain clear interfaces for accessing shared or institutional information.
- Respect data ownership, classification, authorization, and appropriate use requirements.
- Prevent unrestricted access to unrelated products or protected database resources.
- Minimize unnecessary collection and duplication of University information.
- Support appropriate validation, error handling, traceability, and data exchange practices.
- Document significant integration dependencies, limitations, and operations responsibilities.
- Evaluate whether existing institutional capabilities can address validated requirements without additional integration.

A shared integration capability does not automatically grant permission to access institutional information. Access must remain subject to appropriate authorization and business rules.

For additional information management requirements, see [Data Architecture](data-architecture.md).

### AI Governance and Integration

**Purpose:** Support responsible and appropriately controlled AI functionality where justified by validated requirements.

- Establish consistent expectations for approved AI tools, integrations, and information usage.
- Protect confidential University information from unauthorized disclosure to AI services.
- Define the intended purpose, authorized operations, and limitations of AI-assisted functionality.
- Support appropriate evaluation, monitoring, output review, and human oversight.
- Evaluate risks involving inaccurate outputs, bias, prompt injection, unauthorized automated actions, and inappropriate information disclosure where applicable.
- Establish appropriate safeguards based on the AI technology, information involved, and intended use.
- Reuse AI-related controls and evaluation methods where practical and supported by common requirements.
- Evaluate existing approved AI capabilities before introducing additional models, services, or infrastructure.

AI governance is a common architectural concern. Dedicated AI integration components should only be introduced when justified by validated product requirements.

Different AI applications may require different evaluation methods, safeguards, and implementation approaches. A shared AI governance framework does not require products to use the same models, services, or technical infrastructure.

For additional governance requirements, see [Security & Governance](security-governance.md).

## 3. Security and Monitoring

Security responsibilities apply throughout the portfolio rather than belonging exclusively to one shared service or technical component.

Common expectations include:

- Secure communication and appropriate encryption.
- Authentication and authorization controls where required.
- Input validation and protection against common application vulnerabilities.
- Appropriate monitoring, logging, and incident detection.
- Secure configuration, testing, and change management.
- Information protection based on data classification and operational risk.
- Accessibility evaluation and appropriate remediation.
- Responsible AI evaluation and oversight where applicable.
- Clear ownership of security-related responsibilities and unresolved risks.

These expectations apply proportionally to the functionality, complexity, information sensitivity, and risks of each product.

### Shared Security Controls

Where validated requirements support shared technical controls:

- Evaluate existing institutional security capabilities before introducing additional infrastructure.
- Maintain clear responsibilities for implementing, monitoring, and maintaining shared controls.
- Assess potential cross-product impacts and dependencies.
- Ensure shared controls do not bypass product-specific authorization requirements.
- Evaluate how failures or security incidents affecting shared components could impact participating products.
- Document significant risks, limitations, and operational responsibilities.

Products remain responsible for enforcing relevant business rules and protecting their functionality and information.

A common security framework does not require every product to implement identical technical controls or monitoring infrastructure.

## 4. Product Boundaries and Responsibilities

Shared capabilities are intended to support products without removing their responsibility for product-specific functionality, business rules, information, or stakeholder outcomes.

### Product Responsibilities

- Own their business rules, workflows, and product-specific functionality.
- Identify validated user roles, permissions, information requirements, and technical dependencies.
- Use approved existing institutional or shared capabilities where appropriate.
- Enforce relevant authorization requirements for individual operations and records.
- Avoid accessing or modifying unrelated products' internal functionality or information.
- Document product-specific technical requirements that are not adequately addressed by existing capabilities.
- Report significant changes affecting shared services, integrations, or institutional resources.

### Shared Capability Responsibilities

Where shared technical capabilities are introduced:

- Provide common functionality through appropriate and documented interfaces.
- Maintain consistent technical controls across participating products.
- Avoid duplicating or unnecessarily centralizing product-specific business logic.
- Support authorized integration without bypassing established product boundaries.
- Maintain appropriate documentation, testing, and change-management practices.
- Establish accountable ownership, maintenance, and operational responsibilities.
- Communicate significant changes, limitations, or failures to affected product teams.

### Data Management Responsibilities

- Maintain appropriate separation and protection of product-specific and institutional information.
- Support authoritative information sources and appropriate data ownership.
- Restrict access according to classification, permissions, and approved requirements.
- Avoid introducing shared data structures or storage infrastructure without validated requirements.
- Coordinate changes affecting common data definitions, interfaces, or authoritative records.

These responsibilities apply to the selected implementation approach and do not require a common physical data layer.

### Product Transitions and Retirement

When products are introduced, redirected, retired, or replaced:

- Reassess their dependencies on existing institutional and shared capabilities.
- Determine whether previously identified shared requirements remain justified.
- Remove unjustified dependencies from active development and maintenance plans.
- Preserve relevant technical documentation and decision records.
- Review access permissions, retained information, and operational responsibilities where applicable.
- Avoid transferring retired product requirements to replacement products without independent validation.

Shared capabilities should remain aligned with the requirements of continuing and newly selected products.

## 5. Implementation Considerations

Shared capabilities may be implemented through existing institutional services, reusable internal software components, approved external services, or other suitable approaches.

The appropriate implementation should be determined through validated requirements, technical feasibility, information sensitivity, operational needs, risks, and lifecycle costs.

### Evaluating Shared Capability Requirements

Before recommending development of a new shared technical capability, teams should determine:

- Which products require the capability and whether those requirements have been validated.
- Whether existing institutional capabilities sufficiently address the identified requirements.
- Whether product requirements are sufficiently similar to justify a common implementation.
- Whether sharing provides meaningful development, maintenance, operational, security, or cost benefits.
- Whether a shared implementation introduces unnecessary coupling, complexity, or cross-product risks.
- Which information, integrations, permissions, and infrastructure would be required.
- Who would own, maintain, monitor, and support the capability.
- Whether the capability can accommodate changes in product requirements and portfolio composition.

A new shared capability should only be recommended when its expected benefits justify the associated costs, risks, and dependencies.

### Implementation Approaches

| Approach | Appropriate Use |
|---|---|
| Existing Institutional Capability | An approved University service or resource sufficiently addresses the validated requirement. |
| Product-Specific Implementation | Requirements are unique to an individual product or sharing would introduce unnecessary complexity. |
| Reusable Component or Library | Multiple components or products require similar functionality without requiring a common operational service. |
| Shared Internal Service | Validated requirements justify common functionality within an appropriate shared application architecture. |
| Independently Accessible Service | Multiple applications require common functionality through controlled interfaces and the operational costs and dependencies are justified. |
| Common Standards Without Shared Implementation | Products benefit from consistent requirements or practices but do not require common software infrastructure. |

Where multiple software components operate within a common modular monolith, shared capabilities may be implemented as reusable internal components.

Where products operate independently or rely on different institutional systems, approved interfaces or existing services may be more appropriate.

### Technical Design Considerations

- Shared capabilities do not necessarily require independently deployed services.
- Internal interfaces may be appropriate when components operate within the same application.
- Standardized APIs may be appropriate when external communication or integration is required.
- Shared components should have clear responsibilities and documented interfaces.
- Changes affecting multiple products should undergo appropriate review and testing.
- Failure handling and dependency management should reflect the operational importance of the capability.
- Additional infrastructure should be introduced only when justified by validated technical, security, or operational requirements.
- Implementation decisions should account for ongoing maintenance, support, and lifecycle costs.

Specific technologies, frameworks, APIs, infrastructure, and deployment configurations should be selected only where validated requirements justify their use.

For potential software implementation patterns, see the [Architecture Overview](overview.md).

## 6. Ownership and Coordination

### CTO/CIO

- Coordinates shared architectural direction and cross-product dependencies.
- Supports prioritization of reusable capabilities and cost-efficient technical decisions.
- Reviews significant changes affecting the common architectural standards or shared technical components.
- Evaluates whether proposed shared capabilities remain justified as products and requirements evolve.
- Supports portfolio investment decisions through technical feasibility, dependency, and lifecycle assessments.

### Data Architect, Where Assigned

- Supports evaluation of shared data requirements, information sources, and integration approaches.
- Advises on common data definitions, data quality, information ownership, and controlled access.
- Identifies unnecessary data duplication and unjustified shared storage requirements.
- Supports documentation of significant information and integration dependencies.

### Software Architect, Where Assigned

- Evaluates appropriate implementation approaches for proposed shared capabilities.
- Advises on component boundaries, interfaces, dependencies, and maintainability.
- Supports assessment of technical feasibility, reliability, and operational complexity.
- Coordinates relevant software design decisions with product IT/AI Leads.

## Security/AI Architect

- Advises on authentication, authorization, information protection, and security controls.
- Evaluates AI governance requirements and related architectural risks.
- Supports security, privacy, accessibility, and compliance considerations across shared capabilities.
- Reviews risks introduced by shared services, external integrations, and common infrastructure.
- Supports evaluation of appropriate monitoring, auditing, and human oversight requirements

## Product IT/AI Leads and Development Teams

- Identify validated requirements for existing institutional or shared technical capabilities.
- Evaluate whether product-specific functionality can be supported without introducing additional shared infrastructure.
- Implement product-specific functionality using approved architectural interfaces where applicable.
- Document technical dependencies, integration needs, evaluation results, and unresolved risks.
- Coordinate changes that may affect other products or shared components.
- Support appropriate testing and maintenance of capabilities within their assigned responsibilities.

### Shared Capability Owners, Where Applicable

- Maintain documentation and defined interfaces for assigned capabilities.
- Coordinate testing, maintenance, monitoring, and significant changes.
- Communicate limitations, dependencies, and operational risks to participating product teams.
- Maintain appropriate security and information protection controls.
- Support continuity, modification, or retirement of the capability as portfolio requirements evolve.

Accountable ownership should be established before a new shared capability is introduced into operational use.

## University Data Owners and Authorized Personnel

- Retain authority over access to institutional information within their responsibilities.
- Provide appropriate approval for protected information use and integration.
- Retain applicable authority over existing institutional services, infrastructure, and information resources.
- Support evaluation of operational responsibilities and authorization requirements for proposed integrations.

Course-level architectural approval does not replace required institutional authorization.

## 7. Current Status and Next Steps

**Status:** Fall 2026 final handoff — potential shared technical capabilities remain subject to continued product validation.

The Fall 2026 development cycle established common architectural and governance expectations. However, the final product directions do not establish a validated requirement for a common application backend, shared database, centralized analytics platform, or dedicated shared AI infrastructure.

### Current Product Considerations

| Product | Shared Capability Considerations |
|---|---|
| Parking | May require authentication, authorization, operational logging, analytics, controlled integration, or AI-related functionality depending on the validated solution. Evaluate existing institutional capabilities and product-specific requirements before introducing shared services. |
| Grading | Previously identified authentication, protected data access, integration, and AI governance requirements should be retained for architectural reference. Following approval of the Stop/Replace recommendation, they should not establish active shared-capability requirements unless independently justified. |
| Campus Aid Compass | Current A0 and A1 validation priorities primarily involve authoritative public information, accessibility, content governance, and stakeholder evaluation. Dedicated authentication, personalized data integrations, databases, and shared AI services are not established requirements. |
| Replacement Product | Identify potential dependencies and opportunities for reuse through independent discovery and architectural validation. |

For detailed product-specific requirements and validation priorities, see [Product Architecture](products.md).

### Current Shared Capability Assessment

| Capability | Current Direction |
|---|---|
| Authentication | Evaluate existing University identity capabilities if validated functionality requires protected access. No new shared authentication service is established as necessary. |
| Authorization | Maintain common least-privilege and access-control expectations. Define technical implementations based on product-specific requirements. |
| Notifications | Retain as a potential capability. Validate stakeholder needs and existing institutional communication resources before implementation. |
| Audit Logging | Maintain appropriate accountability and traceability expectations. Determine product-specific logging requirements and opportunities to reuse existing infrastructure. |
| Analytics and Reporting | Maintain consistent evidence and data-quality expectations where appropriate. No shared analytical platform is established as necessary. |
| Data Access and Integration | Maintain common integration and information protection requirements. Validate each proposed integration independently. |
| AI Governance and Integration | Maintain common responsible AI expectations. Evaluate product-specific AI functionality, safeguards, and integration needs without assuming shared AI infrastructure. |

### Next-Cohort Priorities

- Review continuing and newly selected products to identify validated common technical requirements.
- Evaluate existing institutional capabilities before recommending new shared components or services.
- Distinguish common governance expectations from actual shared infrastructure requirements.
- Validate product-specific authentication, authorization, monitoring, data access, and integration needs.
- Reassess shared dependencies associated with products that are retired or replaced.
- Evaluate the costs, benefits, risks, and operational responsibilities of proposed shared capabilities.
- Establish appropriate interfaces, ownership, maintenance, and testing requirements where new shared capabilities are justified.
- Coordinate significant shared-capability decisions with product teams and relevant architectural and institutional stakeholders.

### Pending Decisions

- Whether validated product requirements justify any new shared technical components or services.
- Appropriate reuse of existing institutional authentication, authorization, monitoring, and integration capabilities.
- Product-specific information sources, access permissions, and approved integration methods.
- Whether common application infrastructure or a modular monolith is appropriate for selected software requirements.
- Implementation technologies, interfaces, and deployment approaches where required.
- Ownership, maintenance, monitoring, and testing responsibilities.
- Development costs, operational dependencies, and lifecycle requirements.

Shared-capability decisions should continue to evolve as product requirements, technical feasibility, institutional authorization, and portfolio composition become clearer.

**Important:** This document establishes a framework for evaluating and governing potential shared capabilities. It does not represent an approved shared-services implementation plan, development backlog, infrastructure commitment, or authorization to access institutional systems.
