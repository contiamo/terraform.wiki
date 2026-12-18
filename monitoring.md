# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "monitoring" {
  source = "git::https://github.com/contiamo/terraform.git?ref=monitoring/v1.9.0"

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
| <a name="provider_aws"></a> [aws](#provider\_aws) | n/a |
| <a name="provider_helm"></a> [helm](#provider\_helm) | n/a |
| <a name="provider_kubernetes"></a> [kubernetes](#provider\_kubernetes) | n/a |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_loki_service_account_role"></a> [loki\_service\_account\_role](#module\_loki\_service\_account\_role) | terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts | 6.2.1 |

## Resources

| Name | Type |
|------|------|
| [aws_iam_policy.loki_storage_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [aws_s3_bucket.loki_storage](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket) | resource |
| [helm_release.blackbox_exporter](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) | resource |
| [helm_release.grafana_alloy](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) | resource |
| [helm_release.grafana_alloy_logs](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) | resource |
| [helm_release.loki](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) | resource |
| [helm_release.monitoring](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) | resource |
| [kubernetes_config_map_v1.loki_datasource](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/config_map_v1) | resource |
| [kubernetes_manifest.listener_set](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/manifest) | resource |
| [kubernetes_namespace_v1.monitoring](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/namespace_v1) | resource |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_alert_manager_gateway_parent_ref"></a> [alert\_manager\_gateway\_parent\_ref](#input\_alert\_manager\_gateway\_parent\_ref) | Gateway parentRef for the Alertmanager HTTPRoute (name/namespace/sectionName). Required unless listener\_set is set, which replaces it. | <pre>object({<br/>    name         = string<br/>    namespace    = string<br/>    section_name = string<br/>  })</pre> | `null` | no |
| <a name="input_alert_manager_host"></a> [alert\_manager\_host](#input\_alert\_manager\_host) | The host for Alert Manager | `string` | n/a | yes |
| <a name="input_alert_manager_slack_webhook_url"></a> [alert\_manager\_slack\_webhook\_url](#input\_alert\_manager\_slack\_webhook\_url) | The Slack Webhook URL for Alert Manager | `string` | n/a | yes |
| <a name="input_alert_manager_slack_webhook_url_web_endpoint_monitoring"></a> [alert\_manager\_slack\_webhook\_url\_web\_endpoint\_monitoring](#input\_alert\_manager\_slack\_webhook\_url\_web\_endpoint\_monitoring) | Slack Webhook URL for the Web Endpoint monitoring (blackbox exporter). Falls back to alert\_manager\_slack\_webhook\_url when empty. | `string` | `""` | no |
| <a name="input_aws_tags"></a> [aws\_tags](#input\_aws\_tags) | Tags to apply to AWS resources. S3 bucket for Loki storage and IAM role for Loki service account. | `map(string)` | <pre>{<br/>  "ManagedBy": "Terraform"<br/>}</pre> | no |
| <a name="input_blackbox_exporter"></a> [blackbox\_exporter](#input\_blackbox\_exporter) | Whether to install the Blackbox Exporter | `bool` | `true` | no |
| <a name="input_blackbox_exporter_version"></a> [blackbox\_exporter\_version](#input\_blackbox\_exporter\_version) | Blackbox exporter version. | `string` | `"9.0.0"` | no |
| <a name="input_grafana_admin_password"></a> [grafana\_admin\_password](#input\_grafana\_admin\_password) | The admin password for Grafana. | `string` | n/a | yes |
| <a name="input_grafana_admin_user"></a> [grafana\_admin\_user](#input\_grafana\_admin\_user) | The admin user for Grafana. | `string` | n/a | yes |
| <a name="input_grafana_auto_assign_org_id"></a> [grafana\_auto\_assign\_org\_id](#input\_grafana\_auto\_assign\_org\_id) | Default org ID for new OAuth users. 0 falls back to Grafana's default org (1). | `number` | `0` | no |
| <a name="input_grafana_extra_dashboard_providers"></a> [grafana\_extra\_dashboard\_providers](#input\_grafana\_extra\_dashboard\_providers) | Additional dashboard providers for multi-org support. Each entry mounts a ConfigMap at /var/lib/grafana/dashboards/<name> and provisions into the specified org. | <pre>list(object({<br/>    name           = string<br/>    org_id         = number<br/>    configmap_name = string<br/>  }))</pre> | `[]` | no |
| <a name="input_grafana_gateway_parent_ref"></a> [grafana\_gateway\_parent\_ref](#input\_grafana\_gateway\_parent\_ref) | Gateway parentRef for the Grafana HTTPRoute (name/namespace/sectionName). Required unless listener\_set is set, which replaces it. | <pre>object({<br/>    name         = string<br/>    namespace    = string<br/>    section_name = string<br/>  })</pre> | `null` | no |
| <a name="input_grafana_host"></a> [grafana\_host](#input\_grafana\_host) | The host for Grafana | `string` | n/a | yes |
| <a name="input_grafana_image_tag"></a> [grafana\_image\_tag](#input\_grafana\_image\_tag) | Grafana image tag (docker.io/grafana/grafana), overriding the one the<br/>kube-prometheus-stack chart's bundled Grafana chart pins. Use it to take a<br/>Grafana patch or security release before a chart ships it, for example<br/>"13.2.8". Null (default) keeps the chart's tag. Remove the override once<br/>kube\_prometheus\_version bundles that Grafana version or newer. | `string` | `null` | no |
| <a name="input_grafana_oauth_api_url"></a> [grafana\_oauth\_api\_url](#input\_grafana\_oauth\_api\_url) | OAuth API / userinfo URL. | `string` | `""` | no |
| <a name="input_grafana_oauth_auth_url"></a> [grafana\_oauth\_auth\_url](#input\_grafana\_oauth\_auth\_url) | OAuth authorization URL. | `string` | `""` | no |
| <a name="input_grafana_oauth_auto_login"></a> [grafana\_oauth\_auto\_login](#input\_grafana\_oauth\_auto\_login) | Skip the Grafana login page and redirect directly to the OAuth provider. | `bool` | `false` | no |
| <a name="input_grafana_oauth_client_id"></a> [grafana\_oauth\_client\_id](#input\_grafana\_oauth\_client\_id) | OAuth client ID. | `string` | `""` | no |
| <a name="input_grafana_oauth_client_secret"></a> [grafana\_oauth\_client\_secret](#input\_grafana\_oauth\_client\_secret) | OAuth client secret. | `string` | `""` | no |
| <a name="input_grafana_oauth_enabled"></a> [grafana\_oauth\_enabled](#input\_grafana\_oauth\_enabled) | Enable OAuth authentication for Grafana. | `bool` | `false` | no |
| <a name="input_grafana_oauth_name"></a> [grafana\_oauth\_name](#input\_grafana\_oauth\_name) | Display name for the OAuth provider (shown on the Grafana login page). | `string` | `"OAuth"` | no |
| <a name="input_grafana_oauth_role_attribute_path"></a> [grafana\_oauth\_role\_attribute\_path](#input\_grafana\_oauth\_role\_attribute\_path) | JMESPath expression used to resolve the Grafana role from the OAuth userinfo response. | `string` | `""` | no |
| <a name="input_grafana_oauth_role_attribute_strict"></a> [grafana\_oauth\_role\_attribute\_strict](#input\_grafana\_oauth\_role\_attribute\_strict) | If true, deny login when the Grafana role cannot be extracted via role\_attribute\_path. | `bool` | `false` | no |
| <a name="input_grafana_oauth_scopes"></a> [grafana\_oauth\_scopes](#input\_grafana\_oauth\_scopes) | OAuth scopes (space-separated). | `string` | `"openid email profile"` | no |
| <a name="input_grafana_oauth_skip_org_role_sync"></a> [grafana\_oauth\_skip\_org\_role\_sync](#input\_grafana\_oauth\_skip\_org\_role\_sync) | Skip syncing org roles from the OAuth provider on login (preserves manual org assignments). | `bool` | `false` | no |
| <a name="input_grafana_oauth_token_url"></a> [grafana\_oauth\_token\_url](#input\_grafana\_oauth\_token\_url) | OAuth token URL. | `string` | `""` | no |
| <a name="input_grafana_oauth_use_refresh_token"></a> [grafana\_oauth\_use\_refresh\_token](#input\_grafana\_oauth\_use\_refresh\_token) | Enable refresh token usage for OAuth. | `bool` | `true` | no |
| <a name="input_grafana_plugins"></a> [grafana\_plugins](#input\_grafana\_plugins) | List of Grafana plugins to install. | `list(string)` | `[]` | no |
| <a name="input_grafana_pvc_size"></a> [grafana\_pvc\_size](#input\_grafana\_pvc\_size) | The size of the Grafana Persistent Volume Claim. | `string` | n/a | yes |
| <a name="input_grafana_pvc_storage_class"></a> [grafana\_pvc\_storage\_class](#input\_grafana\_pvc\_storage\_class) | StorageClass for the Grafana PVC. Leave empty to use the cluster's default StorageClass. | `string` | `""` | no |
| <a name="input_grafana_resources"></a> [grafana\_resources](#input\_grafana\_resources) | Resource requests and limits for the Grafana container. The default reproduces what this module previously hardcoded (500m / 2Gi on both sides). | <pre>object({<br/>    requests = object({<br/>      cpu    = string<br/>      memory = string<br/>    })<br/>    limits = object({<br/>      cpu    = string<br/>      memory = string<br/>    })<br/>  })</pre> | <pre>{<br/>  "limits": {<br/>    "cpu": "500m",<br/>    "memory": "2Gi"<br/>  },<br/>  "requests": {<br/>    "cpu": "500m",<br/>    "memory": "2Gi"<br/>  }<br/>}</pre> | no |
| <a name="input_kube_prometheus_version"></a> [kube\_prometheus\_version](#input\_kube\_prometheus\_version) | kube-prometheus-stack Helm chart version. | `string` | n/a | yes |
| <a name="input_listener_set"></a> [listener\_set](#input\_listener\_set) | Serve Grafana and Alertmanager through a ListenerSet the module creates in<br/>the monitoring namespace, instead of attaching the HTTPRoutes to an existing<br/>Gateway listener. Use it when the Gateway has no listener for these hosts,<br/>such as the tailnet identity gateway (github.com/contiamo/tailnet-id-gateway),<br/>which takes per-app ListenerSets.<br/><br/>The ListenerSet attaches to gateway\_name in gateway\_namespace and has one<br/>HTTPS listener per host (sections "grafana" and "alertmanager"). cert-manager<br/>issues each host's certificate through cluster\_issuer, which must be able to<br/>validate both hosts (e.g. a Route 53 DNS-01 issuer). When set, the<br/>*\_gateway\_parent\_ref variables are ignored. Null (the default) keeps the<br/>routes on those Gateway listeners. | <pre>object({<br/>    gateway_name      = string<br/>    gateway_namespace = string<br/>    cluster_issuer    = string<br/>  })</pre> | `null` | no |
| <a name="input_loki_chunks_cache_allocated_memory_mb"></a> [loki\_chunks\_cache\_allocated\_memory\_mb](#input\_loki\_chunks\_cache\_allocated\_memory\_mb) | Memory in MB handed to the Loki chunks-cache memcached (its `-m` flag). The module derives the container memory request/limit from this as floor(x * 1.2), matching the chart's formula. Chart default is 8192; check `memcached_current_bytes` on the exporter before lowering it. | `number` | `8192` | no |
| <a name="input_loki_chunks_cache_cpu_request"></a> [loki\_chunks\_cache\_cpu\_request](#input\_loki\_chunks\_cache\_cpu\_request) | CPU request for the Loki chunks-cache memcached container. The chart hardcodes 500m, which these caches do not come close to using. | `string` | `"500m"` | no |
| <a name="input_loki_image_tag"></a> [loki\_image\_tag](#input\_loki\_image\_tag) | Loki image tag (docker.io/grafana/loki), overriding the chart's appVersion.<br/>Use it to take a Loki patch release before a chart ships it, for example<br/>"3.6.23". Null (default) keeps the chart's tag. Remove the override once<br/>loki\_version ships that Loki version or newer. | `string` | `null` | no |
| <a name="input_loki_results_cache_allocated_memory_mb"></a> [loki\_results\_cache\_allocated\_memory\_mb](#input\_loki\_results\_cache\_allocated\_memory\_mb) | Memory in MB handed to the Loki results-cache memcached (its `-m` flag). Derived request/limit as per loki\_chunks\_cache\_allocated\_memory\_mb. Chart default is 1024. | `number` | `1024` | no |
| <a name="input_loki_results_cache_cpu_request"></a> [loki\_results\_cache\_cpu\_request](#input\_loki\_results\_cache\_cpu\_request) | CPU request for the Loki results-cache memcached container. The chart hardcodes 500m. | `string` | `"500m"` | no |
| <a name="input_loki_retention_period"></a> [loki\_retention\_period](#input\_loki\_retention\_period) | How long Loki keeps logs, as a Loki duration in whole days (e.g. 730d, 365d), or 0s to keep them for ever. The compactor deletes older chunks and index tables from the bucket. The default, 730d, keeps two years. | `string` | `"730d"` | no |
| <a name="input_loki_retention_sweep_interval"></a> [loki\_retention\_sweep\_interval](#input\_loki\_retention\_sweep\_interval) | How often the Loki compactor applies retention (compactor.apply\_retention\_interval). Each sweep reads every index table, so a short interval means many S3 calls; 0s would sweep on every 10-minute compaction cycle. | `string` | `"24h"` | no |
| <a name="input_loki_storage_bucket_access_key_id"></a> [loki\_storage\_bucket\_access\_key\_id](#input\_loki\_storage\_bucket\_access\_key\_id) | Access key ID for the S3 bucket where Loki stores logs. Used only when target\_cluster != "eks"; EKS deployments authenticate via IRSA. | `string` | `""` | no |
| <a name="input_loki_storage_bucket_name"></a> [loki\_storage\_bucket\_name](#input\_loki\_storage\_bucket\_name) | The name of the S3 bucket where Loki will store logs. This bucket will be created by Terraform. | `string` | n/a | yes |
| <a name="input_loki_storage_bucket_secret_access_key"></a> [loki\_storage\_bucket\_secret\_access\_key](#input\_loki\_storage\_bucket\_secret\_access\_key) | Secret access key for the S3 bucket where Loki stores logs. Used only when target\_cluster != "eks"; EKS deployments authenticate via IRSA. | `string` | `""` | no |
| <a name="input_loki_storage_class_name"></a> [loki\_storage\_class\_name](#input\_loki\_storage\_class\_name) | StorageClass for Loki PVCs (read/write/backend persistence). Only used when target\_cluster != "eks". | `string` | `"gp2"` | no |
| <a name="input_loki_version"></a> [loki\_version](#input\_loki\_version) | Loki Helm chart version. | `string` | n/a | yes |
| <a name="input_oidc_provider_arn"></a> [oidc\_provider\_arn](#input\_oidc\_provider\_arn) | ARN of the OIDC provider for the EKS cluster (IRSA for the Loki service account). Leave empty for non-EKS deployments. | `string` | `""` | no |
| <a name="input_prometheus_resources"></a> [prometheus\_resources](#input\_prometheus\_resources) | Resource requests (and optional limits) for the Prometheus container. The default reserves roughly what Prometheus uses on our clusters (665-870 MiB, a few dozen millicores) and sets no limit, so large dashboard queries are not OOM-killed. | <pre>object({<br/>    requests = map(string)<br/>    limits   = optional(map(string), {})<br/>  })</pre> | <pre>{<br/>  "requests": {<br/>    "cpu": "100m",<br/>    "memory": "1Gi"<br/>  }<br/>}</pre> | no |
| <a name="input_prometheus_retention"></a> [prometheus\_retention](#input\_prometheus\_retention) | How long Prometheus keeps data, in Prometheus duration format (e.g. 30d, 12w). The size-based limit from prometheus\_storage\_size\_gb applies as well; whichever is reached first wins. | `string` | `"30d"` | no |
| <a name="input_prometheus_storage_class"></a> [prometheus\_storage\_class](#input\_prometheus\_storage\_class) | StorageClass for the Prometheus volume. Leave empty to use grafana\_pvc\_storage\_class, and if that is empty too, the cluster's default StorageClass. Clusters without a default class (OTC CCE) therefore need one of the two set. | `string` | `""` | no |
| <a name="input_prometheus_storage_size_gb"></a> [prometheus\_storage\_size\_gb](#input\_prometheus\_storage\_size\_gb) | Size in GiB of the Prometheus volume. Prometheus also gets a size-based retention of 90% of this figure (in GB), so it deletes the oldest data before the volume fills, whatever prometheus\_retention says. 30 GiB holds about 30 days for a cluster with ~200k series. | `number` | `30` | no |
| <a name="input_target_cluster"></a> [target\_cluster](#input\_target\_cluster) | Target cluster type. 'eks' uses IRSA for Loki bucket access; any other value provisions Loki with static AWS credentials and a PVC-backed storage class. | `string` | `"eks"` | no |
| <a name="input_target_namespace"></a> [target\_namespace](#input\_target\_namespace) | The namespace where the monitoring stack will be deployed. | `string` | `"monitoring"` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.9.0` (2026-12-18)

- :twisted_rightwards_arrows:**[PR #135](https://github.com/contiamo/terraform/pull/135)** - feat(monitoring): ship connections blocked by network policies to Loki on EKS
- feat(monitoring): ship connections blocked by network policies to Loki on EKS<br><br>The VPC CNI node agent writes blocked connections to a file on the node<br>instead of its container output, so the alloy-logs pod pipeline never<br>sees them. alloy-logs now also tails that file on EKS and keeps only the<br>DENY lines, under job="network-policy-agent".

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#135 -->

## `v1.8.0` (2026-12-18)

- :twisted_rightwards_arrows:**[PR #134](https://github.com/contiamo/terraform/pull/134)** - feat(monitoring): stop reading Secrets across the cluster
- feat(monitoring): stop reading Secrets across the cluster<br><br>Grafana's sidecars watch only the stack's namespace, the Loki rules sidecar is off, Alloy gets narrow rules and kube-state-metrics skips Secrets. Dashboards in other namespaces, loki_rule ConfigMaps and kube_secret_* metrics are no longer picked up.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#134 -->

## `v1.7.1` (2026-12-10)

- :twisted_rightwards_arrows:**[PR #130](https://github.com/contiamo/terraform/pull/130)** - fix(monitoring): give the Loki release a 15 min Helm timeout

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#130 -->

## `v1.7.0` (2026-12-09)

- :twisted_rightwards_arrows:**[PR #128](https://github.com/contiamo/terraform/pull/128)** - feat(monitoring): optional grafana_image_tag and loki_image_tag overrides
- feat(monitoring): optional grafana_image_tag and loki_image_tag overrides<br><br>Lets callers take a Grafana or Loki patch release before a chart bundles it<br>(Grafana 13.2.8 security release on kube-prometheus-stack 92.0.0, Loki<br>3.6.23 on chart 7.x). Unset, the inputs add nothing to the Helm values, so<br>existing callers see no plan change.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#128 -->

## `v1.6.2` (2026-11-18)

- :twisted_rightwards_arrows:**[PR #124](https://github.com/contiamo/terraform/pull/124)** - fix(monitoring): give alloy-logs node-critical priority so it schedules on full nodes
- fix(monitoring): give alloy-logs node-critical priority so it schedules on full nodes<br><br>On EKS three alloy-logs pods stayed Pending on nodes that were already<br>full (pod count or memory), and the helm release timed out. Without a<br>priority class the pods could not preempt anything.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#124 -->

## `v1.6.1` (2026-11-18)

- :twisted_rightwards_arrows:**[PR #123](https://github.com/contiamo/terraform/pull/123)** - fix(monitoring): ship pod logs from node files so short-lived pods are not lost
- fix(monitoring): ship pod logs from node files so short-lived pods are not lost<br><br>alloy-v1 streamed pod logs through the Kubernetes API and kept only<br>Pending/Running pods as targets. Pods that finished within a second or<br>two were often gone from the target list before Alloy started reading<br>them: over 7 days on EKS, 46% of ctmo-go notion runs and 38% of<br>slack-notify runs left no logs in Loki.<br><br>Pod logs now come from a new alloy-logs DaemonSet that tails the<br>kubelet's files under /var/log/pods on its own node, with no phase<br>filter. The files hold a container's output from its first byte until<br>the pod object is deleted. Stream labels stay the same except job,<br>which becomes loki.source.file.pods. Read positions live on a hostPath<br>so a restarted pod does not re-ship its files.<br><br>alloy-v1 keeps shipping cluster events only, as a single replica, so<br>each event is shipped once. It waits for the DaemonSet, so the switch<br>overlaps instead of leaving a gap.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#123 -->

## `v1.6.0` (2026-11-12)

- :twisted_rightwards_arrows:**[PR #118](https://github.com/contiamo/terraform/pull/118)** - feat(monitoring): optional ListenerSet for the Grafana and Alertmanager routes
- feat(monitoring): optional ListenerSet for the Grafana and Alertmanager routes<br><br>With listener_set set, the module creates a ListenerSet in the monitoring<br>namespace with one HTTPS listener per host and attaches both HTTPRoutes to<br>it, for Gateways without a shared listener for these hosts, such as the<br>tailnet identity gateway. The *_gateway_parent_ref variables become<br>optional; with them set, the rendered values are unchanged.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#118 -->

## `v1.5.0` (2026-11-04)

- :twisted_rightwards_arrows:**[PR #113](https://github.com/contiamo/terraform/pull/113)** - feat(monitoring): Loki retention of two years, swept once a day
- feat(monitoring): Loki retention of two years, swept once a day<br><br>Retention has been on since v1.2.0 (for the deletion API) with<br>retention_period 0s, and the compactor applied it on every 10-minute<br>compaction cycle. Each pass walks every index table (870 on EKS, 696 on<br>OTC), which added about 150k S3 LIST and 170k GET calls a day.<br><br>- loki_retention_period (default 730d) deletes logs older than two years.<br>- loki_retention_sweep_interval (default 24h) sets<br>  compactor.apply_retention_interval.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#113 -->

## `v1.4.0` (2026-11-03)

- :twisted_rightwards_arrows:**[PR #112](https://github.com/contiamo/terraform/pull/112)** - feat(monitoring): persistent volume, retention and requests for Prometheus
- feat(monitoring): persistent volume, retention and requests for Prometheus<br><br>Prometheus kept its TSDB in an emptyDir, so every restart (node<br>replacement, consolidation) lost the history. New inputs, all with<br>defaults so existing callers pick them up on a version bump:<br><br>- prometheus_storage_size_gb (30): PVC size; size-based retention at 90%<br>- prometheus_retention (30d)<br>- prometheus_storage_class (""): falls back to grafana_pvc_storage_class,<br>  then the cluster default (OTC has no default class)<br>- prometheus_resources: requests 100m / 1Gi, no limits

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#112 -->

## `v1.3.0` (2026-10-27)

- :twisted_rightwards_arrows:**[PR #110](https://github.com/contiamo/terraform/pull/110)** - feat(monitoring): enable Loki log deletion API on non-EKS (OTC)

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#110 -->

## `v1.2.0` (2026-10-26)

- :twisted_rightwards_arrows:**[PR #108](https://github.com/contiamo/terraform/pull/108)** - feat(monitoring): enable Loki log deletion API on EKS

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#108 -->

## `v1.1.4` (2026-10-07)

- :twisted_rightwards_arrows:**[PR #103](https://github.com/contiamo/terraform/pull/103)** - fix(monitoring): drop dead intervals from the HeartBeat route
- fix(monitoring): drop dead intervals from the HeartBeat route<br><br>The HeartBeat route carried group_wait 0s / group_interval 50s /<br>repeat_interval 40s for the retired Cole dead-man's-switch webhook. The<br>cole receiver is commented out and the route points at "null", so the<br>intervals do nothing, and Alertmanager >= 0.32 warns on every reload that<br>repeat_interval is below group_interval. Make it a plain<br>alertname -> null route like Watchdog.<br><br>Also drop the never-substituted environment: ENV_SLUG_PLACEHOLDER<br>annotation from the HeartBeat rule.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#103 -->

## `v1.1.3` (2026-10-06)

- :twisted_rightwards_arrows:**[PR #100](https://github.com/contiamo/terraform/pull/100)** - fix(monitoring): set Alertmanager externalUrl to the public host
- fix(monitoring): set Alertmanager externalUrl to the public host<br><br>Slack notifications linked to the in-cluster Service URL<br>(http://monitoring-stack-kube-prom-alertmanager.monitoring:9093/...)<br>because the Alertmanager CR never had externalUrl set. Both the message<br>title link and the "Silence" button use .ExternalURL, so neither<br>resolved from outside the cluster.<br><br>alertmanager.alertmanagerSpec.externalUrl now follows<br>var.alert_manager_host, mirroring what grafana.ini server.root_url<br>already does with var.grafana_host.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#100 -->

## `v1.1.2` (2026-09-24)

- :twisted_rightwards_arrows:**[PR #97](https://github.com/contiamo/terraform/pull/97)** - fix(monitoring): bump Grafana Alloy chart to 1.12.1 (Alloy v1.19.2)
- fix(monitoring): bump Grafana Alloy chart to 1.12.1 (Alloy v1.19.2)<br><br>Alloy v1.8.2 is built on client-go 1.32 and predates Kubernetes 1.35/1.36.<br>Chart changelog 1.0.2..1.12.1 lists no breaking changes; none of the<br>components used here (loki.source.kubernetes_events, loki.source.kubernetes,<br>discovery.kubernetes, discovery.relabel, loki.write) changed arguments.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#97 -->

## `v1.1.1` (2026-08-27)

- :twisted_rightwards_arrows:**[PR #94](https://github.com/contiamo/terraform/pull/94)** - fix(monitoring): set Loki replication_factor to 1 on non-EKS clusters
- fix(monitoring): set Loki replication_factor to 1 on non-EKS clusters<br><br>The non-EKS values template pins write.replicas: 2 while leaving the chart's<br>replication_factor at 3. Loki's ring write quorum is floor(RF/2)+1, so the<br>quorum is 2 and there is no headroom: every rolling restart or node drain<br>takes one ingester out, leaves a single live replica, and writes fail with<br><br>  at least 2 live replicas required<br><br>losing logs for that window. Observed on Contiamo OTC CCE during the Loki<br>7.3.0 upgrade, where the canary logged exactly that while the write pods<br>cycled.<br><br>replication_factor: 1 makes the quorum 1, so writes survive one ingester<br>being away.<br><br>Two alternatives were rejected:<br><br>  * replication_factor: 2 does not help. floor(2/2)+1 is still 2, so it also<br>    requires both replicas up.<br>  * write.replicas: 3 does not work on a two-node cluster. The chart applies<br>    HARD pod anti-affinity to the write component<br>    (requiredDuringSchedulingIgnoredDuringExecution, topologyKey<br>    kubernetes.io/hostname), so the third pod is unschedulable. On OTC the<br>    cluster autoscaler is configured with scale-up-unscheduled-pod-enabled and<br>    max-nodes-total: 3, so it would provision an extra node to satisfy it --<br>    the opposite of what CON-2763 is trying to achieve.<br><br>Trade-off accepted: each log line is held by one ingester rather than<br>replicated. A graceful drain flushes on shutdown and the WAL on the PVC covers<br>restart, so the exposure is an ungraceful loss of an ingester holding<br>unflushed chunks. Acceptable for internal observability.<br><br>EKS is deliberately untouched and needs no equivalent change: its template<br>never overrode replicas, so it inherits the chart default of 3, which already<br>matches replication_factor: 3 and tolerates losing one ingester. Verified by<br>rendering the EKS template before and after -- byte-identical.<br><br>Verified the non-EKS rendered diff is four lines: replication_factor 3 -> 1<br>plus three checksum/config annotations. loki.commonConfig is merged rather<br>than replaced, so path_prefix: /var/loki is retained.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#94 -->

## `v1.1.0` (2026-08-27)

- :twisted_rightwards_arrows:**[PR #93](https://github.com/contiamo/terraform/pull/93)** - feat(monitoring): expose Loki cache and Grafana resource sizing
- feat(monitoring): expose Loki cache and Grafana resource sizing<br><br>The Loki chart ships caches tuned for high-volume deployments: chunksCache<br>defaults to 8192 MB and resultsCache to 1024 MB. It derives each memcached<br>container's memory request and limit as round(allocatedMemory * 1.2) and<br>hardcodes a 500m CPU request per cache. Grafana's 500m / 2Gi was hardcoded in<br>this module's own values template.<br><br>On a small cluster that reserves roughly 13 GiB of memory requests and 1.5<br>vCPU for two caches and Grafana -- frequently more than every application<br>workload combined, and enough to stop the cluster autoscaler from ever<br>scaling down, since it measures utilisation as requests over allocatable.<br><br>Measured on the two clusters that consume this module:<br><br>  OTC  chunks 6.18 GiB stored of 8 GiB over 354 days, ~18 MiB/day<br>       results 3,910 bytes of 1 GiB, 11 items<br>       grafana 11m CPU, 390Mi<br>  EKS  chunks 2.03 GiB of 8 GiB over 5.8 days, ~350 MiB/day<br>       results 21 KB of 1 GiB, 39 items<br>       grafana 3m CPU, 341Mi<br><br>Add five variables covering both caches and Grafana. Every default reproduces<br>the value in effect today, so adopting this version changes nothing until a<br>caller opts in.<br><br>The memcached memory request is derived here rather than exposed, mirroring<br>the chart's own integer formula div (add (mul x 12) 5) 10. Setting `resources`<br>in the chart replaces the whole block, so a caller able to set `-m` and the<br>memory limit independently could pair -m 1024 with a 256Mi limit and OOMKill<br>the cache on first fill. Deriving it makes that unrepresentable.<br><br>Cache blocks are added to both the EKS and non-EKS Loki templates so the two<br>clusters stay in step. Verified the keys and the formula are unchanged in Loki<br>chart 6.23.0, 6.29.0, 6.55.0 and 7.3.0.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#93 -->

## `v1.0.1` (2026-06-23)

- :twisted_rightwards_arrows:**[PR #82](https://github.com/contiamo/terraform/pull/82)** - fix(monitoring): use data.aws_region.current.region (not deprecated .id)
- fix(monitoring): use data.aws_region.current.region (not .id)<br><br>The loki helm_release sourced LOKI_BUCKET_AWS_REGION from<br>data.aws_region.current.id, which the AWS provider v6 deprecated<br>("Use 'region' instead. This attribute will be removed in a future<br>version of the provider"). Consumers (Contiamo EKS + OTC monitoring)<br>see a "Value derived from a deprecated source" warning on every plan.<br><br>Switch to data.aws_region.current.region. The two attributes return<br>the same value, so this is a no-op for the rendered loki values — no<br>diff on the helm_release, just the warning cleared.<br><br>Verified against contiamo-eks via a local plan with the module pinned<br>to this branch's working tree: the aws_region deprecation warning is<br>gone and helm_release.loki shows no value change.

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser