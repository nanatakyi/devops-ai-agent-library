# Troubleshooting Guide

> A structured troubleshooting reference for diagnosing, investigating, resolving and documenting technical problems across the AI Agent Engineering Library and its supported engineering environments.

---

## 1. Purpose

This document establishes a consistent troubleshooting methodology for developers and AI coding agents using the AI Agent Engineering Library.

Troubleshooting guidance does not grant permission to inspect private data or
change systems. Follow applicable higher-priority and project instructions,
and verify the target, scope, and authorization before any state-changing action.

It covers common problems involving:

- AI coding agents.
- Agent instruction files.
- Configuration files.
- Skill discovery and execution.
- Git and GitHub.
- Linux and Windows environments.
- Docker and Docker Compose.
- Kubernetes.
- CI/CD pipelines.
- Networking and connectivity.
- Software development environments.
- Security and permissions.

The objective is to resolve problems systematically, safely and with verifiable results.

## 2. Troubleshooting Principles

All troubleshooting activities must follow these principles.

### 2.1 Diagnose before modifying

Never make random configuration changes or execute commands repeatedly without understanding the failure.

First establish:

- What is failing?
- When did the problem begin?
- What changed recently?
- Which component is responsible?
- What evidence supports the suspected cause?

### 2.2 Preserve existing work

Before troubleshooting:

- Inspect the working directory.
- Check Git status when the project is a Git repository.
- Identify uncommitted changes.
- Preserve configuration files.
- Avoid overwriting user data.
- Back up important configuration before modifying it.
- Collect only the evidence needed to diagnose the issue.
- Sanitize logs, command output, remote URLs, and screenshots before sharing.

Never request or record passwords, tokens, private keys, full secret-bearing
environment dumps, or unnecessary personal, customer, or operational data.

### 2.3 Use evidence-based diagnosis

Prefer:

- Error messages.
- Application logs.
- System logs.
- Configuration inspection.
- Network tests.
- Version checks.
- Reproduction steps.
- Automated validation.

Do not present an unverified assumption as the confirmed root cause.

### 2.4 Apply minimal fixes

Prefer the smallest change that resolves the actual problem.

Avoid unnecessary:

- Reinstallations.
- Configuration resets.
- Permission changes.
- Dependency upgrades.
- Firewall modifications.
- Service restarts.
- Data deletion.

### 2.5 Verify the solution

After applying a fix:

1. Repeat the original failing operation.
2. Confirm the expected result.
3. Check for secondary problems.
4. Review modified files.
5. Document the resolution.

When verification is incomplete, report the issue as unresolved or partially
verified; do not imply that it is fixed.

---

## 3. Standard Troubleshooting Workflow

Every AI agent should follow this process.

```text
       Identify the Problem
                |
                v
       Collect Error Evidence
                |
                v
       Inspect Environment
                |
                v
       Reproduce the Failure
                |
                v
       Identify Root Cause
                |
                v
       Assess Risk of Fix
                |
                v
       Obtain Approval if Needed
                |
                v
       Apply Minimal Fix
                |
                v
       Verify the Result
                |
                v
       Document Resolution
```

### Step 1: Identify the problem

Record:

- Error message.
- Affected application or service.
- Operating system.
- Software version.
- Expected behaviour.
- Actual behaviour.
- Frequency of occurrence.

### Step 2: Collect evidence

Use available logs and diagnostic commands.

Minimize collection and sanitize anything shared. Do not request passwords,
private keys, API tokens, or complete secret-bearing environment dumps.
Replace documentation placeholders such as `<service-name>` with verified
values before running a command; do not paste the angle-bracketed placeholder
literally.

### Step 3: Inspect the environment

Check:

- Current working directory.
- Installed software versions.
- Relevant configuration.
- Network connectivity.
- Service status.
- Available resources.
- Recent changes.

### Step 4: Reproduce the failure

If safe, repeat the operation using the same conditions.

Do not reproduce a destructive production operation without explicit approval.

### Step 5: Identify the root cause

Separate symptoms from causes.

For example:

| Symptom | Possible root cause |
|---|---|
| Application unavailable | Service stopped or network issue |
| Docker command fails | Docker daemon unavailable |
| Pipeline fails | Test, configuration or permission error |
| Agent ignores instructions | Incorrect instruction discovery |
| Deployment fails | Incorrect cluster, permissions or manifest |
| DNS lookup fails | Resolver or DNS configuration issue |

### Step 6: Apply and verify the fix

Explain the change, perform the authorized operation and verify the result.

---

## 4. AI Agent Troubleshooting

### 4.1 Agent does not follow project instructions

**Possible causes:**

- Instruction file is missing.
- File is in the wrong directory.
- Incorrect filename.
- Agent does not support that instruction mechanism.
- Instructions conflict.
- The workspace root is incorrect.
- Instructions exceed the agent's applicable context.

**Investigation:**

```bash
pwd
find . -path './.git' -prune -o -type f \
  \( -name "AGENTS.md" -o -name "CLAUDE.md" \
  -o -name "copilot-instructions.md" -o -name "*.instructions.md" \) -print
```

On Windows PowerShell, inspect likely instruction files with:

```powershell
Get-ChildItem -Path . -Recurse -File |
  Where-Object {
    $_.FullName -notmatch '[\\/]\.git[\\/]' -and
    ($_.Name -in @('AGENTS.md', 'CLAUDE.md', 'copilot-instructions.md') -or
     $_.Name -like '*.instructions.md')
  }
```

**Resolution:**

1. Confirm the correct project root.
2. Verify the instruction filename.
3. Check the target agent's instruction discovery rules.
4. Remove conflicting or duplicated instructions where authorized.
5. Reference specialized instructions from the appropriate entry point.
6. Restart or reload the agent session if required.

**Verification:** Ask the agent to summarize the active project instructions and compare the result with the actual files.

### 4.2 Agent cannot find a skill

**Possible causes:**

- Skill directory does not exist.
- Incorrect `SKILL.md` filename.
- Skill is absent from an existing inventory or is not referenced by the agent.
- Invalid YAML frontmatter.
- Agent does not automatically discover arbitrary Markdown skills.
- Missing references in the central instructions.

**Investigation:**

```bash
find skills -maxdepth 3 -type f
```

Inspect the existing skill index if one is present, and verify the actual skill
path. Do not assume a central catalogue exists:

```text
skills/<skill-name>/SKILL.md
```

**Resolution:**

- Correct the directory and filename.
- Validate YAML frontmatter.
- Update the existing skill inventory or index, if present.
- Update the relevant agent integration instructions.
- Verify compatibility with the target agent.

If there is no suitable index, create one only when authorized; otherwise
report the gap. A skill must be discoverable through the target agent's
supported mechanism before it is considered integrated.

### 4.3 Agent gives inconsistent answers

**Possible causes:**

- Conflicting instruction files.
- Outdated memory.
- Multiple skills giving contradictory guidance.
- Missing project context.
- Unsupported assumptions.

**Resolution:**

1. Inspect the relevant instructions.
2. Identify conflicting rules.
3. Establish a clear instruction hierarchy.
4. Correct outdated memory.
5. Reference authoritative documentation.
6. Require the agent to distinguish confirmed facts from assumptions.

### 4.4 Agent executes an unexpected command

Stop and investigate before allowing further operations.
Pause further automated state changes and notify the user with a concise
description of what happened. Preserve relevant evidence, but sanitize it
before sharing.

Check:

- What command was executed?
- What files or services were affected?
- Was the command destructive?
- Did it expose sensitive information?
- Are backups or recovery procedures available?

Do not attempt automatic cleanup until the impact is understood.

---

## 5. Configuration File Troubleshooting

### 5.1 Invalid JSON

**Symptoms:**

- Configuration fails to load.
- Parsing errors.
- Unexpected settings behaviour.

**Common causes:**

- Missing commas.
- Extra commas.
- Unclosed quotation marks.
- Incorrect braces.
- Comments in strict JSON files.
- Invalid property types.

Run the examples from the repository root, or adjust the paths for your
current directory.

**Validation with Python:**

```bash
python -m json.tool config/claude-settings.json
```

For another JSON file:

```bash
python -m json.tool config/codex-settings.json
```

A successful validation prints formatted JSON.

This verifies JSON syntax, not whether the configuration is supported by a
particular AI agent. `config/settings.json` is now a populated,
human-readable policy reference with no formal schema or automatic consumer;
do not treat it as native or enforced agent configuration. Keep validation
output local and sanitize it before sharing.

### 5.2 Invalid YAML

**Symptoms:**

- Pipeline configuration rejected.
- Skill frontmatter fails to load.
- Unexpected parsing behaviour.

**Possible causes:**

- Incorrect indentation.
- Missing quotation marks.
- Invalid list structure.
- Incorrect data types.
- Incorrect frontmatter delimiters.

Use a YAML validator or the target platform's official validation tools.

Do not assume that valid YAML is also a valid GitHub Actions, GitLab CI or skill configuration.

### 5.3 Configuration changes do not take effect

Check:

1. Is the correct configuration file being edited?
2. Is another configuration overriding it?
3. Does the tool require a restart?
4. Is the property supported by the installed version?
5. Is the configuration at the correct scope?
6. Are permissions preventing the file from being read?

Back up existing configuration before making corrections.

---

## 6. Git and GitHub Troubleshooting

### 6.1 Git command not found

**Possible cause:** Git is not installed or not available in PATH.

Verify:

```bash
git --version
```

**Resolution:** Install Git for the operating system and reopen the terminal.

### 6.2 Authentication failure

**Possible causes:**

- Expired credentials.
- Incorrect remote URL.
- Missing repository permissions.
- SSH key not configured.
- Incorrect account.

Inspect:

```bash
git remote -v
```

Remote URLs can contain embedded credentials, and Git identity values can be
personal information. Inspect locally as needed, but sanitize output before
sharing or storing it.

For GitHub CLI:

```bash
gh auth status
```

Never share authentication tokens in logs or troubleshooting messages.

### 6.3 Merge conflict

Inspect:

```bash
git status
git diff
```

**Resolution:**

1. Identify conflicting files.
2. Understand both sets of changes.
3. Preserve required user modifications.
4. Resolve conflicts carefully.
5. Run relevant tests.
6. Review the final diff.

Do not use `git reset --hard` or `git clean -fd` as a shortcut.

### 6.4 Push rejected

Possible causes:

- Remote contains newer commits.
- Branch protection.
- Missing permissions.
- Required status checks have not passed.
- Incorrect upstream branch.

Inspect:

```bash
git status
git branch -vv
git remote -v
git log --oneline --decorate -5
```

Review the remote changes and determine the correct integration strategy.

Never force-push to bypass the rejection.

### 6.5 Wrong branch

Inspect:

```bash
git branch --show-current
git branch
```

Before switching branches, check whether uncommitted changes could be affected.

Do not discard local work merely to switch branches.

---

## 7. Linux Troubleshooting

### 7.1 System information

```bash
uname -a
cat /etc/os-release
hostnamectl
```

### 7.2 Disk space

```bash
df -h
```

Check directory usage:

```bash
du -sh .
```

### 7.3 Memory usage

```bash
free -h
```

### 7.4 Running processes

```bash
ps aux
```

Interactive process monitoring:

```bash
top
```

### 7.5 Service status

```bash
systemctl status <service-name>
```

Inspect service logs:

```bash
journalctl -u <service-name> --since "30 minutes ago"
```

### 7.6 Permission problems

Inspect:

```bash
ls -l <path>
id
```

Do not solve permission problems by automatically applying:

```bash
chmod -R 777
```

This grants excessive access and can introduce security vulnerabilities.

Identify the required user, group and permission first.

---

## 8. Windows Troubleshooting

### 8.1 Network configuration

PowerShell:

```powershell
ipconfig /all
```

This output may contain private network details; sanitize it before sharing.

### 8.2 Network connectivity

```powershell
ping <approved-host-or-ip>
```

For a TCP port check:

```powershell
Test-NetConnection -ComputerName <approved-host> -Port <port>
```

Use only a host and port you are authorized to test.

### 8.3 DNS resolution

```powershell
nslookup example.com
```

### 8.4 Listening ports

```powershell
Get-NetTCPConnection -State Listen
```

### 8.5 Running services

```powershell
Get-Service
```

### 8.6 Process inspection

```powershell
Get-Process
```

Use administrator privileges only when required.

Do not disable Windows Defender Firewall or security controls as a first troubleshooting step.

---

## 9. Docker Troubleshooting

### 9.1 Docker daemon unavailable

**Common symptom:**

```text
Cannot connect to the Docker daemon
```

**Possible causes:**

- Docker Desktop is not running.
- Docker Engine has stopped.
- Incorrect Docker context.
- WSL integration problem.
- Virtualization issue.

Inspect:

```bash
docker version
docker info
docker context ls
docker context show
```

**Resolution:**

1. Open Docker Desktop.
2. Wait until the Docker Engine is running.
3. Confirm the active Docker context.
4. Retry the original command.

Do not reinstall Docker before checking the daemon and context.

### 9.2 Container exits immediately

Inspect:

```bash
docker ps -a
```

Check logs:

```bash
docker logs <container-name>
```

Logs may contain credentials, tokens, personal data, or internal hostnames.
Inspect them locally and redact sensitive output before sharing.

Inspect configuration:

```bash
docker inspect <container-name>
```

Container inspection output can include secret-bearing environment variables.
Review it locally and share only sanitized excerpts.

Investigate:

- Application startup errors.
- Incorrect command or entrypoint.
- Missing environment variables.
- Dependency failures.
- Port conflicts.
- Application process termination.

### 9.3 Port already allocated

**Example error:**

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Inspect running containers:

```bash
docker ps
```

Inspect port mappings:

```bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

On Linux:

```bash
ss -ltnp
```

Use elevated privileges only if process details are required and you are
authorized to inspect them.

On Windows PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen
```

Choose an unused host port or investigate the existing service.

Example:

```bash
docker run --rm --name test-nginx -p 8086:80 <approved-image-ref>
```

Here:

- `8086` is the host port.
- `80` is the container port.

This starts a container and may download the image. Replace the placeholder
with a trusted, approved image reference; prefer an immutable digest where
supported. Run it only in an authorized non-production environment. It runs
in the foreground and removes the container when stopped because of `--rm`.

Do not stop an existing service without understanding its purpose.

### 9.4 Container name conflict

**Example:**

```text
Conflict. The container name is already in use
```

Inspect:

```bash
docker ps -a
```

Choose a different name or investigate the existing container.

Do not automatically remove containers to resolve name conflicts.

### 9.5 Image build failure

Inspect:

```bash
docker build -t myapp:local .
```

Review:

- Dockerfile instructions.
- Build context.
- `.dockerignore`.
- Dependency installation.
- Base image availability.
- Network connectivity.
- File permissions.

### 9.6 Volume and data problems

Inspect:

```bash
docker volume ls
docker volume inspect <volume-name>
```

Check container mounts:

```bash
docker inspect <container-name>
```

**Critical:** Docker volumes may contain databases and persistent application data.

Never execute volume removal or pruning commands without explicit authorization and a verified backup or recovery plan.

### 9.7 Docker Compose failure

Inspect:

```bash
docker compose ps
docker compose logs
docker compose config
```

Resolved Compose output and logs may expose interpolated secrets. Inspect them
locally and redact sensitive values before sharing.

Possible causes:

- Incorrect YAML.
- Missing environment variables.
- Invalid service names.
- Port conflicts.
- Incorrect volume paths.
- Application dependency failures.

Validate the configuration before recreating services.

---

## 10. Kubernetes Troubleshooting

### 10.1 Verify cluster access

```bash
kubectl version
kubectl config current-context
kubectl cluster-info
```

Always confirm the intended cluster before making changes.

### 10.2 Pod not starting

Inspect:

```bash
kubectl get pods -n <namespace>
kubectl describe pod <pod-name> -n <namespace>
```

Check logs:

```bash
kubectl logs <pod-name> -n <namespace>
```

Use the intended cluster and namespace; use `-A` only when cross-namespace
inspection is necessary and authorized. Logs and resource descriptions may
contain sensitive data, so sanitize output before sharing.

