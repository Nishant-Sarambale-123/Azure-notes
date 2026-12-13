# 13. Infrastructure as Code (IaC) – Complete Interview Notes

Infrastructure as Code (IaC) is one of the most important concepts for Azure DevOps and Cloud DevOps Engineers.

It allows us to create, configure, manage, and provision cloud infrastructure using code instead of manually creating resources through the Azure Portal.

For a DevOps Engineer, Terraform is particularly important because it supports Azure, AWS, and other cloud providers.

---

## 1. Infrastructure as Code Concepts

### What is Infrastructure as Code (IaC)?

Infrastructure as Code is a practice of managing and provisioning infrastructure through configuration files instead of manual processes.

Using IaC, we can create resources such as:

- Virtual Machines
- Virtual Networks (VNet)
- Subnets
- Network Security Groups (NSG)
- Storage Accounts
- Azure Kubernetes Service (AKS)
- Azure Container Registry (ACR)
- Azure Load Balancer
- Azure Key Vault
- Azure SQL Database

### Traditional Infrastructure vs IaC

| Traditional Approach | Infrastructure as Code |
|---|---|
| Manually create resources | Create resources using code |
| Time-consuming | Faster provisioning |
| Human errors are possible | Consistent configuration |
| Difficult to reproduce | Easy to reproduce |
| Manual tracking | Version-controlled configuration |
| Difficult to maintain | Easier to maintain |

### How IaC Works

1. Write infrastructure configuration files.
2. Store the code in Git.
3. Run the IaC tool.
4. The tool checks the required infrastructure.
5. It creates, updates, or deletes resources.
6. The cloud provider provisions the infrastructure.

### Types of IaC

**1. Declarative IaC**

You define the desired final infrastructure state. The tool determines how to achieve it.

Examples:
- Terraform
- ARM Templates
- Bicep

**2. Imperative IaC**

You specify the commands or steps required to create infrastructure.

Examples:
- Azure CLI scripts
- PowerShell scripts
- Shell scripts

### Benefits of IaC

- Infrastructure automation.
- Faster provisioning.
- Consistent environments.
- Version control.
- Easy rollback of configuration changes.
- Reduced manual errors.
- Reusable infrastructure.
- Better disaster recovery.
- Supports CI/CD automation.

**Interview Question: What is Infrastructure as Code?**

Infrastructure as Code is the practice of provisioning and managing infrastructure through configuration files. Instead of manually creating Azure resources, we use tools such as Terraform, ARM templates, and Bicep to automate infrastructure deployment.

---

## 2. Terraform on Azure

### What is Terraform?

Terraform is an open-source Infrastructure as Code tool developed by HashiCorp.

It allows us to provision and manage cloud infrastructure using declarative configuration files written in HashiCorp Configuration Language (HCL).

Terraform supports multiple cloud providers, including:

- Microsoft Azure
- Amazon Web Services (AWS)
- Google Cloud Platform (GCP)
- VMware
- Kubernetes

### Why Use Terraform with Azure?

Terraform can automate the creation and management of Azure infrastructure.

For example, instead of manually creating an Azure Virtual Network, subnet, and virtual machine, we can define these resources in Terraform configuration files.

### Terraform Architecture

```text
Terraform Configuration
(main.tf, variables.tf, outputs.tf)
              |
              v
        Terraform CLI
 (init -> validate -> plan -> apply)
              |
              v
       AzureRM Provider
              |
              v
       Microsoft Azure
   (VNet, VM, Storage, AKS, etc.)
```

### Terraform Workflow on Azure

1. Install Terraform.
2. Install Azure CLI if required for authentication.
3. Authenticate with Azure.
4. Configure the AzureRM provider.
5. Create Terraform configuration files.
6. Initialize Terraform.
7. Validate the configuration.
8. Generate an execution plan.
9. Apply the configuration.
10. Verify resources in Azure.

### Example: Create an Azure Resource Group

Terraform configuration:

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

