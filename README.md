# Kubernetes Multi-Environment Cluster

İlk Kubernetes projem: Dev ve Prod ortamlarını yönetme.

## Özellikler

- Multi-namespace (dev/prod)
- RBAC (3 farklı rol)
- Resource management
- Self-healing

## Kurulum
```bash
# Cluster başlat
minikube start

# Namespace'ler
kubectl create namespace dev
kubectl create namespace prod

# Deploy
kubectl apply -f dev-app.yaml
kubectl apply -f prod-app.yaml
kubectl apply -f rbac-admin.yaml
kubectl apply -f rbac-dev.yaml
kubectl apply -f rbac-viewer.yaml
```

## Test
```bash
# Pod'ları gör
kubectl get pods -n dev
kubectl get pods -n prod

# Self-healing test
kubectl delete pod <pod-name> -n dev
kubectl get pods -n dev -w
```

## Teknolojiler

- Kubernetes
- Docker
- Minikube

## Mimari
```
Kubernetes Cluster
├── dev namespace (2 replicas)
├── prod namespace (3 replicas)
└── RBAC (admin, dev, viewer)
```
