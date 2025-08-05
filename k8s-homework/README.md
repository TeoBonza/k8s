# 🚀 Local Kubernetes Cluster with Mini Services using Minikube

Simple multi-service application stack deployed on a local Kubernetes cluster powered by Minikube. It demonstrates running a frontend, a backend echo API, and an API gateway all connected via Kubernetes networking.


## 🛠 Prerequisites

- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)


## 🧱 Services Deployed

| Role         | Docker Image        | Description                          |
|--------------|---------------------|------------------------------------|
| 🌐 Frontend     | `nginxdemos/hello`    | Simple UI served via NGINX           |
| 🧠 Echo API     | `traefik/whoami`      | Dummy backend service for HTTP calls |
| 🚪 API Gateway  | `nginx`               | Reverse proxy routing to backends   |


## 📁 File Structure

- `frontend.yaml` — Deployment and Service for frontend
- `echo-api.yaml` — Deployment and Service for echo API
- `api-gateway.yaml` — Deployment, Service and ConfigMap for API Gateway with routing


## ⚡ Setup & Deployment

1. **Start Minikube**

minikube start

2. **Deploy Manifests**

kubectl apply -f manifests/ 

5. **Verify Pods**

kubectl get pods

6. **Retrieve Access Info**

minikube ip

kubectl get svc api-gateway


## 🔍 Testing & Management

- **View pod logs**

kubectl logs deployment/frontend

kubectl logs deployment/echo-api

kubectl logs deployment/api-gateway

- **Scale Frontend (e.g., to 3 replicas)**

kubectl scale deployment frontend --replicas=3

kubectl get pods


- **Clean up resources**

kubectl delete -f api-gateway.yaml

kubectl delete -f echo-api.yaml

kubectl delete -f frontend.yaml


- **Stop Minikube**

minikube stop

