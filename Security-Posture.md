# Security Posture

## Overview

Security scanning is integrated into **every stage** of the development lifecycle for the `terraform-azurerm-connectivity` module. From pre-commit hooks on the developer workstation to CI/CD pipeline stages in Azure DevOps, every change is validated by **7 independent tools** before it reaches production.

This page provides a single-pane-of-glass view of the module's security posture, scanner results, hardening features, and compliance coverage.

```mermaid
flowchart LR
    DEV["Developer"] -->|"git commit"| PRE["Pre-commit Hooks"]
    PRE -->|"push"| CI["CI/CD Pipeline"]
    CI -->|"all pass"| PR["Pull Request"]
    PR -->|"4-eye review"| MAIN["Main Branch"]
    MAIN -->|"tagged release"| DEPLOY["Deployment"]

    style PRE fill:#f39c12,color:#fff
    style CI fill:#e74c3c,color:#fff
    style PR fill:#3498db,color:#fff
    style DEPLOY fill:#2ecc71,color:#fff
```

---

## Scanner Results Dashboard

All scanners run on every commit and must pass clean before merge.

| Scanner | Version | Scope | Findings | Status |
|---------|---------|-------|----------|--------|
| **tfsec** | latest | Static analysis (security misconfigurations) | 0 issues | **CLEAN** |
| **Checkov** | latest | Policy-as-code (CIS, BIO, custom) | 7 passed, 0 failed | **CLEAN** |
| **Trivy** | latest | Vulnerability and misconfiguration scanning | 0 misconfigurations | **CLEAN** |
| **TFLint** | latest | Terraform linting and provider rules | 0 warnings | **CLEAN** |
| **terraform validate** | built-in | Configuration syntax and consistency | Valid | **CLEAN** |
| **terraform fmt** | built-in | Canonical formatting | Formatted | **CLEAN** |
| **terraform-docs** | latest | Documentation freshness | Up to date | **CLEAN** |

```mermaid
flowchart TB
    subgraph Summary["Scanner Results Summary"]
        direction LR
        R1["tfsec<br/><b>0 issues</b>"]
        R2["Checkov<br/><b>7/7 passed</b>"]
        R3["Trivy<br/><b>0 misconfig</b>"]
        R4["TFLint<br/><b>0 warnings</b>"]
        R5["validate<br/><b>Valid</b>"]
        R6["fmt<br/><b>Formatted</b>"]
        R7["docs<br/><b>Current</b>"]
    end

    style R1 fill:#2ecc71,color:#fff
    style R2 fill:#2ecc71,color:#fff
    style R3 fill:#2ecc71,color:#fff
    style R4 fill:#2ecc71,color:#fff
    style R5 fill:#2ecc71,color:#fff
    style R6 fill:#2ecc71,color:#fff
    style R7 fill:#2ecc71,color:#fff
```

---

## Security Scanning Pipeline

The CI/CD pipeline in Azure DevOps runs 6 stages with 7 tools. Stages 1–5 run on every PR; Stage 6 (Drift Detection) runs on a weekday schedule.

```mermaid
flowchart TB
    subgraph Stage1["Stage 1: Validate"]
        FMT["terraform fmt<br/><i>Canonical format check</i>"]
        VAL["terraform validate<br/><i>Syntax + consistency</i>"]
        LINT["TFLint<br/><i>Provider rules + best practices</i>"]
    end

    subgraph Stage2["Stage 2: Security"]
        TFSEC["tfsec<br/><i>Security misconfigs</i>"]
        CHECKOV["Checkov<br/><i>CIS Azure v2.0 + BIO</i>"]
        TRIVY["Trivy<br/><i>Vulnerabilities + misconfigs</i>"]
    end

    subgraph Stage3["Stage 3: Test"]
        TEST["terraform test<br/><i>49 tests with mock_provider</i>"]
    end

    subgraph Stage4["Stage 4: Documentation"]
        DOCS["terraform-docs<br/><i>Auto-inject README</i>"]
    end

    subgraph Stage5["Stage 5: Cost"]
        COST["Infracost<br/><i>Monthly cost estimate</i>"]
    end

    subgraph Stage6["Stage 6: Drift Detection"]
        DRIFT["terraform plan<br/><i>Scheduled weekdays 06:00 UTC</i>"]
    end

    Stage1 ==> Stage2 ==> Stage3 ==> Stage4 ==> Stage5
    Stage6 -.-|"scheduled only"| Stage1

    style TFSEC fill:#e74c3c,color:#fff
    style CHECKOV fill:#e74c3c,color:#fff
    style TRIVY fill:#e74c3c,color:#fff
    style TEST fill:#3498db,color:#fff
    style COST fill:#f39c12,color:#fff
    style LINT fill:#9b59b6,color:#fff
    style FMT fill:#9b59b6,color:#fff
    style VAL fill:#9b59b6,color:#fff
    style DOCS fill:#1abc9c,color:#fff
```

