# spawnpoint-k8s

> Self-hosted version of [spawnpoint](https://github.com/MickLivs/spawnpoint) for B2B / on-prem use cases.

Runs isolated dev sandbox environments on your own Kubernetes cluster using [gVisor](https://gvisor.dev/) for container isolation. Same idea as Sprites on fly.io, but fully self-hosted — so Claude Code can reach internal network resources, databases, and services.

No Helm. Plain Kubernetes manifests with Kustomize overlays.

## Why gVisor

gVisor intercepts syscalls in userspace — each sandbox VM gets its own kernel. Strong isolation without full VMs. Used by Google Cloud Run and GKE Sandbox. Runs fine on any k8s cluster.

## Architecture

```
User (terminal)
  └── Claude Code (local, bootstrapped via spawnpoint)
        └── kubectl / port-forward
              └── Kubernetes (your cluster)
                    └── gVisor sandbox pod (per user)
                          ├── Claude Code
                          ├── cc4d skill
                          ├── babysitter
                          ├── git + node + npm
                          └── PVC (persistent volume — survives pod restarts)
```

## Prerequisites

- Kubernetes cluster (1.26+)
- gVisor installed on nodes (`containerd-shim-runsc`)
- `kubectl` configured
- Kustomize (`kubectl kustomize` or standalone)

## Quick Start

```bash
# Install gVisor runtime on nodes (run on each node)
# https://gvisor.dev/docs/user_guide/install/

# Deploy
kubectl apply -k k8s/base

# Spawn a sandbox for a user
kubectl apply -k k8s/overlays/user --set-string name=alice

# Port-forward for live preview
kubectl port-forward pod/sandbox-alice 3000:3000
```

## Structure

```
k8s/
├── base/
│   ├── kustomization.yaml
│   ├── namespace.yaml
│   ├── runtime-class.yaml       # gVisor RuntimeClass
│   ├── sandbox-pod.yaml         # per-user sandbox pod template
│   ├── sandbox-pvc.yaml         # persistent volume claim
│   └── sandbox-service.yaml     # ClusterIP service
└── overlays/
    └── user/
        ├── kustomization.yaml
        └── patch-name.yaml      # override name per user
```

## Status

POC / early exploration. Not production ready.
