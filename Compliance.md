# Compliance

## Overview

This module is designed to meet the security requirements of Dutch public sector organisations. Contoso University (CU) must comply with:

- **CIS Azure Benchmark v2.0** — Industry-standard cloud security baseline
- **BIO** (Baseline Informatiebeveiliging Overheid) — Mandatory for Dutch government and education
- **NIS2** (Network and Information Security Directive) — EU directive for essential entities

## Compliance Matrix

| Module Feature | CIS Azure v2.0 | BIO (Overheid) | NIS2 Art. 21 |
|----------------|-----------------|----------------|--------------|
| Firewall `threat_intel_mode = Deny` | 6.5 -- Ensure FW threat intel is Deny | U.09.1 -- Netwerk filtering | (d) Network security |
| Routing Intent (all traffic via FW) | 6.4 -- Ensure FW forces tunneling | U.09.1 -- Verkeer via beveiligd punt | (d) Network security |
| IDPS on Firewall Premium | 6.5 -- Intrusion detection | U.09.3 -- Intrusion detection | (d) Network security |
| NSGs on all subnets | 6.1, 6.2 -- NSG flow restrictions | U.09.2 -- Netwerk segmentatie | (d) Network security |
| ExpressRoute (private connectivity) | 6.3 -- No public internet paths | U.11.1 -- Vertrouwelijke verbinding | (d) Network security |
| DNS Private Resolver (no public DNS) | -- | U.09.4 -- DNS beveiliging | (d) Network security |
| Diagnostic Settings to Log Analytics | 5.1, 5.2 -- Logging enabled | U.15.1 -- Logging en monitoring | (g) Incident handling |
| Resource Locks (CanNotDelete) | -- | U.10.5 -- Bescherming configuratie | (i) Supply chain security |
| Automated validation pipeline | -- | U.16.1 -- Beoordeling maatregelen | (e) Security in acquisition |
| DNS Forwarding Ruleset (AD integration) | -- | U.05.2 -- Identificatie & authenticatie | (f) Vulnerability handling |

## CIS Azure Benchmark v2.0 Details

### 5.1 — Ensure Diagnostic Settings are enabled

**Status:** Implemented via `diagnostics.tf`

When `log_analytics_workspace_id` is set, the module sends logs and metrics for:
- Azure Firewall
- Firewall Policy
- Virtual Hub
- ExpressRoute Circuit
- ExpressRoute Gateway
- Hub Virtual Network
- Network Security Groups

### 5.2 — Ensure Activity Log Alerts are configured

**Status:** Out of scope (Management Subscription responsibility)

Activity Log Alerts are typically configured in the Management Subscription's monitoring module.

### 6.1 — Ensure NSG flow restrictions

**Status:** Implemented via `network.tf`

NSGs can be defined and associated with subnets via `network_security_groups` variable.

### 6.3 — Ensure no public internet paths to on-premises

**Status:** Implemented via `expressroute.tf`

ExpressRoute provides a private, dedicated connection. No VPN over public internet.

### 6.4 — Ensure Firewall forces tunneling

**Status:** Implemented via `routing_intent.tf`

Routing Intent with `PrivateTrafficPolicy` forces all private traffic through Azure Firewall.

### 6.5 — Ensure Firewall threat intelligence is Deny

**Status:** Implemented as default in `variables.tf`

`firewall.threat_intel_mode` defaults to `"Deny"`, not `"Alert"`.

## BIO Details

The BIO (Baseline Informatiebeveiliging Overheid) is the Dutch government security baseline. Key controls addressed:

### U.09 — Netwerkbeveiliging

| Sub-control | Description | Implementation |
|-------------|-------------|----------------|
| U.09.1 | Netwerk filtering en beveiligd punt | Azure Firewall + Routing Intent |
| U.09.2 | Netwerk segmentatie | NSGs, Virtual WAN spoke isolation |
| U.09.3 | Intrusion detection/prevention | IDPS on Firewall Premium |
| U.09.4 | DNS beveiliging | DNS Private Resolver (no public DNS) |

### U.10 — Configuratiebeheer

| Sub-control | Description | Implementation |
|-------------|-------------|----------------|
| U.10.5 | Bescherming configuratie | Resource Locks (CanNotDelete) |