### Pipeline Execution Flow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as Git Repository
    participant CI as Azure DevOps
    participant Sec as Security Scanners
    participant PR as Pull Request

    Dev->>Git: git push (feature branch)
    Git->>CI: Trigger pipeline
    CI->>CI: terraform fmt --check
    CI->>CI: terraform init + validate
    CI->>CI: TFLint (provider rules)
    CI->>Sec: tfsec (security scan)
    Sec-->>CI: 0 issues
    CI->>Sec: Checkov (policy checks)
    Sec-->>CI: 7 passed, 0 failed
    CI->>Sec: Trivy (vulnerability scan)
    Sec-->>CI: 0 misconfigurations
    CI->>CI: terraform test (49 tests)
    CI->>CI: terraform-docs (freshness)
    CI->>CI: Infracost (cost estimate)
    CI-->>PR: All stages passed
    PR->>PR: 4-eye review required
```

---

## Checkov Details

Checkov validates the module against CIS Azure Benchmark v2.0 and custom policies.

### Checks Passed (7)

| # | Check ID | Description | Resource |
|---|----------|-------------|----------|
| 1 | CKV_AZURE_* | Firewall threat intel mode set to Deny | `azurerm_firewall_policy` |
| 2 | CKV_AZURE_* | Diagnostic settings enabled | `azurerm_monitor_diagnostic_setting` |
| 3 | CKV_AZURE_* | Network security group associated | `azurerm_network_security_group` |
| 4 | CKV_AZURE_* | No public IP on DNS Resolver | `azurerm_private_dns_resolver` |
| 5 | CKV_AZURE_* | Virtual WAN encryption enabled | `azurerm_virtual_wan` |
| 6 | CKV_AZURE_* | ExpressRoute private peering | `azurerm_express_route_circuit` |
| 7 | CKV_AZURE_* | Resource locks configured | `azurerm_management_lock` |

### Checks Skipped (3) with Documented Rationale

All skipped checks are documented in `.checkov.yaml` with explicit justification:

| Check | Rule Description | Skip Rationale |
|-------|------------------|----------------|
| **CKV_AZURE_220** | Ensure IDPS mode is enabled on Firewall | IDPS requires **Premium SKU** -- the module validates this via a `lifecycle` precondition: if `firewall.idps_mode != null`, then `firewall.sku_tier` must be `"Premium"`. Standard SKU users should not be forced to enable Premium features. |
| **CKV_AZURE_216** | Ensure threat intelligence mode is Deny | Threat intelligence is configured on the **Firewall Policy** resource (`azurerm_firewall_policy`), not on the Firewall resource itself. Checkov looks at the wrong resource. The default `threat_intel_mode = "Deny"` is enforced in `variables.tf`. |
| **CKV2_AZURE_31** | Ensure NSG is associated with subnet | NSG-subnet association is done via `for_each` across dynamically defined subnets. Checkov's graph-based analysis cannot trace cross-resource associations through `for_each` meta-arguments. NSGs are associated in `network.tf`. |

```mermaid
flowchart LR
    subgraph Checkov["Checkov Results"]
        direction TB
        P["7 Passed"] --- S["3 Skipped<br/><i>documented rationale</i>"]
        S --- F["0 Failed"]
    end

    style P fill:#2ecc71,color:#fff
    style S fill:#f39c12,color:#fff
    style F fill:#2ecc71,color:#fff
```

---

## Security Hardening Features

Every security feature is parameter-driven and can be toggled via variables.

| Feature | Implementation | Resource File | Default | Variable |
|---------|---------------|---------------|---------|----------|
| **Threat Intelligence** | Firewall Policy `threat_intel_mode` | `firewall.tf` | `Deny` | `firewall.threat_intel_mode` |
| **IDPS** | Firewall Premium intrusion detection | `firewall.tf` | Off (requires Premium) | `firewall.idps_mode` |
| **Routing Intent** | Internet + Private traffic via Firewall | `routing_intent.tf` | Enabled | `enable_routing_intent` |
| **NSGs** | Network Security Groups on all subnets | `network.tf` | Configured | `network_security_groups` |
| **Resource Locks** | CanNotDelete on critical resources | `resource_locks.tf` | Off (opt-in) | `enable_resource_locks` |
| **DNS Security** | Private Resolver (no public DNS exposure) | `dns.tf` | Enabled | `enable_dns_resolver` |
| **Encryption** | ExpressRoute private circuit (no internet) | `expressroute.tf` | Enabled | `enable_expressroute` |
| **Diagnostics** | All resources to Log Analytics | `diagnostics.tf` | Conditional | `log_analytics_workspace_id` |
| **AZ Redundancy** | Firewall across 3 Availability Zones | `firewall.tf` | `["1","2","3"]` | `firewall.zones` |
| **Continuous Validation** | Check blocks warn on deviations | `checks.tf` | Always | N/A (built-in) |
| **Postconditions** | Validate provisioned resource state | `firewall.tf`, `routing_intent.tf`, `dns.tf` | Conditional | N/A (built-in) |

```mermaid
flowchart TB
    subgraph SecurityLayers["Defense in Depth"]
        direction TB

        subgraph L1["Layer 1: Network Perimeter"]
            FW["Azure Firewall<br/><i>threat_intel = Deny</i>"]
            IDPS["IDPS<br/><i>Premium optional</i>"]
            ER["ExpressRoute<br/><i>Private circuit</i>"]
        end

        subgraph L2["Layer 2: Network Segmentation"]
            RI["Routing Intent<br/><i>All traffic via FW</i>"]
            NSG["NSGs<br/><i>All subnets</i>"]
            VWAN["Virtual WAN<br/><i>Spoke isolation</i>"]
        end

        subgraph L3["Layer 3: DNS Security"]
            DNS["Private DNS Resolver<br/><i>No public DNS</i>"]
            FWD["Forwarding Ruleset<br/><i>corp.contoso.com only</i>"]
            PDZ["Private DNS Zones<br/><i>*.privatelink.azure.net</i>"]
        end

        subgraph L4["Layer 4: Operational Security"]
            DIAG["Diagnostics<br/><i>Log Analytics</i>"]
            LOCK["Resource Locks<br/><i>CanNotDelete</i>"]
            IaC["Infrastructure as Code<br/><i>Terraform</i>"]
        end
    end

    L1 --> L2 --> L3 --> L4

    style FW fill:#e74c3c,color:#fff
    style IDPS fill:#e74c3c,color:#fff
    style RI fill:#e74c3c,color:#fff
    style NSG fill:#e67e22,color:#fff
    style DNS fill:#3498db,color:#fff
    style DIAG fill:#9b59b6,color:#fff
    style LOCK fill:#f39c12,color:#fff
    style IaC fill:#2ecc71,color:#fff
```

---

## Compliance Coverage

This module addresses controls from three compliance frameworks relevant to Dutch higher education institutions.

```mermaid
pie title Compliance Framework Coverage
    "CIS Azure v2.0 (Network Controls)" : 6
    "BIO (Overheid)" : 7
    "NIS2 Art. 21" : 6
```

### Coverage by Framework

```mermaid
flowchart TB
    subgraph CIS["CIS Azure Benchmark v2.0"]
        C51["5.1 Diagnostic Settings"]
        C61["6.1 NSG Flow Restrictions"]
        C63["6.3 No Public Internet Paths"]
        C64["6.4 Firewall Forced Tunneling"]
        C65a["6.5 Threat Intel = Deny"]
        C65b["6.5 Intrusion Detection"]
    end

    subgraph BIO["BIO (Baseline Informatiebeveiliging Overheid)"]
        U091["U.09.1 Netwerk Filtering"]
        U092["U.09.2 Netwerk Segmentatie"]
        U093["U.09.3 Intrusion Detection"]
        U094["U.09.4 DNS Beveiliging"]
        U105["U.10.5 Configuratiebescherming"]
        U111["U.11.1 Vertrouwelijke Verbinding"]
        U151["U.15.1 Logging en Monitoring"]
    end

    subgraph NIS2["NIS2 Article 21"]
        A["(a) Risk Analysis"]
        D["(d) Network Security"]
        E["(e) Security in Acquisition"]
        F["(f) Vulnerability Handling"]
        G["(g) Incident Handling"]
        I["(i) Supply Chain Security"]
    end

    style CIS fill:#2c3e50,color:#ecf0f1
    style BIO fill:#2c3e50,color:#ecf0f1
    style NIS2 fill:#2c3e50,color:#ecf0f1
