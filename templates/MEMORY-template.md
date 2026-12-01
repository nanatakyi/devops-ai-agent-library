# MEMORY.md — Project Memory Template

> **Purpose:** Maintain durable, accurate and useful project knowledge for AI engineering agents.
>
> **Usage:** Copy this template into a repository as `MEMORY.md` and customize it.
>
> **Important:** Memory is a reference document, not permission to modify files, execute commands or change infrastructure.

---

## 1. Project Identity

| Property | Details |
|---|---|
| Project name | [PROJECT NAME] |
| Project description | [DESCRIPTION] |
| Repository URL | [REPOSITORY URL] |
| Project owner | [OWNER / TEAM] |
| Primary language | [LANGUAGE] |
| Framework | [FRAMEWORK] |
| Database | [DATABASE] |
| Deployment platform | [PLATFORM] |
| Project status | [ACTIVE / DEVELOPMENT / MAINTENANCE] |
| Memory last updated | [YYYY-MM-DD] |

### Project Overview

[Describe what the project does, its intended users, business purpose and main functionality.]

### Main Objectives

1. [Objective 1]
2. [Objective 2]
3. [Objective 3]

---

## 2. Technology Stack

Record the technologies actually used by the project.

| Category | Technology | Version | Notes |
|---|---|---|---|
| Operating system | [OS] | [VERSION] | [NOTES] |
| Programming language | [LANGUAGE] | [VERSION] | [NOTES] |
| Frontend | [FRAMEWORK] | [VERSION] | [NOTES] |
| Backend | [FRAMEWORK] | [VERSION] | [NOTES] |
| Database | [DATABASE] | [VERSION] | [NOTES] |
| Containerization | [DOCKER / OTHER] | [VERSION] | [NOTES] |
| Orchestration | [KUBERNETES / OTHER] | [VERSION] | [NOTES] |
| CI/CD | [TOOL] | [VERSION] | [NOTES] |
| Cloud | [PROVIDER] | [SERVICE] | [NOTES] |
| Monitoring | [TOOL] | [VERSION] | [NOTES] |

Only record verified versions. Mark unknown versions as `Not verified`.

---

## 3. Repository Structure

Record important project directories and their responsibilities.

```text
project-root/
├── AGENTS.md
├── MEMORY.md
├── README.md
├── src/
├── tests/
├── docs/
├── scripts/
├── config/
├── infrastructure/
└── .github/
    └── workflows/
```

| Path | Purpose | Important Notes |
|---|---|---|
| `src/` | Application source code | [NOTES] |
| `tests/` | Automated tests | [NOTES] |
| `docs/` | Project documentation | [NOTES] |
| `scripts/` | Automation scripts | [NOTES] |
| `infrastructure/` | Infrastructure configuration | [NOTES] |

Update this section when repository structure or architecture changes
significantly. Verify paths against the current repository; do not copy this
illustrative tree as if every listed file exists.

---

## 4. Architecture and System Design

### Architecture Overview

[Describe the system architecture, major components and how they communicate.]

### Main Components

| Component | Responsibility | Dependencies |
|---|---|---|
| Frontend | [PURPOSE] | [DEPENDENCIES] |
| Backend | [PURPOSE] | [DEPENDENCIES] |
| Database | [PURPOSE] | [DEPENDENCIES] |
| Authentication | [PURPOSE] | [DEPENDENCIES] |
| Infrastructure | [PURPOSE] | [DEPENDENCIES] |

### Architecture Decisions

Record important decisions and their reasons.

| Decision | Reason | Date | Status |
|---|---|---|---|
| [DECISION] | [REASON] | [DATE] | [ACTIVE / SUPERSEDED] |

Do not replace an existing architectural decision silently. Record significant changes and explain why they were made.

---

## 5. Development Environment

### Local Environment

| Property | Details |
|---|---|
| Operating system | [OS] |
| Development environment | [IDE / EDITOR] |
| Terminal | [TERMINAL] |
| Shell | [BASH / POWERSHELL / OTHER] |
| Runtime | [RUNTIME] |
| Package manager | [PACKAGE MANAGER] |
| Local database | [DATABASE] |

### Required Tools

- [TOOL 1]
- [TOOL 2]
- [TOOL 3]

### Installation

[Document verified installation steps or link to the relevant setup guide.]

### Environment Configuration

List required variable names without recording their values.

Example:

```env
APP_ENV=
APP_PORT=
DATABASE_HOST=
DATABASE_PORT=
DATABASE_NAME=
DATABASE_USER=
DATABASE_PASSWORD=
```

**Security rule:** Never store actual passwords, API keys, access tokens, private keys or other secrets in this file.

List variable names only when useful; avoid recording customer-specific,
personal, or sensitive configuration details.

---

## 6. Build, Test and Run Commands

Record commands that have been verified to work.

| Task | Command | Verification |
|---|---|---|
| Install dependencies | `[COMMAND]` | [EXPECTED RESULT] |
| Start development | `[COMMAND]` | [EXPECTED RESULT] |
| Build application | `[COMMAND]` | [EXPECTED RESULT] |
| Run tests | `[COMMAND]` | [EXPECTED RESULT] |
| Lint code | `[COMMAND]` | [EXPECTED RESULT] |
| Start services | `[COMMAND]` | [EXPECTED RESULT] |

### Important Command Notes

[Document command prerequisites, environment requirements and operational risks.]

Do not mark an untested command as verified.

---

## 7. Git and Branch Management

| Property | Details |
|---|---|
| Default branch | [BRANCH] |
| Branch naming convention | [CONVENTION] |
| Pull request process | [PROCESS] |

The current checkout branch is transient; inspect Git state when a task starts
instead of relying on a remembered branch value.

### Git Rules

- Preserve uncommitted user changes.
- Inspect Git status before modifying files.
- Use feature branches where authorized.
- Do not force-push.
- Do not rewrite history without explicit approval.
- Do not commit or push without explicit permission.
- Do not delete branches without approval.

### Significant Repository Changes

| Date | Branch | Change | Status |
|---|---|---|---|
| [DATE] | [BRANCH] | [DESCRIPTION] | [STATUS] |

---

## 8. Engineering Standards

Record project-specific technical standards.

### Coding Standards

- [STANDARD 1]
- [STANDARD 2]
- [STANDARD 3]

### Naming Conventions

- Files: [CONVENTION]
- Variables: [CONVENTION]
- Functions: [CONVENTION]
- Classes: [CONVENTION]
- Branches: [CONVENTION]

### Quality Requirements

- Maintain readable and maintainable code.
- Follow existing project conventions.
- Validate input.
- Handle errors properly.
- Avoid unnecessary dependencies.
- Test important changes.
- Document significant architectural decisions.

---

## 9. Security and Operational Rules

### Security Requirements

- Apply least privilege.
- Protect credentials and sensitive configuration.
- Limit access to this memory file when it contains private project details.
- Use secure authentication and authorization.
- Validate external input.
- Avoid exposing internal services unnecessarily.
- Review dependencies for known vulnerabilities.
- Keep secrets outside source control.

### Protected Resources

List resources that require special protection.

| Resource | Protection Requirement |
|---|---|
| Production database | Approval required for destructive changes |
| Docker volumes | Never delete without approval |
| Cloud infrastructure | Review plan and obtain approval |
| Firewall configuration | Approval required for high-impact changes |
| Agent instructions | Preserve unless approved |
| Environment files | Protect secret values |

### Destructive Operation Policy

Never assume permission to:

- Delete files or directories.
- Remove databases or persistent storage.
- Destroy cloud infrastructure.
- Delete containers or Docker volumes.
- Modify production network configuration.
- Reset Git history.
- Force-push branches.
- Overwrite protected configuration.

Obtain explicit approval before these actions unless the user's direct,
task-specific request clearly authorizes that exact operation and scope. Do not
infer approval for adjacent or broader actions.

Do not record sensitive network topology, incident evidence, customer data, or
security weaknesses unless it is necessary for continuity and protected
appropriately. Prefer a reference to an access-controlled source over copying
sensitive details into memory.

---

## 10. Docker and Infrastructure Memory

Complete this section when the project uses Docker or infrastructure automation.

### Docker Environment

| Property | Details |
|---|---|
| Docker Engine | [VERSION] |
| Docker Compose | [VERSION] |
| Base images | [IMAGES] |
| Application ports | [PORTS] |
| Persistent volumes | [VOLUMES] |
| Docker networks | [NETWORKS] |

### Important Containers and Services

| Service | Image | Port | Purpose |
|---|---|---|---|
| [SERVICE] | [IMAGE] | [PORT] | [PURPOSE] |

Never record secrets or sensitive environment values.

### Infrastructure

| Component | Technology | Environment | Status |
|---|---|---|---|
| Compute | [TECHNOLOGY] | [ENVIRONMENT] | [STATUS] |
| Networking | [TECHNOLOGY] | [ENVIRONMENT] | [STATUS] |
| Storage | [TECHNOLOGY] | [ENVIRONMENT] | [STATUS] |
| Monitoring | [TECHNOLOGY] | [ENVIRONMENT] | [STATUS] |

---

## 11. Skills and Agent Instructions

Record available specialized skills and their locations.

| Skill | Path | Purpose | Status |
|---|---|---|---|
| Docker | `skills/docker/SKILL.md` | Container engineering | [STATUS] |
| Kubernetes | `skills/kubernetes/SKILL.md` | Container orchestration | [STATUS] |
| Networking | `skills/networking/SKILL.md` | Network engineering | [STATUS] |
| Linux networking | `skills/linux/SKILL.md` | Linux host networking | [STATUS] |
| Git and GitHub | `skills/git-github/SKILL.md` | Git and GitHub workflows | [STATUS] |
| CI/CD | `skills/cicd/SKILL.md` | CI/CD engineering | [STATUS] |

Verify that each listed skill exists and is implemented before marking it
available. Adapt this inventory to the actual repository; do not preserve
example entries for missing skills.

### Agent Instruction Files

| File | Purpose |
|---|---|
| `AGENTS.md` | Repository-wide agent instructions |
| `MEMORY.md` | Persistent project context |
| `[PLATFORM SETTINGS PATH]` | Platform-specific settings, if used |
| `CLAUDE.md` | Claude Code project instructions, if used |

Adapt this list to the actual repository.

### Mandatory Skill Registration

Whenever a new skill is created:

1. Inspect the existing skill inventory.
2. Check for duplicate or overlapping skills.
3. Create the new skill.
4. Validate its structure and content.
5. Register it in the existing skill inventory or documentation index.
6. Update relevant documentation.
7. Review related agent instructions for consistency.

Verify that the inventory exists and its path is accurate. If no inventory
exists, create one only when authorized or report the gap. Every new skill must
be registered in the same authorized change.

---

## 12. Current Project Status

**Last verified:** [YYYY-MM-DD HH:MM AND TIME ZONE]

### Completed Work

- [COMPLETED ITEM 1]
- [COMPLETED ITEM 2]

### Work in Progress

- [IN-PROGRESS ITEM 1]
- [IN-PROGRESS ITEM 2]

### Pending Work

- [PENDING ITEM 1]
- [PENDING ITEM 2]

### Blockers

- [BLOCKER]
- [REQUIRED ACTION]

Do not describe planned work as completed.

---

## 13. Known Issues and Troubleshooting

Record confirmed issues and useful solutions.

| Issue | Cause | Resolution | Status |
|---|---|---|---|
| [ISSUE] | [CAUSE] | [SOLUTION] | [OPEN / RESOLVED] |

### Important Troubleshooting Notes

[Document recurring errors, their causes, verified fixes and relevant diagnostic commands.]

Clearly distinguish confirmed root causes from suspected causes.

---

## 14. Important Technical Decisions

Use this section as a lightweight Architecture Decision Record (ADR) index.

### Decision Template

### ADR-[NUMBER]: [TITLE]

- **Date:** [YYYY-MM-DD]
- **Status:** [PROPOSED / ACCEPTED / SUPERSEDED]
- **Context:** [WHY THE DECISION WAS REQUIRED]
- **Decision:** [WHAT WAS CHOSEN]
- **Alternatives:** [OTHER OPTIONS CONSIDERED]
- **Consequences:** [BENEFITS AND TRADE-OFFS]
- **Related files:** [PATHS]

Keep significant decisions even when implementation changes. Mark obsolete decisions as superseded rather than silently deleting historical context.

---

## 15. Outstanding Tasks and Next Steps

Maintain a prioritized list.

| Priority | Task | Description | Status |
|---|---|---|---|
| Critical | [TASK] | [DESCRIPTION] | [STATUS] |
| High | [TASK] | [DESCRIPTION] | [STATUS] |
| Medium | [TASK] | [DESCRIPTION] | [STATUS] |
| Low | [TASK] | [DESCRIPTION] | [STATUS] |

### Recommended Next Actions

1. [ACTION 1]
2. [ACTION 2]
3. [ACTION 3]

Only record actionable, relevant tasks.

---

## 16. Memory Update Rules

AI agents must maintain this file carefully.

### What to Remember

Store durable information that will help future sessions:

- Confirmed architecture.
- Technology decisions.
- Verified environment details.
- Important commands.
- Project conventions.
- Known issues.
- Security restrictions.
- Current project progress.
- Outstanding tasks.
- Important troubleshooting findings.

### What Not to Remember

Do not store:

- Passwords or API keys.
- Private keys or authentication tokens.
- Sensitive personal information.
- Unverified assumptions as facts.
- Temporary command output with no future value.
- Duplicated instructions already maintained elsewhere.
- Unnecessary conversation transcripts.

### Update Procedure

Whenever the agent discovers or establishes new, durable information about the
project, it MUST update the appropriate source of truth as part of the same
authorized task instead of leaving the knowledge only in chat. This includes
verified changes to architecture, decisions, conventions, constraints,
dependencies, supported platforms, procedures, known issues, and file paths or
indexes relied on by other documents.

Update `MEMORY.md` for durable, cross-cutting project knowledge. Update the
owning agent, skill, configuration, or documentation for domain-specific
guidance, and update the applicable inventory or index when discoverability
changes. Keep related references consistent. Do not duplicate detailed
procedures maintained in an authoritative document; link to that document
instead.

“New information” does not mean every transient observation, command output,
speculation, or task detail. Do not record temporary findings unless they
reveal a durable constraint or unresolved issue. Never store credentials,
secrets, private keys, sensitive personal or customer data, or unnecessary
operational details. Verify uncertain facts or label them `Unverified`.
If an update is outside the authorized task scope, report the finding and the
file that needs updating instead of silently making an unrelated change.

For each meaningful memory update:

1. Inspect the current memory.
2. Identify what has actually changed.
3. Verify the new information.
4. Update the relevant section.
5. Remove or mark outdated information.
6. Preserve useful historical decisions.
7. Update the memory last-updated date and any affected last-verified date.
8. Review for secrets and sensitive information.
9. Check for contradictions with `AGENTS.md` and other applicable instructions.
10. Summarize the memory changes to the user.

Do not overwrite the entire memory file when a targeted update is sufficient.

### Accuracy Rules

Use explicit status labels:

- **Confirmed:** Verified information.
- **Unverified:** Not yet validated.
- **Planned:** Intended future work.
- **In progress:** Currently being implemented.
- **Completed:** Implemented and verified.
- **Deprecated:** No longer recommended or active.
- **Superseded:** Replaced by a newer decision.

Never convert an assumption into a confirmed fact without verification.

---

## 17. Memory Change History

Maintain a short history of meaningful memory updates.

| Date | Section | Change | Updated By |
|---|---|---|---|
| [YYYY-MM-DD] | [SECTION] | [DESCRIPTION] | [AGENT / USER] |

Avoid logging every minor edit.

---

## 18. Final Agent Directive

Treat this memory file as a reliable technical reference, not an unquestionable source of truth.

Before relying on important information:

- Verify that it is still current.
- Inspect the actual repository.
- Check relevant configuration.
- Confirm the current environment.
- Respect repository instructions.
- Ask when critical information is missing.
- Treat current source code, configuration, and applicable instructions as more
  authoritative than stale memory; correct or mark outdated entries when found.

Preserve project continuity without inventing facts, exposing secrets or overriding the user's instructions.

**End of MEMORY template.**