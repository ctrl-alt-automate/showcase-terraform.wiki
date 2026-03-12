# Module Comparison: Custom vs Azure Verified Modules

## Overview

When designing the Connectivity Subscription module for Contoso University (CU), Fabrikam evaluated two fundamentally different approaches:

1. **Custom module** — purpose-built by Fabrikam for CU's specific requirements
2. **Azure Verified Modules (AVM)** — Microsoft's standardised, community-maintained Terraform modules

Both are legitimate, production-worthy approaches. This page documents the analysis that informed CU's decision, presenting each approach's strengths and trade-offs objectively. The goal is not to declare a winner, but to help teams make an informed choice based on their own context.

> **Note:** Azure Verified Modules are a significant investment by Microsoft in the Terraform ecosystem. They represent best-practice Azure resource configuration and are an excellent choice for many organisations. This comparison is specific to CU's requirements.

---

## Feature Comparison

| Aspect | Custom Module (Fabrikam) | Azure Verified Modules (Microsoft) |
|--------|----------------------|-----------------------------------|
| **Scope** | Complete connectivity stack as one unit | Individual resource modules (one per resource type) |
| **Composition** | Single module call with 7 `enable_*` toggles | Compose 5-8 AVM modules together |
| **Code complexity** | ~800 lines across 12 domain-split files | Thousands of lines per AVM module (vWAN module alone: 2000+ lines) |
| **Customisation** | Full control; organisation-specific defaults and naming | Generic; designed for broad applicability |
| **Unused features** | None — every parameter serves a CU requirement | Many parameters unused (generic modules cover all scenarios) |
| **Learning curve** | Read once, understand entire connectivity stack | Must learn each AVM module's interface separately |
| **Testing** | 36 native Terraform tests with `mock_provider` | AVM has its own test framework (Terratest + CI) |
| **Documentation** | 12-page wiki + compliance matrix + deployment guide | Terraform Registry docs + examples per module |
| **Provider version** | `azurerm ~> 4.0` (single pin) | Varies per AVM module; version alignment required |
| **Naming convention** | Centralised in `locals.tf`: `{abbreviation}-{org}-{workload}-{env}-{location}-{index}` | Per-module naming; must coordinate across modules |
| **Compliance mapping** | CIS Azure v2.0, BIO, NIS2 — explicitly mapped | CIS (partial coverage, per-module) |
| **Update cycle** | Team-controlled; release when ready | Microsoft release cycle; updates may introduce breaking changes |
| **Dependencies** | Zero external module dependencies | Module interdependencies; version pinning required |
| **Validation pipeline** | 7 tools + Infracost (integrated) | AVM CI validated by Microsoft; consumer must build own pipeline |
| **Opinionated defaults** | Yes — CIS/BIO compliant out of the box | Minimal defaults; consumer must set security parameters |

---

## Architecture Comparison

### Custom Module: Single Entry Point

One module call deploys the entire connectivity stack. The caller provides parameters; the module handles resource orchestration internally.

```mermaid
flowchart TB
    subgraph Root["Root Configuration"]
        VARS["terraform.tfvars<br/><i>Environment parameters</i>"]
    end

    subgraph Module["terraform-azurerm-connectivity"]
        direction TB
        RG["Resource Groups"]
        VWAN["Virtual WAN + Hub"]
        FW["Azure Firewall + Policy"]
        RI["Routing Intent"]
        DNS["DNS Resolver + Zones"]
        ER["ExpressRoute"]
        DIAG["Diagnostics"]
        LOCKS["Resource Locks"]
    end

    VARS -->|"Single module call<br/>7 feature toggles"| Module

    RG --> VWAN --> FW --> RI
    RG --> DNS
    RG --> ER
    VWAN -.-> DIAG
    FW -.-> DIAG
    ER -.-> DIAG
    VWAN -.-> LOCKS
    FW -.-> LOCKS

    style Module fill:#2ecc71,color:#fff,stroke:#27ae60
    style Root fill:#3498db,color:#fff
```

**Root module code (simplified):**

```hcl
module "connectivity" {
  source = "github.com/ctrl-alt-automate/showcase-terraform?ref=v1.0.0"

  organization           = "cu"
  workload_name          = "connectivity"
  environment            = "prod"
  location               = "westeurope"
  instance_index         = "01"
  enable_virtual_wan     = true
  enable_firewall        = true
  enable_dns             = true
  enable_expressroute    = true
  enable_resource_locks  = true

  firewall = {
    sku_tier          = "Premium"
    threat_intel_mode = "Deny"
    idps_mode         = "Deny"
  }
}
```

### AVM Approach: Multiple Module Composition

The same connectivity stack requires multiple AVM module calls, each configured independently, with explicit cross-references between them.

```mermaid
flowchart TB
    subgraph Root["Root Configuration"]
        VARS["terraform.tfvars"]
    end

    subgraph Modules["AVM Module Calls"]
        M1["avm-res-network-virtualwan"]
        M2["avm-res-network-virtualhub"]
        M3["avm-res-network-firewallpolicy"]
        M4["avm-res-network-azurefirewall"]
        M5["avm-res-network-virtualnetwork"]
        M6["avm-res-network-dnsresolver"]
        M7["avm-res-network-expressroutecircuit"]
        M8["avm-res-network-privatednszones"]
    end

    VARS --> M1 & M2 & M3 & M4 & M5 & M6 & M7 & M8

    M1 -->|"vwan_id"| M2
    M2 -->|"hub_id"| M4
    M3 -->|"policy_id"| M4
    M2 -->|"hub_id"| M7
    M5 -->|"vnet_id"| M6
    M5 -->|"vnet_id"| M8

    style Modules fill:#e67e22,color:#fff,stroke:#d35400
    style Root fill:#3498db,color:#fff
```

**Root module code (simplified):**

```hcl
module "vwan" {
  source  = "Azure/avm-res-network-virtualwan/azurerm"
  version = "~> 0.2"
  name                = "vwan-cu-connectivity-prd-weu-01"
  resource_group_name = azurerm_resource_group.connectivity.name
  location            = "westeurope"
}

module "vhub" {
  source  = "Azure/avm-res-network-virtualhub/azurerm"
  version = "~> 0.1"
  name                = "vhub-cu-connectivity-prd-weu-01"
  resource_group_name = azurerm_resource_group.connectivity.name
  virtual_wan_id      = module.vwan.resource_id
  address_prefix      = "10.0.0.0/23"
  location            = "westeurope"
}

module "firewall_policy" {
  source  = "Azure/avm-res-network-firewallpolicy/azurerm"
  version = "~> 0.2"
  name                = "afwp-cu-connectivity-prd-weu-01"
  resource_group_name = azurerm_resource_group.connectivity.name
  location            = "westeurope"
  sku                 = "Premium"
  threat_intel_mode   = "Deny"
}

module "firewall" {
  source  = "Azure/avm-res-network-azurefirewall/azurerm"
  version = "~> 0.3"
  name                = "afw-cu-connectivity-prd-weu-01"
  resource_group_name = azurerm_resource_group.connectivity.name
  virtual_hub_id      = module.vhub.resource_id
  firewall_policy_id  = module.firewall_policy.resource_id
  sku_tier            = "Premium"
  location            = "westeurope"
}

# ... plus DNS Resolver, ExpressRoute, Private DNS Zones,
#     Routing Intent, Diagnostics, Resource Locks, NSGs ...
```

---

## Code Complexity

| Metric | Custom Module | AVM Approach |
|--------|:------------:|:------------:|
| Module source blocks in root | **1** | **5-8** |
| Lines of root configuration | ~30 | ~200+ |
| Cross-module references | 0 (internal) | 8-12 (explicit wiring) |
| Version pins to manage | 1 | 5-8 |
| Naming coordination | Centralised (`locals.tf`) | Manual per module |
| Feature toggle complexity | 7 booleans | Conditional module blocks or `count` |
| Provider version alignment | Single `~> 4.0` | Must verify compatibility across modules |

### Maintenance Burden Over Time

```mermaid
graph LR
    subgraph Custom["Custom Module Updates"]
        C1["Update 1 module source"]
        C2["Run 36 tests"]
        C3["Deploy"]
    end

    subgraph AVM["AVM Module Updates"]
        A1["Check each AVM module for updates"]
        A2["Verify version compatibility"]
        A3["Update 5-8 version pins"]
        A4["Test cross-module integration"]
        A5["Resolve breaking changes"]
        A6["Deploy"]
    end

    C1 --> C2 --> C3
    A1 --> A2 --> A3 --> A4 --> A5 --> A6

    style C1 fill:#2ecc71,color:#fff
    style C2 fill:#2ecc71,color:#fff
    style C3 fill:#2ecc71,color:#fff
    style A1 fill:#e67e22,color:#fff
    style A2 fill:#e67e22,color:#fff
    style A3 fill:#e67e22,color:#fff
    style A4 fill:#e67e22,color:#fff
    style A5 fill:#e67e22,color:#fff
    style A6 fill:#e67e22,color:#fff
```

---

## Strengths of Each Approach

### Custom Module Strengths

| Strength | Detail |
|----------|--------|
| **Simplicity** | One module call, 7 toggles, done |
| **Organisation-specific defaults** | `threat_intel_mode = "Deny"`, centralised naming, BIO-compliant out of the box |
| **Compliance mapping** | CIS Azure v2.0, BIO, NIS2 explicitly mapped to module features |
| **Full ownership** | Team controls release cycle, breaking changes, deprecations |
| **Zero dependencies** | No external modules — nothing breaks outside team's control |
| **Integrated testing** | 36 tests covering the full stack as a unit |
| **Operational simplicity** | One state, one plan, one apply for the entire connectivity stack |

### AVM Strengths

| Strength | Detail |
|----------|--------|
| **Microsoft-maintained** | Backed by Microsoft engineering; follows Azure best practices |
| **Broad coverage** | Modules available for nearly every Azure resource type |
| **Community support** | Active community, issues, PRs, discussions on GitHub |
| **No development cost** | Modules are ready-made; no custom code to write |
| **Feature depth** | Every resource parameter exposed; covers edge cases |
| **Reference architecture alignment** | Designed to implement CAF reference architectures |
| **Continuous updates** | New Azure features reflected quickly in AVM modules |
| **Standardised interface** | Consistent patterns (naming, tagging, diagnostics) across all AVM modules |

---

## When to Choose Custom

A custom module is a strong fit when:

- **Organisation-specific requirements** dominate the design (naming conventions, compliance frameworks, security defaults)
- **Strict compliance mapping** is needed — the team must trace every control to a module feature
- **The team wants full ownership** over the module lifecycle, including when and how updates are applied
- **A simpler codebase** is preferred — fewer moving parts, less version management
- **The connectivity stack is well-defined** and unlikely to change shape frequently
- **Operational teams** benefit from a single, well-documented module rather than composing multiple

---

## When to Choose AVM

Azure Verified Modules are a strong fit when:

- **Standard Azure deployments** where defaults are acceptable and customisation is minimal
- **The team does not want to maintain module code** — leveraging community maintenance is a strategic choice
- **Broad feature coverage is needed** — AVM modules expose every possible configuration parameter
- **Following Microsoft reference implementations** closely (CAF Enterprise-Scale, ALZ)
- **Multiple Azure services** need modules (AVM covers compute, storage, databases, networking, and more)
- **Rapid prototyping** — AVM modules get a deployment running quickly without writing custom code
- **The team is comfortable** managing multi-module composition and version alignment

---

## Decision Framework

```mermaid
flowchart TD
    START["Choosing a Module Approach"] --> Q1

    Q1{"Organisation-specific<br/>compliance requirements<br/>(BIO, NIS2)?"}
    Q1 -->|"Yes"| Q2
    Q1 -->|"No"| Q5

    Q2{"Need explicit control-to-code<br/>traceability?"}
    Q2 -->|"Yes"| Q3
    Q2 -->|"No"| Q5

    Q3{"Team has capacity to<br/>maintain custom module?"}
    Q3 -->|"Yes"| CUSTOM["Custom Module"]
    Q3 -->|"No"| HYBRID["Hybrid: Custom wrapper<br/>around AVM modules"]

    Q5{"Following CAF/ALZ<br/>reference architecture<br/>closely?"}
    Q5 -->|"Yes"| Q6
    Q5 -->|"No"| Q7

    Q6{"Comfortable managing<br/>5-8 module versions?"}
    Q6 -->|"Yes"| AVM["Azure Verified Modules"]
    Q6 -->|"No"| HYBRID

    Q7{"Standard Azure deployment<br/>without heavy customisation?"}
    Q7 -->|"Yes"| AVM
    Q7 -->|"No"| CUSTOM

    style CUSTOM fill:#2ecc71,color:#fff
    style AVM fill:#3498db,color:#fff
    style HYBRID fill:#9b59b6,color:#fff
    style START fill:#34495e,color:#fff
```

---

## Hybrid Approach (Honourable Mention)

There is a middle ground: wrapping AVM modules inside a custom composition module. This gives the organisation a stable, opinionated interface while leveraging AVM for individual resource management.

```mermaid
flowchart TB
    subgraph Custom["Custom Composition Module"]
        direction TB
        INTERFACE["Simplified Interface<br/><i>Organisation-specific variables</i>"]

        subgraph Internal["Internal AVM Calls"]
            A1["avm-res-network-virtualwan"]
            A2["avm-res-network-azurefirewall"]
            A3["avm-res-network-dnsresolver"]
        end

        INTERFACE --> Internal
    end

    CALLER["Root Configuration"] -->|"Single module call"| Custom

    style Custom fill:#9b59b6,color:#fff,stroke:#8e44ad
    style CALLER fill:#3498db,color:#fff
```

**Trade-off:** You get the simplified interface of a custom module, but inherit AVM's version management complexity internally. This approach works well when teams want to standardise on AVM but need an organisational abstraction layer.

---

## CU's Decision

Contoso University chose the **custom module approach** after evaluating both options. The deciding factors:

| Factor | Weight | Verdict |
|--------|--------|---------|
| BIO/NIS2 compliance mapping | High | Custom — explicit, auditable mapping not available in AVM |
| Operational simplicity | High | Custom — single module, single state, predictable |
| Naming convention | Medium | Custom — centralised in `locals.tf`, organisation-specific pattern |
| Team ownership | Medium | Custom — release cycle controlled by Fabrikam/CU team |
| Code readability | Medium | Custom — ~800 lines vs thousands across AVM modules |
| No external dependencies | Medium | Custom — nothing breaks outside team's control |
| Microsoft alignment | Low | AVM — closer to reference architecture (acceptable trade-off) |
| Community maintenance | Low | AVM — CU prefers controlled updates over automatic ones |

This decision is **context-specific**. A different organisation with different compliance requirements, team capacity, or architectural preferences might reasonably choose AVM.

---

## Key Takeaway

This is not a question of "better or worse." Both approaches produce production-ready Azure infrastructure. The right choice depends on:

- **Who you are** — your compliance obligations, team structure, and operational preferences
- **What you need** — standard deployment vs. organisation-specific requirements
- **How you work** — preference for ownership vs. leveraging community-maintained code

CU needed organisation-specific compliance, simpler operations, and full control. A custom module was the right tool for that job.

---

## References

| Resource | URL |
|----------|-----|
| Azure Verified Modules | [azure.github.io/Azure-Verified-Modules](https://azure.github.io/Azure-Verified-Modules/) |
| AVM Terraform Modules | [registry.terraform.io/namespaces/Azure](https://registry.terraform.io/namespaces/Azure) |
| AVM GitHub Organisation | [github.com/Azure](https://github.com/Azure) |
| CAF Enterprise-Scale | [github.com/Azure/Enterprise-Scale](https://github.com/Azure/Enterprise-Scale) |
| CAF Terraform Landing Zones | [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/terraform-landing-zone) |
| This Module Repository | [github.com/ctrl-alt-automate/showcase-terraform](https://github.com/ctrl-alt-automate/showcase-terraform) |

---

*Comparison performed on 2026-03-06. AVM module versions and features may have changed since this analysis.*
