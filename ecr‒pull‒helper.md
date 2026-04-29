# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "ecr_pull_helper" {
  source = "git::https://github.com/contiamo/terraform.git?ref=ecr-pull-helper/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
|------|---------|
| <a name="provider_kubernetes"></a> [kubernetes](#provider\_kubernetes) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [kubernetes_cluster_role_binding_v1.full_access_to_secrets_role_binding](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/cluster_role_binding_v1) | resource |
| [kubernetes_cluster_role_v1.full_access_to_secrets](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/cluster_role_v1) | resource |
| [kubernetes_cron_job_v1.ecr_registry_helper](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/cron_job_v1) | resource |
| [kubernetes_namespace_v1.ecr_helper_namespace](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/namespace_v1) | resource |
| [kubernetes_secret_v1.ecr_registry_helper_secret](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/secret_v1) | resource |
| [kubernetes_service_account_v1.ecr_helper](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/service_account_v1) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_aws_access_key_id"></a> [aws\_access\_key\_id](#input\_aws\_access\_key\_id) | AWS access key id for an IAM user with access to ECR | `string` | n/a | yes |
| <a name="input_aws_account_id"></a> [aws\_account\_id](#input\_aws\_account\_id) | The ID of the AWS account ID where your the ECR lives.<br/>Can be obtained by the resource:<br/>data "aws\_caller\_identity" "current" {}<br/>And then:<br/>data.aws\_caller\_identity.current.account\_id | `string` | n/a | yes |
| <a name="input_aws_region"></a> [aws\_region](#input\_aws\_region) | AWS region where the ECR registry is located. Can be obtained by the resource | `string` | n/a | yes |
| <a name="input_aws_secret_access_key"></a> [aws\_secret\_access\_key](#input\_aws\_secret\_access\_key) | AWS secret access key for an IAM user with access to ECR | `string` | n/a | yes |
| <a name="input_ecr_helper_namespace"></a> [ecr\_helper\_namespace](#input\_ecr\_helper\_namespace) | The name of the namespace where the ecr-registry-helper cronjob will run | `string` | `"ecr-helper"` | no |
| <a name="input_ecr_helper_svc_account_name"></a> [ecr\_helper\_svc\_account\_name](#input\_ecr\_helper\_svc\_account\_name) | The name of the service account that will be used by the ecr-registry-helper cronjob | `string` | `"ecr-helper"` | no |
| <a name="input_ecr_registry_secret_name"></a> [ecr\_registry\_secret\_name](#input\_ecr\_registry\_secret\_name) | The name of the secret that will be managed by this tool. This secret will contain temporary Docker creds for ECR | `string` | `"ecr-registry-pull-creds"` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser