# Configuration Reference

## Feature Toggles

All major features can be independently enabled or disabled:

| Toggle | Type | Default | Controls |
|--------|------|---------|----------|
| `enable_firewall` | `bool` | `true` | Azure Firewall + Policy + Rule Collection Groups |
| `enable_routing_intent` | `bool` | `true` | Virtual Hub Routing Intent (requires `enable_firewall`) |
| `enable_expressroute` | `bool` | `true` | ExpressRoute Gateway + Circuit + Peering + Connection |
| `enable_dns_resolver` | `bool` | `true` | DNS Private Resolver + Forwarding Ruleset |
| `enable_private_dns_zones` | `bool` | `true` | Private DNS Zones + VNet Links |
| `enable_resource_locks` | `bool` | `false` | CanNotDelete locks on critical resources |
| `log_analytics_workspace_id` | `string` | `null` | Diagnostic Settings (when set) |

### Feature Dependencies

```mermaid
flowchart LR
    FW["enable_firewall"] --> RI["enable_routing_intent"]
    FW --> FW_LOCK["Firewall Lock"]
    ER["enable_expressroute"] --> ER_LOCK["ER Circuit Lock"]
    LOCKS["enable_resource_locks"] --> FW_LOCK & ER_LOCK & VWAN_LOCK["VWAN Lock"]
    LAW["log_analytics_workspace_id"] --> DIAG["Diagnostic Settings"]
```

> **Note:** `enable_routing_intent` only takes effect when `enable_firewall = true`. The module validates this with a lifecycle precondition.

## Naming Convention

All resources follow the pattern: **`{abbreviation}-{organization}-{workload_name}-{environment}-{location}-{index}`**

| Resource | Abbreviation | Example |
|----------|-------------|---------|
| Resource Group | `rg` | `rg-cu-connectivity-prd-weu-01` |
| Virtual WAN | `vwan` | `vwan-cu-connectivity-prd-weu-01` |
| Virtual Hub | `vhub` | `vhub-cu-connectivity-prd-weu-01` |
| Hub VNet | `vnet` | `vnet-cu-connectivity-prd-weu-01` |
| Azure Firewall | `afw` | `afw-cu-connectivity-prd-weu-01` |
| Firewall Policy | `afwp` | `afwp-cu-connectivity-prd-weu-01` |
| Rule Collection Group | `afwp-rcg-{key}` | `afwp-rcg-cu-connectivity-prd-weu-01-platform` |
| Routing Intent | `ri` | `ri-cu-connectivity-prd-weu-01` |
| ExpressRoute GW | `ergw` | `ergw-cu-connectivity-prd-weu-01` |
| ExpressRoute Circuit | `erc` | `erc-cu-connectivity-prd-weu-01` |
| ExpressRoute Connection | `ercn` | `ercn-cu-connectivity-prd-weu-01` |
| DNS Resolver | `dnspr` | `dnspr-cu-connectivity-prd-weu-01` |
| DNS Inbound Endpoint | `dnspr-...-in` | `dnspr-cu-connectivity-prd-weu-01-in` |
| DNS Outbound Endpoint | `dnspr-...-out` | `dnspr-cu-connectivity-prd-weu-01-out` |
| DNS Forwarding Ruleset | `dnsfrs` | `dnsfrs-cu-connectivity-prd-weu-01` |
| DNS Forwarding Rule | `dnsfr-...-{key}` | `dnsfr-cu-connectivity-prd-weu-01-corp_contoso_com` |
| NSG | `nsg` | `nsg-cu-connectivity-prd-weu-01-dns_resolver` |
| Diagnostic Setting | `diag` | `diag-cu-connectivity-prd-weu-01-afw` |
| Resource Lock | `lock` | `lock-cu-connectivity-prd-weu-01-vwan` |
| Private DNS Zone Link | `pdnslnk-...-{key}` | `pdnslnk-cu-connectivity-prd-weu-01-keyvault` |
| Hub VNet Connection | `vhubcn-...-hub` | `vhubcn-cu-connectivity-prd-weu-01-hub` |

## Environments

The `environment` variable accepts these values:

| Value | Use Case |
|-------|----------|
| `prod` | Production environment |
| `acc` | Acceptance / staging |
| `dev` | Development |
| `test` | Testing / QA |

## Outputs

### Individual Resource Outputs

