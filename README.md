# Kubernetes Minikube Demo

## 📖 Objective
Deploy and manage a simple **Nginx application** locally on a Kubernetes cluster using **Minikube**.

## ⚙️ Tools
- Minikube
- kubectl
- Docker

## 🚀 Steps
1. Install Minikube & kubectl
2. Start Minikube cluster
3. Deploy Nginx using `deployment.yaml`
4. Expose app using `service.yaml`
5. Verify with `kubectl get pods` & `kubectl get svc`
6. Scale deployment using `kubectl scale`
7. Debug using `kubectl describe` and `kubectl logs`

## 📂 Files
- `deployment.yaml` → Nginx Deployment
- `service.yaml` → Service for Nginx
- `commands.md` → Useful kubectl commands

## ✅ Deliverables
- Screenshots of:
  - Pods running
  - Services exposed
  - Nginx web page via `minikube service nginx-service`
  - Scaling replicas
