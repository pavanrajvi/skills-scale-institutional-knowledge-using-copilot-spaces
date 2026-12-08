# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Roles may be combined or shared on smaller teams; assign ownership for each activity without adding unnecessary organizational layers.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or delivery facilitators help the team use its agreed delivery cadence and workflows effectively. This facilitation role supports team ownership; it does not replace the Project Manager's accountability for the overall plan, risks, or stakeholder reporting.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives as agreed by the team
- Help surface and remove impediments, escalating issues that need decisions or outside help
- Encourage clear, ready backlog items and visible work-in-progress
- Support continuous improvement and make workflow agreements explicit

### Goals
- Help the team maintain a sustainable, predictable flow of work
- Resolve or escalate blockers promptly
- Enable useful retrospectives and practical follow-through

### Typical Communication
- Team ceremonies and blocker follow-ups
- Coordination with Project Managers on dependencies and delivery risks
- Backlog readiness discussions with Product Managers

### Interactions with Existing Personas
- **Developers:** surface blockers, support capacity-aware planning, and help improve team workflows without directing technical implementation.
- **Product Managers:** clarify whether backlog items are sufficiently understood and facilitate discussion of priority or scope trade-offs; the Product Manager retains product-priority decisions.
- **Project Managers:** coordinate on dependencies, impediments, and delivery risks; the Project Manager retains ownership of the integrated project plan and stakeholder status.

---

## UX / Design Leads

### Role Summary
UX or design leads shape user flows and interaction patterns, and help teams validate that proposed solutions are usable and accessible for their intended users.

### Responsibilities
- Translate user needs and research into flows, prototypes, and design guidance
- Align interaction patterns and accessibility considerations across the experience
- Validate designs with users or other appropriate feedback methods
- Explain design intent and constraints to delivery partners

### Goals
- Deliver coherent, usable, and accessible experiences
- Identify usability risks early enough to inform scope and design decisions
- Keep design decisions connected to user needs and product outcomes

### Typical Communication
- Design reviews, prototypes, and design-system documentation
- Research and usability findings shared with Product Managers and stakeholders
- Implementation discussions and handoff with Developers

### Interactions with Existing Personas
- **Developers:** explain design intent, discuss technical feasibility and edge cases, and collaborate on implementation trade-offs.
- **Product Managers:** connect user needs and research to product scope and priorities; Product Managers retain accountability for product outcomes and prioritization.
- **Project Managers:** identify design dependencies, review timing, and validation milestones that affect the delivery plan.

---

## QA Leads / Test Managers

### Role Summary
QA leads or test managers coordinate the test approach and acceptance validation, helping the team identify quality risks throughout delivery rather than only at release time.

### Responsibilities
- Define a proportionate test strategy and coordinate test coverage
- Ensure acceptance criteria are testable and validation evidence is visible
- Coordinate exploratory, integration, and regression testing as appropriate
- Track defects, communicate quality risks, and verify fixes

### Goals
- Provide timely evidence that agreed requirements and quality expectations are met
- Find significant defects and risks early
- Make release quality status and remaining limitations clear

### Typical Communication
- Test plans, test results, and defect reports
- Acceptance-readiness discussions with Product Managers and Developers
- Quality-gate and schedule-risk updates with Project Managers and Release Managers

### Interactions with Existing Personas
- **Developers:** collaborate on testability, automation, defect reproduction, and fix verification; Developers remain responsible for the quality of their implementation and tests.
- **Product Managers:** clarify acceptance criteria and expected behavior; Product Managers decide whether product outcomes meet the intended need.
- **Project Managers:** report quality gates, unresolved defects, and schedule implications so risks can be managed transparently.
- **Release Managers:** provide test and acceptance evidence, including smoke-test readiness, to inform release decisions.

---

## Security Leads

### Role Summary
Security leads advise on security requirements and threat risks, and coordinate appropriate review and remediation for the project. They work with established security policies and incident processes.

### Responsibilities
- Identify relevant security requirements, threats, and sensitive data considerations
- Advise on secure design and implementation and coordinate security review
- Work with QA and Developers to validate and remediate security findings
- Escalate critical risks and compliance concerns through the appropriate channels

### Goals
- Reduce security exposure and resolve material findings before release
- Make security requirements and residual risks visible to decision-makers
- Integrate proportionate security checks into delivery

### Typical Communication
- Threat and risk reviews, security requirements, and remediation tracking
- Findings shared with Developers and QA through approved channels
- Security risk and release-control updates with Project and Release Managers

### Interactions with Existing Personas
- **Developers:** advise on secure design and implementation and coordinate remediation; Developers implement and maintain the resulting changes.
- **Product Managers:** explain security implications of product choices and help factor security requirements into scope and acceptance criteria.
- **Project Managers:** communicate security-related dependencies, compliance concerns, and critical risks for project tracking and escalation.
- **QA Leads / Test Managers:** coordinate security validation and make findings available for appropriate test coverage.
- **Release Managers:** confirm required security controls and communicate unresolved risks that affect release readiness.

---

## Data / Analytics Leads

### Role Summary
Data or analytics leads define how product outcomes will be measured and help ensure instrumentation and analysis provide trustworthy evidence for decisions.

### Responsibilities
- Define metrics and measurement approaches with product partners
- Specify event or telemetry needs and coordinate data-quality checks
- Validate analyses, document assumptions, and communicate findings
- Identify privacy or data-governance considerations and engage relevant specialists

### Goals
- Make success measures understandable and actionable
- Provide reliable evidence about product outcomes
- Identify instrumentation gaps early enough to address them during delivery

### Typical Communication
- Metric definitions, instrumentation specifications, and analysis summaries
- Collaboration with Developers on telemetry and data quality
- Outcome reporting with Product Managers and Project Managers

### Interactions with Existing Personas
- **Developers:** define event and telemetry requirements, discuss implementation, and validate data quality.
- **Product Managers:** align metrics with intended outcomes and provide evidence to inform product decisions; Product Managers retain accountability for product priorities.
- **Project Managers:** contribute measurable outcomes and evidence to progress reporting and project reviews.

---

## Support / Operations Leads

### Role Summary
Support or operations leads represent the needs of teams that operate and support the service. They bring operational constraints and customer-impact information into delivery and help prepare teams for production changes.

### Responsibilities
- Identify operational readiness needs, support procedures, and known limitations
- Share relevant production issues, incidents, and customer feedback
- Coordinate operational monitoring, handover, and escalation expectations
- Contribute to rollout and rollback readiness and post-release verification

### Goals
- Make services supportable and operationally observable
- Reduce avoidable customer impact and improve incident response
- Ensure support teams understand changes and known issues before release

### Typical Communication
- Operational-readiness reviews, runbooks, and handover notes
- Incident and customer-impact summaries shared with Developers and Product Managers
- Rollout coordination with Release Managers and risk updates with Project Managers

### Interactions with Existing Personas
- **Developers:** share operational signals and incident details, and collaborate on observability, reliability improvements, and fixes.
- **Product Managers:** communicate customer feedback, impact, and recurring support needs to inform product decisions.
- **Project Managers:** identify operational dependencies and readiness risks for the project plan and stakeholder updates.
- **Release Managers:** coordinate support awareness, rollout monitoring, and rollback or mitigation procedures.

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and execution across the teams involved. They make readiness evidence and release risks visible; release approval remains with the authority defined by the project or organization.

### Responsibilities
- Coordinate release scope, readiness reviews, and deployment windows
- Confirm that required acceptance, CI, security, smoke-test, and operational checks have owners and evidence
- Ensure rollout, verification, communication, and rollback or mitigation plans are prepared
- Coordinate release status and follow-up of issues during rollout

### Goals
- Deliver controlled, observable releases with clear ownership
- Ensure decision-makers understand readiness, risks, and rollback options
- Minimize disruption and improve release coordination

### Typical Communication
- Release plans, readiness checklists, and deployment-window coordination
- Status updates with Project Managers, Developers, QA, and Support / Operations
- Release announcements and post-deployment verification summaries

### Interactions with Existing Personas
- **Developers:** coordinate candidate readiness, required fixes, and deployment support.
- **Product Managers:** confirm release scope, acceptance status, and timing of product or stakeholder communications.
- **Project Managers:** align release dates, dependencies, and risks with the integrated plan; Project Managers retain overall project coordination.
- **QA Leads / Test Managers:** review acceptance and smoke-test evidence and unresolved quality risks.
- **Support / Operations Leads:** confirm operational handover, monitoring, rollout communications, and rollback readiness.
- **Security Leads:** verify required security controls and understand any unresolved security risks before release decisions.

---

## Applying These Personas
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise. Each persona can also be used as a persona prompt for Copilot Spaces.
- Not every project needs a separate person for every role. Teams may combine roles based on size and risk, but should name an owner for each critical responsibility and make decision authority explicit.
- These role descriptions complement the process documents; they do not replace team-specific policies, approval paths, or incident and security runbooks.
