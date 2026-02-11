# Kubernetes Guide

Kubernetes deployment guide.

## Core Concepts

- **Pod**: Smallest deployable unit
- **Deployment**: Manages ReplicaSets
- **Service**: Network abstraction
- **ConfigMap**: Configuration data
- **Secret**: Sensitive data

## Common Commands

# Get resources
kubectl get pods
kubectl get services
kubectl get deployments

# Describe resource
kubectl describe pod mypod

# Apply config
kubectl apply -f deployment.yaml

# Delete resource
kubectl delete pod mypod

# View logs
kubectl logs -f mypod

# Exec into pod
kubectl exec -it mypod -- sh

## Deployment Example

apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx:alpine
        ports:
        - containerPort: 80