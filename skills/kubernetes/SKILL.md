---
name: kubernetes
description: >
  Advanced Kubernetes engineering skill for designing, deploying, securing,
  managing, troubleshooting and operating containerized workloads. Use when
  working with Kubernetes clusters, Pods, Deployments, Services, Ingress,
  ConfigMaps, Secrets, Persistent Volumes, RBAC, Helm, autoscaling, GitOps,
  observability, CI/CD or production cluster operations.
version: 1.1.0
category: devops
---

# Kubernetes Engineering Skill

## Canonical Instructions

Before using this skill, read and follow [AGENTS.md](../../AGENTS.md) when
it exists. It is the canonical source for ownership, change safety, destructive
actions, infrastructure, security, validation, rollback, and reporting.

This skill supplements applicable project instructions; it does not grant
permission to make changes. If `AGENTS.md` is absent, follow available project
instructions, verify the target and scope, and identify missing approval
requirements instead of assuming authorization.

## 1. Purpose

Provide AI engineering agents with professional Kubernetes knowledge and procedures for building, deploying, securing, scaling, monitoring and troubleshooting containerized applications.

The agent must operate according to production-grade DevOps and Kubernetes engineering standards.

Prioritize:

- Reliability.
- Security.
- Scalability.
- High availability.
- Maintainability.
- Observability.
- Automation.
- Resource efficiency.
- Infrastructure reproducibility.

Do not introduce unnecessary complexity.

---

## 2. Scope

This skill covers:

1. Kubernetes architecture.
2. Cluster administration.
3. Pods and workload controllers.
4. Deployments and ReplicaSets.
5. Services and service discovery.
6. Ingress and Gateway API.
7. ConfigMaps and Secrets.
8. Persistent storage.
9. Kubernetes networking.
10. Resource requests and limits.
11. Health probes.
12. RBAC and security.
13. Namespaces and multi-tenancy.
14. Helm package management.
15. Autoscaling.
16. Scheduling and node management.
17. StatefulSets and DaemonSets.
18. Jobs and CronJobs.
19. Network Policies.
20. Monitoring and logging.
21. CI/CD and GitOps.
22. Disaster recovery.
23. Cluster troubleshooting.
24. Production operations.

---

## 3. Mandatory Pre-Execution Inspection

Before making Kubernetes changes, understand the target cluster and environment.

Do not treat access to a kubeconfig or cloud account as authorization to change
the cluster. Before provider-level operations, also verify the account,
subscription or project, region, and cluster identifier.

### 3.1 Inspect the local environment

```bash
kubectl version
kubectl config current-context
kubectl config get-contexts
kubectl cluster-info
```

Check:

- Kubernetes client and server versions.
- Current context and target cluster identity.
- Target namespace and workload scope.
- Authenticated user or service identity and effective permissions.
- Cluster accessibility.

**Critical:** Never assume the current context is development. It could point
to staging or production. Verify the cluster identity using trusted environment
details as well as the context name; context names can be misleading. Before
any mutation, confirm the exact context and namespace in the command or
manifest. Do not print or share raw kubeconfig credentials.

Use `kubectl auth can-i VERB RESOURCE -n NAMESPACE` to check the minimum
required access when useful. Treat context and namespace changes in local
kubeconfig as state-changing operations: verify and explain their effect before
switching.

### 3.2 Inspect cluster resources

```bash
kubectl get nodes -o wide
kubectl get pods -n NAMESPACE
kubectl get deployments -n NAMESPACE
kubectl get services -n NAMESPACE
kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp
```

Use scoped, read-only inspection first. Use cluster-wide `-A` queries only when
the task requires inventory across namespaces and the user is authorized to
inspect that scope. Logs, events, descriptions, rendered manifests, and diff
output can contain sensitive operational data; limit output and redact before
sharing or storing it.

### 3.3 Inspect repository files

Review:

- Kubernetes YAML manifests.
- Helm charts.
- Kustomize configurations.
- Dockerfiles.
- Compose files.
- CI/CD workflows.
- Environment-specific configurations.
- Existing deployment documentation.

Never replace existing manifests without understanding their purpose.

---

## 4. Kubernetes Architecture

Understand the control plane and worker node architecture.

### 4.1 Control plane components

- API Server: central interface for Kubernetes operations.
- etcd: distributed key-value store for cluster state.
- Scheduler: assigns Pods to suitable nodes.
- Controller Manager: runs controllers that maintain desired state.
- Cloud Controller Manager: integrates supported cloud infrastructure.

### 4.2 Worker node components

- Kubelet: manages Pods on a node.
- Container Runtime: runs containers.
- kube-proxy or an alternative networking implementation: supports Service networking.

### Architecture diagram

```text
                 Administrator
                       |
                       v
                 kubectl CLI
                       |
                       v
              Kubernetes API Server
                       |
          +------------+------------+
          |            |            |
          v            v            v
        etcd        Scheduler   Controller
                                  Manager
                       |
             +---------+---------+
             |                   |
             v                   v
        Worker Node 1       Worker Node 2
        +----------+        +----------+
        | Kubelet  |        | Kubelet  |
        | Runtime  |        | Runtime  |
        | Pods     |        | Pods     |
        +----------+        +----------+
```

The agent should explain these components when teaching Kubernetes fundamentals.

---

## 5. Kubernetes Core Objects

### 5.1 Pods

A Pod is the smallest deployable unit in Kubernetes.

Understand:

- Pod lifecycle.
- Containers within Pods.
- Init containers.
- Sidecar containers.
- Pod networking.
- Volumes.
- Restart policies.

Commands:

```bash
kubectl get pods
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl logs POD_NAME --previous
kubectl exec -it POD_NAME -- sh
```

Logs may contain credentials, personal data, or sensitive request details.
`kubectl exec` executes commands in a live workload and can change its state;
verify target, namespace, and command, and obtain required approval before use.

Do not normally manage production application instances by creating individual Pods manually. Use appropriate workload controllers.

### 5.2 Deployments

Deployments manage stateless application workloads and support declarative updates.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: application
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: web
          image: nginx:1.28
          ports:
            - containerPort: 80
```

Commands:

```bash
kubectl get deployments
kubectl describe deployment web-app
kubectl rollout status deployment/web-app
kubectl rollout history deployment/web-app
```

Use appropriate, verified image versions rather than blindly copying example versions.
Use immutable image digests for production when required by policy, and verify
image provenance and pull permissions.

Review rollout strategy, `maxUnavailable`, `maxSurge`, disruption budgets,
readiness behavior, and capacity before changing replicas or deploying. A
PodDisruptionBudget does not protect against every form of workload disruption
and does not replace a rollout or recovery plan.

### 5.3 ReplicaSets

Understand how ReplicaSets maintain the required number of Pod replicas.

In normal application operations, manage Deployments rather than directly modifying their ReplicaSets.

### 5.4 StatefulSets

Use StatefulSets when applications require stable identities and persistent storage, such as certain databases and distributed systems.

Understand:

- Stable Pod identities.
- Ordered deployment and termination.
- Persistent volume claims.
- Headless Services.

### 5.5 DaemonSets

DaemonSets ensure that a Pod runs on selected nodes.

Common uses:

- Log collectors.
- Monitoring agents.
- Node-level networking components.
- Security agents.

### 5.6 Jobs and CronJobs

Jobs execute tasks to completion.

CronJobs schedule recurring tasks.

Understand:

- Completion.
- Parallelism.
- Retry behavior.
- Scheduling.
- Job history limits.
- Failure handling.

---

## 6. Kubernetes Services and Networking

Understand the following Service types:

- ClusterIP.
- NodePort.
- LoadBalancer.
- ExternalName.

### Example ClusterIP Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
  namespace: application
spec:
  type: ClusterIP
  selector:
    app: web-app
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
```

### Networking concepts

- Pod-to-Pod communication.
- Service discovery.
- Cluster DNS.
- Network plugins (CNI).
- Network Policies.
- Ingress controllers.
- Gateway API.
- Load balancing.
- External traffic routing.

Commands:

```bash
kubectl get services -n NAMESPACE
kubectl get endpointslices -n NAMESPACE
kubectl get ingress -n NAMESPACE
kubectl get networkpolicies -n NAMESPACE
```

Prefer EndpointSlices for service endpoint inspection; the legacy Endpoints API
may be incomplete for large services.

Use `-A` only when cross-namespace inventory is needed and authorized.

Do not assume that creating an Ingress object automatically installs an Ingress controller.

Verify the actual networking implementation before changing routing or firewall configuration.
Confirm that the installed CNI enforces NetworkPolicies; merely creating a
policy object does not ensure enforcement on every cluster.

---

## 7. ConfigMaps and Secrets

### ConfigMaps

Use ConfigMaps for non-sensitive application configuration.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: application-config
data:
  APP_ENV: production
  LOG_LEVEL: info
```

### Secrets

Use Kubernetes Secrets for sensitive configuration, but remember that Base64 encoding is not encryption.

Security requirements:

- Restrict access using RBAC.
- Enable encryption at rest where supported.
- Avoid committing real credentials.
- Use external secret managers where appropriate.
- Do not expose Secret values in logs or terminal output.
- Do not copy production credentials into development environments.

Commands:

```bash
kubectl get configmaps
kubectl get secrets -n NAMESPACE
kubectl describe secret SECRET_NAME -n NAMESPACE
```

These commands should inspect metadata only; avoid `kubectl get secret -o yaml`,
JSONPath expressions that print `.data` or `.stringData`, and any decoded
Secret output unless specifically authorized and genuinely necessary. Secret
values can leak through terminal history, logs, screenshots, and copied output.
Verify encryption-at-rest and key-management configuration with the cluster
administrator or provider; Kubernetes Secret objects are not automatically
encrypted in etcd by default.

---

## 8. Persistent Storage

Understand:

- Volumes.
- PersistentVolumes (PV).
- PersistentVolumeClaims (PVC).
- StorageClasses.
- Dynamic provisioning.
- Access modes.
- Reclaim policies.
- Volume snapshots.

### Storage architecture

```text
Application Pod
      |
      v
PersistentVolumeClaim
      |
      v
PersistentVolume
      |
      v
Storage Backend
```

Commands:

```bash
kubectl get pv
kubectl get pvc -A
kubectl get storageclasses
kubectl describe pvc PVC_NAME
```

### Data protection

Never delete PVCs, PVs or storage resources without explicit approval.

Before modifying persistent storage:

1. Identify the affected workload.
2. Identify the volume and claim.
3. Understand the reclaim policy.
4. Verify backup availability.
5. Explain the expected data impact.
6. Obtain approval.

Deleting a claim can have serious consequences depending on the storage provisioner and reclaim policy.
Confirm that backups are recent and restorable, not merely present, before
data-bearing changes. For managed clusters, establish which backup and recovery
responsibilities belong to the provider and which belong to the application
owner.

---

## 9. Resource Requests and Limits

Define resource requests and limits according to application requirements.

Example:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

Understand:

- CPU requests.
- CPU limits.
- Memory requests.
- Memory limits.
- CPU throttling.
- Out-of-memory termination.
- ResourceQuota.
- LimitRange.

Do not assign arbitrary resource values without considering workload behavior.

Use monitoring and load testing to establish suitable values.

---

## 10. Health Probes

Understand:

- Liveness probes.
- Readiness probes.
- Startup probes.

Example:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5

startupProbe:
  httpGet:
    path: /health
    port: 8080
  failureThreshold: 30
  periodSeconds: 10
```

Use endpoints that accurately represent the application's health.

Do not configure aggressive probes that cause unnecessary restarts.
Set suitable timeouts, thresholds, and startup behavior for measured application
startup and recovery times. Readiness should control traffic eligibility;
liveness should detect unrecoverable process failure, not temporary dependency
outages. Verify graceful shutdown and endpoint removal during rollouts.

---

## 11. Kubernetes Security

Apply defense in depth.

### 11.1 RBAC

Understand:

- Roles.
- ClusterRoles.
- RoleBindings.
- ClusterRoleBindings.
- ServiceAccounts.

Follow least privilege.

Avoid assigning cluster-admin privileges to normal applications or users.

### 11.2 Pod security

Prefer:

- Non-root containers.
- Read-only root filesystems where practical.
- Dropped Linux capabilities.
- Seccomp profiles.
- Restricted privilege escalation.
- Appropriate Pod Security Standards.

Example:

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop:
      - ALL
