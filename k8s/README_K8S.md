# Kubernetes deployment for Medical Appointment System

This folder contains sample manifests to run the frontend and backend in a Kubernetes cluster.

Pre-reqs:
- kubectl configured to your cluster (minikube / kind / Docker Desktop).
- helm (optional) if you want to install MySQL via chart.
- Images pushed to a registry accessible by the cluster, or load images into local cluster (kind/minikube).

Quick start (local, using kind/minikube)

1. Create namespace:
   kubectl apply -f k8s/namespace.yaml

2. (Optional) Install MySQL with Helm:
   helm repo add bitnami https://charts.bitnami.com/bitnami
   helm repo update
   helm install my-mysql bitnami/mysql --namespace medical-app --set auth.rootPassword=SuperSecretDBPassword --set auth.database=wellflowsyncdb

3. Create the DB secret (edit `k8s/secret-db.yaml` first to set a strong password):
   kubectl apply -f k8s/secret-db.yaml

4. Build + load images into cluster (kind example):
   # build images locally
   docker build -t medical-backend:latest -f MEDICAL_APPOINTMENT_SYSTEM_BACKEND/Dockerfile MEDICAL_APPOINTMENT_SYSTEM_BACKEND
   docker build -t medical-frontend:latest -f MEDICAL_APPOINTMENT_SYSTEM_FRONTEND/Dockerfile MEDICAL_APPOINTMENT_SYSTEM_FRONTEND
   # load into kind
   kind load docker-image medical-backend:latest
   kind load docker-image medical-frontend:latest

5. Apply manifests:
   kubectl apply -f k8s/backend-deployment.yaml
   kubectl apply -f k8s/frontend-deployment.yaml
   kubectl apply -f k8s/ingress.yaml   # if you have an ingress controller

Notes:
- Replace `<dockerhub-username>` in manifests with your registry images if you're pushing images.
- The backend deployment expects an Actuator health endpoint at `/actuator/health` for probes — enable Spring Boot Actuator if you want readiness/liveness probes to succeed.
