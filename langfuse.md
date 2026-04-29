# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "langfuse" {
  source = "git::https://github.com/contiamo/terraform.git?ref=langfuse/v1.0.0"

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
| <a name="provider_helm"></a> [helm](#provider\_helm) | n/a |
| <a name="provider_kubernetes"></a> [kubernetes](#provider\_kubernetes) | n/a |
| <a name="provider_random"></a> [random](#provider\_random) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [helm_release.langfuse](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) | resource |
| [kubernetes_namespace_v1.langfuse](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/namespace_v1) | resource |
| [kubernetes_secret_v1.langfuse_admin](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/secret_v1) | resource |
| [random_password.admin_password](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |
| [random_password.clickhouse_password](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |
| [random_password.langfuse_public_key](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |
| [random_password.langfuse_secret_key](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |
| [random_password.minio_root_password](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |
| [random_password.nextauth_secret](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |
| [random_password.postgres_password](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |
| [random_password.salt](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |
| [random_password.valkey_password](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_admin_email"></a> [admin\_email](#input\_admin\_email) | The email address for the initial admin user | `string` | n/a | yes |
| <a name="input_langfuse_host"></a> [langfuse\_host](#input\_langfuse\_host) | The hostname for Langfuse ingress (e.g., langfuse.example.com) | `string` | n/a | yes |
| <a name="input_org_id"></a> [org\_id](#input\_org\_id) | The organisation ID for Langfuse initialisation | `string` | n/a | yes |
| <a name="input_org_name"></a> [org\_name](#input\_org\_name) | The organisation name for Langfuse initialisation | `string` | n/a | yes |
| <a name="input_project_id"></a> [project\_id](#input\_project\_id) | The project ID for Langfuse initialisation | `string` | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | The project name for Langfuse initialisation | `string` | n/a | yes |
| <a name="input_cert_manager_cluster_issuer"></a> [cert\_manager\_cluster\_issuer](#input\_cert\_manager\_cluster\_issuer) | The cert-manager ClusterIssuer to use for TLS certificates | `string` | `"letsencrypt-production"` | no |
| <a name="input_chart_version"></a> [chart\_version](#input\_chart\_version) | The version of the Langfuse Helm chart to deploy | `string` | `"1.0.0"` | no |
| <a name="input_clickhouse_volume_size"></a> [clickhouse\_volume\_size](#input\_clickhouse\_volume\_size) | Storage size for ClickHouse persistent volume | `string` | `"50Gi"` | no |
| <a name="input_ingress_class_name"></a> [ingress\_class\_name](#input\_ingress\_class\_name) | The Ingress class name to use for Langfuse ingress | `string` | `"nginx"` | no |
| <a name="input_langfuse_namespace"></a> [langfuse\_namespace](#input\_langfuse\_namespace) | The Kubernetes namespace where Langfuse will be deployed | `string` | `"langfuse"` | no |
| <a name="input_s3_volume_size"></a> [s3\_volume\_size](#input\_s3\_volume\_size) | Storage size for S3/MinIO persistent volume | `string` | `"50Gi"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_instructions"></a> [instructions](#output\_instructions) | Instructions for retrieving credentials and accessing Langfuse |
| <a name="output_langfuse_internal_url"></a> [langfuse\_internal\_url](#output\_langfuse\_internal\_url) | The internal Kubernetes service URL for Langfuse |
| <a name="output_langfuse_namespace"></a> [langfuse\_namespace](#output\_langfuse\_namespace) | The Kubernetes namespace where Langfuse is deployed |
| <a name="output_langfuse_url"></a> [langfuse\_url](#output\_langfuse\_url) | The URL where Langfuse UI is accessible |
| <a name="output_public_key"></a> [public\_key](#output\_public\_key) | Langfuse project public key for SDK integration |
| <a name="output_secret_key"></a> [secret\_key](#output\_secret\_key) | Langfuse project secret key for SDK integration |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser