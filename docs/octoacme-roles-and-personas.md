# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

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

## Release Manager

### Role Summary
Release Managers coordinate release readiness, deployment, verification, and rollout communications. They provide a single accountable owner for moving approved changes into production.

### Responsibilities
- Define and maintain release readiness criteria
- Coordinate deployment windows, approvals, and rollback plans
- Track release dependencies and outstanding release risks
- Verify smoke tests and post-deployment checks
- Communicate release status and outcomes to stakeholders and support teams

### Goals
- Reduce deployment risk and unplanned downtime
- Ensure releases have clear ownership and repeatable verification
- Keep delivery commitments aligned with operational readiness

### Typical Communication
- Release planning and go/no-go reviews
- Deployment status updates and incident escalation
- Release notes and stakeholder announcements

### Interactions with Existing Roles
- Works with Project Managers to align release scope, schedule, risks, and dependencies.
- Works with Developers and QA Leads to confirm technical readiness, test completion, rollback capability, and defect status.
- Coordinates with Support/Customer Success and Stakeholders on rollout timing, known issues, and customer communications.

---

## QA Lead

### Role Summary
QA Leads define and oversee the quality strategy across projects. They establish test coverage expectations and help teams validate that work meets acceptance criteria before release.

### Responsibilities
- Define unit, integration, end-to-end, accessibility, and regression testing approaches
- Review acceptance criteria for testability and completeness
- Prioritize defects and recommend release-entry quality gates
- Coordinate manual and automated testing with delivery teams
- Report quality risks and test coverage status

### Goals
- Prevent defects from reaching production
- Improve testability and consistent acceptance validation
- Make quality status visible and actionable

### Typical Communication
- Test planning and refinement sessions
- Defect triage and quality-risk reviews
- Readiness reporting during planning and release

### Interactions with Existing Roles
- Partners with Product Managers to clarify acceptance expectations and customer-impacting quality risks.
- Works with Developers on testability, automated coverage, defect reproduction, and remediation.
- Provides Project Managers with quality status, unresolved defects, and schedule impacts.
- Coordinates with Release Managers and Security Leads on release gates and security validation.

---

## Support / Customer Success

### Role Summary
Support and Customer Success represent customer needs and operational experience. They surface recurring issues, help prepare users for change, and communicate customer impact.

### Responsibilities
- Triage and route customer-reported issues
- Share customer feedback and recurring themes with delivery teams
- Prepare support content, knowledge articles, and escalation guidance
- Monitor adoption and operational health after release
- Coordinate incident updates and customer communications

### Goals
- Improve customer satisfaction and time to resolution
- Ensure customer needs influence roadmap and backlog decisions
- Increase operational readiness for launches and changes

### Typical Communication
- Customer feedback reviews and support triage
- Launch readiness and incident updates
- Adoption and issue trend reporting

### Interactions with Existing Roles
- Works with Product Managers to prioritize customer outcomes and validate backlog decisions.
- Partners with Developers to investigate issues, provide reproduction details, and verify fixes.
- Alerts Project Managers to service-impact risks, delivery dependencies, and communication needs.
- Coordinates with Change/Stakeholder Enablement Leads on training and rollout materials and with Release Managers on customer-facing release plans.

---

## Security Lead

### Role Summary
Security Leads define security requirements and provide guidance on threats, vulnerabilities, and incident response. They help teams build security considerations into delivery and release decisions.

### Responsibilities
- Define relevant security requirements and threat review points
- Review high-risk designs, dependencies, and changes
- Coordinate vulnerability triage and remediation priorities
- Define security testing expectations and response procedures
- Communicate security incidents and residual risks

### Goals
- Reduce security exposure and remediation time
- Integrate security decisions into normal delivery workflows
- Improve consistency of incident and escalation handling

### Typical Communication
- Design and threat reviews
- Security defect and vulnerability triage
- Incident response and risk escalation

### Interactions with Existing Roles
- Advises Developers on secure design, implementation, dependencies, and remediation.
- Works with QA Leads to establish security test coverage and validate fixes.
- Helps Project Managers assess security risks, dependencies, and schedule impacts.
- Coordinates with Release Managers on security readiness and go/no-go decisions.

---

## Data / Analytics Lead

### Role Summary
Data and Analytics Leads define how project outcomes are measured and ensure delivery decisions are supported by reliable evidence.

### Responsibilities
- Translate success metrics into measurable plans
- Define event and reporting requirements
- Validate data quality and metric interpretation
- Report adoption, delivery, and outcome trends
- Recommend adjustments based on evidence

### Goals
- Make success criteria measurable and auditable
- Improve the accuracy and usefulness of project reporting
- Connect delivered features to business and customer outcomes

### Typical Communication
- Measurement planning and instrumentation reviews
- Dashboard and milestone reporting
- Retrospectives and outcome analysis

### Interactions with Existing Roles
- Works with Product Managers to clarify success metrics and interpret customer and business outcomes.
- Partners with Developers to define event schemas, instrumentation, and data-quality checks.
- Provides Project Managers with milestone evidence, delivery trends, and data-driven risk signals.
- Shares findings with Stakeholders and Support/Customer Success to inform decisions and adoption efforts.

---

## Change Manager / Stakeholder Enablement Lead

### Role Summary
Change Managers and Stakeholder Enablement Leads plan readiness, communication, training, and adoption for significant product or process changes.

### Responsibilities
- Identify affected stakeholders and change impacts
- Plan communications, training, and enablement activities
- Assess readiness and adoption barriers
- Coordinate rollout support and feedback collection
- Track adoption outcomes and follow-up actions

### Goals
- Improve stakeholder readiness and adoption
- Reduce disruption caused by new processes or products
- Ensure business value is realized after implementation

### Typical Communication
- Stakeholder readiness and impact reviews
- Training and rollout planning
- Adoption status updates and retrospectives

### Interactions with Existing Roles
- Works with Project Managers to align rollout milestones, readiness risks, and communications.
- Partners with Product Managers to translate product value into stakeholder messages and training.
- Coordinates with Support/Customer Success on user support, knowledge content, and issue escalation.
- Works with Release Managers on rollout sequencing and with Stakeholders on approval, adoption, and feedback.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

