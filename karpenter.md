# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "karpenter" {
  source = "git::https://github.com/contiamo/terraform.git?ref=karpenter/v1.6.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.7 |
| <a name="requirement_helm"></a> [helm](#requirement\_helm) | >= 3.0 |
| <a name="requirement_kubectl"></a> [kubectl](#requirement\_kubectl) | >= 2.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_helm"></a> [helm](#provider\_helm) | >= 3.0 |
| <a name="provider_kubectl"></a> [kubectl](#provider\_kubectl) | >= 2.0 |
| <a name="provider_terraform"></a> [terraform](#provider\_terraform) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [helm_release.controller](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) | resource |
| [kubectl_manifest.crd](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |
| [terraform_data.version_check](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_chart_version"></a> [chart\_version](#input\_chart\_version) | Karpenter version. Drives the controller chart, the four CRDs, and the<br/>image tag bundled in the chart. Named `chart_version` (not `version`)<br/>because Terraform reserves `version` as a module-block meta-argument.<br/><br/>Must be one of the versions tracked in locals.tf (`supported_versions`).<br/>New versions are added automatically by the daily update-karpenter<br/>workflow, or manually via:<br/>  ./karpenter/scripts/update-karpenter.sh <new-version><br/><br/>See: https://github.com/aws/karpenter-provider-aws/releases | `string` | `"1.15.3"` | no |
| <a name="input_cluster_endpoint"></a> [cluster\_endpoint](#input\_cluster\_endpoint) | EKS API server endpoint (passed as `settings.clusterEndpoint`). | `string` | n/a | yes |
| <a name="input_cluster_name"></a> [cluster\_name](#input\_cluster\_name) | EKS cluster name (passed to the controller as `settings.clusterName`). | `string` | n/a | yes |
| <a name="input_extra_values"></a> [extra\_values](#input\_extra\_values) | Additional Helm values merged into the rendered values. Use for cluster-specific tweaks not exposed as first-class variables. | `any` | `{}` | no |
| <a name="input_interruption_queue"></a> [interruption\_queue](#input\_interruption\_queue) | SQS queue name for spot interruption notices (passed as `settings.interruptionQueue`). Typically `module.karpenter.queue_name` from terraform-aws-modules/eks/aws/modules/karpenter. | `string` | n/a | yes |
| <a name="input_namespace"></a> [namespace](#input\_namespace) | Kubernetes namespace for the Karpenter controller. The chart's defaults assume `karpenter`; override only when bootstrapping a non-standard cluster. | `string` | `"karpenter"` | no |
| <a name="input_release_name"></a> [release\_name](#input\_release\_name) | Helm release name for the Karpenter controller. Default `karpenter` matches the chart's documented install. | `string` | `"karpenter"` | no |
| <a name="input_replicas"></a> [replicas](#input\_replicas) | Controller replica count. Default 2 for HA. | `number` | `2` | no |
| <a name="input_service_account_role_arn"></a> [service\_account\_role\_arn](#input\_service\_account\_role\_arn) | IRSA role ARN annotated on the controller's ServiceAccount (`eks.amazonaws.com/role-arn`). | `string` | n/a | yes |
| <a name="input_tolerations"></a> [tolerations](#input\_tolerations) | Tolerations for the controller pod. Default tolerates the EKS-managed Fargate profile so the controller can land before any data-plane node exists. | <pre>list(object({<br/>    key      = string<br/>    operator = string<br/>    value    = optional(string)<br/>    effect   = string<br/>  }))</pre> | <pre>[<br/>  {<br/>    "effect": "NoSchedule",<br/>    "key": "eks.amazonaws.com/compute-type",<br/>    "operator": "Equal",<br/>    "value": "fargate"<br/>  }<br/>]</pre> | no |
| <a name="input_webhook"></a> [webhook](#input\_webhook) | Conversion webhook configuration. Required by Karpenter v1 CRDs; defaults match the upstream chart. | <pre>object({<br/>    enabled = optional(bool, true)<br/>    port    = optional(number, 8443)<br/>  })</pre> | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_namespace"></a> [namespace](#output\_namespace) | Namespace where the Karpenter controller is deployed. |
| <a name="output_release_name"></a> [release\_name](#output\_release\_name) | Helm release name. |
| <a name="output_version"></a> [version](#output\_version) | Karpenter version installed by this module. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.6.0` (2026-11-27)

- :twisted_rightwards_arrows:**[PR #125](https://github.com/contiamo/terraform/pull/125)** - feat(karpenter): add Karpenter 1.15.3

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#125 -->

## `v1.5.0` (2026-11-17)

- :twisted_rightwards_arrows:**[PR #120](https://github.com/contiamo/terraform/pull/120)** - feat(karpenter): add Karpenter 1.15.2

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#120 -->

## `v1.4.1` (2026-11-03)

- :twisted_rightwards_arrows:**[PR #114](https://github.com/contiamo/terraform/pull/114)** - fix(karpenter): apply every CRD the chart ships, including capacitybuffers
- fix(karpenter): apply every CRD the chart ships, including capacitybuffers<br><br>Since 1.14 the Karpenter chart ships a fifth CRD,<br>autoscaling.x-k8s.io_capacitybuffers. The module applied a fixed list of<br>four, and Helm never installs a chart's crds/ on upgrade, so existing<br>clusters never got it. Harmless while the CapacityBuffer feature gate is<br>off, but enabling the gate would fail.<br><br>- crd_files is now derived from crds/<version>/*.yaml, so the set can<br>  differ per version. Existing keys are unchanged (no destroy/recreate).<br>- Vendor the capacitybuffers CRD for 1.14.1 and 1.15.1 (byte-identical<br>  to the chart's copy).<br>- update-karpenter.sh extracts all CRDs from the pulled chart .tgz<br>  instead of downloading a hard-coded list from GitHub.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#114 -->

## `v1.4.0` (2026-11-03)

- :twisted_rightwards_arrows:**[PR #107](https://github.com/contiamo/terraform/pull/107)** - feat(karpenter): add Karpenter 1.15.1

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#107 -->

## `v1.3.0` (2026-09-07)

- :twisted_rightwards_arrows:**[PR #92](https://github.com/contiamo/terraform/pull/92)** - feat(karpenter): add Karpenter 1.14.1

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#92 -->

## `v1.2.0` (2026-06-23)

- :twisted_rightwards_arrows:**[PR #81](https://github.com/contiamo/terraform/pull/81)** - feat(karpenter): add Karpenter 1.13.0

## `v1.1.1` (2026-05-19)

- :twisted_rightwards_arrows:**[PR #75](https://github.com/contiamo/terraform/pull/75)** - fix(karpenter): restore closing bracket in locals.tf and fix update script
- fix(karpenter): restore closing bracket in locals.tf and fix update script<br><br>The 1.12.1 bump committed in 03f74fe replaced the closing `]` of<br>`supported_versions` with an ETX control character (0x03), leaving an<br>unparseable locals.tf and breaking every consumer (e.g. project-ops#820)<br>that pulls this module.<br><br>The root cause is in scripts/update-karpenter.sh: the `re.sub` replacement<br>string concatenates a raw string with non-raw fragments, so the `\3`<br>backreference is interpreted as Python's octal escape for 0x03 instead of<br>"group 3" (the literal `]`). Concatenating raw `\1` and `\3` markers as<br>raw strings keeps both backreferences intact.

## `v1.1.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #72](https://github.com/contiamo/terraform/pull/72)** - feat(karpenter): add Karpenter 1.12.1

## `v1.0.0` (2026-05-04)

- :twisted_rightwards_arrows:**[PR #67](https://github.com/contiamo/terraform/pull/67)** - feat(karpenter): new module to install Karpenter from vendored artefacts
- feat(karpenter): new module to install Karpenter from vendored artefacts<br><br>Karpenter publishes its Helm chart only to oci://public.ecr.aws/karpenter,<br>and terraform-provider-helm v3 (helm SDK 3.18+, oras-go v2) hits an open<br>upstream bug that POSTs against AWS Public ECR's /token/ endpoint, which<br>is GET-only — yielding intermittent 405 Method Not Allowed during<br>plan/apply, with which OCI helm_release fails being a coin-flip per run.<br><br>Refs:<br>- https://github.com/helm/helm/issues/30970<br>- https://github.com/hashicorp/terraform-provider-helm/issues/1731<br><br>This module sidesteps the bug by:<br><br>  * Vendoring the chart .tgz under charts/karpenter-<version>.tgz, with the<br>    OCI manifest digest captured as a sidecar for review/audit.<br>  * Vendoring the four v1 CRD YAMLs from<br>    https://raw.githubusercontent.com/aws/karpenter-provider-aws/v<ver>/pkg/apis/crds<br>    under crds/<version>/.<br>  * Pointing helm_release.controller at the local .tgz so the helm<br>    provider never reaches OCI.<br>  * Installing CRDs via kubectl_manifest (server-side apply) rather than a<br>    second OCI helm_release.<br><br>Adds:<br><br>  * karpenter/ — module (variables, main, outputs, versions, locals, README)<br>  * karpenter/scripts/update-karpenter.sh — version-bump helper, mirrored<br>    on update-onepassword-crds.sh / update-envoy-crds.sh<br>  * .github/workflows/update-karpenter.yaml — daily cron at 09:15 UTC that<br>    polls aws/karpenter-provider-aws releases and opens a PR with new<br>    artefacts<br><br>Initial supported version: 1.12.0.<br><br>Migration from in-workspace helm_release pattern (no Karpenter uninstall):<br><br>  removed { from = helm_release.karpenter_crd; lifecycle { destroy = false } }<br>  moved   { from = helm_release.karpenter; to = module.karpenter_chart.helm_release.controller }<br><br>See README for full migration steps and inputs.