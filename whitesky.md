# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "whitesky" {
  source = "git::https://github.com/contiamo/terraform.git?ref=whitesky/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_portal-whitesky-cloud"></a> [portal-whitesky-cloud](#requirement\_portal-whitesky-cloud) | ~> 2.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_portal-whitesky-cloud"></a> [portal-whitesky-cloud](#provider\_portal-whitesky-cloud) | ~> 2.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [portal-whitesky-cloud_cloudspace.cloudspace](https://registry.terraform.io/providers/portal-whitesky-cloud/portal-whitesky-cloud/latest/docs/resources/cloudspace) | resource |
| [portal-whitesky-cloud_machine.mymachine](https://registry.terraform.io/providers/portal-whitesky-cloud/portal-whitesky-cloud/latest/docs/resources/machine) | resource |
| [portal-whitesky-cloud_port_forwarding.ssh](https://registry.terraform.io/providers/portal-whitesky-cloud/portal-whitesky-cloud/latest/docs/resources/port_forwarding) | resource |
| [portal-whitesky-cloud_external_network.external_network](https://registry.terraform.io/providers/portal-whitesky-cloud/portal-whitesky-cloud/latest/docs/data-sources/external_network) | data source |
| [portal-whitesky-cloud_image.image](https://registry.terraform.io/providers/portal-whitesky-cloud/portal-whitesky-cloud/latest/docs/data-sources/image) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_client_jwt"></a> [client\_jwt](#input\_client\_jwt) | JWT token for Whitesky Portal API. Set by running: export TF\_VAR\_client\_jwt=[your token] | `string` | n/a | yes |
| <a name="input_cpu"></a> [cpu](#input\_cpu) | Number of CPUs | `string` | `"1"` | no |
| <a name="input_customer_id"></a> [customer\_id](#input\_customer\_id) | Whitesky Cloud customer ID | `string` | `"contiamo_1"` | no |
| <a name="input_disksize"></a> [disksize](#input\_disksize) | Disk size in GB | `string` | `"60"` | no |
| <a name="input_location"></a> [location](#input\_location) | Whitesky Cloud location | `string` | `"nl-rmd-dc01-001"` | no |
| <a name="input_memory"></a> [memory](#input\_memory) | Memory in MB | `string` | `"2048"` | no |
| <a name="input_userdata"></a> [userdata](#input\_userdata) | user data | `string` | `"users: [{name: contiamo, shell: /bin/bash, ssh-authorized-keys: [ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAtRJUE/tohBsCph6OKs0IZ4GkWIB7NLoav7ZZ1PODj2]}]"` | no |
| <a name="input_vm_description"></a> [vm\_description](#input\_vm\_description) | VM description | `string` | `"Contiamo VM"` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser