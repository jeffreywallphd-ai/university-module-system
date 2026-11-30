# University Module System — Product Modules

## 1. Purpose and Current Status

This document outlines preliminary product concepts and potential architectural considerations for the University Module System.

The information is intended to support architectural planning, collaboration, and technical discovery, and solution validation as product teams refine their proposed solutions and complete their prototypes.

**Status: Preliminary - Solution Validation and Prototyping**

The product descriptions reflect the latest available discovery findings, product roadmaps, and proposed solution approaches as of November 30, 2026. 

- Product scope and proposed functionality have become more defined through continued discovery but are not finalized. 
- Proposed functionality, integrations, and technical approaches remain subject to prototype evaluation, feasibility assessment, and institutional approval.
- Products may involve standalone software, enhancements to existing University systems, business process improvements, or a combination of these approaches.
- No specific technology, integration, data source, or production capability should be considered approved solely because it appears in this document.

The architecture is intended to support the products as they evolve rather than restrict teams to their initial concepts or require unnecessary software development.

For additional context, see the [Architecture Overview](overview.md) and [Key Architecture Principles](principles.md).

## 2. Current Product Overiview

The University Module System currently supports three product initiatives:

| Product | Current Focus | Status |
|---|---|---|
| Parking | Parking availability, occupancy detection, and reduction of parking search difficulties | Solution validation and prototyping |
| Grading | Grading workflow optimization, rubric-based assessment, and potential AI-assisted functionality | Solution validation and prototyping |
| Campus Aid Compass | Financial aid information clarity, next-action visibility, and workflow improvements | Solution validation and prototyping |

The current product directions reflect continued discovery and refinement of the earlier portfolio concepts.

The Grading and Financial Aid teams are evaluating improvements to existing institutional systems and processes before committing to standalone software development. The Parking team is evaluating a technology-supported approach to improving parking availability information.

The broader College Applications concept is outside the current Financial Aid solution scope but may be reconsidered through future portfolio discovery.

The term "product module" refers to a product's logical area of responsibility within the portfolio and does not necessarily imply a separately developed or deployed software component.

## 3. Product 1: Parking

**Status:** Solution validation and prototyping - technical feasibility and final functionality pending further evaluation.

### Current Purpose

- Reduce the time and effort associated with locating available parking.
- Improve access to reliable parking availability, location, and restriction information.
- Reduce unnecessary driving associated with searching for parking.
- Support more informed use of existing parking capacity.

### Proposed Functionality

- Display parking locations and relevant parking information through an interactive interface.
- Provide parking occupancy or availability information where reliable data can be obtained.
- Support parking lot selection based on relevant user needs and parking restrictions.
- Evaluate camera0based and AI-supported detection of vehicles and usable parking spaces.
- Present relevant occupancy or utilization information where supported by available data.
- Evaluate integration with existing parking systems or services where justified. 

### Preliminary Architectural Considerations

- The proposed occupancy-detection approach may require image or video collection, computer vision processing, and delivery of processed occupancy information to a user-facing interface.
- Occupancy data accuracy, update frequency, reliability, and availability will influence the technical design.
- Environmental conditions, including snow, poor weather, shadows, obstructed views, and irregular parking, may affect detection performance.
- The system should distinguish between unoccupied parking spaces and spaces that are genuinely usable.
- Lot-level occupancy information may be an appropriate alternative if individual-space detection is not sufficiently reliable or feasible.
- Camera placement, infrastructure requirements, connectivity, processing resources, maintenance, and associated costs require evaluation.
- Camera-based data collection should follow data-minimization principles and avoid collecting personally identifying information unless necessary and appropriately authorized.
- Publicly available parking information may not require authentication. Restricted administrative functionality or protected records would require appropriate authorization.
- Integration with existing University parking systems or third-party services would require feasibility, security, and authorization review.

