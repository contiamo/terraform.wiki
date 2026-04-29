# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "gateway_api_crds" {
  source = "git::https://github.com/contiamo/terraform.git?ref=gateway-api-crds/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_kubectl"></a> [kubectl](#requirement\_kubectl) | >= 2.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_kubectl"></a> [kubectl](#provider\_kubectl) | >= 2.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [kubectl_manifest.gateway_api_crds](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_file_documents.gateway_api_crds](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/data-sources/file_documents) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_crd_version"></a> [crd\_version](#input\_crd\_version) | Gateway API CRD version to install (must have a matching file at crds/<version>-standard-install.yaml) | `string` | `"v1.5.1"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_crd_version"></a> [crd\_version](#output\_crd\_version) | The installed Gateway API CRD version |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser