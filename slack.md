# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "slack" {
  source = "git::https://github.com/contiamo/terraform.git?ref=slack/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 0.13 |
| <a name="requirement_slack"></a> [slack](#requirement\_slack) | ~> 1.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_slack"></a> [slack](#provider\_slack) | ~> 1.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [slack_conversation.terraform-channel](https://registry.terraform.io/providers/pablovarela/slack/latest/docs/resources/conversation) | resource |
| [slack_user.user](https://registry.terraform.io/providers/pablovarela/slack/latest/docs/data-sources/user) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_channel_members"></a> [channel\_members](#input\_channel\_members) | List of Slack usernames that should be added to the new Slack channel. | `list(string)` | n/a | yes |
| <a name="input_channel_name"></a> [channel\_name](#input\_channel\_name) | Name of the Slack channel to create. | `string` | n/a | yes |
| <a name="input_channel_topic"></a> [channel\_topic](#input\_channel\_topic) | Topic of the Slack channel to create. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_channel_name"></a> [channel\_name](#output\_channel\_name) | n/a |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-29)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/contiamo/terraform/pull/63)** - feat!: switch to per-module releases via terraform-module-releaser