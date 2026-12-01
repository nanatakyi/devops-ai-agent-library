# Engineering Skills Registry

## Purpose

This directory contains reusable engineering skills for AI coding agents.
Each skill provides domain-specific procedures, technical standards,
security requirements, validation steps and operational guidance.

The registry is the central inventory of all skills maintained in this
repository.

## Available Skills

| Skill | Directory | Description |
|---|---|---|
| CI/CD Engineering | `cicd/` | Pipeline design, automation, testing, releases, deployment and DevSecOps |
| Docker Engineering | `docker/` | Containers, images, Dockerfiles, Compose, networking, volumes and container security |
| Git and GitHub Engineering | `git-github/` | Git workflows, branches, commits, pull requests, GitHub Actions and repository management |
| Kubernetes Engineering | `kubernetes/` | Cluster administration, workloads, services, storage, security, Helm and GitOps |
| Linux Networking | `linux/` | Linux network interfaces, routing, DNS, DHCP, SSH, firewalls and troubleshooting |
| Network Engineering | `networking/` | TCP/IP, subnetting, VLANs, switching, routing, wireless and network security |

## Skill Discovery

Every skill must have its own directory containing a `SKILL.md` file.

Example:

    skills/
    ├── README.md
    ├── docker/
    │   └── SKILL.md
    ├── kubernetes/
    │   └── SKILL.md
    └── networking/
        └── SKILL.md

Agents should:

1. Read the repository's root `AGENTS.md`, when available.
2. Identify the task and determine which skills apply.
3. Read the relevant `SKILL.md` before performing specialized work.
4. Follow the repository's security, approval and operational requirements.
5. Avoid loading unrelated skills unnecessarily.

## Mandatory Skill Registration Policy

Creating a new skill requires updating this registry in the same approved change.

Whenever an agent creates a new skill, it MUST:

1. Check whether an equivalent skill already exists.
2. Create a dedicated directory under `skills/`.
3. Create a professionally structured `SKILL.md`.
4. Include valid YAML frontmatter with a skill name and description.
5. Document the skill's purpose, scope, procedures, safety requirements,
   validation and troubleshooting guidance.
6. Add the new skill to this `README.md`.
7. Check for naming conflicts and broken references.
8. Validate the new skill and its registry entry.
9. Report the files created or modified.

A skill is not considered fully integrated until its registry entry
has been added and validated.

Do not silently create unregistered skills.

## Skill Quality Standards

Every skill should:

- Have a clear, specific name and useful description.
- Use consistent Markdown formatting.
- Explain procedures accurately and in a logical sequence.
- Include practical commands and examples where appropriate.
- Identify destructive, irreversible and security-sensitive operations.
- Require approval for operations that could cause data loss or service disruption.
- Follow least-privilege and secure configuration principles.
- Include verification and troubleshooting procedures.
- Avoid duplicating the repository's central policies.
- Reference authoritative technical documentation where appropriate.

## Naming and Maintenance

- Use lowercase directory names.
- Use hyphens for multiword directory names.
- Keep the skill's declared name consistent with its directory name.
- Update this registry whenever a skill is added, renamed or removed.
- Review skills periodically for outdated commands, deprecated tools
  and security recommendations.
- Preserve existing skill content unless changes have been reviewed
  and authorized.

## Current Skill Count

**Registered skills: 6**

Last reviewed: 2026-11-30
