# University Product Portfolio — Data Architecture

## 1. Purpose

The University Product Portfolio requires a consistent approach to organizing, accessing, and protecting information across products.

The data architecture supports clear data ownership, controlled access, and appropriate separation between product-specific and shared information, and responsible use of existing institutional resources.

The data architecture should:

- Protect institutional information according to its sensitivity and authorized use.
- Maintain data accuracy, consistency, integrity, and availability.
- Prevent unauthorized access or modification across product modules.
- Support approved integration with existing University systems.
- Minimize unnecessary data collection, duplication, storage, and maintenance costs.
- Support traceability of information sources, transformations, and significant data-related decisions.
- Establish appropriate responsibility for information management throughout the data lifecycle.

Data architecture requirements should remain proportional to validated product needs. Products that can be implemented through improvements to existing institutional resources may not require dedicated databases, new integrations, or additional data collection.

For the overall architectural direction see the [Architecture Overview](overview.md). Related requirements are established in the [Key Architecture Principles](principles.md), [Product Architecture](products.md), and [Shared Capabilities](shared-capabilities.md).

## 2. Data Architecture Overview

The portfolio establishes common data management and protection principles while allowing individual products to use different data architectures based on validated requirements.

A modular monolith with shared database infrastructure remains a potential approach for newly developed software where justified by technical and operational requirements. However, neither a common application architecture nor a shared database should be assumed to be necessary across all products. 

### Database and Storage Approach

- Evaluate whether a product requires a dedicated data storage or can rely on existing institutional resources. 
- Consider shared database infrastructure where validated requirements demonstrate meaningful operational, technical, or cost benefits.
- Organize product-specific information into logically separated data domains where applicable.
- Establish distinct responsibilities and permissions for accessing or modifying information.
- Use appropriate database schemas, access controls, and application interfaces to enforce boundaries.
- Avoid unrestricted access to unrelated product data or protected institutional information.
- Select storage methods based on information sensitivity, volume, access patterns, availability requirements, and lifecycle costs.
- Reevaluate physical database structures and storage requirements as product requirements and technical constraints become clearer.

A shared physical database does not imply that all modules or development teams should have unrestricted access to its contents.

### Existing University Systems

- Identify authoritative University systems and information sources that already maintain required information.
- Access existing systems of record through approved interfaces and integration methods.
- Avoid creating duplicate authoritative records or independently replacing established University databases.
- Obtain appropriate authorization before integrating protected institutional information.
- Evaluate whether existing institutional capabilities can address product requirements without introducing additional storage or integrations.
- Establish appropriate ownership and maintenance responsibilities for proposed changes to existing institutional information.

Products may reference or retrieve information from existing systems without necessarily storing their own copy.

## 3. Data Classification

University information must be handled according to applicable Michigan Tech data classification and protection requirements.

### Tier I — Confidential

- Includes highly sensitive institutional information requiring strong protection.
- May include official student grades, protected financial aid records, and other designated confidential information.
- Requires appropriate authorization and safeguards for collection, access, storage, and transmission.
- Must not be introduced into prototypes without explicit approval and appropriate controls.

### Tier II — Internal / Private

- Includes information intended for authorized University use rather than unrestricted public disclosure.
- Requires appropriate access restrictions and information protection.
- Should only be shared with users or services that have legitimate responsibilities.

### Tier III — Public

- Includes information approved for public access or distribution.
- May support publicly accessible features without user authentication.
- Still requires appropriate safeguards against unauthorized modification, misuse, or disruption.

### Classification Considerations

- Classify data according to its content and applicable institutional requirements, not solely the product in which it appears.
- Apply additional protections where datasets contain information with different sensitivity levels.
- Distinguish data classification from user roles and access permissions.
- Consider whether combining otherwise non-sensitive datasets could introduce privacy or security risks.
- Evaluate the sensitivity of derived information, including AI-generated outputs, analytical results, and aggregated records.
- Consult the appropriate University data owner when classification or authorization is uncertain.

The classification of proposed product-specific datasets should be confirmed before operational collection, processing, storage, or integration.

## 4. Data Organization and Ownership

### Product Data Domains

The following product data domains reflect the Fall 2026 final product deliverables and portfolio roadmap. Identified data sources and requirements remain subject to validation and institutional authorization.

#### Parking

**Status:** Continued stakeholder and technical validation.

Potential information requirements include:

- Approved parking lot locations, layouts, capacities, and restrictions.
- Parking occupancy and availability information.
- Derived vehicle or parking-space detection results.
- Information freshness, observation timestamps, and availability status.
- Camera or sensor information where justified by the selected technical approach.
- Permit-related information where necessary to support validated user needs.
- Aggregated parking utilization and operational information.

The proposed camera-based and AI-supported occupancy-detection approach introduces additional data management considerations:

- Distinguish raw images or video from derived occupancy information.
- Determine whether raw imagery needs to be retained or can be processed without persistent storage.
- Minimize the collection and retention of identifiable individuals, license plates, and other potentially sensitive information.
- Evaluate detection accuracy, uncertainty, information freshness, and environmental limitations before presenting occupancy information to users.
- Establish appropriate procedures for handling unavailable, delayed, inaccurate, or outdated information.
- Identify authoritative sources for parking locations, restrictions, permit requirements, and operational information.
- Distinguish public parking information from protected permit, vehicle, or personal records.
- Confirm data ownership, access authorization, retention requirements, and operational responsibilities before introducing camera-based data collection.

Live camera feeds, automated occupancy data, personalized permit information, and institutional system integrations remain unvalidated requirements.

#### Grading — Recommended for Retirement

**Status:** Recommended Stop/Replace. Retained for architectural reference.

Previously identified information requirements included:

- Assignment instructions and grading criteria.
- Rubrics and assessment templates.
- Student submissions, including handwritten and digital work.
- Transcribed student work where applicable.
- Instructor feedback and grading records.
- AI-generated recommendations or supporting outputs.

The following considerations should be preserved for potential future initiatives:

- Student submissions, grades, and associated feedback may contain protected or confidential information.
- Access to institutional student records requires appropriate authorization.
- External AI processing introduces additional information-handling, privacy, security, and retention considerations.
- AI-generated outputs should remain distinguishable from instructor-approved assessments.
- Existing institutional systems should remain authoritative for official grading records.
- Instructor authority over final grading decisions must be preserved.

Following approval of the Stop/Replace recommendation, these information requirements should not remain active portfolio data dependencies unless independently justified by another product.

Retained product artifacts should remain subject to applicable access, retention, and disposal requirements.

#### Campus Aid Compass

**Status:** Continued bounded discovery and comparison of existing guidance (A0) and improved website guidance (A1).

Current information requirements primarily involve:

- Authoritative financial aid information approved for public access.
- Federal loan acceptance instructions and associated resources.
- Relevant forms, deadlines, and required student actions.
- Official contact information and escalation pathways to Financial Aid staff.
- Content ownership, review, and update information.

The current solution direction prioritizes improvements to existing institutional guidance rather than collection or processing of personalized financial aid records.

Data management considerations include:

- Use authoritative and appropriately maintained institutional and government information sources.
- Obtain review of proposed guidance from authorized Financial Aid personnel.
- Maintain traceability to official information sources where appropriate.
- Establish responsibility for reviewing, correcting, and updating guidance.
- Ensure outdated or inaccurate information can be identified and corrected.
- Avoid collecting student-specific information where public guidance is sufficient.
- Use synthetic scenarios or appropriately authorized information during comparative evaluation of A0 and A1.

Personalized next-action information, access to protected financial aid records, and integrations with institutional student information systems should not be assumed to be necessary.

If future evidence justifies these capabilities, the associated data requirements, classification, access permissions, integrations, and safeguards must be evaluated before implementation.

Automated eligibility determinations, financial aid award decisions, and actual financial aid transactions remain outside the current product scope.

#### Replacement and Future Products

