# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "coder" {
  source = "git::https://github.com/contiamo/terraform.git?ref=coder/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.3.0 |
| <a name="requirement_helm"></a> [helm](#requirement\_helm) | >= 2.0 |
| <a name="requirement_kubernetes"></a> [kubernetes](#requirement\_kubernetes) | >= 2.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_helm"></a> [helm](#provider\_helm) | >= 2.0 |
| <a name="provider_kubernetes"></a> [kubernetes](#provider\_kubernetes) | >= 2.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [helm_release.coder](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) | resource |
| [kubernetes_namespace_v1.coder](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/resources/namespace_v1) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_access_host"></a> [access\_host](#input\_access\_host) | Hostname of the Coder control plane, e.g. coder.example.com. Becomes CODER\_ACCESS\_URL (https) and the HTTPRoute hostname. | `string` | n/a | yes |
| <a name="input_cert_manager_cluster_issuer"></a> [cert\_manager\_cluster\_issuer](#input\_cert\_manager\_cluster\_issuer) | cert-manager ClusterIssuer that can issue a certificate for `wildcard_access_host` (a DNS-01 issuer; HTTP-01 cannot validate wildcards). Required when `wildcard_access_host` is set. | `string` | `null` | no |
| <a name="input_chart_version"></a> [chart\_version](#input\_chart\_version) | Version of the coder-v2/coder Helm chart. Chart and app versions are identical. | `string` | `"2.37.3"` | no |
| <a name="input_create_namespace"></a> [create\_namespace](#input\_create\_namespace) | Create the namespace. Set to false when the caller manages it, e.g. because the database Secret has to exist in it before this module runs. | `bool` | `true` | no |
| <a name="input_database"></a> [database](#input\_database) | Postgres connection for Coder.<br/>mode: only "external" today (an existing Postgres such as RDS). An in-cluster mode backed by CloudNativePG is planned.<br/>secret\_name: Kubernetes Secret in `namespace` holding the connection URL. The module does not create it.<br/>secret\_key: key inside the Secret holding a full URL of the form postgres://user:password@host:5432/dbname?sslmode=require. | <pre>object({<br/>    mode        = optional(string, "external")<br/>    secret_name = string<br/>    secret_key  = optional(string, "url")<br/>  })</pre> | n/a | yes |
| <a name="input_extra_env"></a> [extra\_env](#input\_extra\_env) | Additional plain environment variables for coderd (any CODER\_* setting not covered by a dedicated variable). | <pre>list(object({<br/>    name  = string<br/>    value = string<br/>  }))</pre> | `[]` | no |
| <a name="input_extra_helm_values"></a> [extra\_helm\_values](#input\_extra\_helm\_values) | Extra Helm values as a YAML string, merged last over the module-generated values. Escape hatch for chart settings without a dedicated variable. | `string` | `""` | no |
| <a name="input_gateway_parent_ref"></a> [gateway\_parent\_ref](#input\_gateway\_parent\_ref) | Gateway parentRef for the Coder HTTPRoute (name/namespace/sectionName). The section is the HTTPS listener whose wildcard cert covers `access_host`. The ListenerSet for `wildcard_access_host` attaches to the same Gateway. | <pre>object({<br/>    name         = string<br/>    namespace    = string<br/>    section_name = string<br/>  })</pre> | n/a | yes |
| <a name="input_listenerset_annotations"></a> [listenerset\_annotations](#input\_listenerset\_annotations) | Extra annotations on the ListenerSet. Use this to copy the parent Gateway's `external-dns.kubernetes.io/target` annotation on clusters where the Gateway carries one (dual-homed load balancers). | `map(string)` | `{}` | no |
| <a name="input_namespace"></a> [namespace](#input\_namespace) | Kubernetes namespace for the Coder control plane. Workspaces are created in this namespace as well unless `workspace_namespaces` adds more. | `string` | `"coder"` | no |
| <a name="input_namespace_labels"></a> [namespace\_labels](#input\_namespace\_labels) | Labels applied to the namespace when `create_namespace` is true. | `map(string)` | `{}` | no |
| <a name="input_oidc"></a> [oidc](#input\_oidc) | OIDC login. Null (default) keeps built-in password login only.<br/>client\_secret\_secret\_name / client\_secret\_secret\_key: existing Secret in `namespace` holding the OIDC client secret.<br/>email\_domains: restrict sign-ups to these email domains.<br/>disable\_password\_auth: once OIDC is verified to work, set true to remove the password form. Keep an OIDC admin before doing so. | <pre>object({<br/>    issuer_url                = string<br/>    client_id                 = string<br/>    client_secret_secret_name = string<br/>    client_secret_secret_key  = optional(string, "client-secret")<br/>    email_domains             = optional(list(string), [])<br/>    sign_in_text              = optional(string, "OpenID Connect")<br/>    icon_url                  = optional(string, null)<br/>    scopes                    = optional(list(string), ["openid", "profile", "email"])<br/>    allow_signups             = optional(bool, true)<br/>    disable_password_auth     = optional(bool, false)<br/>  })</pre> | `null` | no |
| <a name="input_proxy_trusted_origins"></a> [proxy\_trusted\_origins](#input\_proxy\_trusted\_origins) | CIDRs of the reverse proxies in front of Coder (the Envoy proxy pods). When non-empty, Coder trusts X-Forwarded-For from these origins so audit logs and rate limits see client IPs instead of proxy IPs. | `list(string)` | `[]` | no |
| <a name="input_replica_count"></a> [replica\_count](#input\_replica\_count) | Number of coderd replicas. Multiple replicas share the same Postgres and are safe behind one Service. | `number` | `1` | no |
| <a name="input_resources"></a> [resources](#input\_resources) | Resources for the coderd container. Coder sizes the control plane at roughly 2 vCPU / 4 GiB per 250 concurrent users. | <pre>object({<br/>    requests = object({ cpu = string, memory = string })<br/>    limits   = object({ cpu = string, memory = string })<br/>  })</pre> | <pre>{<br/>  "limits": {<br/>    "cpu": "2000m",<br/>    "memory": "4Gi"<br/>  },<br/>  "requests": {<br/>    "cpu": "500m",<br/>    "memory": "1Gi"<br/>  }<br/>}</pre> | no |
| <a name="input_telemetry_enabled"></a> [telemetry\_enabled](#input\_telemetry\_enabled) | Send anonymous usage telemetry to Coder (CODER\_TELEMETRY\_ENABLE). | `bool` | `false` | no |
| <a name="input_wildcard_access_host"></a> [wildcard\_access\_host](#input\_wildcard\_access\_host) | Wildcard hostname for subdomain-based workspace apps, e.g. *.coder.example.com. Becomes CODER\_WILDCARD\_ACCESS\_URL.<br/>When set, the chart creates a ListenerSet on the parent Gateway with its own cert-manager certificate for the wildcard,<br/>an HTTP listener with a 301 redirect to HTTPS, and attaches the wildcard hostname to the Coder HTTPRoute.<br/>Leave null for path-based apps only. | `string` | `null` | no |
| <a name="input_workspace_namespaces"></a> [workspace\_namespaces](#input\_workspace\_namespaces) | Additional namespaces in which the Coder ServiceAccount may create workspace pods and PVCs. Coder's own namespace is always permitted. | `list(string)` | `[]` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_chart_version"></a> [chart\_version](#output\_chart\_version) | Deployed Coder Helm chart version |
| <a name="output_internal_url"></a> [internal\_url](#output\_internal\_url) | In-cluster URL of the Coder Service (plain HTTP, TLS terminates at the Gateway) |
| <a name="output_listenerset_name"></a> [listenerset\_name](#output\_listenerset\_name) | Name of the ListenerSet serving the wildcard hostname, null when disabled |
| <a name="output_namespace"></a> [namespace](#output\_namespace) | Kubernetes namespace where Coder is deployed |
| <a name="output_service_account_name"></a> [service\_account\_name](#output\_service\_account\_name) | ServiceAccount used by coderd and its built-in provisioner; grant it RBAC in extra workspace namespaces if needed |
| <a name="output_url"></a> [url](#output\_url) | URL of the Coder control plane |
| <a name="output_wildcard_access_url"></a> [wildcard\_access\_url](#output\_wildcard\_access\_url) | Wildcard hostname for subdomain-based workspace apps, null when disabled |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-10-01)

- :twisted_rightwards_arrows:**[PR #99](https://github.com/contiamo/terraform/pull/99)** - feat(coder): add Coder control-plane module
- feat(coder): add Coder control-plane module (external Postgres, Gateway API, ListenerSet wildcard)<br><br>Deploys the coder-v2/coder Helm chart with:<br>- external Postgres via a caller-provided Secret (database.mode reserved for a future CloudNativePG mode)<br>- HTTPRoute on the shared Gateway listener for the control-plane host<br>- optional ListenerSet + cert-manager wildcard cert + HTTP->HTTPS redirect for subdomain workspace apps<br>- optional OIDC login, proxy trust, extra env and values escape hatches<br><br>Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:contiamo/terraform#99 -->