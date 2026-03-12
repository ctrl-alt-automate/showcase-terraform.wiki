# Architecture Decision Records

## Overview

This page documents the key architecture decisions made during the design and implementation of the `terraform-azurerm-connectivity` module for Contoso University (CU). Each decision follows the standard [ADR format](https://adr.github.io/) established by Michael Nygard.

Architecture Decision Records (ADRs) capture the context, rationale, and consequences of significant design choices. They serve as a historical record for future maintainers and auditors, answering the question: *"Why was it built this way?"*

## Decision Timeline

```mermaid
timeline
    title Architecture Decisions — terraform-azurerm-connectivity
    section Foundation
        ADR-001 : Virtual WAN over Hub-Spoke
        ADR-002 : No Azure Verified Modules
        ADR-009 : Domain-Split File Organization
    section Security
        ADR-003 : Secured Hub + Routing Intent
        ADR-006 : Threat Intelligence Deny
        ADR-010 : Resource Locks Disabled by Default
    section Connectivity
        ADR-004 : ExpressRoute without VPN
        ADR-005 : DNS Private Resolver
    section Engineering
        ADR-007 : Parameter-Driven Module
        ADR-008 : Terraform Native Tests
        ADR-011 : WAF Module-Scope Alignment
```

## Summary Table

| ADR | Title | Status | Category | Impact |
|-----|-------|--------|----------|--------|
| [ADR-001](#adr-001-virtual-wan-over-hub-spoke-vnet-peering) | Virtual WAN over Hub-Spoke VNet Peering | Accepted | Architecture | High |
| [ADR-002](#adr-002-no-azure-verified-modules-avm) | No Azure Verified Modules (AVM) | Accepted | Engineering | Medium |
| [ADR-003](#adr-003-secured-virtual-hub-with-routing-intent) | Secured Virtual Hub with Routing Intent | Accepted | Security | High |
| [ADR-004](#adr-004-expressroute-without-vpn-backup) | ExpressRoute without VPN Backup | Accepted | Connectivity | High |
| [ADR-005](#adr-005-dns-private-resolver-over-dns-vms) | DNS Private Resolver over DNS VMs | Accepted | Architecture | Medium |
| [ADR-006](#adr-006-threat-intelligence-default-deny) | Threat Intelligence Default Deny | Accepted | Security | Medium |
| [ADR-007](#adr-007-parameter-driven-module-with-enable_-booleans) | Parameter-Driven Module with enable_* Booleans | Accepted | Engineering | High |
| [ADR-008](#adr-008-terraform-native-tests-with-mock_provider) | Terraform Native Tests with mock_provider | Accepted | Testing | Medium |
| [ADR-009](#adr-009-domain-split-file-organization) | Domain-Split File Organization | Accepted | Engineering | Low |
| [ADR-010](#adr-010-resource-locks-disabled-by-default) | Resource Locks Disabled by Default | Accepted | Operations | Low |
| [ADR-011](#adr-011-waf-module-scope-alignment) | WAF Module-Scope Alignment | Accepted | Engineering | Medium |

## Decision Flow

```mermaid
flowchart TD
    REQ["CU Requirements<br/><i>Managed networking, zero-trust,<br/>hybrid DNS, on-premises connectivity</i>"]

    REQ --> NET{"Connectivity Model?"}
    NET -->|"Managed routing,<br/>built-in gateways"| ADR1["ADR-001<br/>Virtual WAN"]
    NET -.->|"Rejected"| HS["Hub-Spoke VNet Peering"]

    REQ --> MOD{"Module Approach?"}
    MOD -->|"Full control,<br/>simpler code"| ADR2["ADR-002<br/>Custom Resources"]
    MOD -.->|"Rejected"| AVM["Azure Verified Modules"]

    ADR1 --> SEC{"Hub Security?"}
    SEC -->|"Zero-trust,<br/>all traffic inspected"| ADR3["ADR-003<br/>Secured Hub +<br/>Routing Intent"]

    ADR1 --> CONN{"On-Premises?"}
    CONN -->|"Private, low-latency,<br/>redundant provider"| ADR4["ADR-004<br/>ExpressRoute Only"]
    CONN -.->|"Rejected"| VPN["VPN Backup"]

    ADR1 --> DNS{"DNS Strategy?"}
    DNS -->|"PaaS, no VM mgmt,<br/>native integration"| ADR5["ADR-005<br/>DNS Private Resolver"]
    DNS -.->|"Rejected"| DNSVM["Windows DNS VMs"]

    ADR3 --> TI["ADR-006<br/>Threat Intel = Deny"]

    ADR2 --> ENG{"Module Design?"}
    ENG --> ADR7["ADR-007<br/>enable_* Booleans"]
    ENG --> ADR9["ADR-009<br/>Domain-Split Files"]
    ENG --> ADR8["ADR-008<br/>Native Tests"]

    ADR7 --> ADR10["ADR-010<br/>Locks Off by Default"]

    style ADR1 fill:#2ecc71,color:#fff
    style ADR2 fill:#2ecc71,color:#fff
    style ADR3 fill:#e74c3c,color:#fff
    style ADR4 fill:#3498db,color:#fff
    style ADR5 fill:#3498db,color:#fff
    style ADR6 fill:#e74c3c,color:#fff
    style TI fill:#e74c3c,color:#fff
    style ADR7 fill:#9b59b6,color:#fff
    style ADR8 fill:#9b59b6,color:#fff
    style ADR9 fill:#9b59b6,color:#fff
    style ADR10 fill:#f39c12,color:#fff
    style HS fill:#95a5a6,color:#fff
    style AVM fill:#95a5a6,color:#fff
    style VPN fill:#95a5a6,color:#fff
    style DNSVM fill:#95a5a6,color:#fff
```

---

## ADR-001: Virtual WAN over Hub-Spoke VNet Peering

**Date:** 2026-02-01
**Status:** Accepted
**Category:** Architecture
**Deciders:** CU Platform Team, Fabrikam

### Context

CU requires a central networking hub that supports:

- Managed routing between spoke VNets (landing zones)
- Built-in ExpressRoute and VPN gateway integration
- Automatic spoke-to-spoke transit without manual UDR management
- Scale to 50+ spoke VNets as cloud adoption grows

Azure offers two connectivity models:

1. **Traditional Hub-Spoke** — A hub VNet with manually peered spoke VNets, requiring UDRs for transit routing and self-managed gateways
2. **Virtual WAN** — A Microsoft-managed hub that provides automatic routing, built-in gateways, and native spoke transit

### Decision

Use **Azure Virtual WAN (Standard SKU)** as the connectivity backbone.

### Consequences

**Positive:**
- Microsoft-managed routing eliminates manual UDR tables for spoke-to-spoke traffic
- Built-in ExpressRoute and VPN gateway slots simplify on-premises connectivity
- Automatic spoke-to-spoke transit via the Virtual Hub
- Scalable architecture designed for enterprise growth
- Native integration with Azure Firewall as a Secured Virtual Hub
- Routing Intent support (not available with traditional hub-spoke)

**Negative:**
- Higher base cost compared to a simple hub VNet (Virtual Hub has hourly billing)
- Less granular control over routing — Microsoft manages the route tables
- Some advanced networking scenarios (e.g., NVAs in the hub) have limitations
- Vendor lock-in to the Virtual WAN service and its feature cadence

**Related:** ADR-003 (Secured Hub), ADR-004 (ExpressRoute)

---

## ADR-002: No Azure Verified Modules (AVM)

**Date:** 2026-02-01
**Status:** Accepted
**Category:** Engineering
**Deciders:** CU Platform Team, Fabrikam

### Context

Microsoft publishes [Azure Verified Modules (AVM)](https://azure.github.io/Azure-Verified-Modules/) — pre-built, tested Terraform modules for Azure resources. The AVM Virtual WAN module (`avm-ptn-virtualwan`) covers Virtual WAN, Firewall, and related resources.

However, the AVM modules are designed to cover every possible scenario, resulting in:

- Extremely complex variable structures with deep nesting
- Hundreds of optional parameters, most irrelevant to CU's use case
- Opaque internal logic that is difficult to audit or extend
- Rapid versioning that can introduce breaking changes

### Decision

Build the module using **custom `azurerm_*` resources only**, without AVM dependencies.

### Consequences

**Positive:**
- Full control over resource configuration and naming
- Simpler, more readable code tailored to CU requirements
- No dependency on external module versioning or breaking changes
- Easier to audit for compliance (CIS, BIO, NIS2)
- Module can be used as a showcase/learning tool

**Negative:**
- Must implement and maintain all resource configurations ourselves
- No benefit from AVM community testing and bug fixes
- Must track azurerm provider changes independently
- Initial development effort is higher

**Related:** ADR-007 (Parameter-Driven Module), ADR-009 (File Organization)

---

## ADR-003: Secured Virtual Hub with Routing Intent

**Date:** 2026-02-01
**Status:** Accepted
**Category:** Security
**Deciders:** CU Platform Team, Fabrikam

### Context

CU's security policy requires a **zero-trust network model**: all traffic (Internet-bound and inter-spoke private traffic) must be inspected by a centralised security appliance before being allowed or denied.

Azure offers two approaches:

1. **Static UDR routing** — Manually create route tables that force traffic through a firewall, maintaining separate UDR rules per spoke
2. **Routing Intent** — A Virtual WAN feature that declaratively forces all Internet and Private traffic through the hub's Azure Firewall, with Microsoft managing the underlying routes

### Decision

Deploy **Azure Firewall inside the Virtual Hub** (Secured Virtual Hub pattern) with **Routing Intent** enabled for both `InternetTraffic` and `PrivateTraffic` policies.

### Consequences

**Positive:**
- All traffic is forced through Azure Firewall — no bypass path exists
- Declarative configuration: two policy toggles replace dozens of UDR entries
- Microsoft manages the route propagation automatically
- Meets CIS Azure 6.4 (forced tunneling) and BIO U.09.1 (traffic filtering)
- IDPS inspection available when using Premium SKU

**Negative:**
- All traffic incurs Firewall processing cost (no "free" spoke-to-spoke path)
- Firewall becomes a single point of throughput — must size appropriately
- Cannot selectively exclude specific traffic from inspection
- Routing Intent is not compatible with certain custom routing scenarios

**Related:** ADR-001 (Virtual WAN), ADR-006 (Threat Intelligence)

---

## ADR-004: ExpressRoute without VPN Backup

**Date:** 2026-02-01
**Status:** Accepted
**Category:** Connectivity
**Deciders:** CU Platform Team, Fabrikam

### Context

CU requires private connectivity between on-premises data centres and Azure. Microsoft's [well-architected framework recommends](https://learn.microsoft.com/en-us/azure/expressroute/designing-for-disaster-recovery-with-expressroute-privatepeering) using a site-to-site VPN as a failover path for ExpressRoute.

However, CU's ExpressRoute provider (Equinix) offers:

- Geographically redundant circuits (Amsterdam + secondary location)
- Dual physical paths per circuit (primary + secondary peering)
- 99.95% SLA at the provider level

Adding VPN as a backup introduces additional complexity: VPN Gateway deployment, BGP configuration, failover routing, and ongoing maintenance.

### Decision

Deploy **ExpressRoute only** without a site-to-site VPN backup.

### Consequences

**Positive:**
- Simpler architecture with fewer components to manage
- No VPN Gateway cost (significant monthly savings)
- No BGP failover complexity between ExpressRoute and VPN
- Provider-level redundancy is sufficient for CU's availability requirements
- Private, low-latency path with no public internet exposure

**Negative:**
- Risk accepted: if both Equinix circuits fail simultaneously, no Azure connectivity
- Does not follow Microsoft's recommended practice for maximum resilience
- No quick-deploy fallback option during extended outages
- VPN backup cannot be added later without module changes (though `enable_vpn` could be added)

**Risk Mitigation:** Equinix provides contractual SLA guarantees with financial penalties for downtime. CU's risk assessment concluded that dual-circuit provider redundancy is sufficient.

**Related:** ADR-001 (Virtual WAN)

---

## ADR-005: DNS Private Resolver over DNS VMs

**Date:** 2026-02-01
**Status:** Accepted
**Category:** Architecture
**Deciders:** CU Platform Team, Fabrikam

### Context

CU runs Windows Active Directory domain controllers in the Identity subscription. Azure workloads need to resolve both:

- **Azure Private DNS zones** (e.g., `privatelink.blob.core.windows.net`) for Private Endpoints
- **On-premises AD DNS zones** (e.g., `corp.contoso.com`) for domain-joined resources

The traditional approach uses Windows DNS VMs deployed in the hub VNet, configured with conditional forwarders. This approach requires:

- VM provisioning, patching, and monitoring
- High availability via multiple VMs + load balancer
- OS-level firewall and DNS service management

Azure DNS Private Resolver is a fully managed PaaS service that provides inbound and outbound DNS endpoints without any VMs.

### Decision

Use **Azure DNS Private Resolver** with inbound and outbound endpoints, combined with a **DNS Forwarding Ruleset** for on-premises AD DNS zones.

### Consequences

**Positive:**
- No VM management, patching, or OS-level maintenance
- Built-in high availability (Microsoft-managed)
- Native integration with Azure Private DNS Zones
- DNS Forwarding Ruleset provides centrally managed conditional forwarding
- Lower operational burden for CU's platform team
- PaaS pricing model (no VM compute costs)

**Negative:**
- Less flexibility than full DNS server (no custom DNS plugins or logging)
- Forwarding Ruleset has a limit on the number of rules (though sufficient for CU)
- Requires dedicated subnets (delegated to `Microsoft.Network/dnsResolvers`)
- Relatively newer Azure service compared to battle-tested DNS VMs

**Related:** ADR-001 (Virtual WAN), ADR-003 (Routing Intent)

---

## ADR-006: Threat Intelligence Default Deny

**Date:** 2026-02-01
**Status:** Accepted
**Category:** Security
**Deciders:** CU Platform Team, Fabrikam

### Context

Azure Firewall supports three threat intelligence modes:

| Mode | Behaviour |
|------|-----------|
| `Off` | No threat intelligence filtering |
| `Alert` | Log alerts for known-malicious IPs/FQDNs but allow traffic |
| `Deny` | Log alerts **and block** traffic to/from known-malicious IPs/FQDNs |

Microsoft defaults to `Alert`. However, compliance frameworks require stricter defaults:

- **CIS Azure Benchmark v2.0, Control 6.5:** *"Ensure that Azure Firewall Threat Intelligence Mode is set to Deny"*
- **BIO U.09.1:** *"Netwerk filtering via beveiligd punt"* — traffic to known threats must be blocked
- **NIS2 Article 21(d):** Network security measures must prevent known threats

### Decision

Set `threat_intel_mode = "Deny"` as the **module default**, not `"Alert"`.

### Consequences

**Positive:**
- Compliant with CIS Azure 6.5, BIO U.09.1, and NIS2 Article 21(d) out of the box
- Known-malicious traffic is blocked without requiring explicit firewall rules
- Defence-in-depth: threat intel acts as a safety net below application-level rules
- Strictest security posture by default (secure-by-default principle)

**Negative:**
- May block legitimate traffic if Microsoft's threat intelligence feed produces false positives
- Requires monitoring of blocked traffic to identify false positives
- Users must explicitly override to `"Alert"` if they prefer observation-only mode
- No granular control over which threat categories trigger blocking

**Mitigation:** The module validates the `threat_intel_mode` value and includes diagnostic settings to monitor Firewall logs for false-positive analysis.

**Related:** ADR-003 (Secured Hub), ADR-007 (Parameter-Driven Module)

---

## ADR-007: Parameter-Driven Module with enable_* Booleans

**Date:** 2026-02-01
**Status:** Accepted
**Category:** Engineering
**Deciders:** CU Platform Team, Fabrikam

### Context

CU needs a single module that supports multiple deployment scenarios:

| Environment | Components | Purpose |
|-------------|------------|---------|
| **dev** | Virtual WAN + Hub only | Cost-optimized development |
| **test** | + Firewall + DNS | Integration testing |
| **acc** | + ExpressRoute | Pre-production validation |
| **prod** | All features + Locks | Full production deployment |

Two approaches exist:

1. **Separate modules per environment** — Duplicated code, drift between environments
2. **Single module with feature toggles** — Conditional resources via `count` or `for_each`

### Decision

Implement a **single module** with **seven `enable_*` boolean variables** that conditionally deploy resources:

| Toggle | Default | Controls |
|--------|---------|----------|
| `enable_virtual_wan` | `true` | Virtual WAN, Virtual Hub |
| `enable_firewall` | `true` | Firewall, Policy, Routing Intent |
| `enable_dns` | `true` | DNS Resolver, Forwarding Ruleset |
| `enable_dns_zones` | `true` | Private DNS Zones, VNet Links |
| `enable_expressroute` | `false` | ER Gateway, Circuit, Peering |
| `enable_diagnostics` | `false` | Diagnostic Settings |
| `enable_resource_locks` | `false` | CanNotDelete Locks |

### Consequences

**Positive:**
- Single module covers all environments (dev through prod)
- No code duplication between environments
- Easy to promote configurations: change toggles and environment-specific values
- Consumers choose exactly which components to deploy
- Terraform `plan` shows only relevant resources per environment

**Negative:**
- Conditional logic (`count = var.enable_x ? 1 : 0`) adds complexity to resource references
- References between conditional resources require careful `[0]` indexing
- Implicit dependencies exist (e.g., Routing Intent requires Firewall)
- Module testing must cover all toggle combinations

**Related:** ADR-002 (Custom Resources), ADR-010 (Locks Default)

---

## ADR-008: Terraform Native Tests with mock_provider

**Date:** 2026-02-01
**Status:** Accepted
**Category:** Testing
**Deciders:** Fabrikam

### Context

The module needs automated tests that:

- Run without Azure credentials (no real infrastructure provisioned)
- Execute in CI/CD pipelines without incurring cloud costs
- Validate naming conventions, default values, conditional logic, and input validation
- Complete quickly (seconds, not minutes)

Testing approaches considered:

| Approach | Requires Azure | Cost | Speed | Coverage |
|----------|:--------------:|:----:|:-----:|----------|
| Terratest (Go) | Yes | High | Slow (minutes) | Full API validation |
| Kitchen-Terraform | Yes | High | Slow | Full API validation |
| `terraform test` + `mock_provider` | No | Free | Fast (seconds) | Plan-level validation |
| Manual `terraform plan` | Yes (for some) | Low | Medium | Ad-hoc |

### Decision

Use **Terraform's native `terraform test` command** with `mock_provider "azurerm"` to run **36 tests** covering:

- **24 positive tests** — Naming conventions, default configs, feature toggles, tags, routing intent, resource locks, diagnostics
- **5 negative tests** — Invalid environment, invalid Firewall SKU, invalid threat intel mode, invalid VLAN range, IDPS without Premium SKU
- **2 summary tests** — Deployment summary output structure
- **5 feature toggle tests** — Verify resources are created/skipped based on `enable_*` booleans

### Consequences

**Positive:**
- Tests run in CI without Azure credentials or costs
- Fast execution (under 10 seconds for all 36 tests)
- Native Terraform tooling — no external test framework dependencies
- Tests validate `plan` output: naming, counts, attribute values, validation errors
- Easy to add new tests using HCL syntax

**Negative:**
- Tests validate plan-level behaviour only, not actual Azure API responses
- Cannot detect Azure-specific issues (API errors, quota limits, region availability)
- `mock_provider` may mask provider-specific validation that occurs during `apply`
- No integration test coverage (would require Terratest or similar)

**Mitigation:** The 7-tool CI/CD pipeline (including security scanners and linting) catches issues that plan-level tests cannot. Real deployments are validated in the `dev` environment before promotion.

**Related:** ADR-007 (Parameter-Driven Module)

---

## ADR-009: Domain-Split File Organization

**Date:** 2026-02-01
**Status:** Accepted
**Category:** Engineering
**Deciders:** Fabrikam

### Context

HashiCorp's [Style Guide](https://developer.hashicorp.com/terraform/language/style) recommends `main.tf` for small modules but suggests splitting into logical groups as the codebase grows:

> *"It should be immediately clear where a maintainer can find a specific resource or data source definition."*

This module manages 35+ resources across six distinct domains (networking, firewall, DNS, ExpressRoute, diagnostics, locks). Placing everything in `main.tf` would create a 500+ line file that is difficult to navigate.

### Decision

Split resources into **domain-specific files**, each covering a logical group of related resources:

```
virtual_wan.tf       # Virtual WAN, Virtual Hub, Hub VNet Connection
network.tf           # Hub VNet, Subnets, NSGs, NSG Associations
firewall.tf          # Firewall Policy, Azure Firewall, Rule Collection Groups
routing_intent.tf    # Routing Intent (Internet + Private)
dns.tf               # DNS Resolver, Endpoints, Forwarding Ruleset, Rules, Private DNS Zones
expressroute.tf      # ER Gateway, Circuit, Peering, Connection
diagnostics.tf       # Diagnostic Settings for all resources
resource_locks.tf    # CanNotDelete Locks
```

### Consequences

**Positive:**
- Resource location is self-evident from the filename
- Clear ownership boundaries for code review
- Smaller files are easier to read, review, and diff
- Conforms to HashiCorp's guidance for larger modules
- New contributors can find and modify resources quickly

**Negative:**
- More files to manage compared to a single `main.tf`
- Cross-file references (e.g., `azurerm_firewall.this[0].id` in `routing_intent.tf`) require understanding the full module structure
- File boundaries are subjective — reasonable people might split differently

**Related:** ADR-002 (Custom Resources)

---

## ADR-010: Resource Locks Disabled by Default

**Date:** 2026-02-01
**Status:** Accepted
**Category:** Operations
**Deciders:** CU Platform Team, Fabrikam

### Context

Azure Resource Locks (`CanNotDelete`) prevent accidental deletion of critical infrastructure such as Virtual WANs, Firewalls, and ExpressRoute circuits. However, they also:

- Block legitimate `terraform destroy` operations
- Prevent resource recreation during infrastructure changes
- Require elevated permissions (`Microsoft.Authorization/locks/*`) to manage
- Complicate CI/CD pipelines that tear down and rebuild environments

In development and test environments, locks create friction. In production, they provide essential protection.

### Decision

Set `enable_resource_locks = false` by default. Production deployments must **explicitly opt in** by setting `enable_resource_locks = true`.

### Consequences

**Positive:**
- Development and test environments work without lock-related friction
- `terraform destroy` works cleanly in non-production environments
- CI/CD pipelines do not require lock management permissions
- Explicit opt-in ensures teams consciously choose to enable locks

**Negative:**
- Production environments are unprotected by default until the toggle is enabled
- Relies on the team remembering to enable locks in `prod.tfvars`
- No automated enforcement that production must have locks enabled

**Mitigation:** The `examples/complete/` example demonstrates `enable_resource_locks = true`, and the [[Deployment Guide]] explicitly lists it as a production requirement. A CI/CD policy check could enforce this in the future.

**Related:** ADR-007 (Parameter-Driven Module)

---

## ADR-011: WAF Module-Scope Alignment

**Date:** 2026-03-12
**Status:** Accepted
**Category:** Engineering
**Deciders:** CU Platform Team, Fabrikam

### Context

A systematic validation against the Microsoft Well-Architected Framework (WAF) service guides for Azure Firewall, Virtual WAN, and ExpressRoute identified 7 gaps where the module did not expose configurable parameters for WAF-recommended settings. After verification, 3 were already implemented (`shared_key`, `scale_units`, `dns_proxy_enabled`). Four gaps remained:

1. **Firewall Availability Zones** — Azure Firewall supports zone-redundant deployment across 3 AZs for a 99.99% SLA, but the module did not expose the `zones` parameter
2. **Hub Routing Preference** — Virtual Hub supports `ExpressRoute`, `VpnGateway`, or `ASPath` routing preference, but the module hardcoded the default without exposing it
3. **Hub Routing Infrastructure Units** — Virtual Hub's `virtual_router_auto_scale_min_capacity` controls pre-provisioned routing capacity (avoids ~25 min cold-start scaling), but was not exposed
4. **ExpressRoute FastPath** — Gateway bypass for latency-sensitive VM workloads (requires ErGw3Az tier, >= 10 scale units), not exposed

### Decision

Add all 4 parameters as `optional()` fields in their respective variable objects with **production-safe defaults**:

| Parameter | Default | Rationale |
|-----------|---------|-----------|
| `firewall.zones` | `["1","2","3"]` | Maximum SLA, WAF Reliability recommendation |
| `virtual_hub.hub_routing_preference` | `"ExpressRoute"` | Aligned with CU's ExpressRoute-first connectivity |
| `virtual_hub.virtual_router_auto_scale_min_capacity` | `2` | Azure minimum, prevents under-provisioning |
| `expressroute_connection.enable_fastpath` | `false` | Requires ErGw3Az, opt-in for qualifying deployments |

Additionally:
- 2 new check blocks for continuous validation (AZ redundancy, hub capacity)
- 1 lifecycle precondition (FastPath requires scale_units >= 10)
- 13 new tests (36 → 49 total)
- Deployment summary enriched with WAF compliance fields

### Consequences

**Positive:**
- Zero breaking changes — all parameters are `optional()` with backward-compatible defaults
- WAF compliance coverage increases from 14 to 18 conformant items
- Check blocks provide ongoing warnings if suboptimal configurations are used
- FastPath precondition prevents misconfiguration (ErGw3Az requirement)
- Deployment summary now includes WAF compliance indicators

**Negative:**
- Slight increase in variable complexity (4 new optional fields)
- Check block warnings may surface during `terraform plan` for existing deployments using single-zone Firewalls
- FastPath requires Premium ExpressRoute tier (ErGw3Az) which is significantly more expensive

**Related:** ADR-003 (Secured Hub), ADR-004 (ExpressRoute), ADR-007 (Parameter-Driven Module)

---

## Cross-Reference Matrix

This matrix shows how ADRs relate to module files, compliance controls, and each other:

| ADR | Primary File(s) | Compliance | Depends On | Influenced By |
|-----|-----------------|------------|------------|---------------|
| ADR-001 | `virtual_wan.tf` | -- | -- | CU requirements |
| ADR-002 | All `.tf` files | -- | -- | CU requirements |
| ADR-003 | `firewall.tf`, `routing_intent.tf` | CIS 6.4, BIO U.09.1 | ADR-001 | ADR-006 |
| ADR-004 | `expressroute.tf` | CIS 6.3, BIO U.11.1 | ADR-001 | -- |
| ADR-005 | `dns.tf` | BIO U.09.4 | ADR-001 | -- |
| ADR-006 | `variables.tf` (default) | CIS 6.5, BIO U.09.1, NIS2 21(d) | ADR-003 | -- |
| ADR-007 | `variables.tf` | -- | ADR-002 | ADR-010 |
| ADR-008 | `tests/connectivity.tftest.hcl` | BIO U.16.1 | ADR-007 | -- |
| ADR-009 | File structure | -- | ADR-002 | -- |
| ADR-010 | `resource_locks.tf` | BIO U.10.5 | ADR-007 | -- |
| ADR-011 | `variables.tf`, `firewall.tf`, `virtual_wan.tf`, `expressroute.tf`, `checks.tf` | WAF Reliability, Performance | ADR-003, ADR-004, ADR-007 | WAF service guides |

---

## ADR Lifecycle

All decisions in this document have status **Accepted**. Future changes follow this lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Accepted : Approved by stakeholders
    Proposed --> Rejected : Alternative chosen
    Accepted --> Deprecated : Superseded by new ADR
    Accepted --> Amended : Minor update
    Deprecated --> [*]
    Rejected --> [*]
```

| Status | Meaning |
|--------|---------|
| **Proposed** | Under discussion, not yet implemented |
| **Accepted** | Approved and implemented in the module |
| **Amended** | Modified after acceptance (original context preserved) |
| **Deprecated** | Superseded by a newer decision |
| **Rejected** | Considered but not adopted |

---

## References

| Resource | URL |
|----------|-----|
| ADR GitHub Organization | [adr.github.io](https://adr.github.io/) |
| Michael Nygard's Original Article | [cognitect.com](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) |
| Azure Virtual WAN Documentation | [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about) |
| Azure Firewall Routing Intent | [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/virtual-wan/how-to-routing-policies) |
| CIS Azure Benchmark v2.0 | [cisecurity.org](https://www.cisecurity.org/benchmark/azure) |
| BIO (Baseline Informatiebeveiliging Overheid) | [bio-overheid.nl](https://www.bio-overheid.nl/) |

---

*11 Architecture Decision Records documented for terraform-azurerm-connectivity. Last updated: 2026-03-12.*
