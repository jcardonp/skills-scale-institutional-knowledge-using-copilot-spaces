# OctoAcme Project Management Docs

This directory is the entry point for OctoAcme's project management practices. It provides a concise view of the project lifecycle, shared roles, communication patterns, quality expectations, and the detailed guides teams use to deliver customer-focused projects.

## Process Summary

OctoAcme manages projects through a clear lifecycle: initiation validates the problem, measurable success metrics, stakeholders, timeline, risks, and resource needs; planning then turns approved work into a prioritized backlog with estimates, dependencies, acceptance criteria, milestones, a release plan, and a documented Definition of Done. Delivery progresses through a visible project board—typically Backlog, Ready, In Progress, In Review, QA, and Done—with small pull requests, issue links, test coverage, and at least one approval before merge.

Key personas provide distinct ownership. The Project Manager coordinates schedules, risks, dependencies, communication, and status reporting; the Product Manager defines outcomes, prioritizes the roadmap and backlog, and measures customer and business value; Developers implement and test features and participate in design and code reviews; and QA validates acceptance criteria. Stakeholders provide approvals and inputs, while named teams collaborate through clear ownership and escalation paths.

Communication follows regular, predictable rhythms, including daily standups for progress and blockers, twice-weekly delivery team standups or an agreed alternative, weekly PM–Product Manager alignment and delivery syncs, monthly stakeholder updates, demos at milestones, and ad-hoc escalations. Risks and dependencies are maintained in a shared register with impact, likelihood, ownership, mitigation, and status. Blockers move from team triage to the PM and Product Lead, dependent teams, and sponsors when business impact is significant, with weekly status reports and a single source of truth for project information.

Quality is built into planning and execution rather than deferred to release. Teams use unit and integration tests, end-to-end smoke tests for critical flows, CI-based automated tests and security scanning, and manual QA when feature acceptance requires it. Pre-release requirements include completed acceptance criteria, passing CI and scans, release notes, rollback or mitigation plans, and prepared smoke tests. Releases use staged deployment verification and post-deployment checks, while incidents trigger on-call response, rollback when needed, and blameless retrospectives. After sprints, releases, milestones, or incidents, teams document what went well, improvement opportunities, and prioritized, owned action items with deadlines for continuous improvement.

## Documentation

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution and Tracking](octoacme-execution-and-tracking.md)
- [Risks and Communication](octoacme-risks-and-communication.md)
- [Release and Deployment](octoacme-release-and-deployment.md)
- [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](octoacme-roles-and-personas.md)
