# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "onepassword_secret" {
  source = "git::https://github.com/contiamo/terraform.git?ref=onepassword-secret/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_onepassword"></a> [onepassword](#requirement\_onepassword) | >= 1.4.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_onepassword"></a> [onepassword](#provider\_onepassword) | >= 1.4.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [onepassword_item.item](https://registry.terraform.io/providers/1Password/onepassword/latest/docs/data-sources/item) | data source |
| [onepassword_vault.vault](https://registry.terraform.io/providers/1Password/onepassword/latest/docs/data-sources/vault) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_field"></a> [field](#input\_field) | Field label to extract for the 'value' output (optional if only using all\_fields output) | `string` | `null` | no |
| <a name="input_item"></a> [item](#input\_item) | Pre-fetched 1Password item data object (skips both vault and item lookups). Pass the entire data.onepassword\_item resource. | `any` | `null` | no |
| <a name="input_item_name"></a> [item\_name](#input\_item\_name) | Title of the 1Password item (not needed if item is provided) | `string` | `null` | no |
| <a name="input_section"></a> [section](#input\_section) | Section label containing the field (set to null to search all sections) | `string` | `"tf-friendly"` | no |
| <a name="input_vault_id"></a> [vault\_id](#input\_vault\_id) | UUID of the 1Password vault (skips vault lookup if provided) | `string` | `null` | no |
| <a name="input_vault_name"></a> [vault\_name](#input\_vault\_name) | Name of the 1Password vault (not needed if vault\_id is provided) | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_all_fields"></a> [all\_fields](#output\_all\_fields) | Map of all field labels to their values (from the specified section, or all sections if section is null) |
| <a name="output_item_uuid"></a> [item\_uuid](#output\_item\_uuid) | The UUID of the 1Password item (useful for debugging or chaining) |
| <a name="output_value"></a> [value](#output\_value) | The secret field value (requires 'field' variable to be set) |
| <a name="output_vault_uuid"></a> [vault\_uuid](#output\_vault\_uuid) | The UUID of the 1Password vault (useful for passing to other module instances) |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser