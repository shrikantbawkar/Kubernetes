# Kubernetes Volume Example

This example demonstrates Kubernetes persistent storage using a `hostPath` PersistentVolume (PV), a PersistentVolumeClaim (PVC), a ConfigMap, environment variables, and a volume mount.

## Application behavior

The Node.js application listens on port `3000` and exposes:

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/story` | Reads `text.txt` from the configured story folder |
| `POST` | `/story` | Adds text to `text.txt` |
| `GET` | `/error` | Intentionally terminates the process |

The container reads:

```text
/app/<STORY_FOLDER>/text.txt
```

The ConfigMap sets `STORY_FOLDER=story`, and the Deployment mounts the PVC at `/app/story`.

## Architecture

```mermaid
flowchart LR
    Client[Browser or API client] -->|LoadBalancer :80| Service[story-service]
    Service --> Pod1[story Pod]
    Service --> Pod2[story Pod]
    Pod1 -->|/app/story| PVC[host-pvc]
    Pod2 -->|/app/story| PVC
    PVC --> PV[host-pv]
    PV --> Host[/data on the Kubernetes node/]

    Config[ConfigMap data-store-env<br/>folder=story] -->|STORY_FOLDER| Pod1
    Config -->|STORY_FOLDER| Pod2
```

The Deployment requests two replicas. Both replicas use the same claim, so they share the mounted story file where the cluster supports shared node storage.

## Repository layout

```text
Kubernetes_Volume/
├── app.js              # Express story application
├── Dockerfile
├── package.json
├── environment.yaml    # ConfigMap
├── host-pv.yaml        # PersistentVolume
├── host-pvc.yaml       # PersistentVolumeClaim
├── deployment.yaml     # Pod/Deployment and volume mount
├── service.yaml        # LoadBalancer Service
└── story/text.txt      # Source story file
```

## Kubernetes resources

### ConfigMap

`environment.yaml` creates `data-store-env`:

```yaml
data:
  folder: story
```

The Deployment obtains `STORY_FOLDER` through `configMapKeyRef`.

### PersistentVolume

`host-pv.yaml` creates a 1 GiB PV:

- Name: `host-pv`
- Storage class: `standard`
- Access mode: `ReadWriteOnce`
- Volume mode: `Filesystem`
- Host path: `/data`
- Path behavior: `DirectoryOrCreate`

### PersistentVolumeClaim

`host-pvc.yaml` creates `host-pvc`:

- Requests: 1 GiB
- Binds to: `host-pv`
- Storage class: `standard`
- Access mode: `ReadWriteOnce`

The Deployment references the claim with `claimName: host-pvc`.

### Deployment

`deployment.yaml`:

- Creates two `story` replicas
- Uses image `academind/kub-data-demo:2`
- Sets `STORY_FOLDER` from the ConfigMap
- Mounts `host-pvc` at `/app/story`

### Service

`service.yaml` creates a LoadBalancer named `story-service`:

- External port: `80`
- Container target port: `3000`

## Prerequisites

- A Kubernetes cluster
- `kubectl`
- A cluster node that supports `/data`
- A StorageClass or static PV setup
- Network access to pull `academind/kub-data-demo:2`

Verify node access:

```bash
kubectl cluster-info
kubectl get nodes
kubectl get storageclass
```

## Deploy

Apply resources in dependency order:

```bash
kubectl apply -f Kubernetes_Volume/environment.yaml
kubectl apply -f Kubernetes_Volume/host-pv.yaml
kubectl apply -f Kubernetes_Volume/host-pvc.yaml
kubectl apply -f Kubernetes_Volume/deployment.yaml
kubectl apply -f Kubernetes_Volume/service.yaml
```

Inspect everything:

```bash
kubectl get configmap
kubectl get pv,pvc
kubectl get deployment,pods,service
```

Wait for the PVC to bind:

```bash
kubectl get pvc host-pvc
kubectl wait --for=jsonpath='{.status.phase}'=Bound pvc/host-pvc --timeout=120s
```

Wait for the Pods:

```bash
kubectl wait --for=condition=Ready pod -l app=story --timeout=120s
```

## Initialize the story file

The image may already include `/app/story/text.txt`, but mounting the host volume at `/app/story` replaces the container directory with the host-backed directory. Create the file in the node volume before starting or after mounting:

```bash
kubectl exec deployment/story-deployment -- sh -c 'mkdir -p /app/story && test -f /app/story/text.txt || touch /app/story/text.txt'
```

For a Minikube node, copy repository content into `/data` on the Minikube node:

```bash
minikube ssh -- "mkdir -p /data && cp /dev/stdin /data/text.txt" < Kubernetes_Volume/story/text.txt
```

Then confirm:

```bash
kubectl exec deployment/story-deployment -- cat /app/story/text.txt
```

## Access the application

### Docker Desktop or LoadBalancer-enabled cluster

```bash
kubectl get service story-service
```

Open the external IP and use the `/story` path.

### Port forwarding

```bash
kubectl port-forward service/story-service 8081:80
```

Open `http://localhost:8081/story`.

