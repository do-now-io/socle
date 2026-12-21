---
title: Compatibility
description: The OpenTofu, provider, Flux, Kubernetes and chart versions each socle release pins or requires, and where it was tested.
sidebar:
  order: 3
---

What one socle version pins and requires; they move with `socle_version`
([Upgrade the socle](../guides/upgrade.md)).

## 0.1.0

### Tooling and providers

| Component | Version | Source |
| --- | --- | --- |
| OpenTofu | `>= 1.13`; CI runs `1.13.0` | every `versions.tf`; `tofu_version` in the workflows |
| `hashicorp/aws` | `>= 6.0, < 7.0` | `opentofu/aws`, `opentofu/bootstrap`, `opentofu/clusters/aws` |
| `hashicorp/helm` | `>= 3.0, < 4.0` | `opentofu/bootstrap`, `opentofu/clusters/aws` |
| `hashicorp/google` | `>= 8.0, < 9.0` | `opentofu/gcp` |
| `hashicorp/azurerm` | `>= 4.0, < 5.0` | `opentofu/azure` |
| `scaleway/scaleway` | `>= 2.82, < 3.0` | `opentofu/scaleway` |
| `aws` CLI | on the runner that applies an AWS root | the helm provider's exec (`aws eks get-token`) |

Exact provider builds: each root's `.terraform.lock.hcl`.

### Clouds and Kubernetes

| Cloud | Root | Kubernetes version |
| --- | --- | --- |
| AWS · EKS | `opentofu/clusters/aws` | `aws.kubernetes_version`, required, `1.x`; CI applies `1.37`, the latest in EKS standard support; the example pins `1.36`, the N-1 ceiling of SOCLE-05 |
| GCP · GKE | `opentofu/clusters/gcp` | the release channel, `REGULAR` by default (1.34 to 1.36 offered, 1.36 the default, in October 2026) |
| Azure · AKS | none yet | `kubernetes_version`, required, `1.x`; the example pins `1.36`, the latest AKS GA (1.37 is in preview); the `stable` auto-upgrade channel within the maintenance window |
| Scaleway · Kapsule | none yet | `kubernetes_version`, required, a minor or a patch; the example pins `1.37`, the latest Kapsule offers; auto-upgrade moves patches only |

Policy (proposed): the minor is pinned per cluster and moves dev, then
staging, then prod, never into a cloud's extended support.

### Flux and what precedes it

| Component | Version | Where | Pinned in |
| --- | --- | --- | --- |
| flux-operator, flux-instance charts | `0.61.0`, exact | every cloud | `operator_version` |
| Flux | `2.x`, the latest 2 series the operator embeds (2.9.6 in operator 0.61.0) | every cloud | `flux_version`, bounded by `operator_version` |
| Cilium chart | `1.20.3` | aws, azure | `opentofu/bootstrap/cilium.tf` |
| CoreDNS chart | `1.49.0` (CoreDNS 1.14.7) | aws | `opentofu/bootstrap/cilium.tf` |
| `eks-pod-identity-agent` | `v1.4.0-eksbuild.4` | aws | `opentofu/bootstrap/eks_addons.tf` |
| `snapshot-controller` | `v8.6.0-eksbuild.10` | aws | `opentofu/bootstrap/eks_addons.tf` |
| `aws-ebs-csi-driver` | `v1.67.0-eksbuild.1` | aws | `opentofu/bootstrap/eks_addons.tf` |
| `aws-efs-csi-driver` | `v3.5.1-eksbuild.1` | aws, on request | `opentofu/bootstrap/eks_addons.tf` |
| Gateway API standard CRDs | `v1.6.3`, commit `c083613` | aws, azure, scaleway | `oci/catalog/gateway-api/resourceset.yaml` |

### Catalog charts

From each `oci/catalog/<module>/resourceset.yaml`. Offered is not proven: CI applies on AWS only.

| Module | Chart | Version | App version | Clouds |
| --- | --- | --- | --- | --- |
| `hello` | `podinfo`, `oci://ghcr.io/stefanprodan/charts` | `7.0.0` | | all |
| `gateway_api` | no chart | | | all |
| `crossplane` | `crossplane`, `https://charts.crossplane.io/stable` | `2.5.0` | v2.5.0; AWS providers v2.10.0 (`provider-family-aws`, `provider-aws-iam`, `provider-aws-eks`, `provider-aws-s3`, `provider-aws-sqs`, `provider-aws-cloudwatchevents`); GCP providers v3.2.0 (`provider-family-gcp`, `provider-gcp-cloudplatform`, `provider-gcp-storage`) | all (providers on aws and gcp) |
| `external_dns` | `external-dns`, `https://kubernetes-sigs.github.io/external-dns/` | `1.24.0` | 0.24.0 | all |
| `argocd` | `argo-cd`, `oci://ghcr.io/argoproj/argo-helm` | `10.20.12` | v3.6.7, ahead of the chart's v3.6.6 | all |
| `argocd_image_updater` | `argocd-image-updater`, `oci://ghcr.io/argoproj/argo-helm` | `1.5.3` | v1.5.1 | all (`repositories` on aws and gcp) |
| `monitoring` | `victoria-metrics-k8s-stack`, `oci://ghcr.io/victoriametrics/helm-charts` | `0.100.2` | VictoriaMetrics v1.158.0; operator v0.76.0; VictoriaLogs v1.56.0; VictoriaTraces v0.13.0; Alertmanager v0.35.0; kube-state-metrics 2.20.0; node-exporter 1.13.1; Grafana 13.3.2 | all |
| `otel_agent` | `opentelemetry-collector`, `oci://ghcr.io/open-telemetry/opentelemetry-helm-charts` | `0.185.0` | 0.167.0 | all |
| `otel_gateway` | `opentelemetry-collector`, same | `0.185.0` | 0.167.0 | all |
| `keda` | `keda`, `https://kedacore.github.io/charts` | `2.21.2` | 2.21.2 | all (`services` on aws and gcp) |
| `metrics_server` | `metrics-server`, `https://kubernetes-sigs.github.io/metrics-server/` | `3.14.0` | 0.9.0 | aws |
| `karpenter` | `karpenter`, `oci://public.ecr.aws/karpenter` | `1.15.5` | 1.15.5 | aws |
| `kyverno` | `kyverno`, `oci://ghcr.io/kyverno/charts` | `3.10.0` | v1.20.0 | all |
| `kyverno_policies` | `kyverno-policies`, `oci://ghcr.io/kyverno/charts` | `3.10.0` | v1.20.0 | all |
| `external_secrets` | `external-secrets`, `oci://ghcr.io/external-secrets/charts` | `3.0.0` | v3.0.0 | all (its role and store on aws and gcp) |
| `reloader` | `reloader`, `oci://ghcr.io/stakater/charts` | `2.2.21` | v1.4.25 | all |
| `velero` | `velero`, `https://vmware-tanzu.github.io/helm-charts` | `12.2.6` | 1.18.2; `velero-plugin-for-aws` v1.14.5; `velero-plugin-for-gcp` v1.14.5 | aws, gcp |

### Where it was tested

| | |
| --- | --- |
| e2e platform | floci `2.1.0` (a real k3s `v1.37.1+k3s1` behind an emulated EKS) and floci-gcp `0.11.0` (a real k3s `v1.36.5+k3s1`, REGULAR's default minor, behind an emulated GKE), on `ubuntu-24.04` runners; their own default, `rancher/k3s:latest`, is `v1.34.1+k3s1` |
| Flux CLI that pushes the artifact | `2.9.6` |
| What floci does not run | Cilium (every e2e root sets `cilium.enabled = false`), the EKS add-ons, Pod Identity, IAM enforcement, more than one node |
| Integration plans | floci `2.3.0` (AWS), floci-gcp `0.11.0`, floci-az `0.15.0` (red, not blocking); Scaleway plans its minimal example offline |

Renovate reads every pin above but three: the Kubernetes minors (SOCLE-05),
the EKS add-ons (no datasource lists them; `aws eks describe-addon-versions`
does) and the SHA256 beside each CI tool's version, which move by hand. Its
custom managers (`renovate.json`) cover the charts' `tag:` and `version:` in
the ResourceSets, the images and Crossplane packages in the catalog and the
clouds' patches, the Gateway API commit, the rule and dashboard sources,
`cilium.tf`, `operator_version`, and the CI tools. A chart's `# appVersion`
comment is not Renovate's to write: pr-static fails while it is not the
pinned chart's, and names the value (`.github/scripts/check-app-versions.py`).

What Renovate does with a bump, once its box is ticked on the Dependency
Dashboard (#62):

- **Patch, minor, digest**: the PR merges by itself through GitHub's own
  auto-merge, so only once the `protect-main` ruleset is satisfied.
- **Major**: never by itself. The `needs-design-note` label asks for the
  module's page to say what changes (#61, M3).
- **Anything under `oci/` or `opentofu/`** waits three days after its
  upstream release, and is a `fix(deps)` commit: it ships to clients, so the
  CHANGELOG shows it. The CI's own tooling, under `.github/`, is
  `chore(ci)`.
