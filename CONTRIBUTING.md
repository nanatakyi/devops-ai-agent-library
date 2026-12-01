# Contributing to the AI Agent Engineering Library

Thank you for contributing to this project.

This repository maintains reusable AI agent instructions, engineering skills, configuration references, templates and technical documentation for AI-assisted software development and infrastructure engineering.

Contributions are welcome from developers, DevOps engineers, system administrators, network engineers, security engineers and technical writers.

All contributions must prioritize accuracy, security, maintainability, consistency and practical engineering value.

---

## 1. Project Objectives

The AI Agent Engineering Library aims to:

1. Provide professional engineering instructions for AI coding agents.
2. Standardize AI-assisted software development practices.
3. Provide reusable technical skills for different engineering domains.
4. Improve security and operational safety.
5. Encourage reliable testing and verification.
6. Maintain consistent project documentation.
7. Support beginner-to-advanced technical learning.
8. Promote responsible AI-assisted engineering.

The library supports compatible workflows involving:

- OpenAI Codex.
- Claude Code.
- GitHub Copilot.
- Other AI coding agents that support repository instructions or reusable skills.

Compatibility must be verified rather than assumed.

---

## 2. Repository Structure

The current repository is organized as follows. Verify the actual tree before
relying on this snapshot or adding paths.

```text
devops-ai-agent-library/
├── CONTRIBUTING.md
├── MEMORY.md
├── README.md
├── agents/
│   ├── coding-agent.md
│   ├── devops-agent.md
│   ├── docker-agent.md
│   ├── github-agent.md
│   └── linux-agent.md
├── config/
│   ├── claude-settings.json
│   ├── codex-settings.json
│   ├── gemini-settings.json
│   └── settings.json
├── docs/
│   ├── installation.md
│   ├── troubleshooting.md
│   └── usage.md
├── instructions/
│   ├── coding-standards.md
│   ├── docker-rules.md
│   ├── git-commit-rules.md
│   └── security-rules.md
├── skills/
│   ├── cicd/SKILL.md
│   ├── docker/SKILL.md
│   ├── git-github/SKILL.md
│   ├── kubernetes/SKILL.md
│   ├── linux/SKILL.md
│   └── networking/SKILL.md
└── templates/
    ├── AGENTS-template.md
    ├── MEMORY-template.md
    ├── README-template.md
    └── SKILL-template.md
```

No root `AGENTS.md` or `skills/README.md` appeared in the repository inventory
checked on 2026-12-01. The root `README.md` exists; inspect it before treating
it as a skill catalogue. Update this example when the actual structure changes.

Do not reorganize existing directories without an approved reason.

---

## 3. Contribution Types

The following contributions are encouraged.

### 3.1 New Skills

Examples:

- Linux administration.
- Linux networking.
- AWS engineering.
- Azure engineering.
- Terraform.
- Ansible.
- CI/CD.
- GitHub Actions.
- Python automation.
- Cybersecurity.
- Database administration.
- Observability.
- Monitoring and logging.
- Infrastructure as Code.

### 3.2 Existing Skill Improvements

Contributors may:

- Correct inaccurate technical guidance.
- Add missing engineering practices.
- Improve security requirements.
- Add troubleshooting procedures.
- Add practical commands.
- Improve examples.
- Add verification steps.
- Update authoritative references.

### 3.3 Agent Instruction Improvements

Improvements may include:

- `AGENTS.md`, when present or explicitly added
- `MEMORY.md`
- `agents/coding-agent.md`
- `agents/devops-agent.md`
- `agents/docker-agent.md`
- `agents/github-agent.md`
- `agents/linux-agent.md`
- Other supported agent instruction files.

### 3.4 Templates and Configuration

Contributions may improve:

- `templates/AGENTS-template.md`
- `templates/MEMORY-template.md`
- `templates/SKILL-template.md`
- Agent configuration references.
- Documentation templates.
- Reusable engineering policies.

### 3.5 Documentation

Contributors may improve:

- Installation instructions.
- Usage guides.
- Architecture documentation.
- Security documentation.
- Troubleshooting guides.
- Contribution procedures.

---

## 4. Before Contributing

Before making changes:

1. Read `README.md`.
2. Read applicable `AGENTS.md` files, including ancestor and nested files, if present.
3. Read relevant sections of `MEMORY.md`.
4. Review `CONTRIBUTING.md`.
5. Review the applicable agent instructions and skills.
6. Inspect the relevant skill, template, configuration, or documentation.
7. Check the actual skill inventory and relevant indexes if they exist.
8. Inspect Git status and preserve existing changes.
9. Identify potential duplication or conflicts.

Useful Git commands:

```bash
git status --short --branch
git branch --show-current
git log -5 --oneline
```

The repository currently has no root `AGENTS.md` in its checked inventory.
Follow available project instructions and identify missing canonical guidance
instead of assuming the file exists.

Never discard existing user changes or assume uncommitted files are unnecessary.

---

## 5. Branching Strategy

Use feature branches for approved contributions.

Recommended naming conventions:

| Contribution | Branch example |
|---|---|
| New skill | `feature/add-aws-skill` |
| Skill improvement | `improve/docker-skill` |
| Bug correction | `fix/incorrect-networking-command` |
| Documentation | `docs/update-contributing` |
| Security improvement | `security/harden-agent-policy` |
| Template improvement | `improve/skill-template` |

Example:

```bash
git switch -c feature/add-aws-skill
```

Before switching or creating a branch, inspect the current Git state and preserve existing work.

### Git Safety Rules

The following operations require explicit user approval:

- Creating commits.
- Pushing branches.
- Force-pushing.
- Deleting branches.
- Resetting Git history.
- Cleaning untracked files.
- Overwriting existing work.

Never use force-push as a routine workflow.

---

## 6. Mandatory Standards for Creating New Skills

Every new skill MUST follow the project's standard structure.

Use:

`templates/SKILL-template.md`

### Required Skill Directory

Each skill must have its own directory.

Example:

```text
skills/
└── aws/
    └── SKILL.md
```

### Required YAML Frontmatter

Every skill must include valid YAML metadata.

Example:

```yaml
---
name: aws
description: >
  AWS engineering skill for designing, deploying, securing and managing
  cloud infrastructure and services.
version: 1.0.0
category: cloud
---
```

### Required Skill Sections

Every skill should contain:

1. Purpose.
2. Activation conditions.
3. Scope and responsibilities.
4. Core engineering principles.
5. Environment and prerequisites.
6. Mandatory inspection procedures.
7. Technical standards and best practices.
8. Implementation workflow.
9. Commands and practical examples.
10. Configuration management.
11. Security requirements.
12. Safety and change management.
13. Troubleshooting methodology.
14. Testing and verification.
15. Common errors.
16. Agent teaching mode.
17. Completion checklist.
18. Skill maintenance.
19. Mandatory skill registration.
20. Authoritative references.

Sections may be adapted to the technical domain, but safety, verification and skill registration requirements must not be omitted.

---

## 7. Mandatory Skill Registration

Whenever a new skill is created, update the existing skill inventory or
documentation index in the same authorized change. The repository inventory
checked on 2026-12-01 did not contain `skills/README.md`; inspect the root
`README.md` and other documentation to determine whether an appropriate
catalogue already exists. Do not claim a registry was updated if no such
inventory is present.

### Required Inventory Information

| Field | Description |
|---|---|
| Skill name | Official skill identifier |
| File path | Location of `SKILL.md` |
| Category | Technical domain |
| Purpose | Main capabilities |
| Activation triggers | When agents should use it |
| Version | Current skill version |
| Status | Active, deprecated or experimental |

### Example Registry Entry

Illustrative only; verify real skill names, metadata and versions before
publishing an inventory. Example paths are relative to the `skills/` directory:

| Skill | Path | Category | Purpose | Version |
|---|---|---|---|---|
| Docker | `docker/SKILL.md` | DevOps | Container engineering | 1.0.0 |
| Kubernetes | `kubernetes/SKILL.md` | DevOps | Container orchestration | 1.0.0 |
| Networking | `networking/SKILL.md` | Infrastructure | Network engineering | 1.0.0 |

### Registration Procedure

1. Inspect the existing skills inventory or documentation index, if present.
2. Check whether the skill already exists.
3. Create the new skill using the standard template.
4. Validate its content and metadata.
5. Add it to the verified existing inventory or documentation index.
6. Update related documentation.
7. Check relevant agent instructions.
8. Review for duplication and contradictions.
9. Report all created and modified files.

If no suitable inventory exists, create one only when that work is within the
authorized scope; otherwise report the missing index. A new skill is not
considered fully integrated until the appropriate inventory entry and related
documentation are updated and verified.

Do not create duplicate skills or silently overwrite existing ones.

---

## 8. Technical Accuracy Requirements

All technical contributions must be accurate and reproducible.

Contributors should:

