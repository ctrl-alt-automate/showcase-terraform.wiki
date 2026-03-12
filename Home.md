# terraform-azurerm-connectivity

Terraform module for the **Connectivity Subscription** in an Azure Platform Landing Zone, designed for **Contoso University (CU)** and built by Fabrikam following the [Microsoft Cloud Adoption Framework (CAF)](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/).

## What does this module deploy?

This module deploys the complete central networking foundation for the CU Azure Platform:

| Component | Purpose |
|-----------|---------|
| **Virtual WAN + Virtual Hub** | Managed hub-spoke connectivity at scale |
| **Azure Firewall + IDPS** | Centralised traffic inspection (Secured Hub) |
| **Routing Intent** | Forces all traffic through Azure Firewall (zero-trust) |
| **ExpressRoute** | Private connectivity to on-premises infrastructure |
| **DNS Private Resolver** | Hybrid DNS resolution (Azure + on-premises AD) |
| **DNS Forwarding Ruleset** | Routes corp.contoso.com to Windows AD DCs |
| **Private DNS Zones** | Private Endpoint name resolution |
| **Diagnostic Settings** | Centralised logging to Log Analytics |
| **Resource Locks** | CanNotDelete protection on critical resources |

## Architecture

```mermaid
flowchart TB
    subgraph OnPrem["On-Premises"]
        ADC["AD DNS DCs<br/><i>Identity Subscription</i>"]
    end

    subgraph Connectivity["Connectivity Subscription"]
        ERC["ExpressRoute Circuit"]

        subgraph VWAN["Virtual WAN"]
            ERGW["ExpressRoute<br/>Gateway"]
            VHub["Virtual Hub"]
            FW["Azure Firewall<br/>+ Policy + IDPS"]
            RI["Routing Intent<br/><i>Internet + Private</i>"]
        end

        subgraph HubVNet["Hub VNet"]
            DNSIn["DNS Resolver<br/>Inbound"]
            DNSOut["DNS Resolver<br/>Outbound"]
            NSGs["NSGs"]
        end

        PDNS["Private DNS Zones<br/><i>privatelink.*.azure.net</i>"]
        FwdRS["DNS Forwarding Ruleset<br/><i>corp.contoso.com</i>"]
        Diag["Diagnostics<br/>Log Analytics"]
        Locks["Resource Locks<br/><i>CanNotDelete</i>"]
    end

    subgraph Spokes["Landing Zones"]
        S1["Spoke VNet"]
        S2["Spoke VNet"]
    end

    OnPrem ==>|"ExpressRoute"| ERC
    ERC --> ERGW --> VHub
    VHub --- FW --- RI
    VHub -.->|"VNet Connection"| HubVNet
    DNSOut --> FwdRS -.->|"corp.contoso.com"| ADC
    PDNS -.->|"VNet Link"| HubVNet
    VHub -->|"Spoke Transit"| S1 & S2
    Diag -.-> VWAN & HubVNet & ERC
    Locks -.-> VWAN & HubVNet & FW & ERC

    style FW fill:#e74c3c,color:#fff
    style RI fill:#e74c3c,color:#fff
    style Locks fill:#f39c12,color:#fff
    style Diag fill:#3498db,color:#fff
```

## Quick Links

| Page | Description |
|------|-------------|
| [[Architecture]] | Detailed architecture, design decisions, and traffic flows |
| [[Getting Started]] | Prerequisites, minimal deployment, production deployment |
| [[Configuration Reference]] | All variables, outputs, feature toggles, naming convention |
| [[Compliance]] | CIS Azure, BIO, NIS2 compliance mapping |
| [[Cost Analysis]] | Monthly costs, optimization strategies, Infracost integration |
| [[Deployment Guide]] | Step-by-step deployment with Azure DevOps |
| [[Troubleshooting]] | Common issues, validation tools, debugging |
| [[FAQ]] | Frequently asked questions |

## Module Stats

| Metric | Value |
|--------|-------|
| Terraform resources | 35 |
| Feature toggles | 7 |
| Test cases | 36 (positive + negative) |
| Security scanners | 4 (tfsec, Checkov, Trivy, TFLint) |
| Validation tools | 7 (all pass clean) |
| Compliance frameworks | 3 (CIS Azure, BIO, NIS2) |

## Built With

This module was built as a **showcase project** demonstrating professional Terraform development with AI-assisted coding:

- **Human:** Architecture decisions, requirements analysis, review
- **Claude Code:** Implementation, testing, documentation, security hardening
- **Result:** Enterprise-grade module in a single development session
