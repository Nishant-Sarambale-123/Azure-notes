# **16. Azure Cloud Integration – Detailed Interview Notes**

# 16. Azure Cloud Integration – Detailed Interview Notes

## 1. Introduction to Azure Cloud Integration

Azure Cloud Integration means connecting Azure cloud services with DevOps tools, CI/CD pipelines, applications, containers, monitoring platforms, and Infrastructure as Code (IaC) tools.

As a DevOps Engineer, we use Azure services to:

- Provision and manage cloud infrastructure.
- Deploy applications to Virtual Machines and Azure App Services.
- Deploy containerized applications to Azure Kubernetes Service (AKS).
- Store and manage Docker images using Azure Container Registry (ACR).
- Store application files and backups in Azure Storage.
- Secure passwords, certificates, and API keys using Azure Key Vault.
- Monitor infrastructure and application performance.
- Automate Azure operations using Azure CLI and Azure PowerShell.
- Integrate Azure services with Azure DevOps pipelines.

### Typical Azure DevOps Architecture

```
Developer
    |
    v
Git Repository (Azure Repos / GitHub)
    |
    v
Azure DevOps Pipeline
    |
    v
Build Application
    |
    v
Docker Build
    |
    v
Push Image to ACR
    |
    v
Deploy to AKS
    |
    v
Application Monitoring
(Azure Monitor + Application Insights)
```

---

# 2. Azure Resource Groups

## What is an Azure Resource Group?

An Azure Resource Group is a logical container used to organize and manage related Azure resources.

It can contain resources such as:

- Virtual Machines
- Virtual Networks
- Storage Accounts
- Azure Kubernetes Service
- Azure Container Registry
- Key Vault
- App Services
- Public IP Addresses

A resource group helps manage resources together through access control, monitoring, deployment, and lifecycle management.

### Example

Suppose we are deploying an e-commerce application.

We can create a resource group named:

`rg-ecommerce-prod`

Inside this resource group, we can create:

- VM for application hosting
- Azure SQL Database
- Storage Account
- Key Vault
- Application Insights
- Virtual Network

### Resource Group Naming Convention

A common naming convention is:

`rg-<application>-<environment>-<region>`

Examples:

- `rg-payment-dev-eastus`
- `rg-payment-qa-eastus`
- `rg-payment-prod-centralindia`

### Create a Resource Group Using Azure CLI

```
az group create \
  --name rg-ecommerce-dev \
  --location centralindia
```

### List Resource Groups

```
az group list --output table
```

### Show Resource Group Details

```
az group show \
  --name rg-ecommerce-dev
```

### Delete a Resource Group

```
az group delete \
  --name rg-ecommerce-dev \
  --yes
```

**Important:** Deleting a resource group generally deletes the resources inside it. Always verify the target environment and dependencies before deletion.

### Resource Group vs Subscription

| Resource Group                                   | Subscription                                 |
| ------------------------------------------------ | -------------------------------------------- |
| Logical container for Azure resources            | Billing and management boundary              |
| Exists inside a subscription                     | Contains resource groups and other resources |
| Organizes related resources                      | Helps manage costs, access, and quotas       |
| Resources belong to one resource group at a time | Can contain multiple resource groups         |

### Interview Questions

**Q1. What is an Azure Resource Group?**

An Azure Resource Group is a logical container used to organize related Azure resources. It helps manage resource lifecycle, access permissions, monitoring, and deployments.

**Q2. Can a resource group contain resources from different Azure regions?**

Yes. A resource group can contain resources deployed in different regions. However, the resource group's own metadata is associated with a particular location.

**Q3. Can one Azure resource belong to multiple resource groups?**

No. A resource can belong to only one resource group at a time.

---

# 3. Azure Virtual Machines

## What is an Azure Virtual Machine?

Azure Virtual Machine (VM) is an Infrastructure as a Service (IaaS) offering that provides virtualized computing resources in the Azure cloud.

It allows us to create and manage virtual servers without purchasing physical hardware.

We can install:

- Linux operating systems
- Windows operating systems
- Docker
- Jenkins
- Web servers
- Application servers
- Monitoring agents

### Azure VM Components

1. **VM Size:** Defines CPU, memory, and other computing capacity.
2. **Operating System:** Linux or Windows.
3. **OS Disk:** Stores the operating system.
4. **Data Disk:** Stores application or business data.
5. **Network Interface:** Connects the VM to a virtual network.
6. **Virtual Network:** Provides network connectivity.
7. **Network Security Group:** Controls inbound and outbound traffic.
8. **Public IP:** Allows internet connectivity when configured.
9. **Managed Identity:** Provides identity-based access to supported Azure services.

### Create a Linux VM Using Azure CLI

```
az vm create \
  --resource-group rg-ecommerce-dev \
  --name ecommerce-vm \
  --image Ubuntu2204 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --size Standard_B2s
```

### List Virtual Machines

```
az vm list --output table
```

### Check VM Status

```
az vm get-instance-view \
  --resource-group rg-ecommerce-dev \
  --name ecommerce-vm \
  --query instanceView.statuses
```

### Start a VM

```
az vm start \
  --resource-group rg-ecommerce-dev \
  --name ecommerce-vm
```

### Stop a VM

```
az vm stop \
  --resource-group rg-ecommerce-dev \
  --name ecommerce-vm
```

### Deallocate a VM

```
az vm deallocate \
  --resource-group rg-ecommerce-dev \
  --name ecommerce-vm
```

**Difference between Stop and Deallocate:**

- Stop can leave the VM allocated, depending on how it is stopped.
- Deallocate releases the compute allocation and generally stops VM compute charges.
- Storage and other associated resources can still incur charges.

### Connect to a Linux VM

