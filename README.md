# portfolio-gitops

Desired state of the `portfolio-api` enmvironments. ArgoCD wathes this repository;
nothing is deployed by hand or from CI directly.

> Learning/portfolio project. The application ([portfolio-api](https://github.com/omnikus/portfolio-api)) is a small transfers API taken from my work customers project to demonstrate a complete delivery pipeline.

![ArgoCD applications](docs/argocd.png) 
![ArgoCD staging](docs/argocd_staging.png)
 
## How a change reaches production
 
```mermaid
flowchart LR
    A["portfolio-api: merge to main"] --> B["CD builds, tests and signs image"]
    B --> C["PR here: bump staging image tag"]
    C --> D["Merge"]
    D --> E["Argo CD syncs staging"]
    E --> F["Manual promote workflow"]
    F --> G["PR here: prod values, reviewed"]
    G --> H["Merge"]
    H --> I["Argo CD syncs production"]
```

 
## Repository layout
 
```bash
argocd/root.yaml            # bootstrap: the "app of apps" that creates everything else
apps/                       # one Argo CD Application per environment
  portfolio-api-staging.yaml
  portfolio-api-prod.yaml
envs/
  staging/values.yaml       # staging overrides; image tag is bumped automatically
  prod/values.yaml          # prod overrides; image tag is bumped after approval
```


## Rollback

Revert the PR thah bumped the tag, merege it and ArgoCD returns to the previopus version


## Quick start (local cluster)
 
Requirements: Docker, [kind](https://kind.sigs.k8s.io/), `kubectl`.
 
```bash
kind create cluster --name gitops
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server
kubectl apply -f argocd/root.yaml
```

Open the UI and check the result:
 
```bash
kubectl -n argocd port-forward svc/argocd-server 8443:443
# https://localhost:8443  (user: admin)
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
```
 
The password is base64-encoded;
