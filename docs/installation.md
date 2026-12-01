# Installation and Setup Guide

> Complete installation, configuration and integration instructions for the AI Agent Engineering Library.

---

## 1. Overview

This guide explains how to install and configure the AI Agent Engineering Library for use with supported AI coding agents.

The library provides reusable engineering instructions, specialized skills, configuration references, templates and technical documentation.

This repository is a documentation and instruction library, not a packaged
application with a general-purpose installer. Cloning or downloading it does
not automatically install instructions into an AI agent. Select and integrate
only the files supported by the target agent and project.

It is designed to support:

- OpenAI Codex.
- Anthropic Claude Code.
- GitHub Copilot.
- Other compatible AI coding agents.

The installation process should preserve existing user configurations and project files.

## 2. Prerequisites

No language runtime is required just to read or reuse the documentation. Choose
tools according to the integration you plan to use.

| Tool | When it is needed |
|---|---|
| Git | Clone the repository and retrieve later updates |
| Visual Studio Code or another editor | Browse and edit the files |
| Git Bash, Bash, or PowerShell | Run commands appropriate to your operating system |
| Internet connection | Clone/download the repository or consult online documentation |
| Python 3 | Optional; only needed for Python-based validation or automation |
| Docker | Optional; only needed for container-related examples or workflows |

### Recommended environment

For Windows users:

- A Windows release currently supported by Microsoft.
- Visual Studio Code.
- Git for Windows.
- Git Bash.
- Docker Desktop, where container workflows are required.

For Linux and macOS users:

- A supported distribution or macOS version.
- Git.
- A terminal and compatible editor.

The repository does not currently define a build or package-install step.
Individual examples may require additional tools; verify their prerequisites
before running them.

## 3. Obtain the Repository

### Option 1: Clone from GitHub

Open Git Bash or a terminal.

Navigate to your preferred development directory:

```bash
cd ~/Documents
```

Clone the repository:

```bash
git clone <repository-url>
```

Navigate into the repository:

```bash
cd <repository-directory>
```

Verify the repository:

```bash
git status
```

Expected output should indicate that you are on a branch and the working tree is clean, unless you already have local changes.

### Option 2: Download the Repository

If you do not want to use Git:

1. Open the repository on GitHub.
2. Select **Code**.
3. Select **Download ZIP**.
4. Extract the downloaded archive.
5. Open the extracted directory in Visual Studio Code.

Git is recommended because it makes future updates easier.

## 4. Inspect the Repository

Before configuring any AI agent, inspect the repository structure.

The checked repository layout on 2026-12-01 is:

```text
devops-ai-agent-library/
├── MEMORY.md
├── README.md
├── CONTRIBUTING.md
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

This is a dated snapshot, not an installation guarantee.
`config/gemini-settings.json` and `config/settings.json` are now populated
human-readable policy references, not native tool configurations, formal
schemas or automatically enforced policies. The root README, all files under
`instructions/`, and the usage and troubleshooting guides are populated now.
Do not treat an empty file as usable configuration or guidance. The repository
had no root `AGENTS.md` or `skills/README.md` in that inventory. Recheck the
current tree and file contents before relying on any path or adding files.

### Important files to review

Inspect applicable files before integration:

1. `README.md` — populated project overview and navigation; verify its current
   contents before relying on inventory details.
2. Applicable `AGENTS.md` files, if present; do not assume a root file exists.
3. `MEMORY.md` — library-specific project knowledge; do not copy it as memory
   for an unrelated application.
4. `CONTRIBUTING.md` — contribution requirements.
5. Relevant files under `agents/`, `instructions/`, `skills/`, `config/`, and
   `templates/`; verify paths and contents before relying on them.

## 5. Install in Visual Studio Code

### Step 1: Open the repository

From Git Bash, inside the repository directory, run:

```bash
code .
```

Alternatively:

1. Open Visual Studio Code.
2. Select **File**.
3. Select **Open Folder**.
4. Choose the extracted repository directory.

### Step 2: Review the files

Confirm that the main instruction files and skill directories are visible in the Explorer panel.

### Step 3: Open the integrated terminal

Use:

```text
Ctrl + `
```

Select Git Bash if it is installed and configured as a terminal profile.

### Step 4: Check Git status

```bash
git status
```

Do not overwrite existing changes while configuring the library.

## 6. OpenAI Codex Integration

Codex supports repository-level instructions through `AGENTS.md` and user-level configuration through its supported configuration mechanisms.

The checked library repository itself has no root `AGENTS.md`; its files under
`agents/` and `skills/` are not automatically loaded just because the
repository is open. Verify Codex's current discovery rules and explicitly
reference or adapt only the relevant guidance in the target project's
instructions.

### 6.1 Repository-level integration

For a project using this engineering library, use a root `AGENTS.md` when
appropriate. If one already exists, preserve and extend it rather than
replacing it. Create a new instruction file only within the authorized scope.

Example:

```text
my-application/
├── AGENTS.md
├── MEMORY.md
├── skills/
└── src/
```

The root `AGENTS.md` should explain:

- Which engineering standards apply.
- Where additional instructions are stored.
- How agents discover relevant skills.
- Which operations require approval.
- How project memory is maintained.

### 6.2 Codex configuration

Codex CLI uses its supported configuration format, commonly TOML.

A typical user-level configuration location is:

```text
~/.codex/config.toml
```

Do not assume `codex-settings.json` is automatically loaded by Codex.

The library's [`config/codex-settings.json`](../config/codex-settings.json)
is a policy reference, not Codex's native TOML configuration. Do not copy it
over `config.toml` or claim it is loaded automatically. Back up and carefully
merge any required user-level configuration, verify supported keys against
current Codex documentation, and avoid exposing private settings.

### 6.3 Verify Codex

Check whether Codex is installed and available.

```bash
codex --version
```

If installed, open the target project using the supported Codex workflow and verify that it recognizes the repository instructions.

Official documentation:

https://developers.openai.com/codex/

## 7. Claude Code Integration

Claude Code supports project instructions through `CLAUDE.md`; current
versions can also use `AGENTS.md` as project instructions. Verify the
instruction discovery behavior for the installed version. Neither the
library's `agents/` files nor its skills are automatically applied just
because the library repository is open.

### 7.1 Project-level instructions

For a Claude Code project, use:

```text
my-application/
├── CLAUDE.md
├── AGENTS.md
├── MEMORY.md
└── skills/
```

A project-level `CLAUDE.md` should explain how Claude Code uses the library and where to find the relevant instructions.

Do not assume Claude Code automatically reads every file in the library.
`MEMORY.md` is a project document and is not necessarily Claude Code's
auto-memory file; explicitly reference it if it should be used as project
context.

### 7.2 Settings configuration

Common Claude Code settings locations include:

| Scope | Location |
|---|---|
| User | `~/.claude/settings.json` |
| Project | `.claude/settings.json` |
| Local project | `.claude/settings.local.json` |

Check the current Claude Code documentation for supported settings and permissions before copying configuration.

**Important:** Back up existing settings before making changes. Do not replace a working settings file blindly.

The library's [`config/claude-settings.json`](../config/claude-settings.json)
is an example/reference. Review its settings and merge only compatible
entries; do not overwrite an existing project or user settings file.

### 7.3 Verify Claude Code

Check installation:

```bash
claude --version
```

Open the project using Claude Code and verify that the project instructions are available.

Official documentation:

https://code.claude.com/docs/en/memory

## 8. GitHub Copilot Integration

GitHub Copilot supports repository and path-specific instruction files.
Supported Copilot agent experiences can also use `AGENTS.md`; verify the
feature and IDE/version in use because support can differ across Copilot
surfaces.

### 8.1 Repository instructions

A common repository instruction location is:

```text
.github/copilot-instructions.md
```

This file should contain concise project-wide guidance and direct Copilot to relevant engineering standards where appropriate.

Repository-wide and path-specific instructions are separate from the
library's `agents/` directory. Add or adapt them in the target application
only when authorized, and preserve existing instruction content.

### 8.2 Path-specific instructions

For specialized guidance, use supported path-specific instruction files:

```text
.github/
└── instructions/
    ├── docker.instructions.md
    ├── kubernetes.instructions.md
    └── networking.instructions.md
```

Use the appropriate supported frontmatter and file patterns for the installed Copilot version.

Do not assume that arbitrary Markdown files in `skills/` are automatically
discovered by Copilot. Link or adapt them through supported instruction
mechanisms and verify that the intended agent can access them.

### 8.3 Verify Copilot

1. Open the project in Visual Studio Code.
2. Confirm GitHub Copilot is installed and authenticated.
3. Open Copilot Chat.
4. Ask it to summarize the project's engineering instructions.
5. Confirm that its response reflects the intended repository guidance.

Official documentation:

https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions

## 9. Using Engineering Skills

Skills provide specialized instructions for different engineering tasks.

### Available skills

| Skill | Location | Purpose |
|---|---|---|
| CI/CD | `skills/cicd/SKILL.md` | Pipeline automation and software delivery |
| Docker | `skills/docker/SKILL.md` | Container engineering |
| Git and GitHub | `skills/git-github/SKILL.md` | Repository and GitHub workflows |
| Kubernetes | `skills/kubernetes/SKILL.md` | Container orchestration |
| Linux networking | `skills/linux/SKILL.md` | Linux network administration |
| Networking | `skills/networking/SKILL.md` | Network engineering |

### How to use a skill

When starting a technical task:

1. Identify the engineering domain.
2. Check the current `skills/` directories and any existing index.
3. Confirm the skill file exists and read its `SKILL.md`.
4. Follow its technical workflow and safety requirements.
5. Verify the outcome.

The checked repository does not contain `skills/README.md`. Do not assume an
index exists; use the verified skill paths above and recheck the current tree.
If no suitable index exists, create one only when authorized; otherwise report
the gap rather than silently creating unrelated documentation.

### Skill integration

Each AI agent may have a different skill discovery mechanism.

For example, some agents support native skill directories, while others rely on instruction files that reference reusable Markdown documentation.

Always follow the target agent's supported mechanism.

## 10. Using the Library in Another Project

You can reuse the engineering library across multiple software repositories.

### Recommended approach

Create a new project:

```text
my-application/
├── AGENTS.md
├── README.md
├── MEMORY.md
├── .github/
├── docs/
├── skills/
└── src/
```

Then:

1. Adapt the central instructions to the new project.
2. Add project-specific architecture information.
3. Reference relevant engineering skills.
4. Configure the appropriate AI coding agent.
5. Preserve project-specific settings and conventions.
6. Validate that the agent reads the intended instructions.

Do not copy the library's `MEMORY.md` as the new application's project memory;
create or update memory from verified facts about that application. Do not
overwrite existing project instructions or settings. Copy only the relevant
guidance, or use a controlled reference, submodule, or approved synchronization
process when centralized maintenance is preferred.

## 11. Updating the Library

If you installed the library using Git, updates can be retrieved from the remote repository.

First inspect the working tree:

```bash
git status
```

Review the current branch:

```bash
git branch --show-current
```

Confirm that the branch has the intended upstream before comparing or pulling:

```bash
git rev-parse --abbrev-ref --symbolic-full-name @{upstream}
```

If no upstream is configured, stop and identify the correct remote and branch
before integrating changes.

Fetch remote changes:

```bash
git fetch
```

Review incoming changes before integrating them:

```bash
git log --oneline HEAD..@{upstream}
```

Only integrate changes after reviewing them and confirming that local work will not be overwritten.

For a fast-forward-only update, when the working tree is clean and the upstream is correct:

```bash
git pull --ff-only
```

Do not use destructive reset or clean commands as a shortcut to resolve update conflicts.

If you downloaded a ZIP archive rather than cloning with Git, download a fresh
copy to a separate directory and compare it with your local version. Do not
extract over existing work or replace project instructions blindly.

### Keeping Project Knowledge Current

Whenever new, verified, durable information about installation, supported
platforms, agent integration, or repository structure is discovered or
established, update the appropriate source of truth in the same authorized
task instead of leaving it only in chat. Update this guide for reusable setup
procedures; update the owning agent or skill for domain-specific guidance;
update `MEMORY.md` for cross-cutting library facts; and keep any existing
indexes and links consistent.

Do not treat every new observation as durable knowledge. Exclude transient
command output, speculation, credentials, secrets, private keys, and sensitive
personal or operational data. Verify uncertain facts or label them
unverified. If a necessary update is outside the authorized scope, report the
finding and the specific file that needs updating.

## 12. Installation Validation Checklist

Use this checklist after installation.

### Repository
- [ ] Repository downloaded or cloned.
- [ ] Repository opens successfully in the editor.
- [ ] Main documentation is available.
- [ ] Directory structure is correct.
- [ ] If cloned with Git, the working tree and branch have been checked.
- [ ] If downloaded as a ZIP, the extracted files have been verified.

