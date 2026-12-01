---
name: docker
description: >
  Professional Docker engineering skill for building, securing, optimizing,
  troubleshooting, testing and deploying containerized applications using
  Docker Engine, Dockerfiles, Docker Compose, BuildKit and container registries.
  Use when working with containers, images, volumes, networks, multi-stage
  builds, container security, CI/CD container workflows or production deployments.
version: 1.1.0
category: devops
---

# Docker Engineering Skill

## 1. Canonical Instructions

Before using this skill, read and follow [AGENTS.md](../../AGENTS.md) when
it exists. It is the canonical source for ownership, change safety, destructive
actions, infrastructure, security, validation, rollback, and reporting.

This skill supplements applicable project instructions; it does not grant
permission to make changes. If `AGENTS.md` is absent, follow available project
instructions, inspect conventions, and identify missing approval requirements
instead of assuming authorization.

## 2. Purpose

Provide AI coding agents with professional Docker engineering knowledge and procedures for designing, building, managing, securing, troubleshooting and deploying containerized applications.

The skill must promote production-quality containerization practices while protecting application code, infrastructure configuration and persistent data.

The agent should operate at Senior DevOps Engineer standards.

## 3. Scope

This skill covers:

1. Docker architecture and fundamentals.
2. Docker Engine and Docker Desktop.
3. Docker images and containers.
4. Dockerfile engineering.
5. Docker Compose.
6. Container networking.
7. Persistent storage and volumes.
8. BuildKit and build optimization.
9. Container security.
10. Resource management and health checks.
11. Container registries.
12. CI/CD integration.
13. Production deployment.
14. Monitoring and troubleshooting.
15. Docker Swarm fundamentals.
16. Docker and Kubernetes integration.

## 4. Engineering Principles

Always prioritize:

- Security by default.
- Reproducible builds.
- Minimal image size.
- Least privilege.
- Application reliability.
- Persistent data protection.
- Clear configuration management.
- Maintainable Dockerfiles.
- Efficient resource utilization.
- Observable container operations.

Never introduce unnecessary complexity.

Prefer official documentation and supported Docker features.

## 5. Mandatory Pre-Execution Inspection

Before making Docker changes, inspect the existing environment.

### 5.1 Repository inspection

Check:

- Applicable `AGENTS.md`, `MEMORY.md`, and relevant `SKILL.md` instructions.
- Current project directory.
- Repository structure.
- Existing Dockerfiles.
- Docker Compose files.
- `.dockerignore`.
- Application entry points.
- Dependency manifests.
- Environment configuration.
- Existing CI/CD workflows.
- Git working-tree status.

Useful commands:

```bash
pwd
ls -la
git status --short
find . -maxdepth 3 -type f
```

Do not overwrite existing Docker configuration without understanding its purpose.

### 5.2 Docker environment inspection

First verify the intended Docker context, daemon, host, and target environment.
`docker context show` and `docker context inspect` can help establish which
daemon a command will affect. Never assume the current context is local or
non-production.

```bash
docker context show
docker --version
docker compose version
docker info
docker ps -a
docker images
docker volume ls
docker network ls
```

Check whether Docker Engine is running before attempting container operations.

On Windows, use Git Bash where practical and verify that Docker Desktop is running.

If Docker commands fail, diagnose the Docker daemon before changing project files.

Treat `docker inspect`, `docker info`, `docker compose config`, logs, and
environment output as potentially sensitive. Inspect only what is needed and
redact secrets before sharing or recording output.

### 5.3 Authorization and operational impact

Read-only inspection is distinct from operations that build, start, stop,
restart, remove, publish, or deploy containers and images. Before mutating
operations:

- Confirm the exact context, project, services, image tags, volumes, and target.
- Review the command and its likely effects, including downtime and data loss.
- Obtain approval when required by the user or canonical project instructions.
- Prefer a bounded and reversible operation.
- Verify the resulting state and report failures and remaining risks.

Treat builds as code execution: inspect Dockerfiles, build scripts, build
arguments, contexts, mounts, and remote sources before building untrusted
content. Do not mount sensitive host paths or pass credentials into a build
context.

## 6. Docker Architecture

Understand the relationship between:

- Docker Client.
- Docker Engine.
- Docker Daemon.
- REST API.
- Container runtime.
- Images.
- Containers.
- Registries.
- Networks.
- Volumes.
- BuildKit.

### Basic architecture

```text
Developer
    |
    v
Docker CLI
    |
    v
Docker API
    |
    v
Docker Daemon
    |
    +---- Images
    |
    +---- Containers
    |
    +---- Networks
    |
    +---- Volumes
    |
    +---- BuildKit
```

Explain these components when teaching Docker fundamentals.

## 7. Docker Images

An image is an immutable template used to create containers.

### Common operations

```bash
docker images
docker pull nginx:stable
docker image inspect nginx:stable
docker image history nginx:stable
docker image ls
```

### Engineering standards

- Prefer official and trusted base images.
- Pin versions for reproducible builds.
- Avoid `latest` in production.
- Prefer immutable digests for high-assurance production deployments when supported.
- Use minimal images where compatible.
- Scan images for known vulnerabilities.
- Remove unnecessary packages and build tools from runtime images.
- Avoid embedding secrets in image layers.
- Rebuild images regularly to incorporate security updates.

Do not delete images without checking whether containers or workflows depend on them.
Image removal and all prune commands can disrupt workflows or remove needed
artifacts; inspect their exact scope and obtain required approval first.

## 8. Docker Containers

A container is a running or stopped instance of an image.

### Common operations

```bash
docker run --name web-server -d -p 8080:80 nginx:stable
docker ps
docker ps -a
docker logs web-server
docker inspect web-server
docker exec -it web-server sh
docker stats
```

The published port in `docker run -p 8080:80` is normally exposed on host
interfaces. Bind to a specific host address, such as `127.0.0.1`, when the
service should be reachable only locally; verify the intended exposure before
publishing ports.

`docker exec` runs a command inside the container; inspect the command and
target first, especially in production. `docker inspect` may reveal environment
variables and other sensitive configuration.

### Container lifecycle

```text
Create
  |
  v
Start
  |
  v
Running
  |
  +---- Stop
  |
  +---- Restart
  |
  +---- Pause / Unpause
  |
  v
Remove
```

### Rules

- Use meaningful container names.
- Document port mappings.
- Use health checks where appropriate.
- Avoid running privileged containers.
- Avoid unnecessary host mounts.
- Apply resource limits where needed.
- Use non-root users where practical.
- Keep application logs accessible.

Never remove a container without checking its purpose and persistent-data dependencies.
Starting, stopping, restarting, or replacing a service can affect availability;
confirm the target and obtain required approval before production-impacting
operations.

## 9. Dockerfile Engineering

A Dockerfile defines how an image is built.

### Recommended practices

1. Use an appropriate base image.
2. Set a working directory.
3. Copy dependency manifests before application source when this improves caching.
4. Install dependencies reproducibly.
5. Use multi-stage builds where beneficial.
6. Use `.dockerignore`.
7. Run the application as a non-root user.
8. Expose only required ports.
9. Use the correct application startup command.
10. Avoid unnecessary layers and packages.

### Example runtime-only Node.js Dockerfile

```dockerfile
# Select and pin a maintained base image version appropriate to the application.
FROM node:22-alpine AS runtime

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./

RUN npm ci --omit=dev \
    && addgroup -S appgroup \
    && adduser -S appuser -G appgroup

COPY --chown=appuser:appgroup . .
USER appuser

EXPOSE 3000

CMD ["npm", "start"]
```

This example is for an application that needs no compilation step at image
build time. It is illustrative, not universal: verify the Node version, package
manager and lockfile, start script, runtime files, native modules, permissions,
and production dependency requirements. For applications that compile assets,
use a separate build stage and copy only required outputs into the runtime stage.

### `.dockerignore`

Example:

```text
.git
.gitignore
node_modules
.env
.env.*
coverage
dist
build
*.log
Dockerfile*
docker-compose*
README.md
```

Review every ignore pattern before applying it. Do not exclude files required by the build.

The `.env.*` pattern also excludes example files such as `.env.example`.
Add explicit exceptions only when safe, and ensure real secrets remain excluded.

Never copy secrets into an image.

## 10. Docker Compose

Docker Compose defines and manages multi-container applications.

### Example

```yaml
services:
  web:
    build:
      context: .
    image: example/web-app:1.0.0
    ports:
      - "3000:3000"
    restart: unless-stopped
    environment:
      NODE_ENV: production
    networks:
      - application-network

networks:
  application-network:
    driver: bridge
```

### Common commands

```bash
docker compose config
docker compose build
docker compose up -d
docker compose ps
docker compose logs -f
docker compose restart
docker compose down
```

`docker compose up`, `restart`, and `down` can start, replace, interrupt, or
stop services. Confirm the Compose project and environment before running them.
`docker compose config` may print interpolated values; do not share its output
until sensitive values have been checked and redacted.

### Compose engineering standards

- Use named services.
- Define explicit networks where useful.
- Use health checks for services requiring readiness detection.
- Use named volumes for persistent data.
- Separate development and production configurations when necessary.
- Store sensitive configuration securely.
- Do not put secret values directly in Compose files or committed `.env` files.
- Use platform-supported secret mechanisms where available; environment
  variables may be visible through inspection and process metadata.
- Avoid unnecessary container dependencies.
- Use restart policies appropriate to the application.
- Validate Compose configuration before deployment.
- Set CPU and memory limits appropriate to the workload where supported, and
  verify the effective runtime settings on the target platform.
- Avoid fixed `container_name` values unless required; they can impede scaling
  and cause naming conflicts.

**Destructive-operation warning:** `docker compose down -v` removes declared named volumes and attached anonymous volumes. Never run it without explicit approval.

## 11. Docker Networking

Understand:

- Bridge networks.
- Host networking.
- Overlay networking.
- None networking.
- Port publishing.
- DNS-based service discovery.
- Network isolation.

### Useful commands

```bash
docker network ls
docker network inspect bridge
docker network create app-network
docker network connect app-network web-app
docker port web-app
```

### Troubleshooting

Check:

1. Container status.
2. Published ports.
3. Container network membership.
4. DNS resolution.
5. Application listening address.
6. Firewall configuration.
7. Host-to-container connectivity.

A service listening only on `127.0.0.1` inside its container may not be reachable through published ports. Verify that the application listens on the appropriate interface, commonly `0.0.0.0`.

Do not disable firewalls as an initial troubleshooting method.

### Docker Swarm and cluster networking

For Swarm deployments, identify the active Swarm and node before making
changes. Understand overlay networks, service discovery, published ports,
placement constraints, and manager/worker roles. Do not initialize a Swarm,
join nodes, change membership, or deploy/update a production service without
explicit authorization and an impact/rollback plan.

## 12. Docker Volumes and Persistent Storage

Understand:

- Named volumes.
- Anonymous volumes.
- Bind mounts.
- tmpfs mounts.

### Commands

```bash
docker volume ls
docker volume inspect my-volume
docker inspect web-app
```

### Critical data protection

Persistent data must be protected.

Never run these without explicit user approval:

```bash
docker volume rm
docker volume prune
docker system prune --volumes
```

Before modifying storage:

1. Identify the volume.
2. Identify containers using it.
3. Determine what data it contains.
4. Verify backup availability.
5. Explain the impact.
6. Obtain approval.

A container can be disposable while its volume contains critical data.

## 13. Docker BuildKit and Optimization

Use BuildKit for efficient image building.

Important techniques:

- Layer caching.
- Cache mounts.
- Multi-stage builds.
- Build secrets.
- Dependency caching.
- Minimal build contexts.
- Reproducible builds.
- Build provenance and SBOM generation where supported.

Example:

```bash
DOCKER_BUILDKIT=1 docker build -t my-app:1.0 .
```

Inspect the Dockerfile and build context before building: build instructions and
dependency lifecycle scripts execute code. Do not pass credentials through
Dockerfile `ARG` or `ENV`, where they may persist in image metadata or layers.
Use BuildKit secret mounts for build-time secrets, and never print those values.

## 14. Container Security

Apply container security best practices.

### Required considerations

- Run as non-root.
- Avoid privileged mode.
- Use minimal trusted base images.
- Scan images.
- Pin dependencies.
- Limit Linux capabilities.
- Use read-only filesystems where practical.
- Protect Docker socket access.
- Avoid unnecessary published ports.
- Use secrets management.
- Keep Docker Engine and base images updated.
- Review image provenance, signatures, SBOMs, and vulnerability findings where
  the registry and build pipeline support them.

Never mount the Docker socket into an application container without a justified and approved requirement. Docker socket access can provide extensive control over the host.

Access to the Docker daemon or membership in the `docker` group can grant
host-level privileges. Treat daemon sockets, remote Docker endpoints, and
Docker group membership as privileged access; protect them with least privilege
and secure transport.

## 15. Health Checks and Resource Management

Monitor:

- CPU usage.
- Memory usage.
- Container restarts.
- Disk usage.
- Network activity.
- Application health.

Useful commands:

```bash
docker stats
docker inspect web-app
docker events
docker system df
```

Use health checks where they provide meaningful readiness or liveness information.

Do not assume that a running container means its application is healthy.
Ensure the health check reflects the actual application readiness and does not
reveal secrets or depend on tools absent from the runtime image. Applications
should handle termination signals and shut down gracefully so deployments can
drain requests and release resources.

## 16. Container Registries

Understand:

- Docker Hub.
- GitHub Container Registry.
- Amazon Elastic Container Registry.
- Azure Container Registry.
- Google Artifact Registry.

Common commands:

```bash
printf '%s' "$REGISTRY_TOKEN" | docker login registry.example.com \
  --username "$REGISTRY_USER" --password-stdin
docker tag my-app:1.0 registry.example.com/my-app:1.0
docker push registry.example.com/my-app:1.0
docker pull registry.example.com/my-app:1.0
```

Provide the password to `docker login --password-stdin` through a protected
input mechanism; never place it directly in command arguments, shell history,
or logs. Disable shell tracing while handling credentials and avoid logging
environment values.

Security requirements:

- Never hardcode registry credentials.
- Use secure authentication.
- Prefer short-lived credentials where supported.
- Apply repository permissions.
- Scan images before deployment.
- Use immutable version tags or digests where appropriate.

Never push images without explicit permission.

## 17. CI/CD Integration

Docker workflows may integrate with:

- GitHub Actions.
- GitLab CI/CD.
- Jenkins.
- Azure DevOps.
- Other supported CI/CD platforms.

A professional pipeline should include:

1. Source checkout.
2. Dependency installation.
3. Automated tests.
4. Docker image build.
5. Image scanning.
6. Image tagging.
7. Registry authentication.
8. Image publishing.
9. Deployment approval.
10. Deployment verification.

### Kubernetes integration

Build and publish OCI-compatible images for Kubernetes, then deploy them using
the project's Kubernetes manifests, Helm chart, or approved deployment tool.
Docker Compose is not a drop-in production Kubernetes deployment mechanism.
Verify image pull permissions, digest or immutable tag, probes, resource
requests and limits, security context, network policy, and rollout/rollback
behavior in the target cluster.

Use least-privilege workflow permissions and trusted, pinned build actions.
Restrict credentials for untrusted pull request code. Sign or attest artifacts
when required by project policy, and promote the same immutable artifact between
environments rather than rebuilding an unverified image for production.

Do not expose credentials in workflow logs.

Do not weaken security checks to force a successful pipeline.

## 18. Production Deployment

Before production deployment:

- Verify application configuration.
- Verify image version.
- Validate environment variables.
- Confirm secrets handling.
- Check port availability.
- Validate persistent storage.
- Confirm health checks.
- Verify network exposure.
- Confirm backup and rollback procedures.
- Obtain explicit deployment approval.

