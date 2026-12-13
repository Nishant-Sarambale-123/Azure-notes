
# 4. Azure Compute Services – Complete Interview Preparation Notes

Azure Compute Services provides the computing infrastructure required to run applications, websites, containers, scripts, and enterprise workloads.

Azure offers different compute services depending on application requirements, scalability, availability, performance, and cost.

As an Azure DevOps Engineer, you should understand:

- How to create and configure Azure Virtual Machines.
- How to select appropriate VM sizes and images.
- How to configure Availability Sets and Availability Zones.
- How to scale applications using Virtual Machine Scale Sets.
- How to deploy applications using Azure App Services.
- How to execute serverless workloads using Azure Functions.
- How to run containers using Azure Container Instances.
- How to process large workloads using Azure Batch.
- How to configure VM backup and recovery.
- How to automate VM configuration using VM Extensions and Custom Script Extensions.

---

# 1. Azure Virtual Machines (VMs)

## What is an Azure Virtual Machine?

Azure Virtual Machine is an Infrastructure as a Service (IaaS) offering that allows us to create and run virtual machines in Microsoft Azure.

A VM provides computing resources such as:

- CPU
- RAM
- Storage
- Operating System
- Network Interface
- Public or Private IP Address

We can install applications, configure services, manage operating systems, and deploy workloads on Azure Virtual Machines.

It is similar to creating a virtual machine in VMware or deploying an EC2 instance in AWS.

## Why do we use Azure Virtual Machines?

- To host applications and websites.
- To run Windows and Linux workloads.
- To host databases and application servers.
- To migrate on-premises workloads to Azure.
- To run development and testing environments.
- To host enterprise applications.
- To run DevOps tools such as Jenkins, GitLab runners, and self-hosted agents.

## Types of Azure Virtual Machines

### 1. Windows Virtual Machines

Used to run Windows-based applications and services.

Examples:

- Windows Server 2019
- Windows Server 2022
- Windows Server 2025

Common use cases:

- IIS web hosting.
- .NET applications.
- Windows-based enterprise applications.
- Active Directory workloads.

### 2. Linux Virtual Machines

Used to run Linux-based applications and services.

Common Linux distributions:

- Ubuntu
- Red Hat Enterprise Linux
- SUSE Linux Enterprise Server
- Debian
- Oracle Linux

Common use cases:

- Docker containers.
- Jenkins servers.
- Nginx and Apache web servers.
- Python and Java applications.
- Linux-based application servers.

## Important Components of Azure VM

| Component | Description |
|---|---|
| VM Size | Determines CPU, RAM, and performance |
| VM Image | Provides the operating system and initial software |
| OS Disk | Stores the operating system |
| Data Disk | Stores application data |
| Network Interface | Connects the VM to a VNet |
| Public IP | Provides public connectivity when configured |
| Private IP | Enables private network communication |
| NSG | Controls network traffic |
| Availability Options | Helps improve availability |
| Extensions | Automates VM configuration and management |

## Example: Creating an Azure Linux VM

Suppose we want to create an Ubuntu VM to host a Jenkins server.

Configuration:

- VM Name: Jenkins-VM
- Operating System: Ubuntu
- Size: Standard_B2s
- CPU: 2 vCPUs
- RAM: 4 GB
- Disk: 64 GB
- Network: DevOps-VNet
- Subnet: WebSubnet

After creating the VM, we can install Jenkins, Java, Git, and other required tools.

## Azure VM vs AWS EC2

| Feature | Azure VM | AWS EC2 |
|---|---|---|
| Cloud Provider | Microsoft Azure | Amazon Web Services |
| Virtual Machine | Azure VM | EC2 Instance |
| Virtual Network | VNet | VPC |
| Security | NSG | Security Groups |
| VM Image | Azure Image | AMI |
| Scaling | VMSS | Auto Scaling Group |
| Disk | Managed Disk | EBS |
| Monitoring | Azure Monitor | CloudWatch |
| Backup | Azure Backup | AWS Backup |

## Important Interview Questions

**Q1. What is an Azure Virtual Machine?**

Azure Virtual Machine is an IaaS service that provides virtual computing resources such as CPU, memory, storage, and networking. We can use it to host applications, databases, and enterprise workloads.

**Q2. What is the difference between Azure VM and Azure App Service?**

Azure VM provides operating-system-level control, whereas App Service is a managed platform for hosting web applications without managing the underlying virtual machines.

**Q3. What operating systems are supported by Azure VMs?**

Azure supports different operating systems, including Windows Server and Linux distributions such as Ubuntu, Red Hat, SUSE, and Debian.

**Q4. Can we connect to an Azure Linux VM?**

Yes. We can connect using SSH through a supported network path, Azure Bastion, or another configured access method.

**Q5. How do you connect to a Windows VM?**

We can use Remote Desktop Protocol (RDP) through an appropriate secure network path, such as Azure Bastion or a VPN.

**Q6. What is the difference between Stop and Deallocate in Azure VM?**

- Stop: Stops the guest operating system, but compute resources may remain allocated.
- Deallocate: Releases the compute allocation. VM compute billing stops, although storage and other applicable resources can still incur charges.

---

# 2. Azure VM Sizes and Types

## What are Azure VM Sizes?

Azure VM sizes define the amount of computing resources allocated to a virtual machine.

A VM size determines:

- Number of vCPUs.
- Amount of RAM.
- Temporary storage.
- Disk throughput and IOPS capabilities.
- Network bandwidth.
- Specialized hardware capabilities.

Selecting the right VM size is important for application performance and cost optimization.

## Azure VM Size Naming Convention

Example:

`Standard_D4s_v5`

Explanation:

- Standard: VM pricing and size category.
- D: General-purpose VM family.
- 4: Number of vCPUs.
- s: Supports Premium SSD storage.
- v5: VM generation.

Actual capabilities depend on the specific VM size.

## Important Azure VM Families

### 1. General Purpose (B, D Series)

Balanced CPU and memory.

Use cases:

- Development environments.
- Testing servers.
- Small and medium applications.
- Web servers.
- DevOps tools.

B-series VMs are burstable and are useful for workloads with variable CPU usage.

### 2. Compute Optimized (F Series)

Provides a higher CPU-to-memory ratio.

Use cases:

- Batch processing.
- Application servers.
- High CPU workloads.
- Scientific calculations.

### 3. Memory Optimized (E and M Series)

Provides higher memory capacity.

Use cases:

- Large databases.
- SAP workloads.
- In-memory analytics.
- Memory-intensive applications.

### 4. Storage Optimized (L Series)

Designed for workloads requiring high local storage throughput and IOPS.

Use cases:

- Big data processing.
- High-performance databases.
- Data warehousing.

### 5. GPU Optimized (N Series)

Provides GPU capabilities for specialized workloads.

Use cases:

- Machine learning.
- AI workloads.
- Graphics rendering.
- Video processing.
- High-performance computing.

## How to Select an Azure VM Size?

Consider:

1. CPU requirements.
2. RAM requirements.
3. Storage performance.
4. Network bandwidth.
5. Application workload.
6. Availability in the selected region.
7. Budget.
8. Scaling requirements.

## Example

Suppose we need to host Jenkins for a small development team.

We can start with a suitable general-purpose VM.

If Jenkins builds become CPU-intensive, we can evaluate a larger VM size or a compute-optimized VM.

## Important Interview Questions

**Q1. What are Azure VM sizes?**

Azure VM sizes define the CPU, memory, storage, and network capabilities of a virtual machine.

**Q2. Which VM family is suitable for CPU-intensive applications?**

Compute-optimized VM families such as the F series.

**Q3. Which VM family is suitable for memory-intensive applications?**

Memory-optimized VM families such as E and M series.

**Q4. Which VM family is suitable for AI and machine learning workloads?**

GPU-optimized N-series VMs.

**Q5. What is a burstable VM?**

A burstable VM, such as a B-series VM, can use CPU credits to temporarily increase CPU performance above its baseline level.

---

# 3. Azure VM Images

## What is an Azure VM Image?

An Azure VM Image is a template used to create virtual machines.

It contains an operating system and may include preconfigured software, applications, and settings.

Instead of installing an operating system manually every time, we can create VMs from an existing image.

## Why do we use VM Images?

- To create VMs quickly.
- To maintain standardized configurations.
- To deploy identical environments.
- To automate infrastructure provisioning.
- To reduce manual configuration.
- To support repeatable deployments.

## Types of Azure VM Images

### 1. Marketplace Images

Microsoft and third-party publishers provide ready-to-use VM images.

Examples:

- Ubuntu Server.
- Windows Server.
- Red Hat Enterprise Linux.

### 2. Custom Images

An organization can create its own image containing:

- Operating system.
- Required packages.
- Security configurations.
- Monitoring agents.
- Application dependencies.
- Company-specific configurations.

### 3. Azure Compute Gallery Images

Azure Compute Gallery allows organizations to manage and distribute VM images across subscriptions and regions.

It supports image versioning and replication.

## Azure Compute Gallery

Azure Compute Gallery is useful when an organization needs to distribute standardized VM images to multiple teams or regions.

Important concepts:

- Gallery: Top-level container.
- Image Definition: Describes the image type and operating system.
- Image Version: A particular version of the image.

## Example: DevOps Golden Image

Suppose an organization needs multiple Jenkins agents.

Instead of installing Java, Git, Maven, Docker tools, and monitoring agents manually on every VM, we can create a custom image containing the required tools.

We can then deploy multiple VMs using the same image.

This provides consistency across environments.

## Azure VM Image vs AWS AMI

| Feature | Azure VM Image | AWS AMI |
|---|---|---|
| Purpose | VM creation template | EC2 creation template |
| Customization | Supported | Supported |
| Image Management | Azure Compute Gallery | AMI and related image services |
| Versioning | Gallery image versions | AMI IDs and image-copy workflows |
| Use Case | Standardized VM deployment | Standardized EC2 deployment |

## Important Interview Questions

**Q1. What is an Azure VM Image?**

An Azure VM Image is a template used to create virtual machines with a predefined operating system and configuration.

**Q2. What is a custom image?**

A custom image is an image created by an organization with its own operating system configuration, software, and required dependencies.

**Q3. What is Azure Compute Gallery?**

Azure Compute Gallery helps manage, version, and distribute VM images across regions and subscriptions.

**Q4. Why do we use custom images in DevOps?**

We use custom images to maintain standardized VM configurations and reduce manual setup during infrastructure provisioning.

---

# 4. Azure VM Availability Sets

## What is an Availability Set?

An Azure Availability Set is a logical grouping of virtual machines that helps protect applications against planned and unplanned infrastructure maintenance events.

It distributes VMs across different fault domains and update domains.

## Why do we use Availability Sets?

- To improve application availability.
- To reduce the impact of hardware failures.
- To reduce the impact of planned maintenance.
- To distribute VMs across infrastructure fault boundaries.
- To support high-availability application architecture.

## Important Availability Set Concepts

### 1. Fault Domain (FD)

A Fault Domain represents a group of infrastructure components that share a common potential point of failure.

Azure distributes VMs across fault domains to reduce the impact of hardware failures.

### 2. Update Domain (UD)

An Update Domain represents a group of VMs that can be rebooted together during planned maintenance.

Azure distributes VMs across update domains to reduce simultaneous downtime.

## Example

Suppose an application is running on two Azure VMs.

- Web-VM1
- Web-VM2

Both VMs are placed in the same Availability Set.

Azure distributes them across different fault and update domains where possible.

If one infrastructure failure affects one VM, the other VM can continue serving requests.

## Important Points

- Availability Sets provide protection within a single Azure datacenter's infrastructure boundaries.
- Availability Sets do not automatically provide application-level load balancing.
- A Load Balancer or another traffic distribution solution may be required.
- VMs should be placed in the Availability Set when they are created.
- Availability Sets do not provide the same protection against an entire availability-zone failure as multi-zone deployment.

## Availability Set vs Availability Zone

| Feature | Availability Set | Availability Zone |
|---|---|---|
| Protection | Fault and update domains | Separate physical datacenter zones |
| Scope | Within a datacenter infrastructure boundary | Across separate zones in a region |
| Failure Protection | Hardware and planned maintenance scenarios | Zone-level failures |
| Isolation | Logical infrastructure grouping | Physical location separation |
| Use Case | Protect VMs from localized infrastructure failures | Higher availability across zones |

## Important Interview Questions

**Q1. What is an Availability Set?**

An Availability Set is a logical grouping of Azure VMs that distributes them across fault domains and update domains to improve availability.

**Q2. What is a Fault Domain?**

A Fault Domain represents a group of infrastructure components that share a common potential point of failure.

**Q3. What is an Update Domain?**

An Update Domain is a group of VMs that can be rebooted together during planned maintenance.

**Q4. Does an Availability Set protect against an entire Azure region failure?**

No. Availability Sets do not provide region-level disaster recovery.

---

# 5. Azure Availability Zones

## What are Availability Zones?

Availability Zones are physically separate locations within an Azure region.

Each zone has independent power, cooling, and networking infrastructure.

They help protect applications against datacenter-level failures within a region.

## Why do we use Availability Zones?

- To improve application availability.
- To protect workloads from zone-level failures.
- To deploy applications across multiple datacenters.
- To support high-availability architecture.
- To improve resilience.

## Example

Suppose an application is deployed in an Azure region.

We deploy:

- Web VM 1 in Zone 1.
- Web VM 2 in Zone 2.
- Web VM 3 in Zone 3.

We configure a supported load-balancing solution to distribute traffic across the VMs.

If one zone becomes unavailable, the application can continue operating using healthy instances in the remaining zones, provided the architecture and capacity support it.

## Availability Zone Architecture

```text
              Users
                |
        Azure Load Balancer
                |
       ---------------------
       |         |         |
     Zone 1    Zone 2    Zone 3
       |         |         |
      VM1       VM2       VM3
       |         |         |
       ---------------------
```

## Availability Zones vs Availability Sets

| Feature | Availability Zones | Availability Sets |
|---|---|---|
| Location | Separate datacenters | Infrastructure fault boundaries |
| Protection | Zone-level failure | Fault and update domain failures |
| Isolation | Physical | Logical |
| Resilience | Higher zone-level resilience | Infrastructure-level resilience |
| Deployment | Zone-aware resources | VM grouping |

## Important Interview Questions

**Q1. What is an Availability Zone?**

An Availability Zone is a physically separate datacenter location within an Azure region with independent power, cooling, and networking.

**Q2. Why do we use Availability Zones?**

To protect applications from datacenter-level failures and improve high availability.

**Q3. What happens if one Availability Zone fails?**

Applications deployed across multiple zones can continue operating through healthy instances in other zones, depending on their architecture and capacity.

**Q4. Are Availability Zones available in every Azure region?**

No. Availability Zone support depends on the Azure region and individual service.

---

# 6. Azure Virtual Machine Scale Sets (VMSS)

## What is Azure Virtual Machine Scale Set?

Azure Virtual Machine Scale Sets allow us to deploy and manage a group of load-balanced virtual machines.

VMSS supports automatic scaling based on demand and helps manage multiple VM instances.

## Why do we use VMSS?

- To scale applications automatically.
- To manage multiple VM instances.
- To improve application availability.
- To handle increasing traffic.
- To reduce infrastructure management effort.
- To support large-scale applications.

## Important VMSS Features

### 1. Automatic Scaling

VMSS can increase or decrease the number of VM instances based on configured rules.

Example:

- Minimum instances: 2
- Maximum instances: 10
- Default instances: 2

If CPU usage increases, VMSS can add more instances.

If demand decreases, VMSS can reduce the number of instances.

### 2. Manual Scaling

Administrators can manually change the number of VM instances.

### 3. Load Balancing

VMSS can integrate with supported Azure load-balancing services to distribute incoming traffic.

### 4. Health Monitoring

VMSS supports health monitoring configurations to identify unhealthy instances.

### 5. Upgrade Policies

VMSS supports different upgrade strategies for updating VM instances.

Common concepts include:

- Automatic upgrades.
- Rolling upgrades.
- Manual upgrades.

The available upgrade behavior depends on the VMSS orchestration and configuration.

## VMSS Scaling Types

### 1. Horizontal Scaling (Scale Out)

Increasing the number of VM instances.

Example:

2 VMs → 5 VMs

### 2. Horizontal Scaling (Scale In)

Decreasing the number of VM instances.

Example:

5 VMs → 2 VMs

## Vertical Scaling

Increasing the resources of an individual VM.

Example:

2 vCPUs → 4 vCPUs

Vertical scaling is different from VMSS horizontal scaling.

## Example

Suppose an e-commerce application normally receives 1,000 users.

During a festival sale, traffic increases to 50,000 users.

We configure VMSS autoscaling based on CPU utilization or another suitable metric.

When demand increases, VMSS adds instances.

When demand decreases, VMSS removes unnecessary instances.

## VMSS vs AWS Auto Scaling Group

| Feature | Azure VMSS | AWS Auto Scaling Group |
|---|---|---|
| Purpose | Manage and scale VM instances | Manage and scale EC2 instances |
| Auto Scaling | Yes | Yes |
| Load Balancing | Supported integrations | Supported integrations |
| Health Monitoring | Yes | Yes |
| VM Template | VM model and image configuration | Launch Template or Launch Configuration |
| Cloud Provider | Azure | AWS |

## Important Interview Questions

**Q1. What is VMSS?**

VMSS is an Azure service that allows us to deploy, manage, and automatically scale a group of virtual machines.

**Q2. What is horizontal scaling?**

Horizontal scaling means increasing or decreasing the number of application instances.

**Q3. What is the difference between scale-out and scale-up?**

- Scale-out: Add more VM instances.
- Scale-up: Increase the CPU or memory of an existing VM.

**Q4. How does VMSS autoscaling work?**

VMSS uses configured scaling rules and metrics, such as CPU utilization, to increase or decrease the number of instances.

**Q5. What is the minimum number of VMs required for autoscaling?**

The minimum instance count is configurable. A production architecture commonly uses at least two instances when high availability is required.

---

# 7. Azure Dedicated Hosts

## What is Azure Dedicated Host?

Azure Dedicated Host provides a physical server dedicated to a single Azure customer.

The customer can deploy multiple Azure VMs on that dedicated physical server.

It provides greater control over the physical server placement and isolation compared with standard shared infrastructure.

## Why do we use Azure Dedicated Hosts?

- To meet compliance requirements.
- To support licensing requirements.
- To improve physical isolation.
- To meet organizational security requirements.
- To gain control over host-level maintenance planning.

## Important Features

- Dedicated physical server.
- Supports multiple VMs on the host, subject to capacity.
- Host-level resource management.
- Host groups for organizing dedicated hosts.
- Host fault-domain configuration.
- Integration with Azure VM deployment.

## Example

Suppose a financial organization has strict compliance requirements.

It wants its VMs to run on dedicated physical servers instead of sharing physical host infrastructure with other customers.

The organization can use Azure Dedicated Hosts.

## Azure Dedicated Host vs Standard Azure VM

| Feature | Standard Azure VM | Dedicated Host |
|---|---|---|
| Physical Infrastructure | Shared infrastructure model | Dedicated physical server |
| Isolation | Virtual machine isolation | Dedicated host isolation |
| Compliance | Depends on service and configuration | Useful for specific isolation requirements |
| Cost | Generally lower | Generally higher |
| Use Case | General workloads | Specialized isolation and licensing needs |

## Important Interview Questions

**Q1. What is Azure Dedicated Host?**

Azure Dedicated Host provides a dedicated physical server on which an organization can run its Azure virtual machines.

**Q2. Why do we use Dedicated Hosts?**

We use Dedicated Hosts for physical isolation, compliance, and certain licensing requirements.

**Q3. Can multiple VMs run on one Dedicated Host?**

Yes. Multiple compatible VMs can run on a Dedicated Host, subject to its capacity and configuration.

---

# 8. Azure App Services

## What is Azure App Service?

Azure App Service is a Platform as a Service (PaaS) offering that allows us to build, deploy, and host web applications and APIs without managing the underlying virtual machines.

Microsoft manages the underlying platform infrastructure.

We focus on application deployment and configuration.

## Why do we use Azure App Service?

- To host web applications.
- To deploy REST APIs.
- To host backend services.
- To deploy applications without managing VMs.
- To configure automatic scaling.
- To integrate applications with CI/CD pipelines.
- To support custom domains and SSL/TLS.

## Supported Application Platforms

Azure App Service supports various application stacks, including:

- .NET
- Java
- Node.js
- Python
- PHP
- Custom containers

Supported versions and operating-system options depend on the selected App Service configuration.

## Important App Service Components

### 1. App Service Plan

An App Service Plan defines the underlying compute resources and pricing tier for the application.

It determines:

- Operating system.
- Region.
- Pricing tier.
- Available compute resources.
- Scaling capabilities.

Multiple web apps can share an App Service Plan, subject to platform and configuration compatibility.

### 2. Web App

A Web App is the application resource where we deploy our application code or supported container.

### 3. Deployment Slots

Deployment Slots provide separate deployment environments for an App Service application.

Example:

- Production
- Staging
- Development

We can deploy a new version into a staging slot, test it, and then swap it with production.

### 4. Custom Domains

We can configure custom domains such as:

`www.example.com`

### 5. SSL/TLS Certificates

App Service supports HTTPS configuration using supported certificate options.

### 6. Autoscaling

Depending on the selected App Service Plan tier, we can configure scale-out and scale-in capabilities.

## App Service Deployment Methods

We can deploy applications using:

- Azure DevOps Pipelines.
- GitHub Actions.
- ZIP deployment.
- Azure CLI.
- Supported IDE deployment tools.
- Container image deployment.

## Example: Deploying a Java Application

Suppose we have a Java Spring Boot application.

Our CI/CD pipeline:

1. Developer pushes code to GitHub.
2. Azure Pipeline triggers.
3. Maven builds the application.
4. SonarQube performs code quality analysis.
5. Tests execute.
6. The application package is generated.
7. The pipeline deploys the application to Azure App Service.
8. Application health is verified.

## Deployment Slots Example

Suppose the production application is running on:

`myapp.azurewebsites.net`

We create a staging slot:

`myapp-staging.azurewebsites.net`

We deploy a new version to staging and perform validation.

After successful testing, we swap the staging and production slots.

This reduces deployment downtime and risk, although application behavior and configuration should still be validated.

## Azure App Service vs Azure VM

| Feature | App Service | Azure VM |
|---|---|---|
| Service Model | PaaS | IaaS |
| OS Management | Microsoft manages platform OS | Customer manages guest OS |
| Application Deployment | Managed platform | Manual or automated setup |
| Infrastructure Management | Less | More |
| Scaling | Built-in platform options | VM or VMSS scaling |
| SSH/RDP | Limited platform-specific access | Full supported OS access |
| Use Case | Web apps and APIs | Custom infrastructure and workloads |

## Azure App Service vs AWS Elastic Beanstalk

| Feature | Azure App Service | AWS Elastic Beanstalk |
|---|---|---|
| Service Model | PaaS | Managed application platform |
| Purpose | Host web apps and APIs | Deploy and manage applications |
| Scaling | Built-in options | Supported autoscaling |
| CI/CD | Azure DevOps and GitHub Actions | AWS and third-party CI/CD |
| Cloud Provider | Azure | AWS |

## Important Interview Questions

**Q1. What is Azure App Service?**

Azure App Service is a PaaS service used to host web applications and APIs without managing the underlying virtual machines.

**Q2. What is an App Service Plan?**

An App Service Plan defines the compute resources, operating system, region, and pricing tier used by App Service applications.

**Q3. What are deployment slots?**

Deployment slots provide separate environments where we can deploy and test application versions before swapping them into production.

**Q4. What is the difference between App Service and Azure VM?**

App Service is a managed PaaS offering, while Azure VM provides IaaS infrastructure with operating-system-level control.

**Q5. How do you deploy an application to Azure App Service using Azure DevOps?**

I create a CI/CD pipeline that builds and tests the application, generates the deployment package, authenticates using a service connection, and deploys the application using the Azure App Service deployment task or supported deployment method.

**Q6. How do you reduce downtime during App Service deployment?**

I use deployment slots, deploy the new version to staging, validate it, and swap the staging slot with production.

---

# 9. Azure Functions

## What are Azure Functions?

Azure Functions is a serverless compute service that allows us to execute code in response to events without managing the underlying server infrastructure.

We write the function code, configure the trigger, and Azure handles the execution environment according to the selected hosting plan.

## Why do we use Azure Functions?

- To execute event-driven workloads.
- To automate background tasks.
- To process messages.
- To execute scheduled jobs.
- To build serverless APIs.
- To integrate with Azure services.
- To reduce infrastructure management.

## Important Azure Functions Concepts

### 1. Function App

A Function App is the resource that hosts one or more functions.

### 2. Function

A function is a unit of code that performs a specific task.

### 3. Trigger

A trigger determines when a function executes.

### 4. Binding

Bindings provide a way to connect functions with other services for input and output.

## Types of Azure Functions Triggers

### 1. HTTP Trigger

Executes a function when an HTTP request is received.

Example:

A user calls an API endpoint, and the function executes.

### 2. Timer Trigger

Executes a function on a schedule.

Example:

Run a cleanup job every day at midnight.

### 3. Blob Trigger

Executes when a new blob is added or updated in Azure Storage, depending on the trigger configuration.

Example:

Process uploaded files automatically.

### 4. Queue Trigger

Executes when a message is available in an Azure Storage Queue.

Example:

Process background jobs from a queue.

### 5. Service Bus Trigger

Executes when a message arrives in an Azure Service Bus entity.

Example:

Process order events asynchronously.

### 6. Event Hub Trigger

Executes when events are received from Azure Event Hubs.

Example:

Process streaming telemetry data.

## Azure Functions Hosting Plans

Azure Functions offers different hosting options.

Common options include:

- Flex Consumption.
- Consumption.
- Premium.
- Dedicated App Service Plan.
- Container Apps-based hosting options where supported.

The selected plan affects scaling, execution limits, networking, and billing.

## Example: Automated VM Monitoring

Suppose an organization wants to execute a script every morning to check VM status and generate a report.

We can create a Timer Trigger Azure Function.

Execution flow:

Timer Trigger → Azure Function → Query VM Status → Generate Report → Send Notification

## Azure Functions vs Azure App Service

| Feature | Azure Functions | Azure App Service |
|---|---|---|
| Purpose | Event-driven code execution | Host web applications and APIs |
| Execution | Trigger-based | Request/application-based |
| Serverless | Supported hosting plans | Managed PaaS |
| Scaling | Plan-dependent automatic scaling | Plan-dependent scaling |
| Use Case | Background tasks and event processing | Websites and APIs |

## Azure Functions vs AWS Lambda

| Feature | Azure Functions | AWS Lambda |
|---|---|---|
| Provider | Azure | AWS |
| Purpose | Serverless compute | Serverless compute |
| Trigger | HTTP, Timer, Queue, Events | API Gateway, SQS, EventBridge, etc. |
| Monitoring | Azure Monitor and Application Insights | CloudWatch |
| Deployment | Azure Functions Core Tools, CLI, CI/CD | AWS CLI, SAM, CDK, CI/CD |

## Important Interview Questions

**Q1. What are Azure Functions?**

Azure Functions is a serverless compute service used to execute code based on events or triggers without managing the underlying server infrastructure.

**Q2. What is a trigger?**

A trigger defines the event that causes an Azure Function to execute.

**Q3. What is a Timer Trigger?**

A Timer Trigger executes an Azure Function according to a configured schedule.

**Q4. What is the difference between Azure Functions and App Service?**

Azure Functions is mainly designed for event-driven execution, while App Service is designed to host continuously available web applications and APIs.

**Q5. What is the equivalent of Azure Functions in AWS?**

AWS Lambda.

---

# 10. Azure Container Instances (ACI)

## What is Azure Container Instances?

Azure Container Instances is a service that allows us to run containers in Azure without managing virtual machines or a Kubernetes cluster.

It provides a simple way to execute containerized applications.

## Why do we use ACI?

- To run containers quickly.
- To execute short-lived workloads.
- To run development and testing containers.
- To execute batch jobs.
- To run isolated container workloads.
- To avoid managing VM infrastructure.

## Important ACI Features

- Container deployment without managing VMs.
- Supports Linux and Windows container scenarios, subject to current platform support.
- Container groups.
- Configurable CPU and memory.
- Environment variables.
- Container logs.
- Persistent storage integration through supported mounts.
- Public or private networking configurations.

## What is a Container Group?

A container group is the top-level resource in Azure Container Instances.

It can contain one or more containers that share certain resources and lifecycle characteristics.

Containers in a group can share:

- Network resources.
- Storage volumes.
- Lifecycle.

## Example

Suppose we have a Python application that processes files uploaded to Azure Storage.

We create a Docker image and deploy it to ACI.

The container executes the required processing task without creating a VM or Kubernetes cluster.

## ACI vs Azure VM

| Feature | ACI | Azure VM |
|---|---|---|
| Deployment | Container-based | VM-based |
| OS Management | Managed container infrastructure | Customer manages guest OS |
| Startup | Generally fast | VM provisioning required |
| Use Case | Container workloads | General-purpose workloads |
| Infrastructure Management | Less | More |

## ACI vs AKS

| Feature | ACI | AKS |
|---|---|---|
| Purpose | Run containers simply | Orchestrate container applications |
| Kubernetes | No | Yes |
| Scaling | Depends on deployment approach | Kubernetes-based scaling |
| Management | Simple container execution | Cluster and workload management |
| Use Case | Simple jobs and isolated containers | Production microservices and orchestration |

## Important Interview Questions

**Q1. What is Azure Container Instances?**

ACI is a service that allows us to run containers in Azure without managing virtual machines or Kubernetes clusters.

**Q2. What is the difference between ACI and AKS?**

ACI runs containers without Kubernetes orchestration, whereas AKS provides managed Kubernetes for orchestrating containerized applications.

**Q3. What is a container group?**

A container group is a collection of containers that share networking, storage, and lifecycle characteristics.

**Q4. When would you use ACI?**

I would use ACI for simple containerized workloads, testing, short-lived tasks, and scenarios where Kubernetes orchestration is unnecessary.

---

# 11. Azure Batch

## What is Azure Batch?

Azure Batch is a service used to run large-scale parallel and high-performance computing workloads in Azure.

It allows us to execute many jobs across a pool of compute nodes.

## Why do we use Azure Batch?

- To process large datasets.
- To execute parallel workloads.
- To run scientific calculations.
- To perform rendering tasks.
- To execute large-scale data processing jobs.
- To run computational workloads without manually managing individual VMs.

## Important Azure Batch Components

### 1. Batch Account

The Batch Account provides access to the Azure Batch service.

### 2. Pool

A Pool is a collection of compute nodes used to execute jobs.

### 3. Compute Nodes

Compute Nodes are the individual VMs that execute tasks.

### 4. Job

A Job is a logical collection of tasks.

### 5. Task

A Task is an individual unit of work executed on a compute node.

## Example

Suppose a company needs to process 10,000 images.

Instead of processing them sequentially on one server, we can use Azure Batch.

Execution:

1. Create a Batch Account.
2. Create a Pool of compute nodes.
3. Create a Job.
4. Submit multiple image-processing Tasks.
5. Azure Batch distributes the tasks across available compute nodes.
6. Collect the output.

## Azure Batch vs Azure Functions

| Feature | Azure Batch | Azure Functions |
|---|---|---|
| Purpose | Large-scale batch computing | Event-driven execution |
| Workloads | Parallel and compute-intensive jobs | Event-triggered code |
| Compute | Pools of compute nodes | Hosting-plan dependent |
| Use Case | Image processing at scale | API and scheduled automation |

## Important Interview Questions

**Q1. What is Azure Batch?**

Azure Batch is a service that runs large-scale parallel and high-performance computing workloads using pools of compute nodes.

**Q2. What is a Pool in Azure Batch?**

A Pool is a collection of compute nodes used to execute Batch jobs and tasks.

**Q3. What is the difference between Job and Task?**

A Job is a collection of tasks, whereas a Task is an individual unit of work.

**Q4. When do we use Azure Batch?**

We use Azure Batch for large-scale parallel processing, scientific computing, rendering, and data processing workloads.

---

# 12. VM Backup and Recovery

## What is Azure VM Backup?

Azure VM Backup is a service provided by Azure Backup that protects virtual machines by creating recovery points.

It allows us to restore VMs or recover their data after accidental deletion, corruption, or other failures.

## Why do we use Azure VM Backup?

- To protect critical workloads.
- To recover deleted or corrupted data.
- To support disaster recovery strategies.
- To meet backup and retention requirements.
- To reduce data loss.
- To restore VMs after failures.

## Important Azure Backup Components

### 1. Recovery Services Vault

A Recovery Services Vault is a management resource used to store and manage backup data for supported workloads.

### 2. Backup Policy

A Backup Policy defines:

- Backup frequency.
- Backup schedule.
- Retention period.
- Recovery point configuration.

### 3. Recovery Point

A Recovery Point represents a point-in-time backup that can be used for restoration.

### 4. Restore Operation

A restore operation recovers a VM or selected data using available recovery points and supported restore options.

## Azure VM Backup Process

1. Create a Recovery Services Vault.
2. Configure the backup policy.
3. Select the Azure VM.
4. Enable backup.
5. Azure performs backups according to the configured policy.
6. Monitor backup jobs.
7. Restore the VM or data when required.

## Types of Restore Options

Depending on the workload and backup configuration, Azure Backup supports options such as:

- Create a new VM from a recovery point.
- Restore disks.
- Restore files or folders.
- Replace or recover supported VM resources.

## Example

Suppose a production VM is accidentally deleted or its data becomes corrupted.

We can use Azure Backup recovery points to restore the VM or recover the required disks and data.

## Azure Backup vs Azure Site Recovery

| Feature | Azure Backup | Azure Site Recovery |
|---|---|---|
| Purpose | Backup and restore | Disaster recovery |
| Main Focus | Data protection | Business continuity |
| Recovery | Restore from recovery points | Failover to recovery infrastructure |
| Use Case | Recover deleted or corrupted data | Recover workloads after major outages |

## Important Interview Questions

**Q1. What is Azure Backup?**

Azure Backup is a managed service used to protect Azure VMs and supported workloads by creating and managing recovery points.

**Q2. What is a Recovery Services Vault?**

It is a vault used to manage backup data and recovery operations for supported workloads.

**Q3. What is a backup policy?**

A backup policy defines backup schedules, frequency, and retention settings.

**Q4. What is the difference between Azure Backup and Azure Site Recovery?**

Azure Backup protects data and provides restoration, whereas Azure Site Recovery supports disaster recovery and workload failover.

**Q5. How do you restore an Azure VM?**

I identify the required recovery point, select the appropriate restore option, configure the restore operation, and validate the recovered VM and application.

---

# 13. Azure VM Extensions

## What are Azure VM Extensions?

Azure VM Extensions are small applications or configuration components that can be installed on Azure Virtual Machines to automate post-deployment configuration and management tasks.

They help us configure VMs without manually connecting to each machine.

## Why do we use VM Extensions?

- To automate software installation.
- To configure monitoring agents.
- To manage VM settings.
- To execute scripts.
- To improve security.
- To automate post-deployment tasks.
- To integrate VMs with Azure management services.

## Common Azure VM Extensions

### 1. Custom Script Extension

Executes scripts on an Azure VM.

Use case:

Install Nginx, Java, Git, or other required packages.

### 2. Azure Monitor Agent Extension

Installs and manages the Azure Monitor Agent on supported VMs.

Use case:

Collect logs and performance data.

### 3. Dependency Agent

Supports dependency and process-related data collection for supported monitoring scenarios.

### 4. VM Access Extension

Supports certain VM access and password or SSH key management operations.

### 5. Desired State Configuration Extension

Historically used for VM configuration management through DSC. The appropriate current configuration-management approach should be selected based on the operating system and supported Azure capabilities.

## Example

Suppose we create 20 Linux VMs for an application environment.

We need to install:

- Java
- Git
- Nginx
- Monitoring agent

Instead of connecting to every VM manually, we can use VM Extensions and automation scripts to configure the required software.

## Important Interview Questions

**Q1. What are Azure VM Extensions?**

VM Extensions are components that help automate configuration, monitoring, security, and management tasks on Azure Virtual Machines.

**Q2. Why do we use VM Extensions?**

To automate post-deployment tasks such as software installation, monitoring agent setup, and configuration.

**Q3. Can VM Extensions execute scripts?**

Yes. The Custom Script Extension can execute scripts on supported Azure VMs.

**Q4. Are VM Extensions supported on both Windows and Linux?**

Yes, although individual extensions have specific operating-system and version support requirements.

---

# 14. Custom Script Extensions

## What is Custom Script Extension?

Custom Script Extension is an Azure VM Extension that allows us to execute scripts on Azure Virtual Machines.

It supports automation of software installation and VM configuration.

We can use shell scripts on supported Linux VMs and PowerShell scripts on supported Windows VMs.

## Why do we use Custom Script Extension?

- To install software automatically.
- To configure applications.
- To execute startup configuration tasks.
- To automate post-deployment activities.
- To reduce manual administration.
- To integrate VM configuration into Infrastructure as Code workflows.

## Example: Install Nginx on an Ubuntu VM

Create a script named:

`install-nginx.sh`

```bash
#!/bin/bash

sudo apt-get update -y
sudo apt-get install nginx -y

sudo systemctl enable nginx
sudo systemctl start nginx

echo "Nginx installation completed"
```

We can execute this script through the Linux Custom Script Extension.

## Azure CLI Example

```bash
az vm extension set \
  --resource-group DevOps-RG \
  --vm-name Linux-VM \
  --name CustomScript \
  --publisher Microsoft.Azure.Extensions \
  --settings '{"commandToExecute":"sudo apt-get update -y && sudo apt-get install nginx -y"}'
```

## Windows PowerShell Example

```powershell
Install-WindowsFeature -Name Web-Server -IncludeManagementTools

Start-Service W3SVC

Set-Service W3SVC -StartupType Automatic
```

This script installs and starts IIS on a supported Windows Server VM.

## Custom Script Extension vs VM Run Command

| Feature | Custom Script Extension | VM Run Command |
|---|---|---|
| Purpose | VM configuration and script execution | Execute commands on an existing VM |
| Usage | Extension-based deployment | On-demand execution |
| Automation | Suitable for provisioning workflows | Suitable for troubleshooting and operations |
| Script | Local or supported remote script configuration | Inline or supported script execution |
| Integration | VM provisioning and IaC | Operational management |

## Important Points

- Scripts must be compatible with the VM operating system.
- Required permissions must be available.
- Network access may be required to download packages.
- Script execution status should be monitored.
- Repeated execution should be designed carefully to avoid unwanted side effects.
- Secrets should not be hardcoded in scripts.
- Use managed identities and secure secret-management approaches where appropriate.

## Interview Questions

**Q1. What is Custom Script Extension?**

Custom Script Extension is an Azure VM Extension that allows us to execute shell scripts or PowerShell scripts on Azure VMs.

**Q2. Why do we use Custom Script Extension?**

We use it to automate software installation, application configuration, and post-deployment tasks.

**Q3. Can we use Custom Script Extension on Linux and Windows VMs?**

Yes. We use shell scripts for Linux and PowerShell scripts for Windows, subject to extension support.

**Q4. How do you troubleshoot a failed Custom Script Extension?**

I check:

1. Extension provisioning status.
2. Script execution logs.
3. Script permissions.
4. Package repository connectivity.
5. Network connectivity.
6. Operating-system compatibility.
7. Required permissions.
8. Script exit code.

---

# 15. Important Azure Compute Services Comparisons

## 15.1 Azure VM vs App Service vs Azure Functions

| Feature | Azure VM | App Service | Azure Functions |
|---|---|---|---|
| Service Model | IaaS | PaaS | Serverless compute |
| OS Management | Customer | Microsoft-managed platform | Hosting-plan dependent |
| Main Purpose | General workloads | Web applications and APIs | Event-driven execution |
| Infrastructure Control | High | Limited | Limited |
| Scaling | Manual or VMSS | App Service scaling | Plan-dependent scaling |
| Use Case | Custom servers | Websites and APIs | Background and event processing |

## 15.2 Availability Set vs Availability Zone

| Feature | Availability Set | Availability Zone |
|---|---|---|
| Infrastructure | Fault and update domains | Separate physical datacenters |
| Failure Protection | Local infrastructure failures | Zone-level failures |
| Physical Isolation | No separate datacenter guarantee | Yes |
| Availability | Improved | Higher zone-level resilience |

## 15.3 VMSS vs Availability Set

| Feature | VMSS | Availability Set |
|---|---|---|
| Main Purpose | Manage and scale VM instances | Improve VM availability |
| Autoscaling | Supported | No built-in VM group autoscaling |
| Instance Management | Group management | Logical VM grouping |
| Load Balancing | Supported integrations | Separate traffic distribution may be required |
| Use Case | Dynamic workloads | Fixed VM workloads requiring availability |

## 15.4 ACI vs AKS vs Azure VM

| Feature | ACI | AKS | Azure VM |
|---|---|---|---|
| Purpose | Run containers | Orchestrate containers | Run virtual machines |
| Kubernetes | No | Yes | Can host Kubernetes |
| Management | Simple | Kubernetes-based | OS-level management |
| Scaling | Depends on deployment | Kubernetes autoscaling | Manual or VMSS |
| Use Case | Simple container jobs | Production container platforms | Custom infrastructure |

## 15.5 Azure Backup vs Azure Site Recovery

| Feature | Azure Backup | Azure Site Recovery |
|---|---|---|
| Purpose | Data protection | Disaster recovery |
| Recovery | Restore data and VMs | Failover and failback |
| Main Focus | Backup retention | Business continuity |
| Use Case | Accidental deletion and corruption | Major infrastructure outage |

## 15.6 Azure VM Extension vs Custom Script Extension

| Feature | VM Extension | Custom Script Extension |
|---|---|---|
| Meaning | General VM extension framework | Specific extension |
| Purpose | Configuration and management tasks | Script execution |
| Examples | Monitoring, access, scripts | Software installation and configuration |
| Scope | Multiple extension types | Script-based automation |

---

# 16. Real-Time DevOps Scenario: Deploying an Application on Azure VMs

## Scenario

Suppose an organization wants to deploy a Java Spring Boot application on Azure Virtual Machines.

We need to design the infrastructure and automate the deployment using Azure DevOps.

## Step 1: Create Infrastructure

Create:

- Resource Group.
- Virtual Network.
- Subnets.
- Network Security Groups.
- Azure Virtual Machines.
- Managed Disks.

## Step 2: Configure VM Availability

Deploy multiple application VMs using:

- Availability Zones, where supported and required.
- VM Scale Sets for scalable workloads.

## Step 3: Configure VM Image

Select an Ubuntu or supported Linux image.

For standardization, we can use a custom image with Java and required dependencies already installed.

## Step 4: Configure VM Extensions

Use Custom Script Extension to:

- Install Java.
- Install required packages.
- Configure application directories.
- Install monitoring agents.

## Step 5: Configure Load Balancing

Deploy Azure Load Balancer or Application Gateway depending on the application traffic requirements.

## Step 6: Configure CI/CD Pipeline

Our pipeline can follow this flow:

```text
Developer Pushes Code
        |
        v
Azure Repos / GitHub
        |
        v
Azure DevOps Pipeline
        |
        v
Maven Build
        |
        v
Unit Tests
        |
        v
SonarQube Analysis
        |
        v
Build Artifact
        |
        v
Deploy to Azure VMs
        |
        v
Health Check
        |
        v
Application Monitoring
```

## Step 7: Configure Monitoring

Use:

- Azure Monitor.
- Log Analytics Workspace.
- Azure Monitor Agent.
- Application Insights, where appropriate.

Monitor:

- CPU utilization.
- Memory usage.
- Disk utilization.
- Network traffic.
- Application availability.
- Application logs.

## Step 8: Configure Backup

Enable Azure Backup for important VMs.

Configure appropriate backup schedules and retention policies.

## Step 9: Configure Autoscaling

If the application needs dynamic VM scaling, configure Virtual Machine Scale Sets with suitable scaling rules.

---

# 17. Scenario-Based Azure Compute Interview Questions

## Scenario 1: Azure VM CPU Usage Is High

**Question:** An Azure VM is experiencing 95% CPU utilization. How will you troubleshoot?

**Answer:**

I will:

1. Check CPU metrics in Azure Monitor.
2. Identify the process consuming high CPU.
3. Check application logs.
4. Review recent deployments or configuration changes.
5. Check whether the application has increased traffic.
6. Optimize the application if possible.
7. Consider resizing the VM if more CPU resources are required.
8. Consider VMSS autoscaling if the workload needs dynamic scaling.

Linux commands:

```bash
top
htop
ps aux --sort=-%cpu | head
uptime
```

## Scenario 2: Azure VM Is Not Accessible

**Question:** You cannot connect to an Azure VM. How will you troubleshoot?

**Answer:**

I will check:

1. VM power state.
2. Public or private connectivity path.
3. NSG inbound rules.
4. Route tables and UDRs.
5. Azure Firewall configuration.
6. SSH or RDP service status.
7. Operating-system firewall.
8. VM boot diagnostics.
9. Azure Bastion or VPN connectivity, if used.

## Scenario 3: Application Traffic Suddenly Increases

**Question:** Your application is receiving more traffic than usual. How will you handle it?

**Answer:**

I will monitor CPU, memory, and request metrics.

If the application is hosted on VM Scale Sets, I will configure autoscaling based on suitable metrics.

I will also use a load-balancing solution to distribute incoming traffic across healthy instances.

## Scenario 4: VM Is Running but Application Is Down

**Question:** The VM is running, but the application is not accessible.

**Answer:**

I will check:

1. Application service status.
2. Application logs.
3. Listening ports.
4. NSG rules.
5. Operating-system firewall.
6. Load balancer backend health.
7. Health probe configuration.
8. Application dependencies.
9. Disk space and memory.

Linux commands:

```bash
systemctl status nginx
systemctl status myapp
ss -tulnp
df -h
free -m
journalctl -xe
```

## Scenario 5: How Do You Deploy an Application to Azure App Service?

**Answer:**

I configure a CI/CD pipeline using Azure DevOps or GitHub Actions.

The pipeline checks out source code, builds the application, executes tests, performs code quality checks, and deploys the artifact to Azure App Service using an authorized service connection.

For production deployments, I can use deployment slots to validate the new version before swapping it into production.

## Scenario 6: How Do You Reduce VM Infrastructure Costs?

**Answer:**

I will:

1. Identify underutilized VMs.
2. Right-size VM sizes.
3. Stop or deallocate unused VMs.
4. Use appropriate VM families.
5. Evaluate Azure Reserved VM Instances or Savings Plans for eligible predictable workloads.
6. Use autoscaling where appropriate.
7. Review managed disk sizes and performance tiers.
8. Monitor resource utilization using Azure Monitor.

## Scenario 7: A VM Deployment Requires the Same Software on 20 Servers

**Question:** How will you automate the installation?

**Answer:**

I can use:

- Custom Script Extension.
- Azure VM Extensions.
- Azure Compute Gallery custom images.
- Infrastructure as Code tools such as Terraform.

For repeatable deployments, I prefer standardized images or automated configuration scripts rather than manually installing software on each VM.

## Scenario 8: How Do You Protect Azure VMs from Datacenter Failure?

**Answer:**

I deploy supported VM instances across multiple Availability Zones within the same Azure region.

I configure load balancing and application health checks.

I also ensure that data and dependencies are designed for zone-level resilience.

## Scenario 9: How Do You Recover an Accidentally Deleted VM?

**Answer:**

First, I check whether the VM has a valid Azure Backup recovery point.

Then I select the appropriate restore option, such as restoring a new VM or recovering disks.

After restoration, I validate networking, application services, and data consistency.

## Scenario 10: When Would You Use Azure Functions Instead of Azure VMs?

**Answer:**

I would use Azure Functions when the workload is event-driven, such as processing queue messages, executing scheduled jobs, or responding to HTTP requests.

I would choose Azure VMs when I need operating-system-level control, custom software installation, or long-running workloads that require VM infrastructure.

## Scenario 11: How Do You Deploy a Container Without Kubernetes?

**Answer:**

I can use Azure Container Instances to run the container without managing a Kubernetes cluster.

For more complex container orchestration and microservices, I would consider Azure Kubernetes Service.

## Scenario 12: How Would You Run a Large Number of Parallel Jobs?

**Answer:**

I would consider Azure Batch.

I can create a compute pool, submit a job, and distribute individual tasks across available compute nodes.

---

# 18. Important Azure CLI Commands

## 1. Login to Azure

```bash
az login
```

## 2. List Subscriptions

```bash
az account list --output table
```

## 3. Select Subscription

```bash
az account set --subscription "SUBSCRIPTION_ID"
```

## 4. Create Resource Group

```bash
az group create \
  --name DevOps-RG \
  --location eastus
```

## 5. Create Linux VM

```bash
az vm create \
  --resource-group DevOps-RG \
  --name Linux-VM \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --admin-username azureuser \
  --generate-ssh-keys
```

## 6. List VMs

```bash
az vm list \
  --resource-group DevOps-RG \
  --output table
```

## 7. Show VM Details

```bash
az vm show \
  --resource-group DevOps-RG \
  --name Linux-VM \
  --show-details
```

## 8. Start VM

```bash
az vm start \
  --resource-group DevOps-RG \
  --name Linux-VM
```

## 9. Stop VM

```bash
az vm stop \
  --resource-group DevOps-RG \
  --name Linux-VM
```

## 10. Deallocate VM

```bash
az vm deallocate \
  --resource-group DevOps-RG \
  --name Linux-VM
```

## 11. Restart VM

```bash
az vm restart \
  --resource-group DevOps-RG \
  --name Linux-VM
```

## 12. Resize VM

```bash
az vm resize \
  --resource-group DevOps-RG \
  --name Linux-VM \
  --size Standard_D2s_v5
```

## 13. List Available VM Sizes

```bash
az vm list-sizes \
  --location eastus \
  --output table
```

## 14. List VM Images

```bash
az vm image list \
  --location eastus \
  --output table
```

## 15. Execute Command on VM

```bash
az vm run-command invoke \
  --resource-group DevOps-RG \
  --name Linux-VM \
  --command-id RunShellScript \
  --scripts "uptime"
```

## 16. List VM Extensions

```bash
az vm extension list \
  --resource-group DevOps-RG \
  --vm-name Linux-VM \
  --output table
```

## 17. Install Custom Script Extension

```bash
az vm extension set \
  --resource-group DevOps-RG \
  --vm-name Linux-VM \
  --name CustomScript \
  --publisher Microsoft.Azure.Extensions \
  --settings '{"commandToExecute":"sudo apt-get update -y && sudo apt-get install nginx -y"}'
```

## 18. Create Availability Set

```bash
az vm availability-set create \
  --resource-group DevOps-RG \
  --name Web-AvailabilitySet \
  --platform-fault-domain-count 2 \
  --platform-update-domain-count 5
```

## 19. List Availability Sets

```bash
az vm availability-set list \
  --resource-group DevOps-RG \
  --output table
```

## 20. List VM Scale Sets

```bash
az vmss list \
  --resource-group DevOps-RG \
  --output table
```

## 21. Create VM Scale Set

```bash
az vmss create \
  --resource-group DevOps-RG \
  --name Web-VMSS \
  --image Ubuntu2204 \
  --instance-count 2 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --upgrade-policy-mode automatic
```

## 22. List App Services

```bash
az webapp list \
  --resource-group DevOps-RG \
  --output table
```

## 23. List Function Apps

```bash
az functionapp list \
  --resource-group DevOps-RG \
  --output table
```

## 24. List Container Instances

```bash
az container list \
  --resource-group DevOps-RG \
  --output table
```

## 25. Check VM Instance View

```bash
az vm get-instance-view \
  --resource-group DevOps-RG \
  --name Linux-VM
```

---

# 19. Linux Commands for Azure VM Troubleshooting

As a DevOps engineer, you should know these Linux commands.

## 1. Check CPU Utilization

```bash
top
```

## 2. Check Memory Usage

```bash
free -m
```

## 3. Check Disk Usage

```bash
df -h
```

## 4. Check Disk Partitions

```bash
lsblk
```

## 5. Check Running Processes

```bash
ps aux
```

## 6. Check High CPU Processes

```bash
ps aux --sort=-%cpu | head
```

## 7. Check High Memory Processes

```bash
ps aux --sort=-%mem | head
```

## 8. Check Service Status

```bash
systemctl status nginx
```

## 9. Restart Service

```bash
sudo systemctl restart nginx
```

## 10. Check System Logs

```bash
journalctl -xe
```

## 11. Check Boot Logs

```bash
journalctl -b
```

## 12. Check Listening Ports

```bash
ss -tulnp
```

## 13. Check Network Connectivity

```bash
ping google.com
```

## 14. Check DNS

```bash
nslookup google.com
```

## 15. Check Application Logs

```bash
tail -f /var/log/syslog
```

## 16. Check Current Processes

```bash
ps -ef
```

---

# 20. Azure Compute Services Hands-On Practice Checklist

Use this checklist to prepare practically for interviews.

## Azure Virtual Machines

- [ ] Create an Azure Resource Group.
- [ ] Create an Ubuntu VM.
- [ ] Create a Windows VM.
- [ ] Connect to a Linux VM using SSH.
- [ ] Connect to a Windows VM using RDP or Bastion.
- [ ] Stop and start a VM.
- [ ] Deallocate a VM.
- [ ] Resize a VM.
- [ ] Attach a managed data disk.
- [ ] Configure NSG rules.
- [ ] Check VM metrics using Azure Monitor.

## VM Availability and Scaling

- [ ] Create an Availability Set.
- [ ] Understand Fault Domains.
- [ ] Understand Update Domains.
- [ ] Deploy VMs across Availability Zones.
- [ ] Create a Virtual Machine Scale Set.
- [ ] Configure VMSS autoscaling.
- [ ] Test scale-out and scale-in.
- [ ] Understand VMSS upgrade policies.

## VM Images

- [ ] Create a VM using a Marketplace image.
- [ ] Understand custom images.
- [ ] Explore Azure Compute Gallery.
- [ ] Understand image definitions and versions.
- [ ] Learn how to deploy VMs from a custom image.

## PaaS and Serverless

- [ ] Create an App Service Plan.
- [ ] Deploy a sample Web App.
- [ ] Configure deployment slots.
- [ ] Perform a slot swap.
- [ ] Create an Azure Function.
- [ ] Configure an HTTP Trigger.
- [ ] Configure a Timer Trigger.
- [ ] Understand Function App monitoring.

## Container Services

- [ ] Create an Azure Container Instance.
- [ ] Deploy a Docker image to ACI.
- [ ] Check container logs.
- [ ] Understand container groups.
- [ ] Compare ACI with AKS.

## Backup and Automation

- [ ] Create a Recovery Services Vault.
- [ ] Enable VM Backup.
- [ ] Configure a backup policy.
- [ ] Restore a VM from a recovery point.
- [ ] Install a VM Extension.
- [ ] Execute a Custom Script Extension.
- [ ] Troubleshoot failed VM extensions.
- [ ] Practice Azure CLI VM commands.

---

# 21. Most Important Interview Topics – Revision Priority

For an Azure DevOps Engineer / AWS DevOps Engineer interview, prioritize these topics.

## High Priority

1. Azure Virtual Machines.
2. VM Sizes and Types.
3. VM Images.
4. Availability Sets.
5. Availability Zones.
6. Virtual Machine Scale Sets.
7. Azure App Services.
8. Azure Functions.
9. VM Backup and Recovery.
10. VM Extensions.
11. Custom Script Extensions.

## Medium Priority

1. Azure Dedicated Hosts.
2. Azure Container Instances.
3. Azure Batch.
4. VM Image Management.
5. VMSS Upgrade Policies.

## Important Concepts to Remember

- Azure VM = Infrastructure as a Service.
- VM Size = CPU, RAM, storage, and network capabilities.
- VM Image = Template used to create VMs.
- Availability Set = Fault Domain and Update Domain protection.
- Availability Zone = Separate physical datacenter location.
- VMSS = Group of VMs with scaling capabilities.
- Dedicated Host = Dedicated physical server for a customer.
- App Service = Managed platform for hosting web applications and APIs.
- Azure Functions = Serverless event-driven compute.
- ACI = Run containers without managing VMs or Kubernetes.
- Azure Batch = Large-scale parallel processing.
- Azure Backup = Backup and recovery.
- VM Extension = Automate VM management and configuration.
- Custom Script Extension = Execute scripts on Azure VMs.

---

# 22. Official Microsoft Documentation

Use these Microsoft Learn resources for additional learning.

## Azure Virtual Machines

https://learn.microsoft.com/azure/virtual-machines/overview

## VM Sizes

https://learn.microsoft.com/azure/virtual-machines/sizes/overview

## VM Images

https://learn.microsoft.com/azure/virtual-machines/shared-image-galleries

## Availability Sets

https://learn.microsoft.com/azure/virtual-machines/availability-set-overview

## Availability Zones

https://learn.microsoft.com/azure/reliability/availability-zones-overview

## Virtual Machine Scale Sets

https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview

## Azure Dedicated Host

https://learn.microsoft.com/azure/virtual-machines/dedicated-hosts

## Azure App Service

https://learn.microsoft.com/azure/app-service/overview

## Azure Functions

https://learn.microsoft.com/azure/azure-functions/functions-overview

## Azure Container Instances

https://learn.microsoft.com/azure/container-instances/container-instances-overview

## Azure Batch

https://learn.microsoft.com/azure/batch/batch-technical-overview

## Azure Backup

https://learn.microsoft.com/azure/backup/backup-azure-vms-introduction

## VM Extensions

https://learn.microsoft.com/azure/virtual-machines/extensions/overview

## Custom Script Extension

https://learn.microsoft.com/azure/virtual-machines/extensions/custom-script-linux

---

# Final Interview Preparation Advice

For an Azure DevOps Engineer interview, do not just memorize definitions. Understand when to select each compute service and how to troubleshoot it.

You should be able to explain:

1. How to create and configure an Azure VM.
2. How to select the right VM size.
3. How to deploy VMs across Availability Zones.
4. How to configure VMSS autoscaling.
5. How to deploy applications using Azure App Service.
6. How to automate background tasks using Azure Functions.
7. How to deploy containers using ACI.
8. How to configure VM backup and restore.
9. How to automate VM configuration using Custom Script Extension.
10. How to troubleshoot CPU, memory, disk, application, and VM connectivity issues.

For practical DevOps preparation, focus especially on Azure VMs, VMSS, App Service, Azure Functions, Azure Backup, and VM Extensions.
