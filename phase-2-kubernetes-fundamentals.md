# Phase 2: Kubernetes Fundamentals

**Duration:** Week 2-4
**Goal:** Master core Kubernetes concepts and desired-state architecture

## Overview

This phase covers the fundamental building blocks of Kubernetes. Understanding these concepts is essential before moving to operators and custom controllers.

## Learning Path (In Order)

### 1. Pods, Deployments, Services (3-4 days)

#### Pods - The Basic Unit

A Pod is the smallest deployable unit in Kubernetes.

```yaml
# simple-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: myapp
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
```

```bash
# Create and manage pods
kubectl apply -f simple-pod.yaml
kubectl get pods
kubectl describe pod my-pod
kubectl logs my-pod
kubectl exec -it my-pod -- /bin/bash
kubectl delete pod my-pod
```

#### Deployments - Managing Pods at Scale

Deployments provide declarative updates and scaling.

```yaml
# nginx-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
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

```bash
# Deploy and manage
kubectl apply -f nginx-deployment.yaml
kubectl get deployments
kubectl get pods -l app=nginx

# Scale
kubectl scale deployment nginx-deployment --replicas=5

# Update image (rolling update)
kubectl set image deployment/nginx-deployment nginx=nginx:1.22

# Check rollout status
kubectl rollout status deployment/nginx-deployment

# Rollback
kubectl rollout undo deployment/nginx-deployment

# View history
kubectl rollout history deployment/nginx-deployment
```

#### Services - Network Access

Services provide stable networking to pods.

```yaml
# nginx-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  type: ClusterIP  # or NodePort, LoadBalancer
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

Service Types:
- **ClusterIP:** Internal only (default)
- **NodePort:** Exposes on each node's IP
- **LoadBalancer:** Cloud provider load balancer
- **ExternalName:** DNS CNAME record

```bash
# Create service
kubectl apply -f nginx-service.yaml

# View services
kubectl get services

# Test connectivity (from another pod)
kubectl run curl-test --image=curlimages/curl -i --rm -- curl http://nginx-service

# For NodePort access (minikube)
minikube service nginx-service
```

#### Practice Exercise: Deploy PHP Application

```yaml
# php-app-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: php-app
  template:
    metadata:
      labels:
        app: php-app
    spec:
      containers:
      - name: php
        image: php:7.3-apache
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: php-app-service
spec:
  selector:
    app: php-app
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
```

### 2. ConfigMaps & Secrets (2 days)

#### ConfigMaps - Configuration Data

```yaml
# app-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_host: "mysql.default.svc.cluster.local"
  database_port: "3306"
  app_env: "production"
  app.properties: |
    key1=value1
    key2=value2
```

Using ConfigMap in Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
spec:
  containers:
  - name: app
    image: myapp:latest
    env:
    # Single env var from ConfigMap
    - name: DATABASE_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: database_host
    # All keys as env vars
    envFrom:
    - configMapRef:
        name: app-config
    # Mount as volume
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
  volumes:
  - name: config-volume
    configMap:
      name: app-config
```

```bash
# Create from literal
kubectl create configmap my-config --from-literal=key1=value1 --from-literal=key2=value2

# Create from file
kubectl create configmap app-config --from-file=config.properties

# View
kubectl get configmaps
kubectl describe configmap app-config
```

#### Secrets - Sensitive Data

```yaml
# db-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  # Base64 encoded values
  username: YWRtaW4=        # admin
  password: cGFzc3dvcmQ=    # password
```

```bash
# Create secret from literal
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=secretpass

# Create from file
kubectl create secret generic ssh-key --from-file=~/.ssh/id_rsa

# View (values are hidden)
kubectl get secrets
kubectl describe secret db-secret

# Decode (for debugging only!)
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d
```

Using Secrets:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: db-app
spec:
  containers:
  - name: app
    image: myapp:latest
    env:
    - name: DB_USERNAME
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: username
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
```

### 3. Namespaces (1 day)

Namespaces provide resource isolation.

```bash
# Create namespace
kubectl create namespace development
kubectl create namespace production

# View namespaces
kubectl get namespaces

# Create resource in namespace
kubectl apply -f deployment.yaml -n development

# Set default namespace
kubectl config set-context --current --namespace=development

# View resources in namespace
kubectl get all -n production

# Delete namespace (deletes all resources in it!)
kubectl delete namespace development
```

```yaml
# namespace.yaml with resource quota
apiVersion: v1
kind: Namespace
metadata:
  name: team-a
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-a-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "4"
    requests.memory: "8Gi"
    pods: "10"
```

### 4. Desired State & Controllers (3-4 days)

**This is crucial for understanding Operators!**

#### The Reconciliation Loop

Kubernetes continuously works to match actual state to desired state.

```
┌─────────────────────────────────────────┐
│  Desired State (YAML manifest)          │
│  replicas: 3                            │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  Controller watches for changes         │
│  - Observes actual state                │
│  - Compares to desired state            │
│  - Takes action if different            │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  Actual State                           │
│  Running pods: 3                        │
└─────────────────────────────────────────┘
```

#### How Controllers Work

1. **Watch:** Monitor resources for changes
2. **Compare:** Desired vs actual state
3. **Act:** Make changes to align states
4. **Repeat:** Continuously reconcile

Example: Deployment Controller

```bash
# Create deployment with 3 replicas
kubectl create deployment test --image=nginx --replicas=3

# Kubernetes creates 3 pods

# Delete one pod manually
kubectl delete pod <pod-name>

# Controller notices: actual (2) != desired (3)
# Controller creates a new pod automatically

# Watch this in action
kubectl get pods -w
```

#### Understanding ReplicaSets

Deployments create ReplicaSets, which create Pods.

```bash
# View the relationship
kubectl get deployments
kubectl get replicasets
kubectl get pods

# See the ownership
kubectl describe pod <pod-name> | grep "Controlled By"
```

#### Practice: Observe Self-Healing

```bash
# Create deployment
kubectl create deployment self-heal --image=nginx --replicas=3

# Watch pods
kubectl get pods -w

# In another terminal, delete a pod
kubectl delete pod <pod-name>

# Observe: New pod automatically created
```

### 5. Helm & Helm Charts (3-4 days)

Helm is the package manager for Kubernetes. Think of it like Composer for PHP, but for K8s manifests.

#### What is Helm?

- **Package Manager:** Install complex applications easily
- **Templating Engine:** Reusable, parameterized manifests
- **Release Management:** Version and rollback deployments

#### Installing Helm

```bash
# Install
brew install helm

# Verify
helm version

# Add repositories
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add stable https://charts.helm.sh/stable
helm repo update

# Search for charts
helm search repo postgresql
helm search hub wordpress
```

#### Using Helm Charts

```bash
# Install PostgreSQL
helm install my-postgres bitnami/postgresql

# View releases
helm list

# Get connection info
helm status my-postgres

# Upgrade with custom values
helm upgrade my-postgres bitnami/postgresql --set postgresqlPassword=newsecret

# Rollback
helm rollback my-postgres 1

# Uninstall
helm uninstall my-postgres
```

#### Custom Values

```yaml
# custom-values.yaml
replicaCount: 3
image:
  repository: nginx
  tag: "1.21"
service:
  type: LoadBalancer
  port: 80
resources:
  limits:
    cpu: 100m
    memory: 128Mi
```

```bash
# Install with custom values
helm install my-release stable/nginx -f custom-values.yaml

# Or override specific values
helm install my-release stable/nginx --set replicaCount=5
```

#### Creating Your First Chart

```bash
# Create chart scaffold
helm create mychart

# Directory structure:
# mychart/
#   Chart.yaml          # Chart metadata
#   values.yaml         # Default values
#   templates/          # K8s manifest templates
#     deployment.yaml
#     service.yaml
#     ingress.yaml
#   charts/             # Dependent charts

# Edit values.yaml
# Edit templates as needed

# Test template rendering
helm template mychart

# Install your chart
helm install my-release ./mychart

# Package chart
helm package mychart
```

#### Chart Template Example

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "mychart.fullname" . }}
  labels:
    {{- include "mychart.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "mychart.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "mychart.selectorLabels" . | nindent 8 }}
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        ports:
        - containerPort: {{ .Values.service.port }}
```

#### Practice: Install Real Application

```bash
# Install WordPress with MySQL
helm install my-blog bitnami/wordpress \
  --set wordpressUsername=admin \
  --set wordpressPassword=password \
  --set mariadb.auth.rootPassword=secretpass

# Get access URL (minikube)
export SERVICE_IP=$(minikube service my-blog-wordpress --url)
echo "WordPress URL: $SERVICE_IP"

# Clean up
helm uninstall my-blog
```

## Comprehensive Practice Project

Deploy a complete PHP application stack:

```bash
# 1. Create namespace
kubectl create namespace php-stack

# 2. Install MySQL
helm install mysql bitnami/mysql \
  --namespace php-stack \
  --set auth.rootPassword=root \
  --set auth.database=myapp

# 3. Create PHP app deployment
# Create php-app.yaml with ConfigMap, Secret, Deployment, Service

# 4. Deploy
kubectl apply -f php-app.yaml -n php-stack

# 5. Verify
kubectl get all -n php-stack
```

## Key Concepts Summary

- **Pod:** Smallest unit, one or more containers
- **Deployment:** Manages ReplicaSets and Pods, handles updates
- **Service:** Stable networking endpoint
- **ConfigMap:** Non-sensitive configuration
- **Secret:** Sensitive data (passwords, tokens)
- **Namespace:** Resource isolation
- **Controller:** Reconciliation loop (desired vs actual state)
- **Helm:** Package manager and templating engine

## Learning Checklist

- [ ] Create and manage pods
- [ ] Create deployments and scale them
- [ ] Expose services (ClusterIP, NodePort)
- [ ] Use ConfigMaps for configuration
- [ ] Use Secrets for sensitive data
- [ ] Work with namespaces
- [ ] Understand the reconciliation loop
- [ ] Observe self-healing behavior
- [ ] Install Helm charts
- [ ] Create a custom Helm chart
- [ ] Deploy a complete application stack

## Next Steps

**Ready for [Phase 3: Golang Essentials](phase-3-golang-essentials.md)?**

## Resources

- Official Kubernetes Concepts: https://kubernetes.io/docs/concepts/
- Interactive Tutorial: https://kubernetes.io/docs/tutorials/kubernetes-basics/
- Helm Documentation: https://helm.sh/docs/
- Practice: https://www.katacoda.com/courses/kubernetes
