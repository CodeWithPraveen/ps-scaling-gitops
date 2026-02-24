# Scaling GitOps for Enterprise Environments

This repository demonstrates enterprise GitOps patterns with ArgoCD and Kubernetes. It accompanies the Pluralsight course "Scaling GitOps for Enterprise Environments".

## Repository Structure

```
ps-scaling-gitops/
├── platform/                    # Platform team owned resources
│   ├── argocd/
│   │   ├── applicationsets/     # Multi-cluster deployment patterns
│   │   │   ├── globomantics-backend-appset.yaml   # Cluster generator
│   │   │   ├── setup/           # setup-argocd.sh, setup-cluster-registration.sh
│   │   │   └── cleanup/         # cleanup-argocd.sh, cleanup-cluster-registration.sh
│   │   ├── projects/            # Team isolation and RBAC
│   │   ├── ha/                  # High availability configuration
│   │   ├── migrations/          # ArgoCD Application for migrations
│   │   │   └── backend-migrations-app.yaml
│   │   └── image-updater/       # ArgoCD Image Updater example
│   │       └── argocd-image-updater.yaml
│   ├── policies/
│   │   ├── kyverno/             # Security and compliance policies
│   │   │   └── tests/           # Policy test manifests
│   │   └── opa/                 # OPA Gatekeeper team isolation
│   │       └── tests/           # Allowed/denied deployment examples
│   ├── linkerd/
│   │   └── policies/            # Service mesh (server-authorization, traffic-split)
│   └── rbac/                    # Kubernetes RBAC for tenants
│
├── applications/                # Application team owned resources
│   ├── backend/                 # Backend API service
│   │   ├── base/                # Base Kustomize configuration
│   │   └── overlays/            # Environment-specific overlays
│   │       ├── development/
│   │       ├── staging/
│   │       └── production/
│   └── ecommerce/               # Microservices application
│       ├── app-of-apps.yaml     # Parent application
│       ├── applications/        # Child application definitions
│       └── services/            # Service manifests
│           ├── database/
│           ├── api-gateway/
│           └── frontend/
│
└── migrations/                  # Database migration patterns (Kustomize)
    ├── kustomization.yaml
    ├── db-secret.yaml
    ├── postgres.yaml
    ├── postgres-service.yaml
    ├── migration-configmap.yaml
    ├── migration-job.yaml
    └── deployment.yaml
```

## Course Modules Mapping


| Module   | Topic                     | Directory                                                                                                                                                |
| -------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Module 1 | Multi-Cluster GitOps      | `platform/argocd/applicationsets/`, `platform/argocd/projects/`, `platform/rbac/`                                                                        |
| Module 2 | Policy-Based Governance   | `platform/policies/kyverno/`, `platform/policies/kyverno/tests/`, `platform/policies/opa/`, `platform/policies/opa/tests/`, `platform/linkerd/policies/` |
| Module 3 | Performance & Reliability | `platform/argocd/ha/`, `applications/backend/`                                                                                                           |
| Module 4 | Enterprise Solutions      | `applications/ecommerce/`, `migrations/`, `platform/argocd/migrations/`, `platform/argocd/image-updater/`                                                |


## Key Patterns Demonstrated

### Multi-Cluster Deployment (Module 1)

- **Cluster Generator**: Auto-discover and deploy to clusters by labels
- **List Generator**: Explicit environment targeting
- **Multi-Tenancy**: ArgoCD Projects and Kubernetes RBAC for team isolation

### Policy-Based Governance (Module 2)

- **Kyverno Policies**: Require resources, disallow privileged, allowed registries (`platform/policies/kyverno/`); test manifests in `platform/policies/kyverno/tests/`
- **OPA Gatekeeper**: Team isolation constraints (`platform/policies/opa/`)
- **Linkerd**: Service mesh policies (server authorization, traffic split) in `platform/linkerd/policies/`
- **Audit Mode**: Best practices auditing without blocking

### Performance & Reliability (Module 3)

- **High Availability**: Controller sharding, Redis HA, resource allocation
- **Kustomize Overlays**: Environment-specific configurations

### Enterprise Solutions (Module 4)

- **App-of-Apps**: Managing microservices with sync waves
- **Database Migrations**: ArgoCD Application in `platform/argocd/migrations/`; Kustomize resources (Postgres, migration job) in `migrations/`
- **Image Updater**: ArgoCD Image Updater example in `platform/argocd/image-updater/`