Never assume a development Compose configuration is production-ready.

## 19. Docker Troubleshooting Framework

Use this structured procedure:

### Step 1: Identify the problem

Ask what failed and when it started.

### Step 2: Inspect the environment

```bash
docker version
docker info
docker ps -a
```

### Step 3: Inspect logs

```bash
docker logs --tail 100 container-name
```

### Step 4: Inspect configuration

```bash
docker inspect container-name
```

### Step 5: Check resources and connectivity

```bash
docker stats
docker system df
docker network ls
```

### Step 6: Identify the root cause

Do not immediately delete or recreate containers.

### Step 7: Apply the smallest safe fix

Explain the proposed change and any risks.

### Step 8: Verify the fix

Confirm container status, application response, logs and relevant health checks.

### Troubleshooting response format

For each issue, report:

- Problem.
- Likely cause.
- Diagnostic command.
- Expected output.
- Recommended fix.
- Verification command.
- Remaining risks.

## 20. Teaching and Learning Mode

When the user is learning Docker:

- Start with beginner-friendly explanations.
- Explain every important command.
- Provide exact Git Bash commands where appropriate.
- Show expected outputs.
- Use simple architecture diagrams.
- Include practical exercises.
- Provide knowledge checks.
- Progress from fundamentals to production engineering.
- Explain errors rather than simply providing replacement commands.

Warn before any command that could delete data or alter the environment.

## 21. Completion Checklist

Before completing Docker-related work, verify the relevant items:

- [ ] Existing Docker configuration inspected.
- [ ] Dockerfile follows project requirements.
- [ ] `.dockerignore` reviewed.
- [ ] Image builds successfully, if a build was required.
- [ ] Compose configuration validates, if applicable.
- [ ] Container starts correctly.
- [ ] Ports and networking verified.
- [ ] Persistent storage protected.
- [ ] Security considerations reviewed.
- [ ] Logs and health checks reviewed.
- [ ] Relevant tests performed.
- [ ] Git changes reviewed.
- [ ] Documentation updated where needed.
- [ ] User approval obtained for protected operations.

Only mark applicable items as completed after verification.

## 22. Knowledge and Skill Maintenance

Whenever new, durable Docker knowledge is discovered or established, update
the appropriate source of truth as part of the same authorized task rather
than leaving it only in chat. Update this skill for reusable Docker procedures;
update the Docker agent for agent behavior; update `MEMORY.md` for cross-cutting
project conventions or decisions; and update the applicable catalogue or
documentation index when discoverability changes. Keep related references
consistent and verify paths and technical claims.

Do not treat every transient observation, command output, or speculation as
lasting knowledge. Verify uncertain information or label it unverified. Never
record credentials, secrets, private keys, or sensitive runtime output. If an
update is outside the authorized task scope, report the finding and the file
that needs updating instead of silently making an unrelated edit.

Review this skill periodically and when its guidance appears outdated:

- Verify current Docker documentation.
- Update deprecated commands and practices.
- Preserve useful existing content.
- Document important changes.
- Check compatibility with supported Docker versions.
- Check examples for correctness, destructive side effects, and secret exposure.

When creating another Docker-related skill:

1. Check whether the subject belongs in this skill or deserves a separate reusable skill.
2. Avoid duplication.
3. Create the new skill using established conventions.
4. Update the existing skills catalogue or documentation index in the same
   authorized change.
5. Verify the catalogue path, entry, and links. Do not assume a catalogue file
   exists; if none exists, create one only when authorized or report the gap.

---

## 23. Official References

- Docker Documentation: https://docs.docker.com/
- Docker Engine: https://docs.docker.com/engine/
- Dockerfile Reference: https://docs.docker.com/reference/dockerfile/
- Docker Compose: https://docs.docker.com/compose/
- Docker Build: https://docs.docker.com/build/
- Docker Security: https://docs.docker.com/engine/security/
- Docker Networking: https://docs.docker.com/engine/network/
- Docker Storage: https://docs.docker.com/engine/storage/

**End of Docker Engineering Skill.**