For previous container logs:

```bash
kubectl logs <pod-name> -n <namespace> --previous
```

Common causes:

- Image pull failures.
- Invalid environment variables.
- Missing configuration.
- Resource constraints.
- Application startup failure.
- Failed health probes.

### 10.3 ImagePullBackOff

Investigate:

- Image name.
- Image tag.
- Registry availability.
- Registry authentication.
- Image pull secrets.
- Network access.

Do not expose registry credentials while troubleshooting.

### 10.4 CrashLoopBackOff

Inspect:

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous
```

Identify why the application process exits repeatedly.

### 10.5 Service not accessible

Inspect:

```bash
kubectl get services -n <namespace>
kubectl get endpoints -n <namespace>
kubectl get pods -n <namespace>
```

Investigate:

- Service selectors.
- Pod labels.
- Target ports.
- Network policies.
- Ingress configuration.
- DNS resolution.

### 10.6 Deployment rollout failure

Inspect:

```bash
kubectl rollout status deployment/<deployment-name> -n <namespace>
kubectl describe deployment/<deployment-name> -n <namespace>
```

Do not automatically roll back or delete production workloads without assessing impact and obtaining required approval.

---

## 11. CI/CD Troubleshooting

### 11.1 Pipeline fails immediately

Check:

- Workflow syntax.
- Trigger conditions.
- Runner availability.
- Required permissions.
- Missing variables.
- Unsupported action versions.

### 11.2 Dependency installation failure

Possible causes:

- Incorrect lockfile.
- Registry outage.
- Network problems.
- Authentication failure.
- Incompatible runtime version.

Inspect the package manager logs and lockfile.

### 11.3 Tests fail in CI but pass locally

Compare:

- Runtime versions.
- Environment variables.
- Operating systems.
- Dependency versions.
- Database configuration.
- Timezone and locale.
- External service availability.

Prefer reproducing the CI environment locally instead of randomly modifying the pipeline.

### 11.4 Docker image push failure

Check:

- Registry URL.
- Image name.
- Tag.
- Authentication.
- Repository permissions.
- Registry availability.

Never print registry credentials for debugging.

### 11.5 Deployment failure

Check:

- Target environment.
- Deployment permissions.
- Application health.
- Artifact availability.
- Configuration differences.
- Infrastructure capacity.
- Database migration compatibility.

Do not assume a failed deployment can be safely retried without checking for partially completed operations.

---

## 12. Networking Troubleshooting

### 12.1 Connectivity

```bash
ping -c 4 <approved-host-or-ip>
```

Replace the placeholder with an authorized target. If ICMP is blocked, use
other approved connectivity tests.

### 12.2 DNS

```bash
dig example.com
```

Alternative:

```bash
nslookup example.com
```

### 12.3 Routing

```bash
ip route
```

### 12.4 Network interfaces

```bash
ip addr
```

### 12.5 Listening services

```bash
ss -tulpn
```

### 12.6 HTTP connectivity

```bash
curl -I --connect-timeout 10 https://example.com
```

Replace the example URL with the intended, approved service endpoint. Do not
probe external systems unless authorized.

### 12.7 Traceroute

```bash
traceroute example.com
```

On Windows:

```powershell
tracert example.com
```

Trace routes only to an approved endpoint; network policy may block or flag
these probes.

### Troubleshooting sequence

```text
Application
    |
    v
Local Service
    |
    v
Network Interface
    |
    v
Default Gateway
    |
    v
DNS Resolution
    |
    v
Remote Network
    |
    v
Destination Service
```

Do not assume that a failed ping proves the destination application is unavailable.

---

## 13. Application Development Troubleshooting

### 13.1 Application does not start

Check:

- Runtime version.
- Startup command.
- Dependencies.
- Environment variables.
- Configuration files.
- Application logs.
- Port availability.

### 13.2 Database connection failure

Investigate:

- Database service status.
- Hostname and port.
- Database credentials without exposing them.
- Network connectivity.
- Firewall rules.
- Database permissions.
- Connection pool settings.
- TLS configuration.

Never delete or recreate a database simply to test connectivity.

### 13.3 Dependency errors

For Node.js:

```bash
node --version
npm --version
npm ls
```

For Python:

```bash
python --version
python -m pip --version
python -m pip check
```

For Java:

```bash
java -version
```

Check project-specific dependency management and lockfiles before upgrading packages.

---

## 14. Security and Permission Troubleshooting

Security problems require careful investigation.

### Common issues

- Permission denied.
- Authentication failure.
- Expired credentials.
- Certificate validation errors.
- Unauthorized API access.
- Missing role assignments.
- Secret access failure.
- Firewall restrictions.

### Diagnostic approach

1. Identify the affected account or service identity.
2. Identify the required permission.
3. Inspect the existing role or access policy.
4. Review relevant audit logs.
5. Determine whether the issue is authentication or authorization.
6. Apply the minimum required permission.
7. Verify access.

Never resolve permission errors by granting administrator access automatically.

Never disable TLS certificate verification as a permanent solution.

---

## 15. Performance Troubleshooting

When an application or infrastructure component is slow, investigate systematically.

### CPU

```bash
top
```

### Memory

```bash
free -h
```

### Disk

```bash
df -h
iostat
```

### Processes

```bash
ps aux --sort=-%cpu | head
```

Process arguments may contain credentials or tokens; inspect locally and
sanitize before sharing.

### Docker resource usage

```bash
docker stats
```

### Kubernetes resource usage

```bash
kubectl top nodes
kubectl top pods -n <namespace>
```

Investigate:

- CPU saturation.
- Memory pressure.
- Disk exhaustion.
- Network latency.
- Slow database queries.
- Application bottlenecks.
- Excessive retries.
- Resource limits.

Do not increase resource limits blindly without examining actual usage and capacity.

---

## 16. Safe Troubleshooting Commands

The following commands are generally useful for inspection.

| Command | Purpose |
|---|---|
| `pwd` | Show current directory |
| `git status` | Inspect repository state |
| `docker ps` | List running containers |
| `docker logs` | Read container logs |
| `docker inspect` | Inspect Docker resources |
| `kubectl get` | List Kubernetes resources |
| `kubectl describe` | Inspect resource details |
| `systemctl status` | Check service status |
| `journalctl` | Read system logs |
| `df -h` | Inspect disk capacity |
| `free -h` | Inspect memory |
| `ip addr` | Inspect network interfaces |
| `ss -tulpn` | Inspect listening sockets |

### Commands requiring special caution

Do not execute these automatically:

```bash
rm -rf
git reset --hard
git clean -fd
git push --force
systemctl restart
chmod -R
docker system prune
docker volume prune
docker volume rm
docker stop
docker compose down
kubectl apply
kubectl scale
kubectl rollout undo
kubectl delete
terraform apply
terraform destroy
```

These examples can alter systems, interrupt services, change permissions, or
cause data loss. Database migrations, firewall changes, and other state-changing
operations also require risk review and authorization.

Explain the impact and obtain explicit approval before executing them. Approval
is limited to the specified command, resource, and environment; a general
troubleshooting request does not authorize destructive changes. A direct,
task-specific user request authorizes only the clearly stated operation and
target. Do not infer permission for adjacent actions.

---

## 17. Troubleshooting Documentation Template

When recording a resolved issue, use this structure:

### Issue Title

Short description of the problem.

**Status:** Open / Investigating / Resolved / Unresolved

**Environment:**
- Operating system:
- Application:
- Version:
- Deployment environment:

**Problem description:**

Describe the observed behaviour.

**Expected behaviour:**

Describe what should happen.

**Error message:**

Include relevant sanitized logs.

**Root cause:**

Explain the confirmed underlying problem.

**Resolution:**

Describe the changes made.

**Commands executed:**

List relevant diagnostic and corrective commands.

**Verification:**

Explain how the fix was tested.

**Prevention:**

Describe how to avoid recurrence.

**Related files:**

List affected configuration or documentation files.

**Knowledge update:**

Record whether a durable resolution was added to its appropriate source of
truth and whether related indexes or instructions were updated.

**Last verified:** [YYYY-MM-DD or Unverified]

Never include passwords, access tokens, private keys or other secrets in troubleshooting records.

---

## 18. AI Agent Troubleshooting Responsibilities

AI agents must follow these requirements whenever they investigate technical problems.

### Before troubleshooting

- Read relevant project instructions.
- Identify the affected environment.
- Inspect existing configuration.
- Check Git status when applicable.
- Collect error evidence.
- Identify potential data-loss risks.

### During troubleshooting

- Explain the suspected cause.
- Separate confirmed facts from assumptions.
- Prefer read-only diagnostic commands first.
- Avoid unnecessary configuration changes.
- Request approval for destructive operations.
- Protect credentials and sensitive information.

### After troubleshooting

- Verify the original problem is resolved.
- Review all modified files.
- Run relevant tests.
- Document unresolved issues.
- Update the appropriate source of truth whenever new, verified, durable
  project knowledge is discovered or established, as part of the same
  authorized task.
- Update this guide for reusable troubleshooting procedures, the owning skill
  for domain-specific knowledge, and `MEMORY.md` for cross-cutting project
  knowledge; keep any existing index consistent.
- Do not record transient output, speculation, secrets, or sensitive personal,
  customer, or operational data.
- If an update is outside the authorized scope, report the finding and the
  specific file that needs updating.

### Important rule

An AI agent must never report a problem as resolved without sufficient verification.

---

## 19. Escalation Procedure

Escalate a problem when:

- The root cause cannot be established.
- Production systems are affected.
- Data integrity may be compromised.
- Security incidents are suspected.
- Infrastructure changes could cause significant downtime.
- Required permissions are unavailable.
- Recovery procedures are uncertain.

An escalation report should include:

1. Problem summary.
2. Affected systems.
3. Business or technical impact.
4. Evidence collected.
5. Actions already attempted.
6. Current system status.
7. Risks and recommended next steps.

Do not continue experimenting on critical systems when the impact is unknown.
For suspected security incidents, use the organization's private incident
reporting process, preserve relevant evidence, and avoid posting secrets or
exploit details publicly. Do not rotate credentials, disable services, or
isolate systems unless that action is authorized by the incident process.

---

## 20. Final Troubleshooting Checklist

Before closing a troubleshooting task:

- [ ] Problem clearly identified.
- [ ] Necessary evidence collected and sensitive output sanitized.
- [ ] Environment inspected.
- [ ] Root cause established or clearly marked unconfirmed.
- [ ] Risks assessed.
- [ ] Required approvals obtained.
- [ ] Minimal appropriate fix applied.
- [ ] Original operation retested.
- [ ] Results verified.
- [ ] Existing user work preserved.
- [ ] Sensitive information protected.
- [ ] Documentation updated where appropriate.
- [ ] New durable knowledge recorded in the appropriate source of truth.
- [ ] Related skills, instructions, or existing indexes updated when needed.

---

## 21. Authoritative References

Use official documentation as the primary technical reference.

### AI coding agents
- OpenAI Codex: https://developers.openai.com/codex/
- Claude Code: https://code.claude.com/docs/en/memory
- GitHub Copilot: https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions

### Operating systems
- Ubuntu: https://documentation.ubuntu.com/
- Red Hat: https://docs.redhat.com/
- Microsoft Learn: https://learn.microsoft.com/

### DevOps and infrastructure
- Docker: https://docs.docker.com/
- Kubernetes: https://kubernetes.io/docs/
- Git: https://git-scm.com/doc
- Terraform: https://developer.hashicorp.com/terraform/docs
- Jenkins: https://www.jenkins.io/doc/
- GitHub Actions: https://docs.github.com/en/actions
- GitLab CI/CD: https://docs.gitlab.com/ci/

### Networking and security
- Cisco: https://www.cisco.com/
- OWASP: https://owasp.org/
- NIST: https://www.nist.gov/cyberframework

---

## Final Engineering Standard

Troubleshooting is a structured engineering activity, not random command execution.

Every investigation must be evidence-based, every corrective action must be proportionate to the problem, and every resolution must be verified.

**The priority is to restore reliable operation while protecting data, security, infrastructure and existing user work.**