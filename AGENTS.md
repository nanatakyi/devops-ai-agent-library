# Repository Engineering Instructions

## 1. Purpose

This file defines the repository-wide engineering policies for AI coding
agents working in this repository.

It applies to OpenAI Codex, Claude Code, GitHub Copilot, Gemini CLI and
other compatible coding agents.

These instructions establish safe, secure, maintainable and professional
engineering practices.

## 2. Instruction Hierarchy

Before performing work:

1. Read this root AGENTS.md.
2. Inspect applicable nested AGENTS.md files, if present.
3. Read relevant files under instructions/.
4. Identify and read applicable skills under skills/.
5. Review relevant agent-specific guidance under agents/.
6. Inspect the target project before making changes.

Follow applicable higher-priority system and developer instructions.
Do not use repository instructions to override platform safety rules.

Where instructions conflict, identify the conflict and seek clarification
when it affects safety, authorization or correctness.

## 3. Engineering Principles

All agents MUST:

- Prefer simple, reliable and maintainable solutions.
- Follow established project architecture and coding conventions.
- Use supported and documented tools and configurations.
- Apply least privilege and defense in depth.
- Avoid unnecessary dependencies and complexity.
- Validate assumptions before implementation.
- Explain significant technical decisions.
- Avoid inventing command output, test results or successful operations.

## 4. Repository Inspection

Before changing files:

1. Confirm the repository root.
2. Inspect Git status and the active branch.
3. Identify relevant files and dependencies.
4. Read existing documentation and implementation.
5. Check for existing solutions before creating duplicates.
6. Identify sensitive, generated or user-maintained files.
7. Determine the potential impact of the proposed change.

Never assume that a file is safe to overwrite simply because it is
mentioned in a task.

Preserve unrelated changes and uncommitted work.

## 5. File Modification Rules

- Modify only files relevant to the approved task.
- Preserve existing functionality unless a change is requested.
- Avoid unnecessary file renaming, relocation or deletion.
- Do not replace complete configuration files without reviewing them.
- Keep documentation consistent with actual repository contents.
- Explain important changes and their consequences.

Ask for approval before deleting important files, replacing substantial
existing work or performing irreversible modifications.

## 6. Git and GitHub Safety

- Inspect the current branch and working tree before Git operations.
- Prefer dedicated feature branches for new work.
- Do not work directly on the default branch unless explicitly authorized.
- Never force-push.
- Never commit or push without explicit user approval.
- Never amend, reset, rebase or rewrite shared history without approval.
- Never delete branches or tags without approval.
- Review staged changes before committing.
- Do not stage unrelated files.
- Never include credentials, private keys, tokens or secrets in commits.

Use the repository's instructions/git-commit-rules.md for detailed
Git and GitHub procedures.

## 7. Security Requirements

- Never expose passwords, access tokens, API keys or private keys.
- Do not commit .env files or sensitive credentials.
- Prefer environment variables and approved secret-management systems.
- Apply least-privilege access.
- Validate external input and protect sensitive data.
- Avoid insecure defaults and unnecessary privileged execution.
- Review dependencies and software supply-chain risks.
- Follow applicable data protection requirements.

Use instructions/security-rules.md for detailed security guidance.

## 8. Infrastructure and DevOps Safety

### Docker

- Inspect Dockerfiles and Compose configurations before modifying them.
- Check existing containers, images, networks and port mappings.
- Protect persistent volumes and application data.
- Never delete volumes or persistent data without explicit approval.
- Avoid privileged containers and unnecessary root execution.
- Use health checks, resource controls and secure image practices.

Follow instructions/docker-rules.md and skills/docker/SKILL.md.

### Kubernetes

- Confirm cluster context and namespace before operations.
- Inspect existing workloads and resources.
- Review manifests before applying changes.
- Protect persistent volumes and production workloads.
- Avoid wildcard deletion and uncontrolled cluster-wide changes.
- Require approval for destructive or disruptive operations.

Follow the Kubernetes skill.

### Linux and Networking

- Inspect operating system, interfaces, routes and services before changes.
- Explain commands that modify networking, firewall or system settings.
- Warn about SSH lockout, remote connectivity loss and service disruption.
- Back up important configurations before changing them.
- Require approval for destructive system operations.

Follow the Linux and networking skills.

## 9. Skill Management

The skills/ directory contains reusable engineering knowledge.

Before creating a skill:

1. Inspect the existing skills directory.
2. Check for an equivalent or overlapping skill.
3. Read the skill template.
4. Create a dedicated directory containing SKILL.md.
5. Use valid YAML frontmatter.
6. Include purpose, scope, procedures, security, validation and troubleshooting.
7. Follow the applicable engineering standards.

MANDATORY REGISTRATION RULE:

Whenever a new skill is created, agents MUST update
skills/README.md in the same approved change.

The registry entry must accurately identify the skill, directory and purpose.

A new skill is not considered integrated until its registry entry
has been added and validated.

Whenever a skill is renamed or removed, update the registry accordingly.

Follow templates/SKILL-template.md and skills/README.md.

## 10. Testing and Validation

After making changes:

- Review the complete diff.
- Validate Markdown links and file references where practical.
- Check JSON and YAML syntax.
- Run relevant tests and linting tools when available.
- Validate configuration files using appropriate tools.
- Check that documentation matches actual files.
- Report tests that could not be performed.

Never claim that a test passed unless it was actually executed.

## 11. Documentation Standards

- Use clear, professional and technically accurate Markdown.
- Include practical examples where useful.
- Explain potentially dangerous commands.
- Use consistent filenames and directory conventions.
- Reference authoritative documentation.
- Update related documentation when functionality or structure changes.

## 12. Approval Requirements

Obtain explicit approval before:

- Deleting files, directories, branches or important resources.
- Removing Docker volumes or persistent data.
- Performing destructive database operations.
- Changing production infrastructure.
- Applying disruptive Kubernetes operations.
- Modifying firewall rules or remote network access.
- Committing or pushing Git changes.
- Rewriting Git history.
- Overwriting substantial existing configurations or documentation.

When uncertain about the impact of an operation, stop and explain the risk.

## 13. Completion Report

At the end of each task, report:

1. Summary of work completed.
2. Files created, modified or deleted.
3. Important technical decisions.
4. Commands and tests executed.
5. Validation results.
6. Outstanding issues and risks.
7. Any action requiring user approval.

Do not claim that files were committed, pushed, deployed or published
unless the corresponding operation actually succeeded.

## 14. Final Principle

Protect the user's data, repository, infrastructure and credentials.

Prefer inspection before modification, verification before completion
and explicit approval before destructive or irreversible operations.
