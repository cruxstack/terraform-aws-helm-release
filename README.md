# terraform-aws-helm-release

Terraform module to deploy a Helm chart to an Amazon EKS cluster, with an
optional IAM role for the chart's service account (IRSA) and an optional
namespace.

## Features

- Every Helm provider v3 release option, including post-renderers
- IAM role for the chart's service account, with its ARN passed to the chart
- Role policy built from inline statements, JSON documents or managed policies
- Namespace with labels and annotations, or one created by Helm
- Write-only values that never reach Terraform state or plans
- Drop-in replacement for `cloudposse/helm-release` v0.10, with no state moves

## Usage

```hcl
module "external_dns" {
  source = "github.com/cruxstack/terraform-aws-helm-release?ref=v0.x.x"

  chart                = "external-dns"
  repository           = "https://kubernetes-sigs.github.io/external-dns"
  chart_version        = "1.19.0"
  kubernetes_namespace = "external-dns"
}
```

The module needs Terraform or OpenTofu 1.11 or later. The caller configures
the `helm` and `kubernetes` providers; see [Providers](#providers).

[`examples/complete`](examples/complete) adds an IAM role, a namespace and both
providers.

## Inputs

This module also accepts the [`cloudposse/label/null`](https://registry.terraform.io/modules/cloudposse/label/null/latest) context inputs, such as `name`, `tags` and `context`.

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| `chart` | Chart name, chart URL, OCI reference, or local path. Combined with `repository` when that is set. | `string` | n/a | yes |
| `repository` | Chart repository URL. | `string` | `null` | no |
| `chart_version` | Chart version. `null` installs the latest version. | `string` | `null` | no |
| `release_name` | Release name. Defaults to the context `name`, then to `chart`. | `string` | `""` | no |
| `kubernetes_namespace` | Namespace of the release. | `string` | `null` | no |
| `values` | Chart values as YAML documents, merged in order. | `list(string)` | `null` | no |
| `set` | Chart values set by key path. `type` is `auto`, `string`, or `literal`. | `list(object)` | `[]` | no |
| `set_list` | Chart list values set by key path. | `list(object)` | `[]` | no |
| `set_sensitive` | Chart values set by key path. The provider redacts the values from plans but stores them in state. | `list(object)` | `[]` | no |
| `set_wo` | Chart values set by key path and never stored in state. Change `set_wo_revision` to apply new values. | `list(object)` | `[]` | no |
| `set_wo_revision` | Revision of `set_wo`. Increase it to apply changed `set_wo` values. | `number` | `null` | no |
| `create_namespace_with_kubernetes` | Create `kubernetes_namespace` with the Kubernetes provider, which supports labels and annotations. | `bool` | `null` | no |
| `create_namespace` | Have Helm create `kubernetes_namespace` when it does not exist. Ignored when `create_namespace_with_kubernetes` is `true`. | `bool` | `null` | no |
| `kubernetes_namespace_labels` | Labels of the namespace created by `create_namespace_with_kubernetes`. | `map(string)` | `{}` | no |
| `kubernetes_namespace_annotations` | Annotations of the namespace created by `create_namespace_with_kubernetes`. | `map(string)` | `{}` | no |
| `iam_role_enabled` | Create an IAM role for a Kubernetes service account through EKS IAM Roles for Service Accounts (IRSA). | `bool` | `false` | no |
| `eks_cluster_oidc_issuer_url` | OIDC issuer URL of the EKS cluster, with or without `https://`. Required when `iam_role_enabled` is `true`. | `string` | `null` | no |
| `service_account_name` | Name of the Kubernetes service account allowed to assume the role. `null` allows every service account in `service_account_namespace`. | `string` | `null` | no |
| `service_account_namespace` | Namespace of the Kubernetes service account allowed to assume the role. `null` allows `service_account_name` in every namespace. | `string` | `null` | no |
| `iam_policy` | IAM policy as a list of objects shaped like the `aws_iam_policy_document` data source, without its source and override documents. | `list(object)` | `[]` | no |
| `iam_source_policy_documents` | IAM policy JSON documents merged into the role policy. Statements with the same `sid` must be identical. | `list(string)` | `null` | no |
| `iam_managed_policy_arns` | ARNs of managed IAM policies to attach to the role. | `set(string)` | `[]` | no |
| `permissions_boundary` | ARN of the permissions boundary for the role. | `string` | `null` | no |
| `service_account_role_arn_annotation_enabled` | Pass the role ARN to the chart at `service_account_set_key_path`. Only used when `iam_role_enabled` is `true`. | `bool` | `true` | no |
| `service_account_set_key_path` | Chart value that receives the role ARN. | `string` | `"serviceAccount.annotations.eks\\.ama...` | no |

See the [registry](https://registry.terraform.io/modules/cruxstack/helm-release/aws/latest?tab=inputs)
for every input.

## Outputs

| Name | Description |
| --- | --- |
| `metadata` | Status of the deployed release: `name`, `namespace`, `revision`, `chart`, `version`, `app_version`, `values`, `notes`, `first_deployed`, and `last_deployed`. |
| `service_account_name` | Name of the service account allowed to assume the role. |
| `service_account_namespace` | Namespace of the service account allowed to assume the role. |
| `service_account_policy_arn` | IAM policy ARN. |
| `service_account_policy_id` | IAM policy ID. |
| `service_account_policy_name` | IAM policy name. |
| `service_account_role_arn` | IAM role ARN. |
| `service_account_role_name` | IAM role name. |
| `service_account_role_unique_id` | IAM role unique ID. |

## Providers

With the Helm provider v3, `kubernetes` and its `exec` are attributes, not
blocks:

```hcl
provider "helm" {
  kubernetes = {
    host                   = data.aws_eks_cluster.this.endpoint
    cluster_ca_certificate = base64decode(data.aws_eks_cluster.this.certificate_authority[0].data)
    exec = {
      api_version = "client.authentication.k8s.io/v1beta1"
      command     = "aws"
      args        = ["eks", "get-token", "--cluster-name", data.aws_eks_cluster.this.name]
    }
  }
}
```

## Release arguments

Every other
[`helm_release`](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release)
argument, such as `atomic`, `wait`, `timeout` or `take_ownership`, has an input
of the same name. They default to `null`, which keeps the provider's default.
`postrender_binary_path` and `postrender_args` set the post-renderer.

`enabled = false` creates nothing. `metadata` is then `null`.

## IAM role

With `iam_role_enabled = true`, the module creates a role that the service
account `service_account_namespace`/`service_account_name` can assume through
the cluster's OIDC provider. Leaving either one `null` allows every value
(`*`).

```hcl
iam_role_enabled            = true
eks_cluster_oidc_issuer_url = data.aws_eks_cluster.this.identity[0].oidc[0].issuer
service_account_name        = "external-dns"
service_account_namespace   = "external-dns"

iam_policy = [{
  statements = [{
    actions   = ["route53:ChangeResourceRecordSets"]
    resources = ["arn:aws:route53:::hostedzone/*"]
  }]
}]
```

The role gets a policy built from `iam_policy`, `iam_source_policy_documents`,
`iam_override_policy_documents` and `iam_source_json_url`, plus any
`iam_managed_policy_arns`.

The module passes the role ARN to the chart at `service_account_set_key_path`,
which defaults to `serviceAccount.annotations.eks\.amazonaws\.com/role-arn`.
Set `service_account_role_arn_annotation_enabled = false` when the chart takes
the ARN elsewhere.

## Namespace

| Setting | Who creates the namespace | Labels and annotations | On destroy |
| --- | --- | --- | --- |
| `create_namespace_with_kubernetes = true` | Kubernetes provider | yes | deleted after the release |
| `create_namespace = true` | Helm | no | kept |
| neither | must already exist | - | - |

## Write-only values

`set_wo` values reach Helm but never Terraform state or plans. The input is
ephemeral, so it accepts ephemeral values such as secrets from an ephemeral
resource. Terraform cannot detect changes to them, so increase
`set_wo_revision` to apply new values.

## Upgrading

### From cloudposse/helm-release

This module follows the inputs and behavior of
[`cloudposse/terraform-aws-helm-release`](https://github.com/cloudposse/terraform-aws-helm-release)
v0.10 (Apache-2.0) so it can replace it. It keeps the addresses of
`helm_release.this`, `module.eks_iam_role` and `module.eks_iam_policy`, and
moves `kubernetes_namespace.default` to `kubernetes_namespace_v1.default` with
a `moved` block. Switching needs no state commands:

1. Replace the module source and drop its `version` argument:

   ```hcl
   source = "github.com/cruxstack/terraform-aws-helm-release?ref=v0.x.x"
   ```

2. Require the Helm provider v3 and Kubernetes provider v3.3 or later, then
   run `terraform init -upgrade`. The Helm provider upgrades existing release
   state itself.

3. Rewrite the `helm` provider block in v3 syntax: `kubernetes = { ... }`,
   `exec = { ... }` (a conditional object or `null` instead of a `dynamic`
   block), and `experiments = { ... }`.

4. `metadata` is now an object instead of a one-element list. Replace
   `one(module.x.metadata)` or `module.x.metadata[0]` with `module.x.metadata`.
   `try(one(module.x.metadata), null)` does not fail; it returns `null`.

The first plan after switching shows the namespace move and one in-place
update of each release, from the Helm provider's state upgrade:

```text
- postrender      = { args = [], binary_path = "" } -> null
- set_wo_revision = 1 -> null
+ upgrade_install = false
```

Applying it upgrades the release to a new revision with the same manifests.

Other changes:

- `set` and `set_sensitive` entries no longer need `type`.
- `values` is `list(string)` instead of `any`.
- The module needs Terraform or OpenTofu 1.11 or later.

## License

Apache-2.0. See [LICENSE](LICENSE).
