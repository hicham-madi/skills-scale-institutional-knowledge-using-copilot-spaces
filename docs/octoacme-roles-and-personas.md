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

## UX/UI Designers and Researchers

### Role Summary
UX/UI Designers and Researchers represent users and translate evidence into usable, accessible designs. They help align customer needs with viable product solutions.

### Responsibilities
- Plan and conduct user research, usability testing, and validation
- Define information architecture, interaction flows, prototypes, and visual specifications
- Document accessibility and usability requirements
- Collaborate on acceptance criteria and communicate design decisions and constraints
- Validate design assumptions during discovery and after implementation

### Goals
- Improve usability, accessibility, and customer value
- Build shared understanding of user needs and solution trade-offs
- Reduce the risk of building solutions that do not meet customer needs

### Typical Communication
- Research findings, prototypes, and design decisions shared with Product Managers
- Design reviews and implementation questions raised with Developers
- Research, design review, and handoff milestones coordinated with Project Managers

### Interactions with Existing Roles
- Partner with Product Managers to inform problem statements, identify priorities, and validate outcomes.
- Work with Developers to clarify design intent and ensure feasible, accessible implementation.
- Coordinate research, design reviews, and handoffs with Project Managers and escalate resulting dependencies or risks.

---

## Engineering Leads and Architects

### Role Summary
Engineering Leads and Architects provide technical direction, engineering standards, and architectural guidance while enabling the team to deliver maintainable systems.

### Responsibilities
- Define technical approaches and architecture for complex or cross-cutting work
- Guide estimates, implementation sequencing, code quality, and technical standards
- Identify technical dependencies, risks, constraints, and mitigation options
- Review significant designs and help resolve engineering trade-offs
- Improve engineering capability through guidance, mentoring, and reviews

### Goals
- Improve system reliability, scalability, maintainability, and delivery predictability
- Align technical decisions with product and operational constraints
- Surface and address technical risks early

### Typical Communication
- Architecture and technical design reviews with Developers and stakeholders
- Feasibility and trade-off discussions with Product Managers
- Technical dependency and risk updates coordinated with Project Managers

### Interactions with Existing Roles
- Mentor and align Developers on technical approaches, quality standards, and implementation decisions.
- Work with Product Managers to explain feasibility, scope trade-offs, and technical sequencing.
- Support Project Managers by identifying technical dependencies, risks, milestones, and escalation needs.

---

## QA and Test Engineers

### Role Summary
QA and Test Engineers establish quality expectations and validate that delivered work meets acceptance criteria and release standards.

### Responsibilities
- Define test strategy, test plans, coverage, and quality entry and exit criteria
- Perform or coordinate functional, integration, regression, and end-to-end testing
- Validate acceptance criteria and communicate defects, quality risks, and readiness
- Collaborate on test automation and continuous quality improvements
- Coordinate integration and release testing

### Goals
- Detect defects early and reduce release risk
- Provide clear, evidence-based quality and release-readiness signals
- Improve testability and sustainable automated coverage

### Typical Communication
- Test plans and defect reports shared with Developers
- Acceptance criteria and quality-risk reviews with Product Managers
- Readiness, dependencies, unresolved defects, and release blockers escalated through Project Managers

### Interactions with Existing Roles
- Partner with Developers to refine testability and resolve defects.
- Confirm acceptance criteria and validate release scope with Product Managers.
- Report quality status and required decisions to Project Managers and participate in release-readiness reviews.

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads define how project outcomes are measured, ensure reliable instrumentation, and turn project data into actionable evidence.

### Responsibilities
- Define metric plans, event requirements, dashboards, and measurement methods
- Validate data quality and the interpretation of success metrics
- Analyze releases and experiments and communicate findings and limitations
- Support stakeholder reviews with evidence-based updates
- Define data collection needed to validate product outcomes

### Goals
- Establish trustworthy measurement for product and project outcomes
- Enable data-informed prioritization and iteration
- Demonstrate the impact of delivered work

### Typical Communication
- Metric definitions and reporting plans shared with Product Managers
- Instrumentation requirements and implementation reviews conducted with Developers
- Success signals, findings, and measurement risks shared with Project Managers

### Interactions with Existing Roles
- Align success metrics and analytical questions with Product Managers.
- Work with Developers to implement and validate instrumentation, data pipelines, and dashboards.
- Provide outcome evidence and delivery metrics to Project Managers for project reviews and stakeholder communications.

---

## Operations and Site Reliability Engineers

### Role Summary
Operations and Site Reliability Engineers provide operational readiness, deployment expertise, monitoring, incident response, and rollback support.

### Responsibilities
- Plan deployments and operational readiness
- Define observability, alerting, service-level, capacity, and runbook requirements
- Coordinate smoke tests, release verification, rollback, and operational handoffs
- Participate in incident response and post-incident improvement
- Communicate operational risks and readiness for release

### Goals
- Improve availability, resilience, and recovery
- Make releases observable and reversible
- Reduce operational risk and mean time to recovery

### Typical Communication
- Operational requirements and runbooks reviewed with Developers and QA
- Deployment timing and customer impact aligned with Product Managers
- Readiness, incidents, and rollback decisions coordinated with Project Managers

### Interactions with Existing Roles
- Partner with Developers and QA to validate deployability, monitoring, smoke tests, and rollback procedures.
- Coordinate release timing and operational impact with Product Managers.
- Provide Project Managers with readiness, incident, and dependency updates for milestone decisions and escalation.

---

## Security and Privacy Leads

### Role Summary
Security and Privacy Leads ensure that project decisions address applicable security, privacy, compliance, and risk requirements.

### Responsibilities
- Review designs and plans for threat, privacy, compliance, and control requirements
- Recommend controls and validate that critical security or privacy concerns are addressed
- Coordinate vulnerability, incident, and high-risk escalation paths
- Maintain evidence for required reviews and approvals
- Help teams identify security and privacy risks early

### Goals
- Reduce security and privacy risk
- Embed control requirements early in planning and delivery
- Ensure transparent, timely escalation of material risks

### Typical Communication
- Security and privacy requirements shared with Product Managers and Developers
- Risk and control reviews coordinated with Project Managers
- Findings, vulnerabilities, and required approvals documented in project or security artifacts

### Interactions with Existing Roles
- Advise Product Managers on compliance constraints and risk-informed trade-offs.
- Work with Developers and QA to define and verify controls and test coverage.
- Flag material risks and required approvals to Project Managers for tracking and escalation through established paths.

---

## Role Allocation Guidance

A project may assign more than one role to a person or combine closely related responsibilities. A title does not determine accountability: for every responsibility, the team should identify an explicit owner and the appropriate reviewers or approvers. Project Managers coordinate these arrangements while the team follows the responsibilities and decision boundaries documented here.

- Small teams may combine UX/research, data/analytics, QA, operations, or security responsibilities with existing roles.
- Engineering architecture and release operations should not remain implicit; assign them to a named owner or a clearly defined review group.
- Sensitive security, privacy, compliance, release, or customer-impact decisions should include the relevant specialist or an approved escalation owner.
- Role assignments and handoff owners should be recorded in project planning artifacts and reviewed when scope or risk changes.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
