# K8s Ingress Practice

## What this project does
Demonstrates Kubernetes Ingress routing traffic to 3 different microservices based on URL path.

## Prerequisites
A running Kubernetes cluster (used Killercoda playground)

## Step 1 - Install Nginx Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/baremetal/deploy.yaml

## Step 2 - Wait for controller to be ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

## Step 3 - Apply all files
kubectl apply -f store-deployment.yaml -f cart-deployment.yaml -f orders-deployment.yaml -f store-service.yaml -f cart-service.yaml -f orders-service.yaml -f ingress.yaml

## Step 4 - Get nodeport
kubectl get svc -n ingress-nginx

## Step 5 - Test routing
curl http://<ADDRESS>:<NODEPORT>/store
curl http://<ADDRESS>:<NODEPORT>/cart
curl http://<ADDRESS>:<NODEPORT>/orders