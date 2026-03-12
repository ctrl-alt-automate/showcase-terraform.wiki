# Terraform Dependency Graph

## Overview

This page visualizes the resource dependency graph of the `terraform-azurerm-connectivity` module, generated from `terraform graph`. The graph shows how 35 resources are interconnected across 6 domains.

## Resource Dependency Graph

```mermaid
flowchart BT
    subgraph RG["Resource Groups"]
        rg["azurerm_resource_group.this<br/><i>for_each: 4 groups</i>"]
    end

    subgraph VWAN["Virtual WAN"]
        vwan["azurerm_virtual_wan.this"]
        vhub["azurerm_virtual_hub.this"]
        conn["azurerm_virtual_hub_connection.hub_vnet"]
    end

    subgraph FW["Firewall"]
        fwp["azurerm_firewall_policy.this"]
        fw["azurerm_firewall.this"]
        fwrcg["azurerm_firewall_policy_rule_collection_group.this"]
        ri["azurerm_virtual_hub_routing_intent.this"]
    end

    subgraph NET["Networking"]
        vnet["azurerm_virtual_network.hub"]
        subnet["azurerm_subnet.this<br/><i>for_each</i>"]
        nsg["azurerm_network_security_group.this<br/><i>for_each</i>"]
        nsg_assoc["azurerm_subnet_nsg_association.this<br/><i>for_each</i>"]
    end

    subgraph DNS["DNS"]
        resolver["azurerm_private_dns_resolver.this"]
        in_ep["azurerm_private_dns_resolver_inbound_endpoint.this"]
        out_ep["azurerm_private_dns_resolver_outbound_endpoint.this"]
        fwd_rs["azurerm_private_dns_resolver_dns_forwarding_ruleset.this"]
        fwd_rule["azurerm_private_dns_resolver_forwarding_rule.this"]
        fwd_link["azurerm_private_dns_resolver_virtual_network_link.this"]
        pdz["azurerm_private_dns_zone.this<br/><i>for_each</i>"]
        pdz_link["azurerm_private_dns_zone_virtual_network_link.this<br/><i>for_each</i>"]
    end

    subgraph ER["ExpressRoute"]
        er_gw["azurerm_express_route_gateway.this"]
        er_cir["azurerm_express_route_circuit.this"]
        er_peer["azurerm_express_route_circuit_peering.private"]
        er_conn["azurerm_express_route_connection.this"]
    end

    %% Core dependencies
    vwan --> rg
    vnet --> rg
    fwp --> rg
    nsg --> rg
    er_cir --> rg
    pdz --> rg

    vhub --> vwan
    conn --> vhub
    conn --> vnet

    fw --> vhub
    fw --> fwp
    fwrcg --> fwp
    ri --> fw

    subnet --> vnet
    nsg_assoc --> nsg
    nsg_assoc --> subnet

    resolver --> vnet
    in_ep --> resolver
    in_ep --> subnet
    out_ep --> resolver
    out_ep --> subnet
    fwd_rs --> out_ep
    fwd_rule --> fwd_rs
    fwd_link --> fwd_rs
    pdz_link --> pdz
    pdz_link --> vnet

    er_gw --> vhub
    er_peer --> er_cir
    er_conn --> er_gw
    er_conn --> er_peer

    style rg fill:#95a5a6,color:#fff
    style fw fill:#e74c3c,color:#fff
    style ri fill:#e67e22,color:#fff
    style vhub fill:#3498db,color:#fff
    style vwan fill:#9b59b6,color:#fff
    style resolver fill:#2ecc71,color:#fff
    style er_gw fill:#1abc9c,color:#fff
```

## Dependency Chain Analysis

The longest dependency chain determines the **minimum deployment time**:

```mermaid
flowchart LR
    RG["Resource Group<br/>~14s"] --> VWAN["Virtual WAN<br/>~12s"] --> VHUB["Virtual Hub<br/>~21m"] --> FW["Azure Firewall<br/>~17m"] --> RI["Routing Intent<br/>~13m"]

    style RG fill:#2ecc71,color:#fff
    style VWAN fill:#2ecc71,color:#fff
    style VHUB fill:#e74c3c,color:#fff
    style FW fill:#e74c3c,color:#fff
    style RI fill:#e67e22,color:#fff
```

**Critical path**: `Resource Group` -> `Virtual WAN` -> `Virtual Hub` -> `Azure Firewall` -> `Routing Intent` = **~51 minutes**

Resources off the critical path deploy in parallel (DNS, VNet, NSGs) and complete while the Virtual Hub is still provisioning.

## Resource Count by Domain

```mermaid
pie title 35 Resources by Domain
    "Networking (VNet, Subnets, NSGs)" : 5
    "Virtual WAN (WAN, Hub, Connection)" : 3
    "Firewall (Policy, FW, Rules, Intent)" : 4
    "DNS (Resolver, Zones, Forwarding)" : 8
    "ExpressRoute (GW, Circuit, Peering)" : 4
    "Diagnostics (7 resources)" : 7
    "Resource Locks (5 resources)" : 5
    "Resource Groups (4 groups)" : 1
```

## Parallelism

Terraform deploys resources in parallel where the dependency graph allows. The module's structure enables significant parallelism:

| Phase | Resources (parallel) | Wait for |
|-------|---------------------|----------|
| 1 | 4 Resource Groups | Nothing |
| 2 | Virtual WAN, Hub VNet, Firewall Policy, NSGs, DNS Zones | Resource Groups |
| 3 | Virtual Hub, Subnets, DNS Resolver | Phase 2 resources |
| 4 | Hub VNet Connection, Azure Firewall, DNS Endpoints, Zone VNet Links | Virtual Hub, Subnets |
| 5 | Routing Intent, Forwarding Ruleset | Azure Firewall, DNS Outbound |
| 6 | ExpressRoute Gateway | Virtual Hub |
| 7 | ExpressRoute Connection | ER Gateway + ER Peering |
| 8 | Diagnostic Settings, Resource Locks | Their respective resources |

## How to Generate

```bash
# Generate DOT graph
terraform graph > graph.dot

# Render to SVG (requires Graphviz)
terraform graph | dot -Tsvg > graph.svg

# Render to PNG
terraform graph | dot -Tpng > graph.png
```
