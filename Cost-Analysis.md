# Cost Analysis

## Overview

Cost awareness is a **first-class concern** in the `terraform-azurerm-connectivity` module. Every resource is gated behind an `enable_*` feature toggle, allowing teams to deploy only what they need for each environment. This eliminates waste and gives finance teams predictable, per-environment cost baselines.

This page provides a transparent breakdown of Azure consumption costs for the connectivity infrastructure, optimization strategies, and tooling to keep costs under control as the platform evolves.

> **Pricing basis:** Azure West Europe (Netherlands) region, EUR pricing, pay-as-you-go rates as of March 2026. Actual costs vary based on traffic volume, data processing, and negotiated Enterprise Agreement discounts.

---

## Monthly Cost Breakdown

### Minimal Configuration (Dev/Test)

Deployed with `enable_expressroute = false` — suitable for development, testing, and showcase environments.

```hcl
enable_firewall           = true
enable_routing_intent     = true
enable_dns_resolver       = true
enable_private_dns_zones  = true
enable_expressroute       = false   # Not needed in non-production
enable_resource_locks     = false   # Dev environment
```

| Resource | SKU / Tier | Monthly Cost (EUR) |
|----------|-----------|-------------------|
| Azure Firewall | Standard (AZFW_Hub) | ~EUR 1,100 |
| Virtual Hub | Standard | ~EUR 230 |
| DNS Private Resolver | 2 endpoints (in + out) | ~EUR 165 |
| Private DNS Zones | 2 zones | ~EUR 1 |
| VNet, Subnets, NSGs | — | EUR 0 |
| **Total** | | **~EUR 1,496/month** |

### Complete Configuration (Production)

Deployed with all features enabled — full Secured Hub with ExpressRoute and optional IDPS.

```hcl
enable_firewall           = true
enable_routing_intent     = true
enable_dns_resolver       = true
enable_private_dns_zones  = true
enable_expressroute       = true    # On-premises connectivity
enable_resource_locks     = true    # Protect critical infrastructure
```

| Resource | SKU / Tier | Monthly Cost (EUR) |
|----------|-----------|-------------------|
| Azure Firewall | Standard (AZFW_Hub) | ~EUR 1,100 |
| Azure Firewall | Premium (if IDPS enabled) | ~EUR 1,650 |
| Virtual Hub | Standard | ~EUR 230 |
| ExpressRoute Gateway | 1 scale unit | ~EUR 320 |
| ExpressRoute Circuit | Equinix Amsterdam, 50 Mbps | ~EUR 110 |
| DNS Private Resolver | 2 endpoints (in + out) | ~EUR 165 |
| Private DNS Zones | 2+ zones | ~EUR 1 |
| **Total (Standard Firewall)** | | **~EUR 1,926/month** |
| **Total (Premium Firewall + IDPS)** | | **~EUR 2,476/month** |

> **Note:** The Premium Firewall SKU is required only when `firewall.idps_mode` is set to `"Alert"` or `"Deny"`. The module validates this via a lifecycle precondition.

---

## Cost Distribution

```mermaid
pie title Monthly Cost Distribution — Production (Standard Firewall)
    "Azure Firewall" : 1100
    "ExpressRoute Gateway" : 320
    "Virtual Hub" : 230
    "DNS Private Resolver" : 165
    "ExpressRoute Circuit" : 110
    "Private DNS Zones" : 1
```

---

## Cost per Environment

Not every environment requires the same feature set. The table below shows a recommended configuration per environment to balance security, functionality, and cost.

| Feature | Dev | Acceptatie (ACC) | Productie (Prod) |
|---------|-----|-------------------|-------------------|
| `enable_firewall` | `true` | `true` | `true` |
| `enable_routing_intent` | `true` | `true` | `true` |
| `enable_dns_resolver` | `true` | `true` | `true` |
| `enable_private_dns_zones` | `true` | `true` | `true` |
| `enable_expressroute` | `false` | `true` | `true` |
| `enable_resource_locks` | `false` | `false` | `true` |
| Firewall SKU | Standard | Standard | Standard / Premium |
| IDPS | — | — | Alert or Deny |
| **Estimated Monthly Cost** | **~EUR 1,496** | **~EUR 1,926** | **~EUR 1,926 – 2,476** |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#3498db'}}}%%
xychart-beta
    title "Monthly Cost per Environment (EUR)"
    x-axis ["Dev/Test", "Acceptatie", "Prod (Standard)", "Prod (Premium)"]
    y-axis "EUR per month" 0 --> 3000
    bar [1496, 1926, 1926, 2476]
```

### Annual Cost Summary

| Environment | Monthly (EUR) | Annual (EUR) |
|-------------|--------------|-------------|
| Dev/Test | ~1,496 | ~17,952 |
| Acceptatie | ~1,926 | ~23,112 |
| Productie (Standard) | ~1,926 | ~23,112 |
| Productie (Premium) | ~2,476 | ~29,712 |
| **3-env total (Standard)** | **~5,348** | **~64,176** |
| **3-env total (Premium prod)** | **~5,898** | **~70,776** |

---

## Cost Optimization Strategies

### 1. Disable ExpressRoute in Non-Production

The single largest savings for non-production environments. ExpressRoute Gateway + Circuit adds ~EUR 430/month.

```hcl
enable_expressroute = false   # Saves ~EUR 430/month
```

### 2. Use Standard Firewall SKU Where Possible

Premium SKU adds ~EUR 550/month for IDPS capability. Use Standard for environments that do not require deep packet inspection.

```hcl
firewall = {
  sku_tier         = "Standard"   # EUR 1,100 vs EUR 1,650 for Premium
  threat_intel_mode = "Deny"      # Threat intelligence remains active on Standard
  idps_mode        = null         # No IDPS on Standard
}
```

### 3. Right-size ExpressRoute Bandwidth

Start with the minimum bandwidth tier and scale up as traffic patterns are established.

```hcl
expressroute = {
  circuit_bandwidth_in_mbps = 50    # Start small (EUR 110/month)
  # 100 Mbps = ~EUR 175/month
  # 200 Mbps = ~EUR 300/month
}
```

### 4. Limit Private DNS Zones

Each Private DNS Zone costs ~EUR 0.50/month — negligible individually, but deploy only what is needed.

```hcl
private_dns_zones = [
  "privatelink.vaultcore.azure.net",         # Key Vault
  "privatelink.we.backup.windowsazure.com",  # Backup
  # Add zones only as Private Endpoints are deployed
]
```

### 5. Leverage Enterprise Agreement Discounts

The costs above are pay-as-you-go rates. Enterprise Agreement (EA) or Microsoft Customer Agreement (MCA) customers typically receive:

- **5–15%** discount on networking resources
- **Azure Reservations** for ExpressRoute Gateways (1- or 3-year commit)
- **Azure Savings Plan** for compute-adjacent services

### 6. Deploy to a Single Region

This module targets West Europe. Multi-region deployments double the connectivity cost. Consider Active/Passive DR patterns rather than Active/Active to reduce baseline costs.

---

## Running Infracost Locally

[Infracost](https://www.infracost.io/) provides cost estimates directly from Terraform code — no deployment required.

### Quick Start

```bash
# Full cost breakdown of the module
make cost

# Cost estimate for minimal configuration
infracost breakdown --path examples/minimal

# Cost estimate for complete configuration
infracost breakdown --path examples/complete

# Cost impact of changes (before vs after)
infracost diff --path .
```

### Sample Output

```
Project: terraform-azurerm-connectivity (examples/minimal)

 Name                                          Monthly Qty  Unit         Monthly Cost

 azurerm_firewall.this[0]
 +- Deployment (Standard)                              730  hours          EUR 1,100.00
 +- Data processed                           Monthly cost depends on usage

 azurerm_virtual_hub.this[0]
 +- Deployment                                         730  hours            EUR 230.00

 azurerm_private_dns_resolver.this[0]
 +- Inbound endpoint                                   730  hours             EUR 82.50
 +- Outbound endpoint                                  730  hours             EUR 82.50

 OVERALL TOTAL                                                             EUR 1,496.00
```

---

## CI/CD Integration

Infracost is integrated as **Stage 5** in the Azure DevOps pipeline (`azure-pipelines.yml`), running automatically on every pull request.

```mermaid
flowchart LR
    S1["Stage 1<br/>Validate<br/><i>fmt, validate, lint</i>"]
    S2["Stage 2<br/>Security<br/><i>tfsec, checkov, trivy</i>"]
    S3["Stage 3<br/>Test<br/><i>terraform test</i>"]
    S4["Stage 4<br/>Docs<br/><i>terraform-docs</i>"]
    S5["Stage 5<br/>Cost<br/><i>Infracost</i>"]

    S1 --> S2 --> S3 --> S4 --> S5

    style S5 fill:#27ae60,color:#fff
```

### What the Pipeline Provides

| Output | Description |
|--------|-------------|
| **Cost breakdown** | Per-resource monthly cost estimate |
| **Cost diff** | Delta vs main branch (shows cost impact of changes) |
| **PR comment** | Automatic cost comment on pull requests |
| **Threshold alerts** | Configurable alerts for cost increases above a threshold |

This ensures that no pull request is merged without the team understanding its cost implications.

---

## Live Deployment Cost

The module was deployed to a live Azure subscription on 2026-03-05 for validation (see [[Deployment Results]]). The deployment used the minimal configuration, ran for approximately one hour, and was destroyed immediately after validation.

| Item | Detail |
|------|--------|
| **Configuration** | `examples/minimal` (ExpressRoute disabled) |
| **Resources deployed** | 25 |
| **Deployment duration** | ~55 minutes |
| **Time resources were live** | ~1 hour |
| **Total cost** | **< EUR 3** |

This demonstrates that even enterprise-grade connectivity infrastructure can be validated safely and affordably using Infrastructure as Code practices.

---

## Key Takeaways

| Principle | Implementation |
|-----------|---------------|
| **Pay only for what you need** | Feature toggles (`enable_*`) disable entire resource groups |
| **Shift-left on cost** | Infracost in CI/CD catches cost changes before merge |
| **Right-size per environment** | Dev/Test at EUR 1,496 vs Production at EUR 1,926–2,476 |
| **No surprises** | Transparent pricing, documented per resource and per environment |
| **Continuous optimization** | Review Infracost reports monthly, adjust configurations as needed |

---

**Next:** [[Deployment Guide]] | **Previous:** [[Compliance]]