### Minikube

```bash
minikube service story-service
```

## Test the volume

Read the story:

```bash
curl http://localhost:8081/story
```

Append text:

```bash
curl -X POST http://localhost:8081/story \
  -H "Content-Type: application/json" \
  -d '{"text":"Added from Kubernetes"}'
```

Read it again:

```bash
curl http://localhost:8081/story
```

Restart the Pods:

```bash
kubectl rollout restart deployment/story-deployment
kubectl rollout status deployment/story-deployment
```

The file should remain available while the PV and claim remain intact.

## Verify storage

```bash
kubectl get pv host-pv -o wide
kubectl get pvc host-pvc -o wide
kubectl describe pv host-pv
kubectl describe pvc host-pvc
```

Inspect the mounted folder inside a Pod:

```bash
kubectl exec deployment/story-deployment -- sh -c 'df -h /app/story; ls -la /app/story'
```

If Pods are scheduled on different nodes, a hostPath volume may not contain the same data on every node. `hostPath` is node-local storage, not durable cluster-wide storage.

## Troubleshooting

### PVC remains Pending

```bash
kubectl describe pvc host-pvc
kubectl get pv
kubectl get storageclass
```

This example is intentionally static: the PVC has `volumeName: host-pv`, and both the PV and claim use `storageClassName: standard`. The PV must match its capacity, access mode, volume mode, and storage class. Remove or adjust the `storageClassName` values if the cluster does not provide a matching static setup.

### Pod cannot start or read the file

```bash
kubectl get pods -l app=story
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl exec <pod-name> -- ls -la /app/story
```

Verify that `/app/story/text.txt` exists and that `STORY_FOLDER` was set by the ConfigMap.

### Pod is restarted

The manifest includes a `/error` endpoint that calls `process.exit(1)`. It is useful for demonstrating Pod restart behavior. Kubernetes restarts the container, and the volume is reattached when the node has the same host directory.

Watch restarts:

```bash
kubectl get pods -l app=story -w
curl http://localhost:8081/error
```

Stop watching with `Ctrl+C`.

## Storage and networking notes

- `hostPath` is not portable across clusters or nodes.
- `ReadWriteOnce` means one node can mount the volume for reading and writing; it does not guarantee data sharing across every cluster topology.
- The two replicas demonstrate the Deployment model, but storage sharing depends on scheduling and node locality.
- Deleting a Pod does not delete the PV or PVC.
- Deleting the PV or PVC may require node-level cleanup.
- Use dynamic provisioning, cloud disks, CSI drivers, or network storage for production workloads.

## Update the ConfigMap

Change `environment.yaml`, then reapply:

```bash
kubectl apply -f Kubernetes_Volume/environment.yaml
kubectl rollout restart deployment/story-deployment
```

Changing a ConfigMap key does not automatically restart a Pod. The Deployment restart command forces the Pods to read the new value.

## Cleanup

Delete resources in reverse dependency order:

```bash
kubectl delete -f Kubernetes_Volume/service.yaml
kubectl delete -f Kubernetes_Volume/deployment.yaml
kubectl delete -f Kubernetes_Volume/host-pvc.yaml
kubectl delete -f Kubernetes_Volume/host-pv.yaml
kubectl delete -f Kubernetes_Volume/environment.yaml
```