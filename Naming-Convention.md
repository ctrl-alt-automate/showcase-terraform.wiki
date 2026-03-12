# Naming Convention

## Overview

All Azure resources in the `terraform-azurerm-connectivity` module follow a standardised naming convention based on:

1. **Microsoft CAF Naming Convention** (customer-specific naming standard)
2. **Microsoft Cloud Adoption Framework** — [Abbreviation recommendations for Azure resources](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations)
3. **Microsoft CAF** — [Define your naming convention](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)

## Pattern

```
{abbreviation}-{organization}-{workload}-{environment}-{location}-{index}
```

```mermaid
flowchart LR
    A["abbreviation<br/><i>Microsoft CAF</i>"] --> B["organization<br/><i>e.g. cu</i>"]
    B --> C["workload<br/><i>e.g. connectivity</i>"]
    C --> D["environment<br/><i>e.g. prd</i>"]
    D --> E["location<br/><i>e.g. weu</i>"]
    E --> F["index<br/><i>e.g. 01</i>"]

    style A fill:#e74c3c,color:#fff
    style B fill:#3498db,color:#fff
    style C fill:#2ecc71,color:#fff
    style D fill:#f39c12,color:#fff
    style E fill:#9b59b6,color:#fff
    style F fill:#95a5a6,color:#fff
```

**Example:** `vhub-cu-connectivity-prd-weu-01`

| Component | Description | Source | Example |
|-----------|-------------|--------|---------|
| **Abbreviation** | Resource type abbreviation | Microsoft CAF | `vhub`, `afw`, `rg` |
| **Organization** | Organisation abbreviation | Customer | `cu` |
| **Workload** | Workload or subscription name | Customer | `connectivity` |
| **Environment** | Environment abbreviation | Mapped (see below) | `prd`, `acc`, `dev`, `tst` |
| **Location** | Azure region abbreviation | Mapped (see below) | `weu`, `neu` |
| **Index** | Instance number | Customer | `01`, `02` |

### Resource Groups

Resource Groups include an additional sub-component suffix describing the main resource hosted:

```
rg-{organization}-{workload}-{environment}-{location}-{index}-{component}
```

**Example:** `rg-cu-connectivity-prd-weu-01-hub-networking`

---

## Environment Abbreviations

| Full Name | Abbreviation | Usage |
|-----------|-------------|-------|
| `prod` | `prd` | Production |
| `acc` | `acc` | Acceptance |
| `dev` | `dev` | Development |
| `test` | `tst` | Testing |

## Location Abbreviations

| Azure Region | Abbreviation |
|-------------|-------------|
| `westeurope` | `weu` |
| `northeurope` | `neu` |
| `eastus` | `eus` |
| `eastus2` | `eus2` |
| `westus` | `wus` |
| `westus2` | `wus2` |
| `centralus` | `cus` |
| `southcentralus` | `scus` |
| `uksouth` | `uks` |
| `ukwest` | `ukw` |
| `germanywestcentral` | `gwc` |
| `swedencentral` | `swc` |
| `francecentral` | `frc` |
| `switzerlandnorth` | `swn` |

---

## Module Variables

The naming convention is controlled by these input variables:

```hcl
module "connectivity" {
  source = "github.com/ctrl-alt-automate/showcase-terraform?ref=v2.0.0"

  organization   = "cu"            # Organisation abbreviation
  workload_name  = "connectivity"  # Workload name (default)
  environment    = "prod"          # Mapped to "prd" internally
  location       = "westeurope"    # Mapped to "weu" internally
  instance_index = "01"            # Instance number (default)
  # ...
}
```

Environment and location are provided as full names for clarity in `.tfvars` files and mapped to abbreviations internally in `locals.tf`.

---

## Complete Resource Naming Table

### Resources with Microsoft CAF Abbreviations

| Azure Resource | Terraform Resource | CAF Abbreviation | Example Name |
|---------------|-------------------|-----------------|-------------|
| Resource Group | `azurerm_resource_group` | `rg` | `rg-cu-connectivity-prd-weu-01-hub-networking` |
| Virtual WAN | `azurerm_virtual_wan` | `vwan` | `vwan-cu-connectivity-prd-weu-01` |
| Virtual Hub | `azurerm_virtual_hub` | `vhub` | `vhub-cu-connectivity-prd-weu-01` |
| Virtual Network | `azurerm_virtual_network` | `vnet` | `vnet-cu-connectivity-prd-weu-01` |
| Network Security Group | `azurerm_network_security_group` | `nsg` | `nsg-cu-connectivity-prd-weu-01-dns-resolver` |
| Azure Firewall | `azurerm_firewall` | `afw` | `afw-cu-connectivity-prd-weu-01` |
| Firewall Policy | `azurerm_firewall_policy` | `afwp` | `afwp-cu-connectivity-prd-weu-01` |
| DNS Private Resolver | `azurerm_private_dns_resolver` | `dnspr` | `dnspr-cu-connectivity-prd-weu-01` |
| DNS Forwarding Ruleset | `azurerm_private_dns_resolver_dns_forwarding_ruleset` | `dnsfrs` | `dnsfrs-cu-connectivity-prd-weu-01` |
| ExpressRoute Gateway | `azurerm_express_route_gateway` | `ergw` | `ergw-cu-connectivity-prd-weu-01` |
| ExpressRoute Circuit | `azurerm_express_route_circuit` | `erc` | `erc-cu-connectivity-prd-weu-01` |

### Resources with Derived Abbreviations

These resources do not have official Microsoft CAF abbreviations. Abbreviations were derived from the parent resource or logical convention:

| Azure Resource | Terraform Resource | Abbreviation | Example Name | Derivation |
|---------------|-------------------|-------------|-------------|-----------|
| Virtual Hub Connection | `azurerm_virtual_hub_connection` | `vhubcn` | `vhubcn-cu-connectivity-prd-weu-01-hub` | `vhub` + `cn` (connection) |
| FW Rule Collection Group | `azurerm_firewall_policy_rule_collection_group` | `afwrcg` | `afwrcg-cu-connectivity-prd-weu-01-default` | `afw` + `rcg` |
| Routing Intent | `azurerm_virtual_hub_routing_intent` | `ri` | `ri-cu-connectivity-prd-weu-01` | Common abbreviation |
| DNS Resolver Inbound EP | `azurerm_private_dns_resolver_inbound_endpoint` | `dnspr-...-in` | `dnspr-cu-connectivity-prd-weu-01-in` | CAF: `in` suffix |
| DNS Resolver Outbound EP | `azurerm_private_dns_resolver_outbound_endpoint` | `dnspr-...-out` | `dnspr-cu-connectivity-prd-weu-01-out` | CAF: `out` suffix |
| DNS Forwarding Rule | `azurerm_private_dns_resolver_forwarding_rule` | `dnsfr` | `dnsfr-cu-connectivity-prd-weu-01-ad-domain` | `dnsfrs` without `s` |
| DNS Forwarding VNet Link | `azurerm_private_dns_resolver_virtual_network_link` | `dnsfrs-...-link` | `dnsfrs-cu-connectivity-prd-weu-01-link` | Parent + `link` |
| Private DNS Zone | `azurerm_private_dns_zone` | *(domain name)* | `privatelink.vaultcore.azure.net` | CAF: use domain name |
| Private DNS Zone VNet Link | `azurerm_private_dns_zone_virtual_network_link` | `pdnslnk` | `pdnslnk-cu-connectivity-prd-weu-01-keyvault` | `pdns` + `lnk` |
| ExpressRoute Connection | `azurerm_express_route_connection` | `ercn` | `ercn-cu-connectivity-prd-weu-01` | `erc` + `n` (connection) |
| Diagnostic Setting | `azurerm_monitor_diagnostic_setting` | `diag-` | `diag-afw-cu-connectivity-prd-weu-01` | Prefix + resource name |
| Management Lock | `azurerm_management_lock` | `lock-` | `lock-vwan-cu-connectivity-prd-weu-01` | Prefix + resource name |

---

## Naming Across Environments

```mermaid
flowchart TB
    subgraph DEV["Development"]
        D1["vwan-cu-connectivity-dev-weu-01"]
        D2["vhub-cu-connectivity-dev-weu-01"]
        D3["afw-cu-connectivity-dev-weu-01"]
    end

    subgraph ACC["Acceptance"]
        A1["vwan-cu-connectivity-acc-weu-01"]
        A2["vhub-cu-connectivity-acc-weu-01"]
        A3["afw-cu-connectivity-acc-weu-01"]
    end

    subgraph PRD["Production"]
        P1["vwan-cu-connectivity-prd-weu-01"]
        P2["vhub-cu-connectivity-prd-weu-01"]
        P3["afw-cu-connectivity-prd-weu-01"]
    end

    style DEV fill:#3498db,color:#fff
    style ACC fill:#f39c12,color:#fff
    style PRD fill:#e74c3c,color:#fff
```

## Implementation

The naming convention is implemented centrally in `locals.tf`:

```hcl
locals {
  env_abbreviations = {
    prod = "prd"
    acc  = "acc"
    dev  = "dev"
    test = "tst"
  }
  env_abbr = local.env_abbreviations[var.environment]

  location_abbreviations = {
    westeurope  = "weu"
    northeurope = "neu"
    # ... additional regions
  }
  loc_abbr = lookup(local.location_abbreviations, var.location, ...)

  # Base: {organization}-{workload}-{env}-{location}-{index}
  name_base = "${var.organization}-${var.workload_name}-${local.env_abbr}-${local.loc_abbr}-${var.instance_index}"

  # Resource names: {abbreviation}-{name_base}
  names = {
    virtual_wan     = "vwan-${local.name_base}"
    virtual_hub     = "vhub-${local.name_base}"
    firewall        = "afw-${local.name_base}"
    firewall_policy = "afwp-${local.name_base}"
    # ...
  }
}
```

All resource files reference `local.names.*` or compose names from `local.name_base`, ensuring a single source of truth for naming.

## References

| Document | URL |
|----------|-----|
| Microsoft CAF — Resource Abbreviations | [learn.microsoft.com](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations) |
| Microsoft CAF — Define your naming convention | [learn.microsoft.com](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming) |
| Azure Naming Tool | [github.com/mspnp](https://github.com/mspnp/AzureNamingTool) |

---

*Naming convention implemented on 2026-03-06. Based on Microsoft CAF Naming Convention and Microsoft CAF Abbreviation Recommendations.*
