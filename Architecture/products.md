# University Module System — Product Modules

## 1. Purpose and Current Status

This document outlines the current product directions, architectural considerations, technical requirements, and outstanding validation needs for the University Product Portfolio.

The information is intended to support architectural planning, cross-functional collaboration, technical discovery, solution validation, and continuity between development cohorts.

**Status: Fall 2025 Final Handoff - Continued Validation and Portfolio Transition**

The product descriptions reflect the final Fall 2026 product deliverable, discovery findings, prototype evaluations, and portfolio roadmap as of December 10, 2026.

- Product directions reflect the evidence available at the conclusion of the Fall 2026 development cycle.
- Demonstrated prototype functionality should be distinguished from simulated functionality, proposed capabilities, and validated production requirements.
- Proposed functionality, integrations, and technical approaches remain subject to prototype evaluation, feasibility assessment, and institutional approval.
- Products may involve standalone software, enhancements to existing University systems, business process improvements, or a combination of these approaches.
- Products may be narrowed, redirected, retired, or replaced, when evidence does not support continued investment.
- No specific technology, integration, data source, or production capability should be considered approved solely because it appears in this document.

The architecture is intended to support the products as they evolve rather than restrict teams to their initial concepts or require unnecessary software development, or impose unjustified shared infrastructure. 

For additional context, see the [Architecture Overview](overview.md) and [Key Architecture Principles](principles.md).

## 2. Current Product Overiview

The University Module System currently supports three product initiatives:

| Product | Current Focus | Recommended Status |
|---|---|---|
| Parking | Parking availability, occupancy detection, and reduction of parking search difficulties | Continue focused stakeholder and technical validation |
| Grading | Grading workflow optimization, rubric-based assessment, and potential AI-assisted functionality | Stop/Replace - preserve existing artifacts and findings |
| Campus Aid Compass | Financial aid information clarity and federal loan acceptance workflow improvements | Continue bounded discovery and comparison of existing and improved guidance |

The Parking product may require additional software and supporting infrastructure if technical feasibility and stakeholder value are established.

Campus Aid Compass should prioritize improvements to existing institutional resources before introducing additional software or integrations.

The current Grading product is recommended for retirement. Its documentation and technical findings should remain available for reference, but it should not be treated as an active development dependency.

The broader College Applications concept remains outside the current Financial Aid solution scope but may be reconsidered through future portfolio discovery.

Replacement products should be evaluated through the portfolio's established concept-screening and prioritization processes. Their architectural requirements should be determined through discovery rather than inherited from the retired product.

## 3. Product 1: Parking

**Status:** Continue focused validation - interactive map partially demonstrated; occupancy-detection technology, live integration, and operational feasibility remain unvalidated.

### Current Purpose

- Reduce the time and effort associated with locating available parking.
- Improve access to reliable parking availability, location, and restriction information.
- Reduce unnecessary driving associated with searching for parking.
- Support more informed use of existing parking capacity.

### Prototype Findings and Proposed Functionality

The Fall 2026 prototype partially demonstrated an interactive approach to presenting campus parking information. Discovery supports parking search difficulties as a meaningful stakeholder concern. However, the proposed technical approach for obtaining reliable, current parking availability information requires additional validation.

The following functionality remains under consideration: 

- Display parking locations and relevant parking information through an interactive interface.
- Provide parking occupancy or availability information where reliable data can be obtained.
- Support parking lot selection based on relevant user needs, permit eligibility, and parking restrictions.
- Evaluate camera-based and AI-supported detection of vehicles and usable parking spaces.
- Present relevant occupancy or utilization information where supported by available data.
- Evaluate integration with existing parking systems or services where justified.

Live occupancy detection, permit-aware recommendations, and institutional system integrations should not be considered validated production capabilities.

### Architectural Considerations

- The proposed occupancy-detection approach may require image or video collection, computer vision processing, and delivery of processed occupancy information to a user-facing interface.
- Camera-based and AI-supported approaches should be evaluated before committing to supporting infrastructure or integration development.
- Occupancy data accuracy, update frequency, reliability, and availability will influence the technical design.
- Environmental conditions, including snow, poor weather, shadows, obstructed views, and irregular parking, may affect detection performance.
- The system should distinguish between unoccupied parking spaces and spaces that are genuinely usable.
- Lot-level occupancy information may be an appropriate alternative if individual-space detection is not sufficiently reliable or feasible.
- Camera placement, infrastructure requirements, connectivity, processing resources, maintenance, and associated costs require evaluation.
- Camera-based data collection should follow data-minimization principles and avoid collecting personally identifying information unless necessary and appropriately authorized.
- Information presented to users should distinguish current, estimated, outdated, and unavailable occupancy information as applicable.
- Publicly available parking information may not require authentication. Restricted administrative functionality or protected records would require appropriate authorization.
- Integration with existing University parking systems or third-party services would require feasibility, security, and authorization review.
- User-facing functionality should account for accessibility, information accuracy, and appropriate driver and pedestrian safety concerns.

### Priorities for Continued Discovery and Validation
- Conduct representative stakeholder testing to determine whether the proposed interface improves parking decisions and reduces search friction.
- Determine what level of occupancy information provides sufficient value to users.
- Evaluate camera and AI detection accuracy under representative environmental conditions, including winter weather.
- Determine what update frequency is necessary to provide useful parking information.
- Evaluate how inaccurate unavailable, or outdated occupancy information should be communicated.
- Determine whether permit information and existing parking system integrations are necessary to support validated user needs.
- Identify required infrastructure, data access, institutional approvals, and operational ownership.
- Evaluate whether the proposed solution can operate without collecting or retaining personally identifying information.
- Conduct applicable privacy, security, accessibility, and safety reviews before introducing new technologies into an operational environment.
- Evaluate whether demonstrated stakeholder and operational benefits justify implementation and ongoing maintenance costs.

The final technical approach should be determined through stakeholder testing and further validation of detection accuracy, infrastructure requirements, operational feasibility, risks, and user value. Additional technology should not be introduced where simpler approaches provide sufficient benefit.

## 4. Product 2: Grading

**Status:** Recommended Stop/Replace - current development direction should be discontinued and existing artifacts preserved.

### Original Purpose

- Reduce the time and effort associated with grading.
- Improve the efficiency and consistency of rubric-based assessment workflows.
- Support clearer assessment criteria and feedback where appropriate.
- Evaluate opportunities to improve existing grading processes before introducing additional software. 

### Final Findings and Architectural Implications

Discovery supports concerns regarding grading workload and timely feedback. However, Fall 2026 solution evaluation and prototyping identified material limitations associated with the proposed technical approach.

These include:

- Technical feasibility and reliability of handwritten-work digitization.
- Accuracy and consistency requirements for AI-assisted grading functionality.
- Access to and appropriate handling of student submissions and other protected information.
- Integration requirements and limitations associated with existing institutional systems.
- Uncertainty regarding the incremental value of additional software relative to existing Canvas capabilities and process improvements.
- Insufficient justification for continued development investment under the current product direction.

The identified stakeholder problem remains relevant, but the available evidence does not sufficiently support continued development of the current product.

### Retained Architectural Considerations

The following considerations should be preserved for potential future grading-related initiatives and other products with similar requirements:

- Existing Canvas capabilities should be evaluated before introducing standalone software or additional integrations.
- Process improvements, templates, and faculty guidance may address some identified needs without requiring new software development.
- Additional software should address validated workflow gaps and avoid duplicating existing institutional capabilities.
- Integration with Canvas or other University systems requires appropriate access, feasibility assessment, and institutional authorization.
- Student submissions, grades, and associated feedback may contain protected or sensitive information and must be handled accordingly.
- AI-assisted functionality requires evaluation for accuracy, consistency, fairness, reliability, and appropriate handling of student information.
- Instructors must retain authority over final grading decisions.
- External AI services introduce additional data-use, privacy, security, and governance considerations.
- Authentication, authorization, auditing, and other shared capabilities should be evaluated based on validated functionality.

### Archival and Reconsideration

Following approval of the Stop/Replace recommendation:

- Preserve product documentation, discovery findings, prototypes, evaluation results, and technical decision records.
- Document unresolved technical requirements and reasons for discontinuing the current product direction.
- Retain applicable security, privacy, accessibility, and responsible AI requirements for future reference.
- Remove retired product requirements from active development plans and shared-capability priorities unless independently justified by other products.
- Ensure retained artifacts remain subject to appropriate information access and retention requirements.

The Grading product should only be reconsidered if materially stronger evidence supports a bounded stakeholder problem, a feasible solution, appropriate safeguards, and a credible implementation and lifecycle case.

A replacement product should undergo independent architectural discovery. It should not be assumed to inherit the Grading product's functionality, integrations, data requirements, or technical dependencies.

## 5. Product 3: Campus Aid Compass

**Status:** Continue bounded discovery and solution validation - staff review and comparative evaluation of existing and improved guidance remain necessary.

### Current Purpose

- Improve students' ability to locate, understand, and act on relevant financial aid information.
- Reduce uncertainty regarding required actions and financial aid processes.
- Improve access to accurate and authoritative financial aid guidance.
- Evaluate opportunities to improve existing institutional resources before introducing additional software.

### Prototype Findings and Alternative Approaches

The Fall 2026 product direction focused on the federal loan acceptance workflow, including guidance associated with the Direct Loan Request Form.

The prototype demonstrated a potential approach to improving the organization and presentation of official financial aid guidance. However, its effectiveness relative to the existing workflow has not been established though comparative stakeholder testing.

Continued validation should prioritize:

- **A0 — Existing Approach:** Evaluate the effectiveness of current institutional guidance and identify specific opportunities for improvement.
- **A1 — Improved Website Guidance:** Evaluate improvements to the clarity, organization, accessibility, and next-action visibility of official financial aid information.

Broacher technical solutions should remain deferred unless the simpler alternatives prove insufficient to address a validated stakeholder need.

### Proposed Functionality

- Improve the clarity, organization, and accessibility of official financial aid guidance.
- Help students identify relevant next actions and associated resources.
- Provide clear pathways to Financial Aid staff for individualized or complex questions.
- Evaluate improvements to next-action visibility through existing institutional resources where justified.
- Evaluate additional guided-workflow or automated assistance only existing and improved guidance cannot sufficiently address validated needs.

Personalized financial aid functionality, access to protected student records, and additional institutional system integrations should not be assumed to be necessary.

### Architectural Considerations

- Improvements to official guidance and existing institutional platforms should be evaluated before introducing a standalone financial aid application.
- Information sources must be authoritative, accurate, accessible, and appropriately maintained.
- Proposed guidance should be reviewed by authorized Financial Aid personnel before operational use.
- Content ownership, review responsibilities, update procedures, and correction processes should be established in coordination with authorized University personnel.
- Publicly available guidance may not require authentication or access to protected student information.
- Additional authentication or access-control infrastructure should only be introduces where justified by validated functionality.
- Personalized next-action information, if reconsidered, may require authentication, authorization, and access to protected institutional records.
- Integration with existing financial aid or student information systems would require appropriate feasibility, security, and institutional authorization review.
- Any future automated assistance must use appropriately governed information sources and support escalation to qualified personnel when necessary.
- Automated eligibility determinations, financial aid award decisions, and actual financial aid transactions are outside the current proposed scope.

### Priorities for Continued Discovery and Validation

- Obtain Financial Aid staff review of the selected workflow and proposed guidance.
- Determine whether federal loan acceptance represents a sufficiently significant stakeholder problem to justify continued investment.
- Compare A0 and A1 through representative stakeholder testing using equivalent tasks and appropriate success measures.
- Evaluate information accuracy, accessibility, task completion, student understanding, and time required to identify next actions.
- Identify whether improvements to existing institutional resources sufficiently address the validated problem.
- Establish responsibility for maintaining, reviewing, and updating financial aid content.
- Evaluate implementation and ongoing maintenance requirements for any recommended improvements.
- Determine whether remaining workflow gaps justify additional technical functionality or whether the product should pivot to another validated opportunity.

The final solution should be based on demonstrated student needs, institutional capabilities, information accuracy, and implementation feasibility. A standalone application, AI assistant, or personalized financial aid automation should not be assumed.

## 6. Shared Architectural Expectations

While product functionality and implementation may differ, the University Product Portfolio establishes common architectural and governance expectations.

### Product Responsibilities

- Each product should maintain clear responsibility for its own business rules, workflows, and functionality.
- Product teams should identify potential dependencies on existing institutional systems, shared capabilities, or other products.
- Changes affecting shared interfaces, components, or institutional integrations should be coordinated appropriately.
- Product boundaries should reflect validated requirements rather than assumptions that every product requires a dedicated software module.
- Requirements associated with retired products should not remain active architectural dependencies unless independently justified.

### Shared Capabilities

- Teams should evaluate opportunities to reuse authentication, authorization, notifications, auditing, analytics, and integration functionality where applicable.
- Existing institutional capabilities should be considered before developing new shared components.
- Shared components should be introduced when they provide meaningful value across products and are supported by validated requirements.
- Product-specific functionality should remain within the responsible product unless there is a justified reason to share it.
- Common governance expectations do not necessarily require common software infrastructure.
- Shared-capability requirements should be reassessed when products are introduced, redirected, retired, or replaced.
- Technical synergy should not be pursued where it introduces unnecessary complexity, cost, or dependencies.

See [Shared Capabilities](shared-capabilities.md).

### Data Access and Protection

- Teams should identify proposed information sources, ownership, sensitivity, access requirements, and data quality considerations.
- Data collection and retention should be limited to information necessary for validated product functionality.
- Protected institutional data must not be accessed without appropriate authorization.
- Prototypes should use synthetic or approved public data unless other access has been explicitly authorized.
- Cross-product access should use controlled interfaces rather than unrestricted access to unrelated data.
- Retired product artifacts and associated information should remain subject to applicable access, retention, and disposal requirements.

See [Data Architecture](data-architecture.md).

### Security, Accessibility, and AI Governance

- Security, accessibility, privacy, and responsible AI considerations should be included throughout discovery, solution validation, and prototype evaluation.
- Teams should document significant risks, limitations, and unresolved requirements.
- AI-assisted functionality should have clearly defined purposes, decision boundaries, evaluation requirements, and appropriate human oversight.
- Appropriate reviews should occur before introducing protected information, sensitive operations, external integrations, or AI services.
- Governance requirements apply to both newly developed software and proposed enhancements to existing systems or processes.
- Product-specific safeguards should reflect the actual risks and requirements od the selected solution.

See [Security & Governance](security-governance.md).

## 7. Product Discovery and Architectural Validation

The product teams remain responsible for discovering and validating their proposed solutions. Continuing and newly introduced products should establish technical requirements through evidence rather than assumptions from previous development cycles.

During discovery, solution validation, and prototyping, each team should clarify:

- **Problem and Users:** The validated problem, target users, and intended value.
- **Product Scope:** Proposed functionality, priorities, exclusions, and remaining assumptions.
- **Solution Approach:** Whether the proposed solution involves existing-system improvements, process changes, new software, or a combination of approaches.
- **Alternative Evaluation:** Whether simpler approaches or existing institutional capabilities can sufficiently address the validated problem.
- **Technical Feasibility:** Potential implementation approaches, resource requirements, environmental or operational constraints, and limitations.
- **Data Requirements:** Necessary information, data sources, ownership, quality requirements, and access restrictions.
- **Shared Dependencies:** Capabilities, institutional systems, or interfaces that may require coordination.
- **Security and Accessibility:** Relevant safeguards, user permissions, accessibility requirements, and AI governance considerations.
- **Evidence and Risks:** Findings from discovery, prototypes, testing, and unresolved assumptions.
- **Operational Sustainability:** Implementation resources, maintenance requirements, accountable ownership, and lifecycle costs.

Prototype evaluation should distinguish between demonstrated functionality, simulated functionality, proposed future capabilities, and unresolved technical requirements. 

Architectural decisions should be based on emerging evidence rather than assumptions from the initial product descriptions or prototype demonstrations alone.

Technical feasibility does not independently establish stakeholder value or justify implementation. Architectural findings should inform portfolio stage-gate reviews alongside customer evidence, financial assessments, and applicable governance considerations.

## 8. Managing Changes to Product Concepts

Product discovery and prototype evaluation may identify substantial changes to initial assumptions, requirements, and functionality.

### Expected Changes

- Product names, target users, or problem definitions may change.
- Features may be added, removed, or reprioritized.
- Proposed integrations or data requirements may prove unnecessary or infeasible.
- Technical approaches may change based on prototype results, institutional capabilities, and available resources.
- Shared capabilities may be revised as cross-product requirements become clearer.
- Products may shift between new software development, improvements to existing systems, and business process changes.
- Products may be narrowed, paused, retired, or replaced when continued investment is not supported by evidence.

### Documentation and Coordination

- Product teams should document meaningful changes to their scope and technical requirements.
- Changes affecting shared services, institutional integrations, data access, or other products should be communicated to the appropriate IT leadership personnel.
- Significant architectural decisions should be reviewed for compatibility, security, accessibility, maintainability, feasibility, and cost.
- This document should be updated to reflect validated information and distinguish confirmed requirements from remaining assumptions.
- Retired product requirements should be clearly distinguished from active architectural requirements.
- Relevant architectural findings and decision records should be preserved when products are discontinued.
- New products should undergo appropriate discovery and architectural review before establishing implementation commitments.

### Architectural Flexibility

- The portfolio architecture should accommodate reasonable product changes without unnecessary redesign.
- Shared architectural standards should support product teams rather than dictate unvalidated product features or implementation approaches.
- Decisions with significant cross-product or institutional impacts should receive additional coordination and review.
- Architectural complexity should remain proportional to validated product requirements.
- The appropriateness of the overall architecture should be reassessed as the portfolio composition and selected solution approaches change.

## 9. Ownership and Coordination

**Product Teams and IT/AI Leads**

- Own product discovery, product concept documentation, proposed functionality, and product-specific technical decisions within established governance boundaries.
- Validate assumptions and document emerging requirements.
- Identify dependencies, implementation constraints, and architectural risks.
- Document prototype functionality, testing results, limitations, and outstanding technical decisions.
- Maintain appropriate product documentation for continuation, transition, or archival.

**CTO/CIO**

- Coordinates the overall architectural direction and cross-product dependencies.
- Supports alignment between emerging product requirements, institutional capabilities, and shared services.
- Reviews significant changes affecting the common architecture.
- Ensures architectural documentation reflects the current product directions and validated requirements.
- Supports portfolio continuation, retirement, replacement, and funding decisions through technical feasibility and architectural assessments.

**Security/AI Architect**

- Advises on security, privacy, accessibility, and responsible AI considerations.
- Identifies risks associated with proposed integrations, sensitive information, AI functionality, and shared components.
- Supports architectural reviews and prototype evaluation as requirements evolve.
- Supports evaluation of product-specific safeguards and unresolved governance requirements.

**Portfolio Leadership**

- Reviews product evidence, technical feasibility, stakeholder value, risks, capacity, and financial considerations.
- Determines whether products should advance, narrow, pivot, pause, retire, or be replaced through established portfolio decision processes.
- Ensures resource commitments remain proportional to available evidence.
- Coordinates product transition and handoff between development cohorts.

**University Data Owners and Authorized Personnel**

- Retain authority over protected institutional information and required approvals.
- Must authorize institutional data access and usage where applicable.
- Provide appropriate oversight of institutional systems, official information sources, and associated business processes.
- Retain applicable institutional authority over operational implementation and ongoing ownership.

## 10. Current Status and Next Steps

**Overall Status:** Fall 2026 final handoff - continued product validation and portfolio transition.

The portfolio concludes the Fall 2026 development cycle with two products recommended for continued validation and one product recommended for retirement and replacement.

### Next-Cohort Technical Priorities

| Product or Area | Priority |
|---|---|
| Parking | Conduct stakeholder testing and evaluate camera-based occupancy detection, AI accuracy, winter reliability, data freshness, integration feasibility, infrastructure requirements, and applicable safeguards. |
| Grading | Complete appropriate archival following approval of the Stop/Replace recommendation. Preserve findings and remove unjustified active architectural dependencies. |
| Campus Aid Compass | Obtain Financial Aid staff review, compare A0 and A1, validate the selected workflow, and establish content ownership and maintenance requirements before considering broader development. |
| Replacement Product | Conduct independent architectural discovery following portfolio concept screening and product selection. |
| Shared Architecture | Reassess shared capabilities, data requirements, integration needs, and the suitability of the overall architectural approach based on continuing and newly selected products. |
| Governance | Maintain applicable security, privacy, accessibility, and responsible AI standards while refining product-specific safeguards as requirements become clearer. |

**Pending Architectural Decisions:**

- Validated product scope, prioritized functionality, and implementation approaches for continuing and newly selected products.
- Validated user roles, workflows, and technical requirements.
- Required data sources, access permissions, data quality requirements, and integrations.
- Product-specific technical designs and implementation technologies where necessary.
- Whether the proposed overall system architecture remains appropriate for the selected solution approaches.
- Justified shared-service dependencies and development responsibilities.
- Product-specific security, accessibility, privacy, and AI governance requirements.
- Outstanding risks, evidence gaps, and requirements for further development or institutional approval.

The next cohort should review this document alongside the Portfolio Strategy Brief, portfolio roadmap, product-specific deliverables, architectural documentation, and leadership startup guides before establishing new implementation commitments.

Related architectural documents should remain aligned with current product directions and should be updated as validated requirements and technical decisions emerge.

**Important:** This document remains a working architectural reference rather than an approved implementation specification. Completion of a prototype does not establish production readiness, institutional authorization, technical feasibility at scale, or sufficient justification for implementation. 
