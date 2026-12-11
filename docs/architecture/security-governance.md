# University Product Portfolio — Security & Governance

## 1. Purpose

This document establishes security, privacy, accessibility, and responsible AI governance expectations for the University Product Portfolio.

These expectations apply to all portfolio products, including newly developed software, enhancements to existing University systems, business process improvements, and combinations of these approaches.

Common governance expectations do not require identical technical controls, shared software infrastructure, or common deployment environments across products.

The objectives are to:

- Protect University information and product functionality from unauthorized access, modification, disclosure, or disruption.
- Establish consistent security and governance expectations across product teams.
- Identify, evaluate, and address risks throughout the product lifecycle.
- Support compliance with applicable University policies and external requirements.
- Preserve accountable human authority over consequential decisions and operations.
- Promote accessible, reliable, and trustworthy stakeholder experiences.
- Balance appropriate safeguards with usability, maintainability, operational sustainability, and cost efficiency.

Governance requirements and technical safeguards should remain proportional to validated product functionality, information sensitivity, implementation complexity, and associated risks.

Related documentation:

- [Architecture Overview](overview.md)
- [Key Architecture Principles](principles.md)
- [Product Architecture](products.md)
- [Shared Capabilities](shared-capabilities.md)
- [Data Architecture](data-architecture.md)

## 2. Security Governance Framework

### Security by Design

- Consider security and privacy requirements throughout discovery, design, development, testing, implementation, and operation.
- Apply safeguards according to product functionality, information sensitivity, and potential risks.
- Identify security requirements before introducing protected information, external integrations, or new technologies.
- Evaluate existing institutional safeguards before introducing additional technical controls.
- Document unresolved security risks, assumptions, and proposed mitigation strategies.

### Defense in Depth

- Apply complementary safeguards across the applicable interfaces, application components, integrations, shared capabilities, and information resources.
- Use authentication, authorization, secure communications, monitoring, and other appropriate protections where required.
- Avoid relying on any single security control to protect sensitive functionality or information.
- Evaluate how failures or compromise of individual controls could affect users, institutional information, or operational functionality.

### Security Boundaries

- Distinguish publicly accessible functionality from protected and administrative operations.
- Enforce least privilege and appropriate separation of responsibilities.
- Maintain appropriate boundaries between products, shared capabilities, institutional systems, and external services.
- Restrict access to sensitive information according to institutional authorization and legitimate responsibilities.
- Avoid introducing unnecessary access pathways, integrations, or cross-product dependencies.

Public and protected areas represent logical access and protection boundaries rather than necessarily separate physical environments. 

Faculty, students, staff, and administrators represent user roles rather than data classifications.

### Proportionate Governance

- Evaluate governance requirements according to the selected product implementation.
- Apply common standards without requiring identical technical controls across products.
- Consider the risks associated with changes to existing institutional resources as well as newly developed software.
- Reassess safeguards when product scope, information requirements, technologies, or operational responsibilities change.
- Avoid introducing unnecessary technical infrastructure solely to satisfy governance expectations that can be addressed through existing institutional capabilities.

## 3. Security Controls and Operational Expectations

### Identity and Access Management

- Use approved authentication mechanisms for protected functionality.
- Prioritize suitable existing institutional identity and access-management capabilities.
- Apply appropriate authorization at application, business-service, and information-access boundaries where applicable.
- Verify permissions for sensitive operations and individual records.
- Restrict administrative privileges and periodically review access requirements.
- Apply multifactor authentication where required by institutional policy or associated risks.
- Review and revoke access when responsibilities change or access is no longer authorized.

Public functionality should remain accessible without unnecessary authentication where appropriate.

### Application and Infrastructure Security

- Protect sensitive communications and stored information through appropriate technical safeguards.
- Validate input and apply secure development practices where applicable.
- Manage credentials, secrets, and system configurations securely.
- Evaluate relevant software dependencies and vulnerabilities.
- Maintain appropriate separation between development, testing, and operational environments where required.
- Use approved software, infrastructure, and external services consistent with applicable institutional requirements.
- Apply appropriate code review, configuration review, and security testing.
- Avoid storing credentials, confidential records, or other sensitive operational information in GitHub or other unauthorized repositories.

### Logging and Monitoring

- Record significant security events, sensitive operations, and administrative changes where applicable.
- Support appropriate traceability of consequential automated or AI-assisted operations.
- Restrict access to audit information and protect logs against unauthorized modification.
- Avoid unnecessarily including protected information, credentials, or sensitive content in logs.
- Establish appropriate monitoring, retention, and review responsibilities.
- Evaluate existing institutional logging and monitoring capabilities before introducing additional infrastructure.

### Incident Identification and Response

- Establish appropriate procedures for identifying, reporting, and escalating potential security incidents.
- Identify responsible personnel and applicable institutional reporting channels.
- Document procedures for containing affected functionality or restricting access when necessary.
- Preserve relevant incident information according to applicable authorization and retention requirements.
- Review significant incidents and incorporate findings into future safeguards and technical decisions.
- Coordinate suspected institutional security or privacy incidents with authorized University personnel.

Product teams should not independently assume authority over institutional incident response or investigate protected systems beyond their authorized responsibilities.

### Availability and Recovery

- Consider reliability, service availability, backups, and recovery needs based on the importance of each product function.
- Evaluate risks arising from shared infrastructure, external services, and institutional dependencies.
- Establish appropriate procedures for handling unavailable, delayed, inaccurate, or unreliable information.
- Define fallback behavior or alternative access where loss of functionality could affect stakeholder decisions.
- Document operational limitations, recovery requirements, and responsible owners before production deployment.

Detailed shared-service responsibilities are documented in [Shared Capabilities](shared-capabilities.md).

## 4. Privacy and Data Protection Governance

- Follow applicable University requirements for data classification, access, storage, processing, retention, and disposal.
- Collect, process, and disclose only information necessary for validated and authorized functionality.
- Obtain appropriate institutional authorization before accessing protected University records.
- Evaluate privacy risks associated with external systems, analytics, AI tools, cameras, sensors, and integrations.
- Consider the sensitivity of derived information, analytical outputs, and combined datasets.
- Prefer aggregated or appropriately de-identified information where sufficient for the intended purpose.
- Evaluate whether raw information can be processed without persistent storage.
- Use synthetic or approved public data during prototype development unless additional data access has been explicitly authorized.
- Establish appropriate responsibility for information ownership, access decisions, retention, and correction.
- Reassess information requirements and privacy safeguards when product scope or functionality changes.

### External Information Processing

Before introducing external services that collect, store, transmit, or process University information:

- Identify the information involved and its applicable classification.
- Confirm that the proposed service and intended use are appropriately authorized.
- Evaluate information disclosure, storage, retention, reuse, and processing practices.
- Assess contractual, security, privacy, and operational requirements where applicable.
- Avoid transferring protected information to services that have not been approved for the intended use.
- Document significant external dependencies and unresolved risks.

### Product Retirement and Information Retention

When products are discontinued or replaced:

- Review retained documentation, prototypes, datasets, and associated access permissions.
- Preserve relevant architectural findings, evaluation results, and decision records.
- Restrict access to protected information according to applicable authorization requirements.
- Coordinate retention and secure disposal decisions with appropriate information owners.
- Revoke access and external service permissions that are no longer justified.
- Remove unnecessary information-processing and integration dependencies from active development plans.

Product retirement does not automatically authorize unrestricted retention, disclosure, or deletion of institutional information.

Specific data classifications, ownership responsibilities, access patterns, and lifecycle requirements are addressed in [Data Architecture](data-architecture.md).

## 5. Responsible AI Governance

AI-related functionality must be evaluated for stakeholder value, technical feasibility, appropriate information use, reliability, and potential impacts on users.

AI should only be introduced where validated requirements justify its use. Products should evaluate simpler non-AI alternatives before committing to additional AI-related functionality or infrastructure.

Responsible AI governance applies to relevant technologies, including generative AI, computer vision, predictive models, and AI-assisted automation. Applicable safeguards and evaluation methods may differ according to the technology and intended use.

### AI Usage and Data Protection

- Use AI tools and integrations consistent with applicable University policies and authorization requirements.
- Identify the intended purpose, information inputs, outputs, external dependencies, and authorized operations of AI functionality.
- Restrict AI access to information and operations the requesting user or service is authorized to use.
- Avoid submitting protected University information to unapproved AI services.
- Evaluate information retention, external processing, and potential disclosure risks.
- Document relevant AI data flows, processing activities, and integration dependencies.
- Follow applicable institutional AI disclosure and transparency requirements.

### Human Oversight and Authority 

- Define the decisions and actions that AI functionality is permitted to support or perform.
- Require appropriate human review of AI-generated content used for consequential purposes.
- Preserve accountable human authority over sensitive or consequential decisions.
- Require explicit human authorization for consequential automated actions where applicable.
- Communicate relevant AI limitations, uncertainty, and usage expectations.
- Establish appropriate procedures for escalation, correction, intervention, and resolution of AI-related errors.
- Prevent AI functionality from exceeding its approved purpose, information-access permissions, or operational authority.

AI-generated recommendations or outputs do not independently constitute institutional approval or authoritative decisions.

### AI Evaluation and Risk Management

- Evaluate accuracy, reliability, consistency, and suitability for the intended use.
- Evaluate fairness, bias, and potential unequal impacts where relevant.
- Test foreseeable operating conditions, representative use cases, and significant failure scenarios.
- Evaluate risks involving inaccurate outputs, inappropriate information disclosure, unauthorized tool use, and unintended automated actions.
- Evaluate prompt injection and untrusted content risks for AI systems that process natural-language instructions or external information.
- Assess environmental limitations, detection errors, and performance degradation for computer vision and other predictive systems where applicable.
- Establish appropriate performance measures, acceptance criteria, and evaluation procedures before operational implementation.
- Document known limitations and distinguish demonstrated performance from assumed capabilities.
- Consider monitoring, output review, logging, fallback behavior, and escalation procedures.
- Reevaluate AI functionality when models, tools, information sources, operating conditions, or authorized responsibilities change.

### AI-Assisted Automation and Harnesses

Where products or internal portfolio workflows use AI harnesses or other tool-enabled automation:

- Establish a clearly defined workflow, purpose, and operational boundary.
- Define the permitted tools, information sources, actions, and authority level.
- Apply appropriate access restrictions and human approval requirements.
- Establish documented instructions, expected outputs, and evaluation criteria.
- Test ordinary cases, foreseeable variations, missing or conflicting information, unauthorized requests, and tool failures.
- Maintain appropriate traceability of information sources, outputs, and significant actions.
- Establish accountable ownership, monitoring, and change-management responsibilities.
- Prevent automated functionality from independently expanding its own authority or bypassing established safeguards.

AI harness evaluation and product stage-gate approval should remain distinct. Successful evaluation of an automation does not independently authorize its operational use or the advancement of a product.

Dedicated AI services, shared AI infrastructure, or automation harnesses should only be introduced where justified by validated requirements.

## 6. Accessibility Governance

Accessibility requirements apply to all user-facing product experiences, including newly developed software, improvements to existing institutional interfaces, digital information resources, forms, visualizations, and AI-assisted functionality.

