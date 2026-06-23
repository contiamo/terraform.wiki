# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "external_dns" {
  source = "git::https://github.com/contiamo/terraform.git?ref=external-dns/v2.0.0"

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
| <a name="module_iam_eks_role"></a> [iam\_eks\_role](#module\_iam\_eks\_role) | terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts-eks | ~> 5.0 |

## Resources

| Name | Type |
|------|------|
| [aws_iam_policy.policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [helm_release.external_dns](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) | resource |
| [kubernetes_service_account_v1.external_dns](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/service_account_v1) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_aws_region"></a> [aws\_region](#input\_aws\_region) | n/a | `string` | n/a | yes |
| <a name="input_aws_route53_domain"></a> [aws\_route53\_domain](#input\_aws\_route53\_domain) | Domain to use with EKS External DNS addon | `string` | n/a | yes |
| <a name="input_hosted_zone_id"></a> [hosted\_zone\_id](#input\_hosted\_zone\_id) | Hosted zone ID | `string` | n/a | yes |
| <a name="input_k8s_namespace"></a> [k8s\_namespace](#input\_k8s\_namespace) | K8S namespace | `string` | n/a | yes |
| <a name="input_provider_arn"></a> [provider\_arn](#input\_provider\_arn) | OIDC provider ARN | `string` | n/a | yes |
| <a name="input_helm_chart_version"></a> [helm\_chart\_version](#input\_helm\_chart\_version) | Version of the kubernetes-sigs external-dns Helm chart (https://kubernetes-sigs.github.io/external-dns). Chart 1.21.1 ships external-dns app v0.21.0. | `string` | `"1.21.1"` | no |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | Project name. All the resources will be given this name | `string` | `"external-dns"` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v2.0.0` (2026-06-23)

- :twisted_rightwards_arrows:**[PR #85](https://github.com/contiamo/terraform/pull/85)** - feat(external-dns)!: switch from Bitnami to the kubernetes-sigs chart
- feat(external-dns)!: switch from Bitnami to the kubernetes-sigs chart<br><br>Move the external-dns Helm release off the Bitnami chart<br>(oci://registry-1.docker.io/bitnamicharts/external-dns) to the official<br>kubernetes-sigs chart (https://kubernetes-sigs.github.io/external-dns).<br><br>Why: Bitnami's Aug 2025 catalogue change moved the free<br>docker.io/bitnami/* images to the unmaintained `bitnamilegacy` repo (no<br>security patches); maintained images now require a paid Bitnami Secure<br>Images subscription. The Bitnami chart also trails on app version<br>(0.18.0 vs the sigs chart's 0.21.0). The sigs chart is the official,<br>actively maintained one.<br><br>Changes:<br>* helm_release now uses the sigs repository + chart, pinned to a new<br>  `helm_chart_version` variable (default 1.21.1 = external-dns app<br>  v0.21.0). The Bitnami block had no version pin at all (always latest),<br>  which is exactly how the catalogue change would have broken it.<br>* Values remapped to the sigs chart: provider.name=aws, policy=sync,<br>  registry=txt, domainFilters, serviceAccount.create=false, and the AWS<br>  region via env (the sigs chart has no `aws.region` value). The IAM<br>  policy + IRSA role + ServiceAccount are unchanged.<br>* txtOwnerId stays = hosted_zone_id, unchanged. This is what preserves<br>  the existing Route 53 records across the swap: external-dns tracks<br>  ownership via TXT registry records keyed by txtOwnerId, so the new<br>  release adopts and keeps managing the existing records in place.<br>  Records live in Route 53 (not the cluster) and are never deleted by a<br>  release swap; policy=sync only deletes records external-dns owns whose<br>  source is gone.<br><br>Also fixes a pre-existing breakage exposed on fresh init: the<br>terraform-aws-modules/iam//modules/iam-role-for-service-accounts-eks<br>reference had no version pin, and iam v6 renamed that submodule (dropped<br>the `-eks` suffix) + changed its interface, so a fresh `tofu init`<br>failed with "Module subdirectory not found". Pinned to `~> 5.0`, which<br>keeps the existing submodule path and interface (no behaviour change).<br><br>Breaking change: existing consumers get an in-place helm upgrade onto a<br>different chart (external-dns pods roll; DNS records persist and are<br>adopted via the unchanged txtOwnerId). Released as a new major.<br><br>Verified with `tofu validate` (the module had no consumer to plan<br>against). The only remaining warning is upstream inside iam v5<br>(data.aws_region.current.name), cleared only by a future move to iam v6.

## `v1.0.1` (2026-06-23)

- :twisted_rightwards_arrows:**[PR #84](https://github.com/contiamo/terraform/pull/84)** - docs(external-dns): fix README title and typo
- docs(external-dns): add comment describing IAM policy resource

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser