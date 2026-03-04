# Dorgu Cluster Helm Charts

Modular, production-ready Helm charts for the Dorgu Blessed Stack.

## Charts

| Chart | Upstream | Description |
|-------|----------|-------------|
| dorgu-cert-manager | jetstack/cert-manager | TLS certificate automation |
| dorgu-ingress-nginx | ingress-nginx/ingress-nginx | HTTP/S ingress controller |
| dorgu-cnpg | cnpg/cloudnative-pg | PostgreSQL operator |
| dorgu-openobserve | openobserve/openobserve | Unified observability |
| dorgu-argocd | argo/argo-cd | GitOps continuous delivery |
| dorgu-external-secrets | external-secrets/external-secrets | Cloud secret synchronization |

## Umbrella Chart

Install the entire blessed stack:

```bash
helm install dorgu-stack oci://ghcr.io/dorgu-ai/cluster-helm-charts/dorgu-blessed-stack
```

## Individual Charts

Install individual components:

```bash
helm install cert-manager oci://ghcr.io/dorgu-ai/cluster-helm-charts/dorgu-cert-manager -n cert-manager --create-namespace
```

## Usage with dorgu CLI

```bash
# Imperative mode (installs directly)
dorgu cluster setup

# GitOps mode (scaffolds ArgoCD repo)
dorgu cluster setup --gitops
```

## Updating Chart Versions

1. Edit the chart's `Chart.yaml` to update the dependency version
2. Run `helm dependency update charts/<name>/`
3. Commit, push, and tag a release
4. The GitHub Action publishes updated charts to the OCI registry
