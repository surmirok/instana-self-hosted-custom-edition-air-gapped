# IBM Instana Observability Self-Hosted Custom Edition
## Installation and Deployment Guide for Red Hat OpenShift Container Platform

## Overview

This repository contains comprehensive documentation for installing and deploying IBM Instana Observability Self-Hosted Custom Edition on Red Hat OpenShift Container Platform (OCP) in an air-gapped environment.

## Documentation Structure

This guide is divided into two main documents:

### 1. [Installation Guide](instana-installation-ocp.md)
**Purpose:** Prepare your air-gapped environment with all required artifacts

**Covers:**
- Prerequisites and requirements
- Downloading Instana and data store images
- Mirroring images to internal registry
- Downloading Helm charts
- Preparing the registry/bastion server

**When to use:** Before deploying Instana, when setting up your air-gapped environment

### 2. [Deployment Guide](instana-deploy-ocp.md)
**Purpose:** Deploy Instana backend on your OpenShift cluster

**Covers:**
- Creating namespaces and secrets
- Installing data stores (Kafka, Elasticsearch, PostgreSQL, Cassandra, ClickHouse)
- Deploying Instana operator
- Configuring and deploying Instana Core and Units
- Setting up endpoints and DNS

**When to use:** After completing the installation guide, when ready to deploy Instana

## Quick Start

### Phase 1: Installation (Air-Gapped Preparation)

1. **Review Prerequisites**
   - Dedicated OpenShift cluster
   - Cluster-level admin access
   - Internet-connected download machine
   - Internal container registry
   - Required tools: `kubectl`, `helm`, `skopeo`, `docker`/`podman`

2. **Follow Installation Guide**
   - Download all required images and Helm charts
   - Mirror images to your internal registry
   - Transfer artifacts to your OpenShift environment

   📖 **See:** [Installation Guide](instana-installation-ocp.md)

### Phase 2: Deployment (OpenShift Cluster)

1. **Prepare Environment**
   - Create namespaces
   - Configure image pull secrets

2. **Install Data Stores**
   - Kafka (Strimzi)
   - Elasticsearch
   - PostgreSQL (CloudNativePG)
   - Cassandra
   - ClickHouse

3. **Deploy Instana**
   - Install Instana operator
   - Deploy Core components
   - Create Units and Tenants
   - Configure endpoints

   📖 **See:** [Deployment Guide](instana-deploy-ocp.md)

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    OpenShift Cluster                         │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Instana Core (instana-core)              │  │
│  │  - Gateway                                             │  │
│  │  - Acceptors (Agent, OTLP, OpAMP)                     │  │
│  │  - Portal                                              │  │
│  └──────────────────────────────────────────────────────┘  │
│                           │                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         Instana Units (instana-units)                 │  │
│  │  - Tenant Units                                        │  │
│  │  - UI Components                                       │  │
│  └──────────────────────────────────────────────────────┘  │
│                           │                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Data Stores                              │  │
│  │  ┌────────────┐  ┌──────────────┐  ┌─────────────┐  │  │
│  │  │   Kafka    │  │ Elasticsearch │  │  PostgreSQL │  │  │
│  │  │ (Strimzi)  │  │     (ECK)     │  │   (CNPG)    │  │  │
│  │  └────────────┘  └──────────────┘  └─────────────┘  │  │
│  │  ┌────────────┐  ┌──────────────┐                    │  │
│  │  │ Cassandra  │  │  ClickHouse  │                    │  │
│  │  │  (K8ssandra)│  │              │                    │  │
│  │  └────────────┘  └──────────────┘                    │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

## Component Versions

| Component | Version | Purpose |
|-----------|---------|---------|
| Instana Backend | 3.315.590-0 | Core observability platform |
| Strimzi Kafka | 0.51.0 | Message streaming |
| Elasticsearch | 8.18.6 | Log and trace storage |
| PostgreSQL | 15 | Metadata storage |
| Cassandra | 4.1.10 | Time-series data |
| ClickHouse | 25.8.13.73 | Analytics database |
| cert-manager | 1.20.2 | Certificate management |

## Prerequisites Summary

### Infrastructure Requirements

- **OpenShift Cluster:** Dedicated cluster (separate from application workloads)
- **Access Level:** Cluster administrator permissions
- **Storage:** Persistent storage for data stores
- **Network:** Air-gapped environment with internal registry

### Required Credentials

- Instana sales key
- Instana download key
- Internal container registry credentials
- OpenShift cluster credentials

### Required Tools

- `kubectl` - Kubernetes CLI
- `kubectl-instana` - Instana plugin
- `helm` - Helm 3.x
- `skopeo` - Image copying tool
- `docker` or `podman` - Container runtime
- `openssl` - Certificate generation

## Installation Workflow

```mermaid
graph TD
    A[Start] --> B[Review Prerequisites]
    B --> C[Download Images & Charts]
    C --> D[Mirror to Internal Registry]
    D --> E[Transfer to OpenShift Environment]
    E --> F[Create Namespaces]
    F --> G[Install Data Stores]
    G --> H[Deploy Instana Operator]
    H --> I[Configure Core & Units]
    I --> J[Setup Endpoints & DNS]
    J --> K[Access Instana UI]
    K --> L[Complete]
```

## Key Configuration Files

### Installation Phase
- `images.txt` - List of Instana backend images
- `mirror_commands.txt` - Image download commands
- `mirror_to_registry.txt` - Registry mirror commands

### Deployment Phase
- `values.yaml` - Operator configuration
- `core.yaml` - Core resource definition
- `unit.yaml` - Unit resource definition
- `config.yaml` - Core secrets configuration
- `config-unit.yaml` - Unit secrets configuration
- Data store YAML files (kafka.yaml, elastic.yaml, postgres.yaml, etc.)

## Namespace Organization

| Namespace | Purpose | Components |
|-----------|---------|------------|
| `cert-manager` | Certificate management | cert-manager operator |
| `instana-kafka` | Message streaming | Strimzi operator, Kafka cluster |
| `instana-clickhouse` | Analytics database | ClickHouse operator, ClickHouse cluster |
| `instana-postgres` | Metadata storage | CNPG operator, PostgreSQL cluster |
| `instana-cassandra` | Time-series data | Cass operator, Cassandra cluster |
| `instana-elastic` | Search and analytics | ECK operator, Elasticsearch cluster |
| `instana-operator` | Instana management | Instana Enterprise operator |
| `instana-core` | Core components | Gateway, acceptors, portal |
| `instana-units` | Tenant units | Unit deployments |

## DNS Configuration

Configure the following DNS records pointing to your service IPs:

| Subdomain | Purpose |
|-----------|---------|
| `<base_domain>` | Main Instana domain |
| `ingress.<base_domain>` | Agent acceptor endpoint |
| `opamp-acceptor.<base_domain>` | OpenTelemetry collector management |
| `otlp-http.<base_domain>` | OTLP HTTP endpoint |
| `otlp-grpc.<base_domain>` | OTLP gRPC endpoint |
| `<unit>-<tenant>.<base_domain>` | Tenant UI access |

## Access Points

After successful deployment, access Instana through:

**Instana UI:**
```
https://<unitName>-<tenantName>.<base_domain>
```

**Agent Acceptor:**
```
https://ingress.<base_domain>:443
```

**OpenTelemetry Endpoints:**
- OpAMP: `https://opamp-acceptor.<base_domain>`
- OTLP HTTP: `https://otlp-http.<base_domain>`
- OTLP gRPC: `https://otlp-grpc.<base_domain>`

## Troubleshooting

### Common Issues

**SSL Connection Errors:**
- Verify route configuration
- Check TLS certificate validity
- Ensure DNS records are correct

**Pod Startup Failures:**
- Check image pull secrets
- Verify resource availability
- Review pod logs: `oc logs <pod-name> -n <namespace>`

**Data Store Connection Issues:**
- Verify service endpoints
- Check authentication credentials
- Ensure network policies allow communication

### Verification Commands

```bash
# Check operator status
oc get all -n instana-operator

# Check Core status
oc get core -n instana-core

# Check Unit status
oc get unit -n instana-units

# Check all pods
oc get pods -n instana-core
oc get pods -n instana-units

# Check data store status
oc get kafka -n instana-kafka
oc get elasticsearch -n instana-elastic
oc get cluster -n instana-postgres
oc get cassandradatacenter -n instana-cassandra
oc get clickhouseinstallation -n instana-clickhouse
```

## Resource Requirements

### Minimum Requirements (Small Profile)

| Component | CPU | Memory | Storage |
|-----------|-----|--------|---------|
| Kafka | 2 cores | 4 GB | 50 GB per broker |
| Elasticsearch | 2 cores | 4 GB | 20 GB per node |
| PostgreSQL | 1 core | 2 GB | 1 GB |
| Cassandra | 2 cores | 8 GB | 30 GB per node |
| ClickHouse | 2 cores | 4 GB | 100 GB per node |
| Instana Core | 4 cores | 8 GB | 100 GB (RWX) |
| Instana Unit | 2 cores | 4 GB | - |

**Note:** These are minimum requirements. Production deployments should use larger resource profiles.

## Security Considerations

### Image Pull Secrets
- Created in all namespaces
- Required for accessing internal registry
- Must be referenced in pod specifications

### TLS Certificates
- Self-signed certificates for development
- CA-signed certificates recommended for production
- Certificates must include all required SANs

### Authentication
- Data store credentials stored in Kubernetes secrets
- Initial admin credentials configured during setup
- SAML/OIDC integration supported

## Support and Documentation

### Official Documentation
- [IBM Instana Documentation](https://www.ibm.com/docs/en/instana-observability)
- [Kubernetes Custom Edition](https://www.ibm.com/docs/en/SSE1JP5/src/pages/self_hosted/kubernetes_operator/installing/index.html)
- [Release Notes](https://www.ibm.com/docs/en/SSE1JP5/src/pages/releases/self-hosted-releases.html)

### Additional Resources
- Instana Community Forums
- IBM Support Portal
- Red Hat OpenShift Documentation

## License

This documentation is provided for IBM Instana Observability Self-Hosted Custom Edition. Ensure you have valid Instana licenses before deployment.

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-05-22 | Initial documentation release |

---

**Next Steps:**
1. Review the [Installation Guide](instana-installation-ocp.md) to prepare your environment
2. Follow the [Deployment Guide](instana-deploy-ocp.md) to deploy Instana
3. Configure DNS and access your Instana dashboard

For questions or issues, consult the official IBM Instana documentation or contact IBM Support.