- Prefer official documentation.
- Use maintained tools and supported commands.
- Verify version-specific instructions.
- Avoid deprecated practices unless compatibility requires them.
- Explain important command options.
- Distinguish facts from assumptions.
- Include realistic examples.
- Document known limitations.

### Authoritative Sources

Prefer:

- Official vendor documentation.
- Standards organizations.
- RFC publications.
- Maintainer documentation.
- Recognized security standards.

Examples:

- https://www.rfc-editor.org/
- https://docs.docker.com/
- https://kubernetes.io/docs/
- https://docs.ansible.com/
- https://developer.hashicorp.com/terraform/docs
- https://docs.github.com/

Never invent documentation links or claim that an example was tested if it was not.

---

## 9. Security Contribution Requirements

Security is a mandatory review area.

Never introduce:

- Hardcoded credentials.
- API keys.
- Private keys.
- Personal access tokens.
- Production passwords.
- Exposed database credentials.
- Insecure authentication examples.
- Unnecessary privilege escalation.
- Unrestricted firewall policies.
- Unlicensed third-party content or code without required permission and attribution.

### Configuration Security

When contributing agent configuration:

1. Inspect the target application's supported configuration format.
2. Validate syntax.
3. Confirm the meaning of each setting.
4. Avoid unsupported or invented configuration properties.
5. Document compatibility limitations.
6. Preserve existing security controls.

A custom JSON policy file must not be presented as an automatically loaded native configuration unless the target application explicitly supports it.

### Security-Sensitive Changes

Changes affecting permissions, credentials, production access, execution controls or destructive-operation policies require careful review and explicit approval where applicable.

### Vulnerability Reporting

Follow `SECURITY.md` or the repository's published security reporting process
when one exists. If no process is documented, report suspected vulnerabilities
privately to the project maintainers rather than publishing exploit details or
affected credentials in an issue, pull request, or public discussion. Never
include secrets or sensitive evidence in a contribution.

---

## 10. Documentation Standards

Use Markdown consistently.

### Headings

Use a logical heading hierarchy:

```markdown
# Main Document

## Major Section

### Subsection

#### Detailed Topic
```

### Code Examples

Always specify the language:

```bash
docker ps
```

```yaml
services:
  app:
    image: nginx
```

### Tables

Use tables for structured information such as:

- Tool comparisons.
- Configuration options.
- Skill inventories.
- Version information.
- Troubleshooting references.

### Writing Style

Documentation must be:

- Clear.
- Professional.
- Technically accurate.
- Consistent.
- Easy to navigate.
- Suitable for both human engineers and AI agents.

Avoid unnecessary repetition and vague instructions.

When a contribution establishes new, verified, durable project knowledge,
update the appropriate source of truth in the same authorized change. This may
be `MEMORY.md`, the owning agent or skill, configuration documentation, or an
inventory/index. Do not record transient observations, speculation, credentials,
private keys, or sensitive customer or operational data. If a necessary update
is outside the authorized scope, report the exact file and follow-up needed.

---

## 11. Testing and Validation

Before submitting a contribution, perform relevant validation.

### Markdown Validation

Review:

- Heading hierarchy.
- Broken links.
- Code block formatting.
- Table formatting.
- Spelling and grammar.
- Duplicate sections.
- Inconsistent terminology.

### YAML Validation

Validate YAML frontmatter when possible.

### JSON Validation

For JSON configuration files:

```bash
python -m json.tool settings.json
```

Replace `settings.json` with the actual file being validated.

### Git Review

```bash
git status --short
git diff --check
git diff --stat
git diff
```

Review the final diff carefully.

### Technical Validation

For skills containing commands or configuration examples:

- Verify command syntax.
- Check compatibility with the stated tools.
- Identify required privileges.
- Document destructive risks.
- Include expected verification results.
- Test examples in a safe environment when practical.

Do not claim tests passed if they were not performed.

---

## 12. Pull Request Requirements

Every contribution should include a clear description.

### Recommended Pull Request Template

```markdown
## Summary

Describe the contribution.

## Type of Change

- [ ] New skill
- [ ] Skill improvement
- [ ] Agent instruction update
- [ ] Configuration update
- [ ] Security improvement
- [ ] Documentation update
- [ ] Bug fix

## Files Changed

List new, modified and removed files.

## Technical Details

Explain the important implementation decisions.

## Skill Registry

- [ ] Updated the verified existing skills inventory or documentation index if a skill was created.
- [ ] Checked for duplicate skills.
- [ ] Updated relevant documentation.
- [ ] Updated the appropriate source of truth for new durable project knowledge.

## Validation

- [ ] Markdown reviewed.
- [ ] YAML validated where applicable.
- [ ] JSON validated where applicable.
- [ ] Commands and examples reviewed.
- [ ] Git diff reviewed.

## Security Review

- [ ] No secrets exposed.
- [ ] Security implications considered.
- [ ] Destructive operations identified.
- [ ] Approval obtained where required.

## Outstanding Issues

List known limitations or follow-up work.
```

### Pull Request Review

Reviewers should evaluate:

1. Technical accuracy.
2. Consistency with project standards.
3. Security.
4. Completeness.
5. Maintainability.
6. Documentation quality.
7. Registry updates.
8. Compatibility.
9. Testing and validation.

Do not merge unreviewed high-impact changes.

---

## 13. Versioning and Release Management

Use semantic versioning where applicable:

`MAJOR.MINOR.PATCH`

- **MAJOR:** Breaking changes to structure, compatibility or engineering guidance.
- **MINOR:** New features, skills or significant capabilities.
- **PATCH:** Corrections, clarifications and minor improvements.

Update individual skill versions according to the skill's semantic versioning
policy. Follow an established library release policy if one exists; do not
assume the repository has a release process or invent release versions.

Document important release changes.

Do not invent version numbers for applications or dependencies.

---

## 14. Contribution Safety Policy

The following operations MUST NOT be performed without explicit user approval:

- Deleting files or directories.
- Overwriting protected configuration.
- Removing existing skills.
- Deleting Docker volumes.
- Destroying infrastructure.
- Modifying production environments.
- Resetting Git history.
- Force-pushing.
- Creating commits or pushing changes.
- Merging pull requests or enabling auto-merge.
- Publishing releases or triggering production deployments/workflows.
- Changing repository visibility, permissions, collaborators, or secrets.
- Replacing existing agent instructions.

A general instruction to improve the library does not grant permission to perform destructive operations.

A direct, task-specific request authorizes only the clearly stated operation
and scope; do not infer permission for adjacent or broader actions. When
approval is missing or ambiguous, stop before the risky operation and explain
the impact.

---

## 15. AI Agent Contribution Rules

AI agents contributing to this repository MUST:

1. Read applicable `AGENTS.md` files, including ancestor and nested files, if present.
2. Read relevant sections of `MEMORY.md`.
3. Inspect applicable skills.
4. Follow this contribution guide.
5. Preserve existing user changes.
6. Avoid unnecessary file modifications.
7. Use the relevant templates.
8. Register every newly created skill.
9. Validate documentation and configuration.
10. Report exactly what changed.
11. Explain tests that were not performed.
12. Ask before destructive operations.
13. Update the appropriate source of truth when new durable information is
    discovered; do not record transient details or secrets.
14. Never commit or push without explicit approval.

### New Skill Workflow

```text
Identify requirement
       |
       v
Inspect existing skills
       |
       v
Check for duplication
       |
       v
Use templates/SKILL-template.md
       |
       v
Create new SKILL.md
       |
       v
Validate technical content
       |
       v
Update verified skill index
       |
       v
Review related documentation
       |
       v
Review Git diff
       |
       v
Report contribution
```

---

## 16. Contributor Checklist

Before submitting any contribution:

- [ ] I reviewed the repository instructions.
- [ ] I inspected the existing implementation.
- [ ] I followed the project's structure.
- [ ] I used the appropriate template.
- [ ] I avoided unnecessary duplication.
- [ ] I verified technical information.
- [ ] I reviewed security implications.
- [ ] I preserved existing user changes.
- [ ] I validated the documentation.
- [ ] I updated the skill registry when necessary.
- [ ] I updated the appropriate source of truth for new durable knowledge.
- [ ] I reviewed the final Git diff.
- [ ] I documented limitations.
- [ ] I obtained required approvals.

---

## 17. Code of Conduct

All contributors are expected to:

- Communicate respectfully.
- Provide constructive technical feedback.
- Respect other contributors' work.
- Avoid sharing confidential information.
- Support accurate and responsible engineering.
- Report security concerns responsibly.
- Avoid misleading technical claims.

Contributions should improve the quality and reliability of the library.

---

## 18. Final Contribution Principle

The objective of this project is to maintain a reliable, secure and professional AI engineering library.

Every contribution should make the library more useful, accurate, consistent, maintainable and safe.

**Inspect before modifying. Verify before documenting. Protect existing work. Register every new skill. Ask before destructive actions.**

Thank you for contributing.

**End of CONTRIBUTING.md**