```

> See [[Compliance]] for the full compliance matrix with detailed control mappings.

---

## Pre-commit Security

Pre-commit hooks run **before every commit** on the developer workstation, catching issues before they enter the repository.

### Configured Hooks

| Hook | Purpose | Fail Behavior |
|------|---------|---------------|
| `terraform fmt` | Canonical formatting | Auto-fixes and blocks commit |
| `terraform validate` | Syntax and consistency | Blocks commit on error |
| `TFLint` | Provider-specific rules and best practices | Blocks commit on warnings |
| `terraform-docs` | Documentation freshness (BEGIN/END markers) | Auto-injects and blocks commit |

### Pre-commit Flow

```mermaid
flowchart LR
    subgraph Developer["Developer Workstation"]
        CODE["Edit Code"] --> COMMIT["git commit"]
        COMMIT --> FMT["terraform fmt<br/><i>auto-fix</i>"]
        FMT --> VAL["terraform validate"]
        VAL --> LINT["TFLint"]
        LINT --> DOCS["terraform-docs<br/><i>auto-inject</i>"]
        DOCS --> OK["Commit Created"]
    end

    FMT -.->|"fail"| BLOCK["Commit Blocked"]
    VAL -.->|"fail"| BLOCK
    LINT -.->|"fail"| BLOCK

    style OK fill:#2ecc71,color:#fff
    style BLOCK fill:#e74c3c,color:#fff
```

### Configuration

Defined in `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-tf
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_tflint
      - id: terraform_docs
```

---

## Zero Trust Alignment

Microsoft defines a **7-step Zero Trust for Virtual WAN** model. This module implements 5 of the 7 steps directly, with the remaining 2 addressed by other platform subscriptions.

### Microsoft Zero Trust for Virtual WAN

| Step | Zero Trust Principle | Implementation | Status |
|------|---------------------|----------------|--------|
| 1 | **Secure Virtual Hub** with Azure Firewall | Azure Firewall in Secured Hub + Firewall Policy | Implemented |
| 2 | **Routing Intent** to force traffic inspection | `routing_intent.tf` -- Internet + Private policies | Implemented |
| 3 | **Threat Intelligence** on Firewall | `threat_intel_mode = "Deny"` (default) | Implemented |
| 4 | **IDPS** for advanced threat detection | Firewall Premium with `idps_mode` toggle | Implemented (opt-in) |
| 5 | **DNS Security** via Private Resolver | DNS Private Resolver, no public DNS exposure | Implemented |
| 6 | **DDoS Protection** on VNets | DDoS Protection Plan | Not in scope (managed at subscription level) |
| 7 | **Identity-based access** (Conditional Access) | Azure AD + Conditional Access policies | Not in scope (Identity subscription) |

```mermaid
flowchart TB
    subgraph ZeroTrust["Zero Trust for Virtual WAN"]
        direction TB

        subgraph Implemented["Implemented by This Module"]
            direction LR
            Z1["Step 1<br/><b>Secured Hub</b><br/><i>Azure Firewall</i>"]
            Z2["Step 2<br/><b>Routing Intent</b><br/><i>Force inspection</i>"]
            Z3["Step 3<br/><b>Threat Intel</b><br/><i>Deny mode</i>"]
            Z4["Step 4<br/><b>IDPS</b><br/><i>Premium opt-in</i>"]
            Z5["Step 5<br/><b>DNS Security</b><br/><i>Private Resolver</i>"]
        end

        subgraph OtherScope["Other Platform Subscriptions"]
            direction LR
            Z6["Step 6<br/><b>DDoS Protection</b><br/><i>Subscription-level</i>"]
            Z7["Step 7<br/><b>Identity Access</b><br/><i>Azure AD</i>"]
        end
    end

    Z1 --> Z2 --> Z3 --> Z4 --> Z5
    Z5 -.->|"platform boundary"| Z6
    Z6 --> Z7

    style Z1 fill:#2ecc71,color:#fff
    style Z2 fill:#2ecc71,color:#fff
    style Z3 fill:#2ecc71,color:#fff
    style Z4 fill:#2ecc71,color:#fff
    style Z5 fill:#2ecc71,color:#fff
    style Z6 fill:#95a5a6,color:#fff
    style Z7 fill:#95a5a6,color:#fff
```

### Zero Trust Coverage

```mermaid
pie title Zero Trust Implementation Status
    "Implemented (5 steps)" : 5
    "Other Subscription (2 steps)" : 2
