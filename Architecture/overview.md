# University Product Portfolio — Architecture Overview

## 1. Purpose

The University Product Portfolio is intended to improve access to University services, simplify workflows, reduce unnecessary effort, and support consistent technical and governance practices across multiple products.

The portfolio architecture establishes common architectural principles, information management expectations, security and accessibility requirements, and appropriate coordination between product teams.

Individual products may involve:

- Improvements to existing University systems and information resources.
- Business process and workflow improvements.
- Lightweight supporting tools.
- Newly developed software and supporting infrastructure.
- A combination of these approaches.

A modular monolith remains a potential architectural approach for newly developed software where validated requirements justify a common application foundation. However, a shared application architecture, database, or deployment environment should not be assumed to be necessary across the entire portfolio.

The architecture should evolve incrementally as product teams validate stakeholder needs, evaluate alternatives, develop prototypes, and identify technical dependencies.

Architectural complexity should remain proportional to validated product requirements, stakeholder value, operational needs, risks, and lifecycle costs.

## 2. Product Portfolio

The Fall 2026 portfolio consisted of three product initiatives. Final discovery, solution evaluation, and prototyping resulted in the following recommended directions:

| Product | Current Focus | Recommended Direction |
|---|---|---|
| Parking | Parking availability, occupancy detection, and reduction of parking search difficulties | Continue focused stakeholder and technical validation. |
| Grading | Grading workflow optimization, rubric-based assessment, and potential AI-assisted functionality | Stop/Replace — preserve existing artifacts and architectural findings. |
| Campus Aid Compass | Financial aid information clarity and federal loan acceptance workflow improvements | Continue bounded discovery and comparison of existing and improved guidance. |

Parking may require new software, data-processing capabilities, and supporting infrastructure if stakeholder value and technical feasibility are established.

Campus Aid Compass should prioritize improvements to existing institutional resources before introducing additional software, data collection, or system integrations.

The current Grading product is recommended for retirement. Its documentation and architectural findings should remain available for reference without establishing active development requirements for continuing products.

New and replacement products should establish their own architectural requirements through discovery and solution validation.

Each active product should maintain clear responsibility for its business rules, workflows, information, and functionality while following common architectural standards and using shared capabilities where appropriate.

For detailed product-specific architectural considerations, see [Product Architecture](products.md).

## 3. Portfolio Architecture

The University Product Portfolio establishes a common architectural framework without requiring all products to operate within the same technical implementation.

The framework distinguishes between portfolio-wide architectural and governance expectations, product-specific implementation decisions, and potentially reusable technical capabilities.

### Portfolio-Wide Architectural Expectaction

All products should follow applicable expectations for:

- Security, privacy, accessibility, and responsible AI.
- Data ownership, classification, quality, and authorized access.
- Clear product boundaries and accountable responsibilities.
- Controlled integration with existing institutional systems.
- Maintainability, operational ownership, and lifecycle management.
- Evidence-based architectural decisions and change management.
- Appropriate documentation, evaluation, and risk management.

These expectations apply to newly developed software, enhancements to existing institutional systems, and proposed business process improvements.

### Product-Specific Implementation

Product teams should evaluate the simplest feasible implementation approach that addresses validated stakeholder needs.

Implementation decisions should consider:

- Existing institutional capabilities and resources.
- Validated functionality and technical requirements.
- Information sources, data quality, and access requirements.
- Integration feasibility and institutional authorization.
- Security, privacy, accessibility, and operational risks.
- Development resources and ongoing maintenance requirements.
- Expected stakeholder value and lifecycle costs.

Products should not introduce dedicated software, databases, integrations, or AI capabilities unless supported by validated requirements.

### Shared Capabilities

Potentially reusable capabilities include:

- Authentication and authorization.
- Notifications and audit logging.
- Analytics and reporting.
- Controlled data access and integration.
- AI integration and evaluation capabilities where appropriate.

Existing institutional capabilities should be evaluated before introducing additional shared services.

Shared technical capabilities should only be developed when validated requirements demonstrate meaningful cross-product or operational benefits.

Common governance expectations do not necessarily require common software infrastructure, shared databases, or direct communication between products.

See [Shared Capabilities](shared-capabilities.md).

## 4. Logical Architecture and Reference Software Architecture

### 4.1 Portfolio Logical Architecture

The following diagram represents the portfolio-level architectural framework and the recommended product directions at the conclusion of Fall 2026.

It illustrates the relationship between product initiatives, potential implementation approaches, shared capabilities, institutional resources, and cross-cutting governance.

The diagram does not prescribe specific technologies, physical infrastructure, approved integrations, or finalized implementation decisions.

```mermaid
flowchart TB
    Portfolio["University Product Portfolio"]

    subgraph Active["Products Under Continued Validation"]
        direction LR
        Parking["Parking"]
        FinancialAid["Campus Aid Compass"]
    end

    Replacement["Future / Replacement Product"]
    Grading["Grading — Stop/Replace Recommended"]

    Archive["Retained Documentation
    Prototypes / Findings / Decision Records"]

    subgraph Approaches["Potential Implementation Approaches"]
        direction LR
        Existing["Existing University Systems
        and Information Resources"]
        Process["Business Process
        and Workflow Improvements"]
        Software["New or Lightweight Software
        and Supporting Infrastructure"]
    end

    Shared["Conditional Shared Capabilities
    Authentication / Notifications
    Audit / Analytics / Integration"]

    Data["Data Management and Protection
    Ownership / Classification
    Quality / Authorized Access"]

    Sources["Authoritative University Systems
    and Approved Information Sources"]

    Gov["Cross-Cutting Governance
    Security / Privacy / Accessibility
    Responsible AI / Risk / Change Management"]

    Portfolio --> Parking
    Portfolio --> FinancialAid
    Portfolio --> Replacement
    Portfolio --> Grading

    Grading -.-> Archive

    Parking -.-> Existing
    Parking -.-> Software

    FinancialAid -.-> Existing
    FinancialAid -.-> Process

    Replacement -.-> Approaches

    Software -.-> Shared
    Existing -.-> Data
    Process -.-> Data
    Software -.-> Data
    Shared -.-> Data

    Data -.-> Sources

    Gov -.-> Active
    Gov -.-> Replacement
    Gov -.-> Approaches
    Gov -.-> Shared
    Gov -.-> Data
    Gov -.-> Archive
```

Solid connections identify portfolio relationships. Dashed connections represent potential implementation approaches, applicable governance relationships, or conditional technical dependencies.

The illustrated product approaches reflect current validation priorities rather than approved or exclusive implementation paths.

Retirement of the Grading product and selection of a replacement product remain subject to established portfolio decision processes.

### 4.2 Conditional Software Reference Architecture

Where validated product requirements justify newly developed software, teams should evaluate a layered architecture with clear separation between user experience, application access, business services, reusable capabilities, and controlled data access.

A modular monolith may provide an appropriate implementation approach when multiple software components or business domains benefit from a common application foundation without requiring independently deployed services.

However, the suitability of this approach should be evaluated against the selected product requirements, integration constraints, operational needs, and lifecycle costs.

The following architectural layers provide a reference for software development where applicable.

#### Layer 1: User Experience

- Provide interfaces tailored to product users and functionality.
- Reuse or enhance existing institutional interfaces where appropriate.
- Maintain consistent usability, accessibility, and security expectations.
- Support public or authenticated access according to validated product requirements.

#### Layer 2: Application / API Access

- Route requests between user interfaces and appropriate business services.
- Support request validation, authentication integration, and access enforcement where required.
- Maintain controlled interfaces for application functionality and approved integrations.
- Avoid introducing unnecessary API infrastructure where simpler implementation approaches are sufficient.

#### Layer 3: Business Services

- Organize product-specific functionality into clearly defined business domains or components.
- Maintain clear boundaries between business rules, workflows, and responsibilities.
- Enforce product-specific business rules and authorization requirements.
- Reuse shared capabilities without introducing unnecessary dependencies.

#### Shared Services Layer

Potential shared services may include:

- Authentication and authorization.
- Notifications and audit logging.
- Analytics and reporting.
- Controlled data access and integration.
- Approved AI integration capabilities where justified.

Shared services should be introduced only where supported by validated functional and operational requirements.

#### Controlled Data Layer

- Support appropriate separation of product-specific information.
- Apply data classification, ownership, authorization, and protection requirements.
- Maintain authoritative information sources and minimize unnecessary duplication.
- Support approved integration with institutional information sources.
- Establish appropriate retention, backup, recovery, and lifecycle management requirements where applicable.

#### Cross-Cutting Governance

- Apply security, privacy, accessibility, responsible AI, and compliance requirements throughout development and operation.
- Establish appropriate architectural standards, risk management, and change control.
- Review significant changes affecting shared capabilities, integrations, protected information, or institutional systems.

### Reference Architecture Diagram

The following diagram illustrates a potential modular monolith implementation for products or software components with validated requirements for a common application foundation.

It is retained as a reference architecture rather than a committed portfolio-wide system design.

```mermaid
flowchart TB

    subgraph UX["Layer 1: User Experience"]
        direction LR
        UI1["Product Interface A"]
        UI2["Product Interface B"]
    end

    Access["Layer 2: Application / API Access"]

    subgraph Backend["Potential Modular Monolith Backend"]
        direction TB

        subgraph Business["Layer 3: Business Service Layer"]
            direction LR
            A["Business Domain A"]
            B["Business Domain B"]
        end

        Shared["Conditional Shared Services
        Authentication / Authorization
        Notifications / Audit / Analytics
        Data Access / Integration"]

        A -.-> Shared
        B -.-> Shared
    end

    Data["Controlled Data Layer
    Logical Separation / Classification
    Ownership / Authorized Access"]

    External["Existing University Systems
    and Approved External Sources"]

    Gov["Cross-Cutting Governance
    Security / Privacy / Accessibility
    Responsible AI / Risk / Change"]

    UI1 --> Access
    UI2 --> Access

    Access --> A
    Access --> B

    A --> Data
    B --> Data
    Shared -.-> Data

    Data -.-> External

    Gov -.-> UX
    Gov -.-> Access
    Gov -.-> Backend
    Gov -.-> Data
```

Business domains remain responsible for enforcing their own domain-specific rules and permissions.

The controlled data layer represents logical protection and access boundaries rather than a requirement for shared or separate physical databases.

The illustrated interfaces, business domains, and shared services are generic placeholders. They do not represent approved functionality or commitments for specific products.

A product may use some, all, or none of these architectural layers depending on its validated requirements and selected implementation approach.

## 5. Architectural Boundaries and Governance

### Product Boundaries

- Product teams are responsible for discovering, validating, and documenting their assigned products.
- Product boundaries should reflect validated business requirements and responsibilities.
- Products should not be required to share software infrastructure or information solely because they belong to the same portfolio.
- Product-specific functionality should remain within the responsible product unless a shared approach is justified.
- Retired product requirements should not remain active architectural dependencies unless independently supported by another product.

### Architectural Coordination

- The CTO/CIO coordinates portfolio-level architecture, shared technical direction, and significant cross-product dependencies.
- The Data Architect, where assigned, supports information management, data architecture, data quality, and integration design.
- The Software Architect, where assigned, supports software design, implementation approaches, technical feasibility, and maintainability.
- The Security/AI Architect supports security, privacy, accessibility, data protection, and responsible AI design.
- Product IT/AI Leads support product-specific technical discovery, design, documentation, and coordination.
- Shared capabilities and cross-product integrations require appropriate architectural coordination and review.
- Portfolio leadership evaluates architectural findings alongside stakeholder evidence, risks, financial considerations, and capacity during stage-gate decisions.

### Governance Boundaries

- Institutional data access must be authorized by the appropriate University data owners.
- Changes to existing University systems and official information resources require appropriate institutional authorization.
- Security, accessibility, privacy, and data protection should be considered throughout discovery, design, development, and operation.
- AI-assisted functionality should have clearly defined purposes, evaluation requirements, decision boundaries, and appropriate human oversight.
- Prototypes should use synthetic or approved public data unless access to protected information has been explicitly authorized.
- Significant architectural decisions and risks should be documented and reviewed before implementation commitments.
- Course-level approval does not constitute institutional authorization for production deployment or operational use.

### Key Architectural Principles

The architecture follows ten key architectural principles:

1. Privacy by Design
2. Data Minimization
3. Least Privilege Access
4. Single Source of Truth
5. Appropriate and Proportionate Architecture
6. User Experience Separation
7. Compliance by Design
8. Evidence-Based Shared Capabilities
9. Controlled Data Access
10. Maintainability and Change Management

These principles establish common design expectations without requiring identical implementations across products.

A modular monolith remains a potential implementation pattern under Appropriate and Proportionate Architecture.

For detailed architectural principles, see [Key Architecture Principles](principles.md).

