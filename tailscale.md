# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "tailscale" {
  source = "git::https://github.com/contiamo/terraform.git?ref=tailscale/v1.0.0"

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
| [kubernetes_namespace_v1.tailscale](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/namespace_v1) | resource |
| [kubernetes_role_binding_v1.tailscale](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/role_binding_v1) | resource |
| [kubernetes_role_v1.tailscale](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/role_v1) | resource |
| [kubernetes_secret_v1.tailscale_auth](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/secret_v1) | resource |
| [kubernetes_service_account_v1.tailscale](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/service_account_v1) | resource |
| [kubernetes_service_v1.tailscale-subnet-router](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/service_v1) | resource |
| [kubernetes_stateful_set_v1.tailscale-subnet-router](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/stateful_set_v1) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_create_tailscale_auth_key_secret"></a> [create\_tailscale\_auth\_key\_secret](#input\_create\_tailscale\_auth\_key\_secret) | Determines whether to create a Kubernetes secret for the Tailscale auth key.<br/>Set to false if you've already created the secret manually | `bool` | `true` | no |
| <a name="input_image_name"></a> [image\_name](#input\_image\_name) | Tailscale image name | `string` | `"ghcr.io/tailscale/tailscale"` | no |
| <a name="input_image_tag"></a> [image\_tag](#input\_image\_tag) | Tailscale image tag | `string` | `"v1.34.1"` | no |
| <a name="input_k8s_cluster_pod_cidr"></a> [k8s\_cluster\_pod\_cidr](#input\_k8s\_cluster\_pod\_cidr) | Kubernetes cluster pod CIDR | `string` | n/a | yes |
| <a name="input_k8s_cluster_service_cidr"></a> [k8s\_cluster\_service\_cidr](#input\_k8s\_cluster\_service\_cidr) | Kubernetes cluster service CIDR | `string` | n/a | yes |
| <a name="input_k8s_namespace"></a> [k8s\_namespace](#input\_k8s\_namespace) | Kubernetes namespace to deploy to | `string` | `"tailscale"` | no |
| <a name="input_router_machine_name"></a> [router\_machine\_name](#input\_router\_machine\_name) | Name of the router machine. This name will be used as the pod name and will appear in your Tailscale machine list | `string` | `"tailscale-subnet-router"` | no |
| <a name="input_tailscale_auth_key"></a> [tailscale\_auth\_key](#input\_tailscale\_auth\_key) | Tailscale auth key | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser