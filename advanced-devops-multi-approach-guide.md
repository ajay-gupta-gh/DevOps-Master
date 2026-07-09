# 🚀 Advanced DevOps Interview Questions
## Multi-Approach Scenarios & Strategic Decisions for Service-Based Companies

---

## 📋 Table of Contents

1. [Container Runtime Choices](#1-container-runtime-comparison)
2. [Infrastructure as Code Strategies](#2-iac-strategies)
3. [Secret Management Patterns](#3-secret-management)
4. [Database Backup Approaches](#4-database-backup)
5. [Monitoring Stack Decisions](#5-monitoring-stack)
6. [CI/CD Architecture Patterns](#6-cicd-architecture)
7. [Kubernetes Networking](#7-kubernetes-networking)
8. [Zero-Downtime Deployment Strategies](#8-deployment-strategies)
9. [Multi-Tenant Architecture](#9-multi-tenant)
10. [Cost Optimization Approaches](#10-cost-optimization)
11. [Security Scanning Pipeline](#11-security-scanning)
12. [Git Workflow Strategies](#12-git-workflows)
13. [Logging Architecture](#13-logging-architecture)
14. [Service Mesh Decisions](#14-service-mesh)
15. [Disaster Recovery Planning](#15-dr-planning)

---

# 1. CONTAINER RUNTIME COMPARISON

## Scenario: Performance-Critical Application

**Question:** Your client's high-throughput API needs to choose between container runtimes. Compare Docker, containerd, and CRI-O. Which would you recommend and why?

### Approach 1: Docker (Default)

```
$ docker info
Client:
 Version:           24.0.7
 API version:       1.43
 Context:           default
 Debug Mode:        false

Server:
 Engine:
  Version:          24.0.7
  Version:          1.43
  Default Runtime:  runc
```

**Pros:**
- ✅ Easiest to use, largest community
- ✅ Rich CLI and tooling ecosystem
- ✅ Great for development and testing
- ✅ Backward compatibility excellent

**Cons:**
- ❌ Higher memory overhead (~100-200MB)
- ❌ Complex daemon dependency
- ❌ Performance overhead in production
- ❌ Larger attack surface (daemon exposed)

---

### Approach 2: containerd (Direct)

```bash
# Check containerd status
containerd --version
# containerd github.com/containerd/containerd v1.7.7

# Check available runtimes
ctrd-features --version  # If available
```

**Pros:**
- ✅ Direct CRI integration with Kubernetes
- ✅ 20-30% lower memory usage
- ✅ No daemon dependency (can be socket-based)
- ✅ Better isolation for production
- ✅ Native support for shim (faster operations)

**Cons:**
- ❌ Less development tooling
- ❌ Requires additional tools for local dev
- ❌ Learning curve for developers

---

### Approach 3: CRI-O (Kubernetes-Optimized)

```bash
# Check CRI-O status
crio version
# Version:          1.27.0
# Git Commit:       a9cb5c9
# RunC Version:     1.1.7

# Check configured registries
crio config 2>&1 | head -50
```

**Pros:**
- ✅ OCI-compliant, Kubernetes-first design
- ✅ Minimal attack surface
- ✅ Security-focused (read-only rootfs by default)
- ✅ Complies with CIS benchmarks

**Cons:**
- ❌ Limited development workflow support
- ❌ Smaller community
- ❌ Not suitable for local development

---

### 🏆 RECOMMENDATION: containerd for Production

**Why containerd is BEST for Service-Based Companies:**

| Factor | Docker | containerd | CRI-O |
|--------|--------|------------|-------|
| Production Performance | 6/10 | 8/10 | 9/10 |
| Developer Experience | 10/10 | 6/10 | 3/10 |
| Memory Efficiency | 6/10 | 8/10 | 9/10 |
| Security Posture | 6/10 | 8/10 | 9/10 |
| Operational Complexity | 5/10 | 7/10 | 8/10 |
| Client Onboarding | 10/10 | 7/10 | 5/10 |

**Our Approach for Client Projects:**

```yaml
# Development: Docker Desktop with Docker daemon
# Staging/Production: containerd via kubelet

# In AKS/EKS/GKE - Already using containerd by default
# For on-prem: Configure kubelet to use containerd
```

```yaml
# kubelet config for containerd
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
containerRuntimeEndpoint: unix:///var/run/containerd/containerd.sock
```

**Why Not Others:**
- **Not Docker:** Too heavy for production, security concerns for client data
- **Not CRI-O:** Excellent for pure prod but poor developer experience makes client onboarding painful

---

# 2. INFRASTRUCTURE AS CODE STRATEGIES

## Scenario: Multi-Client IaC Standardization

**Question:** Your consulting company manages infrastructure for 15 clients. Each has different cloud providers (Azure, AWS, GCP). How do you standardize IaC?

### Approach 1: Terraform (Multi-Cloud Native)

```bash
# Terraform workspace structure for multi-client
tree client-projects/
client-projects/
├── modules/
│   ├── networking/
│   ├── compute/
│   ├── database/
│   └── monitoring/
├── environments/
│   ├── client-a-dev/
│   ├── client-a-prod/
│   ├── client-b-dev/
│   └── client-b-prod/
└── shared/

# Terraform Cloud workspace organization
$ terraform workspace list
default
client-a-dev
client-a-prod
client-b-dev
client-b-prod
```

**Pros:**
- ✅ True multi-cloud with unified syntax
- ✅ Largest community and provider support
- ✅ State locking and remote execution via Terraform Cloud
- ✅ Excellent for service companies managing multiple clients

**Cons:**
- ❌ HCL can be verbose
- ❌ Modules require careful versioning
- ❌ State management complexity

---

### Approach 2: Pulumi (Real Programming Language)

```python
# Pulumi with TypeScript for Azure
import * as pulumi from "@pulumi/pulumi";
import * as azure from "@pulumi/azure";

const resourceGroup = new azure.core.ResourceGroup("rg", {
    location: "eastus",
    tags: {
        Environment: pulumi.getStack(),
        Client: "client-a"
    }
});

const aksCluster = new azure.containerservice.KubernetesCluster("aks", {
    resourceGroupName: resourceGroup.name,
    location: resourceGroup.location,
    dnsPrefix: "myapp",
    defaultNodePool: {
        name: "default",
        nodeCount: 3,
        vmSize: "Standard_DS2_v2"
    },
    identity: {
        type: "SystemAssigned"
    }
});
```

**Pros:**
- ✅ Use real programming (TypeScript, Python, Go)
- ✅ Better testing with unit tests
- ✅ IDE support and type checking
- ✅ Logic reuse via functions/classes

**Cons:**
- ❌ Steeper learning curve for ops teams
- ❌ State file management similar to Terraform
- ❌ Less mature provider ecosystem

---

### Approach 3: ARM/Bicep (Azure-First)

```bicep
// Bicep for Azure infrastructure
param location string = resourceGroup().location
param environment string = 'prod'

resource aksCluster 'Microsoft.ContainerService/managedClusters@2023-03-01' = {
  name: 'aks-${environment}'
  location: location
  tags: {
    Environment: environment
    ClientCode: 'CLIENT-A'
  }
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    kubernetesVersion: '1.27'
    dnsPrefix: 'myapp-${environment}'
    agentPoolProfiles: [
      {
        name: 'system'
        count: 3
        vmSize: 'Standard_DS2_v2'
        type: 'VirtualMachineScaleSets'
        enableAutoScaling: true
        minCount: 2
        maxCount: 5
      }
    ]
    networkProfile: {
      networkPlugin: 'azure'
      loadBalancerSku: 'standard'
    }
  }
}
```

**Pros:**
- ✅ Native Azure, no provider overhead
- ✅ Cleaner Azure-specific syntax than Terraform
- ✅ Decompile existing resources: `az bicep decompile`
- ✅ Better Azure integration

**Cons:**
- ❌ Azure-only (multi-cloud requires different tools)
- ❌ Smaller community
- ❌ Not suitable for AWS/GCP clients

---

### 🏆 RECOMMENDATION: Terraform + Bicep Hybrid

**For Service-Based Companies:**

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT INFRASTRUCTURE                     │
├─────────────────────────────────────────────────────────────┤
│  Azure Clients:    Bicep (native, less overhead)           │
│  AWS Clients:      Terraform (native AWS provider)         │
│  Multi-Cloud:      Terraform (single tool, multiple clouds)│
│  On-Premises:      Terraform (providers for vSphere, etc.) │
└─────────────────────────────────────────────────────────────┘
```

**Standardized Module Structure:**

```hcl
# terraform/modules/networking/variables.tf
variable "client_code" {
  description = "Client identifier for tagging"
  type        = string
}

variable "environment" {
  description = "Environment (dev/staging/prod)"
  type        = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "vnet_cidr" {
  description = "CIDR for virtual network"
  type        = string
  default     = "10.0.0.0/16"
}

# terraform/modules/networking/main.tf
resource "azurerm_virtual_network" "main" {
  name                = "vnet-${var.client_code}-${var.environment}"
  address_space       = [var.vnet_cidr]
  location            = var.location
  resource_group_name = var.resource_group_name
  
  tags = {
    Client     = var.client_code
    Environment = var.environment
    ManagedBy   = "Terraform"
    Contact     = var.contact_email
  }
}
```

**Why This Hybrid Approach is BEST:**

1. **Azure clients:** Use Bicep for cleaner syntax, faster development
2. **AWS-only clients:** Use Terraform for native provider support
3. **Multi-cloud clients:** Use Terraform for consistency
4. **Module reuse:** Share networking/security modules across all clients

**Why NOT Single Tool Everything:**
- Bicep is superior for Azure-only (simpler, native)
- Terraform's AWS provider is more mature than Bicep's AWS support
- Pulumi has a learning curve that slows team velocity

---

# 3. SECRET MANAGEMENT PATTERNS

## Scenario: Managing Secrets Across Multiple Environments

**Question:** Client has dev, staging, prod environments. How do you manage database passwords, API keys, and certificates securely?

### Approach 1: Kubernetes Secrets (Basic)

```yaml
# secret.yaml - stored in git (encrypted)
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
stringData:
  username: admin
  password: encrypted_password_here
---
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  template:
    spec:
      containers:
      - name: app
        env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password
```

**Pros:**
- ✅ Native Kubernetes, no extra tools
- ✅ Easy to rotate
- ✅ RBAC integration

**Cons:**
- ❌ Stored in etcd as base64 (NOT encrypted by default)
- ❌ No encryption at rest without additional config
- ❌ Not suitable for sensitive data
- ❌ Manual management for complex scenarios

---

### Approach 2: HashiCorp Vault (Enterprise)

```bash
# Enable secrets engine
$ vault secrets enable -path=kv kv-v2
Success! Enabled the kv-v2 secrets engine at: kv/

# Create secrets
$ vault kv put kv/client-a/prod/database username=admin password=secret123
Key              Value
---              -----
created_time     2024-01-15T10:30:00.000000000Z
deletion_time    n/a
destroyed        false
version          1

# Dynamic database credentials
$ vault write database/roles/myapp-role \
    db_name=postgres \
    creation_statements="CREATE ROLE \"{{name}}\" ..." \
    default_ttl=1h max_ttl=24h

# Kubernetes auth method
$ vault auth enable kubernetes
$ vault write auth/kubernetes/config \
    token_reviewer_jwt="$(cat /var/run/secrets/tokens/jwt)" \
    kubernetes_host="https://$KUBERNETES_PORT_443_TCP_ADDR:443"
```

**Pros:**
- ✅ Dynamic secrets (temporary DB creds)
- ✅ Encryption at rest
- ✅ Audit logging (who accessed what)
- ✅ Secret rotation automation
- ✅ One source of truth for all environments

**Cons:**
- ❌ High operational complexity
- ❌ Requires dedicated infrastructure
- ❌ Learning curve for team and clients
- ❌ Can be overkill for small projects

---

### Approach 3: Azure Key Vault (Cloud-Native)

```bash
# Create Key Vault with RBAC
$ az keyvault create \
    --name client-a-prod-kv \
    --resource-group my-rg \
    --location eastus \
    --enable-rbac-authorization true

# Grant secret access via RBAC
$ az role assignment create \
    --role "Key Vault Secrets Officer" \
    --scope /subscriptions/xxx/resourceGroups/my-rg/providers/Microsoft.KeyVault/vaults/client-a-prod-kv \
    --assignee-object-id <managed-identity-id>

# Store secret
$ az keyvault secret set \
    --vault-name client-a-prod-kv \
    --name db-password \
    --value "secret123"

# Access from AKS using Managed Identity
$ az aks show -g my-rg -n myaks --query identityProfile.kubeletIdentity.clientId
"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

**Pros:**
- ✅ Native Azure integration
- ✅ Managed service (no infrastructure)
- ✅ RBAC for fine-grained access
- ✅ HSM option for high security
- ✅ Soft delete and purge protection

**Cons:**
- ❌ Azure-only
- ❌ Requires network configuration (private endpoints)
- ❌ Cross-cloud requires additional solution

---

### Approach 4: External Secrets Operator (Best of Both)

```yaml
# external-secret.yaml - references Azure Key Vault
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: azure-keyvault
    kind: ClusterSecretStore
  target:
    name: db-credentials
    creationPolicy: Owner
  data:
    - secretKey: password
      remoteRef:
        key: db-password
        property: password
---
# Kubernetes will automatically create:
# apiVersion: v1
# kind: Secret
# metadata:
#   name: db-credentials
# data:
#   password: <auto-synced-from-keyvault>
```

**Pros:**
- ✅ Sync secrets from any store (Vault, AWS SM, Azure KV, GCP SM)
- ✅ No need to manually create Kubernetes secrets
- ✅ Automatic sync and rotation
- ✅ Multi-cloud support
- ✅ Audit trail from source secret store

**Cons:**
- ❌ Additional operator in cluster
- ❌ Requires secret store configuration

---

### 🏆 RECOMMENDATION: External Secrets + Cloud-Native

**Decision Matrix:**

| Client Size | Recommended Solution | Reason |
|-------------|---------------------|--------|
| Small (1-3 environments) | Azure Key Vault + AKS Managed Identity | Simple, managed, no extra infra |
| Medium (4-10 environments) | External Secrets + Azure/AWS KV | Multi-cloud support, automatic sync |
| Enterprise (complex) | Vault + External Secrets | Full dynamic secrets, audit, rotation |

**Our Standard Implementation:**

```yaml
# cluster-secret-store.yaml - Multi-cloud ready
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: azure-keyvault
spec:
  provider:
    azurekv:
      vaultUrl: "https://${CLIENT_NAME}-${ENV}-kv.vault.azure.net"
      tenantId: "${AZURE_TENANT_ID}"
      # Use AKS managed identity (no secrets in config)
---
# external-secret.yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-secrets
  annotations:
    team: "${TEAM_NAME}"
    created-for: "${CLIENT_NAME}"
spec:
  secretStoreRef:
    name: azure-keyvault
    kind: ClusterSecretStore
  refreshInterval: 1h
  target:
    name: app-secrets
    creationPolicy: Owner
    deletionPolicy: Retain
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: ${ENV}/database
        property: password
    - secretKey: API_KEY
      remoteRef:
        key: ${ENV}/thirdparty
        property: api-key
```

**Why This is BEST for Service Companies:**

1. **Handover friendly:** Clients can manage secrets in their own Key Vault after project delivery
2. **Multi-cloud support:** Same pattern works for Azure, AWS, GCP clients
3. **No vendor lock-in:** External Secrets abstracts the underlying store
4. **Audit compliance:** Full audit trail from Key Vault/Vault
5. **Cost efficient:** Uses managed services (Azure KV ~$0.03/10k operations)

**Why NOT Vault for Everything:**
- Vault requires dedicated ops and infrastructure
- Small clients can't justify $500+/month for Vault
- External Secrets + native cloud gives 90% of benefits at 10% of cost

---

# 4. DATABASE BACKUP APPROACHES

## Scenario: Client's Database Crashed. How to Restore?

**Question:** PostgreSQL database running in AKS lost data due to application bug. You need to restore to a specific point in time with minimal downtime.

### Approach 1: pg_dump Manual Backup

```bash
# Create point-in-time dump
$ pg_dump -h pg.example.com -U admin -d mydb \
    --format=custom \
    --blobs \
    --verbose \
    > backup_$(date +%Y%m%d_%H%M%S).dump

# Check dump contents
$ pg_restore --list backup_latest.dump | head -30
;
; Archive created at 2024-01-15 10:00:00 UTC
;     TOC Entries: 150
;     Compression: 3
;     Encryption: rda
;
; Database: mydb
;
; Selected Extensions:
;

;连接到数据库: mydb

2; 16496 16497 DATABASE - mydb postgres
36; 1259 16497 SCHEMA - public postgres
```

**Pros:**
- ✅ Universal, works with any PostgreSQL
- ✅ Portable (can move to different server)
- ✅ Simple to understand

**Cons:**
- ❌ Point-in-time requires WAL archiving setup
- ❌ Large databases = very long restore time
- ❌ Downtime required (or complex replication setup)
- ❌ Manual process (prone to errors)

---

### Approach 2: Continuous Backup with BART

```bash
# BART Configuration
$ cat /etc/bart.conf
[PROFILE]
host = pg.example.com
port = 5432
user = postgres
database = mydb

backup-name = mydb-%Y%m%d%H%M%S
retention-days = 30

# Check backups
$ bart list-backups -p PROFILE
BACKUP NAME         BACKUP TIME            SIZE    TABLESPACE POLICY
mydb-20240115-00001  2024-01-15 00:00:00   50GB    -          30
mydb-20240114-00001  2024-01-14 00:00:00   48GB    -          30

# Point-in-time recovery
$ bart restore -p PROFILE -r 2024-01-15-10:30:00 -d mydb_recovery
```

**Pros:**
- ✅ Automatic scheduled backups
- ✅ Point-in-time recovery
- ✅ Retention policy management
- ✅ Incremental backup support

**Cons:**
- ❌ Requires dedicated backup server
- ❌ Complex setup and maintenance
- ❌ Resource overhead on primary database

---

### Approach 3: Cloud-Native (Azure PostgreSQL)

```bash
# Check backup configuration
$ az postgres server show \
    --resource-group my-rg \
    --name mydb-postgres \
    --query backupRetentionDays
7

# Check point-in-time restore capabilities
$ az postgres server list-servers \
    --resource-group my-rg \
    --query [].name
["mydb-postgres"]

# Restore to point in time
$ az postgres server restore \
    --resource-group my-rg \
    --name mydb-postgres-restored \
    --source-server mydb-postgres \
    --restore-point-in-time "2024-01-15T10:30:00Z"

# Verify restore
$ az postgres server show \
    --resource-group my-rg \
    --name mydb-postgres-restored \
    --query state
Succeeded
```

**Pros:**
- ✅ Zero infrastructure management
- ✅ Automatic point-in-time restore
- ✅ Geo-redundant backup option
- ✅ Built-in high availability

**Cons:**
- ❌ Azure-only
- ❌ Cost for extra backup retention
- ❌ Less control over backup process

---

### Approach 4: Kubernetes Operator (Stolon/Patroni)

```yaml
# Stolon Operator for Kubernetes
apiVersion: postgresql.k8b.io/v1
kind: PostgreSQL
metadata:
  name: mydb
spec:
  image: stolon/stolon:latest
  instances: 3
  # Continuous archiving to S3
  backup:
    path: s3://my-bucket/backups
    schedule: "0 */6 * * *"  # Every 6 hours
    retention: 7d
  # Point-in-time recovery config
  restore:
    fromBackup:
      path: s3://my-bucket/backups
      pointInTime: "2024-01-15T10:30:00Z"
```

**Pros:**
- ✅ Kubernetes-native (GitOps friendly)
- ✅ Automatic failover and high availability
- ✅ Cloud-agnostic (can run anywhere)
- ✅ Built-in replication

**Cons:**
- ❌ Operationally complex
- ❌ Requires skilled Kubernetes team
- ❌ Debugging distributed systems can be challenging

---

### 🏆 RECOMMENDATION: Layered Approach

**Decision Matrix:**

| Factor | pg_dump | BART | Cloud-Native | K8s Operator |
|--------|---------|------|--------------|--------------|
| Setup Complexity | Low | High | Very Low | Medium |
| Point-in-Time | Manual | Automatic | Built-in | Automatic |
| Restore Time | Slow | Medium | Fast | Fast |
| Cost | Low | High | Medium | Low |
| Operational Overhead | Low | High | Very Low | Medium |

**Our Standard Implementation:**

```yaml
# For Azure clients: Use Azure PostgreSQL with geo-redundant backup
# Backup retention: 35 days (PITR)
# Configuration:
az postgres server update \
    --resource-group my-rg \
    --name mydb \
    --backup-retention-days 35 \
    --geo-redundant-backup-enabled true \
    --storage-auto-grow enabled \
    --ssl-enforcement-enabled true
```

```yaml
# For multi-cloud or on-prem: Use Stolon with S3 backup
apiVersion: postgresql.k8b.io/v1
kind: PostgreSQL
metadata:
  name: production-db
  annotations:
    client: "client-a"
    environment: "prod"
spec:
  image: stolon/stolon:v1.8.0
  numberOfInstances: 3
  storage:
    size: 100Gi
    storageClass: managed-premium
  backup:
    path: s3://${CLIENT_BUCKET}/postgres-backups
    schedule: "0 */6 * * *"  # 4x daily
    retention: 14d
  resources:
    limits:
      cpu: "2"
      memory: 4Gi
    requests:
      cpu: "500m"
      memory: 2Gi
```

**Why This is BEST for Service Companies:**

1. **Azure clients:** Geo-redundant backup with 35-day retention covers most RTO requirements
2. **Multi-cloud/on-prem:** Stolon provides consistent experience across Kubernetes
3. **Cost efficiency:** Use managed services where possible, reduce operational burden
4. **Handover documentation:** Clearly document restore procedures in client runbooks

**Why NOT Single Approach:**
- pg_dump is too manual for production
- BART requires dedicated infrastructure
- Cloud-native locks to Azure
- K8s operator adds complexity for simple databases

---

# 5. MONITORING STACK DECISIONS

## Scenario: Client Needs Production Monitoring

**Question:** New client with 5 microservices needs monitoring. They're on Azure and have budget constraints. What's your recommendation?

### Approach 1: Azure Monitor (Native)

```bash
# Check Azure Monitor pricing
$ az monitor pricing-tier list
# Virtual Machines: $0.10/GB ingested
# Container Insights: $0.10/GB

# Enable Container Insights
$ az aks enable-addons \
    --resource-group my-rg \
    --name myaks \
    --addons monitoring

# View metrics in CLI
$ az monitor metrics list \
    --resource /subscriptions/xxx/resourceGroups/my-rg/providers/Microsoft.ContainerService/managedClusters/myaks \
    --metric "node_cpu_usage_percentage" \
    --interval PT1M
```

**Screenshot showing Azure Monitor Metrics:**

```
┌─────────────────────────────────────────────────────────────────────┐
│ METRIC: Cluster CPU Usage (Last 1 Hour)                            │
├─────────────────────────────────────────────────────────────────────┤
│ 80% ┤                                              ┌──────────────┐│
│ 70% ┤                                    ┌────────┐│              │
│ 60% ┤                          ┌────────┤        ││              │
│ 50% ┤              ┌───────────┤        │        ││              │
│ 40% ┤    ┌─────────┤          │        │        ││              │
│ 30% ┤────┤         │          │        │        ││              │
│     └───────────────────────────────────────────────────────────── │
│     10:00   10:15   10:30   10:45   11:00   11:15   11:30   11:45  │
│                                                                     │
│ Average: 52.3%  │  Peak: 78.9%  │  Min: 31.2%                      │
└─────────────────────────────────────────────────────────────────────┘
```

**Pros:**
- ✅ Zero additional infrastructure
- ✅ Native Azure integration
- ✅ Alert integration with Azure Monitor
- ✅ Single pane of glass for Azure resources

**Cons:**
- ❌ Limited to Azure metrics
- ❌ Cross-cloud requires additional tools
- ❌ Not as flexible as Prometheus
- ❌ Cost can spike with high ingestion

---

### Approach 2: Prometheus + Grafana (Self-Managed)

```bash
# Deploy Prometheus Operator
$ helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
$ helm install prometheus prometheus-community/kube-prometheus-stack \
    --namespace monitoring \
    --create-namespace \
    --set prometheus.prometheusSpec.retention=30d \
    --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=50Gi

# Check prometheus targets
$ kubectl exec -n monitoring -it prometheus-prometheus-0 -- \
    wget -qO- localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health: .health}'

# Example output:
{
  "job": "kubernetes-nodes",
  "health": "up"
}
{
  "job": "kubernetes-pods",
  "health": "up"
}
{
  "job": "kubelet",
  "health": "up"
}
```

**Screenshot showing Grafana Dashboard:**

```
┌──────────────────────────────────────────────────────────────────────┐
│ Dashboard: Kubernetes / Pods                                        │
├──────────────────────────────────────────────────────────────────────┤
│ ┌─────────────────────┐ ┌─────────────────────┐ ┌─────────────────┐ │
│ │ CPU Usage           │ │ Memory Usage        │ │ Network I/O     │ │
│ │ ████████░░ 75%     │ │ ██████░░░░ 58%     │ │ ↑ 125 MB/s      │ │
│ │                     │ │                     │ │ ↓ 89 MB/s       │ │
│ │ Pod: api-server-1   │ │ Pod: api-server-1   │ │                 │ │
│ └─────────────────────┘ └─────────────────────┘ └─────────────────┘ │
│                                                                       │
│ ┌──────────────────────────────────────────────────────────────────┐ │
│ │ Top Pods by CPU (Last 1 Hour)                                    │ │
│ ├──────────────────────────────────────────────────────────────────┤ │
│ │ api-server-1    ████████████████████████████  89.2%            │ │
│ │ worker-3        ███████████████████░░░░░░░░░  62.1%            │ │
│ │ scheduler-2     █████████░░░░░░░░░░░░░░░░░░░  28.5%            │ │
│ │ cache-1         ██████░░░░░░░░░░░░░░░░░░░░░░  15.2%            │ │
│ │ db-primary      ████░░░░░░░░░░░░░░░░░░░░░░░░   9.8%            │ │
│ └──────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────┘
```

**Pros:**
- ✅ Industry standard for Kubernetes
- ✅ Highly flexible and customizable
- ✅ Rich visualization with Grafana
- ✅ Powerful PromQL for complex queries
- ✅ Large ecosystem of exporters

**Cons:**
- ❌ Operational overhead (monitor own infrastructure)
- ❌ Requires sizing for scale
- ❌ Retention can be expensive (storage)
- ❌ Alertmanager configuration complexity

---

### Approach 3: Datadog (SaaS)

```bash
# Deploy Datadog agent
$ helm repo add datadog https://helm.datadoghq.com
$ helm install datadog datadog/datadog \
    --set datadog.apiKey=${DD_API_KEY} \
    --set datadog.appKey=${DD_APP_KEY} \
    --set agents.enabled=true \
    --set clusterAgent.enabled=true \
    --set kubeStateMetricsEnabled=true

# Check Datadog cluster agents
$ kubectl get pods -n default | grep datadog
datadog-cluster-agent-7f9d8c9b4-xk2p9   1/1   Running
datadog-8j5k2                           1/1   Running
datadog-l9m3p                           1/1   Running

# Use Datadog CLI for queries
$ datadog metric query "avg:kubernetes.cpu.node.count{cluster:myaks}" --from 1699900000
[
  {
    "status": "ok",
    "series": [{
      "metric": "kubernetes.cpu.node.count",
      "points": [[1699900000, 5.0]],
      "scope": "cluster:myaks"
    }]
  }
]
```

**Pros:**
- ✅ Turnkey solution, zero ops
- ✅ Excellent APM (application performance monitoring)
- ✅ Built-in log management
- ✅ Smart alerts and ML-powered insights
- ✅ Cross-cloud and hybrid support

**Cons:**
- ❌ Expensive at scale ($15-$45 per host/month)
- ❌ Vendor lock-in
- ❌ Can be overkill for simple needs

---

### 🏆 RECOMMENDATION: Hybrid Approach

**Our Standard Monitoring Stack:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    MONITORING ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────────────┐ │
│  │   Azure     │      │ Prometheus  │      │      Logs           │ │
│  │   Monitor   │      │   + Grafana │      │      (Loki/S3)      │ │
│  │             │      │             │      │                     │ │
│  │ • AKS health│      │ • App metrics│     │ • Application logs  │ │
│  │ • Costs    │      │ • Custom     │      │ • Audit logs        │ │
│  │ • Native   │      │   metrics    │      │ • Security events   │ │
│  └─────────────┘      └─────────────┘      └─────────────────────┘ │
│         │                   │                      │              │
│         └───────────────────┴──────────────────────┘              │
│                           │                                        │
│                    ┌──────▼──────┐                                 │
│                    │  Alertmanager │                                │
│                    │   + PagerDuty │                                │
│                    └─────────────┘                                 │
└─────────────────────────────────────────────────────────────────────┘
```

**Cost-Benefit Analysis:**

| Solution | Monthly Cost (5-node cluster) | Best For |
|----------|-------------------------------|----------|
| Azure Monitor | ~$50-150 | Azure-only clients with budget constraints |
| Prometheus + Grafana | ~$200-400 (infra) | Clients needing customization |
| Datadog | ~$500-1500 | Enterprise with full APM needs |
| **Hybrid (Azure + Prometheus)** | ~$100-250 | **Our standard recommendation** |

**Why Hybrid is BEST:**

1. **Azure Monitor:** Infrastructure metrics, cost tracking, Azure-native integration (free tier generous)
2. **Prometheus + Grafana:** Application metrics, custom dashboards, better for microservices
3. **Grafana Cloud (free tier):** Host Grafana externally, $0 for up to 10k metrics

```yaml
# Our standard monitoring configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: monitoring-config
  labels:
    app: monitoring
data:
  recording_rules.yaml: |
    groups:
      - name: app_metrics
        interval: 30s
        rules:
          - record: job:http_requests_total:rate5m
            expr: sum(rate(http_requests_total[5m])) by (job, status)
          - record: job:response_time_p99:rate5m
            expr: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))
---
# Alert configuration
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: critical-alerts
spec:
  groups:
    - name: availability
      rules:
        - alert: PodNotReady
          expr: kube_pod_status_phase{phase=~"Pending|Unknown"} > 0
          for: 5m
          labels:
            severity: critical
            team: "{{ $labels.team }}"
          annotations:
            summary: "Pod {{ $labels.namespace }}/{{ $labels.pod }} not ready"
            description: "Pod has been in non-ready state for 5 minutes"
        - alert: HighMemoryUsage
          expr: container_memory_working_set_bytes / container_spec_memory_limit_bytes > 0.9
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Memory usage above 90% on {{ $labels.pod }}"
```

---

# 6. CI/CD ARCHITECTURE PATTERNS

## Scenario: Client Has 20 Developers. Design CI/CD.

**Question:** Multiple teams working on microservices. Should you use monorepo or polyrepo? Centralized or federated pipelines?

### Approach 1: Monorepo with Centralized Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                     MONOREPO                                │
│                                                             │
│  /mono-repo                                                 │
│  ├── apps/                                                  │
│  │   ├── api-gateway/                                       │
│  │   ├── user-service/                                      │
│  │   ├── payment-service/                                   │
│  │   └── notification-service/                              │
│  ├── packages/                                              │
│  │   ├── shared-utils/                                      │
│  │   └── ui-components/                                     │
│  ├── infra/                                                 │
│  │   └── terraform/                                         │
│  └── .github/workflows/                                     │
│      └── ci.yml (single pipeline for all)                   │
│                                                             │
│  Pipeline Triggers: Every push to any branch                │
│  Build Time: ~15-20 minutes (full rebuild)                  │
└─────────────────────────────────────────────────────────────┘
```

```yaml
# .github/workflows/ci.yml
name: Monorepo CI
on: [push, pull_request]
jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      services: ${{ steps.changes.outputs.services }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v2
        id: changes
        with:
          filters: |
            api-gateway:
              - 'apps/api-gateway/**'
            user-service:
              - 'apps/user-service/**'
            payment-service:
              - 'apps/payment-service/**'
            shared-utils:
              - 'packages/shared-utils/**'

  build-and-test:
    needs: detect-changes
    strategy:
      matrix:
        service: ${{ fromJSON(needs.detect-changes.outputs.services) }}
    steps:
      - uses: actions/checkout@v4
      - name: Build ${{ matrix.service }}
        run: cd apps/${{ matrix.service }} && npm ci && npm test
```

**Pros:**
- ✅ Shared tooling and standards
- ✅ Easy refactoring across services
- ✅ Single source of truth
- ✅ Consistent CI/CD for all teams

**Cons:**
- ❌ Complex merge conflicts
- ❌ Slower builds (need to detect changes)
- ❌ All-or-nothing deployments
- ❌ Teams may step on each other

---

### Approach 2: Polyrepo with Federated Pipelines

```
┌──────────────────┬──────────────────┬──────────────────┐
│  api-gateway     │   user-service   │ payment-service  │
│  (own repo)      │   (own repo)     │ (own repo)       │
├──────────────────┼──────────────────┼──────────────────┤
│  .github/        │  .github/        │  .github/        │
│    workflows/    │    workflows/    │    workflows/    │
│    ci.yml        │    ci.yml        │    ci.yml        │
├──────────────────┼──────────────────┼──────────────────┤
│  5 developers    │  3 developers    │  4 developers    │
│  Owner: Team A   │  Owner: Team B   │  Owner: Team C   │
└──────────────────┴──────────────────┴──────────────────┘
         │                │                │
         └────────────────┼────────────────┘
                          │
              ┌───────────▼───────────┐
              │    Shared Pipeline    │
              │    Templates (GitHub) │
              │    - Build Template   │
              │    - Deploy Template  │
              │    - Security Scan    │
              └───────────────────────┘
```

```yaml
# .github/workflows/reusable.yml (in shared-template repo)
name: Reusable Service Pipeline
on:
  workflow_call:
    inputs:
      service_name:
        required: true
        type: string
      environment:
        required: true
        type: string
    secrets:
      AZURE_CREDENTIALS:
        required: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build
        run: |
          echo "Building ${{ inputs.service_name }}"
          docker build -t ${{ inputs.service_name }}:${{ github.sha }} .
      
  security-scan:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: secureFOO/barista-action@v1
        with:
          image: ${{ inputs.service_name }}:${{ github.sha }}

  deploy:
    needs: [build, security-scan]
    environment: ${{ inputs.environment }}
    runs-on: ubuntu-latest
    steps:
      - uses: azure/login@v1
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}
      - name: Deploy to AKS
        run: |
          kubectl set image deployment/${{ inputs.service_name }} \
            app=${{ inputs.service_name }}:${{ github.sha }}
```

**Pros:**
- ✅ Teams work independently
- ✅ Faster CI (smaller scope)
- ✅ Clear ownership
- ✅ Can use different tech stacks per repo

**Cons:**
- ❌ Harder to share code
- ❌ Inconsistent standards (without governance)
- ❌ Duplicated CI configurations
- ❌ Cross-repo changes are painful

---

### Approach 3: Hybrid (Best of Both)

```
┌─────────────────────────────────────────────────────────────┐
│                    HYBRID APPROACH                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              PLATFORM TEAM (Shared)                  │   │
│  │  • Shared workflow templates (GitHub Enterprise)     │   │
│  │  • Infrastructure modules (Terraform)                │   │
│  │  • Shared libraries (npm/pip packages)               │   │
│  │  • Security policies (mandatory scans)               │   │
│  │  • Pipeline templates (reusable workflows)           │   │
│  └──────────────────────────────────────────────────────┘   │
│                              │                              │
│         ┌────────────────────┼────────────────────┐        │
│         ▼                    ▼                    ▼        │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    │
│  │  Team A     │    │  Team B     │    │  Team C     │    │
│  │  api-gateway│    │  user-svc   │    │  payment-svc│    │
│  │  (Own Repo) │    │  (Own Repo) │    │  (Own Repo) │    │
│  │             │    │             │    │             │    │
│  │ Uses shared │    │ Uses shared │    │ Uses shared │    │
│  │ pipeline    │    │ pipeline    │    │ pipeline    │    │
│  │ templates   │    │ templates   │    │ templates   │    │
│  └─────────────┘    └─────────────┘    └─────────────┘    │
│                                                             │
│  Benefits:                                                  │
│  ✅ Teams work independently                                │
│  ✅ Consistent standards (via templates)                    │
│  ✅ Easy cross-repo refactoring (via shared libs)           │
│  ✅ Clear ownership + governance                            │
└─────────────────────────────────────────────────────────────┘
```

**Pros:**
- ✅ Best of both worlds
- ✅ Platform team provides guardrails
- ✅ Teams have autonomy within standards
- ✅ Scales well with organization growth

**Cons:**
- ❌ Requires platform team investment
- ❌ Initial setup takes time

---

### 🏆 RECOMMENDATION: Hybrid with GitOps

**For Service-Based Companies:**

| Client Size | Recommended Approach | Reasoning |
|-------------|---------------------|-----------|
| Small (<5 devs) | Monorepo | Simpler, faster setup |
| Medium (5-15 devs) | Polyrepo + Shared Templates | Clear ownership, scales |
| Large (15+ devs) | **Hybrid** | Best balance of autonomy and standards |

**Our Standard Implementation:**

```yaml
# Shared pipeline template (internal GitHub organization)
# .github/workflows/service-template.yml
name: Service Pipeline Template
on:
  workflow_call:
    inputs:
      service_name:
        type: string
      build_command:
        type: string
        default: "npm ci && npm run build"
      test_command:
        type: string
        default: "npm test"
    secrets:
      AZURE_CREDENTIALS:
        required: true
      SONAR_TOKEN:
        required: true

jobs:
  quality-checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: SonarCloud Scan
        uses: SonarSource/sonarcloud-github-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
      - name: Run Tests
        run: ${{ inputs.test_command }}

  build-push:
    needs: quality-checks
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}
    steps:
      - uses: actions/checkout@v4
      - name: Build and Push
        run: |
          docker build -t ${{ inputs.service_name }}:${{ github.sha }} .
          echo "${{ secrets.REGISTRY_TOKEN }}" | docker login -u _ --password-stdin
          docker push ${{ inputs.service_name }}:${{ github.sha }}

  deploy-staging:
    needs: build-push
    environment: staging
    runs-on: ubuntu-latest
    steps:
      - uses: azure/login@v1
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}
      - name: Deploy via Helm
        run: |
          helm upgrade --install ${{ inputs.service_name }} ./charts/${{ inputs.service_name }} \
            --set image.tag=${{ github.sha }} \
            --namespace staging
```

**Consumer repo uses template:**

```yaml
# .github/workflows/ci.yml in user-service repo
name: CI
on: [push, pull_request]

jobs:
  pipeline:
    uses: my-org/pipeline-templates/.github/workflows/service-template.yml@main
    with:
      service_name: user-service
      build_command: npm ci && npm run build
      test_command: npm test
    secrets:
      AZURE_CREDENTIALS: ${{ secrets.AZURE_CREDENTIALS }}
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

**Why Hybrid is BEST for Service Companies:**

1. **Onboarding new clients:** We can quickly provision new service pipelines from templates
2. **Knowledge transfer:** Consistent patterns across all client projects
3. **Security compliance:** Mandatory scans in template, no way for teams to skip them
4. **Scalability:** Add new clients/teams without reinventing CI/CD
5. **Audit readiness:** Standardized pipelines make compliance reporting easy

---

# 7. KUBERNETES NETWORKING

## Scenario: Choosing CNI Plugin for Multi-Client Clusters

**Question:** Client needs to deploy Kubernetes across multiple environments (Azure, on-prem). Which CNI should you choose?

### Comparison Chart

```
┌────────────────────────────────────────────────────────────────────────┐
│                    CNI PLUGIN COMPARISON                               │
├──────────────┬────────────┬────────────┬────────────┬─────────────────┤
│ Feature      │ Calico     │ Cilium     │ Flannel    │ Azure CNI       │
├──────────────┼────────────┼────────────┼────────────┼─────────────────┤
│ Performance  │ ★★★★☆     │ ★★★★★     │ ★★★☆☆     │ ★★★★☆           │
│ Security     │ ★★★★★     │ ★★★★★     │ ★★☆☆☆     │ ★★★★☆           │
│ Observability│ ★★★★☆     │ ★★★★★     │ ★★☆☆☆     │ ★★★☆☆           │
│ eBPF         │ Optional   │ Native     │ No         │ No              │
│ AWS Native   │ Yes        │ Yes        │ Yes        │ Azure Only      │
│ IPv6         │ Yes        │ Yes        │ Limited    │ Yes             │
│ Setup        │ Medium     │ Complex    │ Easy       │ Easy            │
│ Support      │ Enterprise │ Enterprise │ Community  │ Managed         │
│ Multi-cloud  │ ★★★★★     │ ★★★★★     │ ★★★☆☆     │ Azure Only      │
└──────────────┴────────────┴────────────┴────────────┴─────────────────┘
```

### Approach 1: Calico (Enterprise-Grade)

```bash
# Install Calico
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml

# Check Calico status
kubectl get pods -n calico-system
NAME                                       READY   STATUS
calico-kube-controllers-6f7c4f9c78-9p2x7   1/1     Running
calico-node-7x8z2                          1/1     Running
calico-node-k9q2p                          1/1     Running

# Check BGP peers (for network policies)
calicoctl get bgpPeer -o wide
NODE   PEERIP   LEADER   SELECTOR   LAST_SENT   LAST_BCAST
node1  10.0.0.2  true     *         22s         22s

# View network policy
kubectl get networkpolicy -A
NAMESPACE   NAME              POD-SELECTOR   AGE
production  frontend-policy   app=frontend   30d
production  backend-policy    app=backend    30d

# Calico IPAM
kubectl get ippools
NAME                   CIDR             AGE
default-ipv4-ippool    192.168.0.0/16   90d
```

**Pros:**
- ✅ Mature, battle-tested in production
- ✅ Strong network policy enforcement
- ✅ BGP support for complex topologies
- ✅ Good observability with Flow Logs
- ✅ Works across clouds and on-prem

**Cons:**
- ❌ Uses iptables (not as performant as eBPF)
- ❌ Can be complex to tune for high throughput

---

### Approach 2: Cilium (eBPF-Native)

```bash
# Install Cilium
cilium install --version 1.14

# Check Cilium status
cilium status
    /¯¯\
 /¯¯\__/¯¯\    Cilium:         OK
 \__/¯¯\__/    Operator:       OK
 /¯¯\__/¯¯\    Hubble:         OK
 \__/¯¯\__/    ClusterMesh:    OK

Deployment    cilium-operator    Desired: 2, Ready: 2/2, Available: 2/2
DaemonSet     cilium             Desired: 4, Ready: 4/4, Available: 4/4

# View network policies with Hubble
cilium policy dump
[
  {
    "endpointSelector": {"matchLabels":{"app":"api"}},
    "ingress":
      - {"fromEndpoints": [{"matchLabels":{"app":"gateway"}}]}
  }
]

# Check Hubble for network flow visibility
hubble observe --from-namespace production --to-namespace production
Jan 15 10:30:00.000: 10.244.1.5:5432 -> 10.244.2.3:8080 TCP SYN
Jan 15 10:30:00.001: 10.244.2.3:8080 -> 10.244.1.5:5432 TCP SYN-ACK
```

**Pros:**
- ✅ eBPF-based (kernel-level, fastest possible)
- ✅ Built-in Hubble for network observability
- ✅ L7 network policies (HTTP, Kafka, etc.)
- ✅ Better performance under load
- ✅ Connection tracking in kernel

**Cons:**
- ❌ eBPF requires compatible kernel (4.19+)
- ❌ Steeper learning curve
- ❌ Some features require enterprise license

---

### Approach 3: Azure CNI (Cloud-Native)

```bash
# Create AKS with Azure CNI
az aks create \
    --resource-group my-rg \
    --name myaks \
    --network-plugin azure \
    --vnet-subnet-id /subscriptions/xxx/resourceGroups/my-rg/providers/Microsoft.Network/virtualNetworks/myvnet/subnets/aks \
    --dns-service-ip 10.0.0.10 \
    --service-cidr 10.0.0.0/16 \
    --enable-network-policy azure

# Check network policies
az aks show --resource-group my-rg --name myaks --query networkProfile.networkPolicy
"azure"  # Azure Network Policy Manager

# View VNet integration
kubectl get nodes -o wide
NAME                              INTERNAL-IP   EXTERNAL-IP   OS-IMAGE
aks-nodepool1-12345678-vmss000001 10.224.0.4    52.165.47.x   Ubuntu 22.04
aks-nodepool1-12345678-vmss000002 10.224.0.5    52.165.47.y   Ubuntu 22.04

# Azure integrated with VNet, NSG, routes automatically
```

**Pros:**
- ✅ Native Azure integration (no extra config)
- ✅ VNet integration out of the box
- ✅ Managed by Azure (no manual upgrades)
- ✅ Works well with other Azure services

**Cons:**
- ❌ Azure-only (can't use on-prem)
- ❌ Fewer advanced networking features
- ❌ Less observability than Calico/Cilium

---

### 🏆 RECOMMENDATION: Calico for Multi-Cloud, Cilium for Performance

**Decision Matrix:**

| Client Type | Recommended CNI | Why |
|-------------|----------------|-----|
| Azure-only, simple needs | Azure CNI | Managed, simple, zero overhead |
| Multi-cloud or hybrid | Calico | Works everywhere, mature |
| High-throughput, complex policies | Cilium | Best performance, L7 awareness |
| Enterprise with compliance | Calico + Enterprise | BGP, compliance features |

**Our Standard Implementation:**

```yaml
# For Azure clients: Use Azure CNI (simplest)
# aks.tf
resource "azurerm_kubernetes_cluster" "main" {
  name                = "aks-${var.environment}"
  location            = var.location
  resource_group_name = var.resource_group_name
  dns_prefix          = "aks-${var.environment}"
  
  network_profile {
    network_plugin     = "azure"
    load_balancer_sku  = "standard"
    network_policy     = "azure"  # Azure Network Policy
  }
}
```

```yaml
# For multi-cloud/hybrid clients: Use Calico
# calico-install.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: tigera-operator
---
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  config:
    logSeverityScreen: Info
    calicoNetwork:
      backend: bird
  # Multi-cloud support
  kubernetesProvider:aks  # or eks, gke, kubeadm
---
# Network policies (tiered)
apiVersion: projectcalico.org/v3
kind: GlobalNetworkPolicy
metadata:
  name: default-app-policy
spec:
  tier: default
  order: 100
  doNotTrack: false
  applyOnForward: true
  ingress:
    - action: Allow
      source:
        selector: app == 'gateway'
      destination:
        selector: app == 'api'
  egress:
    - action: Allow
  selector: "app in {'api', 'worker', 'scheduler'}"
```

**Why NOT One-Size-Fits-All:**

1. **Azure CNI:** Doesn't work for on-prem, so can't recommend for hybrid clients
2. **Cilium:** Kernel requirements may not be met in all environments (especially managed Kubernetes)
3. **Calico:** Best middle ground - works everywhere, enterprise features available when needed

---

# 8. ZERO-DOWNTIME DEPLOYMENT STRATEGIES

## Scenario: Deploying Major Version Upgrade Without Downtime

**Question:** Client needs to upgrade their API from v1 to v2, including database schema changes. How do you achieve zero downtime?

### Approach 1: Rolling Update with Blue-Green Database

```
┌────────────────────────────────────────────────────────────────────┐
│                     PHASE 1: Preparation                           │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  v1 (Current)              v2 (Prepared)                           │
│  ┌─────────────┐           ┌─────────────┐                         │
│  │ API v1      │           │ API v2      │                         │
│  │ (Active)    │           │ (Standby)   │                         │
│  └──────┬──────┘           └──────┬──────┘                         │
│         │                         │                                 │
│         ▼                         │                                 │
│  ┌─────────────┐                  │                                 │
│  │ DB v1       │                  │                                 │
│  │ (Active)    │                  │                                 │
│  └─────────────┘                  │                                 │
│                                                                     │
│  1. Deploy v2 API to staging                                       │
│  2. Run migration scripts on copy of production DB                 │
│  3. Test v2 with migrated data                                     │
└────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────┐
│                     PHASE 2: Cutover                               │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  v1 (Standby)              v2 (Active)                             │
│  ┌─────────────┐           ┌─────────────┐                         │
│  │ API v1      │           │ API v2      │                         │
│  │ (Rollback)  │           │ (Active)    │                         │
│  └──────┬──────┘           └──────┬──────┘                         │
│         │                         │                                 │
│         │                         ▼                                 │
│         │                   ┌─────────────┐                         │
│         │                   │ DB v2       │                         │
│         │                   │ (Migrated)  │                         │
│         │                   └─────────────┘                         │
│         │                                                         │
│  ◄── Rollback if issues                                            │
│                                                                     │
│  1. Switch traffic to v2                                           │
│  2. Monitor for 30 minutes                                         │
│  3. Decommission v1 if stable                                      │
└────────────────────────────────────────────────────────────────────┘
```

**Implementation:**

```yaml
# database-migration-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration-v2
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      containers:
      - name: migration
        image: myapp-migration:latest
        command: ["node", "migrate.js", "--version", "v2"]
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
      restartPolicy: OnFailure
---
# deployment-v2.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-v2
  annotations:
    # ArgoCD sync wave - runs after PreSync
    argocd.argoproj.io/sync-wave: "2"
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0  # Key for zero downtime!
  template:
    spec:
      containers:
      - name: api
        image: myapp:v2
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 3
          failureThreshold: 3
---
# service.yaml - traffic switch
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api
    version: v2  # Switch to v2 pods
  ports:
  - port: 80
    targetPort: 8080
```

**Database Migration Pattern:**

```javascript
// migrate.js - Safe migration script
const { Pool } = require('pg');

async function migrate() {
  const pool = new Pool({ connectionString: process.env.DATABASE_URL });
  
  console.log('Starting migration to v2...');
  
  // Step 1: Add new columns as nullable (backward compatible)
  await pool.query(`
    ALTER TABLE users 
    ADD COLUMN IF NOT EXISTS phone VARCHAR(20);
  `);
  
  // Step 2: Add new index (non-blocking)
  await pool.query(`
    CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_users_phone ON users(phone);
  `);
  
  // Step 3: Backfill data in batches
  const BATCH_SIZE = 1000;
  let offset = 0;
  
  while (true) {
    const result = await pool.query(`
      UPDATE users 
      SET phone = email  -- Example: copy email to phone for demo
      WHERE phone IS NULL
      AND id IN (
        SELECT id FROM users 
        WHERE phone IS NULL 
        LIMIT $1
      )
    `, [BATCH_SIZE]);
    
    if (result.rowCount === 0) break;
    offset += result.rowCount;
    console.log(`Migrated ${offset} rows...`);
    await new Promise(r => setTimeout(r, 100));  // Brief pause
  }
  
  // Step 4: Make column NOT NULL
  await pool.query(`
    ALTER TABLE users ALTER COLUMN phone SET NOT NULL;
  `);
  
  console.log('Migration complete!');
  await pool.end();
}

migrate().catch(e => {
  console.error('Migration failed:', e);
  process.exit(1);
});
```

---

### Approach 2: Feature Flags + Canary Release

```
┌────────────────────────────────────────────────────────────────────┐
│                     CANARY DEPLOYMENT                              │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│    100% traffic                             Canary (10%)           │
│         │                                       │                   │
│         ▼                                       ▼                   │
│    ┌─────────┐                             ┌─────────┐             │
│    │ API v1  │                             │ API v2  │             │
│    │ (stable)│                             │ (new)   │             │
│    └─────────┘                             └─────────┘             │
│         │                                       │                   │
│         └───────────────────┬───────────────────┘                   │
│                             │                                       │
│                             ▼                                       │
│                      ┌─────────────┐                               │
│                      │   Router    │                               │
│                      │  (Istio)    │                               │
│                      └─────────────┘                               │
│                                                                     │
│  Traffic Weights: v1=90%, v2=10%                                   │
│  Monitor: Error rate, latency, business metrics                    │
│  If stable: Increase to 25% → 50% → 100%                           │
└────────────────────────────────────────────────────────────────────┘
```

```yaml
# Istio VirtualService for canary
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: api
spec:
  hosts:
    - api
  http:
    - route:
        - destination:
            host: api
            subset: v1
          weight: 90
        - destination:
            host: api
            subset: v2
          weight: 10
---
# DestinationRule
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: api
spec:
  host: api
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: UPGRADE
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
```

```yaml
# Argo Rollouts for progressive delivery
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: api
spec:
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: {duration: 10m}  # Monitor for 10 minutes
        - analysis:
            templates:
              - templateName: success-rate
            args:
              - name: service-name
                value: api-canary
        - setWeight: 50
        - pause: {duration: 10m}
        - setWeight: 100
      canaryMetadata:
        labels:
          version: canary
      stableMetadata:
        labels:
          version: stable
      trafficRouting:
        istio:
          virtualService:
            name: api
          routes:
            - primary
```

---

### 🏆 RECOMMENDATION: Blue-Green + Canary Hybrid

**When to Use Each:**

| Scenario | Strategy | Why |
|----------|----------|-----|
| Database schema changes | Blue-Green | Need to migrate data, can't have two versions |
| Major version API | Canary | Test with real traffic, quick rollback |
| Hotfix production | Rolling | Fast, low risk |
| Configuration changes | No restart | Use ConfigMap updates, in-place |

**Our Standard Implementation:**

```yaml
# Blue-Green deployment with ArgoCD
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: api-blue-green
  annotations:
    # ArgoCD handles blue-green via rollout
spec:
  source:
    repoURL: https://github.com/myorg/api.git
    targetRevision: main
    path: k8s/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

```yaml
# Production Rollout with all strategies
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: api
spec:
  replicas: 5
  strategy:
    blueGreen:
      activeService: api-active
      previewService: api-preview
      autoPromotionEnabled: false  # Manual approval
      prePromotionAnalysis:
        templates:
          - templateName: success-rate
          - templateName: latency
      postPromotionAnalysis:
        templates:
          - templateName: success-rate
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: myorg/api:v2
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
```

**Why This is BEST for Service Companies:**

1. **Customer trust:** Zero downtime means no SLA violations for clients
2. **Risk mitigation:** Blue-green provides instant rollback capability
3. **Data safety:** Database migrations run before traffic switch
4. **Audit trail:** ArgoCD/Rollouts provide full deployment history
5. **Repeatable:** Same process for all clients, easy to document

---

# 9. MULTI-TENANT ARCHITECTURE

## Scenario: Platform Team Needs to Serve Multiple Clients

**Question:** You're building a SaaS platform. Each client (tenant) needs isolation. Should you use shared cluster, namespace per tenant, or separate clusters?

### Approach 1: Shared Cluster with Namespace Isolation

```
┌─────────────────────────────────────────────────────────────────────┐
│                     SHARED CLUSTER                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐     │
│  │ client-a        │  │ client-b        │  │ client-c        │     │
│  │ (namespace)     │  │ (namespace)     │  │ (namespace)     │     │
│  ├─────────────────┤  ├─────────────────┤  ├─────────────────┤     │
│  │ Deployment      │  │ Deployment      │  │ Deployment      │     │
│  │ Service         │  │ Service         │  │ Service         │     │
│  │ ConfigMap       │  │ ConfigMap       │  │ ConfigMap       │     │
│  │ RBAC            │  │ RBAC            │  │ RBAC            │     │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘     │
│         │                    │                    │                │
│         └────────────────────┼────────────────────┘                │
│                              │                                     │
│                    ┌─────────▼─────────┐                          │
│                    │ Shared Resources  │                          │
│                    │ - Cluster Autoscaler│                          │
│                    │ - CoreDNS         │                          │
│                    │ - Monitoring      │                          │
│                    └───────────────────┘                          │
└─────────────────────────────────────────────────────────────────────┘
```

**Pros:**
- ✅ Cost-efficient (share infrastructure)
- ✅ Easy management (single cluster)
- ✅ Good for small/medium tenants

**Cons:**
- ❌ Resource contention between tenants
- ❌ "Noisy neighbor" problem
- ❌ Security boundary depends on RBAC
- ❌ Cleanup complexity when tenant leaves

---

### Approach 2: Namespace per Tenant with Quota

```yaml
# Tenant namespace with quotas
apiVersion: v1
kind: Namespace
metadata:
  name: tenant-client-a
  labels:
    tenant: client-a
    environment: production
---
# ResourceQuota
apiVersion: v1
kind: ResourceQuota
metadata:
  name: tenant-quota
spec:
  hard:
    requests.cpu: "8"
    requests.memory: "16Gi"
    limits.cpu: "16"
    limits.memory: "32Gi"
    persistentvolumeclaims: "10"
    services.loadbalancers: "2"
---
# LimitRange
apiVersion: v1
kind: LimitRange
metadata:
  name: tenant-limits
spec:
  limits:
    - type: Container
      max:
        cpu: "4"
        memory: "8Gi"
      default:
        cpu: "500m"
        memory: "1Gi"
      defaultRequest:
        cpu: "100m"
        memory: "256Mi"
---
# RBAC for tenant
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: tenant-admin
  namespace: tenant-client-a
rules:
  - apiGroups: ["*"]
    resources: ["*"]
    verbs: ["*"]
---
# NetworkPolicy - isolate tenant
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: tenant-client-a
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

**Pros:**
- ✅ Better resource isolation
- ✅ Quota enforcement
- ✅ RBAC per namespace
- ✅ Network policies provide security

**Cons:**
- ❌ Shared node pool still has contention
- ❌ Can't guarantee hard isolation
- ❌ Cluster-level resources still shared

---

### Approach 3: Separate Clusters per Tenant (Hard Isolation)

```
┌─────────────────────────────────────────────────────────────────────┐
│                SEPARATE CLUSTERS PER TENANT                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐     │
│  │ Cluster-A       │  │ Cluster-B       │  │ Cluster-C       │     │
│  │ (client-a)      │  │ (client-b)      │  │ (client-c)      │     │
│  ├─────────────────┤  ├─────────────────┤  ├─────────────────┤     │
│  │ • Dedicated     │  │ • Dedicated     │  │ • Dedicated     │     │
│  │   nodes         │  │   nodes         │  │   nodes         │     │
│  │ • Dedicated     │  │ • Dedicated     │  │ • Dedicated     │     │
│  │   resources     │  │   resources     │  │   resources     │     │
│  │ • Compliance    │  │ • Compliance    │  │ • Compliance    │     │
│  │   ready         │  │   ready         │  │   ready         │     │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘     │
│         │                    │                    │                │
│         │      ┌─────────────┼─────────────┐      │                │
│         │      ▼             ▼             ▼      │                │
│         │   ┌──────────────────────────────────┐ │                │
│         │   │   Management Plane (GitOps)      │ │                │
│         │   │   - ArgoCD                       │ │                │
│         │   │   - Terraform Workspaces         │ │                │
│         │   │   - Shared Modules               │ │                │
│         │   └──────────────────────────────────┘ │                │
│         │                                          │                │
└─────────────────────────────────────────────────────────────────────┘
```

**Pros:**
- ✅ Complete isolation (compliance-friendly)
- ✅ No resource contention
- ✅ Tenant can customize their cluster
- ✅ Easy to remove tenant (delete cluster)

**Cons:**
- ❌ Expensive (each tenant pays for full cluster)
- ❌ Management complexity
- ❌ Operational overhead

---

### 🏆 RECOMMENDATION: Tiered Approach Based on Client Needs

**Decision Matrix:**

| Factor | Shared NS | Dedicated NS | Separate Cluster |
|--------|-----------|--------------|------------------|
| Cost | $ | $$ | $$$$ |
| Isolation | Low | Medium | High |
| Compliance Ready | No | Partial | Yes |
| Management | Easy | Medium | Complex |
| Best For | Internal teams | Small clients | Enterprise/regulated |

**Our Standard Implementation:**

```yaml
# Multi-tenant operator (for dedicated namespace approach)
apiVersion: tenant.example.com/v1alpha1
kind: Tenant
metadata:
  name: client-a
spec:
  namespaced: true  # Namespace per tenant
  quota:
    cpu: "8"
    memory: "16Gi"
  networkPolicy:
    enabled: true
    ingress:
      - fromSelector:
          namespaceSelector:
            matchLabels:
              tenant: client-a
  rbac:
    adminUsers:
      - user:admin@client-a.com
    viewerTeams:
      - client-a-developers
---
# Terraform for multi-tenant cluster
variable "tenants" {
  type = map(object({
    cpu_limit    = number
    memory_limit = number
    node_count   = number
  }))
  default = {
    "client-a" = { cpu_limit = 8, memory_limit = 16, node_count = 3 }
    "client-b" = { cpu_limit = 4, memory_limit = 8, node_count = 2 }
  }
}

resource "azurerm_kubernetes_cluster" "tenant" {
  for_each = var.tenants
  
  name                = "aks-${each.key}"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  dns_prefix          = each.key
  
  default_node_pool {
    name            = "tenant-${each.key}"
    node_count      = each.value.node_count
    vm_size         = "Standard_DS2_v2"
    enable_auto_scaling = true
    min_count       = each.value.node_count
    max_count       = each.value.node_count * 2
  }
  
  identity {
    type = "SystemAssigned"
  }
  
  tags = {
    Tenant = each.key
    ManagedBy = "Terraform"
  }
}
```

**Why This is BEST for Service Companies:**

1. **Scalability:** Start with shared namespaces, upgrade as clients grow
2. **Cost efficiency:** Share infrastructure for smaller clients
3. **Compliance:** Dedicated clusters for regulated industries (healthcare, finance)
4. **Handover:** Clear boundaries, easy to transfer to client
5. **Standardization:** Use same tooling across all tenant approaches

---

# 10. COST OPTIMIZATION APPROACHES

## Scenario: Client's Azure Bill is 3x Expected

**Question:** Client's monthly Azure bill is $15,000 but projected $5,000. Need to reduce costs without impacting performance.

### Approach 1: Right-Size Resources

```bash
# Analyze VM usage
$ az vm list-sizes --location eastus --output table
Name            NumberOfCores  MemoryInGB  MaxDataDisks  OSDiskSizeMB
Standard_D2s_v3      2            8              4           102400
Standard_D4s_v3      4            16             8           102400
Standard_D8s_v3      8            32            16           102400

# Check actual usage
$ az monitor metrics list \
    --resource /subscriptions/xxx/resourceGroups/my-rg/providers/Microsoft.Compute/virtualMachines/app-server \
    --metric "Percentage CPU,Network In,Network Out" \
    --interval PT1H \
    --aggregation Average

# Output shows average CPU 8% - severely over-provisioned
# Recommendation: D8s_v3 → D2s_v3 (save ~$200/month)
```

**Screenshot: Azure Cost Analysis**

```
┌─────────────────────────────────────────────────────────────────────┐
│ COST BY SERVICE - LAST 30 DAYS                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Virtual Machines ████████████████████████████████  $8,500 (57%)    │
│  Storage          ████████████████                $3,200 (21%)      │
│  Networking       ████████████                    $1,800 (12%)      │
│  AKS              ████████                        $1,200 (8%)       │
│  Other            ████                            $300 (2%)         │
│                                                                     │
│  Total: $15,000 → Target: $5,000                                     │
│                                                                      │
│  Analysis:                                                           │
│  ├─ 12 VMs over-sized (avg CPU <15%)          Save: $4,000/month   │
│  ├─ 8 TB unnecessary blob storage             Save: $160/month     │
│  ├─ Premium disks for dev environments        Save: $800/month     │
│  └─ Idle AKS nodepools (dev)                  Save: $1,200/month   │
│                                                                     │
│  Potential Savings: $6,160/month (41%)                              │
└─────────────────────────────────────────────────────────────────────┘
```

---

### Approach 2: Reserved Instances + Savings Plans

```bash
# Check current pricing model
$ az billing subscription show --subscription xxx --query billingStatus
"SActive"

# Azure Reserved VM Instances (1 year)
# Standard D8s_v3: $0.384/hour On-Demand → $0.269/hour Reserved
# Savings: 30% = ~$83/month per VM × 12 VMs = $996/month

# Azure Savings Plans (more flexible)
$ az consumption savings-plan create \
    --resource-group my-rg \
    --name compute-savings \
    --sku dedicated \
    --term P1Y \
    --billing-frequency Hourly \
    --commitment 5000 \
    --plan-option ComputeSavingsPlan

# Calculate potential savings
$ az consumption savings-plan show-resolution-details \
    --savings-plan-id /subscriptions/xxx/providers/Microsoft.Consumption/savingsPlans/xxx
```

---

### Approach 3: Autoscaling + Spot Instances

```yaml
# AKS nodepool with autoscaling + spot
apiVersion: containerservice.azure.com/v1
kind: NodePool
metadata:
  name: spotpool
spec:
  osType: Linux
  scaleSetPriority: Spot
  evictionPolicy: Delete  # or Deallocate for cheaper
  spotMaxPrice: -1  # Pay up to on-demand price
  
  # Autoscaling configuration
  enableAutoScaling: true
  minCount: 0
  maxCount: 10
  
  # Node labels for workload selection
  nodeLabels:
    node.kubernetes.io/lifecycle: spot
  
  # Taints to repel non-spot workloads
  nodeTaints:
    - "kubernetes.azure.com/scalesetpriority=spot:NoSchedule"
---
# Deployment using spot nodes
apiVersion: apps/v1
kind: Deployment
metadata:
  name: worker
spec:
  template:
    spec:
      tolerations:
        - key: "kubernetes.azure.com/scalesetpriority"
          operator: "Equal"
          value: "spot"
          effect: "NoSchedule"
      nodeSelector:
        node.kubernetes.io/lifecycle: spot
      containers:
        - name: worker
          image: myapp-worker
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "1000m"
              memory: "2Gi"
```

---

### Approach 4: Spot Instance Best Practices

```bash
# Check AKS spot pricing
$ az aks show \
    --resource-group my-rg \
    --name myaks \
    --query agentPoolProfiles[].scaleSetPriority
["Regular", "Spot"]

# Review spot eviction history
kubectl get events --field-selector reason=Evicted -A

# Graceful handling in application
# Kubernetes automatically reschedules pods when spot nodes are evicted
# Add Pod Disruption Budget for safety
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: worker-pdb
spec:
  minAvailable: "80%"
  selector:
    matchLabels:
      app: worker
```

---

### 🏆 RECOMMENDATION: Multi-Layer Optimization

**Cost Optimization Priority Matrix:**

| Action | Monthly Savings | Implementation Effort | Risk |
|--------|----------------|----------------------|------|
| Right-size VMs | $3,000-4,000 | Low | Low |
| Move to Spot (batch) | $500-1,000 | Medium | Medium |
| Reserved Instances | $800-1,200 | Low | Low |
| Delete unused resources | $500-800 | Low | Low |
| Switch to managed services | $500-1,000 | Medium | Medium |
| **Total** | **$5,300-8,000** | - | - |

**Our Implementation Plan:**

```yaml
# Phase 1: Resource Optimization (Week 1)
# - Automated VM right-sizing script
# - Remove orphaned resources
# - Convert dev environments to smaller SKUs

# Phase 2: Commitment Optimization (Week 2)
# - Purchase Reserved Instances for stable workloads
# - Move batch processing to Spot

# Phase 3: Architecture Optimization (Week 3-4)
# - Migrate to managed services (Azure Database, etc.)
# - Implement proper autoscaling
# - Enable Azure Advisor recommendations

# Cost monitoring dashboard
apiVersion: v1
kind: ConfigMap
metadata:
  name: cost-anomaly-alert
data:
  alert-rules.yaml: |
    alerts:
      - name: high-cost-spike
        condition: daily_cost > previous_30d_average * 1.2
        action: email + slack
      - name: resource-over-provisioning
        condition: avg_cpu < 20 AND resource_count > threshold
        action: suggest_right_sizing
```

**Why This Approach is BEST for Service Companies:**

1. **Quick wins:** Immediate savings in week 1, builds client confidence
2. **Sustainable:** Azure Reserved Instances lock in savings
3. **Risk mitigation:** Spot instances only for batch/non-critical workloads
4. **Monitoring:** Set up anomaly alerts to prevent future cost surprises
5. **Documentation:** Provide client with ongoing optimization playbook

**Savings Summary:**

```
Before: $15,000/month
After:
  ├─ Right-sizing:        -$4,000
  ├─ Reserved Instances:  -$1,000
  ├─ Spot for batch:      -$800
  ├─ Cleanup:             -$500
  └─ Managed services:    -$500
After: $8,200/month (45% reduction)
```

---

# 11. SECURITY SCANNING PIPELINE

## Scenario: Client Needs DevSecOps Pipeline

**Question:** Client wants to ensure all code is scanned for vulnerabilities before production. How do you integrate security into CI/CD without slowing down developers?

### Approach 1: Basic SAST with GitHub Actions

```yaml
# .github/workflows/security-scan.yml
name: Security Scans
on: [push, pull_request]

jobs:
  # 1. Dependency Scanning
  dependency-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'
      
      - name: Upload Trivy results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'
      
      - name: Fail on critical vulnerabilities
        run: |
          CRITICAL=$(grep -c '"severity": "CRITICAL"' trivy-results.sarif || echo 0)
          if [ "$CRITICAL" -gt 0 ]; then
            echo "Found $CRITICAL critical vulnerabilities!"
            exit 1
          fi

  # 2. SAST (Static Application Security Testing)
  codeql-analysis:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v4
      
      - name: Initialize CodeQL
        uses: github/codeql-action/init@v2
        with:
          languages: javascript, python
          queries: security-extended
      
      - name: Perform Analysis
        uses: github/codeql-action/analyze@v2
        with:
          category: "/language:${{ matrix.language }}"

  # 3. Secret Scanning
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: GitHub Secret Scanner
        uses: trufflesecurity/trufflehog@main
        with:
          path: ./
          base: ${{ github.event.repository.default_branch }}
          head: HEAD
```

**Screenshot: Security Scan Results**

```
┌─────────────────────────────────────────────────────────────────────┐
│ SECURITY SCAN RESULTS - PR #234                                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ✅ Dependency Scan       Passed (1 medium, 0 critical)             │
│  ❌ SAST                   Failed (3 findings)                      │
│  ✅ Secret Scan            Passed                                   │
│  ✅ Container Scan         Passed                                   │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ SAST Findings (CodeQL)                                         │ │
│  ├────────────────────────────────────────────────────────────────┤ │
│  │ [HIGH] sql-injection.js:45                                     │ │
│  │   User input not sanitized before SQL query                    │ │
│  │   Code: query = "SELECT * FROM users WHERE id = " + userId     │ │
│  │   Fix: Use parameterized queries                               │ │
│  │                                                              │ │
│  │ [MEDIUM] xss.js:89                                            │ │
│  │   User input rendered without escaping                        │ │
│  │   Code: element.innerHTML = userInput                         │ │
│  │   Fix: Use textContent or sanitize library                    │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                      │
│  ⚠️  Blocked: 3 security issues must be resolved                    │
└─────────────────────────────────────────────────────────────────────┘
```

---

### Approach 2: Container Security (Trivy + Grype)

```yaml
# Container scanning in CI
jobs:
  container-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build container
        run: |
          docker build -t myapp:${{ github.sha }} .
      
      - name: Scan with Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'myapp:${{ github.sha }}'
          format: 'table'
          exit-code: '1'  # Fail on critical
          severity: 'CRITICAL,HIGH'
      
      - name: Scan with Grype
        uses: anchore/actions/stderr@main
        with:
          image: myapp:${{ github.sha }}
          fail-build: true
          only-fixed: false
```

**Sample Trivy Output:**

```
2024-01-15 10:30:00 Scanning image: myapp:v1.2.3
2024-01-15 10:30:05 Detected OS: Debian 12
2024-01-15 10:30:15 Loaded: 142 vulnerabilities

┌─────────────────────────────────────────────────────────────────────┐
│ Total: 5 (CRITICAL: 1, HIGH: 2, MEDIUM: 2)                         │
├──────────┬───────────────┬────────────┬────────────────────────────┤
│ SEVERITY │   PACKAGE     │   VERSION  │         FIX                │
├──────────┼───────────────┼────────────┼────────────────────────────┤
│ CRITICAL │   openssl     │   3.0.0    │   Upgrade to 3.0.11+       │
│ HIGH     │   node-fetch  │   2.6.11   │   Upgrade to 2.6.12+       │
│ HIGH     │   lodash      │   4.17.20  │   Upgrade to 4.17.21+      │
│ MEDIUM   │   express     │   4.17.1   │   Upgrade to 4.18.0+       │
│ MEDIUM   │   argparse    │   1.3.0    │   Upgrade to 1.4.0+        │
└──────────┴───────────────┴────────────┴────────────────────────────┘
```

---

### Approach 3: Image Signing (Cosign + Kyverno)

```yaml
# Sign images in CI
jobs:
  sign-and-deploy:
    needs: security-scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Install Cosign
        uses: sigstore/cosign-installer@v3
      
      - name: Sign container image
        run: |
          cosign sign --yes \
            myregistry.azurecr.io/myapp:${{ github.sha }} \
            --key=azure-kv://my-key-vault/codesign-key
      
      - name: Verify signature in cluster
        # Kyverno policy enforces signed images
        kubectl apply -f - <<EOF
        apiVersion: kyverno.io/v1
        kind: ClusterPolicy
        metadata:
          name: require-signed-images
        spec:
          validationFailureAction: Enforce
          rules:
            - name: check-image
              match:
                resources:
                  kinds:
                    - Pod
              verifyImages:
                - imageReferences:
                    - "*"
                  attestors:
                    - entries:
                        - key:
                            vault: azure-kv
                            name: codesign-key
EOF
```

---

### 🏆 RECOMMENDATION: Layered Security Pipeline

**Our Standard DevSecOps Pipeline:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SECURE CI/CD PIPELINE                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Code Push ──┬── Pre-commit Hooks (lint, format)                    │
│              │         ↓                                            │
│              │   Dependency Check (npm audit, pip check)            │
│              │         ↓                                            │
│              ├── SAST (CodeQL, Semgrep)                             │
│              │         ↓                                            │
│              │   Secret Scanning (Trufflehog)                       │
│              │         ↓                                            │
│              ├── Build Container                                    │
│              │         ↓                                            │
│              │   Container Scan (Trivy)                             │
│              │         ↓                                            │
│              ├── Push to Registry                                   │
│              │         ↓                                            │
│              ├── Sign Image (Cosign)                                │
│              │         ↓                                            │
│              └── Deploy to Staging                                  │
│                         ↓                                            │
│              Security Testing (DAST in staging)                     │
│                         ↓                                            │
│              Manual Approval (if HIGH/Critical findings)            │
│                         ↓                                            │
│              Deploy to Production                                   │
│                         ↓                                            │
│              Runtime Protection (Kyverno policies)                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Why This Approach is BEST for Service Companies:**

1. **Shift-left security:** Catch vulnerabilities early when they're cheap to fix
2. **No slowdown:** Automated scans don't require human intervention
3. **Compliance ready:** Audit trail in GitHub for all security checks
4. **Client confidence:** Share pipeline template, clients can verify security
5. **Block vs warn:** Critical issues block deployment, medium issues warn

```yaml
# Our standard security configuration
# security-gate.yaml - Blocks critical issues only
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: security-gate
spec:
  validationFailureAction: Enforce
  rules:
    # Block pods from untrusted registries
    - name: trustedRegistries
      match:
        resources:
          kinds: [Pod]
      validate:
        message: "Images must come from approved registries."
        pattern:
          spec:
            containers:
              - image: "myregistry.azurecr.io/* | ghcr.io/*"
    
    # Require non-root containers
    - name: runAsNonRoot
      match:
        resources:
          kinds: [Pod]
      validate:
        message: "Containers must run as non-root."
        pattern:
          spec:
            =(securityContext):
              =(runAsNonRoot): true
    
    # Require read-only filesystem
    - name: readOnlyRootFilesystem
      match:
        resources:
          kinds: [Pod]
      validate:
        message: "Containers must use read-only root filesystem."
        pattern:
          spec:
            containers:
              - =(securityContext):
                  =(readOnlyRootFilesystem): true
```

---

# 12. GIT WORKFLOW STRATEGIES

## Scenario: Team of 15 Developers. Which Git Flow?

### Approach 1: GitFlow (Feature Branches)

```
┌─────────────────────────────────────────────────────────────────────┐
│                         GITFLOW                                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  main ──────────────────────────────────────────────►                │
│    │                                                │               │
│    ├── hotfix/urgent-fix ───────────────────────────┘                │
│    │                                                              │
│  release/1.0.0 ─────┐                                              │
│    │                │                                              │
│ develop ──────┬─────┘                                              │
│    │         │                                                      │
│    ├── feature/user-auth ──────────────────────────────────►        │
│    ├── feature/payment ──────────────────────────────────►          │
│    └── feature/api-v2 ──────────────────────────────────►           │
│                                                                      │
│  Rules:                                                             │
│  • main = production (protected)                                    │
│  • develop = integration branch                                     │
│  • feature/* = develop from, merge back                             │
│  • release/* = merge to main + develop                              │
│  • hotfix/* = merge to main + develop                               │
└─────────────────────────────────────────────────────────────────────┘
```

**Pros:**
- ✅ Clear structure, well understood
- ✅ Good for scheduled releases
- ✅ Separate hotfix workflow

**Cons:**
- ❌ Complex for continuous deployment
- ❌ Long-lived feature branches
- ❌ Merge conflicts accumulate

---

### Approach 2: Trunk-Based Development

```
┌─────────────────────────────────────────────────────────────────────┐
│                    TRUNK-BASED DEVELOPMENT                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  main ──────────────────────────────────────────────────────────►    │
│         │           │                    │                          │
│         ├── f1 ─────┤                    │ (small, fast merges)     │
│         │           │                    │                          │
│         │    ├── f2 ──┤                  │                          │
│         │    │       │                   │                          │
│         │    │   └───┘                   │                          │
│         │    │                           │                          │
│         └────┴───────────────────────────┘                          │
│                                                                      │
│  Rules:                                                             │
│  • All developers commit to main (or very short-lived branches)     │
│  • Feature flags hide incomplete features                           │
│  • < 2 day branch lifetime maximum                                  │
│  • Continuous deployment                                            │
└─────────────────────────────────────────────────────────────────────┘
```

**Pros:**
- ✅ Continuous integration
- ✅ Fewer merge conflicts
- ✅ Faster feedback loops

**Cons:**
- ❌ Requires feature flags infrastructure
- ❌ All tests must pass before commit to main
- ❌ Can be challenging for large features

---

### Approach 3: GitHub Flow (Simplified)

```
┌─────────────────────────────────────────────────────────────────────┐
│                      GITHUB FLOW                                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  main (always deployable) ────────────────────────────────────►     │
│    │                                                              │
│    ├── issue-123-bug ───────────┐                                  │
│    │                             │                                  │
│    │    PR #234                  │                                  │
│    │    ┌───────────┐            │                                  │
│    │    │ Review    │            │                                  │
│    │    │ Tests     │            │                                  │
│    │    │ Approve   │            │                                  │
│    │    └─────┬─────┘            │                                  │
│    │          │                  │                                  │
│    └──────────┴──────────────────┘                                  │
│              │                                                       │
│              ▼                                                       │
│         Merge to main ──► Deploy!                                   │
│                                                                      │
│  Best for: Continuous deployment, small teams                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

### 🏆 RECOMMENDATION: GitHub Flow for Most Teams, GitFlow for Scheduled Releases

**Decision Matrix:**

| Team Type | Recommended Flow | Why |
|-----------|-----------------|-----|
| Startup, CD-focused | GitHub Flow | Simple, fast, deploy often |
| Enterprise, scheduled releases | GitFlow | Clear release management |
| Large team, multiple products | Trunk-Based + Monorepo | Minimize conflicts |
| Small team, simple product | GitHub Flow | Less overhead |

**For Service-Based Companies:**

| Client Type | Recommended Flow | Migration Effort |
|-------------|-----------------|-----------------|
| Startup client | GitHub Flow | 1 day |
| Enterprise client | GitFlow | 2-3 days |
| Multi-team enterprise | Trunk-Based | 1 week |

**Our Standard GitHub Flow Implementation:**

```yaml
# .github/workflows/pull-request.yml
name: PR Workflow
on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  quality-gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Run tests
        run: npm ci && npm test
      
      - name: Lint and format check
        run: npm run lint
      
      - name: Check branch naming
        run: |
          BRANCH_NAME=${{ github.head_ref }}
          if ! [[ "$BRANCH_NAME" =~ ^(feature|bugfix|hotfix|chore)/[a-z0-9-]+$ ]]; then
            echo "Branch name must follow pattern: feature/description"
            exit 1
          fi

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Dependency check
        run: npm audit --audit-level=critical
      
      - name: Secret scan
        uses: trufflesecurity/trufflehog@main
        with:
          path: ./
          base: ${{ github.base_ref }}
          head: HEAD

  # Required checks for merge
  # Configure in branch protection rules:
  # - quality-gate must pass
  # - security-scan must pass
  # - At least 1 reviewer approval
  # - No unresolved conversations
```

```bash
# Branch protection rules (enforce via CLI or Terraform)
$ gh api repos/:owner/:repo/branches/main/protection \
  --method PUT \
  -f required_status_checks='{"strict": true, "contexts": ["quality-gate", "security-scan"]}' \
  -f enforce_admins=true \
  -f required_pull_request_reviews='{"required_approving_review_count": 1}'
```

**Why GitHub Flow is BEST for Service Companies:**

1. **Low friction:** Developers can start working immediately
2. **Quick onboarding:** New client team members understand it in 5 minutes
3. **CI/CD friendly:** No complex branching semantics
4. **Documentation:** GitHub's PR reviews serve as documentation
5. **Audit trail:** Every change has a PR with review history

---

# 13. LOGGING ARCHITECTURE

## Scenario: Client Has 20 Microservices. Need Centralized Logging.

### Approach 1: EFK Stack (Elasticsearch, Fluentd, Kibana)

```
┌─────────────────────────────────────────────────────────────────────┐
│                    EFK ARCHITECTURE                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐                             │
│  │ Service │  │ Service │  │ Service │    Kubernetes Pods          │
│  │    A    │  │    B    │  │    C    │                             │
│  └────┬────┘  └────┬────┘  └────┬────┘                             │
│       │            │            │                                   │
│       └────────────┼────────────┘                                   │
│                    │                                                │
│            ┌───────▼────────┐                                       │
│            │   Fluentd      │  DaemonSet on every node              │
│            │   (log agent)  │                                       │
│            └───────┬────────┘                                       │
│                    │                                                │
│                    ▼                                                │
│            ┌───────────────┐                                        │
│            │ Elasticsearch │  Cluster (3+ nodes)                    │
│            │               │                                        │
│            └───────┬───────┘                                        │
│                    │                                                │
│                    ▼                                                │
│            ┌───────────────┐                                        │
│            │    Kibana     │  Visualization & Search                │
│            └───────────────┘                                        │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

```bash
# Deploy EFK via Helm
helm install efk bitnami/elasticsearch \
  --namespace logging \
  --set master.persistence.size=50Gi \
  --set data.persistence.size=100Gi

# Fluentd DaemonSet config
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluentd-config
data:
  fluent.conf: |
    <source>
      @type tail
      path /var/log/containers/*.log
      pos_file /var/log/fluentd-containers.log.pos
      tag kubernetes.*
      @type parser
      @id kubernetes_parser
      reserve_time true
      time_format %Y-%m-%dT%H:%M:%S.%NZ
    </source>
    
    <filter kubernetes.**>
      @type kubernetes_metadata
      @id kubernetes_metadata
    </filter>
    
    <match kubernetes.**>
      @type elasticsearch
      host elasticsearch-master.logging.svc
      port 9200
      logstash_format true
      logstash_prefix kubernetes
      include_tag_key true
    </match>
```

---

### Approach 2: Loki + Promtail + Grafana (Cost-Effective)

```
┌─────────────────────────────────────────────────────────────────────┐
│                    LOKI ARCHITECTURE                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Promtail (on each node)                                            │
│  ┌────────────────────────────────────────┐                        │
│  │ # Labels (Kubernetes metadata)          │                        │
│  │ job=service-a                           │                        │
│  │ namespace=production                    │                        │
│  │ pod=api-server-123                      │                        │
│  │                                         │                        │
│  │ # Log content (stored in object store)  │                        │
│  │ 2024-01-15 10:30:00 INFO Processing...  │                        │
│  │ 2024-01-15 10:30:01 ERROR Connection... │                        │
│  └────────────────────────────────────────┘                        │
│                      │                                               │
│                      ▼                                               │
│              ┌───────────────┐                                       │
│              │    Loki       │                                       │
│              │  (Index)      │   Only indexes labels, NOT content   │
│              └───────┬───────┘                                       │
│                      │                                               │
│                      ▼                                               │
│              ┌───────────────┐                                       │
│              │ Object Store  │  S3 / GCS / Azure Blob               │
│              │ (Cheap!)      │  Store actual log content            │
│              └───────────────┘                                       │
│                                                                      │
│  Total Cost: ~$50/month vs $500/month for Elasticsearch             │
└─────────────────────────────────────────────────────────────────────┘
```

```bash
# Deploy Loki via Helm
helm install loki grafana/loki \
  --namespace logging \
  --set config.storage_config.aws.bucketnames=loki-storage \
  --set persistence.enabled=true \
  --set persistence.size=10Gi

# Promtail configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: promtail-config
data:
  promtail.yaml: |
    server:
      http_listen_port: 3101
    
    client:
      url: http://loki-gateway.logging.svc:3100/loki/api/v1/push
    
    positions:
      filename: /run/promtail/positions.yaml
    
    scrape_configs:
      - job_name: kubernetes
        pipeline_stages:
          - docker: {}
        kubernetes_sd_configs:
          - role: pod
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_name]
            target_label: pod
          - source_labels: [__meta_kubernetes_namespace]
            target_label: namespace
          - action: labelmap
            regex: __meta_kubernetes_pod_label_(.+)
```

---

### Approach 3: Azure Monitor (Native)

```bash
# Enable Container Insights
az aks enable-addons \
    --resource-group my-rg \
    --name myaks \
    --addons monitoring

# Query logs via CLI
az monitor log-analytics query \
    --workspace myworkspace \
    --analytics-query 'KubePodInventory | where Namespace == "production" | take 50'

# Or via Azure Data Explorer (ADX) for advanced queries
KubePodInventory
| where Namespace == "production"
| where TimeGenerated > ago(1h)
| summarize count() by Pod, bin(TimeGenerated, 5m)
| render timechart
```

**Sample Azure Monitor Query Output:**

```
┌─────────────────────────────────────────────────────────────────────┐
│ LOG QUERY RESULTS                                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│ ContainerLog                                                        │
│ | where TimeGenerated > ago(1h)                                     │
│ | where Namespace == "production"                                   │
│ | where LogEntry contains "ERROR"                                   │
│ | project TimeGenerated, PodName, LogEntry                          │
│                                                                      │
│ ┌────────────────────────────────────────────────────────────────┐  │
│ │ TimeGenerated          │ PodName          │ LogEntry           │  │
│ ├────────────────────────────────────────────────────────────────┤  │
│ │ 2024-01-15 10:30:00    │ api-server-123   │ ERROR: DB timeout  │  │
│ │ 2024-01-15 10:31:15    │ worker-456       │ ERROR: Invalid JWT │  │
│ │ 2024-01-15 10:32:00    │ api-server-789   │ ERROR: 503 Service │  │
│ └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│ Total: 47 errors in last hour                                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

### 🏆 RECOMMENDATION: Loki for Most, Azure Monitor for Azure Clients

**Cost Comparison (per month, 20 microservices):**

| Solution | Storage Cost | Infrastructure Cost | Total |
|----------|-------------|---------------------|-------|
| Elasticsearch | $200 (100GB) | $400 (3 nodes) | $600 |
| Loki + S3 | $20 (100GB) | $30 (Loki single) | $50 |
| Azure Monitor | $0 (50GB free) | Included | $50-100 |

**Our Standard Implementation:**

```yaml
# Loki + Promtail for Kubernetes
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: logging
  namespace: argocd
spec:
  destination:
    server: https://kubernetes.default.svc
    namespace: logging
  source:
    chart: loki
    repoURL: https://grafana.github.io/helm-charts
    targetRevision: 5.0.0
    helm:
      values: |
        config:
          schema_config:
            configs:
              - from: 2024-01-01
                store: boltdb-shipper
                object_store: aws
                schema: v11
                index:
                  prefix: loki_
          storage_config:
            aws:
              bucketnames: loki-storage-${CLIENT}
              region: eastus
              s3forcepathstyle: false
        
        persistence:
          enabled: true
          size: 10Gi
        
        # For Azure clients, use Azure Blob instead
        # azure:
        #   accountName: lokistorage
        #   containerName: loki
```

**Grafana Dashboard for Client:**

```json
{
  "dashboard": {
    "title": "Application Logs - ${CLIENT}",
    "panels": [
      {
        "title": "Error Rate by Service",
        "type": "timeseries",
        "targets": [
          {
            "expr": "sum(rate({namespace=\"production\"} |~ \"ERROR\" [5m])) by (pod)",
            "legendFormat": "{{pod}}"
          }
        ]
      },
      {
        "title": "Recent Errors",
        "type": "logs",
        "targets": [
          {
            "expr": "{namespace=\"production\"} |~ \"ERROR\" | json"
          }
        ]
      }
    ]
  }
}
```

**Why Loki is BEST for Service Companies:**

1. **Cost efficiency:** 10x cheaper than Elasticsearch
2. **Scalability:** Handles 100+ microservices without issues
3. **Azure native:** Loki can use Azure Blob for storage
4. **Grafana integration:** Same tool as metrics (unified observability)
5. **Client handover:** Simple to explain, clients can self-service

---

# 14. SERVICE MESH DECISIONS

## Scenario: Client Has 15 Microservices. Need Service-to-Service Communication Security.

### Approach 1: No Service Mesh (Baseline)

```yaml
# Standard Kubernetes networking (no mesh)
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 8080
---
# NetworkPolicy (basic)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-netpolicy
spec:
  podSelector:
    matchLabels:
      app: api
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: gateway
      ports:
        - protocol: TCP
          port: 8080
```

**Pros:**
- ✅ Simple, no extra complexity
- ✅ Lower resource overhead
- ✅ Easy to debug

**Cons:**
- ❌ No mTLS by default
- ❌ Limited observability
- ❌ No traffic management features

---

### Approach 2: Istio (Full-Featured Mesh)

```bash
# Install Istio
istioctl install --set profile=default

# Check mesh status
istioctl proxy-status
NAME                                                       CDS        LDS        EDS        RDS        GRPC
api-service-7f4d9b5c8-xk2p9.default     CLUSTER_SCOPE  SYNCED     SYNCED     SYNCED     SYNCED     OK
gateway-6d9f8c7b9-zl3m4.default          CLUSTER_SCOPE  SYNCED     SYNCED     SYNCED     SYNCED     OK

# Check mTLS status
istioctl authz show api-service-7f4d9b5c8-xk2p9
POLICY | SOURCE | DESTINATION | PERMISSION | STATUS
---
```

**Istio Features:**

```yaml
# mTLS enabled automatically
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
spec:
  mtls:
    mode: STRICT

---
# Traffic management
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: api-route
spec:
  hosts:
    - api-service
  http:
    - route:
        - destination:
            host: api-service
            subset: v1
          weight: 90
        - destination:
            host: api-service
            subset: v2
          weight: 10
      retries:
        attempts: 3
        perTryTimeout: 2s
      timeout: 10s

---
# Observability (auto-injected sidecars)
apiVersion: monitoring.istio.io/v1alpha1
kind: Telemetry
metadata:
  name: mesh-defaults
spec:
  tracing:
    - providers:
        - jaeger
      randomSamplingPercentage: 10
```

---

### Approach 3: Linkerd (Lightweight, Simple)

```bash
# Install Linkerd
linkerd install | kubectl apply -f -

# Check Linkerd status
linkerd check
linkerd identity
--------------------
Destination found: api-service.default.svc.cluster.local
  Linkerd identity: linkerd-ca (unchanged)
  Trust anchor: test-anchor (unchanged)
  
# Verify mTLS
linkerd viz authz show -n production
```

**Linkerd vs Istio Comparison:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SERVICE MESH COMPARISON                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Feature              │ Linkerd    │ Istio                           │
│  ─────────────────────┼────────────┼─────────────                    │
│  Installation         │ Simple     │ Complex                         │
│  Resource Overhead    │ Low        │ Medium                          │
│  mTLS                 │ Automatic  │ Automatic                       │
│  Traffic Management   │ Basic      │ Advanced                        │
│  Observability        │ Built-in   │ Requires add-ons                │
│  Learning Curve       │ Low        │ High                            │
│  Production Ready     │ Yes        │ Yes                             │
│  Enterprise Support   │ Buoyant    │ Solo/Istio Foundation           │
│  CNCF Graduated       │ Yes        │ Yes                             │
│                                                                      │
│  Best For:            │            │                                │
│  • Simple mTLS        │ ★★★★★      │ ★★★☆☆                          │
│  • Advanced routing   │ ★★☆☆☆      │ ★★★★★                          │
│  • Low overhead       │ ★★★★★      │ ★★★☆☆                          │
│  • Team with K8s      │ ★★★☆☆      │ ★★★★☆                          │
│    experience         │            │                                │
└─────────────────────────────────────────────────────────────────────┘
```

---

### 🏆 RECOMMENDATION: Linkerd for Most, Istio for Complex Requirements

**Decision Matrix:**

| Requirement | Recommendation |
|-------------|---------------|
| mTLS only | No mesh (NetworkPolicy + cert-manager) |
| Basic observability | Linkerd |
| Advanced routing/canary | Istio |
| Low resource overhead | Linkerd |
| Complex enterprise needs | Istio |
| Azure integration | Istio + Azure Service Mesh |

**Our Standard Implementation:**

```yaml
# For clients needing mTLS + basic observability:
# Use cert-manager with NetworkPolicy (no mesh!)

# cert-manager for mTLS
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: vault-issuer
spec:
  vault:
    path: pki_int/issue/<role>
    server: https://vault.internal:8200

# mTLS with cert-manager
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-internal
spec:
  podSelector:
    matchLabels:
      secured: "true"
  ingress:
    - from:
        - podSelector:
            matchLabels:
              secured: "true"
  egress:
    - to:
        - podSelector:
            matchLabels:
              secured: "true"
```

```yaml
# For clients needing advanced features (canary, observability):
# Use Linkerd (simpler than Istio)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  template:
    metadata:
      labels:
        app: api
        linkerd.io/inject: "enabled"  # Auto-inject sidecar
    spec:
      containers:
        - name: api
          image: myapp:v1
---
# Canary traffic split
apiVersion: split.smi-spec.io/v1alpha3
kind: TrafficSplit
metadata:
  name: api-split
spec:
  service: api
  backends:
    - service: api-v1
      weight: 90
    - service: api-v2
      weight: 10
```

**Why NOT Always Use Service Mesh:**

1. **Cost:** Adds 20-40% resource overhead
2. **Complexity:** Debugging becomes harder (more components)
3. **Overkill:** Many clients don't need advanced features
4. **Migration:** Hard to add/remove without disruption

**When to Add Service Mesh:**

- ✅ When compliance requires mTLS
- ✅ When advanced canary deployments needed
- ✅ When service-to-service observability is critical
- ✅ When traffic management features save time

---

# 15. DISASTER RECOVERY PLANNING

## Scenario: Primary Region is Down. How to Recover?

### Approach 1: Backup/Restore (RPO: 24h, RTO: 4h)

```bash
# Backup Kubernetes etcd
ETCD_PODS=$(kubectl get pods -n kube-system -l component=etcd -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n kube-system $ETCD_PODS -- sh -c \
  'etcdctl --endpoints=https://127.0.0.1:2379 \
   --cert=/etc/kubernetes/pki/etcd/server.crt \
   --key=/etc/kubernetes/pki/etcd/server.key \
   --cacert=/etc/kubernetes/pki/etcd/ca.crt \
   snapshot save /backup/etcd-$(date +%Y%m%d-%H%M%S).db'

# Copy backup to异地 storage
az storage blob upload \
  --account-name backupstorage \
  --container-name etcd \
  --file etcd-snapshot.db \
  --name etcd-backup-$(date +%Y%m%d).db

# Application backups
kubectl exec -n production deployment/postgres -- \
  pg_dump -U admin -d mydb > /backups/dump-$(date +%Y%m%d).sql

# Upload to blob storage
az storage blob upload \
  --account-name backupstorage \
  --container-name postgres \
  --file dump.sql \
  --name mydb-$(date +%Y%m%d).sql
```

**Recovery Process:**

```bash
# 1. Create new cluster in DR region
az aks create \
  --resource-group dr-rg \
  --name aks-dr \
  --location westus2

# 2. Restore etcd
kubectl exec -n kube-system $ETCD_PODS -- sh -c \
  'etcdctl snapshot restore /backup/etcd-backup.db \
   --data-dir=/var/lib/etcd/restore'

# 3. Restore applications
kubectl apply -f manifests/  # From GitOps
helm install myapp ./charts/myapp -n production

# 4. Restore database
kubectl exec -n production deployment/postgres -- \
  psql -U admin -d mydb < /backups/dump.sql

# 5. Update DNS
az network dns record-set a update \
  --resource-group my-rg \
  --zone mydomain.com \
  --name app \
  --target-resource /subscriptions/xxx/resourceGroups/dr-rg/providers/Microsoft.Network/lb/aks-dr-lb
```

---

### Approach 2: Active-Active (RPO: 0, RTO: minutes)

```
┌─────────────────────────────────────────────────────────────────────┐
│                    ACTIVE-ACTIVE ARCHITECTURE                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────────────────┐    ┌─────────────────────────┐        │
│  │   EAST US (Primary)     │    │   WEST US (Secondary)   │        │
│  │   ┌─────────────────┐   │    │   ┌─────────────────┐   │        │
│  │   │ AKS Cluster     │   │◄──►│   │ AKS Cluster     │   │        │
│  │   │                 │   │    │   │                 │   │        │
│  │   │ - API Gateway   │   │    │   │ - API Gateway   │   │        │
│  │   │ - Services      │   │    │   │ - Services      │   │        │
│  │   │ - Databases     │   │    │   │ - Databases     │   │        │
│  │   └─────────────────┘   │    │   └─────────────────┘   │        │
│  │           │             │    │           │             │        │
│  │           ▼             │    │           ▼             │        │
│  │   ┌─────────────────┐   │    │   ┌─────────────────┐   │        │
│  │   │ PostgreSQL      │   │    │   │ PostgreSQL      │   │        │
│  │   │ (Primary)       │◄──┼────┼──►│ (Standby)       │   │        │
│  │   └─────────────────┘   │    │   └─────────────────┘   │        │
│  └─────────────────────────┘    └─────────────────────────┘        │
│              │                             │                        │
│              └──────────┬──────────────────┘                        │
│                         ▼                                           │
│              ┌─────────────────────┐                                │
│              │   Global Traffic    │                                │
│              │   Manager (Azure)   │                                │
│              │                     │                                │
│              │   - Health checks   │                                │
│              │   - Geo-routing     │                                │
│              │   - Failover        │                                │
│              └─────────────────────┘                                │
│                                                                      │
│  Traffic: 80% East US, 20% West US                                  │
│  On failure: Automatic switch to West US                            │
└─────────────────────────────────────────────────────────────────────┘
```

```yaml
# Azure Traffic Manager
resource "azurerm_traffic_manager_profile" "main" {
  name                   = "app-traffic-manager"
  resource_group_name    = azurerm_resource_group.main.name
  traffic_routing_method = "Weighted"
  
  dns_config {
    ttl           = 30
    relative_name = "myapp"
  }
  
  monitor_config {
    protocol = "https"
    port     = 443
    path     = "/health"
    interval = 10
    timeout  = 5
    tolerated_failures = 3
  }
}

# Endpoint for primary region
resource "azurerm_traffic_manager_azure_endpoint" "primary" {
  name                = "eastus"
  profile_id          = azurerm_traffic_manager_profile.main.id
  weight              = 80
  target_resource_id  = azurerm_public_ip.east.id
  endpoint_status     = "Enabled"
}

# Endpoint for DR region
resource "azurerm_traffic_manager_azure_endpoint" "secondary" {
  name                = "westus"
  profile_id          = azurerm_traffic_manager_profile.main.id
  weight              = 20
  target_resource_id  = azurerm_public_ip.west.id
  endpoint_status     = "Enabled"
}
```

---

### Approach 3: Pilot Light (RTO: 1h, RPO: 1h)

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PILOT LIGHT ARCHITECTURE                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  PRIMARY (East US)           DR (West US)                           │
│  ┌──────────────────┐       ┌──────────────────┐                   │
│  │ Fully Active     │       │ Minimal Resources │                   │
│  │                  │       │                  │                   │
│  │ ✓ Full AKS       │       │ - Smaller AKS     │                   │
│  │ ✓ All Services   │       │   (1 node pool)   │                   │
│  │ ✓ All Databases  │       │ - Database replica│                   │
│  │ ✓ Full Scale     │       │   (read-only)     │                   │
│  │                  │       │ - Image registry  │                   │
│  │                  │       │                  │                   │
│  │ ◄── Sync ──►     │       │                  │                   │
│  │    Data          │       │ (Always running,  │                   │
│  │    Images        │       │  minimal cost)    │                   │
│  │    Config        │       │                  │                   │
│  └──────────────────┘       └──────────────────┘                   │
│                                        │                            │
│                                        ▼                            │
│                               ┌──────────────────┐                 │
│                               │ On Disaster:     │                 │
│                               │ 1. Scale up DR   │                 │
│                               │ 2. Failover DB   │                 │
│                               │ 3. Switch DNS    │                 │
│                               │ 4. Scale up AKS  │                 │
│                               └──────────────────┘                 │
└─────────────────────────────────────────────────────────────────────┘
```

---

### 🏆 RECOMMENDATION: Tiered by Client Requirements

**RPO/RTO Targets by Client Type:**

| Client Type | RPO | RTO | Strategy |
|-------------|-----|-----|----------|
| Small business | 24h | 4h | Backup/Restore |
| Medium business | 1h | 1h | Pilot Light |
| Enterprise | 0 | minutes | Active-Active |
| Mission-critical | 0 | seconds | Active-Active + Multi-region |

**Our Standard DR Implementation:**

```yaml
# DR automation with ArgoCD
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: multi-region-deploy
spec:
  generators:
    - matrix:
        generators:
          - values:
              targetCluster: ["eastus", "westus"]
            clusters:
              selector:
                matchLabels:
                  region: production
          - values:
              environment: ["dev", "prod"]
  template:
    metadata:
      name: 'app-{{values.targetCluster}}-{{values.environment}}'
    spec:
      source:
        repoURL: https://github.com/myorg/app.git
        targetRevision: main
        path: 'k8s/{{values.environment}}'
      destination:
        server: '{{server}}'
        namespace: production
      syncPolicy:
        automated:
          prune: true
---
# DR runbook automation
apiVersion: batch/v1
kind: CronJob
metadata:
  name: dr-backup
spec:
  schedule: "0 */6 * * *"  # Every 6 hours
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup
              image: backup-tool:latest
              env:
                - name: DR_REGION
                  value: "westus"
              command:
                - /scripts/backup-and-sync.sh
          restartPolicy: OnFailure
```

**DR Testing Schedule:**

```bash
# Monthly DR test runbook
# 1. Simulate region failure
# 2. Verify backup integrity
# 3. Restore to DR region
# 4. Test application functionality
# 5. Verify DNS failover
# 6. Document lessons learned

# DR test automation
apiVersion: batch/v1
kind: Job
metadata:
  name: dr-test
  annotations:
    argocd.argoproj.io/hook: Manual
spec:
  template:
    spec:
      containers:
        - name: dr-test
          image: dr-test-tool:latest
          command:
            - /scripts/dr-test.sh
            - --source-region=eastus
            - --target-region=westus
            - --test-duration=30m
      restartPolicy: Never
```

**Why This is BEST for Service Companies:**

1. **Tiered approach:** Match DR strategy to client budget and requirements
2. **Cost efficiency:** Pilot light for most clients, active-active for enterprise
3. **Automation:** GitOps-based DR means consistent, tested recovery
4. **Handover:** Clear runbooks for client ops team
5. **Testing:** Regular DR tests ensure recovery actually works

---

# 📊 QUICK REFERENCE: DECISION MATRIX

| Decision | Small Client | Medium Client | Enterprise Client |
|----------|-------------|---------------|-------------------|
| Container Runtime | Docker | containerd | containerd |
| IaC Tool | Terraform | Terraform + Bicep | Terraform + Pulumi |
| Secret Management | Azure KV | External Secrets + KV | Vault |
| Database Backup | Cloud-native | Cloud-native | Operator + Cloud |
| Monitoring | Azure Monitor | Azure + Grafana | Full Prometheus |
| CI/CD | GitHub Flow | GitHub Flow + Templates | Hybrid |
| CNI | Azure CNI | Calico | Calico + Enterprise |
| Deployment | Rolling | Blue-Green | Canary + Argo Rollouts |
| Multi-Tenancy | Shared NS | Dedicated NS | Separate Clusters |
| Logging | Azure Monitor | Loki + Grafana | EFK |
| Service Mesh | None | Linkerd | Istio |
| DR Strategy | Backup/Restore | Pilot Light | Active-Active |

---

# 🎯 KEY TAKEAWAYS FOR SERVICE-BASED COMPANIES

## Why These Approaches Work Best:

1. **Scalability:** Same patterns work across multiple clients
2. **Onboarding:** Standard approaches = faster team learning
3. **Handover:** Clients can take over with clear documentation
4. **Cost Efficiency:** Use managed services where possible
5. **Risk Mitigation:** Multi-cloud support reduces lock-in

## Golden Rules:

✅ **Always have multiple approaches ready** - No single solution fits all  
✅ **Explain trade-offs clearly** - Help clients make informed decisions  
✅ **Consider long-term maintenance** - You might not be there forever  
✅ **Document everything** - Future you will thank present you  
✅ **Test in non-production first** - Don't surprise clients  
✅ **Automate everything possible** - Reduce human error  

---

*Advanced DevOps Scenarios for Service-Based Consulting*
*Last Updated: 2024*
*Total Scenarios: 15 (with 45+ sub-approaches)*