For detailed security, privacy, accessibility, and responsible AI expectations, see [Security & Governance](security-governance.md).

## 6. Architecture Evolution and Documentation

The architecture should evolve as teams validate their products, evaluate alternative solutions, identify data requirements, and establish technical feasibility.

Changes to the portfolio may include:

- Introduction of new or replacement products.
- Refinement of product boundaries and functionality.
- Retirement of products that no longer justify continued investment.
- Changes to proposed data requirements and integrations.
- Shifts between newly developed software and improvements to existing institutional resources.
- Introduction, modification, or retirement of shared technical capabilities.
- Reassessment of the suitability of the overall architectural approach.

Significant architectural changes should be supported by documented evidence, technical rationale, risk assessment, and appropriate review.

Architecture documentation should remain aligned with the Portfolio Strategy Brief, portfolio roadmap, product-specific deliverables, and established governance requirements.

### Architecture Documentation

| Document | Purpose |
|---|---|
| [Architecture Overview](overview.md) | Portfolio-level architectural direction, logical architecture, and reference implementation patterns. |
| [Key Architecture Principles](principles.md) | Architectural principles and design expectations. |
| [Product Architecture](products.md) | Product-specific boundaries, technical considerations, dependencies, and validation priorities. |
| [Shared Capabilities](shared-capabilities.md) | Potentially reusable technical capabilities and associated responsibilities. |
| [Data Architecture](data-architecture.md) | Data organization, ownership, classification, access, quality, and lifecycle management. |
| [Security & Governance](security-governance.md) | Security, privacy, accessibility, responsible AI, and governance requirements. |

Significant architectural decisions, revisions, and supporting documentation should be maintained in GitHub to support traceability, collaboration, change management, and continuity between development cohorts.

Documentation associated with retired products should be preserved where appropriate and clearly distinguished from active architectural requirements.

## 7. Current Status and Next Steps

**Architecture Stage:** Fall 2026 Final Handoff - Continued Validation and Portfolio Transition

The Fall 2026 development cycle established common architectural and governance expectations, identified potential product-specific technical approaches, and exposed limitations in several proposed solutions.

The final product directions do not establish a requirement for a common application backend, shared database infrastructure, or uniform technical implementation.

### Next-Cohort Architectural Priorities

| Product or Area | Priority |
|---|---|
| Parking | Validate stakeholder value, occupancy-detection feasibility, data quality, environmental reliability, infrastructure requirements, integrations, and applicable safeguards before committing to a technical implementation. |
| Grading | Following approval of the Stop/Replace recommendation, preserve architectural findings and remove unjustified active technical dependencies. |
| Campus Aid Compass | Prioritize staff review and comparative evaluation of existing and improved institutional guidance. Avoid introducing unnecessary software or data integrations. |
| Replacement Product | Establish independent product boundaries, information requirements, implementation alternatives, and technical feasibility through discovery. |
| Shared Architecture | Determine whether validated product requirements justify shared application infrastructure, reusable technical services, or common data structures. |
| Governance | Maintain common security, privacy, accessibility, and responsible AI expectations while refining product-specific requirements. |
| Operational Sustainability | Establish accountable ownership, maintenance responsibilities, institutional authorization, and lifecycle requirements before operational implementation. |

### Pending Architectural Decisions

- Validated product functionality, boundaries, and technical requirements.
- Selection of a replacement product following the established portfolio prioritization process.
- Appropriate implementation approaches for continuing and newly selected products.
- Validation of data sources, ownership, quality, and integration feasibility.
- Whether a modular monolith or another architectural approach is appropriate for newly developed software.
- Whether shared technical capabilities or database infrastructure are justified.
- Selection of implementation technologies where required.
- Technical design review with product IT/AI Leads and relevant architects.
- Evaluation and refinement of product-specific security, privacy, accessibility, and responsible AI requirements.
- Operational ownership, maintenance, and lifecycle requirements.

The next cohort should review the architecture documentation alongside the final portfolio and product deliverables before establishing new technical commitments.

Architectural decisions should support the portfolio's strategic direction: solve validated stakeholder problems, favor simpler effective solutions, invest in evidence, and scale only where sustainable value is demonstrated.

**Important:** This document establishes a proposed architectural framework and reference implementation patterns. It does not constitute an approved production architecture, implementation specification, integration authorization, or commitment to a particular technology.
