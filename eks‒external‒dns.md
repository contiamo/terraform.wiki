# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "eks_external_dns" {
  source = "git::https://github.com/contiamo/terraform.git?ref=eks-external-dns/v1.1.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.0 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 5.0 |
| <a name="requirement_helm"></a> [helm](#requirement\_helm) | >= 2.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 5.0 |
| <a name="provider_helm"></a> [helm](#provider\_helm) | >= 2.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_iam_policy.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [aws_iam_role.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [helm_release.this](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) | resource |
| [aws_iam_policy_document.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_aws_partition"></a> [aws\_partition](#input\_aws\_partition) | AWS partition for the Route 53 hosted-zone ARNs (e.g. `aws`, `aws-cn`, `aws-us-gov`). | `string` | `"aws"` | no |
| <a name="input_cluster_oidc_issuer_url"></a> [cluster\_oidc\_issuer\_url](#input\_cluster\_oidc\_issuer\_url) | The EKS cluster's OIDC issuer URL (e.g. https://oidc.eks.eu-central-1.amazonaws.com/id/XXXX). Used to build the IRSA trust policy. | `string` | n/a | yes |
| <a name="input_enable_gateway_listener_sets"></a> [enable\_gateway\_listener\_sets](#input\_enable\_gateway\_listener\_sets) | Enable the chart's `enableGatewayListenerSets` value, which adds<br/>`--gateway-listener-sets` to external-dns. Lets a gateway-httproute whose<br/>parentRef is a Gateway API ListenerSet get a DNS record. Requires Gateway<br/>API v1.5+ CRDs in the cluster. | `bool` | `true` | no |
| <a name="input_extra_args"></a> [extra\_args](#input\_extra\_args) | Extra command-line flags for external-dns, passed as the chart's<br/>`extraArgs`. Example: `["--gateway-label-filter=tailnet-id-gateway/in-cluster!=true"]`<br/>makes external-dns ignore Gateways carrying that label, and skip them as<br/>route parents. | `list(string)` | `[]` | no |
| <a name="input_helm_chart_version"></a> [helm\_chart\_version](#input\_helm\_chart\_version) | Version of the external-dns Helm chart (https://kubernetes-sigs.github.io/external-dns).<br/>Chart 1.21.1 ships external-dns app v0.21.0, the first release whose binary<br/>supports `--gateway-listener-sets` (see `enable_gateway_listener_sets`). | `string` | `"1.21.1"` | no |
| <a name="input_namespace"></a> [namespace](#input\_namespace) | Namespace the external-dns Helm release is deployed into. | `string` | `"kube-system"` | no |
| <a name="input_oidc_provider_arn"></a> [oidc\_provider\_arn](#input\_oidc\_provider\_arn) | ARN of the EKS cluster's IAM OIDC provider. The IRSA role trusts this federated principal. | `string` | n/a | yes |
| <a name="input_policy"></a> [policy](#input\_policy) | external-dns sync policy: how DNS records are reconciled. One of `sync`, `upsert-only`, `create-only`. | `string` | `"sync"` | no |
| <a name="input_role_name"></a> [role\_name](#input\_role\_name) | Name of the IRSA IAM role (and its attached policy). Defaults to the name the<br/>previous lablabs module used (`external-dns-irsa-external-dns`) so that an<br/>in-place migration imports the existing role/policy cleanly rather than<br/>creating new ones. | `string` | `"external-dns-irsa-external-dns"` | no |
| <a name="input_route53_zone_ids"></a> [route53\_zone\_ids](#input\_route53\_zone\_ids) | Route 53 hosted zone IDs external-dns is allowed to write records into. Scopes the route53:ChangeResourceRecordSets permission to exactly these zones. | `list(string)` | n/a | yes |
| <a name="input_service_account_name"></a> [service\_account\_name](#input\_service\_account\_name) | Name of the external-dns ServiceAccount (the chart creates it; the IRSA trust policy binds to it). | `string` | `"external-dns"` | no |
| <a name="input_sources"></a> [sources](#input\_sources) | Kubernetes resource types external-dns watches for DNS records. | `list(string)` | <pre>[<br/>  "service",<br/>  "ingress",<br/>  "gateway-httproute",<br/>  "gateway-grpcroute"<br/>]</pre> | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags applied to the IAM role and policy. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_helm_release_name"></a> [helm\_release\_name](#output\_helm\_release\_name) | Name of the external-dns Helm release. |
| <a name="output_irsa_policy_arn"></a> [irsa\_policy\_arn](#output\_irsa\_policy\_arn) | ARN of the Route 53 policy attached to the IRSA role. |
| <a name="output_irsa_role_arn"></a> [irsa\_role\_arn](#output\_irsa\_role\_arn) | ARN of the IRSA role external-dns assumes. |
| <a name="output_irsa_role_name"></a> [irsa\_role\_name](#output\_irsa\_role\_name) | Name of the IRSA role. |
| <a name="output_namespace"></a> [namespace](#output\_namespace) | Namespace external-dns is deployed into. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.0` (2026-11-15)

- :twisted_rightwards_arrows:**[PR #121](https://github.com/contiamo/terraform/pull/121)** - feat(eks-external-dns): extra_args input for additional external-dns flags
- feat(eks-external-dns): extra_args input for additional external-dns flags<br><br>Passes extra flags through to the chart's extraArgs, which was hard-coded<br>empty. First use: --gateway-label-filter=tailnet-id-gateway/in-cluster!=true,<br>so external-dns ignores the in-cluster Gateway of tailnet-id-gateway and does<br>not publish its ClusterIP next to the tailnet VIP.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#121 -->

## `v1.0.0` (2026-06-23)

- :twisted_rightwards_arrows:**[PR #83](https://github.com/contiamo/terraform/pull/83)** - feat(eks-external-dns): purpose-built external-dns module
- feat(eks-external-dns): purpose-built external-dns module<br><br>Adds a small EKS external-dns module to replace lablabs/eks-external-dns/aws.<br><br>The lablabs module is an ~880-line wrapper over a ~2,750-line generic addon<br>framework (Helm + ArgoCD + OIDC + IRSA + pod-identity). We only ever used the<br>Helm + IRSA + Route 53 slice — in state it produces just a helm_release, an<br>IRSA role/policy/attachment, and a Route 53 policy document. Owning a ~230-line<br>module instead:<br><br>* drops the framework's deprecated `managed_policy_arns` output and its<br>  non-`_v1` kubernetes_* resource blocks (cleared the deprecation warnings the<br>  consuming workspace emitted on every plan),<br>* drops the cloudposse/utils provider dependency,<br>* is small enough to actually understand and maintain.<br><br>What it creates:<br>* aws_iam_policy — route53:ChangeResourceRecordSets scoped to route53_zone_ids<br>  plus the list/read actions on "*".<br>* aws_iam_role (+ attachment) — IRSA role trusting the cluster OIDC provider for<br>  the external-dns ServiceAccount.<br>* helm_release — the external-dns chart, ServiceAccount annotated with the role<br>  ARN, supporting policy / sources / enableGatewayListenerSets.<br><br>Defaults (role_name, the rendered helm values, the IAM policy/trust shape) are<br>chosen to match what the lablabs module produced, so a consumer migrates in<br>place with import + removed blocks — no destroy/recreate. Verified against the<br>live contiamo-eks state via a local plan: 0 destroy, 0 replace; the IAM<br>role/attachment import clean, the policy shows only the known deferred-read<br>aws_iam_policy_document phantom, and the helm release updates in-place<br>(set/values bookkeeping the helm provider can't reconstruct on import).