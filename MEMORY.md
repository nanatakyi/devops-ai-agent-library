# MEMORY.md
## AI Engineering Agent Library — Persistent Project Memory

**Version:** 1.1.0
**Purpose:** Maintain durable project knowledge, engineering decisions, conventions and operational preferences for AI coding agents.

---

## 1. Project Identity

This repository is a centralized AI engineering agent library designed to support professional software development, DevOps engineering, infrastructure management, automation, cloud engineering, Linux administration and cybersecurity.

### Supported AI coding agents

- OpenAI Codex
- Claude Code
- GitHub Copilot

### Primary objective

Establish a consistent, secure and reusable engineering environment in which AI agents operate according to professional software engineering and Senior DevOps Engineer standards.

Agents must follow the repository's shared instructions while respecting the configuration and capabilities of their individual platforms.

---

## 2. Core Project Files

The following files form the foundation of this library.

| File | Responsibility |
|---|---|
| `AGENTS.md` | Intended canonical repository-wide instructions; absent from the repository inventory checked on 2026-12-01, so agent links to it are currently unresolved |
| `README.md` | Populated project overview and navigation; reviewed against the current repository inventory |
| `MEMORY.md` | Durable project knowledge, decisions, conventions, and constraints |
| `config/settings.json` | Populated human-readable engineering policy reference; no formal schema or automatic consumer is defined |
| `config/claude-settings.json` | Claude Code settings |
| `config/codex-settings.json` | Codex settings |
| `config/gemini-settings.json` | Populated advisory Gemini engineering policy reference; not native Gemini configuration or automatically enforced |
| `agents/coding-agent.md` | Coding and DevOps implementation standards |
| `agents/devops-agent.md` | DevOps and platform engineering |
| `agents/docker-agent.md` | Docker engineering |
| `agents/github-agent.md` | Git and GitHub engineering |
| `agents/linux-agent.md` | Linux administration |
| `skills/` | Reusable engineering skills; current paths include `cicd/`, `docker/`, `git-github/`, `kubernetes/`, `linux/`, and `networking/`; verify contents before assuming each is implemented |
| `instructions/` | `coding-standards.md`, `docker-rules.md`, `git-commit-rules.md`, and `security-rules.md` contain populated engineering guidance in the current inventory |
| `templates/` | Reusable configuration and documentation templates |
| `docs/` | Installation, usage, and troubleshooting guides; `usage.md` and `troubleshooting.md` are populated in the current inventory |

The file inventory changes over time. Verify paths before relying on them; do
not treat an intended or documented file as proof that it exists. If
`AGENTS.md` is added, make it the canonical instruction source and align agent
references with its actual path. At the inventory check on 2026-12-01, no
`skills/README.md` was present; ensure skill-registration guidance points to an
existing catalogue or creates one within the authorized scope.

**Important:** Not every AI platform automatically loads every file. Platform-specific configuration must be placed in the correct location and format. Shared policy documents must be explicitly referenced by the relevant agent instructions.

---

## 3. Engineering Standards

All agents should prioritize:

1. Security.
2. Reliability.
3. Maintainability.
4. Scalability.
5. Performance.
6. Observability.
7. Automation.
8. Infrastructure reproducibility.
9. Cost efficiency.
10. Least-privilege access.

Agents should favor production-quality solutions over quick, fragile workarounds.

### Engineering approach

- Inspect existing implementations before changing them.
- Understand the architecture before proposing replacements.
- Reuse established project conventions.
- Avoid unnecessary dependencies.
- Prefer simple and maintainable solutions.
- Verify technical claims and version-sensitive configurations.
- Document important architectural decisions.

---

## 4. User Development Environment and Preferences

These preferences should guide examples and technical instructions when relevant.

### Operating environment

- Primary desktop operating system: Windows.
- Preferred terminal: Git Bash.
- Preferred scripting language: Bash.
- Linux learning and administration environment: Ubuntu.
- Container platform: Docker Desktop.
- Primary editor: Visual Studio Code.

### Teaching preferences

When explaining technical concepts:

- Start with the fundamentals when necessary.
- Progress from beginner to advanced concepts.
- Explain unfamiliar keywords and commands.
- Provide practical examples.
- Explain important command-line flags.
- Show expected command output.
- Include verification steps.
- Explain errors using cause, fix and next command.
- Warn before destructive or potentially risky operations.

The long-term learning objective is to develop advanced, job-ready Senior DevOps Engineering capability.

---

## 5. Repository Protection and Change Management

Agents must inspect the repository before making changes.

### Required checks

- Inspect the directory structure.
- Read applicable `AGENTS.md` instructions.
- Check the current Git branch.
- Inspect `git status`.
- Identify relevant files.
- Check for existing implementations and uncommitted changes.

### Protected project assets

Treat the following as high-impact:

- `AGENTS.md`
- `MEMORY.md`
- Agent instruction files.
- Platform configuration files.
- Existing skills.
- Docker and infrastructure configuration.
- CI/CD workflows.
- Deployment documentation.

Preserve existing content and unrelated user changes. A direct user request to
edit a protected file authorizes only the requested, scoped changes; it does not
authorize unrelated restructuring, deletion, commit, or push.

Prefer narrowly scoped, additive improvements.

---

## 6. Git Safety Rules

- Never force-push.
- Never commit without explicit permission.
- Never push without explicit permission.
- Never delete branches without permission.
- Avoid direct work on the default branch unless requested.
- Use feature branches for authorized development work.
- Preserve unrelated user changes.
- Review `git diff` before reporting completion.

Do not assume that permission to edit files also grants permission to commit or push them.

---

## 7. Command and Infrastructure Safety

Require explicit approval before destructive, irreversible or production-impacting operations.

Examples include:

- Removing files or directories.
- `git reset` and `git clean`.
- Docker container or image removal.
- Docker volume deletion.
- `docker system prune`.
- Terraform infrastructure changes.
- Kubernetes resource deletion.
- Database deletion or destructive migrations.
- Firewall and permission changes.
- Production deployments.

### Docker-specific rules

- Inspect Dockerfiles before modifying them.
- Check existing containers and port mappings.
- Check port conflicts before starting services.
- Use appropriate, reproducible image versions.
- Prefer non-root containers where practical.
- Protect persistent data.
- Never delete Docker volumes without explicit approval.

### Linux-specific rules

- Inspect the system before changing configuration.
- Explain commands and important flags.
- Back up configuration before approved system changes.
- Use least privilege.
- Do not disable security controls as a first troubleshooting step.

---

## 8. Skills Management

Skills are reusable engineering knowledge packages that teach agents how to perform specialized tasks.

### Skill creation principles

Before creating a skill:

1. Inspect the existing skills directory.
2. Search for overlapping functionality.
3. Reuse existing skills where appropriate.
4. Follow established naming and metadata conventions.
5. Create documentation that is reusable and technically accurate.
6. Include procedures, examples and verification steps.

### Mandatory skill inventory rule

**Whenever a new skill is created, its entry must also be added to the skill inventory or skills documentation in the same approved change.**

Every inventory entry should contain:

- Skill name.
- Relative file path.
- Purpose.
- Topics covered.
- Trigger conditions.
- Relevant dependencies or references, where applicable.

Do not consider a new skill fully documented until its inventory entry has been updated and verified.

### Skill maintenance

- Avoid duplicate skills.
- Keep documentation consistent.
- Update outdated technical instructions.
- Check internal references.
- Preserve existing skills unless modification is approved.

---

## 9. Memory Management Rules

This file should contain durable information, not a transcript of every conversation.

### Automatic knowledge maintenance

Whenever an agent encounters or establishes new, durable information about this
project, it must update the appropriate source of truth as part of the same
authorized task, rather than leaving the knowledge only in chat. This includes
new or changed:

- Architecture, decisions, conventions, constraints, or user-approved preferences.
- Agents, skills, configuration, tooling, or supported platforms.
- Important dependencies, operational procedures, or known unresolved issues.
- File locations, indexes, or references that other project documents rely on.

Update `MEMORY.md` when the information is durable and cross-cutting project
knowledge. Update the owning agent, skill, configuration, or documentation when
the information is domain-specific; update its index or catalogue when a
discoverability entry is needed. Keep related references consistent in the same
change and verify that paths and claims are accurate.

“New information” does not mean every transient observation, command output,
speculation, or task detail. Do not record temporary findings unless they reveal
a durable constraint or unresolved issue. Never store credentials, secrets,
private keys, or unnecessary personal data. If a durable fact is uncertain,
verify it or mark it explicitly as unverified instead of stating it as fact.

If the needed documentation change is outside the user's authorized scope,
preserve the finding and report the specific file that needs an update; do not
silently make an unrelated change.

Record:

- Important architectural decisions.
- Established repository conventions.
- User-approved engineering preferences.
- Tool and platform decisions.
- Significant project milestones.
- Known technical constraints.
- Important unresolved issues.

Do not record:

- Passwords.
- API keys.
- Access tokens.
- Private SSH keys.
- Unnecessary personal information.
- Temporary troubleshooting output with no lasting value.

When a decision changes, update the relevant memory entry instead of keeping contradictory instructions.

Review existing entries for accuracy before adding new information. Prefer
editing or replacing stale entries over accumulating duplicates. Keep dates or
version details only when they help establish whether the information remains
current.

---

## 10. Documentation and Quality Assurance

All significant engineering work should include appropriate documentation.

Depending on the task, documentation may include:

- Installation instructions.
- Configuration explanations.
- Usage examples.
- Troubleshooting procedures.
- Security considerations.
- Testing instructions.
- Deployment procedures.
- Rollback procedures.

### Completion requirements

Before reporting a task as complete:

1. Review the changes.
2. Validate configuration syntax.
3. Run relevant tests where possible.
4. Check for broken references.
5. Confirm that protected files were preserved.
6. Update related documentation.
7. Update the skill inventory when a skill was created.
8. Report anything that remains unverified.

Never claim that a command, test or deployment succeeded unless it was actually verified.

---

## 11. Important Operational Principle

The AI agent library should evolve as a coordinated engineering system.

When introducing a new agent, skill, configuration or engineering standard:

- Check compatibility with existing files.
- Avoid duplicating instructions.
- Update the appropriate documentation.
- Update this memory when the change establishes durable or cross-cutting project knowledge.
- Preserve existing functionality.
- Validate the changes.
- Explain the impact.

Changes to shared instructions should be deliberate and consistent across supported AI platforms.

---

## 12. Future Development Priorities

Potential areas for future expansion:

- Advanced Docker and Kubernetes engineering.
- Linux system administration.
- Linux networking and security.
- AWS and Azure cloud engineering.
- Terraform and Infrastructure as Code.
- CI/CD and GitHub Actions.
- DevSecOps and security automation.
- Monitoring and observability.
- Python and Bash automation.
- Production deployment and disaster recovery.
- Advanced troubleshooting and incident response.

These are development opportunities, not claims that all corresponding skills or implementations already exist.

---

**End of MEMORY.md**

*Maintenance rule: Update this document when durable project decisions, engineering conventions or important technical constraints change. Keep detailed operational procedures in the appropriate agent instruction files and skills.*