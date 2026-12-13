Here are detailed, interview-ready **Azure Kubernetes Service (AKS) notes in GitHub Markdown (**`.md`**) format**. The notes cover architecture, cluster setup, networking, deployments, storage, autoscaling, monitoring, upgrades, security, practical commands, and interview questions.

# Azure Kubernetes Service (AKS) – Complete Notes

## 1. Kubernetes Fundamentals

### What is Kubernetes?

Kubernetes is an open-source container orchestration platform used to deploy, manage, scale, and monitor containerized applications.

It automates:

- Container deployment
- Container scheduling
- Application scaling
- Load balancing
- Self-healing
- Rolling updates
- Rollbacks
- Service discovery
- Storage orchestration

### Why Do We Need Kubernetes?

Suppose an application runs inside Docker containers. In a production environment, we may need multiple containers across multiple servers.

Managing containers manually becomes difficult.

Kubernetes solves this by:

- Automatically scheduling containers across worker nodes.
- Restarting failed containers.
- Scaling applications based on demand.
- Distributing traffic across application instances.
- Maintaining the desired number of replicas.

### Kubernetes Architecture

Kubernetes architecture consists of two major components:

1. Control Plane
2. Worker Nodes

#### Control Plane Components

| Component                | Description                                               |
| ------------------------ | --------------------------------------------------------- |
| API Server               | Entry point for all Kubernetes operations.                |
| etcd                     | Distributed key-value database that stores cluster state. |
| Scheduler                | Assigns Pods to suitable worker nodes.                    |
| Controller Manager       | Runs controllers to maintain the desired cluster state.   |
| Cloud Controller Manager | Integrates Kubernetes with cloud-provider resources.      |

#### Worker Node Components

| Component         | Description                                                      |
| ----------------- | ---------------------------------------------------------------- |
| Kubelet           | Ensures containers described in Pod specifications are running.  |
| Container Runtime | Runs containers, such as containerd.                             |
| Kube-proxy        | Implements Kubernetes Service networking rules where applicable. |
| Pods              | Smallest deployable Kubernetes units.                            |

### Important Kubernetes Objects

- Pod
- Deployment
- ReplicaSet
- StatefulSet
- DaemonSet
- Service
- ConfigMap
- Secret
- Namespace
- Ingress
- PersistentVolume
- PersistentVolumeClaim
- Job
- CronJob

### Desired State and Reconciliation

Kubernetes follows a declarative model.

We define the desired state in YAML files, and Kubernetes continuously works to maintain that state.

Example:

```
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
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Here, Kubernetes attempts to maintain three running replicas.

---

## 2. AKS Architecture

### What is Azure Kubernetes Service?

Azure Kubernetes Service (AKS) is a managed Kubernetes service provided by Microsoft Azure.

It simplifies Kubernetes cluster deployment and management by providing Azure-managed control-plane capabilities.

### Why Use AKS?

- Managed Kubernetes control plane.
- Integration with Azure Container Registry.
- Azure networking integration.
- Microsoft Entra ID integration.
- Azure Monitor integration.
- Automatic scaling capabilities.
- Managed upgrades and maintenance options.
- Integration with Azure Key Vault and workload identity.

### AKS Architecture

AKS architecture contains:

1. Azure-managed control plane.
2. Worker node pools.
3. Kubernetes workloads.
4. Azure networking.
5. Container registry.
6. Storage services.
7. Monitoring and security integrations.

### AKS Control Plane

The AKS control plane includes Kubernetes components such as:

- API Server
- Scheduler
- Controller Manager
- etcd

Microsoft manages the control plane for a standard AKS cluster.

The customer manages worker node pools, applications, Kubernetes configurations, and cluster-level operational settings.

### AKS Worker Nodes

Worker nodes are Azure virtual machines that run application workloads.

Each node contains:

- Kubelet
- Container runtime
- Kubernetes networking components
- Application Pods

### AKS Architecture Flow

1. Developer pushes code to GitHub.
2. CI pipeline builds the application.
3. Docker image is created.
4. Image is pushed to Azure Container Registry.
5. CD pipeline deploys Kubernetes manifests or Helm charts.
6. AKS pulls the container image from ACR.
7. Pods are scheduled on worker nodes.
8. Services expose applications.
9. Ingress manages external HTTP/HTTPS traffic.
10. Azure Monitor collects metrics and logs.

---

## 3. AKS Cluster Creation

### Prerequisites

Before creating an AKS cluster, we generally need:

- Azure subscription.
- Resource group.
- Azure CLI.
- Required Azure permissions.
- Virtual network and subnet, if using custom networking.
- Azure Container Registry, if deploying private images.

### Login to Azure

```
az login
```

List subscriptions:

```
az account list --output table
```

Set the subscription:

```
az account set --subscription "<SUBSCRIPTION_ID>"
```

### Create Resource Group

```
az group create \
  --name rg-aks-dev \
  --location centralindia
```

### Create AKS Cluster

```
az aks create \
  --resource-group rg-aks-dev \
  --name aks-dev-cluster \
  --node-count 2 \
  --node-vm-size Standard_D2s_v5 \
  --enable-managed-identity \
  --generate-ssh-keys
```

This command creates an AKS cluster with:

- Managed identity.
- Two worker nodes.
- Selected VM size.
- SSH key configuration.

### Get AKS Credentials

```
az aks get-credentials \
  --resource-group rg-aks-dev \
  --name aks-dev-cluster
```

This command updates the local kubeconfig file so kubectl can communicate with the cluster.

### Verify Cluster

```
kubectl cluster-info
kubectl get nodes
kubectl get pods --all-namespaces
```

### Delete AKS Cluster

```
az aks delete \
  --resource-group rg-aks-dev \
  --name aks-dev-cluster \
  --yes
```

**Interview Point:** AKS manages the Kubernetes control plane, but customers remain responsible for application workloads, node pool configuration, access management, and many cluster operational tasks.

---

## 4. Node Pools

### What is a Node Pool?

A node pool is a group of worker nodes with the same configuration inside an AKS cluster.

Each node pool can have its own:

- VM size.
- Operating system.
- Node count.
- Autoscaling configuration.
- Labels.
- Taints.
- Availability zone configuration.

### Why Use Node Pools?

Different applications have different resource requirements.

For example:

| Workload                   | Node Pool                  |
| -------------------------- | -------------------------- |
| System components          | System node pool           |
| Frontend applications      | User node pool             |
| Backend services           | User node pool             |
| Batch processing           | Specialized user node pool |
| Memory-intensive workloads | High-memory node pool      |

### List Node Pools

```
az aks nodepool list \
  --resource-group rg-aks-dev \
  --cluster-name aks-dev-cluster \
  --output table
```

### Add a Node Pool

```
az aks nodepool add \
  --resource-group rg-aks-dev \
  --cluster-name aks-dev-cluster \
  --name userpool \
  --node-count 2 \
  --node-vm-size Standard_D4s_v5