### U.11 — Communicatiebeveiliging

| Sub-control | Description | Implementation |
|-------------|-------------|----------------|
| U.11.1 | Vertrouwelijke verbinding | ExpressRoute (private circuit) |

### U.15 — Logging en monitoring

| Sub-control | Description | Implementation |
|-------------|-------------|----------------|
| U.15.1 | Logging en monitoring | Diagnostic Settings to Log Analytics |

### U.16 — Beoordeling

| Sub-control | Description | Implementation |
|-------------|-------------|----------------|
| U.16.1 | Beoordeling beveiligingsmaatregelen | 7-tool validation pipeline |

## NIS2 Article 21

NIS2 defines cybersecurity risk-management measures for essential and important entities. Universities fall under essential entities in the Netherlands.

| Article 21 Measure | Module Implementation |
|---------------------|----------------------|
| (a) Risk analysis and information system security policies | Infrastructure as Code, automated validation |
| (d) Supply chain security | Resource Locks, Terraform version pinning |
| (d) Network and information system security | Azure Firewall, Routing Intent, NSGs, ExpressRoute |
| (e) Security in acquisition, development and maintenance | 7-tool CI/CD pipeline, pre-commit hooks |
| (f) Vulnerability handling and disclosure | Trivy vulnerability scanning, Checkov policy checks |
| (g) Incident handling | Diagnostic Settings, Log Analytics integration |
| (i) Human resources security, access control policies | Not in scope (Identity subscription) |

## Continuous Validation (Check Blocks)

In addition to CI/CD scanning, the module includes `check` blocks in `checks.tf` that warn at plan/apply time when the configuration deviates from compliance requirements:

| Check | Compliance Link | Warning |
|-------|----------------|---------|
| `firewall_threat_intel_is_deny` | CIS 6.5, BIO U.09.1 | Threat intel not set to Deny |
| `firewall_dns_proxy_enabled` | DNS security best practice | DNS proxy disabled |
| `virtual_wan_type_is_standard` | Architecture requirement | Basic VWAN does not support Firewall/ER |

Check blocks produce warnings (not failures) during `terraform plan` and `terraform apply`. They never block infrastructure changes — use preconditions for hard gates.

## Compliance Output

The `deployment_summary.compliance` output provides an audit-ready compliance snapshot:

```
deployment_summary.compliance.cis_azure_v2_threat_intel  → true/false
deployment_summary.compliance.bio_network_filtering      → true/false
deployment_summary.compliance.zero_trust_routing         → true/false
deployment_summary.compliance.nsg_coverage               → true/false
deployment_summary.compliance.diagnostics_enabled        → true/false
deployment_summary.compliance.locks_enabled              → true/false
deployment_summary.compliance.idps_enabled               → true/false
deployment_summary.compliance.private_dns_enabled        → true/false
```

## Validation Pipeline

The module's CI/CD pipeline validates compliance automatically:

```mermaid
flowchart LR
    subgraph Stage1["Static Analysis"]
        FMT["terraform fmt"]
        VAL["terraform validate"]
        LINT["TFLint"]
    end

    subgraph Stage2["Security"]
        TFSEC["tfsec"]
        CHECKOV["Checkov<br/><i>CIS, BIO</i>"]
        TRIVY["Trivy"]
    end

    subgraph Stage3["Tests"]
        TEST["36 tests<br/><i>positive + negative</i>"]
    end

    subgraph Stage4["Docs"]
        DOCS["terraform-docs"]
    end

    Stage1 --> Stage2 --> Stage3 --> Stage4

    style CHECKOV fill:#2ecc71,color:#fff
    style TFSEC fill:#2ecc71,color:#fff
    style TRIVY fill:#2ecc71,color:#fff
```

## Checkov Baseline

The following checks are skipped with documented rationale (`.checkov.yaml`):

| Check | Reason |
|-------|--------|
| CKV_AZURE_220 | IDPS requires Premium SKU — validated via precondition |
| CKV_AZURE_216 | Threat intel is on Policy, not Firewall resource |
| CKV2_AZURE_31 | NSG-subnet association via for_each not detectable across modules |