Newly selected products should establish their own data requirements through discovery and solution validation.

Product teams should identify:

- Required information and its intended purpose.
- Authoritative information sources and responsible data owners.
- Applicable classifications and access restrictions.
- Data collection, processing, storage, and integration requirements.
- Data quality and availability requirements.
- Appropriate retention and disposal procedures.
- Potential dependencies on existing institutional or shared capabilities.

Replacement products should not automatically inherit the data requirements or integrations of retired products.

### Data Ownership

- Identify responsible data owners for major institutional information sources.
- Obtain appropriate data-owner authorization before accessing protected University records.
- Maintain clear responsibility for data quality, appropriate use, and access decisions.
- Distinguish institutional data ownership from technical administration and database maintenance.
- Establish responsibility for maintaining product-generated information and derived datasets.
- Identify accountable operational owners before committing to implementation.
- Coordinate changes to authoritative institutional information with the responsibile University personnel.

### Data Inventory and Traceability

Where applicable, product teams should maintain a proportionate inventory or data catalog documenting:

- Data sources and their authoritative status.
- Business purposes and responsible owners.
- Applicable information classifications.
- Access and authorization requirements.
- Collection, processing, storage, and integration methods.
- Significant transformations and derived information.
- Data quality, freshness, and availability requirements.
- Retention and disposal requirements.
- Known limitations and unresolved assumptions.

Documentation should be sufficient to support architectural review, governance, maintenance, and continuity between development cohorts.

### Shared Data

- Use consistent identifiers and definitions for entities referenced across multiple products where common requirements exist.
- Maintain authoritative sources to prevent conflicting or duplicated records.
- Share information through controlled interfaces rather than unrestricted cross-product database access.
- Avoid introducing shared data structures unless there is a validated cross-product need.
- Reassess shared data requirements when products are introduces, redirected, retired, or replaced.

Common data governance does not require common physical storage, identical data models, or cross-product data sharing.

## 5. Data Access and Integration

### Access Control

- Apply least privilege to user, application, and database permissions.
- Restrict access according to data classification, module responsibilities, and authorized business needs.
- Enforce business-specific and record-level authorization within the responsible product or institutional system.
- Prevent unauthorized modification or retrieval of unrelated module data.
- Protect administrative and database-management privileges through appropriate controls.
- Review access permissions when responsibilities change or products are discontinued.

### Controlled Data Access

- Keep data-access responsibilities within defined product and institutional system boundaries.
- Use approved interfaces for communication between products and institutional systems.
- Use shared Data Access and Integration capabilities where common integration functionality is justified.
- Prevent front-end interfaces from directly accessing protected database resources.
- Validate requests and information exchanged between components.
- Restrict access to authoritative records according to approved permissions and intended use.
- Avoid introducing new access pathways where existing institutional capabilities are sufficient.

### External Integrations

- Identify required University and external data sources during product validation.
- Confirm authorization, technical feasibility, and appropriate data-use permissions.
- Apply secure communication and data-handling practices.
- Document significant integration dependencies, limitations, and risks.
- Avoid unnecessary external transfer of protected University information.
- Evaluate external service providers, including AI services, for appropriate information-handling and retention practices before use.
- Establish procedures for handling integration failures, unavailable information, and changes to external interfaces.

Proposed integrations should not be treated as approved solely because they appear in a product roadmap, business case, or prototype.

### Auditing and Traceability

- Record significant access to sensitive information and relevant data modifications where applicable.
- Support traceability of administrative and security-related operations.
- Protect audit records from unauthorized access or changes.
- Avoid storing unnecessary confidential information in logs.
- Establish appropriate ownership, access restrictions, and retention requirements for audit records.
- Maintain appropriate traceability of significant information sources and date-processing activities.

Auditing requirements should reflect the sensitivity of the information and the risks associated with the selected product functionality.

## 6. Data Quality and Lifecycle Management

### Data Quality