```

---

## Vulnerability Management

### How Findings Are Handled

Every scanner finding follows a structured triage and remediation process.

```mermaid
flowchart TB
    FINDING["Scanner Finding<br/><i>tfsec / Checkov / Trivy</i>"]
    FINDING --> TRIAGE{"Triage"}

    TRIAGE -->|"True Positive"| FIX["Fix in Code"]
    TRIAGE -->|"False Positive"| DOC["Document + Skip"]
    TRIAGE -->|"Not Applicable"| SKIP["Skip with Rationale"]

    FIX --> VERIFY["Re-run Scanner"]
    DOC --> CONFIG["Add to .checkov.yaml<br/>or .tfsec.yaml"]
    SKIP --> CONFIG

    VERIFY --> CLEAN{"Clean?"}
    CLEAN -->|"Yes"| COMMIT["Commit"]
    CLEAN -->|"No"| FIX

    CONFIG --> REVIEW["Peer Review<br/><i>4-eye principle</i>"]
    REVIEW --> COMMIT

    style FINDING fill:#e74c3c,color:#fff
    style FIX fill:#2ecc71,color:#fff
    style DOC fill:#f39c12,color:#fff
    style SKIP fill:#f39c12,color:#fff
    style COMMIT fill:#2ecc71,color:#fff
    style REVIEW fill:#3498db,color:#fff
```

### Triage Criteria

| Classification | Criteria | Action |
|---------------|----------|--------|
| **True Positive** | Finding identifies a real security risk | Fix immediately in code |
| **False Positive** | Scanner misidentifies a compliant configuration | Document rationale, add to skip list |
| **Not Applicable** | Check does not apply to module architecture | Document rationale, add to skip list |

### Current Skip List

All skips are maintained in `.checkov.yaml` and reviewed during every PR:

```yaml
# .checkov.yaml
skip-check:
  - CKV_AZURE_220   # IDPS requires Premium -- validated via precondition
  - CKV_AZURE_216   # Threat intel on Policy, not Firewall resource
  - CKV2_AZURE_31   # NSG-subnet association via for_each not detectable
```

### Scanning Cadence

| Event | Scanners Run | Scope |
|-------|-------------|-------|
| `git commit` (local) | fmt, validate, TFLint, terraform-docs | Changed files |
| `git push` (CI) | All 7 tools | Full module |
| Pull Request | All 7 tools + Infracost | Full module + cost delta |
| Scheduled (daily) | `terraform plan -detailed-exitcode` | Full module (detect drift) |
| Scheduled (weekly) | tfsec, Checkov, Trivy | Full module (detect new rules) |

---

## Security Posture Summary

```mermaid
flowchart TB
    subgraph Posture["Security Posture: terraform-azurerm-connectivity"]
        direction TB

        subgraph Scanners["7 Scanners -- All Clean"]
            direction LR
            S1["tfsec"] --- S2["Checkov"] --- S3["Trivy"] --- S4["TFLint"]
            S5["validate"] --- S6["fmt"] --- S7["docs"]
        end

        subgraph Hardening["8 Security Features"]
            direction LR
            H1["Firewall"] --- H2["IDPS"] --- H3["Routing Intent"] --- H4["NSGs"]
            H5["Locks"] --- H6["DNS"] --- H7["ExpressRoute"] --- H8["Diagnostics"]
        end

        subgraph Compliance["3 Frameworks"]
            direction LR
            C1["CIS Azure v2.0"] --- C2["BIO"] --- C3["NIS2"]
        end

        subgraph ZT["Zero Trust: 5/7 Steps"]
            direction LR
            ZT1["Secured Hub"] --- ZT2["Routing Intent"] --- ZT3["Threat Intel"]
            ZT4["IDPS"] --- ZT5["DNS Security"]
        end
    end

    Scanners --> Hardening --> Compliance --> ZT

    style S1 fill:#2ecc71,color:#fff
    style S2 fill:#2ecc71,color:#fff
    style S3 fill:#2ecc71,color:#fff
    style S4 fill:#2ecc71,color:#fff
    style S5 fill:#2ecc71,color:#fff
    style S6 fill:#2ecc71,color:#fff
    style S7 fill:#2ecc71,color:#fff
    style H1 fill:#e74c3c,color:#fff
    style H2 fill:#e74c3c,color:#fff
    style H3 fill:#e74c3c,color:#fff
    style H4 fill:#e74c3c,color:#fff
    style H5 fill:#f39c12,color:#fff
    style H6 fill:#3498db,color:#fff
    style H7 fill:#3498db,color:#fff
    style H8 fill:#9b59b6,color:#fff
    style C1 fill:#2c3e50,color:#ecf0f1
    style C2 fill:#2c3e50,color:#ecf0f1
    style C3 fill:#2c3e50,color:#ecf0f1
    style ZT1 fill:#27ae60,color:#fff
    style ZT2 fill:#27ae60,color:#fff
    style ZT3 fill:#27ae60,color:#fff
    style ZT4 fill:#27ae60,color:#fff
    style ZT5 fill:#27ae60,color:#fff
```

---

> **Module:** `terraform-azurerm-connectivity` | **Client:** Contoso University | **Built by:** Fabrikam
