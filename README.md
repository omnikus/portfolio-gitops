# portfolio-gitops

Desired state of the `portfolio-api` enmvironments. ArgoCD wathes this repository;
nothing is deployed by hand or from CI directly.

> Learning/portfolio project. The application ([portfolio-api](https://github.com/omnikus/portfolio-api)) is a small transfers API taken from my work customers project to demonstrate a complete delivery pipeline.

```bash
argocd/root.yaml         # bootstrap
apps/                    # one argocd application per env
envs/staging/values.yaml # staging overrides, image tag bumped automatically
envs/prod/values.yaml    # prod overrides, imger tag bumped after approval
```

## Rollback

Revert the PR thah bumped the tag, merege it and ArgoCD returns to the previopus version


## Quick start (local cluster)
 
Requirements: Docker, [kind](https://kind.sigs.k8s.io/), `kubectl`.
 
```bash
kind create cluster --name gitops
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl apply -n argocd -f argocd/root.yaml
```

Open the UI and check the result:
 
```bash
kubectl -n argocd port-forward svc/argocd-server 8443:443
# https://localhost:8443  (user: admin)
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
```
 
The password is base64-encoded;
