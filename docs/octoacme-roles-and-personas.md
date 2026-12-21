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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters and Delivery Facilitators protect the team's delivery rhythm, facilitate ceremonies, and help the team continuously improve. They focus on team-level flow and impediment removal rather than replacing Product or Project Manager accountability.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives
- Identify and remove team-level impediments
- Coach the team on agreed delivery practices and healthy collaboration
- Improve flow, predictability, and team self-management
- Escalate persistent dependencies and risks to the Project Manager

### Goals
- Maintain a sustainable and predictable delivery cadence
- Reduce avoidable delays and recurring process friction
- Strengthen team ownership and continuous improvement

### Typical Communication
- Daily standups and delivery ceremonies
- Impediment logs and flow metrics
- Retrospective action items

### Interaction with Existing Roles
- With **Developers**, the facilitator helps resolve workflow blockers and improves team practices.
- With the **Product Manager**, the facilitator protects backlog readiness and keeps prioritization discussions connected to team capacity.
- With the **Project Manager**, the facilitator shares team health, delivery impediments, dependencies, and risks for coordinated escalation.

---

## Quality Assurance Leads

### Role Summary
Quality Assurance Leads own the test approach and help the team make quality and acceptance readiness visible. They ensure testing is planned, evidence-based, and aligned with customer and business expectations.

### Responsibilities
- Define and maintain the test strategy and quality metrics
- Plan functional, integration, end-to-end, and regression testing
- Coordinate defect triage and acceptance readiness
- Review acceptance criteria for testability
- Perform or coordinate manual and exploratory testing

### Goals
- Prevent defects from reaching production
- Provide clear and early quality feedback
- Ensure delivery meets documented acceptance criteria

### Typical Communication
- Test plans and defect reports
- QA readiness reviews
- Quality signals in delivery and release syncs

### Interaction with Existing Roles
- With **Developers**, QA coordinates test design, defect reproduction, fixes, and regression coverage.
- With the **Product Manager**, QA validates that acceptance criteria express measurable customer and business outcomes.
- With the **Project Manager**, QA reports quality risks, blockers, release readiness, and required mitigation.

---

## Business Analysts

### Role Summary
Business Analysts clarify and trace business needs to actionable requirements. They help stakeholders, Product, and delivery teams agree on what should be delivered and why.

### Responsibilities
- Facilitate requirements discovery and stakeholder workshops
- Document process flows, requirements, constraints, and dependencies
- Maintain requirements and acceptance traceability
- Clarify ambiguities and conflicting stakeholder needs
- Support impact analysis for scope or process changes

### Goals
- Convert broad stakeholder needs into clear, validated requirements
- Reduce rework caused by ambiguity or missed dependencies
- Improve traceability from objectives to delivered functionality

### Typical Communication
- Requirements and process documentation
- Stakeholder workshops and clarification sessions
- Backlog refinement and impact assessments

### Interaction with Existing Roles
- With the **Product Manager**, the analyst provides evidence and analysis for prioritization and scope decisions.
- With **Developers**, the analyst clarifies workflows, rules, data, and edge cases during implementation.
- With the **Quality Assurance Lead**, the analyst translates requirements into testable scenarios and acceptance evidence.
- With the **Project Manager**, the analyst identifies requirement changes, dependencies, and related schedule or risk impacts.

---

## Release Managers / Release Coordinators

### Role Summary
Release Managers or Release Coordinators own the end-to-end release coordination process. They create a consistent path from release readiness through deployment, verification, rollback, and stakeholder communication.

### Responsibilities
- Coordinate release calendars and deployment windows
- Verify that CI, security checks, acceptance criteria, and approvals are complete
- Maintain release, rollback, and communication plans
- Coordinate deployment and post-release verification
- Facilitate release decisions and escalation

### Goals
- Reduce release risk and deployment surprises
- Improve release predictability and observability
- Ensure stakeholders receive timely and accurate release information

### Typical Communication
- Release checklists and go/no-go reviews
- Deployment and rollback plans
- Release notes and post-deployment reports

### Interaction with Existing Roles
- With **Developers** and QA, the release coordinator confirms implementation, test evidence, security checks, and rollback readiness.
- With the **Product Manager**, the coordinator aligns release content, customer impact, and communication.
- With the **Project Manager**, the coordinator manages timing, dependencies, risk, and stakeholder decisions.
- With Support / Customer Success, the coordinator prepares operational readiness and customer-facing updates.

---

## Support / Customer Success Representatives

### Role Summary
Support and Customer Success Representatives represent operational and customer perspectives throughout delivery. They help teams understand real-world usage, feedback, and support impacts.

### Responsibilities
- Provide customer feedback and recurring issue themes
- Support release readiness and customer communication
- Document operational impacts and known issues
- Triage customer-impacting defects and escalate incidents
- Feed validated needs into backlog prioritization

### Goals
- Improve customer experience and adoption
- Shorten feedback loops from customers to delivery teams
- Reduce surprises caused by operational or support gaps

### Typical Communication
- Customer feedback summaries
- Known issue and escalation updates
- Release announcements and support readiness checks

### Interaction with Existing Roles
- With the **Product Manager**, the representative provides evidence for roadmap and backlog decisions.
- With **Developers** and the **Quality Assurance Lead**, the representative reproduces customer issues and validates fixes or workarounds.
- With the **Project Manager** and Release Coordinator, the representative identifies operational readiness, communication, and incident dependencies.

---

## Security / Risk Representatives

### Role Summary
Security and Risk Representatives provide specialized guidance for security, compliance, and high-impact risks. They help teams design and verify controls appropriate to the work.

### Responsibilities
- Define or advise on relevant security and compliance controls
- Review high-risk designs and changes
- Assess threats, vulnerabilities, and mitigations
- Support incident triage and escalation
- Monitor security and risk action completion

### Goals
- Reduce security, compliance, and operational exposure
- Make risk decisions explicit and evidence-based
- Improve incident readiness and timely escalation

### Typical Communication
- Risk assessments and control reviews
- Security findings and remediation plans
- Incident and escalation updates

### Interaction with Existing Roles
- With **Developers**, the representative reviews designs, secure implementation, remediation, and verification evidence.
- With the **Project Manager**, the representative provides risk impact, mitigation owners, and escalation recommendations.
- With the **Product Manager**, the representative helps assess trade-offs when security or compliance constraints affect scope or priority.
- With the Quality Assurance Lead and Release Coordinator, the representative confirms required controls and security checks before release.

---

## Stakeholder / Executive Sponsors

### Role Summary
Stakeholder and Executive Sponsors provide strategic direction, organizational authority, and business accountability. They resolve high-level decisions that exceed the delivery team's authority.

### Responsibilities
- Confirm strategic goals and success measures
- Approve major scope, funding, or release trade-offs
- Remove cross-organizational barriers
- Resolve escalations with broad business impact
- Review progress against outcomes and milestones

### Goals
- Keep the project aligned with organizational priorities
- Enable timely decisions on major trade-offs
- Maintain sponsor accountability for outcomes and investment

### Typical Communication
- Milestone reviews and executive updates
- Decision and escalation forums
- Progress, risk, and benefit reports

### Interaction with Existing Roles
- With the **Product Manager**, sponsors align the product vision and investment with business outcomes.
- With the **Project Manager**, sponsors review major risks, milestones, dependencies, and decisions requiring authority.
- With **Developers**, QA, and delivery roles, sponsors engage through concise outcome and risk updates rather than routine implementation decisions.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