### Agent integration
- [ ] Selected AI agent is installed.
- [ ] Agent is authenticated where required.
- [ ] Correct instruction files are in place.
- [ ] Configuration formats have been validated.
- [ ] Agent recognizes the intended instructions.

### Skills
- [ ] Available skill directories and any existing index have been checked.
- [ ] No absent skill index is assumed to exist.
- [ ] Relevant skill documentation is accessible.
- [ ] New or changed skills are reflected in the existing index when one exists.

### Security
- [ ] Existing configurations are backed up before modification.
- [ ] Secrets are not committed.
- [ ] Permissions follow least privilege.
- [ ] Destructive operations require approval.

## 13. Troubleshooting

### Problem: `git` command not found

**Possible cause:** Git is not installed or is not available in the system PATH.

**Resolution:**

Install Git for your operating system and reopen the terminal.

Verify:

```bash
git --version
```

### Problem: `code .` does not work

**Possible cause:** Visual Studio Code command-line integration is not available in PATH.

**Resolution:**

Open Visual Studio Code manually and use **File → Open Folder**.

### Problem: Codex does not recognize instructions

**Possible cause:**

- `AGENTS.md` is in the wrong directory.
- The project was opened from a different working directory.
- Instructions are conflicting.
- The file is not included in the agent's instruction discovery scope.

**Resolution:**

Verify the repository root and inspect the applicable instruction files.

### Problem: Claude Code does not recognize settings

**Possible cause:**

- Incorrect settings location.
- Invalid JSON.
- Unsupported settings property.
- Project settings are not being loaded.

**Resolution:**

Validate JSON syntax and compare configuration against current official documentation.

### Problem: Copilot ignores repository instructions

**Possible cause:**

- Incorrect instruction filename.
- Instructions are outside the repository.
- Unsupported instruction format.
- Copilot is not using the expected workspace.

**Resolution:**

Check the supported repository instruction mechanism and confirm the active workspace.

### Problem: Agent cannot find a skill

**Possible cause:**

- Skill directory is missing.
- Skill is not registered.
- The agent has no mechanism to discover the skill automatically.
- Instructions do not reference the skill.

**Resolution:**

Check the current `skills/` directories, confirm the `SKILL.md` path exists,
and review the selected agent's supported skill-discovery mechanism. Update an
existing index if available; do not assume `skills/README.md` exists.

## 14. Security Recommendations

Follow these security requirements during installation and ongoing use.

- Do not publish private settings or credentials.
- Do not commit `.env` files.
- Do not expose API keys or access tokens.
- Review permission changes before applying them.
- Back up existing configuration files.
- Avoid granting agents unrestricted system access.
- Use project-specific permissions where possible.
- Keep AI coding tools and their integrations updated.
- Review third-party skills before trusting them.
- Do not execute commands copied from untrusted documentation without understanding their effects.

## 15. Uninstallation

Uninstallation should remove only the integration created for this library.

Before removal:

1. Identify which files belong to the library.
2. Identify which files were already present.
3. Back up modified configurations.
4. Check whether other projects depend on shared files.
5. Obtain approval before deleting files or configurations.

Do not remove global agent settings simply because this library is no longer required.

## 16. Official Documentation

Use these sources for the latest installation and configuration requirements.

| Platform | Documentation |
|---|---|
| OpenAI Codex | https://developers.openai.com/codex/ |
| Claude Code | https://code.claude.com/docs/en/memory |
| GitHub Copilot | https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions |
| Visual Studio Code | https://code.visualstudio.com/docs |
| Git | https://git-scm.com/doc |
| Docker | https://docs.docker.com/ |

Agent configuration formats and capabilities can change. Always verify current official documentation before modifying global or project-level settings.

---

## Final Recommendation

The AI Agent Engineering Library should be installed and maintained as a
controlled engineering knowledge base.

Verify every integration and configuration change. Register new or changed
skills in an existing index when available; if no suitable index exists,
create one only when authorized or report the gap. Preserve existing user
settings and security controls. Keep this guide and the appropriate source of
truth current whenever verified, durable installation knowledge changes.

**Installation is complete only when the intended AI agent can access the correct instructions and relevant skills, and its behaviour has been verified.**