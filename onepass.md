# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "onepass" {
  source = "git::https://github.com/contiamo/terraform.git?ref=onepass/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_onepassword"></a> [onepassword](#requirement\_onepassword) | ~> 1.0.1 |

## Providers

No providers.

## Modules

No modules.

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_vault_name"></a> [vault\_name](#input\_vault\_name) | 1Password vault to use in this project | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser