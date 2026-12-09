<div align="center">

![Awesome Cloud Account & Workspace Administration Banner](assets/banner.svg)

# 🚀 Awesome Cloud Account & Workspace Administration

### 🌐 Top Cloud Account Control Planes, Workspace Administration, IAM & Policy-as-Code Ecosystem

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Cloud-Account-Workspace-Administration/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Account-Workspace-Administration?style=social" alt="GitHub_Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Cloud-Account-Workspace-Administration/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Account-Workspace-Administration?style=social" alt="GitHub Forks" /></a>
<a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg?style=flat-square" alt="Contributions Welcome" /></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="License: MIT" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>



---



# 🚀 Awesome Cloud Account & Workspace Administration



> 🌟 A curated directory of leading Cloud Account Control Planes, Data Platform Workspace Consoles, Identity & Access Governance suites, and open-source Infrastructure-as-Code (IaC), multi-tenant control planes, IAM, and policy-as-code repositories.



---



## 📌 Overview



As enterprises operate across hundreds of AWS accounts, Azure subscriptions, GCP projects, data lakehouse workspaces, and ephemeral developer environments, manual click-ops administration creates severe security drift and cost overruns. Modern **Cloud Account & Workspace Administration** unifies **organizational account vending**, **SCIM/SSO identity federation**, **RBAC/ABAC policy-as-code**, **isolated workspace provisioning**, and **cross-cloud resource governance**.



This repository tracks the modern cloud account and workspace administration stack across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Enterprise cloud organization consoles, data & streaming workspace control planes, identity providers, and IaC workspace managers (e.g., AWS Organizations, Azure Portal, Google Cloud Console, Databricks Account Console, Snowflake Snowsight, Okta Admin Console, HCP Terraform, Pulumi Cloud, MongoDB Atlas, Confluent Cloud).

- 🛠️ **Open-Source GitHub Projects**: Self-hosted IaC engines (`OpenTofu`, `Terraform`), Kubernetes control planes (`Crossplane`, `Rancher`, `vCluster`), Identity & Access Management (`Keycloak`, `Authentik`, `Teleport`, `Casdoor`), Policy-as-Code (`Open Policy Agent`, `Cloud Custodian`), and self-hosted workspace platforms (`Coder`).



---



## 📑 Table of Contents



- [💡 Core Cloud Account & Workspace Administration Concepts](#-core-cloud-account--workspace-administration-concepts)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 Core Cloud Account & Workspace Administration Concepts



| Concept / Standard | Full Form / Mechanism | Primary Focus |

|:---|:---|:---|

| **Landing Zones & Account Vending** | Organizational Units (OUs), Management Groups & Resource Hierarchy | 🏗️ Automating multi-account/project isolation with baseline VPC networking, centralized logging, and Service Control Policies (SCPs). |

| **Workspace Isolation & State Management** | Multi-Tenant Workspaces, Stacks & Catalog Governance | 🧩 Separating `dev`, `staging`, and `prod` environments with isolated secrets, compute quotas, and Unity/Data Catalog RBAC. |

| **Federated IAM & Policy-as-Code** | SAML 2.0, OIDC, SCIM 2.0, `Rego` / `Cedar` Guardrails | 🛡️ Enforcing least-privilege JIT access, automated user/group provisioning, and preventive compliance guardrails across clouds. |



---



## 📊 Sector Overview & Market Dynamics



> The global Multi-Cloud Management and Cloud Governance Platform market is valued at approximately **$16.6 billion–$19.8 billion** in 2026 and is projected to exceed **$85.9 billion–$108.7 billion by 2034–2035** (**21.2%–23.2% CAGR**), with **Risk & Compliance Management** representing **45%** of enterprise governance spend. Hyperscale control planes (**AWS Organizations**, **Azure Portal**, **Google Cloud Console**) and unified data/AI workspace consoles (**Databricks Account Console**, **Snowflake Snowsight**) anchor enterprise estates, while open-source infrastructure and identity tools (**OpenTofu**, **Keycloak**, **Crossplane**, **Open Policy Agent**, **Cloud Custodian**, **Coder**) empower platform teams to build vendor-neutral control planes.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial Cloud Account Consoles, Workspace Administration suites, Identity Control Planes, and Managed IaC/Data Platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Governance & Identity Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Azure Portal & Management Groups (Microsoft)](https://azure.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🔷 Unified cloud control plane managing Azure Subscriptions, Management Groups, Resource Groups, and Entra ID tenants. | Azure RBAC, Azure Policy, Blueprints, Entra ID SSO/SCIM, Cost Management | **$0 Control Plane** (Pay-as-you-go underlying compute/storage; Entra ID P1 from **$6/user/mo**) | **Permanent Free Tier**: Management Groups & Portal are free + **$200 credit** for 30 days & 55+ always-free services |

| **[Google Cloud Console & Resource Manager](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Hierarchical cloud administration across Organizations, Folders, Projects, Cloud IAM, and Cloud Shell. | Organization Policy Service, IAM Conditions, Workforce Identity Federation, Cloud Asset Inventory | **$0 Control Plane** (Pay-as-you-go GCP resources; Cloud Identity Free included) | **Permanent Free Tier**: Resource Manager & Console are free + **$300 free trial credit** (90 days) & 20+ always-free products |

| **[AWS Organizations & Control Tower](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 Multi-account AWS governance hub automating Organizational Units (OUs), Account Factory vending, and IAM Identity Center. | Service Control Policies (SCPs), Resource Control Policies (RCPs), AWS Config guardrails, SCIM/SSO | **$0 for AWS Organizations** (Control Tower guardrails billed per AWS Config rule evaluation) | **Permanent Free Tier**: AWS Organizations & IAM Identity Center are **$0/month** + 12-month & always-free AWS tiers |

| **[HCP Terraform (IBM / HashiCorp)](https://developer.hashicorp.com/terraform/cloud-docs)** | **~$200B+ Parent Market Cap / $6.4B Acquisition** (NYSE: IBM) | 🏗️ Workspace-driven Infrastructure-as-Code orchestration managing remote state, Stacks, private module registries, and drift detection. | Sentinel & OPA Policy-as-Code, SAML SSO, custom RBAC, run tasks, audit logs | **Per-resource (RUM)** (**$0.10/resource/mo** Essentials; **$0.47** Standard; **$0.99** Premium) | **Permanent Free Tier**: Up to **500 managed resources/month**, unlimited workspaces, SAML SSO, & 1 concurrent run |

| **[Databricks Account Console](https://www.databricks.com)** | **$190B Valuation** ($7B+ revenue run-rate; private decacorn) | 🧱 Centralized multi-workspace control plane managing Unity Catalog metastores, serverless compute policies, and Unity AI Gateway. | Account-level SCIM, Unity Catalog RBAC/ABAC, IP access lists, System Tables audit & FinOps | **Consumption-based (DBUs)** (Starts at **$0.07–$0.22/DBU** + underlying AWS/Azure/GCP cloud infrastructure) | **Permanent Free Edition / Trial**: Databricks Free Edition for learners + **14-day full enterprise free trial** |

| **[Snowflake Snowsight](https://snowflake.com)** | **~$90B–$120B Public Market Cap** (NYSE: SNOW) | ❄️ Unified SQL/Python workspace and multi-account Organization console governing virtual warehouses, Horizon Catalog, and data sharing. | Role-Based Access Control (RBAC), Network Policies, Tri-Secret Secure, Trust Center & FinOps budgets | **Consumption-based** (Compute starts at **$2.00/credit** Standard; **$3.00/credit** Enterprise; Storage ~$23/TB/mo) | **No permanent free tier**; **30-day free trial** with **$400 in free compute/storage credits** |

| **[MongoDB Atlas Console](https://mongodb.com)** | **~$20B+ Public Market Cap** (NASDAQ: MDB) | 🍃 Multi-cloud database organization & project console administering dedicated clusters, network peering, and Atlas Stream Processing. | Organization/Project RBAC, federated SSO, PrivateLink, KMS encryption, Database Auditing | **Usage-based** (Flex clusters from **~$8–$30/mo**; Dedicated M10+ from **~$0.08/hr** / ~$57/mo) | **Permanent Free Tier**: **M0 Shared Cluster** (512 MB storage, shared RAM) free forever across AWS, GCP & Azure |

---

## 🛠️ Open-Source GitHub Projects

Below is a curated list of leading open-source **Infrastructure-as-Code (IaC)**, **Kubernetes Multi-Tenant Control Planes**, **Identity & Access Management (IAM)**, **Policy-as-Code**, and **Self-Hosted Workspace** repositories, **sorted by GitHub Stars_Count (descending)**:

### Top Open-Source Repositories (Ranked by Stars)

| Repository | GitHub_Stars | Category | Description |
|:---|:---|:---|:---|
| **[HashiCorp Terraform](https://github.com/hashicorp/terraform)** | [![Stars](https://img.shields.io/github/stars/hashicorp/terraform?style=social&color=white)](https://github.com/hashicorp/terraform/stargazers) | 🏗️ IaC Engine | Industry-standard declarative Infrastructure-as-Code tool for provisioning and managing multi-cloud accounts, workspaces, and resources. |
| **[Keycloak](https://github.com/keycloak/keycloak)** | [![Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers) | 🔐 Identity & Access (IAM) | Open-source Identity and Access Management supporting SSO, SAML 2.0, OIDC, OAuth 2.0, and centralized user federation. |
| **[Rancher](https://github.com/rancher/rancher)** | [![Stars](https://img.shields.io/github/stars/rancher/rancher?style=social&color=white)](https://github.com/rancher/rancher/stargazers) | ☸️ Multi-Cluster Control Plane | Complete container management platform for operating multi-tenant Kubernetes clusters across clouds and on-prem. |
| **[OpenTofu](https://github.com/opentofu/opentofu)** | [![Stars](https://img.shields.io/github/stars/opentofu/opentofu?style=social&color=white)](https://github.com/opentofu/opentofu/stargazers) | 🏗️ IaC Engine | Community-driven, Linux Foundation-backed open-source fork of Terraform with state encryption and open governance. |
| **[Teleport](https://github.com/gravitational/teleport)** | [![Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers) | 🛡️ Zero-Trust Access | Identity-aware infrastructure access plane for SSH, Kubernetes, databases, and cloud consoles with session recording. |
| **[Authentik](https://github.com/goauthentik/authentik)** | [![Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers) | 🔐 Identity Provider | Flexible, self-hosted Identity Provider (IdP) with visual authentication flows, SCIM, SAML, OIDC, and LDAP support. |
| **[Pulumi](https://github.com/pulumi/pulumi)** | [![Stars](https://img.shields.io/github/stars/pulumi/pulumi?style=social&color=white)](https://github.com/pulumi/pulumi/stargazers) | 🏗️ IaC Engine | Modern Infrastructure-as-Code platform allowing teams to define cloud accounts and workspaces in TypeScript, Python, Go, and C#. |
| **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** | [![Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers) | 📜 Policy-as-Code | General-purpose policy engine using `Rego` for unified authorization, admission control, and cloud compliance guardrails. |
| **[Coder](https://github.com/coder/coder)** | [![Stars](https://img.shields.io/github/stars/coder/coder?style=social&color=white)](https://github.com/coder/coder/stargazers) | 💻 Cloud Workspaces | Self-hosted platform to provision ephemeral, Terraform-defined remote developer workspaces on Kubernetes or cloud VMs. |
| **[Crossplane](https://github.com/crossplane/crossplane)** | [![Stars](https://img.shields.io/github/stars/crossplane/crossplane?style=social&color=white)](https://github.com/crossplane/crossplane/stargazers) | ☸️ Cloud Control Plane | CNCF project turning Kubernetes into a universal cloud control plane for provisioning AWS, Azure, and GCP accounts and services. |
| **[vCluster](https://github.com/loft-sh/vcluster)** | [![Stars](https://img.shields.io/github/stars/loft-sh/vcluster?style=social&color=white)](https://github.com/loft-sh/vcluster/stargazers) | ☸️ Multi-Tenancy | Lightweight virtual Kubernetes clusters that run inside namespaces of a shared host cluster for isolated team workspaces. |
| **[Cloud Custodian](https://github.com/cloud-custodian/cloud-custodian)** | [![Stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers) | 📜 Cloud Governance | CNCF rules engine for real-time cloud security, FinOps cost optimization, tag compliance, and automated account remediation. |
| **[Kyverno](https://github.com/kyverno/kyverno)** | [![Stars](https://img.shields.io/github/stars/kyverno/kyverno?style=social&color=white)](https://github.com/kyverno/kyverno/stargazers) | 📜 Policy-as-Code | Kubernetes-native policy engine to validate, mutate, and generate configurations without learning a separate policy language. |
| **[Casdoor](https://github.com/casdoor/casdoor)** | [![Stars](https://img.shields.io/github/stars/casdoor/casdoor?style=social&color=white)](https://github.com/casdoor/casdoor/stargazers) | 🔐 Identity & SSO | UI-first Identity and Access Management (IAM) / Single Sign-On (SSO) platform supporting OAuth 2.0, OIDC, SAML, and CAS. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Account-Workspace-Administration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Account-Workspace-Administration&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud Account & Workspace Administration**! If you find this curated directory helpful for your cloud platform engineering, FinOps, or IAM architecture, please consider **starring** ⭐, **forking** 🍴, and **sharing** 📢 this repository with your team and community.

You can also support my work by buying me a coffee via my **[GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)** ☕💖.

---

## 🤝 How to Contribute

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new Cloud Account Control Planes, Workspace Administration tools, or Open-Source Governance repositories.

---

## ⚖️ Disclaimer

All product names, logos, pricing tiers, and valuations are the property of their respective owners and are provided for informational and comparison purposes only.
