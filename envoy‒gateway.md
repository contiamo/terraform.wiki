# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "envoy_gateway" {
  source = "git::https://github.com/contiamo/terraform.git?ref=envoy-gateway/v1.12.1"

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

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_cert_manager_cluster_issuer"></a> [cert\_manager\_cluster\_issuer](#input\_cert\_manager\_cluster\_issuer) | Default cert-manager ClusterIssuer name for TLS certificates (can be overridden per gateway) | `string` | `"letsencrypt-production-route53"` | no |
| <a name="input_chart_version"></a> [chart\_version](#input\_chart\_version) | Envoy Gateway Helm chart version. Drives both the controller (gateway-helm)<br/>and the bundled Envoy Gateway CRDs (gateway-crds-helm). The Gateway API CRD<br/>version pin is independent and managed by the gateway-api-crds module.<br/><br/>Must be one of the versions tracked in locals.tf<br/>(chart\_version\_to\_envoy\_crds\_map). New versions are added automatically by<br/>the daily update-envoy-gateway-crds workflow, or manually via:<br/>  ./envoy-gateway/scripts/update-envoy-crds.sh <new-version><br/><br/>See the Envoy Gateway compatibility matrix:<br/>https://gateway.envoyproxy.io/news/releases/matrix/ | `string` | `"v1.10.0"` | no |
| <a name="input_dashboard_label"></a> [dashboard\_label](#input\_dashboard\_label) | Label key the Grafana sidecar watches. Default matches kube-prometheus-stack's sidecar default (`grafana_dashboard`). | `string` | `"grafana_dashboard"` | no |
| <a name="input_dashboard_label_value"></a> [dashboard\_label\_value](#input\_dashboard\_label\_value) | Value paired with `dashboard_label`. Default matches the kube-prometheus-stack sidecar default (`1`). | `string` | `"1"` | no |
| <a name="input_enable_grafana_dashboards"></a> [enable\_grafana\_dashboards](#input\_enable\_grafana\_dashboards) | Install the upstream Envoy Gateway Grafana dashboards as a ConfigMap in<br/>`monitoring_namespace`, labelled for kube-prometheus-stack's Grafana<br/>sidecar to pick up. Dashboards are vendored under `dashboards/` and pinned<br/>to chart\_version. Refresh with scripts/update-envoy-dashboards.sh. | `bool` | `true` | no |
| <a name="input_enable_metrics_scraping"></a> [enable\_metrics\_scraping](#input\_enable\_metrics\_scraping) | Create a ServiceMonitor for the Envoy Gateway controller and a PodMonitor<br/>for the Envoy proxy fleet so Prometheus scrapes both control-plane and<br/>data-plane metrics. Requires the Prometheus Operator CRDs<br/>(monitoring.coreos.com/v1) to be present in the cluster — typically via<br/>kube-prometheus-stack. | `bool` | `true` | no |
| <a name="input_gateways"></a> [gateways](#input\_gateways) | List of gateway configurations. Each gateway creates a GatewayClass, EnvoyProxy, Gateway, and HTTPRoute. | <pre>list(object({<br/>    name            = string               # Gateway name (e.g., "envoy-public")<br/>    enabled         = optional(bool, true) # Whether to create this gateway<br/>    envoyproxy_name = optional(string)     # Custom EnvoyProxy name (defaults to "{name}-proxy")<br/>    # Per-host HTTP+HTTPS listener pairs to create on the Gateway. When<br/>    # empty (the default), the Gateway is created in "ListenerSet-only"<br/>    # mode: no per-host listeners, no cert-manager annotation, no<br/>    # HTTP->HTTPS redirect HTTPRoute, and a single placeholder HTTP<br/>    # listener (`anchor-http`, port 80, no hostname filter) is synthesised<br/>    # so the Gateway resource passes the Gateway API CRD's `listeners`<br/>    # minItems=1 check. Attach per-host listeners via ListenerSets owned<br/>    # by the consuming chart instead.<br/>    listeners = optional(list(object({<br/>      domain          = string           # Domain pattern (e.g., "*.ctmo.io")<br/>      name            = string           # Listener name suffix (e.g., "ctmo" -> "http-ctmo", "https-ctmo")<br/>      tls_secret_name = optional(string) # Override the auto-generated TLS secret name. Use when reusing a Secret managed elsewhere (e.g. by an existing nginx Ingress) to avoid a fresh ACME issuance during cutover. If unset, the secret name is derived from `tls_secret_suffix`.<br/>    })), [])<br/>    lb_annotations      = map(string)                    # LoadBalancer service annotations<br/>    gateway_annotations = optional(map(string), {})      # Extra annotations applied to the Gateway resource (merged with the cert-manager annotation when listeners is non-empty)<br/>    tls_secret_suffix   = optional(string, "-tls-{idx}") # TLS secret suffix pattern. Only consumed when listeners is non-empty.<br/>    cert_manager_issuer = optional(string)               # Override default cert-manager issuer<br/>    # Which ListenerSets are allowed to attach to this Gateway. Maps to<br/>    # spec.allowedListeners.namespaces.from on the Gateway resource.<br/>    # Possible values:<br/>    #   * "All"  — ListenerSets in any namespace can attach (our default;<br/>    #              enables chart-author-owned ListenerSets that live in<br/>    #              the chart's own namespace).<br/>    #   * "Same" — only ListenerSets in envoy-gateway-system can attach.<br/>    #   * "None" — no ListenerSets attach; only listeners defined inline<br/>    #              on the Gateway are honoured. This is the Gateway API<br/>    #              spec default — flipped to "All" here because shipping<br/>    #              the cluster wildcard plus per-host ListenerSets is the<br/>    #              standard Contiamo pattern.<br/>    # SNI hostname matching still applies regardless of this setting, so a<br/>    # ListenerSet can't hijack an already-served hostname.<br/>    allowed_listeners_from = optional(string, "All")<br/>    # Pod topology spread constraints applied to the Envoy proxy pods for<br/>    # this gateway. Renders to<br/>    # `spec.provider.kubernetes.envoyDeployment.pod.topologySpreadConstraints`<br/>    # on the EnvoyProxy CR.<br/>    #<br/>    # The module default is a single strict zonal spread (maxSkew=1,<br/>    # topologyKey=topology.kubernetes.io/zone, whenUnsatisfiable=<br/>    # DoNotSchedule). With the typical 2-replicas-across-3-AZs Contiamo<br/>    # setup this guarantees each replica lands in a different AZ — the<br/>    # failure mode that prompted this field was both Envoy replicas<br/>    # landing in the same AZ during a node-churn, where the cluster's LB<br/>    # only served a subset of AZs and the same-AZ replica was the one<br/>    # not registered as a target. Set to `[]` to disable spread entirely.<br/>    #<br/>    # `label_selector` is optional: when null, defaults to<br/>    # `gateway.envoyproxy.io/owning-gateway-name = <gateway name>` so the<br/>    # constraint only counts pods belonging to this gateway and doesn't<br/>    # interact with other gateways' proxies in the same namespace.<br/>    topology_spread_constraints = optional(list(object({<br/>      max_skew           = number<br/>      topology_key       = string # e.g. "topology.kubernetes.io/zone"<br/>      when_unsatisfiable = string # "DoNotSchedule" or "ScheduleAnyway"<br/>      label_selector = optional(object({<br/>        match_labels = optional(map(string))<br/>      }))<br/>      })), [<br/>      {<br/>        max_skew           = 1<br/>        topology_key       = "topology.kubernetes.io/zone"<br/>        when_unsatisfiable = "DoNotSchedule"<br/>      }<br/>    ])<br/>  }))</pre> | n/a | yes |
| <a name="input_monitoring_namespace"></a> [monitoring\_namespace](#input\_monitoring\_namespace) | Namespace where kube-prometheus-stack runs. Hosts the dashboards ConfigMap and the ServiceMonitor / PodMonitor. | `string` | `"monitoring"` | no |
| <a name="input_namespace"></a> [namespace](#input\_namespace) | Kubernetes namespace for Envoy Gateway | `string` | `"envoy-gateway-system"` | no |
| <a name="input_proxy_resources"></a> [proxy\_resources](#input\_proxy\_resources) | Resource requests (and optional limits) for the Envoy proxy container of every gateway, rendered to `spec.provider.kubernetes.envoyDeployment.container.resources` on each EnvoyProxy. Null keeps Envoy Gateway's default (requests 100m CPU / 512Mi memory, no limits). Envoy's memory grows with routes and open connections; check `container_memory_working_set_bytes{container="envoy"}` before lowering it. | <pre>object({<br/>    requests = map(string)<br/>    limits   = optional(map(string), {})<br/>  })</pre> | `null` | no |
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

## `v1.12.1` (2026-11-15)

- :twisted_rightwards_arrows:**[PR #122](https://github.com/contiamo/terraform/pull/122)** - fix(envoy-gateway): keep external-dns off the HTTPS redirect route, which published the listener wildcards

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#122 -->

## `v1.12.0` (2026-11-12)

- :twisted_rightwards_arrows:**[PR #119](https://github.com/contiamo/terraform/pull/119)** - feat(envoy-gateway): proxy_resources sets the Envoy proxy container's requests and limits
- feat(envoy-gateway): proxy_resources sets the Envoy proxy container's requests and limits<br><br>Envoy Gateway's default reserves 512Mi per proxy pod; the proxies on EKS<br>use about 35Mi. Null keeps the current default, so existing callers see<br>no change.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#119 -->

## `v1.11.0` (2026-11-09)

- :twisted_rightwards_arrows:**[PR #116](https://github.com/contiamo/terraform/pull/116)** - feat(envoy-gateway): add CRDs v1.10.0

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#116 -->

## `v1.10.0` (2026-10-27)

- :twisted_rightwards_arrows:**[PR #109](https://github.com/contiamo/terraform/pull/109)** - feat(envoy-gateway): add CRDs v1.9.3

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#109 -->

## `v1.9.0` (2026-09-29)

- :twisted_rightwards_arrows:**[PR #98](https://github.com/contiamo/terraform/pull/98)** - feat(envoy-gateway): add CRDs v1.9.2

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#98 -->

## `v1.8.0` (2026-09-07)

- :twisted_rightwards_arrows:**[PR #95](https://github.com/contiamo/terraform/pull/95)** - feat(envoy-gateway): add CRDs v1.9.1

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#95 -->

## `v1.7.0` (2026-06-23)

- :twisted_rightwards_arrows:**[PR #80](https://github.com/contiamo/terraform/pull/80)** - feat(envoy-gateway): add CRDs v1.8.1

## `v1.6.0` (2026-05-26)

- :twisted_rightwards_arrows:**[PR #78](https://github.com/contiamo/terraform/pull/78)** - feat(envoy-gateway): topology spread constraints on Envoy proxy pods
- feat(envoy-gateway): topology spread constraints on Envoy proxy pods<br><br>Adds a `topology_spread_constraints` field per gateway, plumbed through<br>to `spec.provider.kubernetes.envoyDeployment.pod.topologySpreadConstraints`<br>on the EnvoyProxy CR. Defaults to a single strict zonal spread<br>(`maxSkew=1, topologyKey=topology.kubernetes.io/zone,<br>whenUnsatisfiable=DoNotSchedule`) so the scheduler is forced to place<br>replicas in different AZs.<br><br>## Why<br><br>On Contiamo EKS yesterday, both `envoy-public` replicas landed in<br>`eu-central-1c` during a Karpenter-driven node churn. The cluster's<br>public NLB was only serving 1a + 1b (the public subnet in 1c was<br>missing the `kubernetes.io/role/elb` tag), so both replicas were marked<br>`Target.NotInUse` and the public Gateway dropped TLS for the duration.<br>Mitigation was a manual pod delete to force a reschedule into a<br>served AZ.<br><br>The subnet-tag root cause was fixed out-of-band by tagging the missing<br>public-c subnet, but the module had no defence against the same class<br>of incident: with no spread constraint, the scheduler is free to<br>co-locate Envoy replicas on the same node or AZ, and a single-AZ<br>failure (LB-served or otherwise) takes the Gateway down even when<br>all subnets are correctly tagged.<br><br>## Default rationale<br><br>`DoNotSchedule` rather than `ScheduleAnyway` because the latter is<br>only a hint and would not have prevented the original incident.<br>With the standard Contiamo 2-replicas-across-3-AZs setup there is no<br>scheduling downside — skew stays at zero. Callers with unusual<br>topologies (replicas > available AZs) override the field.<br><br>## Label selector default<br><br>When the caller omits `label_selector`, the module sets<br>`matchLabels: { "gateway.envoyproxy.io/owning-gateway-name": "<gw>" }`<br>so each gateway's TSC only counts its own pods. Important on<br>clusters that run multiple gateways in the same namespace<br>(`envoy-public` + `envoy-tailscale`), otherwise the spread would<br>fight against the other gateway's pods.<br><br>## Opt-out<br><br>Set `topology_spread_constraints = []` to disable spread entirely.
- :twisted_rightwards_arrows:**[PR #79](https://github.com/contiamo/terraform/pull/79)** - feat(envoy-gateway): document topology spread override patterns
- feat(envoy-gateway): document topology spread override patterns<br><br>Adds a worked example to the README showing how to relax the strict<br>DoNotSchedule default and how to stack per-node spread on top of the<br>per-zone one. The constraint shape from #78 is already documented; this<br>fills in the most common override patterns callers will reach for.<br><br>Also: this PR doubles as a forcing function to retrigger the<br>`Terraform Module Releaser` workflow. The PR #78 merge close event<br>never fired a workflow run (verified — every prior merged PR has a<br>paired close-event run within ~3s of merge, mine has none), so<br>`envoy-gateway/v1.6.0` was not cut. Merging this PR will fire the<br>releaser on close and tag v1.6.0 covering both PRs' commits.

---

> :information_source: Released manually because the GH Actions `pull_request closed` events for both #78 and #79 were lost (GitHub Actions degraded service window on 2026-05-26 ~12:00 UTC). Tag matches the releaser's exact format: lightweight tag → subtree-extracted commit parented on the merge commit, authored as github-actions[bot], README.md excluded per `module-asset-exclude-pattern`.

## `v1.5.1` (2026-05-20)

- :twisted_rightwards_arrows:**[PR #77](https://github.com/contiamo/terraform/pull/77)** - fix(envoy-gateway): avoid tuple-length mismatch in Gateway listeners ternary
- fix(envoy-gateway): avoid tuple-length mismatch in Gateway listeners ternary<br><br>The v1.5.0 ListenerSet-only branch used a ternary<br>  `length(...) > 0 ? concat([...], [...]) : [{anchor}]`<br>whose two arms statically inferred to tuples of different lengths<br>(2 vs 1) for callers whose `listeners` is a 1-element list — i.e.<br>every existing consumer (Contiamo EKS, OTC, dataplatform, ...).<br>OpenTofu 1.12+'s stricter type checker rejects that with:<br><br>  Error: Inconsistent conditional result types<br>  The true and false result expressions must have consistent types.<br>  The 'true' tuple has length 2, but the 'false' tuple has length 1.<br><br>The vonovia-voicebot caller dodged the bug because its<br>`listeners = []` came from the variable's `optional()` default,<br>which Tofu types as a list rather than a tuple.<br><br>Fix: drop the ternary entirely. Build `listeners` as a single<br>`concat()` of three for-comprehensions — HTTP, HTTPS, and the<br>anchor — where the anchor arm uses `range(length == 0 ? 1 : 0)`<br>so it iterates 0 or 1 times. The result is always a list(object),<br>no tuple inference, no length mismatch.<br><br>Effective behaviour is unchanged for all callers:<br>- listeners non-empty -> HTTP + HTTPS only (anchor arm empty)<br>- listeners empty     -> anchor only (HTTP + HTTPS arms empty)

## `v1.5.0` (2026-05-20)

- :twisted_rightwards_arrows:**[PR #76](https://github.com/contiamo/terraform/pull/76)** - feat(envoy-gateway): support ListenerSet-only Gateways
- feat(envoy-gateway): support ListenerSet-only Gateways<br><br>Allow callers to pass `listeners = []` (or omit it entirely) on a<br>gateway entry. The module then:<br><br>- omits the `cert-manager.io/cluster-issuer` Gateway annotation<br>- synthesises a single `anchor-http` listener (HTTP/80, no hostname)<br>  so the Gateway resource still satisfies the Gateway API CRD's<br>  `listeners.minItems = 1` constraint<br>- skips creating the `httproute_redirect` HTTPRoute<br><br>Each consuming chart is then expected to attach its own ListenerSet<br>with per-host TLS listeners + HTTPRoutes, owning its own cert-manager<br>Certificate.<br><br>`tls_secret_suffix` is now a proper optional with default<br>`"-tls-{idx}"` (was `optional(string)` with the same fallback handled<br>inline via `coalesce`).<br><br>Existing callers that pass a non-empty `listeners` list see no<br>behavioural change.

## `v1.4.0` (2026-05-18)

- :twisted_rightwards_arrows:**[PR #74](https://github.com/contiamo/terraform/pull/74)** - feat(envoy-gateway): expose allowed_listeners_from on per-Gateway config
- feat(envoy-gateway): expose allowed_listeners_from on per-Gateway config<br><br>Adds spec.allowedListeners.namespaces.from to the Gateway template.<br>Default 'All' — chart authors can ship ListenerSets in their own<br>namespace and have them attach without any per-Gateway opt-in in the<br>caller. Gateway API spec default is 'None' (closed); we flip it to<br>'All' here because the cluster wildcard + per-host ListenerSets is<br>the standard Contiamo pattern (CON-2437 and friends).<br><br>SNI hostname matching still applies, so a rogue ListenerSet can't<br>hijack an already-served hostname.<br><br>Validation guards against typos with a friendly error message; the<br>spec's 'Selector' case is intentionally not exposed yet (would need<br>to also surface labelSelector — none of our current callers want it).

## `v1.3.0` (2026-05-15)

- :twisted_rightwards_arrows:**[PR #73](https://github.com/contiamo/terraform/pull/73)** - feat(envoy-gateway): add CRDs v1.8.0

## `v1.2.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #71](https://github.com/contiamo/terraform/pull/71)** - feat(envoy-gateway): add CRDs v1.7.3

## `v1.1.2` (2026-05-04)

- :twisted_rightwards_arrows:**[PR #69](https://github.com/contiamo/terraform/pull/69)** - refactor(envoy-gateway): parse envoy-crds YAML in pure HCL
- refactor(envoy-gateway): parse envoy-crds YAML in pure HCL<br><br>Replaces the `data.kubectl_file_documents` data source with native<br>`split` + `yamldecode` parsing of the multi-doc YAML. The data source<br>is flagged as deferred-read by the alekc/kubectl provider — its output<br>is `(known after apply)`, which forces every consuming `kubectl_manifest`<br>to plan as "update in-place" with `yaml_body = (known after apply)`<br>on every run. This module's 8 envoy-gateway CRDs have been showing the<br>same spurious diff on every consumer's plan.<br><br>Same pattern as the v2 refactor of `gateway-api-crds` — see PR #68.<br><br>Changes:<br>* `main.tf` — `split("\n---\n", file(...))` → filter via `can(yamldecode(...))`<br>  and `try(...kind, null)` → build a map keyed by `<kind>/<metadata.name>`.<br>  Replaces the `contains(keys(local.chart_version_to_envoy_crds_map), ...)`<br>  precondition with `fileexists(...)` since the version map is gone.<br>* `locals.tf` — deleted. The hand-curated `chart_version_to_envoy_crds_map`<br>  was a workaround for `kubectl_file_documents` being deferred-read; no<br>  longer needed.<br>* `migrations.tf` — new. 8 `moved {}` blocks redirect existing state from<br>  the old API-path keys to the new `<kind>/<metadata.name>` keys.<br>* `scripts/update-envoy-crds.sh` — dropped the `yq` key-extraction step<br>  and the `locals.tf` mutation logic. New CRDs in a future version bump<br>  appear automatically as new for_each entries; removed CRDs disappear<br>  cleanly.<br><br>Caller-side migration: same shape as gateway-api-crds v2 — first apply<br>rewrites `yaml_body` once on each of the 8 manifests (canonical YAML<br>form vs upstream's hand-formatted form). K8s SSA sees no spec changes,<br>just rewrites the `kubectl.kubernetes.io/last-applied-configuration`<br>annotation. Subsequent plans are clean.<br><br>Verified against `Contiamo/eks-cluster` via local plan: 8 moves resolve,<br>8 in-place updates of yaml_body only, 0 destroys.

## `v1.1.1` (2026-05-02)

- :twisted_rightwards_arrows:**[PR #66](https://github.com/contiamo/terraform/pull/66)** - fix(envoy-gateway): server-side apply for dashboards ConfigMap (256 KiB cap)
- fix(envoy-gateway): use server-side apply for the dashboards ConfigMap<br><br>The 5 vendored Grafana dashboards total ~237 KB. The kubectl provider's<br>default client-side apply path stores the entire rendered object in the<br>`kubectl.kubernetes.io/last-applied-configuration` annotation, which<br>exceeds the kube-apiserver's 256 KiB per-object annotation cap and the<br>ConfigMap is rejected with:<br><br>  ConfigMap "envoy-gateway-grafana-dashboards" is invalid:<br>  metadata.annotations: Too long: may not be more than 262144 bytes<br><br>Server-side apply records ownership in metadata.managedFields instead,<br>which has no equivalent size limit.<br><br>force_conflicts is set so subsequent applies cleanly overwrite the<br>managed-by-Helm field manager that the upstream addons chart pattern<br>might claim if anyone ever installs the chart in parallel.

## `v1.1.0` (2026-05-02)

- :twisted_rightwards_arrows:**[PR #65](https://github.com/contiamo/terraform/pull/65)** - feat(envoy-gateway): vendor Grafana dashboards + monitors
- feat(envoy-gateway): vendor upstream Grafana dashboards + monitors<br><br>By default the envoy-gateway module now ships the 5 upstream dashboards<br>(Envoy Proxy Global, Envoy Clusters, Envoy Gateway Global, Resources<br>Monitor, Global Ratelimit) and a ServiceMonitor / PodMonitor pair so<br>kube-prometheus-stack scrapes both control-plane and data-plane metrics<br>out of the box.<br><br>- enable_grafana_dashboards (default true): renders a ConfigMap labelled<br>  grafana_dashboard=1 in the monitoring namespace; the kube-prometheus<br>  Grafana sidecar imports it automatically.<br>- enable_metrics_scraping (default true): creates a ServiceMonitor on<br>  the controller (port 'metrics' /metrics) and a PodMonitor on the<br>  Envoy proxy pods (port 'metrics' /stats/prometheus). Both carry<br>  release=monitoring-stack so the Prometheus CR's selector picks them<br>  up; override via service_monitor_release_{label,value} for non-default<br>  releases.<br>- Dashboards are vendored from envoyproxy/gateway @ v1.7.2 under<br>  dashboards/. Refresh on chart bumps with the new<br>  scripts/update-envoy-dashboards.sh.

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser