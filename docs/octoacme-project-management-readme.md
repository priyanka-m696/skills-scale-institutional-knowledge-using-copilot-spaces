# OctoAcme Project Management Docs — README

This README is the central landing page for OctoAcme's project management process documents. It summarizes how we run projects, highlights key roles and workflows, and links to the process documents in this repository's docs/ folder.

OctoAcme manages work through a clear, lifecycle-oriented process that begins with a lightweight initiation and moves through planning, execution, release, and retrospective. Initiation uses a Project One-pager to capture the problem, success metrics, stakeholders, and a quick timeline — projects advance to planning only after success criteria and stakeholder alignment are confirmed. Planning converts approved initiatives into prioritized, shippable increments using a backlog template, estimates, and a Definition of Done, and produces a release plan and milestone map that surface dependencies and risks for early mitigation.

Execution relies on visual workflows and disciplined pull-request practices to keep work flowing and visible. Teams use a project board (Backlog → Ready → In Progress → In Review → QA → Done) and timeboxed iterations with regular demos. The PR workflow encourages small changes, requires linked issues and acceptance criteria in PR descriptions, runs automated CI and security scans, and enforces reviewer approvals before merging. Release activities are gated by checklists (staging verification, smoke tests, rollback plans) and by classifying releases (patch/minor/major) so deployment risk and communication match the change size.

Roles and responsibilities are explicit to reduce ambiguity and speed decisions: Project Managers coordinate delivery, risks, and communication; Product Managers own outcomes, prioritization, and success metrics; Developers implement features and tests; QA validates acceptance criteria and performs manual checks when required; stakeholders provide input and approvals. Escalation paths (team → PM → Product Lead → Sponsor) and a maintained Risk Register ensure issues are triaged and elevated appropriately. Quality assurance is embedded into CI with unit/integration tests, security scans, smoke tests, and manual QA gates. Metrics (velocity, burndown, and project success signals) and retrospectives drive continuous improvement.

## Docs directory (links)
- [Project Management Overview](docs/octoacme-project-management-overview.md)
- [Project Initiation Guide](docs/octoacme-project-initiation.md)
- [Project Planning](docs/octoacme-project-planning.md)
- [Execution & Tracking](docs/octoacme-execution-and-tracking.md)
- [Risk Management & Communication](docs/octoacme-risks-and-communication.md)
- [Release & Deployment Guide](docs/octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](docs/octoacme-retrospective-and-continuous-improvement.md)
- [Roles & Personas](docs/octoacme-roles-and-personas.md)

## How to use
- Keep this README as the canonical entrypoint for project process docs.
- Update links and the summary when process documents change.
- Add project-specific links (project one-pagers, roadmaps, release notes) into the project repo to reference these process docs.
