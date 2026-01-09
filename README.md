<h1 align="center">
  <img src="./docs/eps-accelerate-logo.png" alt="logo" />
</h1>

# Deploying AI Apps with KAITO on Azure Kubernetes Service

Kubernetes AI Toolchain Operator (KAITO) simplifies the deployment and management of AI inference workloads on Azure Kubernetes Service (AKS). However, deploying AI workloads in an enterprise environment requires more than just functionality—it demands a security-first, compliance-ready, and production-hardened infrastructure.

This comprehensive guide walks through deploying a secure, enterprise-grade AKS infrastructure optimized for KAITO workloads, incorporating security best practices, governance controls, and compliance requirements suitable for production environments handling sensitive AI models and data.

## 👥 Who Should Take This Lab?

This lab is designed for:
- **Cloud Architects** who need to design and implement enterprise-grade AI infrastructure on Azure
- **Platform Engineers** responsible for deploying and managing Kubernetes clusters for AI workloads
- **DevOps Engineers** looking to understand AI model deployment automation and infrastructure as code
- **Security Engineers** focused on implementing secure, compliant AI infrastructure
- **ML Engineers** who want to learn production deployment patterns for AI models on Kubernetes
- **System Administrators** managing AI infrastructure in regulated environments

**Prerequisites:**
- Familiarity with Kubernetes concepts and kubectl
- Basic understanding of Azure services (AKS, VNet, ACR)
- Experience with container technologies
- Knowledge of infrastructure as code principles
- Understanding of AI/ML model deployment concepts (helpful but not required)

This lab assumes intermediate-level knowledge of cloud infrastructure and Kubernetes. If you're new to these topics, we recommend familiarizing yourself with basic Kubernetes and Azure concepts before proceeding.

## 🎯 Learning Outcomes

By completing this lab, you will:

- **Deploy enterprise-grade AKS infrastructure**
- **Implement KAITO**
- **Configure GPU-enabled node pools**
- **Set up production-ready observability**
- **Establish secure networking** 
- **Integrate Azure Container Registry**
- **Deploy a full-stack AI application**
- **Implement managed identities**
- **Understand AI model serving architecture**

These skills are directly applicable to building and managing production AI infrastructure in enterprise cloud environments.

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Azure Subscription                                │
│                                                                             │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         Resource Group                                 │ │
│  │                                                                        │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐  │ │
│  │  │                      Virtual Network                             │  │ │
│  │  │                                                                  │  │ │
│  │  │  ┌──────────────┐          ┌─────────────────────────────────┐   │  │ │
│  │  │  │ NAT Gateway  │──────────│   AKS Dedicated Subnet          │   │  │ │
│  │  │  │              │          │                                 │   │  │ │
│  │  │  └──────────────┘          │  ┌───────────────────────────┐  │   │  │ │
│  │  │                            │  │   AKS Cluster             │  │   │  │ │
│  │  │                            │  │                           │  │   │  │ │
│  │  │                            │  │  ┌─────────────────────┐  │  │   │  │ │
│  │  │                            │  │  │   Control Plane     │  │  │   │  │ │
│  │  │                            │  │  └─────────────────────┘  │  │   │  │ │
│  │  │                            │  │                           │  │   │  │ │
│  │  │  ┌──────────────┐          │  │  ┌─────────────────────┐  │  │   │  │ │
│  │  │  │Load Balancer │──────────┼──┼─▶│  Application Pods  │  │  │   │  │ │
│  │  │  │  (Public)    │          │  │  │                     │  │  │   │  │ │
│  │  │  └──────────────┘          │  │  │ ┌─────────────────┐ │  │  │   │  │ │
│  │  │        │                   │  │  │ │  LibreChat UI   │ │  │  │   │  │ │
│  │  │        │                   │  │  │ │   (Web UI)      │ │  │  │   │  │ │
│  │  │        ▼                   │  │  │ └─────────────────┘ │  │  │   │  │ │
│  │  │   ┌─────────┐              │  │  │                     │  │  │   │  │ │
│  │  │   │  Users  │              │  │  │ ┌─────────────────┐ │  │  │   │  │ │
│  │  │   └─────────┘              │  │  │ │  PostgreSQL     │ │  │  │   │  │ │
│  │  │                            │  │  │ │  (pgvector)     │ │  │  │   │  │ │
│  │  │                            │  │  │ └─────────────────┘ │  │  │   │  │ │
│  │  │                            │  │  │                     │  │  │   │  │ │
│  │  │                            │  │  │ ┌────────┬────────┐ │  │  │   │  │ │
│  │  │                            │  │  │ │ Redis  │MongoDB │ │  │  │   │  │ │
│  │  │                            │  │  │ │(Cache) │(Config)│ │  │  │   │  │ │
│  │  │                            │  │  │ └────────┴────────┘ │  │  │   │  │ │
│  │  │                            │  │  │                     │  │  │   │  │ │
│  │  │                            │  │  │ ┌─────────────────┐ │  │  │   │  │ │
│  │  │                            │  │  │ │ KAITO Workspace │ │  │  │   │  │ │
│  │  │                            │  │  │ │ Phi-4-Mini AI   │ │  │  │   │  │ │
│  │  │                            │  │  │ │ (GPU Nodes)     │ │  │  │   │  │ │
│  │  │                            │  │  │ └─────────────────┘ │  │  │   │  │ │
│  │  │                            │  │  └─────────────────────┘  │  │   │  │ │
│  │  │                            │  └───────────────────────────┘  │   │  │ │
│  │  │                            │              │                  │   │  │ │
│  │  │                            │              │                  │   │  │ │
│  │  └────────────────────────────┘              │                  │   │  │ │
│  │                                              ▼                      │  │ │
│  │  ┌───────────────────────────────────────────────────────────┐      │  │ │
│  │  │              User-Assigned Managed Identity               │      │  │ │
│  │  │         (Secure access to Azure resources)                │      │  │ │
│  │  └───────────────────────────────────────────────────────────┘      │  │ │
│  │                                                                     │  │ │
│  │  ┌────────────────────────────────────────────────────────────────┐ │  │ │
│  │  │           Azure Container Registry (ACR)                       │ │  │ │
│  │  │         (Container image management)                           │ │  │ │
│  │  └────────────────────────────────────────────────────────────────┘ │  │ │
│  │                                    │                                   │ │
│  │                                    ▼                                   │ │
│  │  ┌────────────────────────────────────────────────────────────────┐  │ │ │
│  │  │                  Azure Monitor                                 │  │ │ │
│  │  │  ┌──────────────────────┐  ┌────────────────────────────────┐  │  │ │ │
│  │  │  │  Managed Prometheus  │  │      Managed Grafana           │  │  │ │ │
│  │  │  │   (Metrics)          │  │    (Visualization)             │  │  │ │ │
│  │  │  └──────────────────────┘  └────────────────────────────────┘  │  │ │ │
│  │  └────────────────────────────────────────────────────────────────┘  │ │ │
│  └──────────────────────────────────────────────────────────────────────┘ │ │
└─────────────────────────────────────────────────────────────────────────────┘
```

Our infrastructure deployment creates:

- **Azure Kubernetes Service (AKS)** cluster with enterprise features
- **Azure Container Registry (ACR)** for container image management
- **NAT Gateway** for consistent outbound connectivity
- **Azure Monitor** and **Managed Prometheus/Grafana** for observability
- **Virtual Network** with dedicated subnet for AKS
- **User-Assigned Managed Identity** for secure access

## 📋 Prerequisites

### Technical Requirements

Before starting, ensure you have:

- **Azure CLI** (version 2.50.0 or later) installed and authenticated
- **Appropriate Azure subscription permissions**:
  - Contributor or Owner role on the subscription or resource group
  - User Access Administrator role (for role assignments)
  - Ability to create managed identities
- **Required Azure CLI extensions** (the script installs them automatically)
- **kubectl** installed for cluster management

## 🌟 Features

- **Real-time Inference**: Chat with AI models deployed via KAITO with streaming responses
- **Model Comparison**: Side-by-side comparison of different models
- **Performance Metrics**: Token usage and latency tracking
- **Model Flexibility**: Switch between multiple models dynamically
- **Persistent Storage**: Conversation history stored in PostgreSQL with pgvector
- **Production-Ready**: Built for highly regulated environments with security best practices

## 🚀 Getting Started
This lab follows a two-step process:

1. **[Deploy Infrastructure](docs/README.md)** - Set up your AKS cluster, and monitoring tools (20-25 minutes)
2. **[Deploy KAITO to AKS](docs/LAB1.md)** - Deploy KAITO addon to your AKS cluster and deploy your first model
3. **[Deploy AI App to AKS](docs/LAB2.md)** - Deploy AI applications and leverage KAITO with the PHI-4 model

## 🤝 Contributing

This is a sample repository for demonstration purposes. Feel free to adapt it for your specific needs.

## 📄 License

See LICENSE file for details.

## 🔗 Resources

- [KAITO Documentation](https://github.com/Azure/kaito)
- [Azure AKS Documentation](https://docs.microsoft.com/azure/aks/)
