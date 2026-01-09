# Deploy Infrastructure Guide

This guide walks you through deploying a secure, enterprise-grade Azure Kubernetes Service (AKS) infrastructure optimized for KAITO AI workloads.

⏱️ **Estimated Time:** 20-25 minutes

## 📋 Table of Contents

- [Prerequisites](#prerequisites)
- [Architecture Components](#architecture-components)
- [Deployment Steps](#deployment-steps)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)

## Prerequisites

Before you begin, ensure you have:

### Required Tools

- **Azure CLI** (version 2.50.0 or later)
  ```bash
  az --version
  ```
  
- **kubectl** for Kubernetes management
  ```bash
  kubectl version --client
  ```

- **Bash shell** (Linux, macOS, or WSL on Windows)

### Azure Permissions

Your Azure account needs:

- **Subscription-level access:**
  - Contributor or Owner role
  - User Access Administrator role (for managed identity assignments)

### Login to Azure

```bash
# Login to your Azure account
az login

# Set your subscription (if you have multiple)
az account set --subscription "YOUR_SUBSCRIPTION_ID"

# Verify your current subscription
az account show --output table
```

### Check GPU Quota

Before deploying, verify you have sufficient GPU quota in your selected region:

```bash
# Check available GPU quota for NCads A10 v4 series
az vm list-usage --location $LOCATION -o table 2>/dev/null | sed -n '1,2p; /NCads/Ip'

### Install Extensions
```bash
# Install or update AKS preview extension
az extension add --upgrade --name k8s-extension --yes
az extension add --upgrade --name amg --yes
az extension add --upgrade --name aks-preview --yes
```

## Architecture Components

This deployment creates the following Azure resources:

| Component | Purpose | Configuration |
|-----------|---------|---------------|
| **Resource Group** | Container for all resources | Single region deployment |
| **Virtual Network** | Network isolation | /16 CIDR block |
| **AKS Cluster** | Kubernetes control plane | System + User node pools |
| **NAT Gateway** | Outbound connectivity | Static public IP |
| **Container Registry** | Image management | Premium SKU with Admin disabled |
| **Managed Identity** | Secure authentication | Workload identity enabled |
| **Observability** | Azure Monitor | Prometheus + Grafana |

## Deployment Steps

### Step 1: Set Environment Variables

Create a configuration file or set these variables:

```bash
# Required Variables
export RESOURCE_GROUP="kaito-lab-rg"
export CLUSTER_NAME="kaito-aks"
export LOCATION="swedencentral"
export ACR_NAME="kaitoacr$(date +%s)"  # Must be globally unique

# AKS Variables
export NODE_COUNT=3
export NODE_VM_SIZE="Standard_D4ads_v6"
export NODE_NAME="kaito-lab-infra-rg"
export KUBERNETES_VERSION="1.34"

# Observability Variables
export LAW_NAME="kaito-law"
export WORKSPACE_NAME="kaito-azmon"
export GRAFANA_NAME="kaito-grafana-$(date +%s)"

```

### Step 2: Create Resource Group

```bash
az group create \
  --name $RESOURCE_GROUP \
  --location $LOCATION
```

### Step 3: Create Virtual Network

```bash
# Create VNet
az network vnet create \
  --resource-group $RESOURCE_GROUP \
  --name kaito-vnet \
  --address-prefix 10.0.0.0/16 \
  --subnet-name aks-subnet \
  --subnet-prefix 10.0.0.0/22

# Get subnet ID for later use
SUBNET_ID=$(az network vnet subnet show \
  --resource-group $RESOURCE_GROUP \
  --vnet-name kaito-vnet \
  --name aks-subnet \
  --query id -o tsv)
```

### Step 4: Create NAT Gateway

```bash
# Create public IP for NAT Gateway
az network public-ip create \
  --resource-group $RESOURCE_GROUP \
  --name nat-gateway-ip \
  --sku Standard \
  --allocation-method Static

# Create NAT Gateway
az network nat gateway create \
  --resource-group $RESOURCE_GROUP \
  --name aks-nat-gateway \
  --public-ip-addresses nat-gateway-ip \
  --idle-timeout 10

# Associate NAT Gateway with subnet
az network vnet subnet update \
  --resource-group $RESOURCE_GROUP \
  --vnet-name kaito-vnet \
  --name aks-subnet \
  --nat-gateway aks-nat-gateway
```

### Step 5: Create User-Assigned Managed Identity

```bash
# Create managed identity
az identity create \
  --resource-group $RESOURCE_GROUP \
  --name kaito-identity

# Get identity details
IDENTITY_ID=$(az identity show \
  --resource-group $RESOURCE_GROUP \
  --name kaito-identity \
  --query id -o tsv)

IDENTITY_CLIENT_ID=$(az identity show \
  --resource-group $RESOURCE_GROUP \
  --name kaito-identity \
  --query clientId -o tsv)
```

### Step 6: Create Azure Container Registry

```bash
# Create ACR
az acr create \
  --resource-group $RESOURCE_GROUP \
  --name $ACR_NAME \
  --sku Premium \
  --admin-enabled false \
  --location $LOCATION
```

### Step 7: Deploy obsevability resources
```bash
# Create Log Analytics Workspace
az monitor log-analytics workspace create -n $LAW_NAME -g $RESOURCE_GROUP -l $LOCATION --identity-type SystemAssigned
LAW_ID=$(az monitor log-analytics workspace show --resource-group $RESOURCE_GROUP --workspace-name $LAW_NAME --query id -o tsv)

# Create an Azure Monitor Workspace
az monitor account create --resource-group $RESOURCE_GROUP --location $LOCATION --name $WORKSPACE_NAME
WORKSPACE_ID=$(az monitor account show --resource-group $RESOURCE_GROUP --name $WORKSPACE_NAME --query id -o tsv)

# Create Azure Managed Grafana
az grafana create --name $GRAFANA_NAME --resource-group $RESOURCE_GROUP --location $LOCATION
GRAFANA_ID=$(az grafana show --name $GRAFANA_NAME --resource-group $RESOURCE_GROUP --query id -o tsv)
```

### Step 7: Deploy AKS Cluster

```bash
# Install or update AKS preview extension
az extension add --name aks-preview
az extension update --name aks-preview

# Create AKS cluster with enterprise features
az aks create \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --location $LOCATION \
  --kubernetes-version $KUBERNETES_VERSION \
  --node-count $NODE_COUNT \
  --node-vm-size $NODE_VM_SIZE \
  --nodepool-name systempool \
  --node-resource-group $NODE_NAME \
  --vnet-subnet-id $SUBNET_ID \
  --assign-identity $IDENTITY_ID \
  --enable-managed-identity \
  --enable-oidc-issuer \
  --enable-workload-identity \
  --network-plugin azure \
  --network-plugin-mode overlay \
  --network-dataplane cilium \
  --network-policy cilium \
  --outbound-type userAssignedNATGateway \
  --enable-addons monitoring,azure-keyvault-secrets-provider \
  --workspace-resource-id ${LAW_ID} \
  --enable-azure-monitor-metrics \
  --azure-monitor-workspace-resource-id ${WORKSPACE_ID} \
  --grafana-resource-id ${GRAFANA__ID} \
  --enable-cluster-autoscaler \
  --min-count 3 \
  --max-count 5 \
  --zones 1 2 3 \
  --auto-upgrade-channel stable \
  --attach-acr $ACR_NAME \
  --ssh-access disabled \
  --generate-ssh-keys

# Wait for AKS creation to complete
az aks wait --name $AKS_NAME --resource-group $RESOURCEGROUP --created
```

### Step 9: Configure kubectl

```bash
# Get AKS credentials
az aks get-credentials \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --overwrite-existing

# Verify connection
kubectl get nodes
kubectl cluster-info
```

### Step 10: Install KAITO Operator via AKS Addon

```bash
# Install KAITO operator
az aks update --name $CLUSTER_NAME --resource-group $RESOURCE_GROUP --enable-ai-toolchain-operator

# Verify KAITO installation
kubectl get pods -n kaito-system
kubectl wait --for=condition=Ready pods --all -n kaito-system --timeout=300s
```

## Next Steps

### Infrastructure is Ready! 🎉

Now that your infrastructure is deployed, you can:

1. **[Start Lab Activities](guide/README.md)** - Begin hands-on exercises with AI models
2. **[Deploy Sample Applications](../docs/DEPLOYMENT.md)** - Deploy the LibreChat UI and backend
3. **[Configure Monitoring](monitoring/README.md)** - Set up dashboards and alerts
4. **[Explore KAITO Models](models/README.md)** - Learn about available AI models

### Infrastructure Management

```bash
# Save your configuration for future use
cat > lab-config.env <<EOF
export RESOURCE_GROUP="$RESOURCE_GROUP"
export CLUSTER_NAME="$CLUSTER_NAME"
export LOCATION="$LOCATION"
export ACR_NAME="$ACR_NAME"
export SUBNET_ID="$SUBNET_ID"
export IDENTITY_ID="$IDENTITY_ID"
export IDENTITY_CLIENT_ID="$IDENTITY_CLIENT_ID"
EOF

echo "Configuration saved to lab-config.env"
echo "Source this file in future sessions: source lab-config.env"
```

## 📚 Additional Resources

- [KAITO GitHub Repository](https://github.com/Azure/kaito)
- [AKS Best Practices](https://learn.microsoft.com/azure/aks/best-practices)
- [CloudNativePG Documentation](https://cloudnative-pg.io/)
- [Azure Monitor for AKS](https://learn.microsoft.com/azure/azure-monitor/containers/container-insights-overview)

---

**Ready to continue?** Head to the [Deploy KAITO to AKS](LAB1.md) to start working with AI models!