### Questions for Continued Discovery and Validation
- What level of occupancy information provides sufficient value to users?
- How accurately can available and usable parking spaces be identified under varying environmental conditions?
- What update frequency is necessary to provide useful parking information?
- How should inaccurate, unavailable, or outdated occupancy information be communicated?
- What infrastructure, data access, and institutional approvals would be required?
- Can the proposed solution operate without collecting or retaining personally identifying information?
- WHich proposed integrations are necessary, feasible, and cost-effective?

The final technical approach should be determined through prototype evaluation and further validation of detection accuracy, infrastructure requirements, operational feasibility, and user value.

## 4. Product 2: Grading

**Status:** Solution validation and prototyping - workflow improvements and potential technical assistance under evaluation.

### Current Purpose

- Reduce the time and effort associated with grading.
- Improve the efficiency and consistency of rubric-based assessment workflows.
- Support clearer assessment criteria and feedback where appropriate.
- Evaluate opportunities to improve existing grading processes before introducing additional software. 

### Proposed Functionality

- Improve the use of existing Canvas grading and rubric capabilities.
- Support rubric templates, faculty guidance, and more efficient grading workflows.
- Initially focus on rubric-based assignments, such as essays and reports.
- Evaluate lightweight technical solutions for validated workflow gaps.
- Explore bounded AI-assisted functionality for repetitive or time-intensive tasks where appropriate.
- Evaluate handwritten-work digitization as a potential supporting capability.

### Preliminary Architectural Considerations

- Existing Canvas capabilities should be evaluated before introducing standalone software or additional integrations.
- Process improvements, templates, and faculty guidance may address some identified needs without requiring new software development.
- Any additional software should address validated workflow gaps and avoid duplicating existing institutional capabilities.
- Integration with Canvas or other University systems would require appropriate access, feasibility assessment, and institutional authorization.
- Student submissions, grades, and associated feedback may contain protected or sensitive information and must be handled accordingly.
- Any AI-assisted functionality must be evaluated for accuracy, consistency, fairness, reliability, and appropriate handling of student information.
- Instructors must retain authority over final grading decisions.
- External AI services introduce additional data-use, privacy, security, and governance considerations.
- Authentication, authorization, auditing, and other shared capabilities should be evaluated based on the functionality ultimately selected.

### Questions for Continued Discovery and Validation

- Which activities contribute most significantly to grading time and effort?
- Which identified difficulties can be addressed through existing Canvas capabilities or process improvements?
- What validated workflow gaps would justify additional software development?
- Which tasks, if any, are appropriate for AI-assisted functionality?
- What student information would proposed functionality require?
- How would the accuracy and consistency of AI-generated outputs be evaluated?
- How would proposed solutions affect instructor workload, review requirements, and grading authority?

The final solution may involve improvements to existing workflows, lightweight supporting tools, or additional technical functionality. A standalone grading platform or autonomous grading system should not be assumed. 

## 5. Product 3: Campus Aid Compass

**Status:** Solution validation and prototyping - initial financial aid workflow and alternative approaches under evaluation.

### Current Purpose

- Improve students' ability to locate, understand, and act on relevant financial aid information.
- Reduce uncertainty regarding required actions and financial aid processes.
- Improve access to accurate and authoritative financial aid guidance.
- Evaluate opportunities to improve existing institutional resources before introducing additional software.

### Proposed Functionality

- Improve the clarity, organization, and accessibility of official financial aid guidance.
- Initially focus on federal loan acceptance workflow, including guidance associated with the Direct Loan Request Form.
- Help students identify relevant next actions and associated resources.
- Evaluate opportunities to improve next-action visibility through existing institutional platforms.
- Provide appropriate pathways to Financial Aid staff for individualized or complex questions.
- Evaluate a distinct guided-workflow solution if improvements to existing resources and systems are insufficient.
- Consider automated assistance fore straightforward, recurring questions only if justified by validated needs and appropriate governance.

### Preliminary Architectural Considerations

- Improvements to official guidance and existing institutional platforms should be evaluated before introducing a standalone financial aid application.
- Information sources must be authoritative, accurate, accessible, and appropriately maintained.
- Content ownership, review responsibilities, update procedures, and correction processes should be established in coordination with authorized University personnel.
- Publicly available guidance may not require authentication or access to protected student information.
- Personalized next-action information may require authentication, authorization, and access to protected institutional records.
- Integration with existing financial aid or student information systems would require appropriate feasibility, security, and institutional authorization review.
- Any automated assistance must use appropriately governed information sources and support escalation to qualified personnel when necessary.
- Automated eligibility determinations, financial aid award decisions, and actual financial aid transactions are outside the current proposed scope.

### Questions for Continued Discovery and Validation

- What aspects of existing financial aid guidance contribute to student confusion or incomplete action?
- Can improvements to official guidance adequately address the identified problem?
- Can existing institutional platforms provide sufficient next-action visibility?
- Who is responsible for maintaining and validating financial aid content?
- What validated needs would justify a distinct guided-workflow solution?
- Would any proposed functionality require access to protect student information?
- How should individualized, uncertain, or complex questions be escalated to Financial Aid staff?

The final solution should be based on demonstrated student needs, institutional capabilities, information accuracy, and implementation feasibility. A standalone application or personalized financial aid automation should not be assumed.

## 6. Shared Architectural Expectations

While product functionality and implementation may differ, the University Module System establishes common architectural and governance expectations.

### Module Responsibilities

- Each product should maintain clear responsibility for its own business rules, workflows, and functionality.
- Product teams should identify potential dependencies on existing institutional systems, shared capabilities, or other products.
- Changes affecting shared interfaces, components, or institutional integrations should be coordinated appropriately.
- Product boundaries should reflect validated requirements rather than assumptions that every product requires a dedicated software module.

### Shared Capabilities

- Teams should evaluate opportunities to reuse authentication, authorization, notifications, auditing, analytics, and integration functionality where applicable.
- Existing institutional capabilities should be considered before developing new shared components.
- Shared components should be introduced when they provide meaningful value across products and are supported by validated requirements.
- Product-specific functionality should remain within the responsible product unless there is a justified reason to share it.
- Common governance expectations do not necessarily require common software infrastructure. 

See [Shared Capabilities](shared-capabilities.md).

### Data Access and Protection

- Teams should identify proposed information sources, ownership, sensitivity, access requirements, and data quality considerations.
- Data collection and retention should be limited to information necessary for validated product functionality.
- Protected institutional data must not be accessed without appropriate authorization.
- Prototypes should use synthetic or approved public data unless other access has been explicitly authorized.
- Cross-product access should use controlled interfaces rather than unrestricted access to unrelated data.

See [Data Architecture](data-architecture.md).

### Security, Accessibility, and AI Governance

- Security, accessibility, privacy, and responsible AI considerations should be included in solution validation and prototype evaluation.
- Teams should document significant risks, limitations, and unresolved requirements.
- AI-assisted functionality should have clearly defined purposes, decision boundaries, evaluation requirements, and appropriate human oversight.
- Appropriate reviews should occur before introducing protected information, sensitive operations, external integrations, or AI services.
- Governance requirements apply to both newly developed software and proposed enhancements to existing systems or processes.

See [Security & Governance](security-governance.md).

## 7. Product Discovery and Architectural Validation

The product teams remain responsible for discovering and validating their proposed solutions.

As discovery and prototyping progresses, each team should clarify:

- **Problem and Users:** The validated problem, target users, and intended value.
- **Product Scope:** Proposed functionality, priorities, exclusions, and remaining assumptions.
- **Solution Approach:** Whether the proposed solution involves existing-system improvements, process changes, new software, or a combination of approaches.
- **Technical Feasibility:** Potential implementation approaches, resource requirements, and limitations.
- **Data Requirements:** Necessary information, data sources, ownership, quality requirements, and access restrictions.
- **Shared Dependencies:** Capabilities, institutional systems, or interfaces that may require coordination.
- **Security and Accessibility:** Relevant safeguards, user permissions, accessibility requirements, and AI governance considerations.
- **Evidence and Risks:** Findings from discovery, prototypes, testing, and unresolved assumptions.

