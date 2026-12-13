# 20. Azure Automation and Scripting – Detailed Interview Notes

## 1. Introduction to Azure Automation and Scripting

### What is Automation?

Automation is the process of using scripts, tools, and services to execute repetitive tasks without requiring manual intervention.

In DevOps, automation is used to:
- Provision cloud infrastructure.
- Deploy applications.
- Configure virtual machines.
- Manage cloud resources.
- Monitor infrastructure.
- Execute scheduled jobs.
- Clean up unused resources.
- Manage backups.
- Integrate different services.
- Reduce operational errors.

### What is Azure Automation?

Azure Automation is an Azure cloud service that helps automate repetitive infrastructure and operational tasks.

It provides capabilities such as:
- Runbooks.
- Scheduled automation.
- Process automation.
- Configuration management capabilities for supported scenarios.
- Integration with Azure resources.
- Automation using PowerShell and Python runbooks.

### Real-Time Example

Suppose an organization has 50 development virtual machines.

The company wants to:
- Start development VMs at 9 AM.
- Stop them at 8 PM.
- Remove temporary resources every weekend.
- Generate a report of running VMs.

Instead of performing these tasks manually, we can use:
- Azure CLI.
- Azure PowerShell.
- Python.
- Azure Automation Accounts.
- Runbooks.
- Schedules.

### Benefits of Automation

1. Reduces manual work.
2. Improves deployment consistency.
3. Reduces human errors.
4. Saves operational time.
5. Supports repeatable infrastructure provisioning.
6. Improves resource utilization.
7. Supports scheduled maintenance.
8. Helps implement DevOps practices.

---

## 2. Azure CLI Scripting

### What is Azure CLI?

Azure CLI is a cross-platform command-line tool used to create, manage, and automate Azure resources.

It supports:
- Windows.
- Linux.
- macOS.
- Azure Cloud Shell.

Azure CLI commands generally start with `az`.

### Why Do We Use Azure CLI?

As a DevOps Engineer, we use Azure CLI to:
- Create resource groups.
- Create virtual machines.
- Manage storage accounts.
- Configure networking.
- Manage AKS clusters.
- Deploy applications.
- Automate infrastructure provisioning.
- Integrate Azure operations into CI/CD pipelines.

### Basic Azure CLI Commands

**1. Login to Azure**

```bash
az login
```

**2. Check Current Subscription**

```bash
az account show
```

**3. List Subscriptions**

```bash
az account list --output table
```

**4. Set Subscription**

```bash
az account set --subscription "<subscription-id>"
```

**5. Create Resource Group**

```bash
az group create \
  --name my-resource-group \
  --location eastus
```

**6. List Resource Groups**

```bash
az group list --output table
```

**7. Delete Resource Group**

```bash
az group delete \
  --name my-resource-group \
  --yes
```

### Azure CLI Scripting Example

Create a resource group and storage account:

```bash
#!/bin/bash

RESOURCE_GROUP="dev-resource-group"
LOCATION="eastus"
STORAGE_ACCOUNT="devstorage12345"

echo "Creating Resource Group..."

az group create \
  --name "$RESOURCE_GROUP" \
  --location "$LOCATION"

echo "Creating Storage Account..."

az storage account create \
  --name "$STORAGE_ACCOUNT" \
  --resource-group "$RESOURCE_GROUP" \
  --location "$LOCATION" \
  --sku Standard_LRS \
  --kind StorageV2

echo "Azure resources created successfully."
```

Note: Storage account names must be globally unique and follow Azure naming rules.

### Useful Azure CLI Commands for DevOps

| Task | Command |
|---|---|
| Login | `az login` |
| Show account | `az account show` |
| List resource groups | `az group list` |
| Create resource group | `az group create` |
| List VMs | `az vm list` |
| Start VM | `az vm start` |
| Stop VM | `az vm stop` |
| Restart VM | `az vm restart` |
| List storage accounts | `az storage account list` |
| List AKS clusters | `az aks list` |
| Get AKS credentials | `az aks get-credentials` |
| List deployments | `az deployment group list` |

### Azure CLI in CI/CD Pipelines

Azure CLI can be used inside Azure Pipelines to automate resource provisioning and deployment.

Example Azure Pipelines YAML:

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: AzureCLI@2
  displayName: Create Azure Resource Group
  inputs:
    azureSubscription: 'my-service-connection'
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      az group create \
        --name dev-resource-group \
        --location eastus

      echo "Resource group created successfully."
```

**Interview Point:** AzureCLI@2 uses an Azure Resource Manager service connection to authenticate to Azure. The service connection must have the required permissions.

---

## 3. Azure PowerShell Scripting

### What is Azure PowerShell?

Azure PowerShell is a collection of PowerShell modules used to manage Azure resources.

The main module is `Az`.

It provides PowerShell cmdlets for managing:
- Virtual machines.
- Storage accounts.
- Resource groups.
- Virtual networks.
- Azure Kubernetes Service.
- Azure identities.
- Azure subscriptions.

### Why Do We Use Azure PowerShell?

- Automate Azure administration.
- Manage multiple resources.
- Execute repetitive operational tasks.
- Create and configure infrastructure.
- Manage Azure resources using scripts.
- Integrate automation with CI/CD pipelines.

### Install Azure PowerShell

```powershell
Install-Module -Name Az -Repository PSGallery -Force
```

Import the module:

```powershell
Import-Module Az
```

### Basic Azure PowerShell Commands

**1. Login to Azure**

```powershell
Connect-AzAccount
```

**2. Get Current Context**

```powershell
Get-AzContext
```

**3. List Subscriptions**

```powershell
Get-AzSubscription
```

**4. Select Subscription**

```powershell
Set-AzContext -SubscriptionId "<subscription-id>"
```

**5. Create Resource Group**

```powershell
New-AzResourceGroup `
  -Name "dev-resource-group" `
  -Location "EastUS"
```

**6. List Resource Groups**

```powershell
Get-AzResourceGroup
```

**7. Remove Resource Group**

```powershell
Remove-AzResourceGroup `
  -Name "dev-resource-group" `
  -Force
```

### PowerShell Automation Script Example

Create multiple resource groups:

```powershell
$resourceGroups = @(
    "dev-resource-group",
    "qa-resource-group",
    "uat-resource-group"
)

foreach ($rg in $resourceGroups) {

    Write-Output "Creating Resource Group: $rg"

    New-AzResourceGroup `
      -Name $rg `
      -Location "EastUS"
}

Write-Output "Resource groups created successfully."
```

### Start and Stop Azure VMs

Start a VM:

```powershell
Start-AzVM `
  -ResourceGroupName "dev-resource-group" `
  -Name "dev-vm"
```

Stop a VM:

```powershell
Stop-AzVM `
  -ResourceGroupName "dev-resource-group" `
  -Name "dev-vm" `
  -Force
```

List VMs:

```powershell
Get-AzVM
```

### Azure PowerShell vs Azure CLI

| Azure CLI | Azure PowerShell |
|---|---|
| Uses `az` commands | Uses PowerShell cmdlets |
| Cross-platform | Cross-platform with modern PowerShell |
| Commonly used with Bash and shell scripts | Commonly used for Windows and PowerShell automation |
| Output is commonly JSON, table, or TSV | Returns PowerShell objects |
| Example: `az group list` | Example: `Get-AzResourceGroup` |

**Interview Question: Which one would you use, Azure CLI or PowerShell?**

Answer:

I would select the tool based on the task and environment. Azure CLI is convenient for cross-platform scripting and CI/CD pipelines, especially with Bash. Azure PowerShell is useful when I need PowerShell objects, advanced scripting, or Windows administration integration. Both can automate Azure resources.

---

## 4. Bash Scripting

### What is Bash?

Bash stands for Bourne Again Shell.

It is a command-line interpreter and scripting language commonly used in Linux environments.

DevOps engineers use Bash for:
- Linux administration.
- CI/CD automation.
- Application deployment.
- Docker operations.
- Kubernetes management.
- Log analysis.
- File management.
- Cloud resource provisioning.
- Scheduled cleanup tasks.

### Basic Bash Script Structure

```bash
#!/bin/bash

echo "Hello DevOps"
echo "Starting automation..."
```

The first line is called the shebang. It specifies the interpreter used to execute the script.

### Variables

```bash
APP_NAME="my-application"
ENVIRONMENT="dev"

echo "Application: $APP_NAME"
echo "Environment: $ENVIRONMENT"
```

### Conditional Statements

```bash
#!/bin/bash

STATUS="SUCCESS"

if [ "$STATUS" = "SUCCESS" ]; then
    echo "Deployment completed"
else
    echo "Deployment failed"
fi
```

### Loops

```bash
#!/bin/bash

for ENV in dev qa uat prod
do
    echo "Deploying to $ENV"
done
```

### Functions

```bash
#!/bin/bash

deploy_application() {
    echo "Deploying application..."
}

deploy_application
```

### Bash Script for Azure VM Management

```bash
#!/bin/bash

RESOURCE_GROUP="dev-resource-group"
VM_NAME="dev-vm"

echo "Starting Azure VM..."

az vm start \
  --resource-group "$RESOURCE_GROUP" \
  --name "$VM_NAME"

if [ $? -eq 0 ]; then
    echo "VM started successfully"
else
    echo "VM start failed"
    exit 1
fi
```

### Bash Script Best Practices

- Use meaningful variable names.
- Validate user inputs.
- Handle errors properly.
- Avoid hardcoding credentials.
- Use `set -euo pipefail` where appropriate.
- Log important operations.
- Test scripts in non-production environments.
- Make scripts reusable.

Example safer script header:

```bash
#!/usr/bin/env bash

set -euo pipefail
```

This enables:
- `-e`: Exit when an unhandled command fails.
- `-u`: Treat unset variables as errors.
- `-o pipefail`: Detect failures within pipelines.

Use these settings carefully because some commands may intentionally return non-zero exit codes.

---

## 5. Python Automation

### What is Python Automation?

Python automation means using Python scripts and libraries to automate repetitive tasks.

Python is widely used in DevOps because it is easy to read, supports many APIs, and has libraries for cloud infrastructure, CI/CD, monitoring, and application integration.

### Why Do We Use Python in DevOps?

- Automate cloud resource management.
- Interact with REST APIs.
- Process JSON and YAML files.
- Automate deployment workflows.
- Monitor infrastructure.
- Generate reports.
- Manage configuration files.
- Automate repetitive operational tasks.

### Useful Python Libraries

| Library | Purpose |
|---|---|
| `azure-identity` | Azure authentication |
| `azure-mgmt-resource` | Manage Azure resources |
| `azure-mgmt-compute` | Manage Azure virtual machines |
| `azure-storage-blob` | Work with Azure Blob Storage |
| `requests` | REST API requests |
| `json` | Process JSON data |
| `yaml` / PyYAML | Process YAML files |
| `subprocess` | Execute system commands |
| `logging` | Application and automation logging |

### Install Azure Python SDK

```bash
pip install azure-identity
pip install azure-mgmt-resource
pip install azure-mgmt-compute
```

### Python Script to List Azure Resource Groups

This example uses Azure SDK authentication through the configured Azure identity.

```python
from azure.identity import DefaultAzureCredential
from azure.mgmt.resource import ResourceManagementClient

subscription_id = "<subscription-id>"

credential = DefaultAzureCredential()

client = ResourceManagementClient(
    credential,
    subscription_id
)

for resource_group in client.resource_groups.list():
    print(resource_group.name)
```

### Python Script to Check HTTP Application Health

```python
import requests

url = "https://example.com"

try:
    response = requests.get(url, timeout=10)

    if response.status_code == 200:
        print("Application is healthy")
    else:
        print("Application returned:", response.status_code)

except requests.RequestException as error:
    print("Application health check failed:", error)
```

### Python Script to Read JSON

```python
import json

with open("config.json", "r") as file:
    config = json.load(file)

print("Environment:", config["environment"])
print("Application:", config["application"])
```

### Python Automation in DevOps

Example workflow:

1. Python script checks VM status.
2. Script identifies stopped development VMs.
3. It checks whether the VM should be running.
4. It starts the required VM using Azure SDK.
5. It records the result in a log file.
6. A notification is sent if the operation fails.

### Python Best Practices

- Use virtual environments.
- Store secrets in Azure Key Vault.
- Use managed identities when supported.
- Handle exceptions.
- Add logging.
- Validate API responses.
- Use timeouts for HTTP requests.
- Avoid hardcoding subscription IDs and credentials.
- Use retry logic for transient failures.

---

## 6. Azure Automation Accounts

### What is an Azure Automation Account?

An Azure Automation Account is an Azure resource that provides a centralized environment for creating, running, and managing automation jobs.

It allows administrators and DevOps engineers to automate operational tasks using runbooks and schedules.

### Main Features

- Runbook management.
- Scheduled automation.
- PowerShell runbooks.
- Python runbooks.
- Job execution and monitoring.
- Integration with Azure resources.
- Managed identity support.
- Webhook-based execution.

### How Does an Automation Account Work?

1. Create an Automation Account.
2. Configure its identity and permissions.
3. Create a runbook.
4. Add automation code.
5. Publish the runbook.
6. Configure a schedule or webhook if required.
7. Start the runbook.
8. Monitor job execution and output.

### Architecture

```text
          Azure Automation Account
                    |
          ---------------------
          |                   |
          v                   v
       Runbooks            Schedules
          |                   |
          ---------+----------
                   |
                   v
             Azure Resources
                   |
        -------------------------
        |           |           |
        v           v           v
       VMs       Storage       AKS
```

### When Do We Use Automation Accounts?

- Start and stop VMs.
- Schedule resource cleanup.
- Generate resource reports.
- Automate maintenance operations.
- Execute PowerShell scripts.
- Manage recurring administrative tasks.

### Important Point

Azure Automation Accounts are not the same as Azure Functions.

- Automation Accounts are primarily used for operational automation through runbooks and job execution.
- Azure Functions are serverless compute services used to run event-driven or scheduled code.

---

## 7. Runbooks

### What is a Runbook?

A runbook is a collection of automation instructions or scripts that can be executed through Azure Automation.

Runbooks automate repetitive operational tasks.

### Types of Runbooks

Common runbook types include:

1. PowerShell Runbook.
2. PowerShell Workflow Runbook (legacy; not recommended for new development).
3. Python Runbook.
4. Graphical Runbook (where supported).

The supported runtimes and versions depend on the Automation Account environment.

### Example: PowerShell Runbook to Start an Azure VM

```powershell
param(
    [string]$ResourceGroupName,
    [string]$VMName
)

Connect-AzAccount -Identity

Start-AzVM `
  -ResourceGroupName $ResourceGroupName `
  -Name $VMName
```

This example uses the Automation Account's managed identity.

The identity must have sufficient permissions to start the VM, such as an appropriately scoped role assignment.

### Example: Runbook to Stop a VM

```powershell
param(
    [string]$ResourceGroupName,
    [string]$VMName
)

Connect-AzAccount -Identity

Stop-AzVM `
  -ResourceGroupName $ResourceGroupName `
  -Name $VMName `
  -Force
```

### Runbook Execution Steps

1. Create an Automation Account.
2. Create a PowerShell runbook.
3. Add the script.
4. Save the runbook.
5. Test the runbook.
6. Publish it.
7. Start the runbook.
8. Monitor its execution status.

### Runbook Job Status

Common job states include:
- New.
- Activating.
- Running.
- Completed.
- Failed.
- Stopped.
- Suspended.

### Real-Time Scenario

A company wants to stop all non-production VMs every evening.

Solution:

- Create an Automation Account.
- Create a PowerShell runbook.
- Identify VMs using resource tags.
- Stop eligible VMs.
- Configure a daily schedule.
- Monitor job execution.

---

## 8. Scheduled Automation

### What is Scheduled Automation?

Scheduled automation means executing scripts or tasks automatically at predefined times or intervals.

It is useful for repetitive operational activities.

### Examples

- Start VMs every weekday morning.
- Stop development VMs every evening.
- Clean temporary resources every weekend.
- Generate daily infrastructure reports.
- Run backup verification tasks.
- Rotate or validate configuration according to a defined process.

### Scheduling with Azure Automation

1. Open the Automation Account.
2. Navigate to Schedules.
3. Create a new schedule.
4. Configure start date and time.
5. Select recurrence.
6. Link the schedule to a runbook.
7. Configure runbook parameters.
8. Monitor the job.

### Example Schedule

| Task | Schedule |
|---|---|
| Start development VMs | Monday–Friday, 9 AM |
| Stop development VMs | Monday–Friday, 8 PM |
| Cleanup temporary resources | Saturday |
| Generate VM report | Daily |
| Backup verification | Daily |

### Scheduling Considerations

- Use the correct time zone.
- Consider daylight saving changes where relevant.
- Avoid overlapping jobs unless the task supports concurrency.
- Monitor failed jobs.
- Ensure the automation identity has the required permissions.
- Make scripts safe to run more than once where possible.

---

## 9. Logic Apps

### What are Azure Logic Apps?

Azure Logic Apps is a cloud-based workflow automation service used to integrate applications, systems, and services with minimal code.

It provides a visual designer and connectors for building automated workflows.

### Why Do We Use Logic Apps?

- Automate business workflows.
- Integrate Azure services.
- Send email notifications.
- Process events.
- Integrate third-party applications.
- Connect APIs.
- Trigger workflows based on conditions.
- Automate approval processes.

### Logic Apps Components

**1. Trigger**

A trigger starts the workflow.

Examples:
- HTTP request received.
- New email received.
- Recurrence schedule.
- New file created.
- Event received.

**2. Actions**

Actions are the operations performed after a trigger.

Examples:
- Send email.
- Execute HTTP request.
- Create a file.
- Run a database query.
- Start an Azure Automation runbook.

**3. Connectors**

Connectors allow Logic Apps to communicate with other services.

Examples:
- Microsoft 365.
- Azure Blob Storage.
- SQL Server.
- Service Bus.
- HTTP.
- Teams.

### Example: Azure Alert Email Notification

Suppose an Azure VM becomes unavailable.

Workflow:

1. Azure Monitor detects the issue.
2. An alert is generated.
3. The alert invokes a configured action.
4. A Logic App receives the event.
5. The Logic App processes the alert.
6. An email or Teams notification is sent to the DevOps team.

### Logic Apps vs Azure Automation

| Logic Apps | Azure Automation |
|---|---|
| Workflow integration service | Operational automation service |
| Uses triggers, actions, and connectors | Uses runbooks and jobs |
| Useful for integrating multiple services | Useful for infrastructure administration |
| Visual workflow designer | Script-based automation is common |
| Example: Send an alert email | Example: Stop Azure VMs |

---

## 10. Azure Functions

### What are Azure Functions?

Azure Functions is a serverless compute service that allows developers to execute code without managing the underlying server infrastructure.

It supports event-driven and scheduled workloads.

### Why Do We Use Azure Functions?

- Execute code based on events.
- Build lightweight APIs.
- Process messages.
- Automate cloud operations.
- Execute scheduled jobs.
- Integrate with Azure services.
- Process files and data.
- Build event-driven applications.

### Supported Languages

Depending on the Functions runtime and hosting model, supported languages include:
- C#.
- JavaScript.
- TypeScript.
- Python.
- Java.
- PowerShell.

### Types of Azure Functions Triggers

**1. HTTP Trigger**

Runs when an HTTP request is received.

Example:
- A REST API request triggers a function.

**2. Timer Trigger**

Runs on a predefined schedule.

Example:
- A function executes every day at midnight.

**3. Blob Trigger**

Runs when a blob is created or updated in supported configurations.

Example:
- Process an uploaded file.

**4. Queue Trigger**

Runs when a message arrives in a supported queue.

Example:
- Process background jobs.

**5. Event Hub Trigger**

Runs when events are received from Azure Event Hubs.

Example:
- Process streaming telemetry.

**6. Service Bus Trigger**

Runs when a message arrives in Azure Service Bus.

Example:
- Process order messages.

### Azure Functions Architecture

```text
        Event / HTTP Request
                 |
                 v
          Azure Function
                 |
         ----------------
         |              |
         v              v
      Process          API
         |
         v
   Azure Services
```

### Azure Functions vs Logic Apps

| Azure Functions | Logic Apps |
|---|---|
| Serverless code execution | Serverless workflow automation |
| Code-centric | Workflow-centric |
| Suitable for custom logic | Suitable for service integration |
| Supports programming languages | Uses triggers, actions, and connectors |
| Example: Python API processing | Example: Send approval email |

### Azure Functions vs Azure Automation

| Azure Functions | Azure Automation |
|---|---|
| Event-driven serverless compute | Runbook-based operational automation |
| Commonly used for APIs and event processing | Commonly used for cloud administration |
| Supports multiple programming languages | Primarily PowerShell and Python runbooks |
| Supports event triggers | Supports schedules and runbook execution |

---

## 11. REST API Integration

### What is a REST API?

REST stands for Representational State Transfer.

A REST API allows different applications and services to communicate over HTTP.

It is commonly used for integrating cloud services, applications, and automation tools.

### Common HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Create a resource or submit data |
| PUT | Replace or update a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

### Example

Suppose a DevOps engineer wants to retrieve information about an Azure resource group through an API.

Azure Resource Manager exposes REST APIs for managing Azure resources.

Example request structure:

```http
GET https://management.azure.com/subscriptions/{subscriptionId}/resourcegroups?api-version=2021-04-01
Authorization: Bearer <access-token>
```

The API version and endpoint should be checked against the relevant Azure REST API documentation.

### Python REST API Example

```python
import requests

url = "https://api.github.com"

response = requests.get(url, timeout=10)

if response.status_code == 200:
    print(response.json())
else:
    print("API request failed:", response.status_code)
```

### Azure REST API Authentication

Azure Resource Manager APIs commonly use Microsoft Entra ID access tokens.

Authentication can be implemented using:
- Managed identities.
- Service principals.
- Azure CLI authentication in suitable development environments.
- Other supported Microsoft Entra ID authentication flows.

### REST API Integration in DevOps

REST APIs can be used to:
- Trigger builds.
- Trigger deployments.
- Retrieve pipeline status.
- Create cloud resources.
- Update configurations.
- Retrieve monitoring information.
- Integrate ticketing systems.
- Send notifications.

### Example: Azure DevOps REST API

Azure DevOps provides REST APIs to manage:
- Projects.
- Repositories.
- Pull requests.
- Builds.
- Releases and deployments.
- Work items.

An automation script can use these APIs to retrieve pipeline status and generate reports.

### REST API Best Practices

- Use secure authentication.
- Avoid hardcoding tokens.
- Use HTTPS.
- Handle API errors.
- Configure request timeouts.
- Respect rate limits.
- Validate API responses.
- Use retries for transient errors.
- Store secrets in Azure Key Vault or an approved secret manager.

---

## 12. Webhooks

### What is a Webhook?

A webhook is an HTTP callback mechanism that allows one application to notify another application when a specific event occurs.

Instead of continuously polling an application for updates, the receiving system gets notified when an event happens.

### Example

Suppose a developer pushes code to GitHub.

1. Developer pushes code.
2. GitHub detects the push event.
3. GitHub sends an HTTP POST request to a configured webhook URL.
4. Azure Function or another receiving service processes the request.
5. The CI/CD pipeline is triggered.

### Webhook Architecture

```text
        GitHub Repository
                |
           Push Event
                |
                v
          GitHub Webhook
                |
            HTTP POST
                |
                v
       Azure Function / API
                |
                v
           CI/CD Pipeline
```

### Azure Automation Webhooks

Azure Automation runbooks can be triggered through webhooks.

Typical process:

1. Create a runbook.
2. Publish the runbook.
3. Create a webhook for the runbook.
4. Configure the webhook expiration and parameters.
5. Use the generated webhook URL to trigger the runbook.
6. Monitor the resulting job.

### Webhook Security

- Treat webhook URLs as secrets.
- Use HTTPS.
- Validate incoming requests.
- Authenticate requests where supported.
- Rotate or recreate exposed webhook credentials.
- Use expiration controls.
- Avoid exposing sensitive payloads in logs.

**Important:** A webhook URL for an Azure Automation runbook can function as a bearer secret. Anyone possessing the URL may be able to invoke it, subject to service behavior and configuration.

### Webhook vs REST API

| Webhook | REST API |
|---|---|
| Event-driven notification | Request-response communication |
| Sender pushes an event | Client makes a request |
| Commonly uses HTTP POST | Uses GET, POST, PUT, PATCH, DELETE |
| Example: GitHub push notification | Example: Retrieve pipeline status |

---

## 13. Automated Resource Provisioning

### What is Automated Resource Provisioning?

Automated resource provisioning means creating and configuring cloud infrastructure using scripts, templates, or Infrastructure as Code tools instead of manually creating each resource.

### Resources That Can Be Provisioned

- Resource Groups.
- Virtual Machines.
- Storage Accounts.
- Virtual Networks.
- Network Security Groups.
- Azure Kubernetes Service.
- Databases.
- App Services.
- Key Vaults.
- Monitoring resources.

### Methods of Resource Provisioning

**1. Azure CLI**

Uses `az` commands to create and configure resources.

**2. Azure PowerShell**

Uses Azure PowerShell cmdlets.

**3. ARM Templates**

Uses JSON templates to define Azure infrastructure.

**4. Bicep**

Uses a declarative language that compiles into ARM templates.

**5. Terraform**

Uses HCL to provision and manage Azure and multi-cloud infrastructure.

### Example: Provisioning with Azure CLI

```bash
#!/bin/bash

set -euo pipefail

RESOURCE_GROUP="dev-resource-group"
LOCATION="eastus"

echo "Creating Resource Group..."

az group create \
  --name "$RESOURCE_GROUP" \
  --location "$LOCATION"

echo "Provisioning completed."
```

### Example: Terraform Resource Group

```hcl
provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

resource "azurerm_resource_group" "dev" {
  name     = "dev-resource-group"
  location = "East US"
}
```

### Automated Provisioning in CI/CD

Example workflow:

```text
Developer Pushes Code
          |
          v
      Git Repository
          |
          v
       CI Pipeline
          |
          v
  Validate Terraform Code
          |
          v
    Terraform Plan
          |
          v
   Approval (if required)
          |
          v
    Terraform Apply
          |
          v
   Azure Resources Created
```

### Benefits

- Consistent infrastructure.
- Faster provisioning.
- Reduced manual errors.
- Repeatable deployments.
- Version-controlled infrastructure.
- Easier environment management.
- Better auditability.

---

## 14. Automated Cleanup Tasks

### What is Automated Cleanup?

Automated cleanup means automatically identifying and removing unused or temporary cloud resources.

It helps reduce unnecessary cloud costs and maintain a clean environment.

### Examples

- Delete unused development VMs.
- Remove temporary resource groups.
- Delete old test resources.
- Clean up unused disks.
- Remove unattached public IP addresses.
- Delete expired temporary storage objects.
- Remove outdated container images according to retention policies.
- Clean old build artifacts.

### Why Is Automated Cleanup Important?

- Reduces cloud costs.
- Prevents resource accumulation.
- Improves resource management.
- Maintains clean development environments.
- Supports governance policies.

### Example: Cleanup Using Azure CLI

Delete a known temporary resource group:

```bash
#!/bin/bash

set -euo pipefail

RESOURCE_GROUP="temporary-test-rg"

echo "Deleting temporary resource group..."

az group delete \
  --name "$RESOURCE_GROUP" \
  --yes

echo "Cleanup completed."
```

### Example: Find Unattached Managed Disks

```bash
az disk list \
  --query "[?managedBy==null].[name,resourceGroup,location]" \
  --output table
```

This lists disks without an associated VM. Do not automatically delete all results: some unattached disks are intentionally retained for recovery, migration, or other purposes.

### Automated Cleanup with Azure Automation

1. Create an Automation Account.
2. Create a PowerShell runbook.
3. Identify eligible resources using tags.
4. Exclude production and protected resources.
5. Validate age and ownership.
6. Delete only approved resources.
7. Configure a schedule.
8. Monitor job output and failures.

### Example: Tag-Based Cleanup Logic

```powershell
Connect-AzAccount -Identity

$resources = Get-AzResource -TagName "Environment" -TagValue "Temporary"

foreach ($resource in $resources) {

    Write-Output "Checking resource: $($resource.Name)"

    # Add age, ownership, and approval checks here
    # before performing any deletion.

}
```

### Cleanup Best Practices

- Use tags to identify temporary resources.
- Exclude production resources.
- Apply an age threshold.
- Generate a report before deletion.
- Require approval for high-impact cleanup.
- Use least-privilege permissions.
- Log every deletion.
- Test in a non-production subscription.
- Make cleanup scripts safe and auditable.

---

## 15. Authentication and Permissions for Automation

Automation scripts need secure access to Azure resources.

### Common Authentication Methods

**1. Interactive Authentication**

```bash
az login
```

Useful for local development and manual administration.

Not recommended for unattended production automation.

**2. Service Principal**

A service principal is an application identity in Microsoft Entra ID.

It can be used by scripts and CI/CD pipelines to authenticate to Azure.

**3. Managed Identity**

Managed Identity provides an identity for supported Azure resources without requiring developers to manage credentials directly.

Types:
- System-assigned managed identity.
- User-assigned managed identity.

**4. Workload Identity Federation**

Allows supported external workloads, such as CI/CD systems, to obtain Microsoft Entra ID tokens without storing long-lived client secrets.

### Authentication Comparison

| Method | Common Use |
|---|---|
| Interactive login | Local development |
| Service principal with certificate | Automation requiring an application identity |
| Service principal with secret | Supported integrations; secret requires secure storage and rotation |
| Managed identity | Automation running on supported Azure resources |
| Workload identity federation | External CI/CD authentication without long-lived secrets |

### Managed Identity Example

Connect from an Azure Automation PowerShell runbook:

```powershell
Connect-AzAccount -Identity
```

The managed identity needs the correct RBAC role on the required scope.

### Security Best Practices

- Avoid hardcoding passwords and tokens.
- Use managed identities where possible.
- Prefer workload identity federation for supported CI/CD integrations.
- Apply least-privilege RBAC.
- Store required secrets in Key Vault.
- Rotate credentials where used.
- Monitor authentication and administrative activities.
- Never print access tokens in pipeline logs.

---

## 16. Real-Time Production Scenario

### Scenario: Automating Development Infrastructure

Suppose an organization has separate development, QA, UAT, and production environments in Azure.

The company wants to automate infrastructure management.

Requirements:
- Create resources automatically.
- Start development VMs in the morning.
- Stop development VMs at night.
- Generate daily VM reports.
- Clean up temporary resources every weekend.
- Send notifications when automation fails.

### Proposed Solution

**Step 1: Infrastructure Provisioning**

Use Terraform or Bicep to provision:
- Resource Groups.
- Virtual Networks.
- Virtual Machines.
- Storage Accounts.
- Key Vault.
- Monitoring resources.

**Step 2: Azure CLI and PowerShell**

Use scripts for:
- Resource queries.
- VM management.
- Configuration checks.
- Operational tasks.

**Step 3: Azure Automation Account**

Create runbooks to:
- Start development VMs.
- Stop development VMs.
- Identify temporary resources.
- Generate infrastructure reports.

**Step 4: Scheduled Automation**

Configure schedules:
- VM start: 9 AM on working days.
- VM stop: 8 PM on working days.
- Cleanup: Every Saturday.

**Step 5: Logic Apps**

Use Logic Apps to:
- Receive failure notifications.
- Send emails or Teams messages.
- Integrate with ticketing systems.

**Step 6: Azure Functions**

Use Azure Functions for:
- Event-driven automation.
- Custom API integrations.
- Processing incoming events.

**Step 7: Monitoring**

Use Azure Monitor and Automation Account job monitoring to track:
- Job failures.
- Execution duration.
- Resource status.
- Unexpected changes.

### Expected Benefits

- Less manual effort.
- Lower development infrastructure costs.
- Consistent resource management.
- Faster provisioning.
- Better visibility.
- Improved operational reliability.

---

## 17. Common Automation Troubleshooting

### Issue 1: Azure CLI Login Failure

Possible causes:
- Incorrect credentials.
- Missing permissions.
- Expired authentication context.
- Incorrect tenant or subscription.

Troubleshooting:

```bash
az account show
az account list
az login
```

For CI/CD, verify the service connection and its authorization.

### Issue 2: PowerShell Module Not Found

Possible cause:
- Azure PowerShell module is not installed in the execution environment.

Solution:

```powershell
Install-Module Az -Scope CurrentUser -Force
Import-Module Az
```

For Automation Accounts, ensure required modules and runtime dependencies are available in the runbook environment.

### Issue 3: Runbook Execution Failed

Check:
- Runbook code.
- Job output.
- Job error streams.
- Runtime version.
- Required modules.
- Authentication.
- Managed identity permissions.
- Network connectivity.

### Issue 4: Permission Denied

Possible causes:
- Managed identity lacks RBAC permissions.
- Service principal has insufficient access.
- Wrong subscription selected.
- Incorrect resource scope.

Solution:
- Check the identity.
- Verify role assignments.
- Confirm subscription and resource scope.
- Grant only the required permissions.

### Issue 5: Scheduled Runbook Did Not Execute

Check:
- Schedule enabled or disabled status.
- Correct time zone.
- Runbook published status.
- Schedule association.
- Job history.
- Runbook parameters.

### Issue 6: REST API Returns 401 or 403

| Status Code | Meaning | Troubleshooting |
|---|---|---|
| 400 | Bad Request | Check request body and parameters |
| 401 | Unauthorized | Check authentication and token |
| 403 | Forbidden | Check permissions |
| 404 | Not Found | Check endpoint and resource |
| 429 | Too Many Requests | Implement retry and backoff |
| 500 | Server Error | Check service response and retry where safe |

---

## 18. Azure Automation Interview Questions and Answers

### Q1. What is Azure Automation?

Azure Automation is an Azure service that helps automate repetitive operational tasks using runbooks, schedules, and other automation capabilities.

### Q2. What is an Azure Automation Account?

It is an Azure resource used to centrally manage automation assets and execute runbooks.

### Q3. What is a Runbook?

A runbook is a script or set of instructions that performs automated tasks in Azure.

### Q4. What is the difference between Azure CLI and Azure PowerShell?

Azure CLI uses `az` commands and is convenient for cross-platform shell scripting. Azure PowerShell uses PowerShell cmdlets and returns PowerShell objects, making it useful for PowerShell-based administration.

### Q5. What is the difference between Bash and PowerShell?

Bash is commonly used for Linux and Unix shell automation. PowerShell is an object-oriented shell and scripting language commonly used for Windows and cloud administration. Both support cross-platform usage in their modern forms.

### Q6. What is Python automation?

Python automation uses Python scripts and libraries to automate tasks such as cloud provisioning, API integration, monitoring, and deployment operations.

### Q7. What is a Logic App?

Azure Logic Apps is a workflow integration service that uses triggers and actions to automate processes across applications and services.

### Q8. What is Azure Functions?

Azure Functions is a serverless compute service that executes code based on events, HTTP requests, or schedules.

### Q9. What is the difference between Logic Apps and Azure Functions?

Logic Apps is workflow-centric and provides connectors for service integration. Azure Functions is code-centric and is useful for custom business logic and event-driven processing.

### Q10. What is a webhook?

A webhook is an HTTP callback that sends an event notification from one application to another.

### Q11. What is REST API integration?

REST API integration allows different applications to communicate using HTTP methods such as GET, POST, PUT, PATCH, and DELETE.

### Q12. How do you automate Azure VM start and stop operations?

I can use Azure Automation runbooks with schedules and a managed identity. The runbook uses Azure PowerShell or Azure CLI to start and stop the required VMs. I also configure monitoring and permissions.

### Q13. How do you automate resource cleanup?

I use scripts or runbooks to identify temporary resources using tags, age, and ownership. I generate a report, validate exclusions, and delete only eligible resources. For production-impacting cleanup, I include approval and audit logging.

### Q14. How do you securely authenticate automation scripts?

I prefer managed identities for scripts running on supported Azure resources. For external CI/CD systems, I prefer workload identity federation where supported. I use least-privilege RBAC and securely store any required credentials.

### Q15. How do you integrate Azure automation into CI/CD?

I use Azure Pipelines or another CI/CD platform to execute Azure CLI, PowerShell, Python, Terraform, or API operations. Authentication is handled through a secured service connection or federated identity, and permissions are scoped appropriately.

### Q16. What is the difference between scheduled automation and event-driven automation?

Scheduled automation executes at predefined times, such as stopping VMs every evening. Event-driven automation executes when an event occurs, such as a new file upload or an HTTP request.

### Q17. How do you troubleshoot a failed Azure Automation runbook?

I inspect job status, output, and error streams. Then I validate the script, runtime, modules, authentication, RBAC permissions, and resource availability. After fixing the issue, I test the runbook and monitor the next execution.

### Q18. What is the benefit of Azure Automation over manual administration?

It reduces repetitive manual work, improves consistency, minimizes human error, supports scheduled operations, and makes infrastructure administration more scalable.

### Q19. Can Azure Functions replace Azure Automation?

Not completely. Azure Functions is suitable for event-driven serverless code, while Azure Automation is designed for operational runbooks and scheduled administrative tasks. The choice depends on the workload.

### Q20. How would you automate daily infrastructure reporting?

I would create a scheduled Python or PowerShell script that retrieves resource information using Azure SDK, Azure CLI, or Azure PowerShell. It would generate a report, store it in an approved location, and send the results through Logic Apps or another notification integration.

---

## 19. Azure vs AWS Automation Services

For AWS DevOps interviews, understand the following conceptual mappings.

| Azure | AWS Equivalent |
|---|---|
| Azure CLI | AWS CLI |
| Azure PowerShell | AWS Tools for PowerShell |
| Azure Automation Account | AWS Systems Manager Automation (conceptually similar) |
| Azure Runbooks | Systems Manager Automation runbooks |
| Azure Logic Apps | AWS Step Functions / Amazon EventBridge integrations |
| Azure Functions | AWS Lambda |
| Azure Resource Manager REST API | AWS service APIs |
| Azure Automation Webhooks | EventBridge/API-based integrations or Lambda Function URLs, depending on use case |
| Azure Resource Manager Templates | AWS CloudFormation |
| Azure Bicep | AWS CloudFormation (conceptually similar IaC role) |
| Azure Monitor | Amazon CloudWatch |
| Azure Key Vault | AWS Secrets Manager / AWS Systems Manager Parameter Store |
| Managed Identity | IAM Roles for AWS services |
| Azure DevOps Pipelines | AWS CodePipeline / CodeBuild or Jenkins / GitHub Actions |

### AWS CLI Example

List EC2 instances:

```bash
aws ec2 describe-instances
```

Stop an EC2 instance:

```bash
aws ec2 stop-instances \
  --instance-ids i-0123456789abcdef0
```

### AWS Lambda Example Use Cases

- Automatically process uploaded S3 files.
- Stop or start EC2 instances based on schedules.
- Process EventBridge events.
- Integrate with APIs.
- Perform automated cleanup.

**Interview Point:** Azure Automation and AWS Systems Manager Automation are conceptually comparable for operational runbooks. Azure Functions and AWS Lambda are comparable serverless compute services.

---

## 20. Hands-On Practice Checklist

Practice these tasks in a non-production Azure subscription:

- [ ] Install Azure CLI.
- [ ] Authenticate using `az login`.
- [ ] Create and delete a test resource group.
- [ ] Write a Bash script to create Azure resources.
- [ ] Install Azure PowerShell.
- [ ] Write a PowerShell script to list VMs.
- [ ] Write a script to start and stop a test VM.
- [ ] Write a Python script using Azure SDK.
- [ ] Create an Azure Automation Account.
- [ ] Configure a managed identity.
- [ ] Assign RBAC permissions.
- [ ] Create a PowerShell runbook.
- [ ] Execute and monitor a runbook.
- [ ] Create a runbook schedule.
- [ ] Explore Logic Apps triggers and actions.
- [ ] Create a basic Azure Function.
- [ ] Call a REST API using Python.
- [ ] Configure and test a webhook.
- [ ] Provision a resource using Terraform or Bicep.
- [ ] Build an automated cleanup script.
- [ ] Configure error handling and logging.

---

## 21. Quick Revision – Important Interview Points

| Topic | Key Point |
|---|---|
| Azure CLI | Command-line tool for Azure resource management |
| Azure PowerShell | PowerShell cmdlets for Azure administration |
| Bash | Shell scripting for Linux and automation |
| Python | Automation, SDKs, and API integration |
| Automation Account | Centralized Azure automation resource |
| Runbook | Script or instructions executed by Azure Automation |
| Scheduled Automation | Executes tasks at predefined times |
| Logic Apps | Workflow and application integration |
| Azure Functions | Serverless event-driven code execution |
| REST API | Application communication through HTTP |
| Webhook | Event notification through HTTP |
| Resource Provisioning | Automated infrastructure creation |
| Cleanup Tasks | Removal of unused or temporary resources |
| Managed Identity | Azure identity without managing credentials directly |
| RBAC | Controls permissions for Azure resources |

## Final Interview Preparation Advice

For Azure DevOps Engineer and AWS DevOps Engineer interviews, focus especially on:

1. Azure CLI commands and Bash scripting.
2. Azure PowerShell automation.
3. Python automation using Azure SDK.
4. Azure Automation Accounts and Runbooks.
5. Scheduling VM start and stop operations.
6. Logic Apps vs Azure Functions.
7. REST API integration and webhooks.
8. Automated resource provisioning using Terraform or Bicep.
9. Automated cleanup and cloud cost optimization.
10. Secure authentication using managed identities and workload identity federation.

**Practical interview tip:** Be prepared to explain one end-to-end automation scenario: provisioning Azure resources using Terraform, managing VMs using a PowerShell runbook, scheduling operations, and sending failure notifications using Logic Apps.
