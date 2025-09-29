# Kubernetes with Minikube - Commands

## Start Minikube Cluster
```bash
minikube start --driver=docker
```

## Deploy Nginx App
```bash
kubectl apply -f deployment.yaml
kubectl get pods
```

## Expose Service
```bash
kubectl apply -f service.yaml
kubectl get svc
minikube service nginx-service
```

## Scale Deployment
```bash
kubectl scale deployment nginx-deployment --replicas=5
kubectl get pods
```

## Inspect & Debug
```bash
kubectl describe deployment nginx-deployment
kubectl logs <pod-name>
```