resource "azurerm_resource_group" "example" {
  name     = "rg-devops-demo"
  location = "Central India"
}
```

Variables:

```hcl
variable "subscription_id" {
  description = "Azure subscription ID"
  type        = string
}
```

Run the following commands:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Terraform creates the resource group in Azure.

**Interview Question: How do you use Terraform with Azure?**

I configure the AzureRM provider and authenticate Terraform with Azure using an approved identity, such as a service principal or managed identity. Then I write HCL configuration files for Azure resources, initialize Terraform, validate the configuration, review the execution plan, and apply it to provision infrastructure.

---

## 3. Azure Resource Manager (ARM) Templates

### What is Azure Resource Manager?

Azure Resource Manager (ARM) is the deployment and management service for Azure resources.

ARM templates are JSON-based files used to define Azure infrastructure declaratively.

They allow us to deploy multiple Azure resources consistently.

### Features of ARM Templates

- JSON-based configuration.
- Declarative infrastructure deployment.
- Supports parameterization.
- Supports variables and outputs.
- Supports dependencies between resources.
- Integrates with Azure DevOps pipelines.
- Supports repeatable deployments.
- Supports resource groups and subscription-level deployments.

### Example: ARM Template for Storage Account

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storageAccountName": {
      "type": "string"
    }
  },
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-05-01",
      "name": "[parameters('storageAccountName')]",
      "location": "[resourceGroup().location]",
      "sku": {
        "name": "Standard_LRS"
      },
      "kind": "StorageV2",
      "properties": {
        "minimumTlsVersion": "TLS1_2",
        "supportsHttpsTrafficOnly": true
      }
    }
  ]
}
```

### Explanation

| Property | Description |
|---|---|
| `$schema` | Defines the ARM template schema |
| `contentVersion` | Template version |
| `parameters` | Accepts input values |
| `resources` | Defines Azure resources |
| `type` | Resource provider and resource type |
| `apiVersion` | API version |
| `location` | Azure region |
| `sku` | Resource pricing/performance tier |
| `properties` | Resource-specific configuration |

### Deploy ARM Template Using Azure CLI

```bash
az deployment group create \
  --resource-group rg-devops-demo \
  --template-file azuredeploy.json \
  --parameters storageAccountName=mystorage12345
```

### ARM Template vs Terraform

| ARM Template | Terraform |
|---|---|
| JSON-based | HCL-based |
| Azure-focused | Multi-cloud |
| Native Azure deployment technology | Third-party IaC tool |
| ARM manages deployment operations | Terraform manages state |
| Supports Azure deployments | Supports multiple providers |
| Uses ARM deployment history | Uses Terraform state |

**Interview Question: What is an ARM template?**

An ARM template is a JSON-based declarative Infrastructure as Code file used to deploy and manage Azure resources. It allows us to define infrastructure configurations and deploy them consistently through Azure Resource Manager.

---

## 4. Bicep

### What is Azure Bicep?

Bicep is a declarative Infrastructure as Code language developed by Microsoft for deploying Azure resources.

It is designed as a simpler alternative to writing ARM templates directly in JSON.

Bicep files use the `.bicep` extension.

### Why Use Bicep?

ARM templates can become lengthy and difficult to maintain because they use JSON.

Bicep provides a cleaner syntax and makes infrastructure definitions easier to read and manage.

### Features of Bicep

- Simple and readable syntax.
- Azure-native IaC solution.
- Supports parameters and variables.
- Supports modules.
- Supports resource dependencies.
- Integrates with Azure CLI.
- Supports deployment validation.
- Compiles into ARM JSON templates.

### Example: Create an Azure Storage Account

```bicep
param storageAccountName string
param location string = resourceGroup().location

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
  }
}
```

### Explanation

- `param`: Defines input parameters.
- `resource`: Defines an Azure resource.
- `location`: Defines the deployment region.
- `sku`: Specifies the resource pricing/performance tier.
- `properties`: Defines resource-specific settings.

### Deploy Bicep Using Azure CLI

```bash
az deployment group create \
  --resource-group rg-devops-demo \
  --template-file main.bicep \
  --parameters storageAccountName=mystorage12345
```

### ARM vs Bicep vs Terraform

| Feature | ARM | Bicep | Terraform |
|---|---|---|---|
| Language | JSON | Bicep | HCL |
| Cloud support | Azure | Azure | Multi-cloud |
| Readability | Verbose | Simple | Simple |
| State management | ARM deployment/resource management | ARM deployment/resource management | Terraform state |
| Azure integration | Native | Native | AzureRM provider |
| Modules | Linked/nested templates | Native modules | Native modules |

**Interview Question: What is the difference between ARM and Bicep?**

ARM templates use JSON, which can be verbose. Bicep provides a cleaner, more readable syntax for defining Azure resources. Bicep compiles into ARM JSON and uses Azure Resource Manager for deployment.

---

## 5. Terraform Providers

### What is a Terraform Provider?

A Terraform provider is a plugin that allows Terraform to communicate with external platforms and services.

Providers expose resources and data sources that Terraform can manage.

For Azure, we commonly use the AzureRM provider.

### Common Terraform Providers

| Provider | Purpose |
|---|---|
| azurerm | Microsoft Azure |
| aws | Amazon Web Services |
| google | Google Cloud |
| kubernetes | Kubernetes |
| helm | Helm deployments |
| docker | Docker resources |
| vsphere | VMware vSphere |

### AzureRM Provider Configuration

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}
```

### Important Provider Concepts

**1. Provider Source**

Defines where Terraform downloads the provider.

```hcl
source = "hashicorp/azurerm"
```

**2. Provider Version**

Specifies the provider version or version constraint.

```hcl
version = "~> 4.0"
```

**3. Provider Authentication**

Terraform must authenticate with Azure before creating resources.

Common authentication methods include:

- Azure CLI authentication.
- Service principal authentication.
- Managed identity authentication.
- Workload identity federation.

For CI/CD, prefer workload identity federation or managed identity where supported, rather than storing long-lived credentials in pipeline files.

**Interview Question: What is a Terraform provider?**

A provider is a plugin that enables Terraform to communicate with a cloud platform or external service. For Azure, we use the AzureRM provider to create and manage resources such as virtual machines, storage accounts, VNets, and AKS clusters.

---

## 6. Terraform Variables

### What are Terraform Variables?

Terraform variables allow us to pass dynamic values into configuration files instead of hardcoding values.

They make Terraform configurations reusable and flexible across multiple environments.

### Example Without Variables

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-dev"
  location = "Central India"
}
```

Here, the resource group name and location are hardcoded.

### Example Using Variables

`variables.tf`

```hcl
variable "resource_group_name" {
  type        = string
  description = "Resource group name"
  default     = "rg-dev"
}

variable "location" {
  type    = string
  default = "Central India"
}
```

`main.tf`

```hcl
resource "azurerm_resource_group" "example" {
  name     = var.resource_group_name
  location = var.location
}
```

### How to Pass Variable Values

Using `terraform.tfvars`:

```hcl
resource_group_name = "rg-production"
location            = "East US"
```

Using command line:

```bash
terraform apply \
  -var="resource_group_name=rg-production" \
  -var="location=East US"
```

### Types of Terraform Variables

| Variable Type | Example |
|---|---|
| String | `"Central India"` |
| Number | `3` |
| Boolean | `true` |
| List | `["dev", "qa", "prod"]` |
| Map | `{ environment = "dev" }` |
| Object | Structured configuration |
| Tuple | Multiple values with different types |
| Set | Unique collection of values |

### Environment-Based Variables

We can maintain separate variable files:

```text
terraform/
  main.tf
  variables.tf
  dev.tfvars
  qa.tfvars
  prod.tfvars
```

Execute:

```bash
terraform apply -var-file="dev.tfvars"
```

**Interview Question: Why do we use Terraform variables?**

Terraform variables help avoid hardcoding values. They allow us to reuse the same configuration across development, QA, and production environments by passing different values through variable files or pipeline parameters.

---

## 7. Terraform Outputs

### What are Terraform Outputs?

Terraform outputs allow us to display important information about resources created by Terraform.

They can also be used to expose information from one module to another.

### Example

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-devops-demo"
  location = "Central India"
}

output "resource_group_name" {
  value = azurerm_resource_group.example.name
}

output "resource_group_location" {
  value = azurerm_resource_group.example.location
}
```

### Display Outputs

```bash
terraform output
```

Display a specific output:

```bash
terraform output resource_group_name
```

### Common Output Examples

- Resource group name.
- Virtual Network ID.
- Subnet ID.
- Public IP address.
- Storage Account name.
- AKS cluster name.
- Application endpoint.

### Sensitive Outputs

Some outputs may contain sensitive information.

```hcl
output "connection_string" {
  value     = azurerm_storage_account.example.primary_connection_string
  sensitive = true
}
```

The `sensitive` flag helps prevent normal display of the value, but it does not encrypt or remove it from Terraform state.

**Interview Question: What is the purpose of Terraform outputs?**

Terraform outputs display useful information about provisioned resources. For example, after creating an Azure Virtual Network, we can output its ID and use it in another module or deployment process.

---

## 8. Terraform Modules

### What are Terraform Modules?

A Terraform module is a collection of Terraform configuration files grouped together to create reusable infrastructure components.

Modules help organize infrastructure code and reduce duplication.

### Why Do We Use Modules?

Suppose we need to create the same infrastructure for three environments:

- Development
- QA
- Production

Instead of writing separate Terraform configurations for each environment, we can create reusable modules.

### Example Directory Structure

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
│
└── modules/
    └── resource-group/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

### Module Configuration

`modules/resource-group/main.tf`

```hcl
resource "azurerm_resource_group" "this" {
  name     = var.resource_group_name
  location = var.location
}
```

`modules/resource-group/variables.tf`

```hcl
variable "resource_group_name" {
  type = string
}

variable "location" {
  type = string
}
```

`modules/resource-group/outputs.tf`

```hcl
output "resource_group_id" {
  value = azurerm_resource_group.this.id
}
```

Root `main.tf`

```hcl
module "dev_resource_group" {
  source = "./modules/resource-group"

  resource_group_name = "rg-dev"
  location            = "Central India"
}
```

### Types of Modules

**1. Root Module**

The directory where Terraform commands are executed.

**2. Child Module**

A module called by another module.

**3. Published Module**

A reusable module stored in a module registry or another supported source.

### Advantages of Modules

- Reusability.
- Better code organization.
- Easy maintenance.
- Reduced duplication.
- Standardized infrastructure.
- Environment consistency.

**Interview Question: What is a Terraform module?**

A Terraform module is a reusable collection of Terraform configuration files. We use modules to create standardized infrastructure components such as VNets, subnets, virtual machines, and AKS clusters, reducing code duplication across environments.

---

## 9. Terraform State Management

### What is Terraform State?

Terraform state is a file that stores information about infrastructure managed by Terraform.

The default state file is:

```text
terraform.tfstate
```

Terraform uses state to map configuration resources to actual infrastructure resources.

### Why is Terraform State Important?

Terraform state helps Terraform:

- Track created resources.
- Understand the current infrastructure.
- Identify configuration changes.
- Determine what needs to be created, updated, or deleted.
- Maintain resource dependencies.
- Avoid unnecessary resource recreation.

### Example

Suppose Terraform creates:

- One Azure Resource Group.
- One Virtual Network.
- Two Subnets.
- One Network Security Group.

Terraform records the resource information in its state file.

During the next execution, Terraform compares:

1. Configuration files.
2. Current state.
3. Actual infrastructure.

Based on this comparison, Terraform determines what changes are needed.

### Important Terraform State Files

| File | Purpose |
|---|---|
| terraform.tfstate | Current state snapshot |
| terraform.tfstate.backup | Previous local state backup |
| .terraform.lock.hcl | Locks provider selections and checksums |

### Important Commands

Lists resources tracked in the current state:

```bash
terraform state list
```

Displays details of a specific resource:

```bash
terraform state show azurerm_resource_group.example
```

Retrieves the current state snapshot:

```bash
terraform state pull
```

### State Security

Terraform state may contain sensitive values such as:

- Passwords.
- Connection strings.
- Resource identifiers.
- Other sensitive configuration data.

Best practices:

- Never commit state files to public Git repositories.
- Use a secure remote backend.
- Enable encryption at rest.
- Restrict access through RBAC.
- Enable state locking where supported.
- Avoid exposing state contents in pipeline logs.

**Interview Question: What is Terraform state?**

Terraform state is a file that maintains the mapping between Terraform configuration and actual infrastructure. Terraform uses it to track resources and calculate changes during plan and apply operations.

---

## 10. Remote Backend

### What is a Terraform Remote Backend?

A remote backend stores Terraform state outside the local machine.

In Azure, we commonly use an Azure Storage Account with a Blob Container to store Terraform state.

### Why Use a Remote Backend?

Imagine five DevOps engineers are working on the same infrastructure.

If every engineer maintains a separate local state file, the files can become inconsistent.

A remote backend provides a centralized state location.

### Azure Storage Backend Architecture

```text
 Engineer 1     Engineer 2     Engineer 3
      \              |              /
       \             |             /
        \            |            /
         Azure Pipeline
                |
                v
       Azure Blob Storage
          (Remote State)
                |
                v
        Azure Infrastructure
       (VNet, VM, AKS, etc.)
```

### Configure Azure Storage Backend

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "stterraformstate123"
    container_name       = "tfstate"
    key                  = "dev.terraform.tfstate"
  }
}
```

The backend Storage Account and container must exist before Terraform initializes this backend.

### Initialize Remote Backend

```bash
terraform init
```

### Important Backend Concepts

| Concept | Description |
|---|---|
| Resource Group | Contains the backend Storage Account |
| Storage Account | Stores Terraform state |
| Blob Container | Holds state blobs |
| Key | State file name/path |
| State Locking | Prevents conflicting state operations |
| RBAC | Controls access to backend storage |

The AzureRM backend supports state locking and consistency checking through Azure Blob Storage capabilities.

### Backend Best Practices

- Use a dedicated Storage Account for Terraform state.
- Enable blob versioning and soft delete.
- Restrict access using Azure RBAC.
- Prefer Microsoft Entra ID authentication.
- Use separate state keys for different environments.
- Avoid storing credentials in backend configuration files.
- Enable appropriate storage network restrictions.

**Interview Question: Why do you use a remote backend?**

We use a remote backend to store Terraform state centrally instead of maintaining separate local state files. In Azure, we use Azure Blob Storage as the backend. It supports centralized collaboration, access control, state locking, and state recovery capabilities.

---

## 11. Terraform Plan and Apply

These are two of the most important Terraform commands.

### Terraform Plan

`terraform plan` previews the infrastructure changes Terraform intends to make.

It compares the configuration with the current state and actual infrastructure.

Command:

```bash
terraform plan
```

It displays:

- Resources to create.
- Resources to update.
- Resources to delete.
- Changes to resource properties.

### Common Plan Symbols

| Symbol | Meaning |
|---|---|
| `+` | Create resource |
| `-` | Destroy resource |
| `~` | Update resource in place |
| `-/+` | Destroy and recreate resource |

### Terraform Apply

`terraform apply` executes the planned infrastructure changes.

Command:

```bash
terraform apply
```

Terraform normally asks for confirmation before making changes.

To automatically approve:

```bash
terraform apply -auto-approve
```

Use automatic approval only when your pipeline includes the necessary validation, authorization, and approval controls.

### Recommended Workflow

```bash
terraform init

terraform fmt -check

terraform validate

terraform plan -out=tfplan

terraform apply tfplan
```

### Difference Between Plan and Apply

| Terraform Plan | Terraform Apply |
|---|---|
| Previews changes | Executes changes |
| Does not intentionally provision changes | Provisions infrastructure |
| Helps identify risks | Modifies infrastructure |
| Used before deployment | Used to deploy infrastructure |

**Interview Question: What is the difference between Terraform Plan and Apply?**

Terraform Plan shows the changes Terraform intends to perform without applying them. Terraform Apply executes those changes and creates, updates, or deletes infrastructure according to the configuration.

---

## 12. Terraform Destroy

### What is Terraform Destroy?

`terraform destroy` is used to delete infrastructure managed by the current Terraform configuration and state.

It removes resources that Terraform manages, subject to dependencies and provider behavior.

### Command

```bash
terraform destroy
```

Terraform displays the resources that will be destroyed and asks for confirmation.

To skip confirmation:

```bash
terraform destroy -auto-approve
```

### Example

Suppose Terraform created:

- Resource Group.
- Virtual Network.
- Subnet.
- Virtual Machine.
- Network Security Group.

Running `terraform destroy` can delete these resources.

### Important Precautions

- Do not run destroy in production without authorization.
- Review the destruction plan.
- Check dependencies.
- Confirm backups and data retention.
- Protect critical resources.
- Restrict destroy permissions in CI/CD pipelines.

**Interview Question: What is Terraform Destroy?**

Terraform Destroy is used to remove infrastructure managed by Terraform. Before executing it, I review the destruction plan and verify that the target resources can safely be deleted, especially in production environments.

---

## 13. Import Existing Resources

### What is Terraform Import?

Terraform Import allows us to bring existing infrastructure under Terraform management.

Suppose an Azure Virtual Network was created manually through the Azure Portal.

Now the team wants to manage it using Terraform.

Instead of deleting and recreating it, we can import the existing resource into Terraform state.

### Example

Existing Azure resource:

```text
Resource Group: rg-production
VNet: vnet-production
```

First, define the corresponding resource in Terraform:

```hcl
resource "azurerm_virtual_network" "existing" {
  name                = "vnet-production"
  location            = "Central India"
  resource_group_name = "rg-production"
  address_space       = ["10.0.0.0/16"]
}
```

Then import the existing resource:

```bash
terraform import \
  azurerm_virtual_network.existing \
  "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-production/providers/Microsoft.Network/virtualNetworks/vnet-production"
```

### Important Points

- The resource must be declared in Terraform configuration.
- The import command updates Terraform state.
- Import does not automatically generate complete Terraform configuration.
- You must ensure the configuration matches the existing resource.
- Run `terraform plan` after importing to identify unwanted changes.

### Terraform Import Block

Terraform also supports declarative import blocks.

```hcl
import {
  to = azurerm_virtual_network.existing

  id = "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-production/providers/Microsoft.Network/virtualNetworks/vnet-production"
}
```

Then run:

```bash
terraform plan
terraform apply
```

**Interview Question: How do you import an existing Azure resource into Terraform?**

I first define the resource block in Terraform configuration. Then I use the `terraform import` command with the Azure resource ID to import it into Terraform state. After importing, I run Terraform Plan and adjust the configuration to match the existing resource.

---

## 14. Infrastructure Provisioning Through Pipelines

### What is Infrastructure Provisioning Through Pipelines?

It means automating infrastructure creation and updates through a CI/CD pipeline rather than running Terraform commands manually.

Azure Pipelines can execute Terraform commands to provision Azure resources.

### Why Integrate Terraform with Azure Pipelines?

- Automated infrastructure deployment.
- Consistent infrastructure.
- Centralized execution.
- Git-based change tracking.
- Approval-based production deployment.
- Reduced manual intervention.
- Better auditability.

### Typical Terraform CI/CD Workflow

```text
Developer commits Terraform code
              |
              v
       Azure Repos / GitHub
              |
              v
       Azure Pipeline Trigger
              |
              v
      Terraform Init and Validate
              |
              v
         Terraform Plan
              |
              v
       Review and Approval
              |
              v
         Terraform Apply
              |
              v
      Azure Infrastructure
```

### Example Azure Pipeline YAML

The following is a simplified example. Create an Azure Resource Manager service connection named `azure-service-connection` and configure the Terraform backend before using it.

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

variables:
  terraformVersion: '1.9.8'

steps:
  - task: TerraformInstaller@1
    displayName: Install Terraform
    inputs:
      terraformVersion: $(terraformVersion)

  - task: AzureCLI@2
    displayName: Terraform Init, Validate and Plan
    inputs:
      azureSubscription: 'azure-service-connection'
      scriptType: bash
      scriptLocation: inlineScript
      inlineScript: |
        cd terraform

        terraform init

        terraform fmt -check

        terraform validate

        terraform plan -out=tfplan

  - task: PublishPipelineArtifact@1
    displayName: Publish Terraform Plan
    inputs:
      targetPath: 'terraform/tfplan'
      artifact: 'terraform-plan'
```

### Example Deployment Stage

This stage illustrates applying a previously published plan artifact. In a production pipeline, download the plan artifact and use the same Terraform configuration, provider versions, backend, and compatible execution environment that generated it.

```yaml
- stage: Deploy
  displayName: Deploy Infrastructure
  dependsOn: Validate

  jobs:
    - deployment: TerraformApply
      environment: 'Azure-Production'

      strategy:
        runOnce:
          deploy:
            steps:
              - download: current
                artifact: terraform-plan

              - task: AzureCLI@2
                displayName: Terraform Apply
                inputs:
                  azureSubscription: 'azure-service-connection'
                  scriptType: bash
                  scriptLocation: inlineScript
                  inlineScript: |
                    cd terraform

                    terraform init

                    terraform apply \
                      -auto-approve \
                      "$(Pipeline.Workspace)/terraform-plan/tfplan"
```

**Implementation Note:** The plan artifact must be placed at the path expected by the apply stage. In real pipelines, also pin tool/provider versions and protect the plan artifact because it may contain sensitive values. Configure the Azure DevOps environment with approval checks for production.

### Important Terraform Pipeline Tasks

| Task | Purpose |
|---|---|
| TerraformInstaller | Installs Terraform |
| TerraformTask | Runs Terraform commands |
| AzureCLI | Authenticates and executes Azure CLI commands |
| PublishPipelineArtifact | Publishes plan files or other pipeline outputs |
| DownloadPipelineArtifact | Downloads pipeline artifacts |

Note: Terraform tasks may come from a marketplace extension; AzureCLI is a built-in Azure Pipelines task.

### Best Practices for Terraform Pipelines

- Store Terraform code in Git.
- Use remote state.
- Use separate environments and state keys.
- Run `terraform fmt` and `terraform validate`.
- Generate and review Terraform plans.
- Use approval checks before production apply.
- Use secure service connections.
- Avoid storing secrets in YAML.
- Restrict access to plan artifacts and state files.
- Prevent concurrent conflicting deployments.

**Interview Question: How do you provision Azure infrastructure using Azure Pipelines?**

I store Terraform code in Azure Repos or GitHub. Azure Pipelines triggers when code is committed. The pipeline installs Terraform, initializes the backend, validates the configuration, and generates a Terraform plan. After reviewing the plan and receiving the required approval, a deployment stage executes Terraform Apply to provision Azure infrastructure.

---

## 15. Terraform Drift Detection

### What is Infrastructure Drift?

Infrastructure drift occurs when actual cloud infrastructure becomes different from the configuration defined in Terraform.

This commonly happens when someone manually modifies resources through the Azure Portal, Azure CLI, or another automation tool.

### Example

Terraform configuration defines:

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-production"
  location = "Central India"
}
```

Suppose an engineer manually changes a resource configuration in Azure.

The actual infrastructure may now differ from what Terraform expects.

This difference is called configuration drift.

### How Terraform Detects Drift

Terraform can detect drift when it refreshes the state information from the actual infrastructure during planning.

Run:

```bash
terraform plan
```

Terraform compares:

1. Terraform configuration.
2. Stored Terraform state.
3. Actual Azure infrastructure.

It identifies differences and proposes the necessary changes.

### Example

| Configuration | Actual Azure Infrastructure |
|---|---|
| VM size: Standard_B2s | VM size: Standard_D2s_v5 |
| NSG allows port 443 | NSG also allows port 22 |
| Storage replication: LRS | Storage replication: GRS |

Terraform can identify these differences and show proposed corrective actions.

### Drift Detection Using Refresh-Only Plan

```bash
terraform plan -refresh-only
```

This previews changes to Terraform state based on the actual infrastructure.

To update the state to reflect the actual infrastructure:

```bash
terraform apply -refresh-only
```

**Important:** Refresh-only operations update Terraform's recorded state. They do not automatically restore the actual infrastructure to match the configuration.

To reconcile infrastructure back to the declared configuration, review and apply a normal Terraform plan.

### Drift Detection Best Practices

- Run regular Terraform plans.
- Avoid unauthorized manual changes.
- Use Azure RBAC to restrict modifications.
- Monitor infrastructure changes.
- Store Terraform code in Git.
- Use scheduled pipeline runs.
- Review drift before applying corrective changes.

**Interview Question: What is Terraform drift detection?**

Terraform drift detection identifies differences between the actual cloud infrastructure and the desired configuration defined in Terraform. We can run `terraform plan` to identify these changes. After reviewing the plan, we can apply corrective changes to bring the infrastructure back to the desired state.

---

## 16. Important Terraform Commands for Interviews

| Command | Purpose |
|---|---|
| `terraform init` | Initializes working directory and downloads providers |
| `terraform fmt` | Formats Terraform files |
| `terraform validate` | Validates configuration syntax and internal consistency |
| `terraform plan` | Previews infrastructure changes |
| `terraform apply` | Applies infrastructure changes |
| `terraform destroy` | Destroys managed infrastructure |
| `terraform output` | Displays output values |
| `terraform show` | Displays current state or a saved plan |
| `terraform state list` | Lists resources in state |
| `terraform state show` | Displays a resource from state |
| `terraform import` | Imports existing infrastructure into state |
| `terraform refresh` | Legacy state refresh command |
| `terraform plan -refresh-only` | Previews state updates from actual infrastructure |
| `terraform workspace list` | Lists workspaces |
| `terraform workspace new` | Creates a workspace |
| `terraform providers` | Displays provider requirements |
| `terraform graph` | Generates a dependency graph |

---

## 17. Important Interview Questions and Answers

**Q1. What is Infrastructure as Code?**

Infrastructure as Code is the practice of managing infrastructure through configuration files instead of manual provisioning. Tools like Terraform, ARM, and Bicep help automate cloud infrastructure deployment.

**Q2. What is Terraform?**

Terraform is an open-source IaC tool developed by HashiCorp. It uses HCL configuration files to provision and manage infrastructure across multiple cloud providers.

**Q3. What is the difference between Terraform and ARM templates?**

Terraform uses HCL and supports multiple cloud providers. ARM templates use JSON and are designed specifically for Azure deployments.

**Q4. What is Bicep?**

Bicep is Microsoft's declarative IaC language for Azure. It provides a simpler syntax than ARM JSON templates and compiles into ARM templates.

**Q5. What is a Terraform provider?**

A provider is a plugin that allows Terraform to communicate with external platforms. AzureRM is the commonly used provider for Azure infrastructure.

**Q6. What is a Terraform variable?**

A Terraform variable allows us to pass dynamic values into configuration files, making the infrastructure code reusable across environments.

**Q7. What is Terraform output?**

Terraform outputs display useful information about provisioned infrastructure, such as resource IDs, public IP addresses, and resource names.

**Q8. What is a Terraform module?**

A module is a reusable collection of Terraform configuration files. It helps organize infrastructure code and reduce duplication.

**Q9. What is Terraform state?**

Terraform state stores information about the infrastructure managed by Terraform. It maps Terraform resources to actual cloud resources.

**Q10. What is a remote backend?**

A remote backend stores Terraform state centrally. In Azure, we commonly use Azure Blob Storage to maintain shared state.

**Q11. What is the difference between Terraform Plan and Apply?**

Plan previews the infrastructure changes, while Apply executes those changes and provisions or updates infrastructure.

**Q12. What is Terraform Destroy?**

Terraform Destroy deletes infrastructure managed by the current Terraform state.

**Q13. How do you import an existing Azure resource into Terraform?**

I define the corresponding resource block and use `terraform import` with the Azure resource ID. After importing, I run Terraform Plan to ensure the configuration matches the existing resource.

**Q14. What is Terraform drift?**

Drift occurs when actual infrastructure differs from the desired Terraform configuration, often because of manual changes made outside Terraform.

**Q15. How do you manage Terraform state in a team?**

I use Azure Blob Storage as a remote backend, configure Azure RBAC, use separate state keys for different environments, and enable state locking and blob versioning.

**Q16. How do you use Terraform in Azure DevOps?**

I integrate Terraform into Azure Pipelines. The pipeline initializes Terraform, validates the code, generates a plan, waits for approval when required, and applies the infrastructure changes.

**Q17. What happens if Terraform Apply fails?**

Terraform may have already created or modified some resources before encountering an error. I check the error message, inspect the actual infrastructure and Terraform state, fix the underlying issue, and generate a new plan before applying again. I do not assume that a failed apply means no changes occurred.

**Q18. What is the difference between Terraform refresh and plan?**

Terraform Plan previews proposed infrastructure changes and refreshes information from the provider during planning. The legacy `terraform refresh` command updates state directly based on actual infrastructure. Today, `terraform plan -refresh-only` is generally preferred for reviewing refresh changes before updating state.

**Q19. How do you manage different environments using Terraform?**

I use reusable modules and separate environment-specific variable files, such as `dev.tfvars`, `qa.tfvars`, and `prod.tfvars`. I also maintain separate state files or backend keys to isolate environments.

**Q20. Why should we not store Terraform state in Git?**

Terraform state may contain sensitive information and should not be exposed through source control. I use a secure remote backend such as Azure Blob Storage with appropriate encryption, access controls, and recovery features.

---

## 18. Practical Hands-on Learning Checklist

Use this checklist to prepare for practical interviews.

- [ ] Install Terraform and Azure CLI
- [ ] Authenticate Terraform with Azure
- [ ] Configure AzureRM provider
- [ ] Create an Azure Resource Group
- [ ] Create an Azure Storage Account
- [ ] Create a Virtual Network and subnet
- [ ] Create an Azure Virtual Machine
- [ ] Use variables and outputs
- [ ] Create reusable Terraform modules
- [ ] Configure Azure Blob Storage remote backend
- [ ] Execute terraform init, validate, plan, and apply
- [ ] Import an existing Azure resource
- [ ] Create a Terraform pipeline in Azure DevOps
- [ ] Configure production approval before apply
- [ ] Test Terraform drift detection
- [ ] Practice Terraform destroy in a disposable environment

---

## 19. What to Focus on for a 3-Year DevOps Engineer Interview

| Priority | Topic |
|---|---|
| High | Terraform architecture and workflow |
| High | AzureRM provider |
| High | Variables and outputs |
| High | Terraform modules |
| High | State management and remote backend |
| High | Plan, Apply, Destroy |
| High | Terraform with Azure Pipelines |
| High | Import and drift detection |
| Medium | ARM templates |
| Medium | Bicep |

### Final Preparation Advice

Spend most of your practical learning time on:

1. Terraform with Azure.
2. Remote state management.
3. Reusable Terraform modules.
4. Terraform variables and outputs.
5. Terraform with Azure Pipelines.
6. Infrastructure drift detection.

These skills also transfer directly to AWS DevOps interviews, where you can use the AWS provider instead of AzureRM.
