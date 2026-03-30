# ArgoCD GitOps Pipeline

Implemented a GitOps workflow using ArgoCD to automatically sync and deploy a Python Flask app to Kubernetes — any change pushed to GitHub is automatically detected and deployed.

## What I Built
- Python Flask app containerized with Docker
- Kubernetes manifests (Deployment + Service) for 2-replica deployment
- ArgoCD Application watching this GitHub repo
- Automated sync with self-healing enabled

## GitOps Flow
git push → ArgoCD detects change → auto syncs → deploys to Kubernetes

## Why GitOps?
Git becomes the single source of truth for infrastructure and app state. No manual kubectl apply needed — ArgoCD handles everything automatically.

## Tech Stack
ArgoCD · Kubernetes · Docker · Python Flask · GitOps · YAML

## Folder Structure
- app/ — Flask application and Dockerfile
- k8s/ — Kubernetes deployment and service manifests
- argocd/ — ArgoCD application definition
