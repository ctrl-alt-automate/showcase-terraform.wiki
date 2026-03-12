# FAQ

## General

### Why Virtual WAN instead of hub-spoke VNet peering?

Virtual WAN provides managed routing, built-in ExpressRoute/VPN gateway support, automatic spoke-to-spoke transit, and simpler operations at scale. With traditional hub-spoke, you need manual UDRs for transit routing and manage peerings yourself. See [[Architecture#Why Virtual WAN]] for details.

### Why no Azure Verified Modules (AVM)?

CU chose custom modules for full control, simpler code, and organisation-specific requirements. AVM modules are comprehensive but complex, with many features CU doesn't need. Custom modules are easier to understand, review, and maintain for the platform team.

### Why is this module not in the Terraform Registry?

The module is hosted on Azure DevOps (internally) and GitHub (showcase). For private modules, CU uses Git source references with version tags:

```hcl
source = "git::https://dev.azure.com/contoso-university/platform/_git/terraform-azurerm-connectivity?ref=v1.0.0"
```

### Can I use this module for my own organisation?

Yes. The module is fully parameter-driven with no hardcoded organisation-specific values. Change `organization`, `workload_name`, `environment`, and configure the network ranges for your organisation.

## Security

### Why is threat intelligence set to Deny by default?

CIS Azure Benchmark 6.5 and BIO U.09.1 require blocking known-malicious traffic. The `Deny` mode drops traffic from known-malicious IP addresses, while `Alert` only logs it. For a university with thousands of users, Deny is the safe default.

### Do I need Firewall Premium for IDPS?

Yes. IDPS (Intrusion Detection and Prevention System) requires `firewall.sku_tier = "Premium"`. The module validates this with a lifecycle precondition and fails early if you set `idps_mode` without Premium.

### What does Routing Intent actually do?

Routing Intent creates two routing policies on the Virtual Hub:
1. **InternetTrafficPolicy** — All internet-bound traffic goes through Azure Firewall
2. **PrivateTrafficPolicy** — All private traffic (branch-to-VNet, VNet-to-VNet) goes through Azure Firewall

Without Routing Intent, traffic between spokes bypasses the firewall. With it, everything is inspected — this is the zero-trust principle.

### Why are Resource Locks disabled by default?

Resource Locks prevent accidental deletion but also block legitimate operations like scaling or reconfiguration. For dev/test environments, locks add friction without much benefit. For production, enable them:

```hcl
enable_resource_locks = true
```

## DNS

### How does hybrid DNS resolution work?

```
Azure VM → DNS Resolver Inbound → Azure DNS (168.63.129.16)
                                → Private DNS Zones (privatelink.*)

Azure VM → DNS Resolver Outbound → Forwarding Ruleset
                                 → corp.contoso.com → On-premises AD DCs

On-premises → ExpressRoute → DNS Resolver Inbound → Azure DNS
```

The DNS Private Resolver has two endpoints:
- **Inbound** — Receives queries from on-premises (via ExpressRoute) and resolves Azure resources
- **Outbound** — Forwards queries matching forwarding rules to on-premises AD DNS servers

### How do I add more Private DNS Zones?

Override the `private_dns_zones` variable:

```hcl
private_dns_zones = {
  keyvault = { zone_name = "privatelink.vaultcore.azure.net" }
  storage  = { zone_name = "privatelink.blob.core.windows.net" }
  sql      = { zone_name = "privatelink.database.windows.net" }
  acr      = { zone_name = "privatelink.azurecr.io" }
}
```

Each zone is automatically linked to the hub VNet.

### How do I add DNS forwarding rules?

Add rules to the `dns_forwarding_ruleset` variable:

```hcl
dns_forwarding_ruleset = {
  rules = {
    corp_contoso_com = {
      domain_name = "corp.contoso.com."
      target_dns_servers = [
        { ip_address = "10.1.0.4" },
        { ip_address = "10.1.0.5" }
      ]
    }
    internal_contoso_com = {
      domain_name = "internal.contoso.com."
      target_dns_servers = [
        { ip_address = "10.1.0.4" }
      ]
    }
  }
}
```

## ExpressRoute

### What information does my provider need?

The provider needs the **service key** from the ExpressRoute Circuit:

```bash
terraform output -raw expressroute_circuit_service_key
```

This is a sensitive output that authenticates the circuit with the provider.

### Can I use VPN instead of ExpressRoute?

This module doesn't support VPN. It was designed specifically for ExpressRoute connectivity as required by CU. If you need VPN, you would need to add `azurerm_vpn_gateway` and related resources.

## Testing

### How do the tests work without Azure credentials?

The tests use Terraform's `mock_provider` feature (Terraform >= 1.6). This creates mock resources that satisfy all references without actually calling the Azure API. Tests run on `plan` command, not `apply`.

### What do the negative tests verify?

Negative tests use `expect_failures` to verify that invalid input is rejected at plan time:

| Test | Invalid Input | Expected Error |
|------|--------------|----------------|
| `invalid_environment_rejected` | `environment = "staging"` | Not in [prod, acc, dev, test] |
| `invalid_firewall_sku_rejected` | `sku_tier = "Basic"` | Not in [Standard, Premium] |
| `invalid_threat_intel_mode_rejected` | `threat_intel_mode = "Block"` | Not in [Alert, Deny, Off] |
| `invalid_vlan_id_rejected` | `vlan_id = 0` | Must be 1-4094 |
| `idps_requires_premium_sku` | `sku_tier = Standard + idps_mode = Alert` | Precondition fails |

## Cost

### How much does this cost?

Use Infracost for an estimate:

```bash
make cost
```

Major cost drivers:
- **Azure Firewall** — ~$1,200/month (Standard), ~$1,800/month (Premium)
- **ExpressRoute Circuit** — Depends on provider/bandwidth
- **ExpressRoute Gateway** — ~$350/month per scale unit
- **Virtual Hub** — ~$250/month
- **DNS Resolver** — ~$180/month

### How can I reduce costs for dev/test?

```hcl
enable_expressroute = false    # Saves ~$350+/month (gateway)
enable_firewall     = false    # Saves ~$1,200/month (use with caution)
```

> **Warning:** Disabling the firewall also disables routing intent. Traffic between spokes will not be inspected.

## AI-Assisted Development

### Was this module built by AI?

This module was built as a **human-AI collaboration**:

- **Human (Fabrikam):** Architecture decisions, requirements from CU, review, approval
- **Claude Code (Anthropic):** Implementation, testing, documentation, security hardening

The human provides direction and makes decisions. The AI implements, suggests improvements, and handles the detail work. Every commit was reviewed and approved by the human.

### Can I trust AI-generated Terraform code?

The module passes 7 independent validation tools:
- `terraform fmt` + `validate` — syntax and structure
- `terraform test` — 36 tests with expected outcomes
- `tflint` — Azure-specific linting rules
- `tfsec` + `checkov` + `trivy` — security and compliance scanning

These tools catch issues that human reviewers might miss. The combination of AI generation + automated validation + human review provides strong quality assurance.