```

### Scale a Node Pool

```
az aks nodepool scale \
  --resource-group rg-aks-dev \
  --cluster-name aks-dev-cluster \
  --name userpool \
  --node-count 3
```

### Delete a Node Pool

```
az aks nodepool delete \
  --resource-group rg-aks-dev \
  --cluster-name aks-dev-cluster \
  --name userpool
```

---

## 5. System and User Node Pools

AKS supports two main node pool modes.

### System Node Pool

A system node pool is intended primarily for critical Kubernetes system Pods.

Examples:

- CoreDNS
- Metrics Server
- Other cluster-level components

Characteristics:

- Must contain at least one node.
- Uses the system node pool mode.
- Should have sufficient resources for cluster components.
- Production clusters should use appropriate redundancy and availability settings.

### User Node Pool

A user node pool is intended for application workloads.

Examples:

- Java applications.
- Python applications.
- Microservices.
- Background workers.
- Batch workloads.

### Comparison

| Feature           | System Node Pool              | User Node Pool                                    |
| ----------------- | ----------------------------- | ------------------------------------------------- |
| Primary purpose   | System workloads              | Application workloads                             |
| Typical workloads | CoreDNS and system components | Business applications                             |
| Required          | At least one system pool      | Optional, but recommended for workload separation |
| Scaling           | Supported                     | Supported                                         |
| Multiple pools    | Supported                     | Supported                                         |

### Best Practices

- Separate system and application workloads.
- Use multiple nodes for production availability.
- Use labels and taints to control workload placement.
- Select VM sizes based on workload requirements.
- Enable autoscaling where appropriate.

---

## 6. Pods and Deployments

### What is a Pod?

A Pod is the smallest deployable unit in Kubernetes.

A Pod can contain one or more containers that share:

- Network namespace.
- IP address.
- Port space.
- Mounted storage volumes.

In most microservice deployments, one main application container runs inside each Pod.

### What is a Deployment?

A Deployment manages stateless application Pods using ReplicaSets.

It provides:

- Replica management.
- Rolling updates.
- Rollback.
- Self-healing through replacement Pods.
- Declarative application updates.

### Create Deployment YAML

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-app
  namespace: dev
spec:
  replicas: 3
  selector:
    matchLabels:
      app: java-app
  template:
    metadata:
      labels:
        app: java-app
    spec:
      containers:
        - name: java-app
          image: myacr.azurecr.io/java-app:v1
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
```

### Deploy Application

```
kubectl apply -f deployment.yaml
```

### List Deployments

```
kubectl get deployments
```

### List Pods

```
kubectl get pods
```

### Describe Pod

```
kubectl describe pod <POD_NAME>
```

### View Pod Logs

```
kubectl logs <POD_NAME>
```

For multiple containers:

```
kubectl logs <POD_NAME> -c <CONTAINER_NAME>
```

### Execute Commands Inside a Pod

```
kubectl exec -it <POD_NAME> -- /bin/sh
```

### Delete Deployment

```
kubectl delete deployment java-app
```

---

## 7. Kubernetes Services

### What is a Service?

A Kubernetes Service provides a stable network endpoint for accessing a group of Pods.

Pods are temporary and their IP addresses can change. A Service provides a stable way to communicate with application Pods.

### Types of Services

#### ClusterIP

- Default Service type.
- Exposes application inside the cluster.
- Used for internal microservice communication.

```
apiVersion: v1
kind: Service
metadata:
  name: java-service
spec:
  type: ClusterIP
  selector:
    app: java-app
  ports:
    - port: 80
      targetPort: 8080
```

#### NodePort

- Exposes an application on a port on each node.
- Commonly uses the Kubernetes NodePort range of 30000–32767.
- Usually not the preferred production application entry point.

```
apiVersion: v1
kind: Service
metadata:
  name: java-nodeport
spec:
  type: NodePort
  selector:
    app: java-app
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
```

#### LoadBalancer

- Provisions or integrates with an external load balancer.
- In AKS, typically integrates with Azure Load Balancer.
- Provides an external IP address when configured for public exposure.

```
apiVersion: v1
kind: Service
metadata:
  name: java-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: java-app
  ports:
    - port: 80
      targetPort: 8080
```

### Service Comparison

| Service      | Accessibility                                    | Common Use                    |
| ------------ | ------------------------------------------------ | ----------------------------- |
| ClusterIP    | Internal cluster                                 | Microservice communication    |
| NodePort     | Through node IP and port                         | Testing or special networking |
| LoadBalancer | External or internal, depending on configuration | Application exposure          |

---

## 8. ConfigMaps

### What is a ConfigMap?

A ConfigMap stores non-sensitive application configuration separately from container images.

Examples:

- Application environment.
- Database hostname.
- Application port.
- Feature flags.
- Configuration files.

### Create ConfigMap

```
kubectl create configmap app-config \
  --from-literal=APP_ENV=dev \
  --from-literal=APP_PORT=8080
```

### ConfigMap YAML

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "dev"
  APP_PORT: "8080"
  LOG_LEVEL: "INFO"
```

### Use ConfigMap in Deployment

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: java-app
  template:
    metadata:
      labels:
        app: java-app
    spec:
      containers:
        - name: java-app
          image: nginx:latest
          envFrom:
            - configMapRef:
                name: app-config
```

### ConfigMap Commands

```
kubectl get configmaps
kubectl describe configmap app-config
kubectl edit configmap app-config
kubectl delete configmap app-config
```

**Important:** ConfigMap values injected as environment variables do not automatically update inside existing containers. A Pod restart or rollout may be required.

---

## 9. Secrets

### What is a Kubernetes Secret?

A Secret stores sensitive configuration such as:

- Database passwords.
- API tokens.
- Application credentials.
- TLS certificates.

Kubernetes Secrets are base64-encoded in their standard serialized representation. Base64 encoding is not encryption.

### Create Secret

```
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password='StrongPassword123'
```

### Secret YAML

```
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: YWRtaW4=
  password: cGFzc3dvcmQ=
```

### Use Secret in Deployment

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: java-app
  template:
    metadata:
      labels:
        app: java-app
    spec:
      containers:
        - name: java-app
          image: nginx:latest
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

### Secret Commands

```
kubectl get secrets
kubectl describe secret db-secret
kubectl get secret db-secret -o yaml
kubectl delete secret db-secret
```

### AKS Secret Management Best Practices

- Avoid storing plain-text secrets in Git.
- Enable Kubernetes secret encryption at rest where supported and configured.
- Restrict Secret access through RBAC.
- Use Azure Key Vault for centralized secret management.
- Consider the Azure Key Vault Secrets Store CSI Driver.
- Use workload identity where applications need to access Azure services.

---

## 10. Namespaces

### What is a Namespace?

A Namespace provides logical separation of Kubernetes resources inside a cluster.

Namespaces help organize workloads across teams and environments.

Example:

- dev
- test
- uat
- staging
- production
- monitoring

### Create Namespace

```
kubectl create namespace dev
```

### Namespace YAML

```
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```

### Deploy Application in Namespace

```
kubectl apply -f deployment.yaml -n dev
```

### List Namespaces

```
kubectl get namespaces
```

### List Pods in a Namespace

```
kubectl get pods -n dev
```

### Set Default Namespace

```
kubectl config set-context --current --namespace=dev
```

### Delete Namespace

```
kubectl delete namespace dev
```

**Important:** Namespaces provide logical isolation, not complete security isolation. Use RBAC and network policies to enforce access and traffic restrictions.

---

## 11. Ingress Controllers

### What is Ingress?

Ingress is a Kubernetes API resource that defines HTTP and HTTPS routing rules for accessing Services inside a cluster.

It supports:

- Host-based routing.
- Path-based routing.
- TLS termination, depending on the controller.
- Routing traffic to multiple applications.

### What is an Ingress Controller?

An Ingress resource contains routing rules. An Ingress Controller implements those rules.

Examples include:

- NGINX Ingress Controller.
- Azure Application Gateway for Containers.
- Other supported Kubernetes ingress implementations.

The controller must be installed and configured for Ingress resources to work.

### Ingress YAML Example

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: java-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: java-service
                port:
                  number: 80
```

### Path-Based Routing

Example:

| URL                      | Backend          |
| ------------------------ | ---------------- |
| app.example.com/frontend | Frontend Service |
| app.example.com/backend  | Backend Service  |
| app.example.com/api      | API Service      |

### Ingress vs LoadBalancer

| Feature         | Ingress                                   | LoadBalancer Service                           |
| --------------- | ----------------------------------------- | ---------------------------------------------- |
| Layer           | Usually HTTP/HTTPS Layer 7                | Typically Layer 4                              |
| Host routing    | Supported                                 | Not inherently provided                        |
| Path routing    | Supported                                 | Not inherently provided                        |
| TLS termination | Supported by controller                   | Depends on load-balancer architecture          |
| External IP     | Usually through controller infrastructure | Directly provisions/integrates a load balancer |

**AKS Note:** The older Azure Application Gateway Ingress Controller and other ingress implementations have distinct lifecycle and support considerations. Check the current Microsoft AKS documentation before choosing an implementation for a new cluster.

---

## 12. Azure Container Registry (ACR)

### What is ACR?

Azure Container Registry is a managed private container registry used to store and manage container images and related artifacts.

It integrates with AKS to provide container images for Kubernetes workloads.

### Typical CI/CD Flow

1. Developer pushes code to GitHub.
2. CI pipeline builds the application.
3. Docker image is created.
4. Image is tagged.
5. Image is pushed to ACR.
6. AKS pulls the image.
7. Kubernetes deploys the application.

### Create ACR

```
az acr create \
  --resource-group rg-aks-dev \
  --name myaksregistry123 \
  --sku Basic
```

The registry name must be globally unique and follow Azure naming rules.

### Login to ACR

```
az acr login --name myaksregistry123
```

### Build Image in ACR

```
az acr build \
  --registry myaksregistry123 \
  --image java-app:v1 .
```

### List Images

```
az acr repository list \
  --name myaksregistry123 \
  --output table
```

### Attach ACR to AKS

```
az aks update \
  --resource-group rg-aks-dev \
  --name aks-dev-cluster \
  --attach-acr myaksregistry123
```

This configures the AKS cluster's managed identity with the required image-pull permissions, subject to the supported identity and registry configuration.

### Deploy Image from ACR

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: java-app
  template:
    metadata:
      labels:
        app: java-app
    spec:
      containers:
        - name: java-app
          image: myaksregistry123.azurecr.io/java-app:v1
          ports:
            - containerPort: 8080
```

### Common ACR Troubleshooting

If a Pod shows `ImagePullBackOff`:

```
kubectl describe pod <POD_NAME>
```

Check:

- Image name.
- Image tag.
- Registry URL.
- ACR pull permissions.
- Managed identity configuration.
- Network access to the registry.

---

## 13. AKS Networking

### What is AKS Networking?

AKS networking allows communication between:

- Pods.
- Services.
- Worker nodes.
- External clients.
- Azure resources.
- Other networks.

### Main AKS Networking Components

- Virtual Network (VNet).
- Subnets.
- Pod IP addresses.
- Service IP addresses.
- Azure Load Balancer.
- Network Security Groups (NSGs).
- Network policies.
- DNS.
- Ingress controllers.

### AKS Networking Models

Common networking choices include:

1. Azure CNI.
2. Azure CNI Overlay.
3. Kubenet, where supported for existing or applicable cluster configurations.

### Azure CNI

Azure CNI integrates Kubernetes networking with Azure Virtual Network networking.

In traditional Azure CNI configurations, Pod IP addresses are allocated from a VNet subnet.

Advantages:

- Direct connectivity with Azure networking.
- Integration with VNet routing.
- Network security controls through Azure networking.
- Suitable for workloads requiring direct VNet connectivity.

### Azure CNI Overlay

Azure CNI Overlay uses a separate Pod CIDR for Pods while nodes receive IP addresses from the VNet subnet.

Advantages:

- Conserves VNet IP address space.
- Supports larger Pod address spaces.
- Simplifies IP planning for many clusters.

### Networking Comparison

| Feature             | Traditional Azure CNI    | Azure CNI Overlay        |
| ------------------- | ------------------------ | ------------------------ |
| Pod IP source       | VNet subnet              | Separate Pod CIDR        |
| VNet IP consumption | Higher                   | Lower                    |
| Pod addressing      | VNet-integrated          | Overlay network          |
| Main benefit        | Direct VNet connectivity | Efficient IP utilization |

### Check Node and Pod IPs

```
kubectl get nodes -o wide
kubectl get pods -o wide
kubectl get services -A
```

### Check AKS Network Profile

```
az aks show \
  --resource-group rg-aks-dev \
  --name aks-dev-cluster \
  --query networkProfile
```

### Network Troubleshooting

Common issues:

- Pod cannot communicate with another Pod.
- Service is not reachable.
- DNS resolution fails.
- External traffic cannot reach the application.
- Pod IP address allocation fails.
- NSG rules block traffic.
- Subnet IP addresses are exhausted.

Useful commands:

```
kubectl get pods -o wide
kubectl get svc -A
kubectl get endpoints
kubectl get networkpolicies -A
kubectl describe pod <POD_NAME>
kubectl logs <POD_NAME>
```

---

## 14. kubectl Commands

`kubectl` is the Kubernetes command-line tool used to interact with a Kubernetes cluster.

### Cluster Information

```
kubectl cluster-info
kubectl get nodes
kubectl get nodes -o wide
kubectl version
```

### Pod Commands

```
kubectl get pods
kubectl get pods -A
kubectl get pods -o wide
kubectl describe pod <POD_NAME>
kubectl logs <POD_NAME>
kubectl logs -f <POD_NAME>
kubectl exec -it <POD_NAME> -- /bin/sh
kubectl delete pod <POD_NAME>
```

### Deployment Commands

```
kubectl get deployments
kubectl describe deployment <DEPLOYMENT_NAME>
kubectl apply -f deployment.yaml
kubectl delete -f deployment.yaml
kubectl scale deployment java-app --replicas=5
kubectl rollout status deployment/java-app
kubectl rollout history deployment/java-app
kubectl rollout undo deployment/java-app
```

### Service Commands

```
kubectl get services
kubectl describe service java-service
kubectl get endpoints
kubectl get endpointslices
```

### Namespace Commands

```
kubectl get namespaces
kubectl create namespace dev
kubectl get all -n dev
kubectl delete namespace dev
```

### ConfigMap and Secret Commands

```
kubectl get configmaps
kubectl describe configmap app-config

kubectl get secrets
kubectl describe secret db-secret
```

### YAML Validation and Debugging

```
kubectl apply --dry-run=client -f deployment.yaml
kubectl diff -f deployment.yaml
kubectl get deployment java-app -o yaml
kubectl describe pod <POD_NAME>
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Context Commands

```
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <CONTEXT_NAME>
kubectl config view
```

---

## 15. Helm Charts

### What is Helm?

Helm is a package manager for Kubernetes.

It simplifies application deployment and management by packaging Kubernetes manifests into reusable charts.

Instead of maintaining many YAML files manually, Helm allows us to use templates and configurable values.

### Why Use Helm?

- Reusable deployment templates.
- Environment-specific configuration.
- Version management.
- Easy installation and upgrades.
- Rollback support.
- Dependency management.

### Helm Chart Structure

```
java-app/
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    └── configmap.yaml
```

### Chart.yaml

```
apiVersion: v2
name: java-app
description: Helm chart for Java application
type: application
version: 0.1.0
appVersion: "1.0.0"
```

### values.yaml

```
replicaCount: 2

image:
  repository: myaksregistry123.azurecr.io/java-app
  tag: v1

service:
  type: ClusterIP
  port: 80

containerPort: 8080
```

### Deployment Template

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: java-app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: {{ .Values.containerPort }}
```

### Helm Commands

Create chart:

```
helm create java-app
```

Install chart:

```
helm install java-release ./java-app
```

List releases:

```
helm list
```

Upgrade release:

```
helm upgrade java-release ./java-app
```

Install or upgrade:

```
helm upgrade --install java-release ./java-app
```

Rollback:

```
helm rollback java-release 1
```

Uninstall:

```
helm uninstall java-release
```

### Helm in CI/CD

A typical pipeline:

1. Build application.
2. Build Docker image.
3. Push image to ACR.
4. Update image tag in Helm values.
5. Run Helm lint.
6. Deploy using Helm.
7. Verify rollout status.

Example:

```
helm lint ./java-app

helm upgrade --install java-release ./java-app \
  --namespace dev \
  --create-namespace \
  --set image.tag=$BUILD_NUMBER

kubectl rollout status deployment/java-release -n dev
```

---

## 16. Persistent Volumes (PV)

### What is a Persistent Volume?

A Persistent Volume is a Kubernetes storage resource representing storage available to workloads.

It provides storage independently of an individual Pod's lifecycle.

In AKS, persistent storage can be backed by Azure services such as:

- Azure Managed Disks.
- Azure Files.

### Why Use Persistent Volumes?

Containers are temporary. Data stored only inside a container can be lost when the container is replaced.

Persistent storage is used for:

- Database files.
- Application uploads.
- Shared files.
- Reports.
- Persistent application data.

### PV Example

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: app-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data
```

**Note:** `hostPath` is suitable mainly for local testing and is generally not an appropriate production storage choice for AKS. Production clusters should use supported cloud storage provisioners or CSI drivers.

### PV Commands

```
kubectl get pv
kubectl describe pv app-pv
kubectl delete pv app-pv
```

---

## 17. Persistent Volume Claims (PVC)

### What is a PVC?

A Persistent Volume Claim is a request for storage made by a Kubernetes workload.

The PVC requests:

- Storage capacity.
- Access mode.
- Storage class.

Kubernetes binds the PVC to a suitable PV or dynamically provisions storage through a StorageClass.

### PVC YAML

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: managed-csi
```

### Mount PVC in a Pod

```
apiVersion: v1
kind: Pod
metadata:
  name: storage-pod
spec:
  containers:
    - name: nginx
      image: nginx
      volumeMounts:
        - name: app-storage
          mountPath: /usr/share/nginx/html
  volumes:
    - name: app-storage
      persistentVolumeClaim:
        claimName: app-pvc
```

### PVC Commands

```
kubectl get pvc
kubectl describe pvc app-pvc
kubectl get pv
kubectl delete pvc app-pvc
```

### PV vs PVC

| Feature    | PV                                   | PVC              |
| ---------- | ------------------------------------ | ---------------- |
| Meaning    | Storage resource                     | Storage request  |
| Created by | Administrator or dynamic provisioner | Application/team |
| Purpose    | Provides storage                     | Requests storage |
| Binding    | Bound to a PVC                       | Bound to a PV    |

### Azure Disk vs Azure Files

| Feature        | Azure Disk                                 | Azure Files                  |
| -------------- | ------------------------------------------ | ---------------------------- |
| Storage type   | Block storage                              | File share                   |
| Typical access | ReadWriteOnce for common disk use          | Supports shared access modes |
| Use case       | Databases and single-node-attached storage | Shared application files     |
| CSI driver     | Azure Disk CSI                             | Azure Files CSI              |

---

## 18. Horizontal Pod Autoscaler (HPA)

### What is HPA?

Horizontal Pod Autoscaler automatically increases or decreases the number of Pod replicas based on observed metrics.

It can use:

- CPU utilization.
- Memory utilization.
- Custom metrics.
- External metrics.

HPA changes the replica count of a workload such as a Deployment.

### Why Use HPA?

Suppose an application normally needs two Pods.

During high traffic, CPU utilization increases. HPA can increase the number of replicas to handle the load.

When traffic decreases, HPA can scale down the replicas.

### HPA YAML

```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: java-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: java-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### Create HPA Using Command

```
kubectl autoscale deployment java-app \
  --cpu-percent=70 \
  --min=2 \
  --max=10
```

### Check HPA

```
kubectl get hpa
kubectl describe hpa java-app-hpa
```

### Important Requirements

- Metrics Server must provide the required resource metrics.
- CPU and memory requests should be configured appropriately.
- The application must be capable of running multiple replicas.
- Scaling decisions take time; HPA is not an instantaneous response to every traffic spike.

---

## 19. Cluster Autoscaler

### What is Cluster Autoscaler?

Cluster Autoscaler automatically increases or decreases the number of worker nodes based on Pod scheduling requirements and node utilization.

It works at the node-pool level.

### Why Use Cluster Autoscaler?

Suppose:

- An application requires 10 Pods.
- Available nodes have insufficient resources.
- Some Pods remain in Pending state.

Cluster Autoscaler can add worker nodes to provide capacity, if the node pool is configured for autoscaling and within its limits.

When nodes are underutilized and workloads can be safely rescheduled, it can remove unnecessary nodes.

### Enable Autoscaling

```
az aks nodepool update \
  --resource-group rg-aks-dev \
  --cluster-name aks-dev-cluster \
  --name userpool \
  --enable-cluster-autoscaler \
  --min-count 2 \
  --max-count 5
```

### Check Node Pools

```
az aks nodepool list \
  --resource-group rg-aks-dev \
  --cluster-name aks-dev-cluster \
  --output table
```

### HPA vs Cluster Autoscaler

| Feature      | HPA                 | Cluster Autoscaler                         |
| ------------ | ------------------- | ------------------------------------------ |
| Scaling unit | Pods                | Nodes                                      |
| Purpose      | Application scaling | Cluster capacity scaling                   |
| Trigger      | Metrics             | Scheduling and node utilization conditions |
| Example      | 2 Pods to 5 Pods    | 2 nodes to 4 nodes                         |

### How HPA and Cluster Autoscaler Work Together

1. Traffic increases.
2. HPA increases the desired Pod count.
3. Existing nodes may not have enough capacity.
4. Some Pods remain Pending.
5. Cluster Autoscaler adds nodes.
6. Scheduler places Pods on available nodes.

---

## 20. AKS Monitoring

### Why is Monitoring Important?

Monitoring helps DevOps teams understand application and cluster health.

It helps identify:

- High CPU utilization.
- High memory utilization.
- Pod failures.
- Node failures.
- Application errors.
- Network issues.
- Storage problems.
- Deployment failures.

### Azure Monitoring Services

#### Azure Monitor

Azure Monitor collects and analyzes monitoring data from Azure resources.

It provides:

- Metrics.
- Logs.
- Alerts.
- Dashboards.
- Diagnostic settings.

#### Container Insights

Container Insights provides monitoring capabilities for AKS.

It helps monitor:

- Nodes.
- Pods.
- Containers.
- CPU usage.
- Memory usage.
- Container logs.

#### Log Analytics Workspace

Log Analytics Workspace stores and analyzes logs using Kusto Query Language (KQL).

#### Managed Prometheus

Azure Monitor managed service for Prometheus collects and stores Prometheus metrics.

#### Azure Managed Grafana

Azure Managed Grafana provides dashboards for visualizing metrics and monitoring data.

### Enable Azure Monitor Metrics

An AKS cluster can be configured to use Azure Monitor managed Prometheus and Azure Managed Grafana.

The exact setup depends on the cluster, workspace, and monitoring configuration.

### Useful kubectl Monitoring Commands

```
kubectl top nodes
kubectl top pods
kubectl get pods -A
kubectl get nodes
kubectl get events -A
```

### Common KQL Query

Example: View container logs from a Container Insights-enabled Log Analytics workspace.

```
ContainerLogV2
| where TimeGenerated > ago(1h)
| project TimeGenerated, PodName, ContainerName, LogMessage
| order by TimeGenerated desc
```

### Example: Monitor Pod CPU Usage

```
kubectl top pods --all-namespaces
```

### AKS Monitoring Best Practices

- Monitor node CPU and memory.
- Monitor Pod restarts.
- Monitor Pending Pods.
- Create alerts for node failures.
- Monitor application response time.
- Monitor failed deployments.
- Centralize logs.
- Configure retention based on operational and compliance needs.

---

## 21. Rolling Updates

### What is a Rolling Update?

A rolling update gradually replaces old application Pods with new Pods.

It allows an application to be updated without stopping all instances simultaneously.

### Example

Current deployment:

```
Version v1
Pod 1
Pod 2
Pod 3
```

After an update:

```
Version v2
Pod 1 - v2
Pod 2 - v2
Pod 3 - v2
```

Kubernetes gradually replaces v1 Pods with v2 Pods while respecting the Deployment's rollout strategy.

### Deployment Strategy

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-app
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: java-app
  template:
    metadata:
      labels:
        app: java-app
    spec:
      containers:
        - name: java-app
          image: nginx:1.27
```

### Important Parameters

| Parameter      | Description                                                 |
| -------------- | ----------------------------------------------------------- |
| maxSurge       | Maximum number of extra Pods allowed during an update       |
| maxUnavailable | Maximum number of unavailable Pods allowed during an update |

### Update Image

```
kubectl set image deployment/java-app \
  java-app=nginx:1.28
```

### Monitor Rollout

```
kubectl rollout status deployment/java-app
```

### Check Rollout History

```
kubectl rollout history deployment/java-app
```

---

## 22. Rollback Strategies

### What is Rollback?

Rollback means reverting an application to a previous working version after a failed or problematic deployment.

### Why Rollback is Required?

Examples:

- New application version contains bugs.
- Application fails health checks.
- Deployment introduces errors.
- Application cannot connect to the database.
- New version causes performance degradation.

### Kubernetes Rollback

```
kubectl rollout undo deployment/java-app
```

### Rollback to Specific Revision

```
kubectl rollout history deployment/java-app
```

```
kubectl rollout undo deployment/java-app --to-revision=2
```

### Verify Rollback

```
kubectl rollout status deployment/java-app
kubectl get pods
```

### Helm Rollback

```
helm history java-release
```

```
helm rollback java-release 1
```

### Deployment Strategies

| Strategy       | Description                                          |
| -------------- | ---------------------------------------------------- |
| Rolling Update | Gradually replaces old Pods with new Pods            |
| Recreate       | Terminates old Pods before creating new Pods         |
| Blue-Green     | Maintains two environments and switches traffic      |
| Canary         | Gradually exposes a new version to a subset of users |

### Blue-Green Deployment

Two application environments are maintained:

- Blue: Current production version.
- Green: New application version.

After testing the Green environment, traffic is switched to it.

### Canary Deployment

A small percentage of traffic is sent to the new version first.

If the new version works correctly, traffic is gradually increased.

Canary and blue-green deployments generally require additional routing or deployment tooling; they are not automatically provided by a standard Kubernetes Deployment.

---

## 23. AKS Upgrade

### What is AKS Upgrade?

AKS upgrades involve updating Kubernetes versions and, where required, node images.

Upgrades help with:

- Security fixes.
- Bug fixes.
- Kubernetes feature updates.
- Compatibility.
- Supported version maintenance.

### AKS Version Commands

List available Kubernetes versions:

```
az aks get-versions \
  --location centralindia \
  --output table
```

Check current cluster version:

```
az aks show \
  --resource-group rg-aks-dev \
  --name aks-dev-cluster \
  --query kubernetesVersion
```

### Upgrade Cluster

```
az aks upgrade \
  --resource-group rg-aks-dev \
  --name aks-dev-cluster \
  --kubernetes-version <SUPPORTED_VERSION>
```

### Upgrade Node Pool

```
az aks nodepool upgrade \
  --resource-group rg-aks-dev \
  --cluster-name aks-dev-cluster \
  --name userpool \
  --kubernetes-version <SUPPORTED_VERSION>
```

### Upgrade Best Practices

1. Review supported Kubernetes versions.
2. Check Kubernetes API deprecations.
3. Review application compatibility.
4. Validate Helm charts and Kubernetes manifests.
5. Check Pod disruption budgets.
6. Ensure sufficient cluster capacity.
7. Back up important application data.
8. Test upgrades in non-production.
9. Schedule a maintenance window.
10. Monitor workloads after the upgrade.

### What is a Node Image Upgrade?

A node image upgrade updates the operating system and Kubernetes-related components on worker nodes without necessarily changing the Kubernetes control-plane version.

### Check Node Image Version

```
az aks nodepool show \
  --resource-group rg-aks-dev \
  --cluster-name aks-dev-cluster \
  --name userpool \
  --query nodeImageVersion
```

### Upgrade Node Image

```
az aks nodepool upgrade \
  --resource-group rg-aks-dev \
  --cluster-name aks-dev-cluster \
  --name userpool \
  --node-image-only
```

---

## 24. Workload Identity

### What is Workload Identity?

Microsoft Entra Workload ID allows Kubernetes workloads running in AKS to access supported Azure resources using federated identity.

It avoids the need to store long-lived Azure credentials or service principal secrets inside application Pods.

### Why Use Workload Identity?

Suppose a Java application running inside AKS needs to access:

- Azure Key Vault.
- Azure Storage.
- Azure SQL.
- Other Azure services that support Microsoft Entra authentication.

Instead of storing client secrets inside the application, Workload Identity allows the application to authenticate using a federated identity.

### Main Components

1. AKS OIDC issuer.
2. Microsoft Entra application or user-assigned managed identity.
3. Federated identity credential.
4. Kubernetes ServiceAccount.
5. Azure role assignment.
6. Application using an Azure identity SDK.

### Enable OIDC Issuer and Workload Identity

For an existing supported AKS cluster:

```
az aks update \
  --resource-group rg-aks-dev \
  --name aks-dev-cluster \
  --enable-oidc-issuer \
  --enable-workload-identity
```

### Create Kubernetes ServiceAccount

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: azure-workload-sa
  namespace: dev
  annotations:
    azure.workload.identity/client-id: "<MANAGED_IDENTITY_CLIENT_ID>"
```

### Deployment Example

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-app
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: java-app
  template:
    metadata:
      labels:
        app: java-app
        azure.workload.identity/use: "true"
    spec:
      serviceAccountName: azure-workload-sa
      containers:
        - name: java-app
          image: myaksregistry123.azurecr.io/java-app:v1
```

### Workload Identity Authentication Flow

1. AKS exposes an OIDC issuer.
2. A Kubernetes ServiceAccount is associated with an Azure identity.
3. A federated identity credential establishes trust between the OIDC issuer and the Azure identity.
4. The application runs using the configured ServiceAccount.
5. The workload obtains a token through the supported identity flow.
6. Microsoft Entra ID validates the federated token.
7. The workload receives an Azure access token.
8. The application accesses the authorized Azure resource.

### Workload Identity vs Service Principal

| Feature         | Workload Identity                      | Service Principal with Secret                      |
| --------------- | -------------------------------------- | -------------------------------------------------- |
| Credentials     | Federated identity                     | Client secret or certificate                       |
| Secret storage  | No long-lived client secret required   | Secret management required                         |
| Rotation        | Avoids client-secret rotation          | Secret rotation required                           |
| Security        | Short-lived token-based authentication | Depends on credential protection                   |
| Recommended use | AKS workload access to Azure           | Legacy or other supported authentication scenarios |

### Best Practices

- Use least-privilege Azure role assignments.
- Avoid hardcoding client secrets.
- Restrict ServiceAccount permissions.
- Use separate identities for different applications.
- Configure federated identity credentials correctly.
- Monitor identity access.

---

# 25. AKS CI/CD Pipeline Integration

### What is AKS CI/CD Integration?

CI/CD automates application build, container image creation, registry publishing, and deployment to AKS.

### End-to-End CI/CD Flow

```
Developer
    |
    v
GitHub Repository
    |
    v
CI Pipeline
    |
    v
Build Application
    |
    v
Run Unit Tests
    |
    v
SonarQube Analysis
    |
    v
Build Docker Image
    |
    v
Push Image to ACR
    |
    v
CD Pipeline
    |
    v
Deploy to AKS using Helm
    |
    v
Verify Deployment
    |
    v
Monitoring using Azure Monitor
```

### Example GitHub Actions Pipeline

```
name: Build and Deploy to AKS

on:
  push:
    branches:
      - main

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    permissions:
      contents: read
      id-token: write

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Azure Login
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Login to ACR
        run: az acr login --name myaksregistry123

      - name: Build Docker Image
        run: |
          docker build -t myaksregistry123.azurecr.io/java-app:${{ github.sha }} .

      - name: Push Docker Image
        run: |
          docker push myaksregistry123.azurecr.io/java-app:${{ github.sha }}

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest

    permissions:
      contents: read
      id-token: write

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Azure Login
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Get AKS Credentials
        run: |
          az aks get-credentials \
            --resource-group rg-aks-dev \
            --name aks-dev-cluster

      - name: Deploy Application
        run: |
          helm upgrade --install java-release ./helm/java-app \
            --namespace dev \
            --create-namespace \
            --set image.tag=${{ github.sha }}

      - name: Verify Deployment
        run: |
          kubectl rollout status deployment/java-release -n dev
```

**Important:** This is an illustrative pipeline. Configure GitHub-to-Azure federated credentials, ACR permissions, AKS cluster-user credentials, and Kubernetes RBAC or Azure RBAC authorization for the deployment identity. Ensure the Helm release's Deployment name matches the rollout verification command.

---

# 26. AKS Troubleshooting

### Common AKS Issues

| Issue                  | Possible Cause                          | Troubleshooting                      |
| ---------------------- | --------------------------------------- | ------------------------------------ |
| ImagePullBackOff       | Incorrect image or registry permission  | Check image and ACR access           |
| CrashLoopBackOff       | Application crashes repeatedly          | Check Pod logs                       |
| Pending Pod            | Insufficient node resources             | Check events and node capacity       |
| OOMKilled              | Container exceeded memory limit         | Review memory usage and limits       |
| Node NotReady          | Node or networking issue                | Describe node and check Azure health |
| Service not reachable  | Service selector or port mismatch       | Check Service and EndpointSlices     |
| DNS failure            | DNS configuration or CoreDNS issue      | Check CoreDNS Pods and logs          |
| PVC Pending            | Storage provisioning or binding problem | Describe PVC and StorageClass        |
| Deployment unavailable | Readiness probe or image issue          | Describe Deployment and Pods         |

### Troubleshoot CrashLoopBackOff

```
kubectl get pods -n dev
```

```
kubectl describe pod <POD_NAME> -n dev
```

```
kubectl logs <POD_NAME> -n dev
```

Check previous container logs:

```
kubectl logs <POD_NAME> -n dev --previous
```

### Troubleshoot ImagePullBackOff

```
kubectl describe pod <POD_NAME> -n dev
```

Check:

- Image name.
- Image tag.
- ACR permissions.
- Network access.
- Image existence.

### Troubleshoot Pending Pods

```
kubectl describe pod <POD_NAME> -n dev
```

Check:

- CPU requests.
- Memory requests.
- Node capacity.
- Node selectors.
- Taints and tolerations.
- PVC status.

### Troubleshoot Node NotReady

```
kubectl get nodes
kubectl describe node <NODE_NAME>
kubectl get events -A
```

Check:

- Node resource pressure.
- Kubelet status.
- Network connectivity.
- Node health in Azure.
- Node pool configuration.

### Troubleshoot Service Connectivity

```
kubectl get svc -n dev
kubectl get endpoints -n dev
kubectl get endpointslices -n dev
kubectl describe svc java-service -n dev
```

Verify that the Service selector matches the Pod labels and that the target port is correct.

---

# 27. AKS Best Practices

### Security

- Use Microsoft Entra ID integration.
- Apply Kubernetes RBAC.
- Use Azure RBAC for Kubernetes authorization where appropriate.
- Use Workload Identity for Azure resource access.
- Store secrets in Azure Key Vault.
- Avoid privileged containers unless necessary.
- Use network policies.
- Scan container images for vulnerabilities.
- Use private clusters when required by security architecture.
- Follow least-privilege access.

### Performance

- Configure CPU and memory requests.
- Set appropriate container limits.
- Use HPA for workload scaling.
- Use Cluster Autoscaler for node scaling.
- Select suitable VM sizes.
- Distribute workloads across availability zones where supported.
- Monitor resource utilization.

### Reliability

- Use multiple replicas.
- Configure readiness and liveness probes.
- Use Pod Disruption Budgets.
- Configure rolling updates.
- Use persistent storage for stateful workloads.
- Test backup and recovery processes.
- Monitor cluster and application health.

### Cost Optimization

- Right-size node pools.
- Use autoscaling.
- Remove unused resources.
- Select appropriate VM sizes.
- Use appropriate storage tiers.
- Monitor resource utilization.
- Consider Spot node pools for suitable fault-tolerant workloads.

---

# 28. AKS vs Amazon EKS

Since AWS DevOps roles frequently involve EKS, understanding the differences between AKS and EKS is useful.

| Feature                | Azure AKS                                              | Amazon EKS                             |
| ---------------------- | ------------------------------------------------------ | -------------------------------------- |
| Cloud provider         | Microsoft Azure                                        | AWS                                    |
| Managed control plane  | Yes                                                    | Yes                                    |
| Container registry     | Azure Container Registry                               | Amazon ECR                             |
| Identity integration   | Microsoft Entra ID / Workload Identity                 | IAM / EKS Pod Identity or IRSA         |
| Networking             | Azure CNI                                              | Amazon VPC CNI                         |
| Monitoring             | Azure Monitor                                          | CloudWatch and Prometheus integrations |
| Load balancing         | Azure Load Balancer / Application Gateway integrations | Elastic Load Balancing                 |
| Storage                | Azure Disk / Azure Files                               | EBS / EFS                              |
| Infrastructure as Code | Terraform / Bicep / ARM                                | Terraform / CloudFormation             |
| CLI                    | Azure CLI                                              | AWS CLI                                |
| Kubernetes CLI         | kubectl                                                | kubectl                                |
| Package manager        | Helm                                                   | Helm                                   |

### Important Concept Mapping

| Azure                  | AWS                                                   |
| ---------------------- | ----------------------------------------------------- |
| AKS                    | EKS                                                   |
| ACR                    | ECR                                                   |
| Azure Monitor          | CloudWatch                                            |
| Azure Managed Grafana  | Amazon Managed Grafana                                |
| Azure Key Vault        | AWS Secrets Manager / Systems Manager Parameter Store |
| Azure Managed Disk     | EBS                                                   |
| Azure Files            | EFS                                                   |
| Azure CNI              | VPC CNI                                               |
| Workload Identity      | EKS Pod Identity / IRSA                               |
| Azure Load Balancer    | AWS Network Load Balancer or other ELB options        |
| Application Gateway    | AWS Application Load Balancer                         |
| Azure Resource Manager | AWS CloudFormation                                    |

---

# 29. AKS Interview Questions and Answers

### Q1. What is AKS?

AKS stands for Azure Kubernetes Service. It is Microsoft's managed Kubernetes service used to deploy, manage, and scale containerized applications.

### Q2. What is the difference between Kubernetes and AKS?

Kubernetes is an open-source container orchestration platform. AKS is Microsoft's managed Kubernetes service that simplifies cluster management using Azure infrastructure and integrations.

### Q3. What are the main components of Kubernetes architecture?

The control plane includes API Server, etcd, Scheduler, and Controller Manager. Worker nodes include Kubelet, container runtime, networking components, and Pods.

### Q4. What is a node pool in AKS?

A node pool is a group of worker nodes with a common configuration, such as VM size, OS, and scaling settings.

### Q5. What is the difference between system and user node pools?

System node pools are intended primarily for Kubernetes system workloads. User node pools are intended primarily for application workloads.

### Q6. What is the difference between a Pod and a Deployment?

A Pod is the smallest deployable Kubernetes unit. A Deployment manages application Pods and provides replica management, rolling updates, and rollback capabilities.

### Q7. What is a Kubernetes Service?

A Service provides a stable network endpoint to access a group of Pods.

### Q8. What are the different types of Kubernetes Services?

The main types are ClusterIP, NodePort, and LoadBalancer.

### Q9. What is the difference between ConfigMap and Secret?

ConfigMap stores non-sensitive configuration, while Secret stores sensitive configuration. Standard Kubernetes Secrets are base64-encoded, which is not encryption.

### Q10. What is a Namespace?

A Namespace provides logical separation of Kubernetes resources within a cluster.

### Q11. What is Ingress?

Ingress is a Kubernetes resource that defines HTTP and HTTPS routing rules for accessing Services.

### Q12. What is an Ingress Controller?

An Ingress Controller implements the routing rules defined by Ingress resources.

### Q13. What is ACR?

Azure Container Registry is a managed private registry used to store Docker images and other supported artifacts.

### Q14. How do you connect ACR with AKS?

For supported managed identity configurations, use:

```
az aks update \
  --resource-group rg-aks-dev \
  --name aks-dev-cluster \
  --attach-acr myaksregistry123
```

This grants the required registry pull permissions to the cluster identity.

### Q15. What is Azure CNI?

Azure CNI is an AKS networking option that integrates Kubernetes networking with Azure Virtual Networks.

### Q16. What is the difference between Azure CNI and Azure CNI Overlay?

Traditional Azure CNI allocates Pod IPs from a VNet subnet. Azure CNI Overlay uses a separate Pod CIDR, reducing VNet IP address consumption.

### Q17. What is Helm?

Helm is a Kubernetes package manager that uses charts to package and deploy Kubernetes applications.

### Q18. What is a Persistent Volume?

A Persistent Volume is a Kubernetes storage resource that provides persistent storage to workloads.

### Q19. What is a Persistent Volume Claim?

A Persistent Volume Claim is a request for storage made by a Kubernetes application.

### Q20. What is the difference between PV and PVC?

PV represents available storage, while PVC represents a request for storage.

### Q21. What is HPA?

Horizontal Pod Autoscaler automatically increases or decreases the number of Pod replicas based on metrics.

### Q22. What is Cluster Autoscaler?

Cluster Autoscaler adjusts the number of worker nodes according to workload scheduling and node utilization requirements.

### Q23. What is the difference between HPA and Cluster Autoscaler?

HPA scales Pods, while Cluster Autoscaler scales worker nodes.

### Q24. What is Azure Monitor?

Azure Monitor is Microsoft's monitoring service for collecting and analyzing metrics, logs, and alerts from Azure resources.

### Q25. How do you monitor AKS Pods?

Commands:

```
kubectl get pods
kubectl top pods
kubectl describe pod <POD_NAME>
kubectl logs <POD_NAME>
```

Azure Monitor and Container Insights can also be used.

### Q26. What is a rolling update?

A rolling update gradually replaces old application Pods with new Pods while maintaining application availability as configured.

### Q27. How do you rollback a Kubernetes deployment?

```
kubectl rollout undo deployment/java-app
```

### Q28. How do you upgrade an AKS cluster?

First check supported Kubernetes versions, validate workload compatibility, and then use the AKS upgrade command during an approved maintenance window.

```
az aks upgrade \
  --resource-group rg-aks-dev \
  --name aks-dev-cluster \
  --kubernetes-version <SUPPORTED_VERSION>
```

### Q29. What is Workload Identity?

Workload Identity allows Kubernetes workloads to authenticate to Azure resources using federated Microsoft Entra identity without storing long-lived client secrets.

### Q30. What is CrashLoopBackOff?

CrashLoopBackOff means a container repeatedly exits and Kubernetes is delaying subsequent restart attempts. Troubleshoot using Pod descriptions, current and previous container logs, application configuration, and resource limits.

### Q31. What is ImagePullBackOff?

ImagePullBackOff means Kubernetes cannot successfully pull the requested container image. Common causes include incorrect image names, missing tags, registry authentication issues, or network restrictions.

### Q32. What is OOMKilled?

OOMKilled indicates that a container was terminated because it exceeded its available memory limit or encountered an out-of-memory condition.

### Q33. How do you scale an AKS application?

Manually:

```
kubectl scale deployment java-app --replicas=5
```

Automatically, configure HPA.

### Q34. How do you check AKS nodes?

```
kubectl get nodes -o wide
```

### Q35. How do you check application logs?

```
kubectl logs <POD_NAME> -n dev
```

For the previous crashed container:

```
kubectl logs <POD_NAME> -n dev --previous
```

---

# 30. Hands-On Practice Checklist

Use the following checklist to gain practical AKS experience.

## Cluster Setup

- Install Azure CLI.
- Login to Azure.
- Create a resource group.
- Create an AKS cluster.
- Configure kubectl.
- Verify worker nodes.
- Create a user node pool.

## Kubernetes Workloads

- Create a Namespace.
- Deploy an NGINX application.
- Create a Deployment.
- Create a ClusterIP Service.
- Create a LoadBalancer Service.
- Configure ConfigMaps.
- Configure Secrets.
- Perform rolling updates.
- Perform rollback.

## Container Registry

- Create ACR.
- Build a Docker image.
- Push image to ACR.
- Attach ACR to AKS.
- Deploy the private image.

## Networking

- Understand Azure CNI.
- Understand Azure CNI Overlay.
- Create an Ingress resource.
- Configure an Ingress Controller.
- Test application connectivity.
- Troubleshoot DNS and Service connectivity.

## Storage

- Understand StorageClasses.
- Create a PVC.
- Mount storage inside a Pod.
- Verify persistent data after Pod recreation.
- Understand Azure Disk and Azure Files CSI drivers.

## Autoscaling

- Configure HPA.
- Generate application load.
- Observe Pod scaling.
- Enable Cluster Autoscaler.
- Observe node scaling.

## Monitoring and Security

- Configure Azure Monitor.
- Explore Container Insights.
- Query logs in Log Analytics.
- Create monitoring alerts.
- Configure RBAC.
- Understand Workload Identity.
- Integrate Azure Key Vault.

## CI/CD

- Create GitHub Actions pipeline.
- Build Docker image.
- Push image to ACR.
- Authenticate to Azure using OIDC.
- Deploy to AKS using Helm.
- Verify deployment status.
- Implement rollback strategy.

---

# 31. Important Topics to Revise Before Interviews

Prioritize these topics for an Azure DevOps or AWS DevOps interview:

1. Kubernetes architecture.
2. AKS architecture.
3. System and user node pools.
4. Pods, Deployments, and ReplicaSets.
5. ClusterIP, NodePort, and LoadBalancer.
6. ConfigMaps and Secrets.
7. Ingress and Ingress Controllers.
8. ACR integration with AKS.
9. Azure CNI and Azure CNI Overlay.
10. kubectl troubleshooting commands.
11. Helm charts and releases.
12. Persistent Volumes and Persistent Volume Claims.
13. HPA and Cluster Autoscaler.
14. Azure Monitor and Container Insights.
15. Rolling updates and rollback.
16. AKS and node image upgrades.
17. Microsoft Entra Workload Identity.
18. GitHub Actions integration with AKS.
19. CrashLoopBackOff and ImagePullBackOff troubleshooting.
20. AKS vs EKS architecture and service mapping.

**Interview preparation tip:** Give extra attention to Kubernetes troubleshooting, Helm deployments, ACR integration, HPA vs Cluster Autoscaler, AKS networking, and Workload Identity. These concepts are also directly transferable to your AWS EKS preparation.
