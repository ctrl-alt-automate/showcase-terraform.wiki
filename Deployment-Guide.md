# Deployment Guide

## Overview

This guide describes how to deploy the connectivity module in an Azure DevOps environment following CU's 4-eye PR review process.

## Deployment Flow

```mermaid
flowchart TB
    DEV["Developer creates branch"] --> CODE["Write Terraform config"]
    CODE --> LOCAL["Local validation<br/><i>make ci</i>"]
    LOCAL --> PR["Create Pull Request"]
    PR --> PIPE["Pipeline runs<br/><i>5 stages</i>"]
    PIPE --> REVIEW["4-eye PR review"]
    REVIEW --> MERGE["Merge to main"]
    MERGE --> TAG["Tag release<br/><i>v1.x.x</i>"]
    TAG --> DEPLOY["Deploy via<br/>root module"]

    style PIPE fill:#3498db,color:#fff
    style REVIEW fill:#f39c12,color:#fff
```

## Step 1: Repository Setup

```bash
# Clone the module repository
git clone https://dev.azure.com/contoso-university/platform/_git/terraform-azurerm-connectivity
cd terraform-azurerm-connectivity

# Install tools
make init

# Install pre-commit hooks
pip install pre-commit
pre-commit install
```

## Step 2: Create Feature Branch

```bash
git checkout -b feature/initial-connectivity
```

## Step 3: Write Root Module

Create a root module that calls the connectivity module:

```hcl
# main.tf (root module in platform repo)
terraform {
  required_version = ">= 1.6.0"

  backend "azurerm" {
    resource_group_name  = "cu-platform-tfstate"
    storage_account_name = "cuplatformtfstate"
    container_name       = "connectivity"
    key                  = "terraform.tfstate"
  }

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  subscription_id = var.subscription_id
  features {}
}

module "connectivity" {
  source = "git::https://dev.azure.com/contoso-university/platform/_git/terraform-azurerm-connectivity?ref=v1.0.0"

  organization   = "cu"
  workload_name  = "connectivity"
  environment    = var.environment
  instance_index = "01"

  log_analytics_workspace_id = var.log_analytics_workspace_id
  enable_resource_locks      = var.environment == "prod"

  virtual_hub = {
    address_prefix = var.virtual_hub_prefix
  }

  hub_virtual_network = var.hub_virtual_network

  network_security_groups = var.network_security_groups

  firewall = var.firewall

  dns_forwarding_ruleset = var.dns_forwarding_ruleset

  expressroute_circuit = var.expressroute_circuit
  expressroute_peering = var.expressroute_peering

  default_tags = {
    project     = "Platform Landing Zone"
    owner       = "Cloud Platform Team"
    cost_center = "IT-Infrastructure"
    environment = var.environment
  }
}
```

## Step 4: Local Validation

```bash
# Run full CI validation
make ci

# Expected output:
# terraform fmt -check -recursive .............. PASS
# terraform validate ........................... PASS
# terraform test ............................... 36 passed
# tflint --recursive ........................... PASS
# tfsec . ...................................... 0 findings
# checkov -d . ................................. 7 passed
# trivy config . ............................... 0 misconfigurations
# terraform-docs --output-check ................ PASS
```

## Step 5: Create Pull Request

```bash
git add .
git commit -m "feat: add connectivity subscription deployment"
git push -u origin feature/initial-connectivity
```

Create a PR in Azure DevOps. The pipeline automatically runs 6 stages:

| Stage | Jobs | Blocks PR |
|-------|------|-----------|
| Static Analysis | fmt, validate, lint | Yes |
| Security Scanning | tfsec, Checkov, Trivy | Yes |
| Tests | terraform test (36 cases) | Yes |
| Documentation | terraform-docs check | Yes |
| Cost Estimation | Infracost breakdown | No (informational) |
| Drift Detection | terraform plan (scheduled) | N/A (weekdays 06:00 UTC) |

## Step 6: PR Review

CU requires 4-eye review (minimum 2 approvers) with:
- [ ] All pipeline stages pass
- [ ] Code review by platform team member
- [ ] Architecture review for significant changes
- [ ] Cost estimation reviewed

## Step 7: Merge and Tag

After approval, merge to main and create a semantic version tag:

```bash
git tag -a v1.0.0 -m "Initial connectivity module release"
git push origin v1.0.0
```

## Step 8: Deploy

Deploy using the root module:

```bash
# Plan
terraform plan -var-file="environments/prod.tfvars" -out=tfplan

# Review the plan carefully
terraform show tfplan

# Apply
terraform apply tfplan
```

## Step 9: Verify

After deployment, verify the deployment summary:

```bash
terraform output -json deployment_summary | jq .
```

Check that:
- All expected features are enabled
- Network configuration matches design
- Security settings are correct
- Compliance indicators are all `true` (see `deployment_summary.compliance`)
- ExpressRoute details match provider contract

### Importing Existing Resources

For brownfield scenarios, use `import` blocks to bring existing Azure resources under Terraform management:

```hcl
import {
  to = module.connectivity.azurerm_virtual_wan.this
  id = "/subscriptions/SUB_ID/resourceGroups/RG/providers/Microsoft.Network/virtualWans/NAME"
}
```

After importing, run `terraform plan` until the output shows "No changes".

## Environment Progression

```mermaid
flowchart LR
    DEV["dev"] -->|"Validate"| ACC["acc"] -->|"Approve"| PROD["prod"]

    style DEV fill:#2ecc71,color:#fff
    style ACC fill:#f39c12,color:#fff
    style PROD fill:#e74c3c,color:#fff
```

| Parameter | dev | acc | prod |
|-----------|-----|-----|------|
| `enable_expressroute` | `false` | `true` | `true` |
| `enable_resource_locks` | `false` | `false` | `true` |
| `log_analytics_workspace_id` | `null` | set | set |
| `firewall.sku_tier` | `Standard` | `Standard` | `Standard` or `Premium` |
| Bandwidth | -- | 50 Mbps | 200+ Mbps |

## Rollback

If something goes wrong:

1. **Resource locks active?** → Disable locks first: `enable_resource_locks = false`, apply, then proceed
2. **Revert to previous version** → `git revert` the merge commit, create new PR
3. **Destroy specific resources** → Use `terraform destroy -target=<resource>` with caution
4. **Full rollback** → Apply the previous tag: `ref=v0.9.0`

> **Warning:** Never use `terraform destroy` on the entire connectivity module in production. This will disconnect all spoke VNets and break ExpressRoute connectivity.