```
ssh azureuser@<PUBLIC_IP>
```

### Connect to a Windows VM

Remote Desktop Protocol (RDP) is commonly used to connect to Windows VMs.

### VM Scaling

Azure supports two common scaling approaches:

- **Vertical Scaling:** Increase or decrease VM size, such as CPU and RAM.
- **Horizontal Scaling:** Add or remove VM instances using Virtual Machine Scale Sets.

### VM Scale Sets

Azure Virtual Machine Scale Sets allow us to deploy and manage a group of load-balanced, autoscaling VMs.

Example:

A web application receives increased traffic during business hours. VM Scale Sets can increase the number of VM instances based on configured metrics and rules.

### Azure VM in DevOps

As a DevOps Engineer, we can:

- Install and configure Jenkins agents.
- Deploy applications.
- Configure Docker and Kubernetes tools.
- Run automation scripts.
- Host legacy applications.
- Install monitoring agents.
- Automate VM provisioning using Terraform.

### Interview Questions

**Q1. What is Azure Virtual Machine?**

Azure VM is an IaaS service that provides virtual servers in the cloud. We can choose the operating system, CPU, memory, disks, and networking configuration.

**Q2. What is the difference between Azure VM and Azure App Service?**

Azure VM provides infrastructure-level control, including operating system access. Azure App Service is a managed platform for hosting web applications without managing the underlying operating system.

**Q3. What is VM Scale Set?**

VM Scale Sets help deploy and manage multiple identical VMs with autoscaling and load-balancing capabilities.

---

# 4. Azure Kubernetes Service (AKS)

## What is AKS?

Azure Kubernetes Service (AKS) is a managed Kubernetes service provided by Microsoft Azure.

It helps deploy, manage, and scale containerized applications using Kubernetes.

Azure manages important parts of the Kubernetes control plane, reducing the operational overhead of managing Kubernetes yourself.

### AKS Architecture

```
Developer
    |
    v
Git Repository
    |
    v
Azure DevOps Pipeline
    |
    v
Docker Build
    |
    v
Azure Container Registry
    |
    v
Azure Kubernetes Service
    |
    v
Kubernetes Deployment
    |
    v
Pods
    |
    v
Containers
```

### Important AKS Components

**1. Cluster**

A Kubernetes cluster is a group of machines that run containerized applications.

**2. Control Plane**

The control plane manages the Kubernetes cluster.

Important components include:

- API Server
- Scheduler
- Controller Manager
- etcd

In standard AKS configurations, Azure manages the control plane.

**3. Node Pool**

A node pool is a group of Kubernetes nodes with the same configuration.

**4. Node**

A node is a virtual machine that runs application workloads.

**5. Pod**

A Pod is the smallest deployable unit in Kubernetes. It can contain one or more containers.

**6. Deployment**

A Deployment manages application Pods and supports rolling updates and rollbacks.

**7. Service**

A Service provides stable networking access to Pods.

**8. Ingress**

Ingress manages external HTTP/HTTPS access to services using an ingress controller.

### Create an AKS Cluster

```
az aks create \
  --resource-group rg-ecommerce-dev \
  --name ecommerce-aks \
  --node-count 2 \
  --node-vm-size Standard_D2s_v3 \
  --generate-ssh-keys
```

### Get AKS Credentials

```
az aks get-credentials \
  --resource-group rg-ecommerce-dev \
  --name ecommerce-aks
```

This updates the local Kubernetes configuration file so that `kubectl` can connect to the cluster.

### Check Cluster Nodes

```
kubectl get nodes
```

### Check Pods

```
kubectl get pods -A
```

### Deploy an Application

```
kubectl create deployment nginx \
  --image=nginx:latest
```

### Expose the Application

```
kubectl expose deployment nginx \
  --type=LoadBalancer \
  --port=80
```

### Check Services

```
kubectl get services
```

### Scale Deployment

```
kubectl scale deployment nginx --replicas=3
```

### AKS Integration with Azure DevOps

A typical pipeline performs these steps:

1. Developer pushes code to Git.
2. Azure Pipeline starts automatically.
3. Application is built and tested.
4. Docker image is created.
5. Image is pushed to ACR.
6. Pipeline authenticates to AKS.
7. Kubernetes manifests or Helm charts are deployed.
8. Deployment status is verified.

### AKS vs EKS

| AKS                         | EKS                                                   |
| --------------------------- | ----------------------------------------------------- |
| Azure Kubernetes Service    | Elastic Kubernetes Service                            |
| Microsoft Azure             | Amazon Web Services                                   |
| Azure Container Registry    | Amazon ECR                                            |
| Azure Monitor               | Amazon CloudWatch                                     |
| Azure Key Vault             | AWS Secrets Manager / Systems Manager Parameter Store |
| Azure CLI                   | AWS CLI                                               |
| Azure identity integrations | IAM integrations                                      |

### Interview Questions

**Q1. What is AKS?**

AKS is Microsoft's managed Kubernetes service used to deploy, manage, and scale containerized applications.

**Q2. How do you deploy a Docker image to AKS?**

First, I build the Docker image and push it to Azure Container Registry. Then I configure AKS access and deploy the image using Kubernetes manifests or Helm charts.

**Q3. How does AKS pull images from ACR?**

AKS can use managed identity-based authorization to pull images from ACR. The required registry permissions must be assigned to the appropriate identity.

**Q4. How do you troubleshoot a Pod in AKS?**

```
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

# 5. Azure Container Registry (ACR)

## What is Azure Container Registry?

Azure Container Registry (ACR) is a managed private Docker container registry service provided by Microsoft Azure.

It allows organizations to store, manage, and distribute container images and related artifacts.

It is similar to Amazon Elastic Container Registry (ECR).

### Why Do We Use ACR?

- Store Docker images privately.
- Manage image versions.
- Integrate with Azure DevOps.
- Deploy images to AKS.
- Control access using Azure identity and permissions.
- Enable image scanning and security integrations.
- Replicate registry content across regions with supported configurations.

### Create an ACR Registry

```
az acr create \
  --resource-group rg-ecommerce-dev \
  --name ecommerceacr123 \
  --sku Basic
```

Registry names must be globally unique and follow Azure naming rules.

### Login to ACR

```
az acr login --name ecommerceacr123
```

### Build a Docker Image

```
docker build -t ecommerce-app:v1 .
```

### Tag the Image

```
docker tag ecommerce-app:v1 \
  ecommerceacr123.azurecr.io/ecommerce-app:v1
```

### Push the Image

```
docker push \
  ecommerceacr123.azurecr.io/ecommerce-app:v1
```

### List Repositories

```
az acr repository list \
  --name ecommerceacr123 \
  --output table
```

### List Image Tags

```
az acr repository show-tags \
  --name ecommerceacr123 \
  --repository ecommerce-app \
  --output table
```

### Pull an Image

```
docker pull \
  ecommerceacr123.azurecr.io/ecommerce-app:v1
```

### ACR SKU Tiers

| Tier     | Usage                                                               |
| -------- | ------------------------------------------------------------------- |
| Basic    | Development and small workloads                                     |
| Standard | Production workloads with moderate requirements                     |
| Premium  | Advanced capabilities such as geo-replication and private endpoints |

### ACR Integration with AKS

AKS needs permission to pull container images from ACR.

One common configuration is:

```
az aks update \
  --resource-group rg-ecommerce-dev \
  --name ecommerce-aks \
  --attach-acr ecommerceacr123
```

This command configures the supported ACR integration by granting the required registry pull access to the AKS identity.

### ACR vs Docker Hub

| ACR                              | Docker Hub                          |
| -------------------------------- | ----------------------------------- |
| Azure-managed registry           | Docker-managed registry             |
| Private enterprise image storage | Public and private image storage    |
| Integrates with Azure identity   | Supports Docker Hub authentication  |
| Commonly integrated with AKS     | Can be used by Kubernetes platforms |

### Interview Questions

**Q1. What is ACR?**

ACR is a managed private container registry used to store and manage Docker images and other supported container artifacts.

**Q2. How do you push an image to ACR?**

I build the Docker image, authenticate to ACR, tag the image using the ACR login server, and push it using the Docker CLI.

**Q3. What is the difference between ACR and AKS?**

ACR stores container images, while AKS runs and manages containerized applications using Kubernetes.

---

# 6. Azure App Services

## What is Azure App Service?

Azure App Service is a Platform as a Service (PaaS) offering used to host web applications, REST APIs, and mobile backends.

It supports several development technologies, including:

- .NET
- Java
- Node.js
- Python
- PHP
- Custom containers

Azure manages much of the underlying infrastructure, operating system maintenance, and platform management.

### Features of Azure App Service

- Automatic scaling
- Built-in load balancing
- Custom domains
- SSL/TLS configuration
- Deployment slots
- Continuous deployment integration
- Application monitoring
- Managed identity
- Authentication and authorization integrations

### Create an App Service Plan

```
az appservice plan create \
  --name ecommerce-plan \
  --resource-group rg-ecommerce-dev \
  --sku B1 \
  --is-linux
```

### Create a Web App

```
az webapp create \
  --resource-group rg-ecommerce-dev \
  --plan ecommerce-plan \
  --name ecommerce-webapp-unique \
  --runtime "NODE:20-lts"
```

The runtime value must be supported by the selected App Service platform and current Azure configuration.

### Deploy Application Code

For example, deploy a ZIP package:

```
az webapp deploy \
  --resource-group rg-ecommerce-dev \
  --name ecommerce-webapp-unique \
  --src-path app.zip \
  --type zip
```

### Check Web App Details

```
az webapp show \
  --resource-group rg-ecommerce-dev \
  --name ecommerce-webapp-unique
```

### App Service Deployment Slots

Deployment slots provide separate environments for an App Service application.

Example:

- Production
- Staging
- Testing

A typical deployment process:

1. Deploy the new application version to staging.
2. Test the application.
3. Perform validation.
4. Swap staging with production.
5. Monitor the application after deployment.

This helps reduce application downtime during releases.

### Scaling in App Service

**Scale Up:** Increase the App Service Plan tier or instance capacity.

**Scale Out:** Increase the number of application instances.

### Azure App Service vs Azure VM

| Azure App Service                  | Azure VM                              |
| ---------------------------------- | ------------------------------------- |
| PaaS                               | IaaS                                  |
| Azure manages the platform         | Customer manages the OS and platform  |
| Less infrastructure administration | More infrastructure control           |
| Suitable for web apps and APIs     | Suitable for custom server workloads  |
| Built-in deployment slots          | Requires separate deployment strategy |

### Interview Questions

**Q1. What is Azure App Service?**

Azure App Service is a PaaS service used to host web applications and APIs without managing the underlying virtual machines.

**Q2. What are deployment slots?**

Deployment slots are separate environments for an App Service application. We can deploy a new version to staging, test it, and swap it into production.

**Q3. What is the difference between scale up and scale out?**

Scale up increases the capacity of an instance, while scale out increases the number of instances.

---

# 7. Azure Storage

## What is Azure Storage?

Azure Storage is Microsoft's cloud storage platform used to store different types of data, including files, objects, disks, and structured key-value data.

It provides scalable, durable, and highly available storage services.

### Types of Azure Storage

**1. Blob Storage**

Blob Storage is used to store unstructured data such as:

- Images
- Videos
- Documents
- Backups
- Log files
- Application files
- Static website content

Common use cases include storing application uploads and backup files.

**2. Azure Files**

Azure Files provides managed file shares accessible using protocols such as SMB and NFS, depending on configuration and supported features.

Use cases:

- Shared application files
- Shared configuration files
- File-based application storage
- Lift-and-shift applications

**3. Queue Storage**

Queue Storage is used to store messages for asynchronous communication between application components.

Example:

An order application places an order-processing message into a queue. A background worker processes the message separately.

**4. Table Storage**

Table Storage is a NoSQL key-value store used for structured, non-relational data.

**5. Managed Disks**

Azure Managed Disks provide persistent block storage for Azure Virtual Machines.

### Azure Storage Account

A storage account provides a namespace and management boundary for supported Azure Storage services.

### Create a Storage Account

```
az storage account create \
  --name ecommerce storage123 \
  --resource-group rg-ecommerce-dev \
  --location centralindia \
  --sku Standard_LRS
```

In actual commands, the storage account name must not contain spaces. For example:

```
az storage account create \
  --name ecommercestorage123 \
  --resource-group rg-ecommerce-dev \
  --location centralindia \
  --sku Standard_LRS
```

### Create a Blob Container

```
az storage container create \
  --name appfiles \
  --account-name ecommercestorage123 \
  --auth-mode login
```

### Upload a File

```
az storage blob upload \
  --account-name ecommercestorage123 \
  --container-name appfiles \
  --name application.log \
  --file ./application.log \
  --auth-mode login
```

### List Blobs

```
az storage blob list \
  --account-name ecommercestorage123 \
  --container-name appfiles \
  --output table \
  --auth-mode login
```

### Download a Blob

```
az storage blob download \
  --account-name ecommercestorage123 \
  --container-name appfiles \
  --name application.log \
  --file ./downloaded-application.log \
  --auth-mode login
```

### Storage Redundancy Options

| Option  | Description                            |
| ------- | -------------------------------------- |
| LRS     | Locally redundant storage              |
| ZRS     | Zone-redundant storage                 |
| GRS     | Geo-redundant storage                  |
| GZRS    | Geo-zone-redundant storage             |
| RA-GRS  | Read-access geo-redundant storage      |
| RA-GZRS | Read-access geo-zone-redundant storage |

The correct redundancy option depends on availability, disaster recovery, region support, and cost requirements.

### Azure Storage in DevOps

- Store build artifacts.
- Store application logs.
- Store backups.
- Maintain Terraform remote state in Azure Blob Storage.
- Share deployment packages.
- Store application upload files.

### Interview Questions

**Q1. What is Azure Blob Storage?**

Blob Storage is an object storage service used to store unstructured data such as images, videos, documents, logs, and backups.

**Q2. What is the difference between Blob Storage and Azure Files?**

Blob Storage is object storage, while Azure Files provides managed file shares accessible through supported file-sharing protocols.

**Q3. What is LRS?**

Locally Redundant Storage maintains multiple copies of data within a single physical location in the primary region.

**Q4. Can Azure Storage be used for Terraform state?**

Yes. Terraform supports Azure Blob Storage as a remote backend for storing state files. The backend also supports state locking and consistency mechanisms.

---

# 8. Azure Key Vault

## What is Azure Key Vault?

Azure Key Vault is a cloud service used to securely store and manage sensitive information.

It helps protect application secrets and cryptographic material.

### What Can We Store in Key Vault?

1. **Secrets:** Passwords, API keys, connection strings, and tokens.
2. **Keys:** Cryptographic keys used for encryption and decryption.
3. **Certificates:** SSL/TLS certificates and other supported certificates.

### Why Do We Use Key Vault?

Without Key Vault, developers may store passwords or API keys in:

- Source code
- Configuration files
- Pipeline YAML files
- Environment files
- Application repositories

This creates security risks.

With Key Vault, secrets are centrally managed and accessed through authorized identities.

### Create a Key Vault

```
az keyvault create \
  --name ecommerce-kv-123 \
  --resource-group rg-ecommerce-dev \
  --location centralindia
```

### Store a Secret

```
az keyvault secret set \
  --vault-name ecommerce-kv-123 \
  --name DatabasePassword \
  --value "Replace-With-A-Secure-Secret"
```

Use a secure secret-handling process instead of putting actual passwords directly into shell history or scripts.

### Retrieve a Secret

```
az keyvault secret show \
  --vault-name ecommerce-kv-123 \
  --name DatabasePassword \
  --query value \
  --output tsv
```

Only identities with the required permissions should be able to retrieve secrets.

### Key Vault Integration with Azure DevOps

Azure DevOps can integrate with Azure Key Vault using an Azure Resource Manager service connection and the appropriate permissions.

Typical process:

1. Create a Key Vault.
2. Store application secrets.
3. Configure an Azure service connection.
4. Grant the required identity permission to read secrets.
5. Link Key Vault to a variable group or retrieve secrets in a pipeline task.
6. Use secrets during deployment without hardcoding them in YAML.

### Example Azure Pipeline Integration

```
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: AzureKeyVault@2
  inputs:
    azureSubscription: 'Azure-Service-Connection'
    KeyVaultName: 'ecommerce-kv-123'
    SecretsFilter: 'DatabasePassword'
    RunAsPreJob: true

- script: |
    echo "Application deployment started"
  displayName: 'Deploy Application'
```

The secret becomes available as a pipeline variable. Avoid printing secret values in logs.

### Authentication Methods

Azure Key Vault supports identity-based access, including:

- Managed identities
- Microsoft Entra ID service principals
- Workload identity federation in supported integrations

Prefer managed identities or workload identity federation over long-lived credentials where possible.

### Interview Questions

**Q1. What is Azure Key Vault?**

Azure Key Vault is a security service used to securely store and manage secrets, keys, and certificates.

**Q2. How do you integrate Key Vault with Azure DevOps?**

I configure an Azure service connection, grant the required identity access to Key Vault, and use the AzureKeyVault task or a Key Vault-linked variable group to retrieve secrets during pipeline execution.

**Q3. Why should we not store passwords in Git?**

Storing passwords in Git exposes sensitive information through source code history and repository access. Secrets should be stored in a secure secret-management service such as Azure Key Vault.

---

# 9. Azure Monitor

## What is Azure Monitor?

Azure Monitor is Microsoft's monitoring platform used to collect, analyze, and act on telemetry from Azure resources, applications, and supported environments.

It helps monitor infrastructure health, performance, availability, and operational issues.

### What Can We Monitor?

- Virtual Machines
- AKS clusters
- Storage Accounts
- App Services
- Network resources
- Application performance
- Resource utilization
- Logs and metrics

### Important Azure Monitor Components

**1. Metrics**

Metrics are numerical measurements collected over time.

Examples:

- CPU utilization
- Memory utilization, when available through supported monitoring integrations
- Network traffic
- Disk I/O
- Request count
- Availability measurements

**2. Logs**

Logs contain detailed records about events and application or infrastructure activity.

Examples:

- Application logs
- VM logs
- Kubernetes logs
- Security events
- System events

**3. Log Analytics Workspace**

A Log Analytics Workspace stores and allows querying of log data using Kusto Query Language (KQL).

**4. Alerts**

Alerts notify teams when a condition is met.

Examples:

- CPU usage exceeds a configured threshold.
- VM becomes unavailable.
- Application failure rate increases.
- AKS node reports an unhealthy state.

**5. Dashboards and Workbooks**

Dashboards and workbooks help visualize monitoring information and operational metrics.

### Example: Azure Monitor Alert

Suppose a production VM experiences high CPU utilization.

We can configure an alert:

- Resource: Production VM
- Metric: Percentage CPU
- Condition: Greater than 80%
- Evaluation period: Configured time window
- Action: Email or action group notification

### Query Logs Using KQL

Example query to view recent records:

```
Heartbeat
| where TimeGenerated > ago(1h)
| summarize Count=count() by Computer
```

Example query for failed requests in an Application Insights workspace-based table:

```
AppRequests
| where TimeGenerated > ago(24h)
| where Success == false
| project TimeGenerated, Name, ResultCode, DurationMs
| order by TimeGenerated desc
```

Available tables depend on the configured data source and workspace.

### Azure Monitor in DevOps

- Monitor application health after deployment.
- Track CPU, memory, and network metrics.
- Configure alerts for production environments.
- Investigate application failures.
- Monitor AKS cluster health.
- Create dashboards for operational visibility.
- Integrate alerts with incident-management workflows.

### Interview Questions

**Q1. What is Azure Monitor?**

Azure Monitor is a monitoring platform used to collect, analyze, and visualize metrics and logs from Azure resources and applications.

**Q2. What is the difference between metrics and logs?**

Metrics are numerical measurements collected over time, while logs contain detailed event records that help investigate system and application behavior.

**Q3. What is Log Analytics Workspace?**

It is a centralized workspace used to store and query log data using KQL.

**Q4. How do you monitor CPU utilization of an Azure VM?**

I use Azure Monitor metrics to view the Percentage CPU metric and configure an alert when CPU utilization exceeds a defined threshold.

---

# 10. Application Insights

## What is Application Insights?

Application Insights is an Application Performance Management (APM) feature of Azure Monitor.

It helps developers and DevOps engineers monitor application performance, availability, failures, and user requests.

### Features of Application Insights

- Request tracking
- Response-time monitoring
- Exception tracking
- Dependency tracking
- Application availability tests
- Distributed tracing
- Application performance analysis
- Live metrics
- Application maps

### What Can We Monitor?

**1. Requests**

Tracks incoming application requests.

Examples:

- API calls
- HTTP requests
- Web requests

**2. Dependencies**

Tracks calls made by the application to external services.

Examples:

- Database calls
- External APIs
- Storage services
- Other backend services

**3. Exceptions**

Tracks application errors and exceptions.

**4. Performance**

Helps identify slow requests, high response times, and performance bottlenecks.

**5. Availability**

Availability tests check whether an application endpoint is responding as expected.

### Application Insights Architecture

```
User
 |
 v
Application
 |
 |---- Requests
 |
 |---- Dependencies
 |
 |---- Exceptions
 |
 v
Application Insights
 |
 v
Azure Monitor
 |
 v
Dashboards / Alerts / Logs
```

### Enable Application Insights

Application Insights can be created through the Azure Portal or CLI.

```
az monitor app-insights component create \
  --app ecommerce-insights \
  --location centralindia \
  --resource-group rg-ecommerce-dev \
  --application-type web
```

### Example KQL Queries

**View Failed Requests**

```
AppRequests
| where TimeGenerated > ago(24h)
| where Success == false
| project TimeGenerated, Name, ResultCode
| order by TimeGenerated desc
```

**View Slow Requests**

```
AppRequests
| where TimeGenerated > ago(1h)
| where DurationMs > 3000
| project TimeGenerated, Name, DurationMs
| order by DurationMs desc
```

**View Exceptions**

```
AppExceptions
| where TimeGenerated > ago(24h)
| project TimeGenerated, ExceptionType, ProblemId
| order by TimeGenerated desc
```

These queries assume workspace-based Application Insights data is available in the queried workspace.

### Azure Monitor vs Application Insights

| Azure Monitor                            | Application Insights                                    |
| ---------------------------------------- | ------------------------------------------------------- |
| Broad monitoring platform                | Application performance monitoring capability           |
| Monitors infrastructure and applications | Focuses on application behavior and performance         |
| Collects metrics and logs                | Tracks requests, dependencies, exceptions, and traces   |
| Supports resource alerts                 | Supports application-focused investigation and alerting |

### Interview Questions

**Q1. What is Application Insights?**

Application Insights is an APM feature of Azure Monitor used to monitor application performance, requests, dependencies, exceptions, and availability.

**Q2. What is distributed tracing?**

Distributed tracing follows a request as it moves across multiple services. It helps identify where delays or failures occur in a distributed application.

**Q3. How do you troubleshoot a slow application using Application Insights?**

I analyze request duration, dependency performance, exceptions, and distributed traces to identify which application component or external dependency is causing the delay.

---

# 11. Azure CLI

## What is Azure CLI?

Azure CLI is a command-line tool used to create, manage, and automate Azure resources.

It is useful for DevOps engineers because it allows infrastructure management through scripts and CI/CD pipelines.

### Install and Verify Azure CLI

```
az version
```

### Login to Azure

```
az login
```

For environments that support device-code authentication:

```
az login --use-device-code
```

### Check Current Account

```
az account show
```

### List Subscriptions

```
az account list --output table
```

### Select Subscription

```
az account set \
  --subscription "<SUBSCRIPTION_ID>"
```

### Create a Resource Group

```
az group create \
  --name rg-demo \
  --location centralindia
```

### List Virtual Machines

```
az vm list --output table
```

### Create a Storage Account

```
az storage account create \
  --name demostorage123 \
  --resource-group rg-demo \
  --location centralindia \
  --sku Standard_LRS
```

### Check AKS Clusters

```
az aks list --output table
```

### Delete a Resource Group

```
az group delete \
  --name rg-demo \
  --yes
```

### Azure CLI in Azure DevOps Pipeline

Azure CLI can be used in Azure Pipelines through the AzureCLI\@2 task.

Example:

```
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: AzureCLI@2
  displayName: 'Check Azure Account'
  inputs:
    azureSubscription: 'Azure-Service-Connection'
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      az account show
      az group list --output table
```

### Common Azure CLI Commands

| Command                   | Purpose                   |
| ------------------------- | ------------------------- |
| `az login`                | Authenticate to Azure     |
| `az account show`         | Show current subscription |
| `az account list`         | List subscriptions        |
| `az group create`         | Create resource group     |
| `az vm list`              | List VMs                  |
| `az aks list`             | List AKS clusters         |
| `az storage account list` | List storage accounts     |
| `az acr list`             | List container registries |
| `az keyvault list`        | List Key Vaults           |
| `az logout`               | Sign out                  |

### Interview Questions

**Q1. What is Azure CLI?**

Azure CLI is a cross-platform command-line tool used to manage Azure resources through commands and automation scripts.

**Q2. How do you use Azure CLI in a CI/CD pipeline?**

I use an Azure service connection with the AzureCLI\@2 task to authenticate to Azure and execute commands for infrastructure provisioning, deployment, and resource management.

**Q3. What is the difference between Azure CLI and Azure Portal?**

Azure Portal is a graphical interface, while Azure CLI is a command-line interface that is particularly useful for scripting and automation.

---

# 12. Azure PowerShell

## What is Azure PowerShell?

Azure PowerShell is a collection of PowerShell modules used to manage Azure resources through PowerShell commands called cmdlets.

It is commonly used for:

- Infrastructure automation
- Resource provisioning
- VM management
- Storage management
- User and access management
- Operational scripts
- CI/CD automation

### Install Azure PowerShell

```
Install-Module -Name Az -Repository PSGallery -Force
```

### Import Azure Module

```
Import-Module Az
```

### Login to Azure

```
Connect-AzAccount
```

### Check Current Subscription

```
Get-AzContext
```

### List Subscriptions

```
Get-AzSubscription
```

### Select Subscription

```
Set-AzContext -SubscriptionId "<SUBSCRIPTION_ID>"
```

### Create Resource Group

```
New-AzResourceGroup `
  -Name "rg-demo" `
  -Location "CentralIndia"
```

### List Resource Groups

```
Get-AzResourceGroup
```

### List Virtual Machines

```
Get-AzVM
```

### Start a VM

```
Start-AzVM `
  -ResourceGroupName "rg-demo" `
  -Name "demo-vm"
```

### Stop and Deallocate a VM

```
Stop-AzVM `
  -ResourceGroupName "rg-demo" `
  -Name "demo-vm" `
  -Force
```

### Create a Storage Account

```
New-AzStorageAccount `
  -ResourceGroupName "rg-demo" `
  -Name "demostorage123" `
  -Location "CentralIndia" `
  -SkuName "Standard_LRS"
```

### Azure PowerShell in CI/CD

Azure PowerShell can be used in an Azure DevOps pipeline through the AzurePowerShell\@5 task.

Example:

```
trigger:
- main

pool:
  vmImage: windows-latest

steps:
- task: AzurePowerShell@5
  displayName: 'List Resource Groups'
  inputs:
    azureSubscription: 'Azure-Service-Connection'
    ScriptType: InlineScript
    Inline: |
      Get-AzResourceGroup
    azurePowerShellVersion: LatestVersion
```

The service connection must have the required permissions to perform the requested operations.

### Azure CLI vs Azure PowerShell

| Azure CLI                                         | Azure PowerShell                                  |
| ------------------------------------------------- | ------------------------------------------------- |
| Uses commands beginning with `az`                 | Uses PowerShell cmdlets                           |
| Cross-platform                                    | Cross-platform with supported PowerShell versions |
| Useful for shell-based automation                 | Useful for PowerShell-based automation            |
| Example: `az group list`                          | Example: `Get-AzResourceGroup`                    |
| Uses Bash, PowerShell, and other supported shells | Uses PowerShell syntax and scripting              |

### Interview Questions

**Q1. What is Azure PowerShell?**

Azure PowerShell is a set of PowerShell modules used to manage Azure resources using cmdlets.

**Q2. What is the difference between Azure CLI and Azure PowerShell?**

Azure CLI uses `az` commands and is convenient for shell-based automation. Azure PowerShell uses PowerShell cmdlets and is useful when building PowerShell automation scripts.

**Q3. Can we use Azure PowerShell in Azure DevOps pipelines?**

Yes. We can use the AzurePowerShell\@5 task with an Azure service connection to execute PowerShell scripts against Azure resources.

---

# 13. Azure Cloud Integration – End-to-End DevOps Scenario

## Scenario: Deploying a Containerized Application to AKS

Suppose a company has a Java-based e-commerce application.

The company wants to automate application build, containerization, deployment, and monitoring using Azure services.

### Architecture

```
             Developer
                 |
                 v
          GitHub / Azure Repos
                 |
                 v
           Azure Pipelines
                 |
                 v
           Maven Build
                 |
                 v
          Docker Image Build
                 |
                 v
        Image Vulnerability Scan
                 |
                 v
       Azure Container Registry
                 |
                 v
       Azure Kubernetes Service
                 |
                 v
         Kubernetes Deployment
                 |
                 v
             Application
                 |
       ---------------------
       |                   |
       v                   v
  Azure Monitor     Application Insights
       |                   |
       v                   v
    Alerts             APM Metrics
```

### Implementation Steps

**Step 1: Create Resource Group**

```
az group create \
  --name rg-ecommerce-prod \
  --location centralindia
```

**Step 2: Create Azure Container Registry**

```
az acr create \
  --resource-group rg-ecommerce-prod \
  --name ecommerceprodacr123 \
  --sku Standard
```

**Step 3: Create AKS Cluster**

```
az aks create \
  --resource-group rg-ecommerce-prod \
  --name ecommerce-prod-aks \
  --node-count 2 \
  --generate-ssh-keys
```

**Step 4: Configure AKS Access to ACR**

```
az aks update \
  --resource-group rg-ecommerce-prod \
  --name ecommerce-prod-aks \
  --attach-acr ecommerceprodacr123
```

**Step 5: Build Docker Image**

```
docker build -t ecommerce-app:v1 .
```

**Step 6: Login to ACR**

```
az acr login --name ecommerceprodacr123
```

**Step 7: Tag Docker Image**

```
docker tag ecommerce-app:v1 \
  ecommerceprodacr123.azurecr.io/ecommerce-app:v1
```

**Step 8: Push Image to ACR**

```
docker push \
  ecommerceprodacr123.azurecr.io/ecommerce-app:v1
```

**Step 9: Connect to AKS**

```
az aks get-credentials \
  --resource-group rg-ecommerce-prod \
  --name ecommerce-prod-aks
```

**Step 10: Deploy Application**

Example Kubernetes Deployment:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ecommerce-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ecommerce-app
  template:
    metadata:
      labels:
        app: ecommerce-app
    spec:
      containers:
        - name: ecommerce-app
          image: ecommerceprodacr123.azurecr.io/ecommerce-app:v1
          ports:
            - containerPort: 8080
```

Apply the manifest:

```
kubectl apply -f deployment.yaml
```

**Step 11: Verify Deployment**

```
kubectl get deployments
kubectl get pods
kubectl describe deployment ecommerce-app
```

**Step 12: Configure Monitoring**

Use Azure Monitor and Application Insights to monitor:

- AKS cluster health
- Node resource utilization
- Application response time
- Failed requests
- Application exceptions
- Container logs
- Application availability

**Step 13: Secure Application Secrets**

Store database passwords and API keys in Azure Key Vault. Configure the application or workload to access secrets using an appropriate identity-based integration.

---

# 14. Azure Services and AWS Equivalents

As an AWS DevOps Engineer, it is useful to understand the equivalent services across Azure and AWS.

| Azure Service            | AWS Equivalent                         | Purpose                                  |
| ------------------------ | -------------------------------------- | ---------------------------------------- |
| Azure Resource Groups    | AWS Resource Groups                    | Resource organization                    |
| Azure Virtual Machines   | Amazon EC2                             | Virtual servers                          |
| Azure Kubernetes Service | Amazon EKS                             | Managed Kubernetes                       |
| Azure Container Registry | Amazon ECR                             | Container image registry                 |
| Azure App Service        | AWS Elastic Beanstalk / App Runner     | Managed application hosting              |
| Azure Blob Storage       | Amazon S3                              | Object storage                           |
| Azure Files              | Amazon EFS / FSx                       | Managed file storage                     |
| Azure Managed Disks      | Amazon EBS                             | Block storage                            |
| Azure Key Vault          | AWS Secrets Manager / KMS              | Secrets and cryptographic key management |
| Azure Monitor            | Amazon CloudWatch                      | Monitoring and observability             |
| Application Insights     | CloudWatch Application Signals / X-Ray | Application monitoring and tracing       |
| Azure CLI                | AWS CLI                                | Command-line management                  |
| Azure PowerShell         | AWS Tools for PowerShell               | PowerShell-based cloud management        |

**Important:** These are functional comparisons, not exact one-to-one replacements. For example, Azure Key Vault combines capabilities that may map to AWS Secrets Manager and AWS KMS.

---

# 15. Important Azure Cloud Integration Interview Questions

### Q1. How do you integrate Azure services with Azure DevOps?

I use Azure service connections to authenticate pipelines with Azure. Depending on the requirement, I integrate services such as Azure VMs, ACR, AKS, Key Vault, Storage Accounts, and App Services into CI/CD workflows.

### Q2. How do you deploy an application to Azure?

I configure a CI/CD pipeline, build and test the application, package it, and deploy it to the target Azure service, such as App Service, VM, or AKS. I then verify the deployment and monitor application health.

### Q3. How do you securely manage application credentials?

I store credentials in Azure Key Vault and allow authorized pipeline or application identities to retrieve them. I avoid hardcoding secrets in source code or pipeline YAML.

### Q4. How do you deploy Docker images to AKS?

I build the Docker image, scan it, push it to ACR, configure AKS registry access, and deploy it using Kubernetes manifests or Helm charts.

### Q5. How do you monitor an Azure application?

I use Azure Monitor for infrastructure metrics and logs and Application Insights for application requests, dependencies, exceptions, and performance analysis. I configure alerts for critical conditions.

### Q6. What is the role of Azure CLI in DevOps?

Azure CLI helps automate Azure resource management. It can be used in pipelines to create resource groups, manage VMs, configure AKS, deploy applications, and perform other cloud operations.

### Q7. What is the difference between IaaS, PaaS, and SaaS?

| Model | Description                                                  | Azure Example          |
| ----- | ------------------------------------------------------------ | ---------------------- |
| IaaS  | Provides infrastructure such as VMs, storage, and networking | Azure Virtual Machines |
| PaaS  | Provides a managed application platform                      | Azure App Service      |
| SaaS  | Provides ready-to-use software over the internet             | Microsoft 365          |

### Q8. How do you manage infrastructure across multiple environments?

I maintain separate configurations for development, testing, staging, and production. I use Terraform or Bicep for infrastructure provisioning and Azure Pipelines for controlled deployments. I also apply environment-specific access controls and approvals.

### Q9. How do you troubleshoot an application that is not accessible in Azure?

I check:

1. Application and deployment status.
2. VM or App Service health.
3. AKS Pod and Service status, if applicable.
4. Network Security Groups and firewall rules.
5. DNS configuration.
6. Load balancer or ingress configuration.
7. Application logs.
8. Azure Monitor metrics.
9. Application Insights exceptions and failed requests.

### Q10. How do you reduce Azure cloud costs?

I use appropriate VM sizes, stop or deallocate unused VMs, configure autoscaling, choose suitable storage tiers, remove unused resources, monitor spending, and use cost-management reports to identify unnecessary expenditure.

---

# 16. Best Practices for Azure Cloud Integration

1. Use consistent resource naming conventions.
2. Separate resources by environment.
3. Use Terraform or Bicep for repeatable infrastructure provisioning.
4. Apply least-privilege access using Azure RBAC.
5. Prefer managed identities and workload identity federation over long-lived credentials.
6. Store secrets in Azure Key Vault.
7. Use private endpoints and network restrictions where appropriate.
8. Enable monitoring for critical infrastructure and applications.
9. Configure alerts for production workloads.
10. Use immutable Docker image tags instead of relying on `latest`.
11. Scan container images before deployment.
12. Use deployment slots for suitable App Service release workflows.
13. Configure backups and disaster recovery according to business requirements.
14. Use resource locks to protect critical resources where appropriate.
15. Review Azure cost reports regularly.
16. Use separate service connections and permissions for different environments.
17. Protect production deployments with approvals and checks.
18. Avoid exposing credentials in pipeline logs.
19. Keep infrastructure configuration in version control.
20. Test rollback and recovery procedures.

---

# 17. Hands-On Practice Checklist

- Create an Azure Resource Group.
- Create a Linux Virtual Machine.
- Connect to the VM using SSH.
- Start, stop, and deallocate the VM.
- Create an Azure Storage Account.
- Create a Blob Container.
- Upload and download a file.
- Create an Azure Key Vault.
- Store and retrieve a test secret securely.
- Create an Azure Container Registry.
- Build and push a Docker image to ACR.
- Create an AKS cluster.
- Connect to AKS using kubectl.
- Deploy an application to AKS.
- Configure AKS access to ACR.
- Create an Azure App Service.
- Deploy an application to App Service.
- Create an Application Insights resource.
- Explore Azure Monitor metrics and logs.
- Write basic KQL queries.
- Create a CPU utilization alert.
- Execute Azure CLI commands.
- Execute Azure PowerShell commands.
- Integrate Azure services with an Azure DevOps pipeline.

---

# 18. Quick Revision

| Topic                | Key Point                                          |
| -------------------- | -------------------------------------------------- |
| Resource Group       | Logical container for Azure resources              |
| Virtual Machine      | Cloud-based virtual server                         |
| AKS                  | Managed Kubernetes service                         |
| ACR                  | Private container image registry                   |
| App Service          | Managed platform for web applications              |
| Blob Storage         | Object storage for unstructured data               |
| Azure Files          | Managed file shares                                |
| Key Vault            | Secure storage for secrets, keys, and certificates |
| Azure Monitor        | Infrastructure and application monitoring platform |
| Application Insights | Application performance monitoring                 |
| Azure CLI            | Command-line Azure management                      |
| Azure PowerShell     | PowerShell-based Azure management                  |

**Interview Preparation Priority:**

For an Azure DevOps Engineer or AWS DevOps Engineer interview, focus especially on:

1. Resource Groups and Virtual Machines
2. AKS and Kubernetes integration
3. ACR and Docker image management
4. Azure Storage
5. Key Vault and secret management
6. Azure Monitor and Application Insights
7. Azure CLI and PowerShell automation
8. Azure DevOps CI/CD integration

These topics help demonstrate how cloud infrastructure, containerization, security, deployment automation, and monitoring work together in a real-world DevOps environment.
