# infra-drift-demo

A deliberately outdated repo used to test InfraDriftAgent. Do not use as a template.

## Planted problems (what the agent should fix)

1. Removed Kubernetes API versions in `k8s/`: CronJob (batch/v1beta1), Ingress (extensions/v1beta1, which also needs a restructured backend) and PodDisruptionBudget (policy/v1beta1).
2. Outdated GitHub Actions versions in `.github/workflows/ci.yml`: checkout@v2 and upload-artifact@v3.
3. Terraform provider pinned to an old version using a deprecated argument (in `terraform/`, added by Jayanth).

CI on this repo is expected to be red until the agent's PRs are merged.