- Incorporate accessibility considerations throughout discovery, design, implementation, and testing.
- Follow applicable University accessibility requirements and relevant accessibility standards.
- Use WCAG 2.1 Level A and AA as the current University web accessibility reference, subject to applicable institutional requirements and future updates.
- Support keyboard navigation, visible focus, readable content, appropriate labels, logical structure, and compatibility with assistive technologies.
- Evaluate accessibility of interactive components, forms, maps, visualizations, notifications, and dynamic content.
- Ensure important information is not communicated exclusively through color, visual presentation, or other inaccessible interaction methods.
- Evaluate responsive layouts, text resizing, and alternative access to important information.
- Use appropriate automated accessibility testing and manual evaluation.
- Include representative keyboard and assistive-technology testing where applicable.
- Document identified accessibility barriers, their potential impact, planned remediation, and evaluation limitations.
- Provide appropriate alternative access where required and coordinate unresolved concerns with authorized institutional personnel.

Automated accessibility testing alone does not establish accessibility compliance or demonstrate that all stakeholder workflows are usable.

Critical accessibility barriers should be addressed before implementation funding or operational use is recommended, consistent with applicable portfolio objectives and institutional requirements.

Accessibility should be treated as a common architectural and governance expectation while remaining an implementation responsibility of each product team.

For detailed prototype evaluation, teams should also use the portfolio's separate accessibility checklist and associated evaluation resources.

University accessibility references:

- [Michigan Tech Accessible Technology](https://www.mtu.edu/accessibility/)
- [Web Accessibility Procedures](https://www.mtu.edu/accessibility/policies/procedures/web/)
- [Document Accessibility Procedures](https://www.mtu.edu/accessibility/policies/procedures/documents/)

## 7. Applicable Policies and Standards

The following references inform security, accessibility, privacy, and governance decisions, subject to their applicability and current institutional requirements.

Product teams and architects should review the current versions of relevant policies before making implementation commitments.

### Michigan Tech Policies and Standards

- [Policy 1.05 — University Web Policy](https://www.mtu.edu/policy/policies/general/1-05/)
- [Policy 1.06 — Acceptable Use of Information Technology Resources](https://www.mtu.edu/policy/policies/general/1-06/)
- [Policy 1.09 — Information Security Compliance](https://www.mtu.edu/policy/policies/general/1-09/)
- [Policy 1.11 — Disclosure and Release of Student Information](https://www.mtu.edu/policy/policies/general/1-11/)
- [Policy 1.15 — Accessible Information and Communication Technology Policy](https://www.mtu.edu/policy/policies/general/1-15/)
- [Policy 1.20 — Use of Generative Artificial Intelligence Tools](https://www.mtu.edu/policy/policies/general/1-20/)
- Michigan Tech Information Security Plan.
- Data Classification and Protection Standards.
- Identity and Access Management Policy.
- Applicable confidentiality, information retention, and data sanitization requirements.

Additional institutional references:

- [University Policies and Procedures Manual](https://www.mtu.edu/policy/policies/)
- [Information Security Policies and Procedures](https://www.mtu.edu/it/security/policies-procedures-guidelines/)
- [Data Classification and Protection Standards](https://www.mtu.edu/it/security/policies-procedures-guidelines/information-security-program/data-classification-protection-standards/)
- [FERPA Guidance](https://www.mtu.edu/registrar/faculty-staff/ferpa/)
- [University Website Procedures](https://www.mtu.edu/umc/services/websites/procedures/)

### External Requirements

Depending on product functionality, information use, and institutional obligations, relevant external requirements may include:

- Family Educational Rights and Privacy Act (FERPA), where protected student education records are involved.
- Americans with Disabilities Act (ADA), including applicable Title II digital accessibility requirements.
- Section 504 of the Rehabilitation Act, where applicable.
- Gramm-Leach-Bliley Act (GLBA) safeguards requirements, where applicable to covered institutional activities and information.
- Relevant Michigan privacy, information security, and other applicable laws.
- Additional regulatory, contractual, or institutional requirements associated with specific product functionality.

### Technical Standards and Reference Frameworks

The following may support security, accessibility, and responsible AI design:

- Web Content Accessibility Guidelines (WCAG) 2.1 Level A and AA, consistent with current University web accessibility guidance.
- NIST Cybersecurity Framework (CSF).
- Selected NIST SP 800-53 security and privacy controls.
- NIST AI Risk Management Framework (AI RMF), where applicable.
- Relevant secure development guidance, including OWASP resources where appropriate.

Reference frameworks should be applied proportionally to product requirements and associated risks. Their inclusion does not establish a requirement for formal certification or implementation of every available control.

Applicability of legal, regulatory, contractual, and institutional requirements must be confirmed with appropriate authorized personnel.

Referencing a policy or framework does not establish formal compliance, certification, or institutional authorization.

## 8. Product-Specific Governance Considerations

The following considerations reflect the Fall 2026 product deliverables and portfolio roadmap. They supplement common governance expectations and should be refined as product requirements and evidence become clearer.

### Parking

**Status:** Continued stakeholder and technical validation.

Priority governance considerations include:

- Evaluate privacy implications of camera-based or sensor-based occupancy detection.
- Identify applicable institutional approvals and legal considerations before operational image or video collection.
- Minimize collection and retention of identifiable individuals, license plates, and other potentially sensitive information.
- Evaluate whether raw imagery can be processed without persistent storage.
- Restrict image, video, and derived information access according to validated requirements and authorization.
- Evaluate computer vision accuracy, detection errors, update delays, and reliability under representative environmental conditions, including winter weather.
- Distinguish genuinely usable parking spaces from spaces that are merely unoccupied.
- Communicate uncertainty, outdated information, unavailable information, and significant detection limitations appropriately.
- Evaluate potential driver and pedestrian safety concerns associated with user-facing functionality.
- Provide accessible alternatives to visual parking maps and occupancy indicators.
- Evaluate permit-related information, access requirements, and institutional integrations before introducing personalized functionality.
- Establish accountable operational ownership, maintenance, monitoring, and incident response responsibilities before implementation.

The proposed camera and AI functionality remains subject to technical feasibility, stakeholder validation, privacy and security review, and appropriate institutional authorization.

### Grading — Recommended for Retirement

**Status:** Recommended Stop/Replace. Retained for governance and architectural reference.

Previously identified governance considerations include:

- Protection of student submissions, grades, feedback, and other potentially protected education records.
- Appropriate authorization for access to Canvas and institutional information.
- Evaluation of AI accuracy, consistency, fairness, and reliability.
- Protection of student information from unauthorized external AI processing.
- Preservation of instructor authority over final grading decisions.
- Evaluation of transparency, review requirements, and accountability for AI-generated outputs.
- Appropriate retention and access management for prototype artifacts and evaluation information.

Following approval of the Stop/Replace recommendation:

- Preserve relevant governance findings, limitations, and decision records.
- Review retained artifacts for appropriate information protection.
- Revoke unnecessary access permissions and external service dependencies where applicable.
- Remove unjustified Grading-specific governance requirements from active development plans.

The existing findings should remain available for future products with similar governance requirements without creating active technical dependencies.

### Campus Aid Compass

**Status:** Continued bounded discovery and comparison of existing guidance (A0) and improved website guidance (A1).

Priority governance considerations include:

- Use authoritative and appropriately maintained institutional and government information sources.
- Obtain Financial Aid staff review of proposed guidance and workflow changes.
- Establish accountable content ownership, review, correction, and update responsibilities.
- Evaluate information accuracy, completeness, accessibility, and currency.
- Provide clear escalation pathways to Financial Aid staff for individualized, uncertain, or complex questions.
- Avoid presenting general guidance as an authoritative determination of an individual's financial aid eligibility or awards.
- Avoid collecting protected student or financial information where public guidance is sufficient.
- Use synthetic scenarios or appropriately authorized information during stakeholder testing.
- Evaluate institutional authorization requirements before modifying official financial aid resources.
- Assess any future personalized or AI-assisted functionality independently for information protection, accuracy, human oversight, and applicable regulatory requirements.

Automated eligibility determinations, financial aid award decisions, and actual financial aid transactions remain outside the current product scope.

The current A0 and A1 validation priorities do not establish a requirement for protected student records, personalized financial aid integrations, or dedicated AI infrastructure.

### Replacement and Future Products

Newly selected products should undergo independent governance evaluation before introducing sensitive information, external integrations, or operational functionality.

Product teams should:

- Identify applicable security, privacy, accessibility, and responsible AI requirements.
- Evaluate intended functionality, information sensitivity, stakeholder impacts, and operational risks.
- Identify necessary safeguards and authorization requirements.
- Establish appropriate evaluation and review procedures.
- Document unresolved governance requirements before making implementation commitments.

Replacement products should not automatically inherit the governance requirements or technical dependencies of retired products unless those requirements are independently justified.

## 9. Governance Roles and Responsibilities

### CTO/CIO

- Coordinates portfolio-level architectural governance and technical direction.
- Reviews significant cross-product dependencies and proposed architectural changes.
- Supports prioritization of risks, justified shared controls, and cost-efficient solutions.
- Coordinates unresolved issues with relevant architects, product teams, and portfolio leadership.
- Ensures architecture documentation reflects current governance expectations and significant decisions.

### Data Architect, Where Assigned

- Supports evaluation of information classification, ownership, quality, access, and lifecycle requirements.
- Advises on governance risks associated with information sources, transformations, storage, and integrations.
- Identifies unnecessary information collection, duplication, or exposure.
- Supports documentation and review of significant data-related dependencies.

### Software Architect, Where Assigned

- Supports secure, accessible, and maintainable software design.
- Evaluates risks associated with technical components, interfaces, integrations, and infrastructure.
- Supports appropriate technical testing, implementation controls, and change management.
- Coordinates software-related governance considerations with product teams and the Security/AI Architect.

### Security/AI Architect

- Guides security, privacy, accessibility, and responsible AI architecture considerations.
- Reviews proposed safeguards, access boundaries, integrations, and significant risks.
- Recommends mitigation strategies and identifies concerns requiring further review.
- Supports appropriate AI evaluation, monitoring, authority boundaries, and human oversight.
- Supports consistent and proportionate governance practices across the portfolio.
- Coordinates escalation of concerns requiring institutional security, accessibility, privacy, or compliance review.

### Product IT/AI Leads and Development Teams

- Identify product-specific security, accessibility, privacy, and information-use requirements.
- Implement and test appropriate safeguards within their assigned products.
- Document known risks, technical limitations, evaluation results, and unresolved dependencies.
- Coordinate changes affecting shared components, institutional resources, or other products.
- Maintain relevant governance documentation for product continuation, transition, or archival.
- Escalate concerns that exceed their authority or available resources.

### Portfolio Leadership

- Evaluates significant risks alongside stakeholder evidence, technical feasibility, capacity, and financial considerations.
- Considers unresolved governance requirements during portfolio stage-gate and funding decisions.
- Ensures that continuation, retirement, replacement, and implementation recommendations reflect available evidence and applicable safeguards.
- Coordinates decisions requiring escalation or further institutional review.

Portfolio leadership may make course-level decisions within its assigned authority but cannot waive institutional requirements or authorize protected data access independently.

### University Data Owners and Authorized Institutional Personnel

- Determine appropriate authorization for access to protected institutional information.
- Provide required institutional approvals.
- Retain applicable policy, compliance, security, and operational decision authority.
- Support clarification of institutional requirements, information ownership, and authorized use.
- Coordinate applicable institutional incident response, privacy, accessibility, and compliance activities.

Course-level architectural review does not replace required University approval for production systems, operational changes, or protected information use.

## 10. Risk Management and Change Review

### Risk Identification

- Identify security, privacy, accessibility, operational, safety, and AI-related risks.
- Consider potential impacts on users, institutional information, existing systems, shared capabilities, and other products.
- Assess risks based on likelihood, severity, information sensitivity, and relevant dependencies.
- Identify potential consequences of inaccurate, unavailable, or unreliable functionality.
- Reassess risks when product scope, implementation approaches, information sources, or operational conditions change.

### Risk Documentation

- Record significant risks, assumptions, proposed safeguards, and unresolved questions.
- Identify a responsible owner for addressing each significant concern.
- Prioritize mitigation according to potential impact and implementation feasibility.
- Document evaluation results, outstanding limitations, and remaining risk.
- Establish appropriate review dates and escalation criteria.
- Escalate concerns that exceed a product team's authority or available resources.

Risk documentation should be proportional to product complexity, information sensitivity, and potential stakeholder impact.

### Stage-Gate Governance Review

Governance considerations should inform each applicable portfolio stage gate.

| Stage | Governance Review Focus |
|---|---|
| Concept Screen | Identify preliminary risks, sensitive operations, potential regulatory requirements, and institutional dependencies. |
| Problem Validation | Clarify stakeholder impacts, information requirements, accessibility considerations, and problem-specific risks. |
| Solution Validation | Compare alternatives and assess proposed safeguards, data access, AI authority, external dependencies, and authorization requirements. |
| Prototype Validation | Evaluate implemented or planned controls, accessibility findings, technical limitations, AI performance where applicable, and unresolved risks. |
| Pilot / Implementation Readiness | Confirm applicable safeguards, required institutional approvals, accountable ownership, operational readiness, and acceptable remaining risks. |
| Portfolio Review and Handoff | Preserve governance findings, document unresolved requirements, review retired product artifacts, and establish next-cohort priorities. |

The scope of review should reflect the product's stage and associated risks.

Critical risks, unauthorized information use, or material violations of applicable requirements should prevent affected functionality from advancing until appropriately addressed or reviewed by authorized personnel.

A course-level decision to continue discovery or prototyping does not establish operational approval.

### Architectural Change Review

- Evaluate changes affecting shared capabilities, interfaces, information access, institutional systems, or security boundaries.
- Consider potential impacts on other products before implementing significant changes.
- Use appropriate version control, technical review, and testing.
- Reevaluate relevant safeguards and governance requirements when functionality or technical approaches change.
- Document material architectural decisions and changes within GitHub or other approved documentation resources.
- Preserve significant evaluation findings and decision records for future reference.
- Avoid including protected information or sensitive operational details in unauthorized documentation repositories.

## 11. Prototype Security and Accessibility Checklist

The following checklist supports product teams during solution validation and prototype development.

It establishes a high-level governance review and does not replace detailed security testing, the portfolio accessibility checklist, applicable AI evaluation procedures, or institutional review requirements.

### Security and Privacy

- [ ] Identify intended users, roles, and sensitive operations.
- [ ] Identify relevant information sources, classifications, and privacy concerns.
- [ ] Use synthetic or approved public data unless additional access is authorized.
- [ ] Define appropriate authentication and authorization requirements where applicable.
- [ ] Identify significant risks involving product boundaries, integrations, and unauthorized access.
- [ ] Confirm that credentials and protected information are not exposed through code, documentation, logs, or repositories.
- [ ] Identify relevant external services and associated information-handling requirements.

### Accessibility

- [ ] Identify accessibility requirements for major stakeholder workflows.
- [ ] Evaluate keyboard navigation, visible focus, content readability, and interface labeling.
- [ ] Evaluate accessibility of forms, visualizations, maps, and dynamic content where applicable.
- [ ] Conduct appropriate automated and manual accessibility testing.
- [ ] Document known barriers, evaluation limitations, and planned remediation.
- [ ] Complete the separate portfolio accessibility checklist where applicable.

### Responsible AI, Where Applicable

- [ ] Identify the intended purpose, AI tools, information inputs, outputs, and external integrations.
- [ ] Evaluate whether AI functionality is justified by validated requirements.
- [ ] Define permitted actions, information-access boundaries, and human authority.
- [ ] Evaluate accuracy, reliability, foreseeable failures, and relevant stakeholder impacts.
- [ ] Evaluate inappropriate information disclosure, unauthorized actions, and other applicable AI risks.
- [ ] Establish appropriate human review, approval, fallback, and escalation expectations.
- [ ] Document evaluation results and limitations.

### Reliability and Operational Safety, Where Applicable

- [ ] Identify significant risks arising from inaccurate, delayed, unavailable, or unreliable information.
- [ ] Evaluate foreseeable environmental or operational limitations.
- [ ] Communicate uncertainty and limitations appropriately to users.
- [ ] Identify appropriate fallback behavior and alternative access requirements.
- [ ] Document unresolved operational responsibilities, maintenance needs, and safety concerns.

### Review and Documentation

- [ ] Identify applicable institutional policies and authorization requirements.
- [ ] Document significant technical risks and unresolved governance concerns.
- [ ] Identify required safeguards and responsible team members.
- [ ] Review material dependencies and risks with the CTO/CIO and relevant architects.
- [ ] Distinguish demonstrated, simulated, proposed, and unvalidated functionality.
- [ ] Record limitations and requirements that must be addressed before using protected institutional information or moving toward production.
- [ ] Preserve appropriate evaluation evidence and decision records for portfolio review and handoff.

For early prototypes, teams may document planned controls when full implementation or validation is not yet feasible.

Checklist items should be marked as completed, pending, or not applicable, with justification and supporting evidence where appropriate.

Completion of this checklist does not independently establish production readiness, institutional compliance, or authorization.

## 12. Current Status and Next Steps

**Status:** Fall 2026 final handoff — common security and governance guidance subject to continued product validation, institutional review, and portfolio transition.

The Fall 2026 development cycle established common security, privacy, accessibility, and responsible AI expectations while identifying product-specific risks and unresolved requirements.

The final product directions do not establish a requirement for common technical security infrastructure or identical implementations across products.

### Next-Cohort Governance Priorities

| Product or Area | Priority |
|---|---|
| Parking | Evaluate camera privacy, image-processing requirements, AI detection reliability, environmental limitations, data freshness, operational safety, accessibility, and required institutional approvals. |
| Grading | Following approval of the Stop/Replace recommendation, preserve governance findings, review retained artifacts, and remove unjustified active access requirements and technical dependencies. |
| Campus Aid Compass | Obtain Financial Aid staff review, validate authoritative guidance, evaluate accessibility and information accuracy, establish content ownership, and preserve appropriate human escalation pathways. |
| Replacement Product | Conduct independent security, privacy, accessibility, and responsible AI risk identification during discovery and solution validation. |
| Shared Governance | Maintain common standards while evaluating product-specific safeguards and justified opportunities to reuse existing institutional controls. |
| AI-Assisted Automation | Define appropriate authority boundaries, information access, evaluation requirements, human oversight, and accountable ownership for proposed AI functionality or harnesses. |
| Institutional Authorization | Confirm applicable policies, required reviews, information-use permissions, and operational approvals before implementation commitments. |

### Pending Decisions

- Validated product-specific security, privacy, accessibility, and responsible AI requirements.
- Appropriate information classifications and authorized access permissions.
- Approved authentication mechanisms and external integrations where required.
- Parking camera collection, processing, retention, accuracy, and operational safeguards.
- Campus Aid Compass content governance, maintenance responsibilities, and staff approval requirements.
- Operational logging, monitoring, recovery, and incident response arrangements.
- Required institutional reviews and approvals.
- Product-specific security testing, accessibility validation, and AI evaluation requirements.
- Accountable operational ownership and ongoing governance responsibilities.

The next cohort should review this document alongside the Portfolio Strategy Brief, portfolio roadmap, final product deliverables, accessibility evaluation resources, and related architectural documentation.

Security and governance requirements should continue to evolve as product functionality, information requirements, technical feasibility, institutional obligations, and operational risks become clearer.

**Important:** This document provides portfolio-level security and architectural governance guidance. It does not constitute institutional security approval, legal or regulatory certification, authorization to access protected information, or verification of production compliance.
