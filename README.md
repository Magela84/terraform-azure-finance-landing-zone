# 🏦 Enterprise Azure Finance Landing Zone

A modular **Azure landing zone built with Terraform** for secure, repeatable, and environment-specific cloud infrastructure deployments.

Designed with regulated industries in mind, the project demonstrates **Infrastructure as Code (IaC), network isolation, secure administrative access, centralized monitoring, and least-privilege security** across Development, Staging, and Production environments.

## Architecture

The solution provisions isolated Azure environments using reusable Terraform modules.

```text
                    Azure
                      │
        ┌─────────────┼─────────────┐
        │             │             │
       Dev         Staging         Prod
        │             │             │
       VNet          VNet          VNet
        │             │             │
     Subnets       Subnets       Subnets
        │             │             │
      NSGs           NSGs          NSGs
        │             │             │
   Private VM     Private VM    Private VM
        │             │             │
        └──────── Azure Bastion ────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
    Key Vault      Storage      Monitoring
                                  │
                         Log Analytics
                                  │
                            AMA + DCR
```

## Key Features

* **Terraform IaC** — repeatable and consistent Azure deployments
* **Multi-environment architecture** — isolated Dev, Staging, and Production environments
* **Modular design** — reusable networking, compute, and monitoring modules
* **Private Linux VMs** — workloads deployed without public IP addresses
* **Azure Bastion** — secure administrative access to private VMs
* **Network Security Groups** — controlled network traffic between resources
* **Azure Key Vault** — centralized secrets and key management
* **Azure RBAC & Managed Identity** — least-privilege access to Azure resources
* **Secure Storage** — storage firewall controls
* **Centralized Monitoring** — Azure Monitor, Log Analytics, Azure Monitor Agent, and Data Collection Rules

## Project Structure

```text
.
├── environments/
│   ├── dev/
│   ├── staging/
│   └── prod/
│
├── modules/
│   ├── networking/
│   ├── compute/
│   └── monitoring/
│
├── main.tf
├── providers.tf
├── variables.tf
├── locals.tf
└── versions.tf
```

## Security Design

The landing zone follows **Zero Trust** and **least-privilege** principles.

Key controls include:

* Private virtual machines with no public IP addresses
* Secure VM administration through Azure Bastion
* Network segmentation using VNets, subnets, and NSGs
* Secrets management with Azure Key Vault
* Azure RBAC for controlled resource access
* Managed Identity 
* Storage firewall protection

## Monitoring

Centralized monitoring provides operational visibility across deployed workloads.

```text
Linux VM
   │
Azure Monitor Agent
   │
Data Collection Rule
   │
Log Analytics Workspace
   │
Azure Monitor
```

**Azure Monitor Agent (AMA)** collects configured telemetry from virtual machines.

**Data Collection Rules (DCRs)** define what data is collected and where it is sent.

**Log Analytics Workspace** centralizes collected monitoring data for querying and analysis.


## Engineering Principles

This project demonstrates:

* Infrastructure as Code
* Reusable Terraform modules
* Environment isolation
* Standardized cloud deployments
* Zero Trust networking
* Least-privilege access
* Secure secrets management
* Centralized monitoring
* Repeatable infrastructure provisioning

## Future Enhancements

Planned improvements include:

* Azure Firewall
* Private Endpoints
* Azure Policy
* Microsoft Defender for Cloud
* GitHub Actions CI/CD
* Terraform remote state
* Azure Cost Management integration

## Technology Stack

**Cloud:** Microsoft Azure
**IaC:** Terraform
**Compute:** Azure Linux Virtual Machines
**Networking:** VNet, Subnets, NSGs, Azure Bastion
**Security:** Key Vault, RBAC, Managed Identity
**Storage:** Azure Storage Account
**Monitoring:** Azure Monitor, Log Analytics, AMA, DCR

## 📋 Cloud Infrastructure Engineering Work Orders

To mirror enterprise Agile delivery, this landing zone architecture is tracked through structured infrastructure work orders covering foundation, zero-trust security, CI/CD hardening, governance, and disaster recovery. 

👉 [View the Live Agile Project Board](https://github.com)

| ID | Work Order | Core Focus & Deliverables | Status |
| :--- | :--- | :--- | :--- |
| WO-001 | Multi-Environment Azure Landing Zone** | Modular Terraform for Dev/Staging/Prod, locked remote state, RBAC, and Managed Identities. | ✅ Complete |
| WO-002 | Zero-Trust Hub-and-Spoke Networking** | Azure Firewall, UDRs, NSGs, Private Endpoints, Private DNS Zones, and Azure Bastion. | ✅ Complete |
| WO-003 | Hardened AKS & Container CI/CD** | GitHub Actions with OIDC, Trivy CVE vulnerability gates, and immutable SHA image digests. | ✅ Complete |
| WO-004 | Cloud Governance & Azure Policy** | Mandatory resource tagging (`Environment`, `Owner`, `CostCenter`) and Key Vault encryption. | ✅ Complete |
| WO-005 | Disaster Recovery & Business Continuity** | Geo-redundant Azure Backup, Azure Site Recovery (ASR) replication, and validated failover runbooks. | 🔄 In Progress |


# Author

**Magela Bobby Akinola**

- GitHub: https://github.com/Magela84
- LinkedIn: https://linkedin.com/in/magela-akinola
- Portfolio: https://magela84.github.io/magela-portfolio-website/
