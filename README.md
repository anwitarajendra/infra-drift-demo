# infra-drift-demo

A deliberately outdated repo used to test InfraDriftAgent. 

## Planted problems (what the agent should fix)

1. Removed Kubernetes API versions in `k8s/`: CronJob (batch/v1beta1), Ingress (extensions/v1beta1, which also needs a restructured backend) and PodDisruptionBudget (policy/v1beta1).
2. Outdated GitHub Actions version in `.github/workflows/ci.yml`: checkout@v2 (`upload-artifact` upgraded to `@v4`).
3. Outdated Terraform provider in `terraform/main.tf` (added by Jayanth): `hashicorp/aws` is pinned to `~> 3.76.0` (resolving to `3.76.1`) and uses the inline `acl = "private"` argument on `aws_s3_bucket` (deprecated in `4.0.0` in favor of the standalone `aws_s3_bucket_acl` resource, and still deprecated—not removed—in `5.0.0`/`6.0.0`). Expected fix: bump the `hashicorp/aws` version constraint, remove inline `acl` from `aws_s3_bucket`, and manage the ACL via a separate `aws_s3_bucket_acl` resource (with `aws_s3_bucket_ownership_controls` if ACLs are enabled).

CI on this repo is expected to be red until the agent's PRs are merged.
