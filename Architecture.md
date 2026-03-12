# Architecture

## CAF Connectivity Subscription

This module implements the **Connectivity Subscription** pattern from the [Microsoft Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/connectivity-to-azure). The Connectivity Subscription is one of the three platform subscriptions in a CAF Landing Zone:

```mermaid
flowchart TB
    subgraph Tenant["Azure AD Tenant"]
        MG["Management Groups"]
    end

    subgraph Platform["Platform Subscriptions"]
        MGMT["Management<br/><i>Logging, Monitoring</i>"]
        CONN["Connectivity<br/><i>This Module</i>"]
        IDENT["Identity<br/><i>AD DCs, Key Vault</i>"]
    end

    subgraph LandingZones["Landing Zone Subscriptions"]
        LZ1["Application LZ 1"]
        LZ2["Application LZ 2"]
        LZ3["Application LZ N"]
    end

    Tenant --> Platform
    Tenant --> LandingZones
    CONN -.->|"Hub-Spoke"| LandingZones

    style CONN fill:#e74c3c,color:#fff
```

## Design Decisions

| Decision | Choice | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| Connectivity model | **Virtual WAN** | Hub-spoke VNet peering | Managed routing, built-in ER/VPN, automatic transit, simpler at scale |
| Hub security | **Secured Virtual Hub** | Standalone Firewall | Native integration, routing intent support, centralised inspection |
| Routing | **Routing Intent** | UDR-based routing | Declarative, Microsoft-managed, covers Internet + Private traffic |
| On-premises | **ExpressRoute** | Site-to-site VPN | Private, low-latency, required by CU for production workloads |
| DNS | **DNS Private Resolver** | DNS VMs (IaaS) | PaaS, no patching, native Azure integration, built-in HA |
| AD DNS | **Forwarding Ruleset** | Conditional forwarders on DNS VMs | Integrates with DNS Resolver, centrally managed |
| Module approach | **Custom** | Azure Verified Modules (AVM) | Full control, simpler, organisation-specific requirements |
| Firewall SKU | **Standard** (default) | Premium | Premium available via toggle for IDPS; Standard sufficient for most use cases |
| Threat intel | **Deny** (default) | Alert | CIS/BIO compliance, blocks known-malicious traffic by default |

## Why Virtual WAN?

CU chose Virtual WAN over traditional hub-spoke VNet peering for these reasons:

```mermaid
flowchart LR
    subgraph Traditional["Hub-Spoke VNet Peering"]
        HUB["Hub VNet"]
        S1A["Spoke 1"] ---|"Peering"| HUB
        S2A["Spoke 2"] ---|"Peering"| HUB
        S3A["Spoke 3"] ---|"Peering"| HUB
        S1A -.-x|"No transit"| S2A
    end

    subgraph VWAN["Virtual WAN"]
        VHUB["Virtual Hub"]
        S1B["Spoke 1"] -->|"Auto"| VHUB
        S2B["Spoke 2"] -->|"Auto"| VHUB
        S3B["Spoke 3"] -->|"Auto"| VHUB
        S1B <-->|"Transit"| S2B
    end

    style VHUB fill:#2ecc71,color:#fff
    style HUB fill:#e74c3c,color:#fff
```

| Capability | Hub-Spoke | Virtual WAN |
|------------|-----------|-------------|
| Spoke-to-spoke routing | Manual UDRs required | Automatic via Virtual Hub |
| ExpressRoute integration | Gateway in Hub VNet | Built-in gateway |
| Routing management | Manual route tables | Managed by Microsoft |
| Scale | Limited by peerings | Designed for scale |
| Operational complexity | High | Low |

## Traffic Flows

### Internet Traffic (with Routing Intent)

```mermaid
sequenceDiagram
    participant VM as Spoke VM
    participant VHub as Virtual Hub
    participant FW as Azure Firewall
    participant Internet as Internet

    VM->>VHub: Outbound traffic
    VHub->>FW: Routing Intent (InternetTrafficPolicy)
    FW->>FW: Threat Intelligence check
    FW->>FW: IDPS inspection (if Premium)
    FW->>Internet: Allowed traffic
    FW--xVM: Blocked (known malicious)
```

### Private Traffic (Spoke-to-Spoke)

