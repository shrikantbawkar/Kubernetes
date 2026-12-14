# Kubernetes Learning Projects

This repository contains two hands-on Kubernetes examples:

| Project | Purpose |
| --- | --- |
| [`Kubernetes_App`](./Kubernetes_App/) | A distributed task application composed of a React frontend, task and user APIs, an authentication API, Kubernetes Services, and internal DNS networking |
| [`Kubernetes_Volume`](./Kubernetes_Volume/) | A small Node.js application demonstrating environment variables, ConfigMaps, persistent volumes, persistent volume claims, and shared storage |

## Repository structure

```text
Kubernetes/
├── Kubernetes_App/
│   ├── frontend/
│   ├── users-api/
│   ├── tasks-api/
│   ├── auth-api/
│   └── kubernetes/
└── Kubernetes_Volume/
    ├── app.js
    ├── Dockerfile
    ├── deployment.yaml
    ├── environment.yaml
    ├── host-pv.yaml
    ├── host-pvc.yaml
    └── service.yaml
```

## Prerequisites

- Docker or an equivalent container runtime
- A local Kubernetes cluster such as Docker Desktop Kubernetes or Minikube
- `kubectl`
- Optional: Node.js 14+ for running the applications outside Kubernetes
- `curl` or a web browser for testing

Verify the Kubernetes connection:

```bash
kubectl cluster-info
kubectl get nodes
```

## Choose a project

### Microservices application

The application demonstrates:

- A React frontend served by Nginx
- Internal microservice communication
- Kubernetes Service discovery and DNS
- LoadBalancer and ClusterIP Services
- Authentication between services
- Containerized Node.js APIs

Start here:

```bash
kubectl apply -f Kubernetes_App/kubernetes
kubectl get deployments,services,pods
```

See [`Kubernetes_App/README.md`](./Kubernetes_App/README.md) for the complete architecture and usage guide.

### Persistent storage application

The volume project demonstrates:

- ConfigMaps
- Pod environment variables
- `hostPath` persistent volumes
- Persistent volume claims
- Volume mounts
- Multiple application replicas

Deploy it with:

```bash
kubectl apply -f Kubernetes_Volume/environment.yaml
kubectl apply -f Kubernetes_Volume/host-pv.yaml
kubectl apply -f Kubernetes_Volume/host-pvc.yaml
kubectl apply -f Kubernetes_Volume/deployment.yaml
kubectl apply -f Kubernetes_Volume/service.yaml
```

See [`Kubernetes_Volume/README.md`](./Kubernetes_Volume/README.md) for storage setup and verification steps.

## Quick cluster cleanup

Delete resources from both examples:

```bash
kubectl delete -f Kubernetes_App/kubernetes
kubectl delete -f Kubernetes_Volume/service.yaml
kubectl delete -f Kubernetes_Volume/deployment.yaml
kubectl delete -f Kubernetes_Volume/host-pvc.yaml
kubectl delete -f Kubernetes_Volume/host-pv.yaml
kubectl delete -f Kubernetes_Volume/environment.yaml
```

## Learning scope

These examples are intentionally simple and are suitable for Kubernetes learning. They use demo credentials, `hostPath` storage, prebuilt public images, and placeholder authentication. They should not be used unchanged in production.