- Maintain accurate, complete, consistent, and reliable information.
- Apply appropriate validation when collecting, updating, processing, or exchanging data.
- Identify authoritative sources and processes for correcting inaccurate records.
- Document significant assumptions and limitations affecting data reliability.
- Establish appropriate requirements for data accuracy, freshness, completeness, and availability.
- Distinguish observed, estimated, simulated, and unavailable information where applicable.
- Evaluate the quality and limitations of derived information, including AI-generated results.
- Communicate material information limitations to users where they could affect decisions.

Product-specific data quality requirements should reflect the intended use of the information.

For Parking, data quality considerations include occupancy-detection accuracy, update delays, environmental reliability, and whether detected spaces are genuinely usable.

For Campus Aid Compass, data quality considerations include the accuracy, completeness, accessibility, and currency of official guidance and associated resources.

### Data Minimization

- Collect and store only information needed for validated product functionality.
- Avoid unnecessary duplication of sensitive records.
- Limit the disclosure of personal information through reports, interfaces, and integrations.
- Prefer aggregated or de-identified information when suitable for the intended purpose.
- Evaluate whether raw information can be processed without persistent storage.
- Avoid collecting protected information where publicly available or less sensitive information is sufficient.
- Reassess collection and storage requirements when product scope changes.

### Storage and Protection

- Apply appropriate encryption and access controls based on information sensitivity.
- Use approved storage locations and technical safeguards for protected institutional information.
- Maintain appropriate separation between public and protected data.
- Protect backups and other copies according to the sensitivity of the underlying information.
- Restrict access to stored information according to authorized operational responsibilities.
- Evaluate storage capacity, availability, maintenance, and lifecycle costs before implementation.

### Retention and Disposal

- Establish retention requirements based on applicable University policies and operational needs.
- Avoid retaining information longer than necessary or authorized.
- Apply appropriate data sanitization and disposal procedures.
- Evaluate retention requirements and for raw data, derived information, logs, backups, and other copies.
- Preserve necessary documentation and decision records when products are discontinued.
- Review whether datasets associated with retired products remain necessary or should be securely disposed of.
- Coordinate archival and disposal activities with the appropriate information owners and authorized personnel.

Retirement of a product does not automatically authorize deletion or unrestricted retention of its associated information.

### Backup and Recovery

Where products introduce persistent storage or operational data-management responsibilities:

- Establish backup and recovery requirements based on information sensitivity and operational importance.
- Protect backups against unauthorized access, modification, and loss.
- Define appropriate recovery objectives and responsibilities.
- Evaluate recovery procedures before operational implementation.
- Avoid unnecessary duplication of information already maintained and protected by authoritative institutional systems.

Backup and recovery infrastructure should not be introduced where existing institutional capabilities sufficiently address the validated requirements.

## 7. Prototype Data Requirements

Product teams should demonstrate proposed functionality without unnecessarily handling protected University information.

- Use synthetic or approved public datasets during initial development and evaluation.
- Do not use real confidential student, faculty, financial, or other protected information without explicit authorization.
- Identify expected data sources, classifications, and access restrictions during design.
- Document assumptions where actual University data or integrations are unavailable.
- Clearly distinguish simulated data from information collected through validated operational processes.
- Evaluate data protection and authorization requirements before expanding prototype functionality.
- Document significant limitations affecting the representatives or reliability of prototype data.
- Ensure prototype data, outputs, and associated artifacts remain subject to appropriate access and retention requirements.

For camera-based or AI-supported prototypes, teams should use appropriately authorized test data and evaluate accuracy, environmental limitations, and privacy implications before proposing operational collection.

For products involving improvements or institutional guidance, teams should use authoritative public information and synthetic stakeholder scenarios where appropriate.

Prototype data structures may demonstrate anticipated relationships without representing approved access to production University systems.

## 8. Architectural Responsibilities

### CTO/CIO

- Coordinates portfolio-level data architecture and cross-product dependencies.
- Supports consistent architectural boundaries, justified reuse, and cost-efficient design.
- Reviews proposed changes affecting shared data structures, storage, or integrations.
- Ensures data architecture documentation reflects current product directions and validated requirements.
- Supports evaluation of data-related feasibility, risks, and lifecycle requirements during portfolio reviews.

