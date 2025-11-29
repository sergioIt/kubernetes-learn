# Phase 1: Local Kubernetes Environment

**Duration:** Week 1-2
**Goal:** Set up local Kubernetes development environment

## Overview

Before learning Kubernetes concepts, you need a local environment to experiment with. This phase covers different local Kubernetes distributions and essential tools.

## Kubernetes Distributions Comparison

### Recommended Learning Path
1. **Start with:** Minikube (easiest, best documentation)
2. **Then try:** k3s (production-like, lightweight)

### Distribution Details

| Distribution | Pros | Cons | Best For |
|-------------|------|------|----------|
| **minikube** | Easy setup, full K8s features, good docs | VM overhead | Learning, development |
| **k3s** | Lightweight, production-ready, fast | Less documentation | Learning + production |
| **k0s** | Modular, flexible | Newer, smaller community | Advanced users |
| **microk8s** | Snap-based, easy on Ubuntu | Ubuntu-focused | Ubuntu users |
| **kind** | Runs in Docker, fast | Limited features | Testing, CI/CD |

**Note:** Skip kubesolo - it's outdated.

## Installation Steps

### 1. Install Minikube (MacOS)

```bash
# Download and install minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64
sudo install minikube-darwin-amd64 /usr/local/bin/minikube

# Verify installation
minikube version

# Start minikube
minikube start

# Check status
minikube status

# Open Kubernetes dashboard
minikube dashboard
```

### 2. Install Essential Tools

```bash
# kubectl - Kubernetes command-line tool
brew install kubectl

# Verify
kubectl version --client

# helm - Package manager for Kubernetes
brew install helm

# Verify
helm version

# k9s - Terminal UI for Kubernetes (highly recommended!)
brew install k9s

# kubectx/kubens - Context and namespace switching
brew install kubectx

# Optional but useful
brew install derailed/k9s/k9s  # Alternative installation
brew install stern              # Multi-pod log tailing
```

### 3. Install k3s (Optional - for later)

```bash
# Install k3s
curl -sfL https://get.k3s.io | sh -

# Check status
sudo k3s kubectl get nodes

# Get kubeconfig
sudo cat /etc/rancher/k3s/k3s.yaml > ~/.kube/k3s-config

# Use with kubectl
export KUBECONFIG=~/.kube/k3s-config
kubectl get nodes
```

## First Steps with Kubernetes

### 1. Verify Your Cluster

```bash
# Start minikube if not running
minikube start

# Check cluster info
kubectl cluster-info

# View nodes
kubectl get nodes

# View all resources
kubectl get all --all-namespaces
```

### 2. Deploy Your First Application

```bash
# Create a simple nginx deployment
kubectl create deployment nginx --image=nginx

# Expose it as a service
kubectl expose deployment nginx --port=80 --type=NodePort

# View the deployment
kubectl get deployments

# View the pods
kubectl get pods

# View the service
kubectl get services

# Access the service (minikube)
minikube service nginx
```

### 3. Explore with k9s

```bash
# Launch k9s
k9s

# Inside k9s:
# - Press '0' to show all namespaces
# - Press ':deployments' to view deployments
# - Press ':pods' to view pods
# - Press ':services' to view services
# - Press '?' for help
# - Press 'ctrl+c' to exit
```

## Understanding Your Environment

### Kubeconfig

```bash
# View current context
kubectl config current-context

# View all contexts
kubectl config get-contexts

# Switch context (when you have multiple clusters)
kubectl config use-context minikube

# View full config
kubectl config view
```

### Namespaces

```bash
# List all namespaces
kubectl get namespaces

# Create a namespace for learning
kubectl create namespace learning

# Set default namespace
kubectl config set-context --current --namespace=learning

# View resources in specific namespace
kubectl get all -n kube-system
```

## Practice Exercises

### Exercise 1: Deploy a Simple App

```bash
# Create a deployment
kubectl create deployment hello-app --image=gcr.io/google-samples/hello-app:1.0

# Scale it
kubectl scale deployment hello-app --replicas=3

# Check status
kubectl get pods

# View logs
kubectl logs -l app=hello-app

# Delete it
kubectl delete deployment hello-app
```

### Exercise 2: Use Declarative Configuration

Create a file `my-first-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-nginx
  labels:
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
```

Apply it:

```bash
# Apply the configuration
kubectl apply -f my-first-deployment.yaml

# Check it
kubectl get deployments
kubectl get pods

# Update replicas in the file (change to 3)
# Then apply again
kubectl apply -f my-first-deployment.yaml

# Clean up
kubectl delete -f my-first-deployment.yaml
```

## Common Commands Reference

```bash
# Cluster Management
minikube start                    # Start cluster
minikube stop                     # Stop cluster
minikube delete                   # Delete cluster
minikube status                   # Check status

# Resource Management
kubectl get <resource>            # List resources
kubectl describe <resource> <name> # Detailed info
kubectl delete <resource> <name>  # Delete resource
kubectl apply -f <file>           # Apply config
kubectl logs <pod-name>           # View logs
kubectl exec -it <pod> -- /bin/sh # Shell into pod

# Common Resources
kubectl get nodes                 # List nodes
kubectl get pods                  # List pods
kubectl get deployments           # List deployments
kubectl get services              # List services
kubectl get all                   # List all resources
```

## Troubleshooting

### Minikube Won't Start

```bash
# Delete and restart
minikube delete
minikube start

# Use different driver
minikube start --driver=docker
minikube start --driver=virtualbox

# Check logs
minikube logs
```

### kubectl Command Not Found

```bash
# Use minikube's kubectl
minikube kubectl -- get pods

# Or create alias
alias kubectl="minikube kubectl --"
```

## Next Steps

- [ ] Install minikube and kubectl
- [ ] Start your first cluster
- [ ] Deploy nginx example
- [ ] Explore with k9s
- [ ] Complete both practice exercises
- [ ] Read kubectl cheat sheet: https://kubernetes.io/docs/reference/kubectl/cheatsheet/

**Ready for [Phase 2: Kubernetes Fundamentals](phase-2-kubernetes-fundamentals.md)?**

## Additional Resources

- Official Minikube Docs: https://minikube.sigs.k8s.io/docs/
- kubectl Cheat Sheet: https://kubernetes.io/docs/reference/kubectl/cheatsheet/
- k9s Documentation: https://k9scli.io/
- Interactive Tutorial: https://kubernetes.io/docs/tutorials/kubernetes-basics/
