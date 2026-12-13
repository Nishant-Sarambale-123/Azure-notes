# **1. Azure Cloud Fundamentals – Complete Interview Preparation Notes**

These notes cover all the Azure Cloud Fundamentals topics from an **Azure DevOps Engineer / AWS DevOps Engineer / Cloud Engineer interview perspective**.

The focus is on:

- Understanding Azure concepts.
- Real-world DevOps applications.
- Practical Azure CLI and PowerShell commands.
- Scenario-based interview questions.
- Differences between important Azure services.

# **1. What is Microsoft Azure?**

**Microsoft Azure** is a cloud computing platform provided by Microsoft. It offers services to build, deploy, manage, and monitor applications and infrastructure through Microsoft's global network of data centers.

Instead of purchasing and maintaining physical servers, organizations can use Azure resources on a pay-as-you-go basis.

### **Key Azure services**

| Category               | Azure Services                                |
| ---------------------- | --------------------------------------------- |
| Compute                | Virtual Machines, VM Scale Sets, App Services |
| Networking             | Virtual Network, Load Balancer, VPN Gateway   |
| Storage                | Blob Storage, Azure Files, Managed Disks      |
| Containers             | AKS, Azure Container Instances                |
| Container Registry     | Azure Container Registry (ACR)                |
| Database               | Azure SQL, Cosmos DB                          |
| Security               | Microsoft Entra ID, Key Vault                 |
| Monitoring             | Azure Monitor, Log Analytics                  |
| DevOps                 | Azure DevOps, GitHub Actions                  |
| Infrastructure as Code | ARM Templates, Bicep, Terraform               |

### **Important features**

1. Scalability – Increase or decrease resources based on demand.
2. High Availability – Distribute workloads across availability zones.
3. Security – Identity management, encryption, RBAC and network security.
4. Disaster Recovery – Recover applications after failures.
5. Pay-as-you-go – Pay for consumed resources.
6. Automation – Automate infrastructure using Terraform, ARM and Azure CLI.

### **Real-time DevOps example**

Suppose an organization hosts a Java application on Azure.

The DevOps workflow could be:

1. Developer pushes code to GitHub.
2. Azure Pipeline triggers automatically.
3. Maven builds the application.
4. SonarQube performs code-quality analysis.
5. Docker builds the container image.
6. Image is pushed to Azure Container Registry (ACR).
7. Application is deployed to Azure Kubernetes Service (AKS).
8. Azure Monitor and Grafana monitor application health.

### **Interview Questions**

**Q1. What is Microsoft Azure?**

Microsoft Azure is Microsoft's cloud computing platform that provides services such as virtual machines, networking, storage, databases, Kubernetes, security, and monitoring. It allows organizations to build and manage infrastructure without maintaining physical data centers.

**Q2. Why do companies use Azure?**

- Reduced infrastructure costs.
- Scalability and flexibility.
- Global availability.
- Security and compliance.
- Disaster recovery.
- Integration with Microsoft technologies.

**Q3. What is the difference between Azure and traditional infrastructure?**

Traditional infrastructure requires organizations to purchase, configure, and maintain physical servers. Azure provides cloud-based infrastructure that can be provisioned and managed on demand.

# **2. Cloud Computing Concepts**

### **What is Cloud Computing?**

Cloud computing is the delivery of computing services such as servers, storage, networking, databases, and software over the internet.

Instead of purchasing physical infrastructure, organizations rent computing resources from cloud providers.

### **Important cloud computing concepts**

**1. On-demand self-service**

Users can create resources such as VMs, storage accounts, and databases whenever required without contacting the cloud provider.

**2. Scalability**

The ability to increase or decrease infrastructure capacity based on requirements.

Example: Increasing the number of application servers during high traffic.

**3. Elasticity**

The ability to automatically scale resources up and down depending on workload demand.

Example: Automatically increasing AKS node capacity when workloads increase, subject to configured autoscaling limits.

**4. High Availability**

Ensuring applications remain available even when some infrastructure components fail.

Example: Deploying application instances across multiple Availability Zones.

**5. Fault Tolerance**

The ability of a system to continue operating even when one or more components fail.

**6. Disaster Recovery**

Recovering applications and data after major failures.

Example: Restoring Azure workloads in another region.

**7. Pay-as-you-go**

Customers pay based on their resource consumption.

**8. Resource Pooling**

Cloud providers share underlying infrastructure across multiple customers while maintaining logical isolation.

### **Scalability vs Elasticity**

| Scalability                           | Elasticity                                      |
| ------------------------------------- | ----------------------------------------------- |
| Ability to handle increased workloads | Automatically adjusts resources based on demand |
| Can be manual or automatic            | Usually dynamic and automatic                   |
| Focuses on capacity growth            | Focuses on matching capacity to demand          |
| Example: Increasing VM size           | Example: Autoscaling VM instances               |

### **CapEx vs OpEx**

**CapEx (Capital Expenditure)**

- Purchasing physical servers.
- Buying networking equipment.
- Building data centers.
- Large upfront investment.

**OpEx (Operational Expenditure)**

- Paying monthly cloud bills.
- Paying for storage consumption.
- Paying for VM usage.
- Paying for managed cloud services.

### **Interview Questions**

**Q1. What is cloud computing?**

Cloud computing is the delivery of IT resources over the internet, allowing organizations to use computing infrastructure, storage, networking, and software without purchasing and maintaining physical hardware.

**Q2. What is elasticity?**

Elasticity is the ability to automatically increase or decrease cloud resources based on workload requirements.

**Q3. What is high availability?**

High availability ensures that an application remains accessible with minimal downtime by distributing workloads across redundant infrastructure.

**Q4. What is the difference between high availability and disaster recovery?**

High availability minimizes downtime during infrastructure failures. Disaster recovery focuses on restoring applications and data after major disruptions.

# **3. IaaS, PaaS and SaaS**

These are the three major cloud service models.

[B2B SaaS Meaning: Definition, Examples & 2026 Guide](https://images.openai.com/static-rsc-4/FcimlgrSyU8Ex5RuRd4BwoRXpjyy4mOZy9_J9avoewYcWrIQsDCdd2hN2GlCXfnvmYPxtIPNcBz_fV9aeu97vdNKgfgIkOoXE7qpMPhAZ7DFQWRkRe4IHIM1MczQ6axlMSeVefQ_TLbDFqUuGH9vCVIhUeDZstyv4fXpoTRRwSM?purpose=inline)

[prospeo.io](https://prospeo.io/s/b2b-saas-meaning?utm_source=chatgpt.com)

## **3.1 IaaS – Infrastructure as a Service**

IaaS provides virtualized infrastructure such as:

- Virtual Machines.
- Storage.
- Networking.
- Virtual Networks.
- Load Balancers.

The customer manages the operating system, middleware, runtime, applications, and data.

**Azure examples:**

- Azure Virtual Machines.
- Azure Virtual Network.
- Azure Managed Disks.

**Real-time example:**

A company creates an Ubuntu VM in Azure, installs Docker, configures Jenkins, and deploys applications.

The cloud provider manages physical hardware, while the customer manages the operating system and software.

## **3.2 PaaS – Platform as a Service**

PaaS provides a managed platform to develop, deploy, and run applications without managing the underlying infrastructure.

**Azure examples:**

- Azure App Service.
- Azure SQL Database.
- Azure Functions.

**Real-time example:**

A developer deploys a Java application directly to Azure App Service.

Microsoft manages the underlying servers, operating system, and platform infrastructure.

The developer focuses on application code and configuration.

## **3.3 SaaS – Software as a Service**

SaaS provides ready-to-use software over the internet.

Users don't need to install or manage the underlying infrastructure.

**Examples:**

- Microsoft 365.
- Outlook Online.
- Salesforce.
- Microsoft Teams.

### **IaaS vs PaaS vs SaaS**

| Feature        | IaaS                        | PaaS                  | SaaS                  |
| -------------- | --------------------------- | --------------------- | --------------------- |
| Full form      | Infrastructure as a Service | Platform as a Service | Software as a Service |
| Infrastructure | Provider managed            | Provider managed      | Provider managed      |
| OS management  | Customer                    | Provider              | Provider              |
| Application    | Customer                    | Customer              | Provider              |
| Control        | High                        | Medium                | Low                   |
| Example        | Azure VM                    | App Service           | Microsoft 365         |

### **Interview Questions**

**Q1. Explain IaaS, PaaS, and SaaS with examples.**

IaaS provides infrastructure such as virtual machines and networking. PaaS provides a managed platform for deploying applications. SaaS provides ready-to-use software over the internet.

For example, Azure VM is IaaS, Azure App Service is PaaS, and Microsoft 365 is SaaS.

**Q2. Which service model gives the customer maximum control?**

IaaS gives customers more control because they manage the operating system, middleware, runtime, applications, and data.

**Q3. Is AKS IaaS or PaaS?**

AKS is a managed Kubernetes service. It is generally considered a managed container orchestration platform. Microsoft manages the Kubernetes control plane, while customers remain responsible for their workloads and selected cluster infrastructure configuration.

# **4. Public, Private and Hybrid Cloud**

Cloud deployment models describe how cloud infrastructure is deployed and accessed.

[Cloud Computing Fundamentals & Architecture - Wasil Zafar](https://images.openai.com/static-rsc-4/N-zSlTshbNoVfBrXwU2MAxHPNar2mIK3HZPa0CWTmxK9g_N2WPC2fnJWTw-_55upIFNKfCti-HO-aI7QPeesbEE9NsyEBTl4xe1WMwxOwfJ3ONEpaE5rV2d1JP1jR5kUNBc8k2wBzFMDuqf5ScKHW9M5fKJJVHGcEIpYBZmz95s?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/cloud-computing/cloud-computing-fundamentals-architecture.html?utm_source=chatgpt.com)

## **4.1 Public Cloud**

Public cloud infrastructure is provided by third-party cloud providers over the internet.

Examples:

- Microsoft Azure.
- AWS.
- Google Cloud Platform.

**Advantages:**

- No need to purchase physical hardware.
- Flexible scalability.
- Pay-as-you-go pricing.
- Global infrastructure.

**Example:**

A company hosts its application on Azure Virtual Machines and Azure SQL Database.

## **4.2 Private Cloud**

Private cloud infrastructure is dedicated to a single organization.

It may be hosted within the organization's own data center or by a service provider.

**Advantages:**

- Greater control.
- Custom security configurations.
- Dedicated infrastructure.
- Greater control over compliance requirements.

**Example:**

A banking organization maintains its own private cloud infrastructure for sensitive workloads.

## **4.3 Hybrid Cloud**

Hybrid cloud combines public cloud and private infrastructure.

Organizations can run sensitive workloads in private infrastructure while using public cloud services for scalable applications.

**Example:**

A bank stores sensitive customer information in its private data center while hosting its customer-facing application on Azure.

### **Public vs Private vs Hybrid Cloud**

| Feature        | Public                           | Private                    | Hybrid                      |
| -------------- | -------------------------------- | -------------------------- | --------------------------- |
| Infrastructure | Shared underlying infrastructure | Dedicated                  | Combination                 |
| Cost           | Generally lower upfront cost     | Higher infrastructure cost | Depends on architecture     |
| Scalability    | High                             | Depends on capacity        | High                        |
| Control        | Less direct control              | Greater control            | Combined                    |
| Example        | Azure                            | Private data center        | Azure + private data center |

### **Interview Questions**

**Q1. What is hybrid cloud?**

Hybrid cloud combines public cloud services with private cloud or on-premises infrastructure, allowing organizations to distribute workloads according to security, compliance, and business requirements.

**Q2. Why do banks prefer hybrid cloud?**

Banks may use hybrid cloud to keep certain sensitive workloads in controlled environments while using public cloud services for scalability, analytics, and application hosting.

**Q3. Is Azure a public or private cloud?**

Azure is primarily a public cloud platform, but Microsoft also offers hybrid cloud capabilities through services such as Azure Arc and Azure Stack.

# **5. Azure Global Infrastructure**

Microsoft Azure operates a global network of data centers to provide cloud services around the world.

Its infrastructure is designed to support:

- High availability.
- Disaster recovery.
- Low latency.
- Data residency.
- Business continuity.
- Global application deployment.

### **Main components**

**1. Geography**

A geography is a defined market boundary containing one or more Azure regions.

Examples include:

- India.
- United States.
- Europe.

Geographies help meet data residency and compliance requirements.

**2. Region**

An Azure region is a geographical area containing one or more data centers connected through a dedicated regional network.

Examples:

- Central India.
- South India.
- West India.
- East US.
- West Europe.

**3. Availability Zone**

Availability Zones are physically separate locations within an Azure region.

Each zone has independent power, cooling, and networking infrastructure.

**4. Region Pair**

Some Azure regions are paired with another region in the same geography to support certain disaster recovery and platform update scenarios.

However, not every Azure region follows the traditional region-pair model.

**5. Edge Locations**

Azure uses global networking and edge infrastructure to bring certain services closer to users, helping reduce latency.

### **Real-time example**

Suppose an application is hosted in the Central India region.

To improve availability:

- Deploy application instances across multiple Availability Zones.
- Use Azure Load Balancer or Application Gateway.
- Configure database redundancy.
- Configure cross-region disaster recovery where required.

### **Interview Questions**

**Q1. What is Azure global infrastructure?**

Azure global infrastructure consists of Microsoft's worldwide network of regions, data centers, Availability Zones, and networking infrastructure that delivers cloud services.

**Q2. Why does Azure have multiple regions?**

Azure provides multiple regions to reduce latency, support data residency, improve availability, and enable disaster recovery.

**Q3. What is an Azure geography?**

An Azure geography is a defined market boundary containing one or more Azure regions, designed to meet specific data residency and compliance requirements.

# **6. Regions and Availability Zones**

## **Azure Region**

An Azure region is a geographical location where Microsoft operates cloud infrastructure.

Examples:

- Central India.
- South India.
- East US.
- West Europe.

When creating an Azure resource, you generally select a region.

For example, when creating a Virtual Machine, you can select Central India as the deployment region.

## **Availability Zones**

Availability Zones are physically separate data center locations within a supported Azure region.

Each zone has independent infrastructure.

### **Example architecture**

[Azure Availability Zones | Build5Nines](https://images.openai.com/static-rsc-4/2VKosyMOyKbaxxvEkuoI3YhOGY3748nZpvdiJ04mDgwWZcEEwwulL7nAw31SJHJ34DwNlfWaDKmFn0ZZpR8kX1WjDIVxgyzPH0W8xmacthMMXbaJnZOoyXJSTlZLxKotKEmpbYVTHADthnvwHG5OU-f5gkwo1TjeRfel0oNvY_c?purpose=inline)

[build5nines.com](https://build5nines.com/azure-availability-zones-public-preview/?utm_source=chatgpt.com)

Suppose an application runs on three virtual machines:

- VM1 – Zone 1.
- VM2 – Zone 2.
- VM3 – Zone 3.

An Azure Load Balancer distributes incoming traffic across the VMs.

If Zone 1 experiences an infrastructure failure, the remaining healthy instances can continue serving traffic.

### **Region vs Availability Zone**

| Region                                | Availability Zone                            |
| ------------------------------------- | -------------------------------------------- |
| Geographical location                 | Physically separate location within a region |
| Contains one or more data centers     | Contains one or more data centers            |
| Used for geographical deployment      | Used for fault isolation                     |
| Helps with regional disaster recovery | Helps with regional high availability        |

### **Region vs Availability Zone vs Region Pair**

- Region: Geographical location.
- Availability Zone: Isolated infrastructure within a region.
- Region Pair: Two Azure regions associated for certain platform resiliency and recovery scenarios.

### **Interview Questions**

**Q1. What happens if an Availability Zone fails?**

If an application is deployed across multiple Availability Zones with appropriate redundancy, traffic can continue through the healthy zones.

**Q2. What happens if an entire Azure region goes down?**

Workloads require a cross-region disaster recovery strategy. Depending on the architecture, resources can be failed over to another region.

**Q3. Does every Azure region support Availability Zones?**

No. Availability Zone support depends on the region and the particular Azure service.

**Q4. What is the difference between high availability and regional disaster recovery?**

High availability protects against failures within a deployment environment, such as a zone failure. Regional disaster recovery protects against larger regional outages.

# **7. Azure Resource Manager (ARM)**

Azure Resource Manager (ARM) is the deployment and management service for Azure.

It provides a unified management layer to create, update, delete, and organize Azure resources.

Whenever you create resources using Azure Portal, Azure CLI, PowerShell, or ARM templates, the request is processed through Azure Resource Manager.

### **Important ARM capabilities**

1. Resource deployment.
2. Resource management.
3. Role-Based Access Control (RBAC).
4. Resource tagging.
5. Resource locking.
6. Resource organization.
7. Infrastructure as Code.

### **ARM Templates**

ARM templates are JSON-based Infrastructure as Code (IaC) files used to deploy Azure resources.

Example:

```
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-01-01",
      "name": "mystorageaccount123",
      "location": "centralindia",
      "sku": {
        "name": "Standard_LRS"
      },
      "kind": "StorageV2",
      "properties": {}
    }
  ]
}
```

This template defines an Azure Storage Account.

### **ARM vs ARM Templates**

| ARM                                     | ARM Template                       |
| --------------------------------------- | ---------------------------------- |
| Azure management and deployment service | JSON-based IaC file                |
| Processes deployment requests           | Defines resources to deploy        |
| Provides centralized management         | Enables repeatable deployments     |
| Supports RBAC and resource management   | Supports parameterized deployments |

### **ARM vs Terraform**

| ARM Templates                 | Terraform                             |
| ----------------------------- | ------------------------------------- |
| Azure-native IaC              | Multi-cloud IaC                       |
| JSON-based                    | HCL-based                             |
| Uses Azure Resource Manager   | Uses providers                        |
| Azure focused                 | Supports Azure, AWS, GCP, etc.        |
| Azure deployment capabilities | State-based infrastructure management |

### **Interview Questions**

**Q1. What is Azure Resource Manager?**

ARM is the management layer of Azure that enables users to deploy, manage, organize, and control Azure resources through a consistent interface.

**Q2. What is an ARM template?**

An ARM template is a JSON-based Infrastructure as Code file that defines Azure resources and their configuration for automated deployment.

**Q3. Can we deploy resources using Terraform instead of ARM templates?**

Yes. Terraform uses the AzureRM provider to provision and manage Azure resources through Azure Resource Manager APIs.

**Q4. What is an ARM deployment scope?**

ARM deployments can be performed at different scopes:

- Tenant.
- Management Group.
- Subscription.
- Resource Group.

# **8. Azure Portal**

Azure Portal is a web-based graphical interface used to manage Azure services and resources.

Portal URL: [Azure Portal](https://portal.azure.com/?utm_source=chatgpt.com)

### **Important operations**

Using Azure Portal, we can:

1. Create Virtual Machines.
2. Create Storage Accounts.
3. Configure Virtual Networks.
4. Deploy Azure Kubernetes Service.
5. Configure Azure App Services.
6. Manage subscriptions.
7. Configure RBAC.
8. Monitor resources.
9. View billing information.
10. Configure alerts.

### **Real-time example**

To create an Azure Virtual Machine:

1. Log in to Azure Portal.
2. Search for Virtual Machines.
3. Select Create.
4. Choose subscription and resource group.
5. Select region.
6. Choose operating system image.
7. Select VM size.
8. Configure authentication.
9. Configure networking.
10. Review and create.

### **Interview Questions**

**Q1. What is Azure Portal?**

Azure Portal is a browser-based management interface that allows administrators and developers to create, configure, monitor, and manage Azure resources.

**Q2. Can we perform all Azure operations through the portal?**

Most common Azure operations can be performed through the portal, but automation and certain advanced operations are better handled through CLI, PowerShell, APIs, or IaC.

# **9. Azure Cloud Shell**

Azure Cloud Shell is a browser-accessible shell environment that provides command-line access to manage Azure resources.

It supports two major environments:

1. Bash.
2. PowerShell.

[A Rookie Mistake: Navigating Azure CLI and PowerShell Contexts](https://images.openai.com/static-rsc-4/t_KQhmiR3x7oMSpRRGBaOMShmNQJnANb10KavtxfNG1OJtNi6NfM9pqdN8VlwEHp6eBgzLc7gor2xxs4PtVzCGB9aFRzhNb38antlYdT-rNlGRvSYtlTmnAkMECZdEPiQ00v4F-i8cmvoJfyj9LJO7z-1SFtGrN--YygQVDKrmk?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/rookie-mistake-navigating-azure-cli-powershell-vivert-srivastav-lhm6e?utm_source=chatgpt.com)

### **Important features**

- Browser-based command-line access.
- No need to install Azure CLI locally.
- Pre-authenticated Azure account session.
- Persistent storage through an Azure Files-backed `$HOME` directory when configured.
- Supports Azure CLI and Azure PowerShell.
- Can execute scripts and manage resources.

### **How to access**

1. Open Azure Portal.
2. Log in.
3. Click the Cloud Shell icon.
4. Select Bash or PowerShell.
5. Start executing commands.

### **Example commands**

```
az account show
```

Displays the current Azure account details.

```
az group list -o table
```

Lists resource groups.

```
az vm list -o table
```

Lists virtual machines.

```
az storage account list -o table
```

Lists storage accounts.

### **Interview Questions**

**Q1. What is Azure Cloud Shell?**

Azure Cloud Shell is a browser-based command-line environment that provides Bash and PowerShell to manage Azure resources without requiring local installation.

**Q2. What is the difference between Azure Portal and Cloud Shell?**

Azure Portal provides a graphical interface, whereas Cloud Shell provides a command-line interface for executing commands and scripts.

# **10. Azure CLI**

Azure CLI is a cross-platform command-line tool used to create, manage, and automate Azure resources.

It supports Windows, Linux, and macOS.

It is commonly used in DevOps automation and CI/CD pipelines.

### **Install Azure CLI**

Official documentation: [Install Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli?utm_source=chatgpt.com)

### **Important Azure CLI commands**

**1. Login to Azure**

```
az login
```

**2. Check account details**

```
az account show
```

**3. List subscriptions**

```
az account list -o table
```

**4. Select subscription**

```
az account set --subscription "Subscription-ID"
```

**5. Create resource group**

```
az group create \
  --name my-resource-group \
  --location centralindia
```

**6. List resource groups**

```
az group list -o table
```

**7. Delete resource group**

```
az group delete \
  --name my-resource-group \
  --yes
```

**8. List virtual machines**

```
az vm list -o table
```

**9. List storage accounts**

```
az storage account list -o table
```

**10. Check Azure CLI version**

```
az version
```

### **Azure CLI in CI/CD pipelines**

Example Azure DevOps YAML:

```
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: AzureCLI@2
  inputs:
    azureSubscription: 'Azure-Service-Connection'
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      az account show
      az group list -o table
```

Here:

- AzureCLI\@2 executes Azure CLI commands.
- Azure Service Connection authenticates the pipeline.
- The script displays subscription and resource group information.

### **Interview Questions**

**Q1. What is Azure CLI?**

Azure CLI is a cross-platform command-line tool used to manage Azure resources through commands and scripts.

**Q2. Why is Azure CLI important for DevOps engineers?**

It helps automate resource creation, deployment, configuration, and management through shell scripts and CI/CD pipelines.

**Q3. What is the difference between Azure CLI and Cloud Shell?**

Azure CLI is a command-line tool. Cloud Shell is a hosted shell environment that provides access to Azure CLI and Azure PowerShell.

# **11. Azure PowerShell**

Azure PowerShell is a collection of PowerShell modules used to manage Azure resources.

It is useful for Windows administrators and DevOps engineers who automate infrastructure using PowerShell scripts.

### **Install Azure PowerShell**

```
Install-Module -Name Az -Repository PSGallery -Force
```

### **Connect to Azure**

```
Connect-AzAccount
```

### **Get current subscription**

```
Get-AzContext
```

### **List subscriptions**

```
Get-AzSubscription
```

### **Select subscription**

```
Set-AzContext -Subscription "Subscription-ID"
```

### **Create resource group**

```
New-AzResourceGroup `
  -Name "my-resource-group" `
  -Location "CentralIndia"
```

### **List resource groups**

```
Get-AzResourceGroup
```

### **Delete resource group**

```
Remove-AzResourceGroup `
  -Name "my-resource-group" `
  -Force
```

### **List virtual machines**

```
Get-AzVM
```

### **Start virtual machine**

```
Start-AzVM `
  -ResourceGroupName "my-resource-group" `
  -Name "my-vm"
```

### **Stop virtual machine**

```
Stop-AzVM `
  -ResourceGroupName "my-resource-group" `
  -Name "my-vm" `
  -Force
```

### **Azure CLI vs Azure PowerShell**

| Feature         | Azure CLI                      | Azure PowerShell      |
| --------------- | ------------------------------ | --------------------- |
| Language        | Command-based                  | PowerShell cmdlets    |
| Syntax          | `az group list`                | `Get-AzResourceGroup` |
| Output          | JSON, table, TSV               | PowerShell objects    |
| Cross-platform  | Yes                            | Yes                   |
| Best suited for | Shell scripting and automation | PowerShell automation |

### **Interview Questions**

**Q1. What is Azure PowerShell?**

Azure PowerShell is a set of PowerShell modules used to automate Azure infrastructure management through PowerShell cmdlets.

**Q2. What is the difference between Azure CLI and Azure PowerShell?**

Azure CLI uses commands beginning with `az`, whereas Azure PowerShell uses cmdlets such as `Get-AzVM`, `New-AzResourceGroup`, and `Remove-AzResourceGroup`.

**Q3. Can we use Azure PowerShell in CI/CD pipelines?**

Yes. Azure PowerShell can be integrated into Azure DevOps and GitHub Actions workflows to automate infrastructure deployment and management.

# **12. Azure Subscription**

An Azure Subscription is a logical container used to organize resources, manage billing, and control access to Azure services.

Whenever we create Azure resources, they belong to a subscription.

### **Important features**

1. Billing boundary.
2. Resource organization.
3. Access management.
4. Subscription-level quotas and limits.
5. Resource deployment.
6. Cost tracking.

### **Example**

Suppose an organization has three subscriptions:

**Organization**

**Dev**

Subscription

Development resources

**QA**

Subscription

Testing resources

**Prod**

Subscription

Production resources

Each subscription can have separate:

- Billing and cost tracking.
- Resource groups.
- Access permissions.
- Quotas and policies.

### **Subscription-related commands**

```
az account list -o table
```

```
az account show
```

```
az account set --subscription "Subscription-ID"
```

### **Interview Questions**

**Q1. What is an Azure Subscription?**

An Azure Subscription is a logical container that provides a boundary for billing, access management, and resource organization.

**Q2. Can one Azure account have multiple subscriptions?**

Yes. An identity can have access to multiple subscriptions, depending on its assigned permissions.

**Q3. Why do companies create multiple subscriptions?**

To separate development, testing, and production environments, isolate billing, apply different access policies, and manage resources independently.

# **13. Management Groups**

Management Groups are used to organize multiple Azure subscriptions into a hierarchy.

They allow administrators to apply governance, access permissions, and Azure Policies across multiple subscriptions.

### **Example hierarchy**

**Microsoft Entra Tenant**

Tenant root group

**Management Group – Company**

**Development MG**

Dev Subscription

**Production MG**

Prod Subscription

### **Important features**

- Organize subscriptions.
- Apply Azure Policies.
- Assign RBAC permissions.
- Implement governance.
- Maintain organizational standards.

### **Real-time example**

Suppose a company has 20 Azure subscriptions.

Instead of applying security policies individually to all subscriptions, administrators can create a management group and assign policies at that level.

The policies can inherit down to child management groups and subscriptions.

### **Interview Questions**

**Q1. What is a Management Group in Azure?**

Management Groups are containers used to organize multiple subscriptions and apply governance, RBAC, and Azure Policies at scale.

**Q2. Can we apply Azure Policy at Management Group level?**

Yes. Policies can be assigned at Management Group level and inherited by child subscriptions and their resources, subject to policy scope and exclusions.

**Q3. What is the difference between Management Group and Subscription?**

A Management Group organizes multiple subscriptions, whereas a Subscription organizes resources and provides a billing and access management boundary.

# **14. Resource Groups**

A Resource Group is a logical container that holds related Azure resources.

Every Azure resource generally belongs to a resource group.

### **Example**

Suppose we deploy a Java application on Azure.

We can create a resource group named:

`rg-java-app-prod`

Inside this resource group, we can have:

- Virtual Machine.
- Virtual Network.
- Network Security Group.
- Public IP.
- Storage Account.
- Load Balancer.

[Run a Windows VM on Azure - Azure Architecture Center | Microsoft Learn](https://images.openai.com/static-rsc-4/2xpNoFWvMqwPeL2Kz60Dc7wBL_YukNWa1dK8Gxe9GJj_lbnGFn4kCk-jyHwoF9iO_f3n8O0rOeHdrD22qiBIwvkh-iPAXgn4em1D0LxGL4gPPgKxysrhvORsCd6NdIWrC-JaWU4JqFPry9dZstT_BZgVfYaUd1PJXLY4we0Y7yU?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/n-tier/windows-vm?utm_source=chatgpt.com)

### **Important features**

1. Logical grouping of resources.
2. Resource-level access management.
3. Resource tagging.
4. Resource locking.
5. Resource lifecycle management.
6. Resource monitoring.

### **Resource Group Commands**

Create resource group:

```
az group create \
  --name rg-dev \
  --location centralindia
```

List resource groups:

```
az group list -o table
```

Show resource group details:

```
az group show --name rg-dev
```

List resources inside a group:

```
az resource list \
  --resource-group rg-dev \
  -o table
```

Delete resource group:

```
az group delete \
  --name rg-dev \
  --yes
```

**Important:** Deleting a resource group deletes the resources contained within it, so always verify the target environment before executing deletion commands.

### **Resource Group Best Practices**

- Use meaningful naming conventions.
- Separate resources based on applications and environments.
- Apply tags such as Environment, Owner, Project and CostCenter.
- Use RBAC to control access.
- Apply resource locks to critical resources.
- Monitor resource spending.

### **Interview Questions**

**Q1. What is a Resource Group?**

A Resource Group is a logical container used to organize and manage related Azure resources.

**Q2. Can one resource belong to multiple resource groups?**

No. An Azure resource can belong to only one resource group at a time.

**Q3. Can resources in one resource group exist in different regions?**

Yes. A resource group has a location for its own metadata, but its resources can be deployed in different supported regions.

**Q4. What happens when we delete a resource group?**

Deleting a resource group initiates deletion of the resources inside it.

**Q5. Can we move resources between resource groups?**

Yes. Many Azure resources support resource-group moves, but some services have restrictions and dependencies that must be checked before moving.

# **15. Azure Resource Hierarchy**

Azure follows a hierarchical structure to organize identities, subscriptions, and resources.

The main hierarchy is:

1. Microsoft Entra Tenant.
2. Management Groups.
3. Subscriptions.
4. Resource Groups.
5. Resources.

[Secure resource isolation in a single tenant in Microsoft Entra ID | Azure Docs](https://images.openai.com/static-rsc-4/plRLd61g4OI2AL9bLJwMTdfkji67iXlnBejrcpvX0lL_nTkMqjCCw8I_3mYHxN29JtRQZDvsbYHyqZf2uRJW6uLojH-svwx3yLaX7dApShGE6yHFTpfOLEKqcCitESeni1159-ex8E-SMqAfv3veYj3ZERZixHkppKbLOofu_0M?purpose=inline)

[docs.azure.cn](https://docs.azure.cn/en-us/entra/architecture/secure-single-tenant?utm_source=chatgpt.com)

### **Explanation**

**1. Tenant**

Represents an organization's Microsoft Entra ID directory and identity boundary.

**2. Management Groups**

Organize multiple subscriptions and apply governance.

**3. Subscriptions**

Organize resources and provide billing and access management boundaries.

**4. Resource Groups**

Group related Azure resources.

**5. Resources**

Individual Azure services such as VMs, storage accounts, and virtual networks.

### **Real-time example**

A banking organization might organize its Azure infrastructure like this:

```
Tenant
 |
 +-- Banking Management Group
      |
      +-- Development Subscription
      |     |
      |     +-- rg-dev
      |           +-- VM
      |           +-- Storage
      |           +-- VNet
      |
      +-- Production Subscription
            |
            +-- rg-prod
                  +-- VM
                  +-- AKS
                  +-- Storage
```

### **Interview Questions**

**Q1. Explain Azure Resource Hierarchy.**

Azure resource hierarchy starts with the Microsoft Entra tenant, followed by management groups, subscriptions, resource groups, and individual resources.

**Q2. What is the purpose of this hierarchy?**

It helps organizations manage resources, control access, implement governance, organize subscriptions, and track costs.

**Q3. At which levels can Azure RBAC be assigned?**

Azure RBAC can be assigned at Management Group, Subscription, Resource Group, and individual Resource levels.

# **16. Azure Pricing Calculator**

Azure Pricing Calculator is a free online tool provided by Microsoft to estimate the cost of Azure services before deploying them.

Official link: [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/?utm_source=chatgpt.com)

### **Purpose**

- Estimate monthly cloud costs.
- Compare different VM sizes.
- Estimate storage costs.
- Calculate networking costs.
- Estimate database costs.
- Plan infrastructure budgets.

### **How to use Azure Pricing Calculator**

1. Open Azure Pricing Calculator.
2. Select the required service.
3. Choose the deployment region.
4. Select the configuration.
5. Enter expected usage.
6. Add other required services.
7. Review estimated monthly costs.
8. Export or save the estimate.

### **Example**

Suppose an organization wants to deploy an application with:

- 2 Azure Virtual Machines.
- 1 Storage Account.
- 1 Azure SQL Database.
- Networking components.

We can add these services to the pricing calculator and estimate the monthly infrastructure cost.

### **Important pricing factors**

- Region.
- VM size.
- Operating system.
- Running hours.
- Storage capacity.
- Data transfer.
- Service tier.
- Licensing.
- Reservations and savings plans, where applicable.

### **Interview Questions**

**Q1. What is Azure Pricing Calculator?**

Azure Pricing Calculator is a Microsoft tool used to estimate the expected cost of Azure services before deploying infrastructure.

**Q2. Why is region important in Azure pricing?**

Pricing can vary by region due to infrastructure, operational, and service availability differences.

**Q3. Is the Pricing Calculator's estimated amount always the actual bill?**

No. It is an estimate. Actual costs depend on real resource usage, configuration, data transfer, discounts, taxes, and other billing factors.

# **17. Azure Cost Management**

Azure Cost Management helps organizations monitor, analyze, allocate, and optimize their cloud spending.

It helps DevOps and cloud engineers identify unnecessary expenses and control infrastructure costs.

### **Important features**

**1. Cost Analysis**

Shows Azure spending across subscriptions, resource groups, services, and time periods.

**2. Budgets**

Allows organizations to define spending thresholds and receive notifications when costs approach or exceed those thresholds.

**3. Cost Alerts**

Helps notify administrators about spending changes or budget thresholds.

**4. Cost Optimization**

Helps identify opportunities to reduce unnecessary cloud expenses.

**5. Cost Allocation**

Allows organizations to track spending using subscriptions, resource groups, tags, and other available dimensions.

### **Real-time DevOps example**

Suppose an organization has 50 Azure Virtual Machines.

Some VMs are used only during office hours but remain running 24/7.

As a DevOps engineer, you can:

1. Analyze VM spending.
2. Identify unused or underutilized VMs.
3. Configure scheduled shutdown for eligible development machines.
4. Right-size VM configurations.
5. Use appropriate storage tiers.
6. Configure budgets and alerts.
7. Review spending regularly.

### **Cost Optimization Best Practices**

| Practice                        | Benefit                         |
| ------------------------------- | ------------------------------- |
| Stop unused VMs                 | Reduce compute costs            |
| Right-size VMs                  | Avoid overprovisioning          |
| Use autoscaling                 | Match capacity with demand      |
| Use appropriate storage tiers   | Reduce storage costs            |
| Delete unused resources         | Avoid unnecessary spending      |
| Apply resource tags             | Track ownership and costs       |
| Configure budgets               | Control spending                |
| Use reservations where suitable | Reduce eligible long-term costs |

### **Pricing Calculator vs Cost Management**

| Pricing Calculator               | Cost Management                    |
| -------------------------------- | ---------------------------------- |
| Estimates future costs           | Analyzes actual and forecast costs |
| Used before deployment           | Used during and after deployment   |
| Helps plan budgets               | Helps manage spending              |
| Based on selected configurations | Based on billing and usage data    |

### **Interview Questions**

**Q1. What is Azure Cost Management?**

Azure Cost Management is a cloud cost management solution that helps organizations monitor spending, analyze usage, set budgets, and optimize Azure infrastructure costs.

**Q2. How can you reduce Azure costs as a DevOps engineer?**

I would analyze resource utilization, stop unused development VMs, right-size infrastructure, configure autoscaling, remove unused resources, select appropriate storage tiers, and configure budgets and alerts.

**Q3. What is the difference between Budget and Alert?**

A budget defines a spending threshold. An alert notifies users when configured conditions or thresholds are reached.

**Q4. How do you track costs for different environments?**

I would use separate resource groups or subscriptions for Dev, QA, and Production, apply consistent tags such as Environment and Project, and analyze costs using Azure Cost Management.

# **18. Important Practical Scenarios for Interviews**

These scenarios are particularly useful for Azure DevOps Engineer interviews.

### **Scenario 1: How would you create a new Azure environment?**

**Answer:**

First, I would identify the required subscription and resource group. Then I would configure the required networking, compute, and storage resources using Terraform or ARM templates. I would configure RBAC permissions, apply tags, and verify the deployment through Azure Portal or Azure CLI.

### **Scenario 2: Your company has multiple subscriptions. How would you manage them?**

**Answer:**

I would organize subscriptions using Management Groups based on business units or environments. I would apply Azure Policies and RBAC at appropriate management scopes to maintain centralized governance and security.

### **Scenario 3: An Azure VM is running but nobody is using it. How would you reduce costs?**

**Answer:**

I would analyze its CPU, memory, and usage metrics through Azure Monitor. If it is unnecessary, I would coordinate with the application owner and stop or deallocate it. I would also consider right-sizing and automated shutdown schedules.

### **Scenario 4: An application must remain available if one data center fails. What would you implement?**

**Answer:**

I would deploy application instances across multiple Availability Zones within a supported Azure region and configure a load balancer to distribute traffic across healthy instances.

### **Scenario 5: Your company wants to deploy the same infrastructure in Dev, QA, and Production. What would you use?**

**Answer:**

I would use Terraform or ARM templates to implement Infrastructure as Code. I would maintain reusable configurations and environment-specific variables to deploy consistent infrastructure across environments.

### **Scenario 6: How would you prevent developers from deleting production resources?**

**Answer:**

I would implement Azure RBAC with least-privilege access, assign appropriate roles, apply resource locks to critical resources, and configure Azure Policies where required.

### **Scenario 7: How would you monitor Azure infrastructure spending?**

**Answer:**

I would use Azure Cost Management to analyze resource spending, configure budgets and alerts, apply resource tags, identify unused resources, and regularly review cost optimization opportunities.

# **19. Most Important Interview Questions – Quick Revision**

Use this section to revise before an interview.

| No. | Interview Question            | Key Answer                                                               |
| --- | ----------------------------- | ------------------------------------------------------------------------ |
| 1   | What is Azure?                | Microsoft's cloud computing platform                                     |
| 2   | What is cloud computing?      | Delivery of computing services over the internet                         |
| 3   | What is IaaS?                 | Infrastructure as a Service                                              |
| 4   | What is PaaS?                 | Platform as a Service                                                    |
| 5   | What is SaaS?                 | Software as a Service                                                    |
| 6   | What is hybrid cloud?         | Combination of public and private infrastructure                         |
| 7   | What is an Azure Region?      | Geographical deployment area                                             |
| 8   | What is an Availability Zone? | Physically isolated location within a region                             |
| 9   | What is ARM?                  | Azure Resource Manager                                                   |
| 10  | What is Azure Portal?         | Web-based Azure management interface                                     |
| 11  | What is Cloud Shell?          | Browser-based command-line environment                                   |
| 12  | What is Azure CLI?            | Command-line tool for Azure                                              |
| 13  | What is Azure PowerShell?     | PowerShell modules for Azure management                                  |
| 14  | What is Subscription?         | Billing and resource management boundary                                 |
| 15  | What is Management Group?     | Organizes multiple subscriptions                                         |
| 16  | What is Resource Group?       | Logical container for Azure resources                                    |
| 17  | What is Resource Hierarchy?   | Tenant → Management Groups → Subscriptions → Resource Groups → Resources |
| 18  | What is Pricing Calculator?   | Estimates Azure service costs                                            |
| 19  | What is Cost Management?      | Tracks and optimizes Azure spending                                      |
| 20  | What is RBAC?                 | Role-Based Access Control                                                |

# **20. Hands-on Practical Commands – Must Practice**

Practice these commands in Azure Cloud Shell or your local terminal after authentication.

Practical checklist

**Azure practical learning progress**

# **0%**

0 of 15 completed

Install and configure Azure CLI

Login using az login

Check current subscription

List all subscriptions

Select a subscription

Create a resource group

List resource groups

Display resource group details

Create a storage account

List storage accounts

Create a virtual machine

List virtual machines

Start and stop a VM

Delete a test resource group

Perform the same operations using Azure PowerShell

Reset progress

# **21. Official Microsoft Learning Resources**

Use these resources for deeper understanding and practical labs.

1. [Microsoft Azure Documentation](https://learn.microsoft.com/en-us/azure/?utm_source=chatgpt.com)
2. [Microsoft Learn – Azure Training](https://learn.microsoft.com/en-us/training/azure/?utm_source=chatgpt.com)
3. [Azure Resource Manager Documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview?utm_source=chatgpt.com)
4. [Azure Cloud Shell Documentation](https://learn.microsoft.com/en-us/azure/cloud-shell/overview?utm_source=chatgpt.com)
5. [Azure CLI Documentation](https://learn.microsoft.com/en-us/cli/azure/?utm_source=chatgpt.com)
6. [Azure PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/azure/?utm_source=chatgpt.com)
7. [Azure Cost Management Documentation](https://learn.microsoft.com/en-us/azure/cost-management-billing/?utm_source=chatgpt.com)

## **My recommendation for your Azure DevOps preparation**

For an AWS DevOps Engineer transitioning into Azure DevOps, don't spend too much time memorizing cloud fundamentals alone. Understand how these concepts are used in real projects.

Prioritize the following:

| Priority | Topic                                  | Importance |
| -------- | -------------------------------------- | ---------- |
| 1        | Azure Subscription and Resource Groups | Very High  |
| 2        | Regions and Availability Zones         | Very High  |
| 3        | ARM and Terraform                      | Very High  |
| 4        | Azure CLI and PowerShell               | Very High  |
| 5        | Azure Pricing and Cost Management      | High       |
| 6        | IaaS, PaaS, SaaS                       | High       |
| 7        | Management Groups and Governance       | High       |
| 8        | Public, Private and Hybrid Cloud       | Medium     |

**Next topic:** Azure Identity and Access Management – Microsoft Entra ID, Users, Groups, Service Principals, Managed Identities, RBAC, Azure Policies and Key Vault. These are especially important for Azure DevOps interviews.