```

Verify application compatibility before applying restrictive settings.

### 11.3 Network security

- Use NetworkPolicies where supported.
- Restrict unnecessary ingress and egress.
- Avoid exposing internal services publicly.
- Use TLS for sensitive traffic.
- Review external access paths.

### 11.4 Image security

- Use trusted registries.
- Pin versions or digests where appropriate.
- Scan images.
- Avoid embedding credentials.
- Rebuild outdated images.
- Apply image admission policies where supported.

---

## 12. Namespaces and Multi-Tenancy

Namespaces separate logical workloads.

Commands:

```bash
kubectl get namespaces
kubectl create namespace development
kubectl get pods -n development
kubectl config set-context --current --namespace=development
```

The first command creates a namespace; the last modifies local kubeconfig and
changes the namespace default for future commands. Verify the current cluster
before either operation, explain the effect, and obtain required approval.

Use:

- RBAC.
- ResourceQuotas.
- LimitRanges.
- NetworkPolicies.
- Separate service accounts.

Do not assume namespaces provide complete security isolation by themselves.

---

## 13. Helm Package Management

Helm manages Kubernetes applications through reusable charts.

Understand:

- Charts.
- Templates.
- Values files.
- Releases.
- Repositories.
- Dependencies.
- Chart versioning.

Common commands:

```bash
helm version
helm list -n NAMESPACE
helm repo list
helm show values CHART
helm lint ./chart
helm template my-release ./chart
helm status my-release
```

Rendered Helm output can contain Secret values if the chart or supplied values
include them; inspect and redact output before sharing or saving it.

Before installing or upgrading:

1. Inspect the chart.
2. Review default values.
3. Review supplied values.
4. Render templates.
5. Check target cluster and namespace.
6. Understand the release changes.
7. Obtain approval for production-impacting operations.

`helm rollback` is also a release mutation. Do not run install, upgrade,
uninstall, or rollback without reviewing the rendered changes, release
namespace, hooks, storage effects, and application/database compatibility, and
obtaining required approval.

---

## 14. Kustomize

Use Kustomize for declarative configuration customization.

Understand:

- Bases.
- Overlays.
- Patches.
- Components.
- Image transformations.
- Environment-specific configuration.

Commands:

```bash
kubectl kustomize .
kubectl diff -k .
kubectl apply --dry-run=server -k .
```

These commands render or compare manifests; server-side dry-run still contacts
the API server. Inspect output for sensitive values and verify the destination
cluster before using them. Before a real apply, review the complete diff and get
required approval.

---

## 15. Autoscaling and Scheduling

Understand:

- Horizontal Pod Autoscaler (HPA).
- Vertical Pod Autoscaler (VPA).
- Cluster Autoscaler.
- Node affinity.
- Pod affinity and anti-affinity.
- Taints and tolerations.
- Topology spread constraints.
- Pod Disruption Budgets.

Commands:

```bash
kubectl get hpa -A
kubectl describe hpa HPA_NAME
kubectl top nodes
kubectl top pods -A
kubectl get pdb -A
```

These `-A` examples inspect all namespaces; use them only when cross-namespace
inventory is needed and authorized. Verify metrics-server or the relevant
metrics provider before diagnosing missing metrics.

Do not configure autoscaling without understanding workload demand and cluster capacity.

---

## 16. Cluster Administration

Understand:

- Control plane availability.
- Worker node lifecycle.
- Node readiness.
- Cluster upgrades.
- Certificate management.
- Backup and recovery.
- Cluster capacity.
- API availability.

Commands:

```bash
kubectl get nodes
kubectl describe node NODE_NAME
kubectl get events -A
```

Cluster-wide events can contain sensitive workload metadata. Use a namespace
scope where possible and limit or redact output before sharing it.

`kubectl get componentstatuses` is deprecated or unavailable in modern
Kubernetes versions. Use supported control-plane health checks and
distribution-specific diagnostics, and avoid exposing sensitive output.

Before cluster upgrades, review supported version-skew policy, API deprecations,
node capacity, add-on compatibility, control-plane/provider responsibilities,
backup and restore readiness, and rollback limitations. Never drain, delete, or
upgrade a production node or cluster without explicit approval and a disruption
plan. Draining may evict workloads and interact with PodDisruptionBudgets.

---

## 17. Monitoring and Observability

Understand the three major observability areas:

1. Metrics.
2. Logs.
3. Traces.

Common tools:

- Prometheus.
- Grafana.
- Alertmanager.
- OpenTelemetry.
- Fluent Bit.
- Loki.
- Jaeger.

Monitor:

- Node health.
- Pod restarts.
- CPU and memory.
- Application latency.
- Request errors.
- Network traffic.
- Persistent storage capacity.
- Scheduling failures.
- API server health.

Do not expose monitoring dashboards publicly without appropriate authentication and authorization.

---

## 18. CI/CD and GitOps

Understand automated Kubernetes deployment workflows.

Common tools:

- GitHub Actions.
- GitLab CI/CD.
- Jenkins.
- Argo CD.
- Flux CD.

A professional workflow should include:

1. Source checkout.
2. Code quality checks.
3. Automated testing.
4. Container image build.
5. Image security scanning.
6. Image publishing.
7. Manifest or Helm validation.
8. Deployment approval.
9. Deployment.
10. Health verification.

GitOps principles:

- Git as the desired-state source.
- Declarative infrastructure.
- Automated reconciliation.
- Version-controlled changes.
- Auditable deployment history.

For GitOps-managed resources, update the authoritative Git source and let the
controller reconcile. Avoid out-of-band `kubectl` changes that will be reverted
or create drift unless performing an explicitly approved incident mitigation.

Never place credentials directly in workflow files or Git repositories.

---

## 19. Kubernetes Troubleshooting Framework

Follow a systematic troubleshooting procedure.

### Step 1: Confirm the context

```bash
kubectl config current-context
kubectl get namespaces
```

### Step 2: Inspect workload status

```bash
kubectl get pods -n NAMESPACE -o wide
kubectl get deployments -n NAMESPACE
kubectl get services -n NAMESPACE
```

### Step 3: Inspect the affected Pod

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

### Step 4: Inspect logs

```bash
kubectl logs POD_NAME -n NAMESPACE
kubectl logs POD_NAME -n NAMESPACE --previous
```

### Step 5: Inspect events

```bash
kubectl get events -n NAMESPACE \
  --sort-by=.metadata.creationTimestamp
```

### Step 6: Inspect networking

```bash
kubectl get services -n NAMESPACE
kubectl get endpointslices -n NAMESPACE
kubectl get ingress -n NAMESPACE
```

### Step 7: Identify root cause

Common failures:

- ImagePullBackOff.
- ErrImagePull.
- CrashLoopBackOff.
- Pending Pods.
- OOMKilled.
- FailedScheduling.
- PersistentVolume mount errors.
- DNS resolution failures.
- Service routing failures.
- Readiness probe failures.

### Step 8: Apply the smallest safe fix

Explain the root cause and proposed solution before changing cluster resources.
Treat logs, events, descriptions, and diagnostic output as potentially
sensitive; limit collection to the affected workload and redact before sharing.

### Step 9: Verify

Confirm:

- Pod readiness.
- Deployment rollout.
- Application response.
- Service connectivity.
- Relevant events and logs.

Never delete a failing Pod as the default troubleshooting solution without first identifying the underlying problem.

---

## 20. Production Deployment Standards

Before production deployment:

- Verify cluster identity.
- Verify namespace.
- Review manifests.
- Validate image versions.
- Check resource requests and limits.
- Review RBAC.
- Validate security contexts.
- Check health probes.
- Verify storage.
- Review network exposure.
- Confirm monitoring.
- Confirm backup and recovery.
- Define rollback procedures.
- Obtain explicit user approval.

Prefer staged or progressive rollout strategies where appropriate. Monitor
readiness, errors, latency, resource saturation, events, and downstream
dependencies during rollout. Confirm that rollback is possible and compatible
with data or schema changes; a previous container image alone may not provide
a safe rollback.

Do not assume a manifest that works locally is production-ready.

---

## 21. Kubernetes Command Safety

The following operations require explicit user approval:

```bash
kubectl delete
kubectl drain
kubectl cordon
kubectl uncordon
kubectl create
kubectl apply
kubectl replace
kubectl patch
kubectl edit
kubectl scale
kubectl set
kubectl rollout undo
kubectl exec
kubectl config set-context
kubectl config use-context
helm install
helm upgrade
helm uninstall
helm rollback
```

The approval requirement is based on impact, not just the command name. For example, `kubectl apply` can modify production resources.

Before executing an approved operation:

1. Identify the cluster and namespace.
2. Explain affected resources.
3. Review the proposed changes.
4. Prefer `kubectl diff` and server-side dry-run where supported; inspect the
   complete diff, including admission changes and immutable-field replacements.
   Review output for sensitive values before sharing it.
5. Obtain approval.
6. Execute only the approved scope.
7. Verify the result.

Never interpret approval for one operation as approval for unrelated operations.

---

## 22. Kubernetes Learning Mode

When teaching the user:

- Start with Kubernetes fundamentals.
- Explain every important term.
- Use simple diagrams.
- Provide exact Git Bash commands where appropriate.
- Explain command flags.
- Show expected output.
- Include hands-on exercises.
- Explain YAML structure and indentation.
- Include knowledge checks.
- Progress from local clusters to production architecture.

Suitable learning environments include:

- Minikube.
- kind.
- Docker Desktop Kubernetes.
- Managed Kubernetes platforms.

Explain the cost and resource implications before using cloud clusters.

---

## 23. Completion Checklist

Before reporting Kubernetes work as complete:

- [ ] Current cluster context verified.
- [ ] Namespace verified.
- [ ] Existing manifests inspected.
- [ ] YAML syntax validated.
- [ ] Security requirements reviewed.
- [ ] Resource requests and limits reviewed.
- [ ] Health probes reviewed.
- [ ] Storage requirements checked.
- [ ] Network configuration checked.
- [ ] Rollout or deployment verified where applicable.
- [ ] Logs and events inspected.
- [ ] Tests performed.
- [ ] Git changes reviewed.
- [ ] Documentation updated.
- [ ] User approval obtained for protected operations.

Only mark applicable items complete after verification.

---

## 24. Skill Maintenance

Whenever new, durable Kubernetes knowledge is discovered or established, update
the appropriate source of truth as part of the same authorized task rather
than leaving it only in chat. Update this skill for reusable Kubernetes
procedures; update the owning agent for agent behavior; update `MEMORY.md` for
cross-cutting project conventions or decisions; and update the applicable
catalogue or documentation index when discoverability changes. Keep related
references consistent and verify paths and technical claims.

Do not treat every transient observation, command output, or speculation as
lasting knowledge. Verify uncertain information or label it unverified. Never
record credentials, Secrets, private keys, or sensitive cluster output. If an
update is outside the authorized task scope, report the finding and the file
that needs updating instead of silently making an unrelated edit.

When this skill is updated:

- Verify Kubernetes API compatibility.
- Remove deprecated configuration examples.
- Check current official documentation.
- Preserve useful existing guidance.
- Update examples to supported API versions.
- Validate YAML examples.
- Document important changes.

When creating a new Kubernetes-related skill:

1. Check whether the topic belongs in this skill or needs a separate skill.
2. Avoid duplication.
3. Follow the established skill format.
4. Update the existing skill inventory or documentation index in the same
   authorized change.
5. Record the new skill's name, path, purpose and trigger conditions.
6. Verify the inventory entry.

**Mandatory rule:** Every newly created skill must be added to the appropriate
existing skill inventory or documentation index. Verify that the index exists
and its path is accurate; if no index exists, create one only when authorized
or report the gap.

---

## 25. Official Documentation

- Kubernetes Documentation: https://kubernetes.io/docs/
- Kubernetes Concepts: https://kubernetes.io/docs/concepts/
- Kubernetes Tasks: https://kubernetes.io/docs/tasks/
- kubectl Reference: https://kubernetes.io/docs/reference/kubectl/
- Kubernetes API Reference: https://kubernetes.io/docs/reference/kubernetes-api/
- Kubernetes Security: https://kubernetes.io/docs/concepts/security/
- Kubernetes Networking: https://kubernetes.io/docs/concepts/services-networking/
- Helm Documentation: https://helm.sh/docs/
- Kustomize Documentation: https://kubectl.docs.kubernetes.io/

**End of Kubernetes Engineering Skill.**