Prototype evaluation should distinguish between demonstrated functionality, simulated functionality, proposed future capabilities, and unresolved technical requirements. 

Architectural decisions should be based on emerging evidence rather than assumptions from the initial product descriptions or prototype demonstrations alone.

## 8. Managing Changes to Product Concepts

Product discovery and prototype evaluation may identify substantial changes to initial assumptions, requirements, and functionality.

### Expected Changes

- Product names, target users, or problem definitions may change.
- Features may be added, removed, or reprioritized.
- Proposed integrations or data requirements may prove unnecessary or infeasible.
- Technical approaches may change based on prototype results, institutional capabilities, and available resources.
- Shared capabilities may be revised as cross-product requirements become clearer.
- Products may shift between new software development, improvements to existing systems, and business process changes.

### Documentation and Coordination

- Product teams should document meaningful changes to their scope and technical requirements.
- Changes affecting shared services, institutional integrations, data access, or other products should be communicated to the appropriate IT leadership personnel.
- Significant architectural decisions should be reviewed for compatibility, security, accessibility, maintainability, feasibility, and cost.
- This document should be updated to reflect validated information and distinguish confirmed requirements from remaining assumptions.

### Architectural Flexibility

- The University Module System should accommodate reasonable product changes without unnecessary redesign.
- Shared architectural standards should support product teams rather than dictate unvalidated product features or implementation approaches.
- Decisions with significant cross-product or institutional impacts should receive additional coordination and review.
- Architectural complexity should remain proportional to validated product requirements.

## 9. Ownership and Coordination

**Product Teams and IT/AI Leads**

- Own product discovery, product concept documentation, proposed functionality, and product-specific technical decisions.
- Validate assumptions and document emerging requirements.
- Identify dependencies, implementation constraints, and architectural risks.
- Document prototype functionality, testing results, limitations, and outstanding technical decisions.

**CTO/CIO**

- Coordinates the overall architectural direction and cross-product dependencies.
- Supports alignment between emerging product requirements, institutional capabilities, and shared services.
- Reviews significant changes affecting the common architecture.
- Ensures architectural documentation reflects the current product directions and validated requirements.

**Security/AI Architect**

- Advises on security, privacy, accessibility, and responsible AI considerations.
- Identifies risks associated with proposed integrations, sensitive information, AI functionality, and shared components.
- Supports architectural reviews and prototype evaluation as requirements evolve.

**University Data Owners and Authorized Personnel**

- Retain authority over protected institutional information and required approvals.
- Must authorize institutional data access and usage where applicable.
- Provide appropriate oversight of institutional systems, official information sources, and associated business processes. 

## 10. Current Status and Next Steps

**Overall Status:** Preliminary product architecture — solution validation and final sprint prototyping.

**Current Priorities:**

- Support product teams as they complete and evaluate their prototypes.
- Identify demonstrated functionality and distinguish it from proposed future capabilities.
- Evaluate the feasibility of proposed technical approaches and use of existing institutional systems.
- Clarify data availability, integration requirements, security considerations, accessibility findings, and implementation constraints.
- Identify justified shared capabilities and architectural dependencies.
- Prepare architecture documentation and outstanding technical decisions for the next development cohort. 

**Pending Decisions:**

- Finalized product scope, prioritized functionality, and implementation approach.
- Validated user roles, workflows, and technical requirements.
- Required data sources, access permissions, and integrations.
- Product-specific technical designs and implementation technologies.
- Whether the existing proposed system architecture remains appropriate for the selected solution approaches.
- Shared-service dependencies and development responsibilities.
- Security, accessibility, and AI governance requirements arising from validated functionality.
- Outstanding risks, evidence gaps, and requirements for further development or institutional approval.

Following completion of the final sprint, this document should be reviewed alongside the final prototypes, product documentation, and available evaluation results. Related architecture documents should then be updated to reflect the validated product directions and remaining technical decisions. 

**Important:** This document remains a working architectural reference rather than an approved implementation specification. Completion of a prototype does not establish production readiness, institutional authorization, or technical feasibility at scale. 
