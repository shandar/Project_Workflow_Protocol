# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.0] — 2026-03-02

### Added

**New Protocol Modules**
- **Testing Discipline** (`protocol/07-testing.md`): Test pyramid, coverage targets, naming conventions, test data factories, what to test vs. what not to test
- **Deployment Lifecycle** (`protocol/08-deployment.md`): Environment ladder, deployment strategies (direct, staged, blue-green), rollback targets, monitoring & observability, feature flags
- **Dependency Management** (`protocol/09-dependency-management.md`): Evaluation framework (7-question checklist), audit cadence, security response times by severity, build vs. buy decision framework

**New AI Agent Modules**
- **Context Management** (`protocol/ai-agents/08-context-management.md`): Context budget strategy (4 phases), large task decomposition, context triage priority table (P0-P4)
- **Tool Selection** (`protocol/ai-agents/09-tool-selection.md`): Decision trees for file search, code reading, modification, and command execution; parallel vs. sequential rules
- **Multi-Session Continuity** (`protocol/ai-agents/10-multi-session-continuity.md`): Session start/end protocols, memory file conventions, handoff template between agents

**New Templates**
- **Architecture Decision Record** (`templates/adr-template.md`): Status, context, decision, consequences, alternatives considered
- **Incident Postmortem** (`templates/incident-postmortem.md`): Blameless postmortem with timeline, root cause, prevention actions
- **Deployment Checklist** (`templates/deployment-checklist.md`): Pre-deploy checks, rollback plan, post-deploy verification
- **Dependency Audit** (`templates/dependency-audit.md`): Automated checks, vulnerability summary, outdated/unused tracking
- **Quick Reference** (`templates/quick-reference.md`): One-page protocol summary card
- **PR Template** (`.github/pull_request_template.md`): What, Why, How, Verification, Screenshots

**New Skills (8 task-specific skill files)**
- **Code Review** (`skills/code-review.skill.md`): Review checklist, severity levels (Blocker/Warning/Suggestion/Nit), comment format
- **Debugging** (`skills/debugging.skill.md`): 7-step systematic protocol, binary search isolation, common bug categories
- **Refactoring** (`skills/refactoring.skill.md`): Safe refactoring patterns, commit conventions per pattern type
- **Security Audit** (`skills/security-audit.skill.md`): 7-section checklist, OWASP Top 10 quick reference, finding report format
- **Performance Optimization** (`skills/performance-optimization.skill.md`): Investigation protocol, bottleneck hierarchy, Core Web Vitals targets
- **API Design** (`skills/api-design.skill.md`): REST conventions, HTTP status codes, response envelope, pagination, versioning
- **Migration** (`skills/migration.skill.md`): Safe schema change patterns, data migration batching rules, naming conventions
- **Project Bootstrap** (`skills/project-bootstrap.skill.md`): 7-phase initialization checklist, CLAUDE.md template

**Governance**
- **SECURITY.md**: Vulnerability reporting policy with response timeline
- **Version numbers** added to all skill file YAML frontmatter (`version: 0.3.0`)

### Changed
- **`protocol/06-recovery.md`**: Rewritten with incident severity levels (P0-P3), formal incident response protocol (DETECT → ASSESS → MITIGATE → DIAGNOSE → FIX → DOCUMENT), postmortem requirements, communication templates
- **`protocol/ai-agents/07-evaluation-and-trust.md`**: Rewritten with concrete L0-L3 trust levels, promotion criteria (3/5/10 clean deliveries), demotion triggers, trust metric formula with worked examples
- **`examples/enterprise-team.md`**: Expanded with RACI matrix, compliance traceability table, phased rollout plan, tool integration guide, onboarding checklist
- **`README.md`**: Updated repository structure to reflect all new files; added Task-Specific Skills section
- **Cross-references** added to all core protocol modules (00-05) linking to related modules and templates
- **`.gitignore`**: Added patterns for IDE files, OS files, Firebase logs, workspace files

## [0.2.0] — 2026-02-10

### Added
- **Solo Mode callouts** in protocol docs: `01-planning`, `02-execution`, `03-verification`, `05-communication`
- **Solo Verification Checklist** (`templates/solo-verification-checklist.md`): two-tier system — Quick Ship (dev) + Production Gate (deploy)
- **Solo Plan Template** (`templates/solo-plan-template.md`): 5-line minimal plan format with example
- **Expanded Solo Builder Example** (`examples/solo-builder.md`): day-in-the-life walkthrough, 5-minute plan pattern, branch decision tree, AI-as-team guidance

### Changed
- Protocol docs now include inline guidance for one-person teams without changing the core team protocol

## [0.1.0] — 2026-02-10

### Added
- **Core Protocol** (7 modules): Mindset, Planning, Execution, Verification, Documentation, Communication, Recovery
- **AI Agent Protocol** (8 modules + README): Agent Mindset, Scope & Authority, Planning with AI, Execution Rules, Verification Duties, Communication Contract, Failure & Recovery, Evaluation & Trust
- **Templates** (5 files): Plan Template, Branch Strategy, Commit Convention, Verification Checklist, Changelog Template
- **Examples** (3 scenarios): Solo Builder, Startup Team, Enterprise Squad
- **Skills** (2 drop-in files): Full PWP skill file, AI Agent Protocol skill file
- **Governance**: README, LICENSE (MIT), CODE_OF_CONDUCT, CONTRIBUTING, Issue Templates (Feedback, Improvement, Usage Report)
- **Roadmap**: Version plan from v0.1 through v1.0 Community Stable
- **Hero Banner**: Generated workflow visualization for GitHub README
