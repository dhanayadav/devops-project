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
<img width="1803" height="820" alt="Screenshot 2026-12-30 120906" src="https://github.com/user-attachments/assets/08a6e586-bc20-42ed-b044-8e512d68dd65" />
<img width="1851" height="794" alt="Screenshot 2026-12-30 120928" src="https://github.com/user-attachments/assets/a0b82101-6283-41b9-9ef7-d845875fe07c" />


