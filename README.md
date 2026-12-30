# DevOps Project: CI/CD with GitOps

A Flask app that is built and deployed to Kubernetes automatically on every code push.

## Architecture
```mermaid
flowchart LR
  Dev[git push] --> CI[GitHub Actions]
  CI --> Registry[GHCR image]
  CI --> Git[Update image tag in Git]
  Git --> Argo[Argo CD]
  Argo --> K8s[Kubernetes - kind]
  Registry --> K8s
```

## Tools
Python, Flask, Docker, Kubernetes (kind), Helm, GitHub Actions, GHCR, Argo CD, Prometheus, Grafana

## Run it
1. Create a cluster: `kind create cluster --name devops`
2. Install Argo CD in the `argocd` namespace
3. Deploy: `kubectl apply -f argocd-app.yaml`
4. Open: `kubectl port-forward service/devops-app 8080:80`

## What I learned
- Fixed a registry "denied" error when pushing from CI
- Fixed cluster timeouts by giving WSL more memory

## Monitoring
Installed Prometheus and Grafana with the kube-prometheus-stack Helm chart to track CPU, memory and network usage of the app pods.
