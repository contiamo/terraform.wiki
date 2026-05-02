# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "envoy_gateway" {
  source = "git::https://github.com/contiamo/terraform.git?ref=envoy-gateway/v1.1.1"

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
| [kubectl_manifest.envoy_gateway_servicemonitor](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_manifest.envoy_proxy_podmonitor](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_manifest.envoyproxy](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_manifest.gateway](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_manifest.gatewayclass](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_manifest.grafana_dashboards](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_manifest.httproute_redirect](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [terraform_data.envoy_gateway_crds_version_check](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |
| [kubectl_file_documents.envoy_gateway_crds](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/data-sources/file_documents) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_gateways"></a> [gateways](#input\_gateways) | List of gateway configurations. Each gateway creates a GatewayClass, EnvoyProxy, Gateway, and HTTPRoute. | <pre>list(object({<br/>    name            = string               # Gateway name (e.g., "envoy-public")<br/>    enabled         = optional(bool, true) # Whether to create this gateway<br/>    envoyproxy_name = optional(string)     # Custom EnvoyProxy name (defaults to "{name}-proxy")<br/>    listeners = list(object({<br/>      domain          = string           # Domain pattern (e.g., "*.ctmo.io")<br/>      name            = string           # Listener name suffix (e.g., "ctmo" -> "http-ctmo", "https-ctmo")<br/>      tls_secret_name = optional(string) # Override the auto-generated TLS secret name. Use when reusing a Secret managed elsewhere (e.g. by an existing nginx Ingress) to avoid a fresh ACME issuance during cutover. If unset, the secret name is derived from `tls_secret_suffix`.<br/>    }))<br/>    lb_annotations      = map(string)               # LoadBalancer service annotations<br/>    gateway_annotations = optional(map(string), {}) # Extra annotations applied to the Gateway resource (merged with the cert-manager annotation)<br/>    tls_secret_suffix   = optional(string)          # TLS secret suffix pattern (default: "-tls-{idx}")<br/>    cert_manager_issuer = optional(string)          # Override default cert-manager issuer<br/>  }))</pre> | n/a | yes |
| <a name="input_cert_manager_cluster_issuer"></a> [cert\_manager\_cluster\_issuer](#input\_cert\_manager\_cluster\_issuer) | Default cert-manager ClusterIssuer name for TLS certificates (can be overridden per gateway) | `string` | `"letsencrypt-production-route53"` | no |
| <a name="input_chart_version"></a> [chart\_version](#input\_chart\_version) | Envoy Gateway Helm chart version. Drives both the controller (gateway-helm)<br/>and the bundled Envoy Gateway CRDs (gateway-crds-helm). The Gateway API CRD<br/>version pin is independent and managed by the gateway-api-crds module.<br/><br/>Must be one of the versions tracked in locals.tf<br/>(chart\_version\_to\_envoy\_crds\_map). New versions are added automatically by<br/>the daily update-envoy-gateway-crds workflow, or manually via:<br/>  ./envoy-gateway/scripts/update-envoy-crds.sh <new-version><br/><br/>See the Envoy Gateway compatibility matrix:<br/>https://gateway.envoyproxy.io/news/releases/matrix/ | `string` | `"v1.7.2"` | no |
| <a name="input_dashboard_label"></a> [dashboard\_label](#input\_dashboard\_label) | Label key the Grafana sidecar watches. Default matches kube-prometheus-stack's sidecar default (`grafana_dashboard`). | `string` | `"grafana_dashboard"` | no |
| <a name="input_dashboard_label_value"></a> [dashboard\_label\_value](#input\_dashboard\_label\_value) | Value paired with `dashboard_label`. Default matches the kube-prometheus-stack sidecar default (`1`). | `string` | `"1"` | no |
| <a name="input_enable_grafana_dashboards"></a> [enable\_grafana\_dashboards](#input\_enable\_grafana\_dashboards) | Install the upstream Envoy Gateway Grafana dashboards as a ConfigMap in<br/>`monitoring_namespace`, labelled for kube-prometheus-stack's Grafana<br/>sidecar to pick up. Dashboards are vendored under `dashboards/` and pinned<br/>to chart\_version. Refresh with scripts/update-envoy-dashboards.sh. | `bool` | `true` | no |
| <a name="input_enable_metrics_scraping"></a> [enable\_metrics\_scraping](#input\_enable\_metrics\_scraping) | Create a ServiceMonitor for the Envoy Gateway controller and a PodMonitor<br/>for the Envoy proxy fleet so Prometheus scrapes both control-plane and<br/>data-plane metrics. Requires the Prometheus Operator CRDs<br/>(monitoring.coreos.com/v1) to be present in the cluster — typically via<br/>kube-prometheus-stack. | `bool` | `true` | no |
| <a name="input_monitoring_namespace"></a> [monitoring\_namespace](#input\_monitoring\_namespace) | Namespace where kube-prometheus-stack runs. Hosts the dashboards ConfigMap and the ServiceMonitor / PodMonitor. | `string` | `"monitoring"` | no |
| <a name="input_namespace"></a> [namespace](#input\_namespace) | Kubernetes namespace for Envoy Gateway | `string` | `"envoy-gateway-system"` | no |
| <a name="input_replicas"></a> [replicas](#input\_replicas) | Number of Envoy proxy replicas | `number` | `2` | no |
| <a name="input_service_monitor_release_label"></a> [service\_monitor\_release\_label](#input\_service\_monitor\_release\_label) | Label key on ServiceMonitor / PodMonitor used by the Prometheus CR's selector. kube-prometheus-stack defaults to `release`. | `string` | `"release"` | no |
| <a name="input_service_monitor_release_value"></a> [service\_monitor\_release\_value](#input\_service\_monitor\_release\_value) | Value paired with `service_monitor_release_label` so Prometheus picks up the monitors. kube-prometheus-stack uses the Helm release name (typically `monitoring-stack`). | `string` | `"monitoring-stack"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_gateway_names"></a> [gateway\_names](#output\_gateway\_names) | List of enabled gateway names |
| <a name="output_gateways"></a> [gateways](#output\_gateways) | Map of gateway configurations with their service names |
| <a name="output_namespace"></a> [namespace](#output\_namespace) | The namespace where Envoy Gateway is deployed |
| <a name="output_service_names"></a> [service\_names](#output\_service\_names) | Map of gateway names to their Kubernetes service names (for DNS records) |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.1` (2026-05-02)

- :twisted_rightwards_arrows:**[PR #66](https://github.com/contiamo/terraform/pull/66)** - fix(envoy-gateway): server-side apply for dashboards ConfigMap (256 KiB cap)
- fix(envoy-gateway): use server-side apply for the dashboards ConfigMap<br><br>The 5 vendored Grafana dashboards total ~237 KB. The kubectl provider's<br>default client-side apply path stores the entire rendered object in the<br>`kubectl.kubernetes.io/last-applied-configuration` annotation, which<br>exceeds the kube-apiserver's 256 KiB per-object annotation cap and the<br>ConfigMap is rejected with:<br><br>  ConfigMap "envoy-gateway-grafana-dashboards" is invalid:<br>  metadata.annotations: Too long: may not be more than 262144 bytes<br><br>Server-side apply records ownership in metadata.managedFields instead,<br>which has no equivalent size limit.<br><br>force_conflicts is set so subsequent applies cleanly overwrite the<br>managed-by-Helm field manager that the upstream addons chart pattern<br>might claim if anyone ever installs the chart in parallel.

## `v1.1.0` (2026-05-02)

- :twisted_rightwards_arrows:**[PR #65](https://github.com/contiamo/terraform/pull/65)** - feat(envoy-gateway): vendor Grafana dashboards + monitors
- feat(envoy-gateway): vendor upstream Grafana dashboards + monitors<br><br>By default the envoy-gateway module now ships the 5 upstream dashboards<br>(Envoy Proxy Global, Envoy Clusters, Envoy Gateway Global, Resources<br>Monitor, Global Ratelimit) and a ServiceMonitor / PodMonitor pair so<br>kube-prometheus-stack scrapes both control-plane and data-plane metrics<br>out of the box.<br><br>- enable_grafana_dashboards (default true): renders a ConfigMap labelled<br>  grafana_dashboard=1 in the monitoring namespace; the kube-prometheus<br>  Grafana sidecar imports it automatically.<br>- enable_metrics_scraping (default true): creates a ServiceMonitor on<br>  the controller (port 'metrics' /metrics) and a PodMonitor on the<br>  Envoy proxy pods (port 'metrics' /stats/prometheus). Both carry<br>  release=monitoring-stack so the Prometheus CR's selector picks them<br>  up; override via service_monitor_release_{label,value} for non-default<br>  releases.<br>- Dashboards are vendored from envoyproxy/gateway @ v1.7.2 under<br>  dashboards/. Refresh on chart bumps with the new<br>  scripts/update-envoy-dashboards.sh.

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser