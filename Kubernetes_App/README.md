# Kubernetes App

`Kubernetes_App` is a containerized task application made from a React frontend and three Node.js microservices. It demonstrates Kubernetes Deployments, LoadBalancer and ClusterIP Services, Nginx reverse proxy routing, and Kubernetes DNS-based service discovery.

## Application architecture

```mermaid
flowchart LR
    User[Browser or API client] -->|HTTP| FrontendLB[frontend-service<br/>LoadBalancer :80]
    FrontendLB --> Frontend[frontend Pod<br/>React + Nginx]

    Frontend -->|/api/tasks -> /tasks| TasksSvc[tasks-service<br/>LoadBalancer :8000]
    TasksSvc --> Tasks[tasks API<br/>Port 8000]

    Tasks -->|AUTH_ADDRESS=auth-service.default| AuthSvc[auth-service<br/>ClusterIP :80]
    AuthSvc --> Auth[auth API<br/>Port 80]

    Users[users API<br/>Port 8080] -->|Service environment/DNS| AuthSvc
```

The frontend sends task requests to `/api/tasks`. Nginx removes the `/api` prefix and proxies the request to:

```text
http://tasks-service.default:8000/tasks
```

The tasks service calls the auth service at `auth-service.default` to verify the bearer token.

## Components

| Component | Port | Kubernetes type | Kubernetes name | Responsibility |
| --- | ---: | --- | --- | --- |
| Frontend | 80 | LoadBalancer | `frontend-service` | Builds the React UI, serves static files, and proxies `/api/*` |
| Tasks API | 8000 | LoadBalancer | `tasks-service` | Reads and creates tasks; verifies bearer tokens |
| Users API | 8080 | LoadBalancer | `users-service` | Provides demo signup and login endpoints |
| Auth API | 80 | ClusterIP | `auth-service` | Verifies tokens and creates demo hashed-password tokens |

All four Deployments currently run one replica. The auth service is intentionally ClusterIP-only because it is accessed through the internal Kubernetes network.

## Repository layout

```text
Kubernetes_App/
├── frontend/
│   ├── src/             # React application
│   ├── conf/nginx.conf  # Reverse proxy configuration
│   └── Dockerfile
├── users-api/
│   ├── users-app.js
│   └── Dockerfile
├── tasks-api/
│   ├── tasks-app.js
│   └── Dockerfile
├── auth-api/
│   ├── auth-app.js
│   └── Dockerfile
└── kubernetes/
    ├── *-deployment.yaml
    └── *-service.yaml
```

## API behavior

### Frontend

- `GET /api/tasks` loads tasks.
- `POST /api/tasks` creates a task.
- Requests include `Authorization: Bearer abc`.

The frontend is a learning example and does not implement a real login UI. It uses the demo token accepted by the auth API.

### Auth API

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/verify-token/:token` | Accepts `abc` and returns uid `u1` |
| `GET` | `/hashed-password/:password` | Returns `password_hash` |
| `GET` | `/token/:hashedPassword/:enteredPassword` | Returns demo token `abc` for matching values |

### Tasks API

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/tasks` | Lists tasks stored in `TASKS_FOLDER/tasks.txt` |
| `POST` | `/tasks` | Creates a task after bearer-token verification |

The in-memory container data is file-backed but not persisted across a Pod replacement unless external storage is mounted.

### Users API

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/signup` | Validates email/password and calls the auth API |
| `POST` | `/login` | Calls the auth API and returns the demo token |

## Prerequisites

- Docker or Docker Desktop
- Kubernetes enabled in Docker Desktop, or Minikube
- `kubectl`
- Network access to pull:
  - `academind/kub-demo-frontend:latest`
  - `academind/kub-demo-users:latest`
  - `academind/kub-demo-tasks:latest`
  - `academind/kub-demo-auth:latest`

Verify the cluster:

```bash
kubectl cluster-info
kubectl get nodes
kubectl get namespaces
```

The manifests use the `default` namespace and Kubernetes service names ending in `.default`.

## Deploy

From the repository root:

```bash
kubectl apply -f Kubernetes_App/kubernetes
```

Inspect the deployment:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
kubectl get endpoints
```

Wait for pods to become ready:

```bash
kubectl wait --for=condition=Ready pod --all --timeout=120s
```

## Access the application

### Docker Desktop or a LoadBalancer-enabled cluster

```bash
kubectl get service frontend-service
```

Open the external IP shown for `frontend-service`. If the IP is `<pending>` or `localhost`, use port forwarding:

```bash
kubectl port-forward service/frontend-service 8080:80
```

Open `http://localhost:8080`.

### Minikube

```bash
minikube service frontend-service
```

Or use port forwarding:

```bash
kubectl port-forward service/frontend-service 8080:80
```

## Test the services

### Test the frontend and tasks API

With port forwarding active:

```bash
curl http://localhost:8080/api/tasks
```

Create a task:

```bash
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer abc" \
  -d '{"title":"Learn Kubernetes","text":"Deploy microservices"}'
```

### Test through a pod

Verify the auth service inside the cluster:

```bash
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- \
  curl http://auth-service.default/verify-token/abc
```

Test tasks through the internal tasks Service:

```bash
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- \
  curl http://tasks-service.default:8000/tasks \
  -H "Authorization: Bearer abc"
```

## Kubernetes networking details

### Kubernetes DNS

The tasks and users Deployments use service names for pod-to-pod communication:

- `auth-service.default`
- Kubernetes service environment variables such as `AUTH_SERVICE_SERVICE_HOST`

Kubernetes DNS resolves the service name to the stable ClusterIP. Pods do not depend on the auth Pod's changing IP.

### Nginx proxy

The frontend Nginx configuration has this routing rule:

```nginx
location /api/ {
  proxy_pass http://tasks-service.default:8000/;
}
```

This turns `/api/tasks` into `/tasks` before forwarding it to the tasks service.

### Service types

- `frontend-service`: LoadBalancer, exposes port 80.
- `tasks-service`: LoadBalancer, exposes port 8000.
- `users-service`: LoadBalancer, exposes port 8080.
- `auth-service`: ClusterIP, exposes port 80 for cluster-only traffic.

## Build and push modified images

The current manifests reference public prebuilt images. To build local changes, build and tag each service:

```bash
docker build -t <docker-user>/kub-demo-auth:latest Kubernetes_App/auth-api
docker build -t <docker-user>/kub-demo-tasks:latest Kubernetes_App/tasks-api
docker build -t <docker-user>/kub-demo-users:latest Kubernetes_App/users-api
docker build -t <docker-user>/kub-demo-frontend:latest Kubernetes_App/frontend
```

Push the images:

```bash
docker push <docker-user>/kub-demo-auth:latest
docker push <docker-user>/kub-demo-tasks:latest
docker push <docker-user>/kub-demo-users:latest
docker push <docker-user>/kub-demo-frontend:latest
```

Update the `image` fields in the corresponding Deployment manifests, then reapply:

```bash
kubectl apply -f Kubernetes_App/kubernetes
kubectl rollout restart deployment/frontend-deployment
kubectl rollout restart deployment/users-deployment
kubectl rollout restart deployment/tasks-deployment
kubectl rollout restart deployment/auth-deployment
```

## Troubleshooting

### A pod is not ready

```bash
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

For previous container output:

```bash
kubectl logs <pod-name> --previous
```

### A service has no endpoints

Confirm that labels match the Service selector:

```bash
kubectl get endpoints
kubectl describe service auth-service
kubectl get pods --show-labels
```

The selectors are `app: auth`, `app: tasks`, `app: users`, and `app: frontend`.

### DNS resolution fails

Test DNS from inside the cluster:

```bash
kubectl run dns-test --rm -it --image=busybox:1.36 --restart=Never -- \
  nslookup auth-service.default
```

Ensure that the Service and Pod use the `default` namespace. Services in another namespace must use a name such as `auth-service.other-namespace`.

### Frontend cannot reach tasks

Check Nginx configuration and task endpoints:

```bash
kubectl get service tasks-service
kubectl describe service tasks-service
kubectl logs deployment/frontend-deployment
kubectl logs deployment/tasks-deployment
```

Confirm that `tasks-service.default:8000` is reachable from a cluster pod.

## Security and production notes

- Authentication is dummy authentication: only bearer token `abc` is accepted.
- Password values are transformed into `password_hash` and are not securely hashed.
- Services and Pods have no authentication, network policy, TLS, or secret management.
- CORS in the tasks API allows every origin.
- LoadBalancer Services may expose public traffic on some providers.
- Tasks are stored in a container path and can be lost during a Pod replacement.
- Use Secrets, a real identity provider, database-backed storage, TLS, resource limits, readiness/liveness probes, and NetworkPolicies for production.

## Cleanup

```bash
kubectl delete -f Kubernetes_App/kubernetes
```