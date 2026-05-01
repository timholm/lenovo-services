# lenovo-services

Helm chart that exposes services running on the Lenovo bare-metal server (192.168.8.230) to the Kubernetes cluster.

## Services

| Service | Port | Description |
|---------|------|-------------|
| Ollama | 11434 | AI inference with 14+ models |

BookForge has been migrated in-cluster (managed via cmd-api/k8s-manifests/bookforge).

## Install

```bash
helm install lenovo-services . -n default
```

## ArgoCD

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: lenovo-services
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/timholm/lenovo-services.git
    targetRevision: HEAD
    path: .
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```
