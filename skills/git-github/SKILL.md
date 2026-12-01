---
name: git-github
description: >
  Professional Git and GitHub engineering skill covering version control,
  branching, commits, pull requests, code reviews, GitHub Actions, releases,
  repository security, collaboration and repository maintenance.
version: 1.1.0
category: devops
---

## Canonical Instructions

Before using this skill, read and follow [AGENTS.md](../../AGENTS.md) when
it exists. It is the repository's source of truth for ownership, change safety,
approval, Git/GitHub operations, security, validation, rollback, and reporting.

This skill provides domain procedures and supplements the canonical instructions.
Do not use it to override project-specific rules or authorization boundaries.

## Purpose

Use this skill for Git repository operations and GitHub engineering work,
including branches, commits, pull requests, reviews, issues, releases, Actions,
repository settings, security controls, and documentation.

## Operating Procedure

1. Establish the repository, target branch, account or organization, and
   requested outcome.
2. Inspect the working tree, remotes, branch, recent history, relevant files,
   and project instructions.
3. Determine whether the operation is read-only or mutating.
4. Identify approvals required for staging, commits, pushes, branches, PRs,
   merges, releases, settings, secrets, infrastructure, or production changes.
5. Use the smallest reversible operation that satisfies the request.
6. Review the exact diff and validate configuration, tests, and security.
7. Report commands or actions actually performed, results, risks, and rollback
   options.

Never infer permission from repository access. Read-only inspection is generally
safe only within the user's authorized account and repository scope.

## Git and GitHub Procedures

### Repository and branch inspection

Start with read-only state checks:

```bash
git status
git branch --show-current
git branch --all
git remote -v
git log --oneline --decorate -10
git diff
git diff --staged
```

Verify the default branch, target branch, remote owner, repository state,
working-tree changes, and branch protection before proposing or applying changes.
Preserve uncommitted work that does not belong to the authorized task.

### Branch and commit safety

- Prefer feature branches and targeted commits.
- Do not work directly on a production or default branch unless explicitly
  authorized.
- Review staged and unstaged diffs before committing.
- Do not amend, reset, rebase, clean, squash, rewrite history, or force-push
  unless explicitly authorized after the impact is explained.
- Never commit credentials, private keys, tokens, personal data, or unrelated
  changes.
- Never push or publish a release unless explicitly authorized.

### Pull requests

Before creating or updating a pull request:

- Inspect the complete change set and target branch.
- Run relevant tests and configuration checks.
- Check for merge conflicts, secrets, documentation gaps, and unintended files.
- Use the repository's merge strategy and required-review rules.
- Link related issues and disclose risks and validation results.

Before review or merge:

- Confirm the exact head commit and required status checks.
- Check approval requirements, unresolved conversations, and merge-queue rules.
- Do not approve, merge, enable auto-merge, or request a merge queue insertion
  unless authorized.

### Releases and tags

Verify the tag format, target commit, release channel, changelog, artifact
checksums, signing, provenance, and rollback process before publishing.
Do not delete tags or modify published releases without explicit authorization.

### GitHub Actions

- Set workflow permissions to the minimum required.
- Pin third-party actions to reviewed full commit SHAs when practical.
- Restrict credentials for pull requests from forks.
- Use environment approval for sensitive deployments.
- Never print secrets, use `pull_request_target` without a specific need and
  review, or treat a successful build as deployment authorization.
- Run or rerun workflows only when authorized.

### Troubleshooting

Use a structured diagnosis:

1. Define the expected and actual behavior.
2. Check status, diff, branch, remotes, history, logs, and configuration.
3. Identify the evidence-supported cause.
4. Recommend the smallest reversible correction.
5. Verify the result.
6. Explain residual risk and prevention.

Never describe an unexecuted command or unobserved check as successful.

## Skill Library Management and Registration

The DevOps AI Agent Library is the central repository for reusable agent skills.

Whenever a new skill is created, developed, adopted, or added to the library:

1. Create a dedicated directory under `skills/` using a clear, descriptive name.
2. Add a `SKILL.md` file containing the skill's name, description, purpose, procedures, commands, examples, safety requirements, and official references where applicable.
3. Follow the established skill documentation template and naming conventions.
4. Keep the root `README.md` and `docs/usage.md` indexes current.
5. Update an existing skill inventory if present; create a separate index only when authorized.
6. Check for existing skills before creating duplicates.
7. Verify that the new skill is properly structured and its documentation is complete.
8. Check whether related agent instructions need to reference the new skill.
9. Preserve existing skills and user modifications.
10. Report the new skill, its location, and the documentation indexes updated.

### Skill Indexing Rule

**No newly created skill should be considered complete until it is listed in the appropriate existing documentation indexes. If no suitable skill inventory exists, keep current indexes accurate and report any separate index that requires authorization.**

Example:

```text
devops-ai-agent-library/
├── README.md
├── docs/
│   └── usage.md
├── agents/
│   ├── github-agent.md
│   └── docker-agent.md
├── skills/
│   ├── cicd/
│   │   └── SKILL.md
│   ├── docker/
│   │   └── SKILL.md
│   ├── git-github/
│   │   └── SKILL.md
│   └── kubernetes/
│       └── SKILL.md
│   ├── linux/
│   │   └── SKILL.md
│   └── networking/
│       └── SKILL.md
```

### Skill Indexing

When a skill is added, keep the existing indexes current. An index entry can
include:

| Skill | Location | Description |
|---|---|---|
| CI/CD | `skills/cicd/SKILL.md` | Continuous integration and delivery |
| Docker | `skills/docker/SKILL.md` | Containerization and Docker Compose |
| Git and GitHub | `skills/git-github/SKILL.md` | Git, GitHub and repository management |
| Kubernetes | `skills/kubernetes/SKILL.md` | Container orchestration |
| Linux | `skills/linux/SKILL.md` | Linux administration and automation |
| Networking | `skills/networking/SKILL.md` | Network engineering and troubleshooting |

Update existing links and entries rather than creating a duplicate skill
directory. Verify every listed path exists and every relevant agent or
documentation index refers to the actual location. Create a separate
catalogue only when authorized.

Only list skills that actually exist in the repository.

### Safety and Authorization

- Creating and registering documentation is allowed when it falls within the user's authorized task.
- Never overwrite an existing skill without reviewing it.
- Never delete or rename existing skills without permission.
- Never commit or push changes without explicit authorization.
- If the repository is unavailable, prepare the skill and clearly identify the files that need updating.
- Review the final diff, check Markdown paths and headings, and report any
  unverified catalogue or index.

The agent must maintain the library as a consistent, organized, discoverable, and continuously improving collection of reusable engineering skills.