### Data Architect, Where Assigned

- Supports identification and documentation of information sources, data models, ownership, and dependencies.
- Advises on data quality, integration, storage, traceability, and lifecycle management.
- Coordinates appropriate data architecture standards and product-specific data design.
- Identifies unnecessary duplication, conflicting records, and unjustified shared data requirements.
- Supports evaluation of data architecture changes as products evolve.
- 
### Security/AI Architect

- Evaluates data classification, access control, privacy, and security requirements.
- Advises on appropriate safeguards and integration risks.
- Supports assessment of sensitive data usage and AI-related information handling.
- Reviews risks associated with external services, camera-based data collection, derived information, and other proposed processing activities.
- Supports evaluation of applicable retention, protection, and authorization requirements.

### Product IT/AI Leads and Development Teams

- Identify product-specific information requirements and data sources.
- Document proposed data models, interfaces, and dependencies where applicable.
- Enforce appropriate product-specific data access and business rules within established governance boundaries.
- Evaluate data quality and document significant limitations.
- Report unresolved data ownership, quality, authorization, or security concerns.
- Maintain appropriate data-related documentation for product continuation, transition, or archival.

### University Data Owners and Authorized Personnel

- Retain authority over access to institutional information within their responsibilities.
- Provide required approvals for protected data access and use.
- Support clarification of data ownership, classification, and applicable restrictions.
- Retain applicable authority over authoritative institutional records, information sources, and associated maintenance processes.
- Establish or approve applicable data retention, access, and operational requirements.

Course-level architectural or portfolio approval does not replace required institutional data-owner authorization.

## 9. Current Status and Next Steps

**Status:** Fall 2026 final handoff - proposed data architecture remains subject to continued product validation and portfolio transition

The final product directions do not establish a common database requirement or approved access to protected institutional information. Data architecture decisions should remain proportional to the requirements of continuing and newly selected products.

### Next-Cohort Data Architecture Priorities

| Product or Area | Priority |
|---|---|
| Parking | Validate information sources, occupancy-detection data quality, update frequency, camera data requirements, privacy implications, retention requirements, and potential parking system integrations. |
| Grading | Preserve relevant data architecture findings and safeguards. Following approval of the Stop/Replace recommendation, remove unjustified active data dependencies and review retained artifacts for appropriate access and retention. |
| Campus Aid Compass | Validate authoritative information sources, content accuracy, ownership, review responsibilities, and maintenance requirements. Determine whether A0 or A1 can address stakeholder needs without introducing new data collection or storage. |
| Replacement Product | Identify required information sources, classification, ownership, access restrictions, and data architecture requirements through independent product discovery. |
| Shared Data and Infrastructure | Reassess whether continuing and newly selected products have validated requirements for shared data structures, integrations, or storage infrastructure. |
| Data Governance | Maintain applicable classification, access control, data quality, privacy, retention, and traceability expectations while refining product-specific requirements. |

### Pending Decisions

- Validated product-specific information requirements and authoritative data sources.
- Required data collection, processing, and storage methods.
- Final data models and relationships where applicable.
- Whether shared database infrastructure or a common data architecture implementation is justified.
- Approved integrations with existing University systems.
- Data ownership and authorization for specific institutional records.
- Product-specific data quality, freshness, and availability requirements.
- Camera data processing, retention, and privacy requirements for Parking.
- Content ownership and maintenance requirements for Campus Aid Compass.
- Retention, backup, recovery, and operational requirements.
- Testing and validation of access controls and data quality.

The next cohort should review this document alongside the Portfolio Strategy Brief, portfolio roadmap, final product deliverables, and related architectural documentation.

The data architecture should continue to evolve as product requirements, technical feasibility, institutional authorization, and operational responsibilities become clearer.

**Important:** This document establishes proposed data architecture and management expectations rather than an approved database design, integration specification, or authorization to access institutional information.
