HIPAA-Compliant Azure Infrastructure Deployment 🏥
> Automated deployment of a HIPAA-focused cloud infrastructure on Microsoft Azure using Terraform, Docker, and GitHub Actions. Integrates DevSecOps principles across the full deployment lifecycle.
![Azure](https://img.shields.io/badge/Cloud-Azure-0078D4?style=flat&logo=microsoftazure)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?style=flat&logo=terraform)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?style=flat&logo=docker)
![GitHub Actions](https://img.shields.io/badge/CI/CD-GitHub_Actions-2088FF?style=flat&logo=githubactions)
![HIPAA](https://img.shields.io/badge/Compliance-HIPAA-green?style=flat)
---
📌 Overview
This project deploys a production-aligned HIPAA-compliant infrastructure on Azure with full automation — from resource provisioning to security hardening — using Terraform IaC and a GitHub Actions CI/CD pipeline. No manual console clicks; everything is codified, repeatable, and auditable.
---
🏗️ Architecture
```
GitHub Actions Pipeline
        │
        ├── Checkov IaC Scan
        ├── Terraform Validate + Plan
        └── Terraform Apply
                │
                ▼
        Azure Infrastructure
┌──────────────────────────────────────────────┐
│                 Azure VNet                    │
│                                               │
│  ┌─────────────┐      ┌──────────────────┐   │
│  │  App Subnet  │      │   Data Subnet    │   │
│  │  (AKS/ACI)  │      │  Private Endpoint│   │
│  └─────────────┘      └──────────────────┘   │
│                                               │
│  Azure Key Vault (CMK)   Azure DB (encrypted) │
│  Azure Monitor           Microsoft Defender   │
│  Azure Policy (HIPAA)    Log Analytics        │
└──────────────────────────────────────────────┘
```
---
🔐 HIPAA Controls Implemented
Safeguard	Azure Service	Configuration
Encryption at rest	Azure Key Vault + Storage	Customer-managed keys (CMK)
Encryption in transit	TLS 1.2+ enforced	Azure Policy assignment
Access control	Azure AD + RBAC	Least-privilege role assignments
MFA enforcement	Conditional Access	Required for all users
Audit logging	Azure Monitor	All resource logs to Log Analytics
Log retention	Log Analytics Workspace	6-year retention
Vulnerability management	Defender for Cloud	Enabled on all resources
Network segmentation	VNet + NSGs + Private Endpoints	No public database exposure
Secrets management	Azure Key Vault	No secrets in code or pipelines
Policy enforcement	Azure Policy — HIPAA initiative	Deny non-compliant deployments
---
⚙️ CI/CD Pipeline Stages
```
1. Checkov Scan       → IaC misconfiguration detection (blocks on critical findings)
2. Terraform Init     → Backend initialisation (Azure Storage remote state)
3. Terraform Validate → Configuration syntax and logic validation  
4. Terraform Plan     → Preview changes, output posted to PR
5. Terraform Apply    → Deploy on merge to main (requires approval)
6. Compliance Check   → Azure Policy evaluation post-deploy
```
---
🔑 DevSecOps Principles Applied
Secrets management — Azure Key Vault referenced via Terraform; no secrets in `.tf` files
State security — Terraform state in Azure Storage with encryption, versioning, soft-delete
OIDC authentication — GitHub Actions authenticates via federated identity; no stored client secrets
Policy as code — HIPAA compliance enforced at deploy time via Azure Policy, not post-deploy audit
---
📚 Lessons Learned
Azure Policy HIPAA initiative has 200+ definitions — scope assignments carefully to avoid false denials
Private Endpoints for Azure DB require DNS zone config — easy to miss, causes silent connectivity failures
Key Vault soft-delete is now default on new vaults — plan destroy workflows accordingly
Terraform dependency ordering is critical for `azurerm_monitor_diagnostic_setting`
---
👤 Author
Moses Gnamisan Daniel — Cloud Security & DevSecOps Engineer
![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin)
