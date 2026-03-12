# Troubleshooting

## Validation Failures

### terraform fmt fails

```
Error: formatting differs in firewall.tf
```

**Fix:** Run `terraform fmt -recursive` or `make fmt`.

### terraform validate fails

```
Error: Missing required argument
```

**Fix:** Ensure all required variables are set: `organization`, `environment`, `virtual_hub`, `hub_virtual_network`. When `enable_expressroute = true` (default), also set `expressroute_circuit` and `expressroute_peering`.

### TFLint plugin not found

```
Error: Failed to find plugin "azurerm"
```

**Fix:** Run `tflint --init` or `make init` to download the Azure plugin.

### terraform-docs output check fails

```
Error: README.md is out of date
```

**Fix:** Run `terraform-docs markdown table . --output-file README.md` or `make docs`. The auto-generated section between `<!-- BEGIN_TF_DOCS -->` markers must be current.

## Precondition Failures

### IDPS requires Premium SKU

```
Error: IDPS (intrusion_detection) requires firewall.sku_tier to be 'Premium'.
```

**Fix:** Either remove `idps_mode` or set `sku_tier = "Premium"`:

```hcl
firewall = {
  sku_tier  = "Premium"   # Required for IDPS
  idps_mode = "Alert"
}
```

### DNS resolver subnet key not found

```
Error: dns_resolver.inbound_subnet_key 'dns-inbound' must exist in hub_virtual_network.subnets.
```

**Fix:** Ensure the subnet key in `dns_resolver` matches a key in `hub_virtual_network.subnets`:

```hcl
hub_virtual_network = {
  address_space = ["10.0.4.0/22"]
  subnets = {
    "dns-resolver-inbound" = { ... }   # This key must match
  }
}

dns_resolver = {
  inbound_subnet_key  = "dns-resolver-inbound"  # Must match above
  outbound_subnet_key = "dns-resolver-outbound"
}
```

### Routing intent requires firewall

```
Error: Routing intent requires enable_firewall to be true.
```

**Fix:** Either enable the firewall or disable routing intent:

```hcl
enable_firewall      = true   # Required for routing intent
enable_routing_intent = true
```

## Test Failures

### Running tests

```bash
terraform test
```

Tests use `mock_provider` and don't require Azure credentials. If tests fail:

1. Check which test failed in the output
2. The test name indicates what's being tested (e.g., `invalid_environment_rejected`)
3. Look at the assertion that failed
4. Compare expected vs actual values

### Test categories

| Category | Tests | What they verify |
|----------|-------|-----------------|
| Naming Convention | 7 | Resource names follow `{prefix}-{env}-{suffix}` |
| Default Configuration | 3 | Defaults are correct (SKU, threat intel, zones) |
| All Features Enabled | 1 | All resources created with defaults |
| Feature Toggles | 5 | Resources not created when disabled |
| Tags | 2 | Default + custom tags applied |
| Custom Configuration | 3 | NSGs, DNS zones, VNet connections |
| Routing Intent | 3 | Enabled/disabled/conditional |
| Resource Locks | 3 | Default off, enabled, conditional |
| Negative Tests | 5 | Invalid input rejected |
| Deployment Summary | 2 | Output structure correct |

## Security Scanner Issues

### Checkov false positives

The module skips three Checkov checks with documented rationale:

| Check | Why Skipped |
|-------|-------------|
| CKV_AZURE_220 | IDPS requires Premium — validated via precondition |
| CKV_AZURE_216 | Threat intel is on Policy resource, not Firewall |
| CKV2_AZURE_31 | NSG-subnet association via for_each not detectable |

If Checkov shows new failures, evaluate whether they're:
1. **Legitimate** — fix the code
2. **False positive** — add to `.checkov.yaml` with rationale
3. **Not applicable** — add to `.checkov.yaml` with explanation

### tfsec findings

tfsec should always show 0 findings. If new findings appear after a provider upgrade:

```bash
tfsec . --format=lovely
```

Review each finding and fix or suppress with inline comments:

```hcl
resource "example" "this" {
  #tfsec:ignore:azure-network-no-public-ingress
  setting = "value"
}
```

## Common Deployment Issues

### ExpressRoute Circuit provisioning

The ExpressRoute Circuit needs to be provisioned by the connectivity provider (e.g., Equinix) before the connection works:

1. Deploy the module (creates circuit in `NotProvisioned` state)
2. Get the service key: `terraform output -raw expressroute_circuit_service_key`
3. Provide the service key to your connectivity provider
4. Wait for provider to provision the circuit
5. The connection is established automatically

### Resource locks blocking changes

If you need to modify a locked resource:

```hcl
# Temporarily disable locks
enable_resource_locks = false
```

Apply, make your changes, then re-enable locks.

### Routing Intent not taking effect

Routing Intent requires:
1. `enable_firewall = true` (Azure Firewall must exist)
2. `enable_routing_intent = true`
3. No custom route tables on the Virtual Hub
4. All spoke connections should have `internet_security_enabled = true`

### DNS resolution not working

If DNS queries from on-premises aren't resolving:

1. Verify the DNS Resolver inbound IP: `terraform output dns_resolver_inbound_ip`
2. Configure on-premises DNS to forward Azure DNS zones to this IP
3. Verify the forwarding ruleset has the correct rules
4. Check NSG rules allow DNS traffic (UDP/TCP 53)

## Getting Help

1. Check this wiki for known issues
2. Run `make ci` to validate the full suite locally
3. Review the `deployment_summary` output for configuration issues
4. Contact the Fabrikam Cloud Platform team