```mermaid
sequenceDiagram
    participant S1 as Spoke VNet 1
    participant VHub as Virtual Hub
    participant FW as Azure Firewall
    participant S2 as Spoke VNet 2

    S1->>VHub: Traffic to Spoke 2
    VHub->>FW: Routing Intent (PrivateTrafficPolicy)
    FW->>FW: Rule evaluation
    FW->>VHub: Allowed traffic
    VHub->>S2: Delivered
```

### DNS Resolution (Hybrid)

```mermaid
sequenceDiagram
    participant VM as Spoke VM
    participant DNS_In as DNS Resolver<br/>Inbound
    participant DNS_Out as DNS Resolver<br/>Outbound
    participant FwdRS as Forwarding<br/>Ruleset
    participant AD as On-Premises<br/>AD DNS DC

    VM->>DNS_In: Resolve server.corp.contoso.com
    DNS_In->>DNS_Out: Forward (outbound)
    DNS_Out->>FwdRS: Match rule: corp.contoso.com
    FwdRS->>AD: Forward to 10.x.x.x:53
    AD-->>FwdRS: Response
    FwdRS-->>VM: Resolved IP
```

### ExpressRoute Connectivity

```mermaid
sequenceDiagram
    participant OnPrem as On-Premises Router
    participant Circuit as ExpressRoute Circuit
    participant ERGW as ER Gateway
    participant VHub as Virtual Hub
    participant Spoke as Spoke VNet

    OnPrem->>Circuit: BGP peering (ASN exchange)
    Circuit->>ERGW: Private Peering
    ERGW->>VHub: Route advertisement
    VHub->>Spoke: Transit routing
    Note over OnPrem,Spoke: Private, low-latency path<br/>No public internet exposure
```

## Resource Dependency Graph

```mermaid
flowchart TD
    RG["Resource Groups"] --> VWAN["Virtual WAN"]
    RG --> VNET["Hub VNet"]
    RG --> ERC["ER Circuit"]

    VWAN --> VHUB["Virtual Hub"]
    VHUB --> FW["Firewall"]
    VHUB --> ERGW["ER Gateway"]
    VHUB --> CONN["Hub VNet Connection"]
    VHUB --> RI["Routing Intent"]

    FW --> FWP["Firewall Policy"]
    FW --> RI
    FWP --> RCG["Rule Collection Groups"]
    FWP --> IDPS["IDPS Config"]

    VNET --> SUBNET["Subnets"]
    SUBNET --> NSG_ASSOC["NSG Associations"]
    SUBNET --> DNS_R["DNS Resolver"]

    DNS_R --> DNS_IN["Inbound Endpoint"]
    DNS_R --> DNS_OUT["Outbound Endpoint"]
    DNS_OUT --> FWD_RS["Forwarding Ruleset"]
    FWD_RS --> FWD_RULES["Forwarding Rules"]

    VNET --> CONN
    VNET --> PDZ_LINK["DNS Zone VNet Links"]

    RG --> PDZ["Private DNS Zones"]
    PDZ --> PDZ_LINK

    ERC --> ERP["ER Peering"]
    ERP --> ER_CONN["ER Connection"]
    ERGW --> ER_CONN

    RG --> NSG["NSGs"]
    NSG --> NSG_ASSOC

    style RI fill:#e74c3c,color:#fff
    style FW fill:#e74c3c,color:#fff
    style FWP fill:#e74c3c,color:#fff
```

## Security Layers

The module implements defence-in-depth with multiple security layers:

| Layer | Implementation | Purpose |
|-------|---------------|---------|
| **Network segmentation** | Virtual WAN + Spoke VNets | Isolate workloads |
| **Traffic inspection** | Azure Firewall + Routing Intent | Inspect all traffic |
| **Threat intelligence** | Firewall threat intel = Deny | Block known threats |
| **Intrusion detection** | IDPS (Premium SKU) | Detect attack patterns |
| **DNS security** | Private Resolver + Forwarding | No public DNS exposure |
| **Private connectivity** | ExpressRoute | No internet path to on-premises |
| **Access control** | NSGs on subnets | Layer 4 filtering |
| **Deletion protection** | Resource Locks | Prevent accidental deletion |
| **Monitoring** | Diagnostic Settings | Detect anomalies |
| **Continuous validation** | Check blocks (`checks.tf`) | Warn on config deviations |
| **Postconditions** | Lifecycle postconditions | Validate provisioned state |

> **Important:** NSGs and UDRs do **not** apply to Private Endpoints. Traffic to Private Link resources bypasses network security controls. Use Azure Firewall FQDN rules and resource firewalls as compensating controls.
