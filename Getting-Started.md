# Getting Started

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| [Terraform](https://www.terraform.io/) | >= 1.6.0 | Infrastructure as Code |
| [azurerm provider](https://registry.terraform.io/providers/hashicorp/azurerm/) | >= 4.0 | Azure resource management |
| [TFLint](https://github.com/terraform-linters/tflint) | latest | Terraform linter |
| [tfsec](https://github.com/aquasecurity/tfsec) | latest | Security scanner |
| [Checkov](https://www.checkov.io/) | latest | Policy-as-code |
| [Trivy](https://trivy.dev/) | latest | Vulnerability scanner |
| [terraform-docs](https://terraform-docs.io/) | latest | Documentation generator |
| [pre-commit](https://pre-commit.com/) | latest | Git hooks framework |
| [Infracost](https://www.infracost.io/) | latest | Cost estimation (optional) |

## Minimal Deployment (Dev)

The simplest deployment creates the core infrastructure without ExpressRoute:

```hcl
module "connectivity" {
  source = "git::https://github.com/ctrl-alt-automate/showcase-terraform.git?ref=main"

  organization        = "cu"
  workload_name       = "connectivity"
  environment         = "dev"
  instance_index      = "01"
  enable_expressroute = false

  virtual_hub = {
    address_prefix = "10.0.0.0/23"
  }

  hub_virtual_network = {
    address_space = ["10.0.4.0/22"]
    subnets = {
      "dns-resolver-inbound" = {
        address_prefixes   = ["10.0.4.0/28"]
        delegation_service = "Microsoft.Network/dnsResolvers"
        delegation_actions = ["Microsoft.Network/virtualNetworks/subnets/join/action"]
      }
      "dns-resolver-outbound" = {
        address_prefixes   = ["10.0.4.16/28"]
        delegation_service = "Microsoft.Network/dnsResolvers"
        delegation_actions = ["Microsoft.Network/virtualNetworks/subnets/join/action"]
      }
    }
  }
}
```

This creates:
- 4 Resource Groups
- Virtual WAN + Virtual Hub (Secured Hub)
- Azure Firewall with threat intel = Deny
- Routing Intent (Internet + Private traffic through Firewall)
- Hub VNet with 2 subnets
- DNS Private Resolver (inbound + outbound)
- DNS Forwarding Ruleset
- 2 default Private DNS Zones

## Production Deployment

For production, enable all features:

```hcl
module "connectivity" {
  source = "git::https://github.com/ctrl-alt-automate/showcase-terraform.git?ref=v1.0.0"

  organization   = "cu"
  workload_name  = "connectivity"
  environment    = "prod"
  location       = "westeurope"
  instance_index = "01"

  # Observability
  log_analytics_workspace_id = "/subscriptions/.../providers/Microsoft.OperationalInsights/workspaces/cu-prod-law"

  # Protection
  enable_resource_locks = true

  # Tags
  default_tags = {
    project     = "Platform Landing Zone"
    owner       = "Cloud Platform Team"
    cost_center = "IT-Infrastructure"
  }

  # Virtual Hub
  virtual_hub = {
    address_prefix = "10.0.0.0/23"
  }

  # Hub VNet
  hub_virtual_network = {
    address_space = ["10.0.4.0/22"]
    subnets = {
      "dns-resolver-inbound" = {
        address_prefixes           = ["10.0.4.0/28"]
        delegation_service         = "Microsoft.Network/dnsResolvers"
        delegation_actions         = ["Microsoft.Network/virtualNetworks/subnets/join/action"]
        network_security_group_key = "dns_resolver"
      }
      "dns-resolver-outbound" = {
        address_prefixes           = ["10.0.4.16/28"]
        delegation_service         = "Microsoft.Network/dnsResolvers"
        delegation_actions         = ["Microsoft.Network/virtualNetworks/subnets/join/action"]
        network_security_group_key = "dns_resolver"
      }
    }
  }

  # NSGs
  network_security_groups = {
    dns_resolver = {
      rules = [
        {
          name                       = "AllowDnsInbound"
          priority                   = 100
          direction                  = "Inbound"
          access                     = "Allow"
          protocol                   = "Udp"
          destination_port_range     = "53"
          source_address_prefix      = "VirtualNetwork"
          destination_address_prefix = "*"
        },
        {
          name                       = "DenyAllInbound"
          priority                   = 4096
          direction                  = "Inbound"
          access                     = "Deny"
          protocol                   = "*"
          source_address_prefix      = "*"
          destination_address_prefix = "*"
        }
      ]
    }
  }

  # Firewall
  firewall = {
    sku_tier          = "Standard"
    threat_intel_mode = "Deny"
  }

  # DNS Forwarding to on-premises AD
  dns_forwarding_ruleset = {
    rules = {
      corp_contoso_com = {
        domain_name = "corp.contoso.com."
        target_dns_servers = [
          { ip_address = "10.1.0.4" },
          { ip_address = "10.1.0.5" }
        ]
      }
    }
  }

  # ExpressRoute
  expressroute_circuit = {
    service_provider_name = "Equinix"
    peering_location      = "Amsterdam"
    bandwidth_in_mbps     = 200
    sku = {
      tier   = "Standard"
      family = "UnlimitedData"
    }
  }

  expressroute_peering = {
    primary_peer_address_prefix   = "172.16.0.0/30"
    secondary_peer_address_prefix = "172.16.0.4/30"
    vlan_id                       = 200
    peer_asn                      = 65001
  }
}
```

## Local Validation

After writing your configuration, validate it locally before deploying:

```bash
# Clone and initialise
git clone https://github.com/ctrl-alt-automate/showcase-terraform.git
cd showcase-terraform

# Full validation (recommended)
make init
make ci

# Or step by step
make fmt           # Format check
make validate      # Terraform validate
make lint          # TFLint
make security      # tfsec + Checkov + Trivy
make test          # 36 native tests
make docs-check    # terraform-docs check
make cost          # Cost estimation (optional)
```

## Pre-commit Hooks

Install pre-commit hooks to validate on every commit:

```bash
pip install pre-commit
pre-commit install

# Test all hooks
pre-commit run --all-files
```

This runs automatically on `git commit`:
- `terraform fmt` — formatting
- `terraform validate` — configuration validity
- `tflint` — linting with Azure plugin
- `terraform-docs` — documentation sync

## Deployment Summary

After deployment, inspect the structured summary:

```bash
terraform output -json deployment_summary | jq .
```

Example output:
```json
{
  "module": {
    "organization": "cu",
    "workload_name": "connectivity",
    "environment": "prod",
    "location": "westeurope",
    "instance_index": "01",
    "name_base": "cu-connectivity-prd-weu-01"
  },
  "features": {
    "firewall": true,
    "routing_intent": true,
    "expressroute": true,
    "dns_resolver": true,
    "private_dns_zones": true,
    "resource_locks": true,
    "diagnostics": true
  },
  "network": {
    "virtual_hub_prefix": "10.0.0.0/23",
    "hub_vnet_space": ["10.0.4.0/22"],
    "subnet_count": 2,
    "dns_zone_count": 2,
    "nsg_count": 1
  },
  "security": {
    "firewall_sku_tier": "Standard",
    "threat_intel_mode": "Deny",
    "idps_enabled": false,
    "routing_intent_active": true,
    "locks_active": true
  },
  "expressroute": {
    "provider_name": "Equinix",
    "peering_location": "Amsterdam",
    "bandwidth_mbps": 200,
    "sku_tier": "Standard"
  }
}
```

Use this output for change requests, audit trails, and wiki documentation.

## Next Steps

1. **Connect spoke VNets** — Use `azurerm_virtual_hub_connection` to connect application landing zone VNets
2. **Configure firewall rules** — Add rule collection groups for your specific traffic patterns
3. **Add Private DNS Zones** — Add zones for your Private Endpoints (Storage, SQL, etc.)
4. **Set up monitoring** — Connect `log_analytics_workspace_id` and create alerts
5. **Enable IDPS** — Upgrade to Premium SKU and set `firewall.idps_mode = "Deny"`
