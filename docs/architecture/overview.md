# System Architecture Overview

## High-Level Architecture

The Mac Management System consists of four main components that work together to provide comprehensive automation, credential management, and Kubernetes orchestration.

```
┌─────────────────────────────────────────────────────────────┐
│                      Mac User Environment                    │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │agent-system  │  │credential-   │  │k8s-          │      │
│  │              │  │vault         │  │orchestrator  │      │
│  │ Supervisor   │  │              │  │              │      │
│  │  + Agents    │  │  Secrets     │  │  Clusters    │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                 │               │
│         └─────────────────┼─────────────────┘               │
│                           │                                 │
└───────────────────────────┼─────────────────────────────────┘
                            │
                            ▼
                  ┌─────────────────┐
                  │ Cloud Providers │
                  │  GCP | AWS      │
                  │ Secret Managers │
                  └─────────────────┘
                            │
                            ▼
                  ┌─────────────────┐
                  │   Kubernetes    │
                  │  Kind | GKE     │
                  │  EKS  | AKS     │
                  └─────────────────┘
```

## Component Descriptions

### agent-system
**Purpose**: Multi-agent orchestration and Mac automation

**Key Features**:
- HTTP API for agent registration and coordination
- Priority-based task queue
- Specialized expert agents (Rust, K8s, Security, IaC, Docs)
- Nu script integration for shell config generation
- Integration with dotconfig patterns

**Technology**: Rust (Axum), Nushell

**Repository**: `~/agent-system`

### credential-vault
**Purpose**: Secure credential lifecycle management

**Key Features**:
- Multi-provider support (GCP Secret Manager, AWS Secrets Manager, Age)
- Automatic rotation with configurable policies
- K8s External Secrets sync
- Audit logging
- Secure password input

**Technology**: Rust, Age encryption

**Repository**: `~/credential-vault`

### k8s-orchestrator
**Purpose**: Unified Kubernetes cluster management

**Key Features**:
- Multi-cluster support (Kind, GKE, EKS, AKS)
- GitOps integration (Flux/ArgoCD)
- Real-time monitoring and metrics
- Config sync between repos
- KCL integration for cluster generation

**Technology**: Rust (kube-rs)

**Repository**: `~/k8s-orchestrator`

### todos-and-docs
**Purpose**: Centralized task tracking and documentation

**Structure**:
- Task tracking (backlogs, in-progress, completed)
- Documentation (architecture, guides, runbooks)
- Meeting notes
- Architecture Decision Records (ADRs)

**Repository**: `~/todos-and-docs`

## Data Flow

### Credential Management Flow
```
1. credential-vault store <key>
2. Encrypt with Age (local) OR send to GCP/AWS Secret Manager
3. credential-vault sync --target k8s
4. Create K8s External Secret manifest
5. K8s External Secrets Operator pulls from cloud provider
6. Secret available in cluster
```

### Cluster Creation Flow
```
1. k8so create --type local --name dev
2. Load KCL config from dotconfig
3. Generate Kind cluster config
4. Create cluster with kind CLI
5. Bootstrap Flux from gitops-v2
6. Deploy infrastructure and apps
7. Monitor with k8so metrics
```

### Agent Task Flow
```
1. User creates agent via agent-system API
2. Supervisor assigns task to agent
3. Agent executes (e.g., security-agent rotates credentials)
4. Agent reports status back to supervisor
5. Task logged to todos-and-docs
```

## Integration Points

### With dotconfig
- KCL cluster generation patterns
- Nu script shared utilities
- Brewfile package management
- MCP configuration patterns

### With gitops-v2
- Flux deployment automation
- External Secrets integration
- Multi-cluster GitOps patterns
- Validation scripts

### With private/playground
- Tilt development workflows
- Port-forwarding patterns
- Kustomize overlays
- Testing sandbox

### With private/lili5
- Production-ready apps
- Final deployment target
- Validated configurations

## Security Architecture

### Secrets Management
1. **Master secrets**: Stored in GCP Secret Manager
2. **Local secrets**: Age-encrypted, key in macOS Keychain
3. **K8s secrets**: External Secrets pulling from cloud
4. **Rotation**: Automated via credential-vault policies
5. **Audit**: All access logged to todos-and-docs

### Access Control
- **GitHub OAuth**: Only krupnik.yuri@gmail.com
- **K8s RBAC**: User-based access via email
- **Supervisor mTLS**: Agent-to-agent authentication
- **Age encryption**: Hardware-backed on macOS

### Network Security
- **TLS**: All cloud provider communication
- **Local-only**: Supervisor API (localhost:3000)
- **Istio**: Service mesh in K8s clusters
- **Sealed Secrets**: Encrypted K8s secrets in Git

## Development Workflow

### Local Development
1. Work in `private/playground` Tilt environment
2. Test with local Kind cluster
3. Iterate on code and configs
4. Validate with automated tests

### Production Deployment
1. Merge to main branch
2. Sync to `private/lili5` production repo
3. Deploy via GitOps (Flux/Argo)
4. Monitor with k8s-orchestrator

## Operational Patterns

### Monitoring
- **k8s-orchestrator**: Cluster and node metrics
- **agent-system**: Agent status and task queues
- **credential-vault**: Rotation status and audit logs
- **Prometheus/Grafana**: Time-series metrics (via playground)

### Backup and Recovery
- **Git repositories**: All config in version control
- **Secrets**: Backed up to cloud providers
- **K8s manifests**: GitOps repo is source of truth
- **Documentation**: Committed to todos-and-docs

### Disaster Recovery
1. Restore Git repositories from GitHub
2. Restore secrets from GCP/AWS Secret Manager
3. Recreate clusters with k8s-orchestrator
4. Bootstrap Flux from gitops-v2
5. Validate with k8so metrics

## Technology Stack

| Component | Language | Key Libraries |
|-----------|----------|---------------|
| agent-system | Rust | axum, tokio, kube |
| credential-vault | Rust | age, kube, clap |
| k8s-orchestrator | Rust | kube-rs, tabled, colored |
| Scripts | Nushell | Standard library |
| IaC | KCL | k8s, external-secrets |
| GitOps | YAML | Flux, Kustomize |

## Future Enhancements

### Phase 2
- Shell configuration generator completion
- GitHub Actions CI/CD
- Automated ADR generation
- Agent performance dashboards

### Phase 3
- Multi-user support
- Cloud cluster automation (GKE/EKS/AKS)
- Advanced rotation policies
- Agent ML/AI capabilities

### Phase 4
- Plugin system for custom agents
- Web UI for supervisor
- Mobile monitoring app
- Cross-platform support (Linux, Windows)