| Output | Type | Conditional |
|--------|------|-------------|
| `virtual_wan_id` | `string` | Always |
| `virtual_wan_name` | `string` | Always |
| `virtual_hub_id` | `string` | Always |
| `virtual_hub_name` | `string` | Always |
| `hub_virtual_network_id` | `string` | Always |
| `hub_virtual_network_name` | `string` | Always |
| `hub_subnet_ids` | `map(string)` | Always |
| `resource_group_names` | `map(string)` | Always |
| `resource_group_ids` | `map(string)` | Always |
| `firewall_id` | `string` | `enable_firewall` |
| `firewall_private_ip` | `string` | `enable_firewall` |
| `firewall_policy_id` | `string` | `enable_firewall` |
| `firewall_public_ips` | `list(string)` | `enable_firewall` |
| `routing_intent_id` | `string` | `enable_firewall && enable_routing_intent` |
| `expressroute_gateway_id` | `string` | `enable_expressroute` |
| `expressroute_circuit_id` | `string` | `enable_expressroute` |
| `expressroute_circuit_service_key` | `string` (sensitive) | `enable_expressroute` |
| `private_dns_zone_ids` | `map(string)` | `enable_private_dns_zones` |
| `private_dns_zone_names` | `map(string)` | `enable_private_dns_zones` |
| `dns_resolver_id` | `string` | `enable_dns_resolver` |
| `dns_resolver_inbound_ip` | `string` | `enable_dns_resolver` |
| `dns_forwarding_ruleset_id` | `string` | `enable_dns_resolver` |
| `nsg_ids` | `map(string)` | Always (empty if none) |

### Deployment Summary Output

The `deployment_summary` output provides a structured overview:

```
deployment_summary.module           → organization, workload_name, environment, location, instance_index, name_base
deployment_summary.features         → firewall, routing_intent, expressroute, dns_resolver, ...
deployment_summary.network          → virtual_hub_prefix, hub_vnet_space, subnet_count, ...
deployment_summary.security         → firewall_sku_tier, threat_intel_mode, idps_enabled, ...
deployment_summary.compliance       → cis_azure_v2_threat_intel, bio_network_filtering, zero_trust_routing, ...
deployment_summary.expressroute     → provider_name, peering_location, bandwidth_mbps, ...
```

## Cross-Variable Validation

The module validates variable combinations at plan time:

### Preconditions (plan-time, hard gate)

| Validation | Resource | Error |
|------------|----------|-------|
| IDPS requires Premium | `azurerm_firewall_policy` | "IDPS requires firewall.sku_tier to be 'Premium'" |
| DNS resolver subnet keys exist | `azurerm_private_dns_resolver` | "inbound_subnet_key must exist in hub_virtual_network.subnets" |
| Routing intent requires firewall | `azurerm_virtual_hub_routing_intent` | "Routing intent requires enable_firewall to be true" |
| FastPath requires ErGw3Az | `azurerm_express_route_connection` | "ExpressRoute FastPath requires at least 10 gateway scale_units" |

### Postconditions (apply-time, validates provisioned state)

| Validation | Resource | Error |
|------------|----------|-------|
| Firewall received private IP | `azurerm_firewall` | "Firewall did not receive a private IP address from the Virtual Hub" |
| Routing Intent has 2 policies | `azurerm_virtual_hub_routing_intent` | "Must have exactly 2 policies (Internet + Private)" |
| DNS Resolver on hub VNet | `azurerm_private_dns_resolver` | "DNS Private Resolver is not associated with the hub VNet" |

### Continuous Validation (check blocks, warning-only)

| Check | Scope | Warning |
|-------|-------|---------|
| Threat intel is Deny | Firewall enabled | "Deviates from CIS Azure v2.0 / BIO compliance" |
| DNS proxy enabled | Firewall enabled | "Required for FQDN-based rules and Private DNS Zone resolution" |
| VWAN type is Standard | Always | "Basic does not support Firewall, Routing Intent, or ExpressRoute" |
| Firewall AZ redundancy | Firewall enabled | "Deploy across at least 2 AZs for high availability (3 AZs for 99.99% SLA)" |
| Hub routing capacity | Always | "Hub routing infrastructure units below 2 — hub routers take ~25 min to scale" |

## File Structure

```
.
├── main.tf                  # Module entry point (index)
├── variables.tf             # All input variables
├── locals.tf                # Naming convention
├── outputs.tf               # All outputs + deployment_summary
├── versions.tf              # Terraform + provider constraints
├── resource_groups.tf       # Resource Groups (for_each)
├── virtual_wan.tf           # Virtual WAN, Virtual Hub, VNet Connection
├── network.tf               # Hub VNet, Subnets, NSGs
├── firewall.tf              # Firewall Policy + IDPS, Azure Firewall, Rules
├── routing_intent.tf        # Routing Intent (Internet + Private)
├── dns.tf                   # DNS Zones, Resolver, Forwarding
├── expressroute.tf          # ER Gateway, Circuit, Peering, Connection
├── diagnostics.tf           # Diagnostic Settings (Log Analytics)
├── resource_locks.tf        # CanNotDelete locks
├── checks.tf                # Continuous validation (check blocks)
├── tests/                   # 49 native test cases
├── examples/                # Minimal + Complete examples (incl. backend.tf)
├── Makefile                 # Developer workflow
├── azure-pipelines.yml      # CI/CD pipeline
└── README.md                # Auto-generated docs
```
