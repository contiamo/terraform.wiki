# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "onepassword_connect" {
  source = "git::https://github.com/contiamo/terraform.git?ref=onepassword-connect/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_helm"></a> [helm](#requirement\_helm) | >= 2.0 |
| <a name="requirement_kubectl"></a> [kubectl](#requirement\_kubectl) | >= 2.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_helm"></a> [helm](#provider\_helm) | >= 2.0 |
| <a name="provider_kubectl"></a> [kubectl](#provider\_kubectl) | >= 2.0 |
| <a name="provider_terraform"></a> [terraform](#provider\_terraform) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [helm_release.connect](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) | resource |
| [kubectl_manifest.httproute](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_manifest.onepassword_crds](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [terraform_data.onepassword_crds_version_check](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |
| [kubectl_file_documents.onepassword_crds](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/data-sources/file_documents) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_chart_version"></a> [chart\_version](#input\_chart\_version) | 1Password Connect Helm chart version. Drives both the Connect server and<br/>Operator images plus the bundled OnePasswordItem CRD.<br/><br/>Must be one of the versions tracked in locals.tf (chart\_version\_to\_crds\_map).<br/>New versions are added automatically by the daily<br/>update-onepassword-connect-crds workflow, or manually via:<br/>  ./onepassword-connect/scripts/update-onepassword-crds.sh <new-version><br/><br/>See the chart on GitHub:<br/>https://github.com/1Password/connect-helm-charts | `string` | `"2.4.1"` | no |
| <a name="input_connect_credentials_base64"></a> [connect\_credentials\_base64](#input\_connect\_credentials\_base64) | Base64-encoded contents of the `1password-credentials.json` file that<br/>authenticates the Connect server to 1Password's cloud. Required when<br/>`install_connect_server = true`. | `string` | `null` | no |
| <a name="input_extra_values"></a> [extra\_values](#input\_extra\_values) | Additional Helm values merged on top of the module's computed values.<br/>Use for chart-specific tuning (resources, tolerations, nodeSelector,<br/>etc.) not exposed as first-class variables. Deep-merged, so keys set by<br/>the module can still be overridden here. | `any` | `{}` | no |
| <a name="input_gateway_name"></a> [gateway\_name](#input\_gateway\_name) | Name of the Gateway resource the HTTPRoute attaches to. Required when `host` is set. | `string` | `null` | no |
| <a name="input_gateway_namespace"></a> [gateway\_namespace](#input\_gateway\_namespace) | Namespace of the Gateway resource. Required when `host` is set. | `string` | `null` | no |
| <a name="input_gateway_section_name"></a> [gateway\_section\_name](#input\_gateway\_section\_name) | sectionName of the Gateway listener the HTTPRoute attaches to. Required when `host` is set. | `string` | `null` | no |
| <a name="input_host"></a> [host](#input\_host) | Hostname to expose the Connect server at via Gateway API. When null, no<br/>HTTPRoute is created (useful for operator-only deployments or clusters<br/>where the Connect server is consumed in-cluster only). | `string` | `null` | no |
| <a name="input_install_connect_server"></a> [install\_connect\_server](#input\_install\_connect\_server) | Whether to deploy the Connect server component (maps to `connect.create`). | `bool` | `true` | no |
| <a name="input_install_operator"></a> [install\_operator](#input\_install\_operator) | Whether to deploy the Operator component (maps to `operator.create`). | `bool` | `true` | no |
| <a name="input_namespace"></a> [namespace](#input\_namespace) | Kubernetes namespace for 1Password Connect / Operator. | `string` | `"1password"` | no |
| <a name="input_operator_auth_method"></a> [operator\_auth\_method](#input\_operator\_auth\_method) | Operator authentication method.<br/>  * `connect`         — Operator talks to an in-cluster Connect server<br/>                        using a Connect API token (`operator_token`).<br/>  * `service-account` — Operator talks directly to 1Password's cloud<br/>                        using a Service Account token<br/>                        (`operator_service_account_token`). No Connect<br/>                        server required. | `string` | `"connect"` | no |
| <a name="input_operator_service_account_token"></a> [operator\_service\_account\_token](#input\_operator\_service\_account\_token) | 1Password Service Account token used by the Operator when<br/>`operator_auth_method = "service-account"`. Required in that configuration. | `string` | `null` | no |
| <a name="input_operator_token"></a> [operator\_token](#input\_operator\_token) | 1Password Connect API token used by the Operator when<br/>`operator_auth_method = "connect"`. Required in that configuration. | `string` | `null` | no |
| <a name="input_release_name"></a> [release\_name](#input\_release\_name) | Helm release name. Defaults to `connect-server` to preserve the release<br/>name on Contiamo EKS (where this module was first adopted). Override only<br/>when bootstrapping a fresh cluster. | `string` | `"connect-server"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_connect_http_url"></a> [connect\_http\_url](#output\_connect\_http\_url) | In-cluster base URL for the Connect API. |
| <a name="output_connect_service_name"></a> [connect\_service\_name](#output\_connect\_service\_name) | Kubernetes Service name for the Connect server (fixed by the chart's `connect.applicationName` default). See `connect_http_url` for the full in-cluster URL. |
| <a name="output_host"></a> [host](#output\_host) | External hostname for the Connect server (null when no HTTPRoute is created). |
| <a name="output_namespace"></a> [namespace](#output\_namespace) | Namespace where 1Password Connect / Operator is deployed. |
| <a name="output_release_name"></a> [release\_name](#output\_release\_name) | Helm release name. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser