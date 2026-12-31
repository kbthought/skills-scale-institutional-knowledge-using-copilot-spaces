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
Release Managers coordinate release readiness and execution, making sure the required quality, operational, and communication steps are completed before a release.

### Responsibilities
- Maintain the release schedule, readiness checklist, and go/no-go inputs
- Coordinate deployment plans, verification steps, and rollback preparedness
- Track release dependencies and unresolved readiness risks
- Coordinate release notes and stakeholder announcements

### Goals
- Deliver predictable releases with clear ownership and minimal disruption
- Ensure verification, support readiness, and rollback plans are in place

### Typical Communication
- Release plans, readiness checklists, and go/no-go summaries
- Deployment coordination and post-release verification updates

### Interactions with Other Roles
- **Project Managers**: Align release timing, dependencies, risks, and stakeholder updates
- **Product Managers**: Confirm release scope, customer impact, and announcement priorities
- **Developers and Technical Leads**: Coordinate deployment procedures, technical readiness, and rollback plans
- **QA Engineers / Testers**: Confirm test completion, acceptance results, and release-blocking defects
- **Support / Customer Success Leads**: Prepare customer-facing guidance and support coverage
- **Operations / SRE Representatives and Security Engineers**: Confirm operational and security readiness

---

## Security Engineer

### Role Summary
Security Engineers help teams identify and reduce security risks throughout discovery, design, implementation, testing, and incident response.

### Responsibilities
- Define or clarify security requirements and threat-model relevant changes
- Review designs and implementation for security risks and recommend mitigations
- Coordinate security testing and track findings through resolution
- Advise on security incident response and applicable security processes

### Goals
- Reduce the likelihood and impact of security issues
- Make security expectations clear, testable, and part of delivery planning

### Typical Communication
- Security requirements, threat-model findings, and risk assessments
- Security review feedback, findings, and mitigation status
- Incident coordination through the approved security response process

### Interactions with Other Roles
- **Technical Leads / Architects and Developers**: Review architecture and implementation choices and agree on mitigations
- **QA Engineers / Testers**: Coordinate security test coverage and confirm findings are addressed
- **Project Managers**: Surface security risks, owners, and mitigation timelines for project tracking and escalation
- **Product Managers**: Explain security trade-offs and help prioritize risk-reduction work
- **Support / Customer Success Leads**: Coordinate approved customer communications when security issues affect customers
- **Operations / SRE Representatives**: Coordinate security monitoring and technical response during incidents

---

## Data Analyst / Data Steward

### Role Summary
Data Analysts and Stewards help teams define meaningful measures, validate data quality, and ensure project data is handled responsibly. Depending on project size, these responsibilities may be held by one person or split between roles.

### Responsibilities
- Define measurement plans and clarify how success metrics will be calculated
- Specify and validate instrumentation and data quality requirements
- Review data definitions, access, retention, and responsible-use considerations
- Analyze outcomes and communicate limitations in the available evidence

### Goals
- Provide trustworthy evidence for product and project decisions
- Ensure metrics are relevant, interpretable, and responsibly collected

### Typical Communication
- Measurement plans, metric definitions, and data-quality checks
- Analysis summaries and dashboards with assumptions and caveats

### Interactions with Other Roles
- **Product Managers**: Align measures to intended outcomes and interpret results
- **Developers**: Define and validate instrumentation and data collection requirements
- **QA Engineers / Testers**: Verify data flows, event behavior, and metric calculations
- **Project Managers**: Surface measurement dependencies and data-related risks in plans and status updates
- **Stakeholders**: Explain results, data limitations, and implications for decisions
- **Security Engineers**: Align data handling with security and access requirements

---

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters or Delivery Facilitators help teams use effective planning and coordination practices, remove impediments, and improve delivery flow. This is a facilitation role and does not replace the Project Manager's accountability for overall schedule, risks, and stakeholder communication.

### Responsibilities
- Facilitate standups, iteration planning, reviews, and retrospectives as agreed by the team
- Help identify and resolve team-level impediments or route them to the right owner
- Support clear, ready backlog items and visible work-in-progress
- Help the team inspect delivery practices and follow up on improvement actions

### Goals
- Improve collaboration, focus, and predictability without adding unnecessary process
- Ensure blockers and improvement actions have clear owners and next steps

### Typical Communication
- Ceremony notes, impediment tracking, and action-item follow-up
- Team workflow observations and improvement proposals

### Interactions with Other Roles
- **Project Managers**: Coordinate facilitation, team-level blockers, and cross-team escalations while keeping project accountability clear
- **Product Managers**: Support backlog refinement and ensure priorities and acceptance expectations are understood
- **Developers and QA Engineers / Testers**: Facilitate planning and collaboration, and help surface blockers
- **Technical Leads / Architects**: Route technical impediments and dependencies to the appropriate decision-makers

---

## Customer Advocate / Research Lead

### Role Summary
Customer Advocates or Research Leads gather and synthesize user needs and feedback so product and delivery decisions reflect customer evidence. This role complements, rather than replaces, the ongoing customer relationship and escalation responsibilities of Support / Customer Success.

### Responsibilities
- Plan and conduct user research, interviews, or other feedback-gathering activities
- Synthesize customer needs, usability findings, and recurring themes
- Share evidence and research limitations with the project team
- Help validate proposed solutions and acceptance scenarios with representative users

### Goals
- Ensure customer problems and usability needs inform scope and prioritization
- Reduce the risk of delivering changes that do not solve the intended problem

### Typical Communication
- Research plans, interview summaries, and usability findings
- Customer evidence and themes shared in discovery, planning, and reviews

### Interactions with Other Roles
- **Product Managers**: Inform problem definition, prioritization, and outcome measures with customer evidence
- **UX/UI Designers**: Collaborate on research plans, prototypes, and usability evaluation
- **Business Analysts**: Clarify customer needs and translate findings into requirements
- **Support / Customer Success Leads**: Compare research findings with support themes and coordinate customer outreach
- **QA Engineers / Testers**: Provide real-world scenarios and usability considerations for acceptance testing
- **Project Managers**: Identify research dependencies and timing needs during project planning

---

## Operations / SRE Representative

### Role Summary
Operations or Site Reliability Engineering (SRE) Representatives ensure that reliability, observability, capacity, and operational support are considered as changes are designed and released.

### Responsibilities
- Define applicable service-level, monitoring, alerting, and operational readiness expectations
- Review capacity, resilience, and recovery needs for planned changes
- Coordinate operational readiness, launch monitoring, and incident recovery
- Identify operational risks and contribute mitigations and runbook needs

### Goals
- Keep services reliable and recoverable as they change
- Ensure teams can detect, understand, and respond to production issues

### Typical Communication
- Readiness reviews, operational risk updates, and monitoring plans
- Runbooks, incident updates, and reliability or service-level reports

### Interactions with Other Roles
- **Developers and Technical Leads / Architects**: Integrate reliability and operability into design and implementation
- **QA Engineers / Testers**: Define smoke, resilience, and recovery verification appropriate to the change
- **Project Managers**: Record operational dependencies and risks, and coordinate readiness milestones
- **Release Managers**: Coordinate deployment windows, monitoring, verification, and rollback decisions
- **Security Engineers**: Coordinate monitoring and response where reliability and security incident handling intersect
- **Support / Customer Success Leads**: Align on customer-impact communication and support readiness

---

## Applying Additional Personas

These personas are available to add clarity where project needs warrant them; they are not required as separate assignments on every project. Small teams may combine responsibilities, while larger, higher-risk, or operationally complex projects should name owners for the relevant functions. When responsibilities are combined, teams should still identify the accountable owner, key collaborators, and escalation path during planning.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

