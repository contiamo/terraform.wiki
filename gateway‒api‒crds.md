# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "gateway_api_crds" {
  source = "git::https://github.com/contiamo/terraform.git?ref=gateway-api-crds/v1.2.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_kubectl"></a> [kubectl](#requirement\_kubectl) | >= 2.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_kubectl"></a> [kubectl](#provider\_kubectl) | >= 2.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [kubectl_manifest.gateway_api_crds](https://registry.terraform.io/providers/alekc/kubectl/latest/docs/resources/manifest) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_crd_version"></a> [crd\_version](#input\_crd\_version) | Gateway API CRD version to install (must have a matching file at crds/<version>-standard-install.yaml). Must be a minor supported by the Envoy Gateway release on the cluster; see README. | `string` | `"v1.6.2"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_crd_version"></a> [crd\_version](#output\_crd\_version) | The installed Gateway API CRD version |

<!-- END_TF_DOCS -->

# Changelog

## `v1.2.1` (2026-11-03)

- :twisted_rightwards_arrows:**[PR #115](https://github.com/contiamo/terraform/pull/115)** - ci(gateway-api-crds): check Envoy Gateway support before proposing a CRD minor
- ci(gateway-api-crds): check Envoy Gateway support before proposing a CRD minor<br><br>The daily workflow proposed Gateway API v1.7.0 although no Envoy Gateway<br>release is built against it yet (v1.9.x and v1.10.0-rc.1 pin v1.6.1).<br>After that PR was closed the workflow failed every day trying to push to<br>the leftover branch.<br><br>- New step reads the Gateway API pin from the latest stable Envoy<br>  Gateway release's go.mod. Unsupported minors open as a draft PR with<br>  a warning banner.<br>- Skip a version when a PR for its branch exists in any state, so a<br>  closed PR means "not this version" instead of a daily failure.<br>- PR body gains a reviewer checklist (EG support, served/storage<br>  versions, new CEL rules, safe-upgrades VAP rollback) and drops the<br>  stale "updated locals.tf" line.<br>- README and the crd_version variable document the rule.

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#115 -->

## `v1.2.0` (2026-09-07)

- :twisted_rightwards_arrows:**[PR #96](https://github.com/contiamo/terraform/pull/96)** - feat(gateway-api-crds): add CRDs v1.6.2

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#96 -->

## `v1.1.0` (2026-07-15)

- :twisted_rightwards_arrows:**[PR #86](https://github.com/contiamo/terraform/pull/86)** - feat(gateway-api-crds): add CRDs v1.6.0

## `v1.0.1` (2026-05-04)

- :twisted_rightwards_arrows:**[PR #68](https://github.com/contiamo/terraform/pull/68)** - refactor(gateway-api-crds): parse standard-install.yaml in pure HCL
- refactor(gateway-api-crds): parse standard-install.yaml in pure HCL<br><br>Replaces the `data.kubectl_file_documents` data source with native<br>`split` + `yamldecode` parsing of the multi-doc YAML. The data source<br>is flagged as deferred-read by the alekc/kubectl provider — its output<br>is `(known after apply)`, which forces every consuming `kubectl_manifest`<br>to plan as "update in-place" with `yaml_body = (known after apply)`<br>on every run. This module's 10 manifests have been showing the same<br>spurious diff on every consumer's plan since the module was created.<br><br>The new local `crd_map` is fully computed at plan time, so `yaml_body`<br>is plan-time-known and TF can prove the diff is empty when the input<br>file is unchanged.<br><br>Changes:<br>* `main.tf` — `split("\n---\n", file(...))` → filter via `can(yamldecode(...))`<br>  and `try(...kind, null)` to skip the leading license-comment chunk →<br>  build a map keyed by `<kind>/<metadata.name>` so the<br>  ValidatingAdmissionPolicy + ValidatingAdmissionPolicyBinding pair<br>  (which share the name `safe-upgrades.gateway.networking.k8s.io`)<br>  don't collide.<br>* `locals.tf` — deleted. The hand-curated `version_to_crds_map` was a<br>  workaround for `kubectl_file_documents` being deferred-read; no longer<br>  needed.<br>* `migrations.tf` — new. Ten `moved {}` blocks redirect existing state<br>  from the API-path keys (e.g.<br>  `/apis/apiextensions.k8s.io/v1/customresourcedefinitions/httproutes...`)<br>  to the new `<kind>/<metadata.name>` keys (e.g.<br>  `CustomResourceDefinition/httproutes...`).<br>* `scripts/update-crds.sh` — dropped the `yq` key-extraction step and<br>  the `locals.tf` mutation logic. New CRDs in a future version bump<br>  appear automatically as new for_each entries; removed CRDs disappear<br>  cleanly. Script collapsed from ~110 lines to ~50.<br>* `README.md` — replaced the manual "add a new version" steps with a<br>  pointer to the script.<br><br>Caller-side migration:<br><br>The first apply after this lands rewrites `yaml_body` once on each of<br>the 10 manifests — the upstream YAML and `yamlencode(yamldecode(...))`<br>produce semantically identical but textually different YAML (canonical<br>form vs upstream's hand-formatted form). K8s SSA sees no spec changes,<br>just rewrites the `kubectl.kubernetes.io/last-applied-configuration`<br>annotation. Subsequent plans are clean — state holds the canonical<br>yaml_body, code re-derives the same canonical yaml_body, no diff.<br><br>Verified against `Contiamo/eks-cluster` via local plan: 10 moves<br>resolve, 10 in-place updates of yaml_body only, 0 destroys.<br><br>Refs:<br>* hashicorp/terraform#29484 — the deferred-read root cause<br>* opentofu/opentofu#2464 — equivalent in OpenTofu

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser