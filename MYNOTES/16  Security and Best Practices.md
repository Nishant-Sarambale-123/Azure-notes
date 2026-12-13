# 17. Security and Best Practices – Azure DevOps Detailed Interview Notes

## 1. Introduction to Azure Security

Azure Security refers to the practices, tools, policies, and technologies used to protect Azure cloud infrastructure, applications, networks, identities, data, and CI/CD pipelines.

As a DevOps Engineer, security must be implemented throughout the software development lifecycle, starting from code development to application deployment and production monitoring.

This approach is commonly known as **DevSecOps**.

### Why Is Azure Security Important?

- Protect sensitive business data.
- Prevent unauthorized access.
- Secure cloud infrastructure.
- Protect application secrets and credentials.
- Prevent vulnerable code from reaching production.
- Secure Docker images and containers.
- Protect CI/CD pipelines.
- Maintain compliance with organizational security standards.
- Reduce the risk of security breaches.

### Important Areas of Azure Security

1. Identity and Access Management
2. Network Security
3. Data Protection
4. Secrets Management
5. Infrastructure Security
6. Application Security
7. Container Security
8. CI/CD Pipeline Security
9. Monitoring and Threat Detection
10. Governance and Compliance

### DevSecOps Workflow

```text
Developer
    |
    v
Git Repository
    |
    v
Branch Protection
    |
    v
Azure DevOps Pipeline
    |
    v
SonarQube Code Analysis
    |
    v
Dependency Security Scan
    |
    v
Docker Image Build
    |
    v
Trivy Image Scan
    |
    v
Push Image to ACR
    |
    v
Security Approval
    |
    v
Deploy to AKS
    |
    v
Azure Monitor / Defender for Cloud
```

---

# 2. Azure Security Fundamentals

## What Are Azure Security Fundamentals?

Azure Security Fundamentals include the basic principles and services used to secure Azure resources, applications, identities, and networks.

Microsoft Azure follows a shared responsibility model.

## Shared Responsibility Model

The shared responsibility model defines the security responsibilities of Microsoft Azure and the customer.

Responsibilities vary depending on the cloud service model.

| Service Model | Microsoft's Responsibility | Customer's Responsibility |
|---|---|---|
| IaaS | Physical infrastructure, data centers, and underlying hardware | OS, applications, data, identity, and network configuration |
| PaaS | Infrastructure, OS, and managed platform | Application code, data, identity, and configuration |
| SaaS | Application platform and underlying infrastructure | User access, data governance, and configuration |

### Example

If we use Azure Virtual Machines:

- Microsoft manages physical servers and data centers.
- The customer manages the guest operating system.
- The customer manages installed software.
- The customer configures firewall rules.
- The customer manages application security.

If we use Azure App Service:

- Microsoft manages the underlying infrastructure and managed platform.
- The customer manages application code, application configuration, and access controls.

## Important Security Principles

### 1. Confidentiality

Only authorized users should access sensitive information.

Example: Database passwords should be stored in Azure Key Vault.

### 2. Integrity

Data should not be modified by unauthorized users.

Example: Use RBAC and resource permissions to control who can modify Azure resources.

### 3. Availability

Applications and infrastructure should remain available when required.

Example: Configure backups, availability zones, and disaster recovery.

These three principles are commonly known as the CIA security triad.

### 4. Defense in Depth

Defense in Depth means implementing multiple security layers instead of depending on a single security mechanism.

Example:

- Identity protection
- Network security
- Firewall rules
- Encryption
- Vulnerability scanning
- Monitoring
- Access control

If one security layer fails, other layers can still provide protection.

### 5. Zero Trust

Zero Trust follows the principle:

**Never trust, always verify.**

It means:

- Verify every access request.
- Use strong authentication.
- Apply least-privilege permissions.
- Monitor user activities.
- Avoid unnecessary network trust.
- Validate device and identity conditions where supported.

### Interview Questions

**Q1. What is Azure Security?**

Azure Security includes the services and practices used to protect cloud infrastructure, applications, identities, networks, and data.

**Q2. What is the shared responsibility model?**

It defines which security responsibilities belong to Microsoft and which belong to the customer. The responsibility changes depending on whether we use IaaS, PaaS, or SaaS.

**Q3. What is Defense in Depth?**

Defense in Depth is a security strategy that uses multiple layers of protection, such as identity security, network security, encryption, monitoring, and access control.

**Q4. What is Zero Trust?**

Zero Trust is a security model where every access request must be verified. It follows the principle of never trust, always verify.

---

# 3. Microsoft Defender for Cloud

## What Is Microsoft Defender for Cloud?

Microsoft Defender for Cloud is a cloud security posture management and workload protection platform.

It helps organizations identify security risks, assess configurations, detect threats, and improve the security of cloud workloads.

It supports Azure environments and can also provide security capabilities for connected AWS, Google Cloud, and other supported environments.

### Why Do We Use Defender for Cloud?

- Identify security misconfigurations.
- Detect potential threats.
- Assess cloud security posture.
- Monitor workload security.
- Identify vulnerabilities.
- Recommend security improvements.
- Support regulatory compliance assessments.
- Improve infrastructure security.

### Important Features

**1. Secure Score**

Secure Score provides an indication of an environment's security posture based on recommendations and security controls.

A higher score generally indicates better alignment with recommended security practices.

**2. Security Recommendations**

Defender for Cloud identifies security issues and recommends corrective actions.

Examples:

- Enable encryption.
- Restrict public network access.
- Configure vulnerability assessment.
- Apply security updates.
- Improve identity permissions.

**3. Regulatory Compliance**

It helps assess resources against supported compliance standards and regulatory benchmarks.

Examples include:

- Microsoft Cloud Security Benchmark
- CIS benchmarks
- ISO-related standards
- Other supported compliance frameworks

The available standards depend on the environment and Defender for Cloud configuration.

**4. Threat Protection**

Defender plans provide workload-specific threat detection and protection capabilities.

Examples include supported protections for:

- Virtual Machines
- Containers
- Databases
- Storage
- Kubernetes environments

**5. Vulnerability Assessment**

It helps identify known vulnerabilities in supported workloads and container images through available integrations and plans.

### Example: Identify a Security Recommendation

Suppose a production VM allows unnecessary public network access.

Defender for Cloud may provide a recommendation to restrict the VM's network exposure.

The DevOps team can:

1. Review the recommendation.
2. Identify the affected VM.
3. Check the associated NSG and firewall rules.
4. Remove unnecessary public access.
5. Validate the configuration.
6. Confirm that the security recommendation is resolved.

### Defender for Cloud vs Azure Monitor

| Defender for Cloud | Azure Monitor |
|---|---|
| Focuses on security posture and threat protection | Focuses on operational monitoring |
| Identifies security recommendations | Collects metrics and logs |
| Detects security threats through supported plans | Monitors resource performance and health |
| Provides security assessments | Provides dashboards, alerts, and log analytics |

### Interview Questions

**Q1. What is Microsoft Defender for Cloud?**

Microsoft Defender for Cloud is a security platform that helps identify security risks, assess cloud security posture, and protect workloads from threats.

**Q2. What is Secure Score?**

Secure Score provides an assessment of an environment's security posture based on the security recommendations and controls that apply to it.

**Q3. How do you use Defender for Cloud as a DevOps Engineer?**

I use it to review security recommendations, identify vulnerable resources, check container and workload security findings, and coordinate remediation with the development and infrastructure teams.

---

# 4. Azure Key Vault

## What Is Azure Key Vault?

Azure Key Vault is a cloud service used to securely store and manage sensitive information.

It provides centralized management of:

1. Secrets
2. Encryption keys
3. Certificates

### What Are Secrets?

Secrets are sensitive values used by applications and infrastructure.

Examples:

- Database passwords
- API tokens
- Connection strings
- Service credentials
- Application passwords
- Third-party integration keys

### What Are Keys?

Keys are cryptographic objects used for encryption, decryption, signing, and verification.

### What Are Certificates?

Certificates are used to establish identity and secure communication using technologies such as TLS.

### Why Do We Use Key Vault?

Without Key Vault, developers may store secrets in:

- Source code
- Git repositories
- Dockerfiles
- Configuration files
- Pipeline YAML files
- Application properties

This creates security risks.

Azure Key Vault provides centralized and controlled access to sensitive information.

### Create a Key Vault

```bash
az keyvault create \
  --name mycompany-kv-123 \
  --resource-group rg-security-dev \
  --location centralindia
```

### Store a Secret

```bash
az keyvault secret set \
  --vault-name mycompany-kv-123 \
  --name DatabasePassword \
  --value "Replace-With-Secure-Value"
```

### Retrieve a Secret

```bash
az keyvault secret show \
  --vault-name mycompany-kv-123 \
  --name DatabasePassword \
  --query value \
  --output tsv
```

### List Secrets

```bash
az keyvault secret list \
  --vault-name mycompany-kv-123 \
  --output table
```

### Key Vault Access Models

Azure Key Vault supports access management through:

- Azure RBAC
- Key Vault access policies, for vaults configured to use that model

For new implementations, Azure RBAC is generally the recommended access-management approach.

### Key Vault Integration with Azure DevOps

Azure DevOps can retrieve secrets from Key Vault through a secure service connection and an authorized identity.

Example:

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: AzureKeyVault@2
  inputs:
    azureSubscription: 'Azure-Service-Connection'
    KeyVaultName: 'mycompany-kv-123'
    SecretsFilter: 'DatabasePassword'
    RunAsPreJob: true

- script: |
    echo "Deployment started"
  displayName: 'Deploy Application'
```

The secret is made available as a pipeline variable. Never print the secret value in pipeline logs.

### Best Practices

- Avoid storing passwords in Git.
- Use managed identities wherever possible.
- Restrict Key Vault access.
- Enable logging and monitoring.
- Configure recovery protection.
- Use separate vaults or access boundaries for different environments.
- Rotate secrets according to organizational requirements.
- Avoid exposing secrets through command history or logs.

### Interview Questions

**Q1. What is Azure Key Vault?**

Azure Key Vault is a service used to securely store and manage secrets, encryption keys, and certificates.

**Q2. How do you integrate Key Vault with Azure DevOps?**

I configure an Azure service connection, grant the required identity permission to read secrets, and use the AzureKeyVault@2 task or a Key Vault-linked variable group to retrieve secrets during pipeline execution.

**Q3. Why should we not store secrets in Git?**

Git repositories preserve source code history. If a secret is committed, it may remain accessible in previous commits even after the latest file is updated. We should use a secret-management service instead.

---

# 5. Secret Management

## What Is Secret Management?

Secret Management is the process of securely storing, accessing, rotating, and monitoring sensitive information used by applications, infrastructure, and CI/CD pipelines.

### Examples of Secrets

- Database usernames and passwords
- API keys
- SSH private keys
- Personal access tokens
- Cloud credentials
- TLS private keys
- Service account credentials

### Common Secret Management Problems

1. Hardcoded passwords in source code.
2. Secrets stored in plain-text configuration files.
3. Credentials committed to Git.
4. Secrets printed in pipeline logs.
5. Sharing credentials through email or chat.
6. Using the same credentials across environments.
7. Keeping unused credentials active.
8. Giving excessive access to service accounts.

### Secure Secret Management Architecture

```text
Azure Key Vault
      |
      v
Managed Identity / Service Identity
      |
      v
Azure DevOps Pipeline
      |
      v
Retrieve Required Secret
      |
      v
Application Deployment
      |
      v
Application Uses Secret Securely
```

### Secret Rotation

Secret rotation means periodically replacing an existing secret with a new value.

Example:

1. Create a new database credential.
2. Update the secret in Key Vault.
3. Update the application or workload configuration.
4. Validate application connectivity.
5. Disable the old credential when safe.

Rotation should be coordinated to avoid application downtime.

### Secret Management Best Practices

- Never hardcode secrets.
- Use Azure Key Vault.
- Use managed identities where possible.
- Rotate credentials.
- Apply least privilege.
- Use different secrets for different environments.
- Mask sensitive pipeline variables.
- Avoid printing environment variables.
- Remove unused credentials.
- Monitor secret access.

### Interview Questions

**Q1. What is secret management?**

Secret management is the secure storage, access, rotation, and monitoring of sensitive credentials used by applications and infrastructure.

**Q2. How do you manage secrets in a CI/CD pipeline?**

I store secrets in Azure Key Vault, configure the pipeline identity with the required permissions, retrieve secrets during execution, and ensure that secret values are not exposed in logs or source code.

**Q3. What is secret rotation?**

Secret rotation is the process of replacing existing credentials with new credentials periodically or when required to reduce the risk of credential compromise.

---

# 6. Managed Identities

## What Is a Managed Identity?

Managed Identity is an identity provided by Microsoft Entra ID for Azure resources.

It allows Azure services to authenticate to other supported services without storing usernames, passwords, or client secrets in application configuration.

### Why Do We Use Managed Identities?

Normally, an application needs credentials to access another Azure service.

For example:

An application running on an Azure VM needs to read a secret from Key Vault.

Without Managed Identity, we might store a service principal credential inside the application configuration.

This creates a security risk.

With Managed Identity, the VM can authenticate using its assigned identity and access Key Vault after the required permissions are granted.

### Types of Managed Identities

**1. System-Assigned Managed Identity**

- Created as part of an Azure resource.
- Its lifecycle is linked to that resource.
- Deleting the resource also deletes its system-assigned identity.

Example:

A Virtual Machine gets a system-assigned identity.

**2. User-Assigned Managed Identity**

- Created as a separate Azure resource.
- Can be assigned to multiple supported Azure resources.
- Has an independent lifecycle.

Example:

One user-assigned identity can be assigned to multiple application VMs that need the same authorized access.

### Enable System-Assigned Managed Identity on a VM

```bash
az vm identity assign \
  --resource-group rg-security-dev \
  --name demo-vm
```

### Show VM Identity

```bash
az vm show \
  --resource-group rg-security-dev \
  --name demo-vm \
  --query identity
```

### Assign a User-Assigned Identity

First create the identity:

```bash
az identity create \
  --resource-group rg-security-dev \
  --name app-managed-identity
```

Then assign it to a VM:

```bash
az vm identity assign \
  --resource-group rg-security-dev \
  --name demo-vm \
  --identities app-managed-identity
```

The identity must also receive the appropriate permissions on the target resource.

### Managed Identity Authentication Flow

```text
Azure Virtual Machine
        |
        v
Managed Identity
        |
        v
Microsoft Entra ID
        |
        v
Access Token
        |
        v
Azure Key Vault
        |
        v
Secret Access Granted
```

### Managed Identity vs Service Principal

| Managed Identity | Service Principal |
|---|---|
| Azure-managed identity lifecycle | Application identity managed through Entra ID |
| No application-managed client secret is needed for Azure-managed authentication | May use a certificate, secret, or federated credential |
| Commonly used by Azure resources | Used by applications, automation, and CI/CD systems |
| Identity lifecycle can be tied to an Azure resource | Identity lifecycle is managed separately |

### Interview Questions

**Q1. What is Managed Identity?**

Managed Identity is an identity provided by Microsoft Entra ID that allows Azure resources to authenticate to supported services without storing credentials in application code.

**Q2. What are the types of Managed Identity?**

There are two types: System-Assigned and User-Assigned Managed Identity.

**Q3. What is the difference between System-Assigned and User-Assigned Managed Identity?**

System-assigned identity is tied to a specific Azure resource and is deleted with it. User-assigned identity is a separate resource that can be assigned to multiple supported resources.

**Q4. How does a VM access Key Vault using Managed Identity?**

I enable Managed Identity on the VM, assign the required Key Vault data-plane role to the identity, and configure the application to request a token through the Azure identity SDK or supported authentication mechanism.

---

# 7. Service Principal Authentication

## What Is a Service Principal?

A Service Principal is an application identity in Microsoft Entra ID used by applications, automation tools, and CI/CD pipelines to authenticate to Azure.

It allows automated systems to access Azure resources without requiring an interactive user login.

### Why Do We Use Service Principals?

In CI/CD pipelines, applications need to authenticate to Azure to perform operations such as:

- Creating resource groups.
- Deploying applications.
- Creating Azure resources.
- Pushing container images.
- Deploying to AKS.
- Managing infrastructure using Terraform.

A service principal provides an application identity for these operations.

### Service Principal Authentication Methods

1. Client Secret
2. Certificate-Based Authentication
3. Federated Identity Credentials / Workload Identity Federation

Where possible, prefer workload identity federation or certificate-based authentication over long-lived client secrets.

### Create a Service Principal Using Azure CLI

Example:

```bash
az ad sp create-for-rbac \
  --name "azure-devops-sp" \
  --role Contributor \
  --scopes /subscriptions/<SUBSCRIPTION_ID>
```

This creates an application identity and assigns the requested role at the specified scope.

The command can return sensitive credential information. Handle its output securely and do not paste it into logs or source code.

### Service Principal Login

For a client-secret-based service principal:

```bash
az login \
  --service-principal \
  --username "<CLIENT_ID>" \
  --password "<CLIENT_SECRET>" \
  --tenant "<TENANT_ID>"
```

### Service Principal Components

| Component | Description |
|---|---|
| Client ID | Application identifier |
| Client Secret | Password-like credential, if used |
| Tenant ID | Microsoft Entra tenant identifier |
| Subscription ID | Azure subscription identifier |
| Role Assignment | Defines what the identity can access |

### Service Principal in Azure DevOps

Azure DevOps supports Azure Resource Manager service connections.

The service connection allows pipelines to authenticate to Azure.

Typical process:

1. Create or configure an application identity.
2. Configure an Azure Resource Manager service connection.
3. Select the authentication method.
4. Assign the minimum required Azure permissions.
5. Authorize the pipeline to use the service connection.
6. Use the service connection in Azure tasks.

### Workload Identity Federation

Workload identity federation allows Azure DevOps to authenticate to Azure without storing a long-lived client secret.

It uses a trusted token issued by the pipeline identity provider and a federated credential configured in Microsoft Entra ID.

This reduces the risk associated with secret storage and rotation.

### Managed Identity vs Service Principal vs User Account

| Identity | Typical Usage |
|---|---|
| Managed Identity | Azure resources accessing other Azure services |
| Service Principal | Applications, automation, and CI/CD authentication |
| User Account | Interactive access by a human user |

### Interview Questions

**Q1. What is a Service Principal?**

A Service Principal is an application identity in Microsoft Entra ID that allows applications and automation tools to authenticate and access Azure resources.

**Q2. How do you authenticate Azure DevOps pipelines to Azure?**

I use an Azure Resource Manager service connection. Where supported, I prefer workload identity federation to avoid storing long-lived client secrets.

**Q3. What is the difference between a Service Principal and Managed Identity?**

Both represent application identities. Managed Identity is an Azure-managed identity commonly assigned to Azure resources, while a Service Principal is an application identity that can be used by external automation systems and applications.

---

# 8. Role-Based Access Control (RBAC)

## What Is Azure RBAC?

Azure Role-Based Access Control (RBAC) is an authorization system used to control who can access Azure resources and what actions they can perform.

It follows the principle of least privilege.

### Why Do We Use RBAC?

- Control access to Azure resources.
- Restrict unauthorized modifications.
- Separate administrator and developer permissions.
- Provide controlled access to CI/CD pipelines.
- Manage permissions at different scopes.

### Three Important RBAC Components

1. **Security Principal:** Who receives access?
2. **Role Definition:** What permissions are allowed?
3. **Scope:** Where does the permission apply?

### Common Built-in Roles

| Role | Permissions |
|---|---|
| Owner | Full resource management and access management |
| Contributor | Manage resources but cannot grant Azure RBAC access |
| Reader | View resources without making changes |
| User Access Administrator | Manage Azure role assignments |
| AcrPull | Pull images from Azure Container Registry |
| AcrPush | Push and pull images from Azure Container Registry |
| Key Vault Secrets User | Read secret contents, subject to the supported authorization model |

Some roles have different applicability depending on the resource and authorization model. Always verify the required data-plane permissions.

### RBAC Scope Levels

Azure RBAC can be assigned at different scopes:

1. Management Group
2. Subscription
3. Resource Group
4. Individual Resource

Permissions assigned at a broader scope can be inherited by child resources.

### Assign a Role Using Azure CLI

```bash
az role assignment create \
  --assignee "<USER_OR_SERVICE_PRINCIPAL_ID>" \
  --role "Contributor" \
  --scope "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-security-dev"
```

### List Role Assignments

```bash
az role assignment list \
  --resource-group rg-security-dev \
  --output table
```

### Remove a Role Assignment

```bash
az role assignment delete \
  --assignee "<USER_OR_SERVICE_PRINCIPAL_ID>" \
  --role "Contributor" \
  --scope "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-security-dev"
```

### Example: DevOps Team Access

Suppose an organization has:

- DevOps Engineer
- Developer
- Security Engineer
- Auditor

We can assign roles based on responsibilities.

| Team | Example Access |
|---|---|
| DevOps Engineer | Contributor on required deployment resources |
| Developer | Limited access to development resources |
| Security Engineer | Security assessment and relevant security-management permissions |
| Auditor | Reader access for review |

Actual role assignments should be tailored to the specific tasks and permissions needed.

### RBAC vs Authentication

- Authentication verifies who you are.
- Authorization determines what you can access.

Example:

A user signs in using Microsoft Entra ID. That is authentication.

Azure RBAC checks whether the user can create or modify a VM. That is authorization.

### Interview Questions

**Q1. What is Azure RBAC?**

Azure RBAC is an authorization system that controls who can access Azure resources and what operations they can perform.

**Q2. What is the difference between Owner and Contributor?**

Owner can manage resources and grant access to others. Contributor can manage resources but cannot assign Azure RBAC roles.

**Q3. What is the principle of least privilege?**

It means giving users and applications only the permissions necessary to perform their assigned tasks.

**Q4. What are the RBAC scope levels?**

Management Group, Subscription, Resource Group, and Individual Resource.

---

# 9. Network Security Groups (NSG)

## What Is a Network Security Group?

A Network Security Group is an Azure networking feature used to filter inbound and outbound network traffic to Azure resources.

It contains security rules that allow or deny traffic based on:

- Source IP address
- Destination IP address
- Source port
- Destination port
- Protocol
- Priority
- Direction
- Action

### Why Do We Use NSGs?

- Restrict public access.
- Allow only required ports.
- Protect Azure VMs.
- Control subnet traffic.
- Restrict access between application components.
- Reduce unnecessary network exposure.

### Common Ports

| Port | Protocol / Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 3389 | RDP |
| 8080 | Common application port |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 1433 | Microsoft SQL Server |

Only open ports that are required.

### Example NSG Rules

Suppose a Linux web server needs:

- SSH from a trusted administration IP.
- HTTP from the internet.
- HTTPS from the internet.
- No public access to its database port.

Example:

| Priority | Direction | Port | Source | Action |
|---|---|---|---|---|
| 100 | Inbound | 22 | Trusted admin IP | Allow |
| 110 | Inbound | 80 | Internet | Allow |
| 120 | Inbound | 443 | Internet | Allow |
| 130 | Inbound | 3306 | Internet | Deny |

Actual NSG rule evaluation includes rule priority and the default rules. Avoid creating unnecessarily broad allow rules.

### Create an NSG

```bash
az network nsg create \
  --resource-group rg-security-dev \
  --name web-nsg \
  --location centralindia
```

### Create an Inbound Rule

```bash
az network nsg rule create \
  --resource-group rg-security-dev \
  --nsg-name web-nsg \
  --name Allow-HTTPS \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --destination-port-ranges 443
```

For production, specify appropriate source restrictions rather than allowing traffic from every source by default.

### List NSG Rules

```bash
az network nsg rule list \
  --resource-group rg-security-dev \
  --nsg-name web-nsg \
  --output table
```

### NSG vs Azure Firewall

| NSG | Azure Firewall |
|---|---|
| Network traffic filtering at subnet or network interface level | Centralized managed network security service |
| Uses network security rules | Supports broader network and application filtering capabilities |
| Commonly protects VM and subnet traffic | Commonly controls traffic across network boundaries |
| Distributed rule association | Centralized firewall architecture |

### Interview Questions

**Q1. What is NSG?**

NSG is a network security feature used to allow or deny inbound and outbound traffic to Azure resources based on security rules.

**Q2. What is the difference between inbound and outbound rules?**

Inbound rules control traffic entering a resource or subnet. Outbound rules control traffic leaving a resource or subnet.

**Q3. How do you secure an Azure VM?**

I restrict inbound traffic using NSGs, allow SSH or RDP only from trusted sources, avoid unnecessary public IP exposure, apply OS updates, and monitor security events.

---

# 10. Private Endpoints

## What Is a Private Endpoint?

An Azure Private Endpoint provides a private IP address from a Virtual Network for connecting privately to a supported Azure service through Azure Private Link.

It allows clients in an approved network to access supported Azure services without relying on their public endpoint.

### Why Do We Use Private Endpoints?

- Reduce exposure to the public internet.
- Secure communication with Azure services.
- Access Storage Accounts privately.
- Access Key Vault privately.
- Access supported Azure database services privately.
- Support private network architectures.

### Example

Suppose an application running in AKS needs to access Azure Key Vault.

Without private connectivity, the application may access the service through its public endpoint, subject to network and identity restrictions.

With a Private Endpoint:

1. Create a Private Endpoint for Key Vault.
2. Connect it to the required Virtual Network.
3. Configure private DNS resolution.
4. Configure Key Vault network access.
5. Allow the workload to connect through the private IP.
6. Use managed identity for authorization.

**Important:** A Private Endpoint provides network connectivity, not authorization. Identity permissions are still required.

### Private Endpoint Architecture

```text
AKS Workload
     |
     v
Azure Virtual Network
     |
     v
Private Endpoint
     |
     v
Private Link
     |
     v
Azure Key Vault
```

### Private Endpoint vs Service Endpoint

| Private Endpoint | Service Endpoint |
|---|---|
| Provides a private IP in the VNet | Extends VNet identity to a supported Azure service |
| Uses Azure Private Link | Uses service endpoint networking |
| Can provide private connectivity to the service | Service still uses its public service endpoint |
| Supports private DNS configuration | Does not provide a private IP for the service |

### Interview Questions

**Q1. What is a Private Endpoint?**

A Private Endpoint provides a private IP address in a Virtual Network to connect to supported Azure services using Private Link.

**Q2. Why do we use Private Endpoints?**

We use Private Endpoints to reduce public network exposure and enable private connectivity between applications and supported Azure services.

**Q3. Does a Private Endpoint replace RBAC?**

No. Private Endpoint controls network connectivity, while RBAC controls authorization. Both may be required.

---

# 11. Azure Policy

## What Is Azure Policy?

Azure Policy is a governance service used to enforce organizational standards and assess compliance across Azure resources.

It helps ensure that resources follow company-defined rules.

### Why Do We Use Azure Policy?

- Enforce resource configurations.
- Restrict deployment locations.
- Require resource tags.
- Enforce encryption requirements.
- Restrict certain resource types or SKUs.
- Audit public network exposure.
- Maintain compliance.

### Example Policies

1. Only allow resources in approved regions.
2. Require environment tags.
3. Audit resources without diagnostic settings.
4. Restrict public network access for selected services.
5. Require supported encryption settings.
6. Deny deployment of unapproved VM sizes.

### Azure Policy Effects

| Effect | Description |
|---|---|
| Deny | Blocks non-compliant resource creation or update |
| Audit | Records non-compliant resources |
| Modify | Adds or changes supported resource properties |
| Append | Adds fields to supported resource requests |
| DeployIfNotExists | Deploys supporting configuration when conditions are met |
| AuditIfNotExists | Audits if a related configuration is missing |
| Disabled | Disables the policy effect |

The actual behavior depends on the policy definition, assignment, and evaluation context.

### Example

Suppose an organization wants all resources to have an `Environment` tag.

Azure Policy can audit resources that do not contain the required tag or use a suitable policy effect to enforce the requirement.

### Policy Assignment

A policy can be assigned at:

- Management Group
- Subscription
- Resource Group

### Azure Policy vs RBAC

| Azure Policy | Azure RBAC |
|---|---|
| Controls resource configuration and compliance | Controls who can access resources |
| Enforces organizational standards | Defines permissions |
| Example: Deny resources in unapproved regions | Example: Allow only the DevOps team to create VMs |

### Interview Questions

**Q1. What is Azure Policy?**

Azure Policy is a governance service used to enforce organizational standards and assess compliance of Azure resources.

**Q2. What is the difference between Audit and Deny?**

Audit identifies and records non-compliant resources, while Deny blocks operations that violate the assigned policy.

**Q3. What is the difference between Azure Policy and RBAC?**

Azure Policy controls how resources should be configured. RBAC controls who can access and manage those resources.

---

# 12. Resource Locks

## What Are Azure Resource Locks?

Resource Locks are used to protect critical Azure resources from accidental deletion or modification.

They help prevent operational mistakes.

### Types of Resource Locks

**1. CanNotDelete**

Users can read and modify the resource but cannot delete it while the lock is effective.

**2. ReadOnly**

Users cannot modify or delete the resource through operations governed by the lock. Read operations remain available.

### Create a CanNotDelete Lock

```bash
az lock create \
  --name production-lock \
  --lock-type CanNotDelete \
  --resource-group rg-security-prod
```

### List Resource Locks

```bash
az lock list \
  --resource-group rg-security-prod \
  --output table
```

### Delete a Lock

```bash
az lock delete \
  --name production-lock \
  --resource-group rg-security-prod
```

### Example

Suppose a production database is critical to the business.

We can apply a CanNotDelete lock to reduce the risk of accidental deletion.

A user with the necessary lock-management permissions can remove the lock when an approved change is required.

### Resource Lock vs RBAC

- RBAC determines which operations a user is authorized to perform.
- Resource Locks add a protection layer that can block certain operations even for users who otherwise have resource permissions.

Locks are not a replacement for RBAC, backups, or change-management controls.

### Interview Questions

**Q1. What are Azure Resource Locks?**

Resource Locks protect Azure resources against accidental deletion or modification.

**Q2. What are the types of resource locks?**

CanNotDelete and ReadOnly.

**Q3. Can an Owner delete a resource protected by a CanNotDelete lock?**

Not while the lock is effective. The lock must first be removed by an identity with the necessary permissions.

---

# 13. Azure Firewall

## What Is Azure Firewall?

Azure Firewall is a managed, cloud-based network security service used to control and filter network traffic entering, leaving, and moving between Azure networks.

It provides centralized network traffic control.

### Features of Azure Firewall

- Network traffic filtering.
- Application-level filtering.
- Outbound traffic control.
- Inbound DNAT rules.
- Centralized security management.
- Threat intelligence-based filtering, when configured.
- Logging and monitoring.
- Support for network segmentation.

### Types of Firewall Rules

**1. Network Rules**

Control traffic based on:

- Source IP
- Destination IP
- Protocol
- Destination port

Example:

Allow TCP traffic from an application subnet to a database subnet on a required database port.

**2. Application Rules**

Control outbound HTTP and HTTPS traffic based on supported application-level attributes, such as fully qualified domain names.

Example:

Allow an application server to access approved external websites.

**3. NAT Rules**

Network Address Translation rules translate traffic between public and private addresses.

Example:

Forward traffic received on a public IP and port to an internal application server.

### Azure Firewall Architecture

```text
Internet
   |
   v
Azure Firewall
   |
   v
Azure Virtual Network
   |
   +------ Web Subnet
   |
   +------ Application Subnet
   |
   +------ Database Subnet
```

### NSG vs Azure Firewall

| NSG | Azure Firewall |
|---|---|
| Filters traffic at subnet or network interface level | Provides centralized network traffic filtering |
| Uses allow and deny security rules | Supports network, application, and NAT rules |
| Commonly used for subnet and VM protection | Commonly used for network-wide traffic control |
| No dedicated firewall appliance deployment | Managed firewall service with associated deployment and cost |

### Interview Questions

**Q1. What is Azure Firewall?**

Azure Firewall is a managed cloud network security service that filters and controls traffic across Azure networks.

**Q2. What is the difference between Azure Firewall and NSG?**

NSG provides basic network traffic filtering at subnet or network interface level. Azure Firewall provides centralized network and application traffic filtering capabilities.

**Q3. What is a DNAT rule?**

A DNAT rule translates the destination address and forwards incoming traffic to a specified internal destination.

---

# 14. Container Image Security

## What Is Container Image Security?

Container Image Security means protecting Docker images from vulnerabilities, malware, exposed secrets, insecure configurations, and outdated dependencies.

Container images may contain:

- Operating system packages
- Application dependencies
- Runtime libraries
- Application binaries
- Configuration files
- Environment settings

If an image contains vulnerable packages or exposed secrets, the deployed container may become a security risk.

### Common Container Security Risks

1. Using outdated base images.
2. Running containers as root.
3. Exposing passwords in Dockerfiles.
4. Installing unnecessary packages.
5. Using vulnerable application dependencies.
6. Pulling images from untrusted registries.
7. Using unverified image tags.
8. Ignoring critical CVEs.
9. Granting unnecessary container privileges.
10. Failing to rebuild images when security updates are available.

### Container Security Best Practices

**1. Use Trusted Base Images**

Prefer official or organization-approved base images.

**2. Use Minimal Images**

Reduce unnecessary packages and dependencies.

**3. Avoid Running as Root**

Use a non-root user whenever possible.

**4. Scan Images**

Use tools such as:

- Trivy
- Microsoft Defender for Cloud
- Docker Scout
- Snyk
- Grype

**5. Avoid Hardcoding Secrets**

Never include passwords or API tokens in Dockerfiles or image layers.

**6. Use Immutable Image Tags**

Prefer version numbers, build numbers, or commit SHA tags.

Example:

```text
ecommerce-app:1.2.0
ecommerce-app:build-105
ecommerce-app:a1b2c3d
```

**7. Use Image Digests**

A digest identifies a specific image content and helps ensure that the deployed image is the one that was verified.

**8. Sign and Verify Images**

Use supported image-signing and verification mechanisms to establish image provenance and integrity.

### Secure Dockerfile Example

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

RUN addgroup -S appgroup && \
    adduser -S appuser -G appgroup

USER appuser

EXPOSE 3000

CMD ["node", "server.js"]
```

This example uses a non-root user. For production, also review base-image maintenance, dependency vulnerabilities, file permissions, and the application's runtime requirements.

### Interview Questions

**Q1. What is container image security?**

Container image security involves scanning and protecting images from vulnerabilities, exposed secrets, malicious packages, and insecure configurations.

**Q2. Why should containers not run as root?**

Running as root can increase the impact of a container compromise. Using a non-root user reduces unnecessary privileges.

**Q3. What is an immutable image tag?**

An immutable tag is a tag that is not reused for different image contents. A unique build or version tag helps identify the exact image deployed.

---

# 15. Trivy Integration

## What Is Trivy?

Trivy is an open-source security scanner used to detect vulnerabilities and misconfigurations in software artifacts and infrastructure.

It is commonly used in DevSecOps pipelines.

### What Can Trivy Scan?

- Container images
- Filesystems
- Git repositories
- Application dependencies
- Infrastructure as Code files
- Kubernetes configurations
- Supported software artifacts

### Why Do We Use Trivy?

- Identify known vulnerabilities.
- Detect vulnerable OS packages.
- Scan application dependencies.
- Detect exposed secrets in supported scan targets.
- Identify configuration issues.
- Block builds based on security policies.

### Install Trivy

Installation depends on the operating system. On supported Ubuntu environments, use the official Trivy installation instructions and package repository.

Verify installation:

```bash
trivy --version
```

### Scan a Docker Image

```bash
trivy image ecommerce-app:v1
```

### Scan Only High and Critical Vulnerabilities

```bash
trivy image \
  --severity HIGH,CRITICAL \
  ecommerce-app:v1
```

### Fail the Pipeline if High or Critical Vulnerabilities Are Found

```bash
trivy image \
  --exit-code 1 \
  --severity HIGH,CRITICAL \
  ecommerce-app:v1
```

The non-zero exit code can fail the pipeline task.

### Scan a Filesystem

```bash
trivy fs .
```

### Scan Kubernetes Manifests

```bash
trivy config ./kubernetes/
```

### Scan a Docker Image in Azure Pipeline

Example Azure Pipelines YAML:

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: Docker@2
  displayName: Build Docker Image
  inputs:
    command: build
    repository: ecommerce-app
    dockerfile: Dockerfile
    tags: |
      $(Build.BuildId)

- script: |
    sudo apt-get update
    sudo apt-get install -y wget apt-transport-https gnupg
    wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | \
      gpg --dearmor | \
      sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
    echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] \
      https://aquasecurity.github.io/trivy-repo/deb \
      $(. /etc/os-release && echo "$VERSION_CODENAME") main" | \
      sudo tee /etc/apt/sources.list.d/trivy.list
    sudo apt-get update
    sudo apt-get install -y trivy
  displayName: Install Trivy

- script: |
    trivy image \
      --exit-code 1 \
      --severity HIGH,CRITICAL \
      ecommerce-app:$(Build.BuildId)
  displayName: Scan Docker Image
```

For production pipelines, pin and verify the scanner version and use an approved installation source.

### Trivy Integration Workflow

```text
Source Code
    |
    v
Build Application
    |
    v
Docker Image Build
    |
    v
Trivy Image Scan
    |
    +---- Vulnerabilities Found
    |           |
    |           v
    |       Fail Pipeline
    |
    +---- No Blocking Findings
                |
                v
          Push Image to ACR
                |
                v
            Deploy to AKS
```

### Handling Vulnerabilities

When Trivy detects vulnerabilities:

1. Review the vulnerability ID.
2. Check the affected package.
3. Identify the severity.
4. Check whether a fixed version is available.
5. Update the base image or dependency.
6. Rebuild the image.
7. Scan again.
8. Document and approve any justified exceptions.

A severity threshold should be part of an agreed security policy. Not every finding is automatically exploitable in every application context.

### Interview Questions

**Q1. What is Trivy?**

Trivy is an open-source security scanner used to identify vulnerabilities and misconfigurations in container images, filesystems, repositories, and infrastructure configurations.

**Q2. How do you integrate Trivy into Azure DevOps?**

I install or use a pinned Trivy scanner version in the pipeline, scan the Docker image after building it, and configure the scanner to fail the pipeline when vulnerabilities exceed the agreed severity threshold.

**Q3. What happens if Trivy finds a critical vulnerability?**

The pipeline can be configured to fail. The team investigates the affected package, updates the vulnerable dependency or base image, rebuilds the image, and performs another scan.

---

# 16. SonarQube Integration

## What Is SonarQube?

SonarQube is a code quality and security analysis platform used to detect bugs, code smells, and security vulnerabilities in source code.

It is commonly integrated into CI/CD pipelines.

### Why Do We Use SonarQube?

- Identify coding issues.
- Detect potential security vulnerabilities.
- Detect code smells.
- Measure code coverage.
- Identify duplicated code.
- Enforce quality standards.
- Prevent poor-quality code from reaching production.

### Important SonarQube Concepts

**1. Bugs**

Coding issues that may cause incorrect application behavior.

**2. Vulnerabilities**

Security-related issues that could expose an application to attacks.

**3. Code Smells**

Maintainability problems that make code difficult to understand or modify.

**4. Code Coverage**

The percentage of code covered by automated tests.

**5. Duplicated Code**

Repeated blocks of code that can increase maintenance effort.

**6. Quality Gate**

A set of conditions used to determine whether analyzed code meets defined quality standards.

Example conditions may include:

- No new blocker issues.
- Coverage on new code meets the required threshold.
- Duplicated lines on new code remain within an approved limit.
- No new critical security issues.

Exact conditions depend on the organization's Quality Gate configuration.

### SonarQube Integration with Azure DevOps

Typical workflow:

1. Developer pushes code.
2. Azure Pipeline starts.
3. Application dependencies are installed.
4. SonarQube analysis begins.
5. Code is compiled and analyzed.
6. Analysis results are uploaded to SonarQube.
7. Quality Gate status is checked.
8. Pipeline continues or fails based on the configured policy.

### Example Azure Pipeline YAML

This example uses a configured SonarQube service connection and a Maven project.

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: SonarQubePrepare@7
  inputs:
    SonarQube: 'SonarQube-Service-Connection'
    scannerMode: 'other'
    extraProperties: |
      sonar.projectKey=ecommerce-app
      sonar.projectName=ecommerce-app

- task: Maven@4
  inputs:
    mavenPomFile: 'pom.xml'
    goals: 'clean verify sonar:sonar'
    publishJUnitResults: true
    testResultsFiles: '**/surefire-reports/TEST-*.xml'

- task: SonarQubePublish@7
  inputs:
    pollingTimeoutSec: '300'
```

The SonarQube Maven scanner configuration and task versions should match the installed SonarQube Server version and the organization's Azure DevOps extension.

### Quality Gate

A Quality Gate determines whether code meets predefined quality and security requirements.

Example:

```text
SonarQube Analysis
        |
        v
    Quality Gate
        |
   ------------
   |          |
 Passed     Failed
   |          |
   v          v
 Continue   Stop Pipeline
```

### SonarQube vs Trivy

| SonarQube | Trivy |
|---|---|
| Focuses on source-code quality and security analysis | Focuses on vulnerabilities and misconfigurations in images and other supported artifacts |
| Detects bugs, code smells, and code vulnerabilities | Detects vulnerable OS packages and dependencies |
| Supports Quality Gates | Supports severity-based scan failure |
| Commonly used before packaging | Commonly used after image build, as well as in other scan stages |

### Interview Questions

**Q1. What is SonarQube?**

SonarQube is a code quality and security analysis platform used to detect bugs, vulnerabilities, code smells, and duplicated code.

**Q2. What is a Quality Gate?**

A Quality Gate is a set of predefined conditions used to determine whether code meets the required quality and security standards.

**Q3. How do you integrate SonarQube with Azure DevOps?**

I configure a SonarQube service connection, prepare the analysis, build and analyze the application, publish the results, and check the Quality Gate status before allowing the pipeline to continue.

**Q4. What is the difference between SonarQube and Trivy?**

SonarQube mainly analyzes source code quality and security, while Trivy scans container images, dependencies, filesystems, and supported infrastructure configurations for vulnerabilities and misconfigurations.

---

# 17. Pipeline Security

## What Is Pipeline Security?

Pipeline Security means protecting CI/CD pipelines from unauthorized access, credential exposure, malicious code, insecure dependencies, and unsafe deployment operations.

A CI/CD pipeline has access to important systems such as:

- Source code repositories
- Cloud environments
- Container registries
- Kubernetes clusters
- Secret stores
- Production deployment environments

If an attacker compromises a pipeline, they may be able to access sensitive information or deploy malicious code.

### Common Pipeline Security Risks

1. Hardcoded credentials in YAML.
2. Exposed service principal secrets.
3. Unrestricted pipeline permissions.
4. Untrusted external pipeline templates.
5. Running unreviewed code with production credentials.
6. Vulnerable build dependencies.
7. Insecure Docker images.
8. Unauthorized production deployments.
9. Excessive service connection permissions.
10. Secrets printed in logs.

### Pipeline Security Best Practices

**1. Secure Service Connections**

- Use dedicated service connections.
- Grant minimum permissions.
- Restrict which pipelines can use them.
- Prefer workload identity federation where supported.

**2. Protect Secrets**

- Store credentials in Key Vault.
- Use secure pipeline variables.
- Avoid printing secrets.
- Rotate credentials.

**3. Secure Source Code**

- Enable branch policies.
- Require pull requests.
- Require code reviews.
- Run security scans before merging.

**4. Secure Build Agents**

- Use trusted build agents.
- Keep build agents updated.
- Avoid sharing sensitive workspaces unnecessarily.
- Use isolated agents for sensitive workloads.

**5. Secure Deployment Stages**

- Use environment approvals and checks.
- Restrict production deployment permissions.
- Require appropriate review before production changes.
- Separate development and production identities.

**6. Scan Dependencies and Images**

- Run SonarQube.
- Run Trivy.
- Scan dependencies.
- Use trusted base images.

**7. Protect Pipeline YAML**

- Store YAML in version control.
- Require pull-request reviews.
- Restrict who can modify pipeline definitions.
- Review external templates and scripts.

### Secure CI/CD Pipeline Architecture

```text
Developer
    |
    v
Protected Git Branch
    |
    v
Pull Request Review
    |
    v
Azure DevOps Pipeline
    |
    v
SonarQube Scan
    |
    v
Dependency Scan
    |
    v
Build Docker Image
    |
    v
Trivy Scan
    |
    v
Push Image to ACR
    |
    v
Production Approval
    |
    v
Deploy to AKS
    |
    v
Monitoring and Alerts
```

### Interview Questions

**Q1. What is pipeline security?**

Pipeline security is the process of protecting CI/CD workflows, credentials, source code, build agents, deployment environments, and artifacts from unauthorized access and security threats.

**Q2. How do you secure Azure DevOps pipelines?**

I use secure service connections, Key Vault integration, protected branches, pull-request approvals, least-privilege permissions, image scanning, code analysis, and production environment approvals.

**Q3. Why should production deployment require approval?**

Production approval provides an additional control to verify that changes have been tested, reviewed, and authorized before they affect production workloads.

---

# 18. Secure Pipeline Variables

## What Are Pipeline Variables?

Pipeline variables are values used to configure and control CI/CD pipeline execution.

Examples:

- Application name
- Environment name
- Build number
- Docker image tag
- Resource group name
- Deployment namespace
- API credentials

### Types of Pipeline Variables

1. Regular variables
2. Secret variables
3. Variable groups
4. Runtime parameters
5. Environment variables

### Regular Variables

Regular variables store non-sensitive values.

Example:

```yaml
variables:
  appName: ecommerce
  environment: dev
  imageTag: $(Build.BuildId)
```

### Secret Variables

Secret variables store sensitive values such as passwords and tokens.

Secret variables should be configured securely through the pipeline UI, variable groups, Key Vault, or another approved secret-management mechanism.

### Example: Using Variables

```yaml
variables:
  appName: ecommerce
  environment: dev

steps:
- script: |
    echo "Application: $(appName)"
    echo "Environment: $(environment)"
  displayName: 'Print Configuration'
```

### Example: Secure Variable Usage

```yaml
steps:
- script: |
    ./deploy.sh
  env:
    DB_PASSWORD: $(DatabasePassword)
  displayName: 'Deploy Application'
```

Here, `DatabasePassword` should be configured as a secret variable or retrieved securely from Key Vault.

Do not print the secret or enable verbose tracing that could expose it.

### Variable Groups

Variable Groups allow teams to manage and reuse variables across multiple pipelines.

They can also be linked to Azure Key Vault to retrieve supported secrets.

Example:

```yaml
variables:
- group: ecommerce-dev-variables

steps:
- script: |
    echo "Deployment started"
```

### Best Practices

- Mark sensitive values as secret.
- Use Key Vault for centrally managed secrets.
- Restrict variable-group permissions.
- Avoid passing secrets as command-line arguments.
- Do not print secrets.
- Avoid committing secret values into YAML.
- Use different values for each environment.
- Restrict access to pipeline configuration.

### Interview Questions

**Q1. What are secure pipeline variables?**

Secure pipeline variables are protected variables used to store sensitive values such as passwords and tokens without exposing them in plain text.

**Q2. What is the difference between normal and secret variables?**

Normal variables store non-sensitive configuration. Secret variables are protected by the pipeline platform and should be masked in logs, subject to platform behavior and correct usage.

**Q3. How do you manage secrets across multiple pipelines?**

I use secured variable groups or Key Vault integration, restrict access to authorized pipelines, and avoid hardcoding secrets in YAML files.

---

# 19. Branch Protection

## What Is Branch Protection?

Branch Protection is a repository security feature used to prevent unauthorized or unreviewed changes from being merged into important branches.

It helps maintain source-code quality and security.

### Why Do We Use Branch Protection?

- Prevent direct pushes to production branches.
- Enforce pull-request reviews.
- Require successful CI builds.
- Prevent accidental code changes.
- Maintain code quality.
- Enforce development workflows.
- Improve auditability.

### Common Branch Protection Rules

1. Require pull requests.
2. Require one or more reviewers.
3. Require successful pipeline validation.
4. Require linked work items, if used.
5. Resolve all comments before completion.
6. Restrict direct pushes.
7. Prevent force pushes.
8. Prevent branch deletion.
9. Require security checks where supported.

### Example Git Branching Strategy

```text
main
 |
 +------ release/1.0
 |
 +------ develop
           |
           +------ feature/login
           |
           +------ feature/payment
           |
           +------ bugfix/api-error
```

### Example Pull Request Workflow

1. Developer creates a feature branch.
2. Developer makes code changes.
3. Developer pushes the branch.
4. Developer creates a pull request.
5. Reviewers inspect the changes.
6. CI pipeline executes.
7. Required security checks run.
8. Approved changes are merged into the target branch.

### Branch Policies in Azure Repos

Azure Repos supports branch policies such as:

- Minimum number of reviewers.
- Build validation.
- Automatically included reviewers.
- Comment resolution.
- Work-item linking.
- Merge restrictions through repository configuration.

### Interview Questions

**Q1. What is branch protection?**

Branch protection prevents unauthorized direct changes to important Git branches and enforces reviews and validation before merging.

**Q2. Why should we protect the main branch?**

The main branch usually represents stable or production-ready code. Protecting it reduces the risk of unreviewed and untested changes reaching production.

**Q3. How do you enforce code reviews?**

I configure branch policies that require pull requests and the required number of approvals before a change can be merged.

---

# 20. Least Privilege Access

## What Is the Principle of Least Privilege?

The Principle of Least Privilege means providing users, applications, and services only the minimum permissions required to perform their assigned tasks.

It is one of the most important cloud security principles.

### Example

Suppose an Azure DevOps pipeline only needs to push Docker images to ACR.

Instead of granting Contributor access to the entire subscription, assign the appropriate registry push permissions at the required scope.

### Least Privilege Examples

| User / Service | Required Permission |
|---|---|
| Developer | Access to development repository and resources |
| DevOps pipeline | Permission to deploy required resources |
| AKS identity | Permission to pull images from ACR |
| Application identity | Permission to read required Key Vault secrets |
| Auditor | Read-only access to relevant resources |

### How to Implement Least Privilege

1. Use Azure RBAC.
2. Avoid assigning Owner unnecessarily.
3. Use resource-level or resource-group-level scopes where possible.
4. Use separate identities for different applications.
5. Review access regularly.
6. Remove unused role assignments.
7. Use managed identities where possible.
8. Restrict service connections.
9. Separate production and development access.
10. Monitor privileged operations.

### Example

A developer needs to view a production VM but should not modify it.

We can assign the Reader role at the appropriate scope instead of Contributor.

### Interview Questions

**Q1. What is least privilege access?**

It means giving users and applications only the minimum permissions required to perform their tasks.

**Q2. Why is least privilege important in DevOps?**

It reduces the impact of compromised credentials, prevents accidental infrastructure changes, and limits unauthorized access to cloud resources.

**Q3. How do you implement least privilege in Azure?**

I use Azure RBAC, assign permissions at the smallest practical scope, use dedicated identities for automation, avoid unnecessary Owner or Contributor permissions, and review access regularly.

---

# 21. End-to-End DevSecOps Implementation Scenario

## Scenario: Secure Java Application Deployment to AKS

Suppose an organization has a Java-based application that needs to be deployed to AKS using Azure DevOps.

The company wants to implement security checks throughout the CI/CD pipeline.

### Architecture

```text
                Developer
                    |
                    v
              Git Repository
                    |
                    v
              Pull Request
                    |
                    v
             Branch Policies
                    |
                    v
            Azure DevOps Pipeline
                    |
          -----------------------
          |                     |
          v                     v
      SonarQube            Dependency Scan
          |                     |
          -----------------------
                    |
                    v
              Maven Build
                    |
                    v
              Docker Build
                    |
                    v
                Trivy
                    |
              ----------------
              |              |
           Pass             Fail
              |              |
              v              v
          Push to ACR     Stop Pipeline
              |
              v
          ACR Registry
              |
              v
        Production Approval
              |
              v
             AKS
              |
              v
       Managed Identity
              |
              v
          Azure Services
              |
              v
       Defender for Cloud
              |
              v
        Azure Monitor
```

### Step 1: Secure Source Code

- Store code in Azure Repos or GitHub.
- Protect the main branch.
- Require pull-request reviews.
- Run build validation.

### Step 2: Perform Code Analysis

Integrate SonarQube to identify:

- Bugs
- Vulnerabilities
- Code smells
- Duplicated code
- Code coverage issues

Fail the pipeline if the configured Quality Gate fails.

### Step 3: Build the Application

Build and test the Java application using Maven.

```bash
mvn clean verify
```

### Step 4: Build Docker Image

```bash
docker build -t ecommerce-app:v1 .
```

### Step 5: Scan Docker Image

```bash
trivy image \
  --exit-code 1 \
  --severity HIGH,CRITICAL \
  ecommerce-app:v1
```

### Step 6: Authenticate to ACR

Use a secure Azure service connection and the required registry permissions.

### Step 7: Push Image to ACR

```bash
docker tag ecommerce-app:v1 \
  ecommerceacr123.azurecr.io/ecommerce-app:v1

docker push \
  ecommerceacr123.azurecr.io/ecommerce-app:v1
```

### Step 8: Secure AKS Access

- Configure AKS access using Microsoft Entra ID where appropriate.
- Use least-privilege Kubernetes RBAC.
- Configure the required ACR pull permissions.
- Restrict network exposure.
- Store application secrets in Key Vault.
- Use an appropriate workload identity integration for application access.

### Step 9: Deploy Application

Deploy using Kubernetes manifests or Helm charts.

### Step 10: Monitor Application

Use:

- Microsoft Defender for Cloud for security recommendations and workload protection.
- Azure Monitor for infrastructure metrics and logs.
- Application Insights for application performance and exceptions.

### Step 11: Secure Production Deployment

- Configure production approvals.
- Restrict production service connections.
- Use protected environments.
- Maintain deployment logs.
- Implement rollback procedures.

---

# 22. Important Security Comparison Table

| Security Requirement | Azure Service / Tool |
|---|---|
| Store passwords and API keys | Azure Key Vault |
| Identity for Azure resources | Managed Identity |
| Application authentication | Service Principal |
| Control resource permissions | Azure RBAC |
| Secure VM and subnet traffic | Network Security Group |
| Private access to Azure services | Private Endpoint |
| Enforce configuration standards | Azure Policy |
| Prevent accidental resource deletion | Resource Locks |
| Centralized network filtering | Azure Firewall |
| Cloud security posture and workload protection | Defender for Cloud |
| Source-code quality and security analysis | SonarQube |
| Container vulnerability scanning | Trivy |
| Infrastructure and application monitoring | Azure Monitor |
| Application performance monitoring | Application Insights |
| Repository security | Branch Protection |
| CI/CD credential security | Key Vault and secure service connections |

---

# 23. Common Azure DevSecOps Interview Questions

### Q1. What is DevSecOps?

DevSecOps integrates security into every stage of the DevOps lifecycle, including coding, building, testing, deployment, and monitoring.

### Q2. How do you secure an Azure DevOps pipeline?

I secure pipelines using protected branches, pull-request approvals, secure service connections, Key Vault integration, least-privilege permissions, SonarQube analysis, Trivy image scanning, and production deployment approvals.

### Q3. What is the difference between Managed Identity and Service Principal?

Managed Identity is an identity managed by Azure and commonly assigned to Azure resources. A Service Principal is an application identity used by applications and automation systems to authenticate to Azure.

### Q4. What is the difference between RBAC and Azure Policy?

RBAC controls who can access resources and what actions they can perform. Azure Policy enforces organizational standards and resource configuration requirements.

### Q5. How do you secure Docker images?

I use trusted base images, avoid running containers as root, do not hardcode secrets, scan images using Trivy, update vulnerable dependencies, and use immutable image tags.

### Q6. How do you prevent secrets from being exposed in pipelines?

I store secrets in Azure Key Vault, use secure service connections, pass secrets through protected pipeline variables or environment variables, and avoid printing secret values.

### Q7. What is the difference between NSG and Private Endpoint?

NSG filters inbound and outbound traffic to network interfaces or subnets. A Private Endpoint provides a private IP address for accessing a supported Azure service through Private Link.

### Q8. How do you secure an AKS cluster?

I use identity-based access, Kubernetes RBAC, private cluster networking where required, network policies, secure container images, non-root containers, managed identities or workload identity, and monitoring.

### Q9. What is the purpose of Trivy?

Trivy scans container images, filesystems, repositories, and supported infrastructure configurations for vulnerabilities and misconfigurations.

### Q10. What is the purpose of SonarQube?

SonarQube analyzes source code to identify bugs, vulnerabilities, code smells, and maintainability issues. Its Quality Gate can be used as a pipeline control.

### Q11. What is a Resource Lock?

A Resource Lock protects Azure resources from accidental deletion or modification.

### Q12. What is the purpose of Defender for Cloud?

Defender for Cloud helps assess cloud security posture, identify security recommendations, and protect supported workloads from threats.

### Q13. What is workload identity federation?

Workload identity federation allows an external workload, such as an Azure DevOps pipeline, to authenticate to Microsoft Entra ID using a trusted federated token instead of a long-lived client secret.

### Q14. What is Zero Trust?

Zero Trust is a security model based on continuous verification, least privilege, and the assumption that no access request should be trusted automatically.

### Q15. What happens if a container image has critical vulnerabilities?

The security scan can fail the pipeline based on the configured policy. The team investigates the vulnerable packages, updates the image or dependencies, rebuilds the image, and scans it again.

---

# 24. Security Best Practices Checklist

## Identity and Access Management

- [ ] Enable Microsoft Entra ID-based authentication where appropriate.
- [ ] Use Managed Identities for supported Azure workloads.
- [ ] Prefer workload identity federation for CI/CD authentication.
- [ ] Apply least-privilege RBAC.
- [ ] Avoid unnecessary Owner permissions.
- [ ] Review role assignments regularly.
- [ ] Remove unused identities and credentials.

## Network Security

- [ ] Configure Network Security Groups.
- [ ] Restrict public network access.
- [ ] Use Private Endpoints where appropriate.
- [ ] Configure Azure Firewall for centralized network control when required.
- [ ] Allow only necessary ports.
- [ ] Use secure network segmentation.

## Secret Management

- [ ] Store credentials in Azure Key Vault.
- [ ] Never hardcode secrets in source code.
- [ ] Avoid storing secrets in Docker images.
- [ ] Rotate credentials when required.
- [ ] Restrict access to secrets.
- [ ] Never print secrets in pipeline logs.

## Pipeline Security

- [ ] Protect main and release branches.
- [ ] Require pull-request approvals.
- [ ] Configure secure service connections.
- [ ] Restrict production deployment permissions.
- [ ] Use secure pipeline variables.
- [ ] Scan source code with SonarQube.
- [ ] Scan Docker images with Trivy.
- [ ] Use trusted build agents.
- [ ] Review pipeline templates and scripts.

## Container Security

- [ ] Use trusted base images.
- [ ] Use minimal images.
- [ ] Run containers as non-root users.
- [ ] Scan images before deployment.
- [ ] Use immutable image tags.
- [ ] Update vulnerable dependencies.
- [ ] Restrict container privileges.
- [ ] Avoid embedding secrets in images.

## Governance and Monitoring

- [ ] Configure Azure Policy.
- [ ] Protect critical resources using Resource Locks.
- [ ] Review Defender for Cloud recommendations.
- [ ] Configure Azure Monitor alerts.
- [ ] Monitor application errors.
- [ ] Maintain audit logs.
- [ ] Review security posture regularly.

---

# 25. Quick Revision – Security and Best Practices

| Topic | Key Point |
|---|---|
| Azure Security | Protects cloud infrastructure, applications, networks, and data |
| Defender for Cloud | Cloud security posture management and workload protection |
| Key Vault | Stores secrets, keys, and certificates |
| Secret Management | Securely stores, accesses, and rotates credentials |
| Managed Identity | Azure-managed identity for resource authentication |
| Service Principal | Application identity for automation and authentication |
| RBAC | Controls who can access resources and what they can do |
| NSG | Filters inbound and outbound network traffic |
| Private Endpoint | Provides private connectivity to supported Azure services |
| Azure Policy | Enforces organizational resource standards |
| Resource Locks | Protect resources from accidental deletion or modification |
| Azure Firewall | Centralized network traffic filtering |
| Container Security | Protects container images and runtime workloads |
| Trivy | Scans images and other supported targets for vulnerabilities |
| SonarQube | Analyzes code quality and security |
| Pipeline Security | Protects CI/CD pipelines and deployment workflows |
| Secure Variables | Protect sensitive pipeline values |
| Branch Protection | Prevents unreviewed changes to important branches |
| Least Privilege | Gives only the minimum required permissions |

## Final Interview Preparation Priority

For an Azure DevOps Engineer or AWS DevOps Engineer interview, prioritize these topics:

1. Azure Key Vault and Secret Management
2. Managed Identity vs Service Principal
3. Azure RBAC and Least Privilege
4. NSG vs Azure Firewall vs Private Endpoint
5. Azure Policy and Resource Locks
6. Microsoft Defender for Cloud
7. SonarQube Integration with Azure Pipelines
8. Trivy Container Image Scanning
9. Secure Pipeline Variables and Service Connections
10. Branch Protection and Production Deployment Approvals

**Important DevSecOps interview concept:** Security should not be a final step after deployment. It should be integrated throughout the CI/CD pipeline, from source-code review and dependency scanning to container scanning, secure deployment, and production monitoring.
