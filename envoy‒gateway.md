# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "envoy_gateway" {
  source = "git::https://github.com/contiamo/terraform.git?ref=envoy-gateway/v1.0.0"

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
| [helm_release.envoy_gateway](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) | resource |
| [kubectl_manifest.envoy_gateway_crds](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_manifest.envoyproxy](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_manifest.gateway](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_manifest.gatewayclass](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_manifest.httproute_redirect](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [terraform_data.envoy_gateway_crds_version_check](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |
| [kubectl_file_documents.envoy_gateway_crds](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/data-sources/file_documents) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_gateways"></a> [gateways](#input\_gateways) | List of gateway configurations. Each gateway creates a GatewayClass, EnvoyProxy, Gateway, and HTTPRoute. | <pre>list(object({<br/>    name            = string               # Gateway name (e.g., "envoy-public")<br/>    enabled         = optional(bool, true) # Whether to create this gateway<br/>    envoyproxy_name = optional(string)     # Custom EnvoyProxy name (defaults to "{name}-proxy")<br/>    listeners = list(object({<br/>      domain          = string           # Domain pattern (e.g., "*.ctmo.io")<br/>      name            = string           # Listener name suffix (e.g., "ctmo" -> "http-ctmo", "https-ctmo")<br/>      tls_secret_name = optional(string) # Override the auto-generated TLS secret name. Use when reusing a Secret managed elsewhere (e.g. by an existing nginx Ingress) to avoid a fresh ACME issuance during cutover. If unset, the secret name is derived from `tls_secret_suffix`.<br/>    }))<br/>    lb_annotations      = map(string)               # LoadBalancer service annotations<br/>    gateway_annotations = optional(map(string), {}) # Extra annotations applied to the Gateway resource (merged with the cert-manager annotation)<br/>    tls_secret_suffix   = optional(string)          # TLS secret suffix pattern (default: "-tls-{idx}")<br/>    cert_manager_issuer = optional(string)          # Override default cert-manager issuer<br/>  }))</pre> | n/a | yes |
| <a name="input_cert_manager_cluster_issuer"></a> [cert\_manager\_cluster\_issuer](#input\_cert\_manager\_cluster\_issuer) | Default cert-manager ClusterIssuer name for TLS certificates (can be overridden per gateway) | `string` | `"letsencrypt-production-route53"` | no |
| <a name="input_chart_version"></a> [chart\_version](#input\_chart\_version) | Envoy Gateway Helm chart version. Drives both the controller (gateway-helm)<br/>and the bundled Envoy Gateway CRDs (gateway-crds-helm). The Gateway API CRD<br/>version pin is independent and managed by the gateway-api-crds module.<br/><br/>Must be one of the versions tracked in locals.tf<br/>(chart\_version\_to\_envoy\_crds\_map). New versions are added automatically by<br/>the daily update-envoy-gateway-crds workflow, or manually via:<br/>  ./envoy-gateway/scripts/update-envoy-crds.sh <new-version><br/><br/>See the Envoy Gateway compatibility matrix:<br/>https://gateway.envoyproxy.io/news/releases/matrix/ | `string` | `"v1.7.2"` | no |
| <a name="input_namespace"></a> [namespace](#input\_namespace) | Kubernetes namespace for Envoy Gateway | `string` | `"envoy-gateway-system"` | no |
| <a name="input_replicas"></a> [replicas](#input\_replicas) | Number of Envoy proxy replicas | `number` | `2` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_gateway_names"></a> [gateway\_names](#output\_gateway\_names) | List of enabled gateway names |
| <a name="output_gateways"></a> [gateways](#output\_gateways) | Map of gateway configurations with their service names |
| <a name="output_namespace"></a> [namespace](#output\_namespace) | The namespace where Envoy Gateway is deployed |
| <a name="output_service_names"></a> [service\_names](#output\_service\_names) | Map of gateway names to their Kubernetes service names (for DNS records) |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser