# **2. Azure Identity and Access Management – Complete Interview Preparation Notes**

Azure Identity and Access Management (IAM) is one of the most important topics for an **Azure DevOps Engineer, AWS DevOps Engineer, and Cloud Engineer**.

IAM is responsible for managing identities, authentication, authorization, permissions, and access to Azure resources.

As a DevOps engineer, you use IAM concepts when:

- Creating Azure DevOps service connections.
- Giving pipelines access to Azure resources.
- Configuring Service Principals.
- Using Managed Identities.
- Managing permissions through RBAC.
- Securing applications and deployments.
- Managing secrets and credentials.
- Implementing MFA and Conditional Access.

## **1. Microsoft Entra ID (Azure AD)**

### **What is Microsoft Entra ID?**

Microsoft Entra ID, formerly known as Azure Active Directory (Azure AD), is Microsoft's cloud-based identity and access management service.

It helps organizations manage users, groups, applications, devices, and authentication to cloud-based resources.

It provides centralized identity management and controls who can access applications and resources.

**Important:** Microsoft Entra ID was previously called Azure Active Directory. It is not simply a cloud version of traditional Windows Server Active Directory.

### **Key features**

1. User identity management.
2. Group management.
3. Authentication.
4. Single Sign-On (SSO).
5. Multi-Factor Authentication (MFA).
6. Conditional Access.
7. Application registration.
8. Service Principal management.
9. Identity governance.
10. Integration with Azure RBAC.

### **Important components**

| Component               | Purpose                                                      |
| ----------------------- | ------------------------------------------------------------ |
| Users                   | Represent individual identities                              |
| Groups                  | Organize users                                               |
| Applications            | Represent applications integrated with Entra ID              |
| Service Principals      | Represent application identities in a tenant                 |
| Managed Identities      | Provide Azure-managed identities to workloads                |
| MFA                     | Adds an additional authentication factor                     |
| Conditional Access      | Applies access conditions and controls                       |
| Enterprise Applications | Manage service principals and application access in a tenant |

### **Microsoft Entra ID vs Traditional Active Directory**

| Feature        | Microsoft Entra ID               | Active Directory Domain Services     |
| -------------- | -------------------------------- | ------------------------------------ |
| Platform       | Cloud-based                      | Traditionally on-premises            |
| Authentication | Modern authentication protocols  | Kerberos, NTLM, LDAP                 |
| Identity       | Cloud identities                 | Domain identities                    |
| Management     | Microsoft Entra Admin Center     | Active Directory Users and Computers |
| Access         | Cloud applications and resources | Domain-joined resources              |
| Protocols      | OAuth 2.0, OpenID Connect, SAML  | Kerberos, LDAP, NTLM                 |

### **Real-time DevOps example**

Suppose a company has 100 developers working on Azure.

The administrator creates users in Microsoft Entra ID, adds them to appropriate groups, and assigns permissions to Azure subscriptions using RBAC.

Developers can access only the resources permitted by their assigned roles.

### **Interview Questions**

**Q1. What is Microsoft Entra ID?**

Microsoft Entra ID is Microsoft's cloud-based identity and access management service. It manages users, groups, applications, and authentication to cloud resources.

**Q2. What was the previous name of Microsoft Entra ID?**

Azure Active Directory (Azure AD).

**Q3. What is the difference between Azure AD and traditional Active Directory?**

Azure AD is designed for cloud identity and modern authentication, while traditional Active Directory Domain Services is designed primarily for domain-based identity management in Windows enterprise networks.

**Q4. Is Microsoft Entra ID the same as Azure RBAC?**

No. Microsoft Entra ID manages identities and authentication. Azure RBAC controls what authenticated identities can do on Azure resources.

## **2. Users and Groups**

### **What are Users in Microsoft Entra ID?**

A user is an identity representing an individual who needs to access an organization's applications and resources.

Examples:

- Developer.
- DevOps Engineer.
- Cloud Administrator.
- Security Administrator.
- External contractor.

### **Types of Users**

**1. Member User**

A user who belongs to the organization's Entra ID tenant.

Example: An employee working in the company's IT department.

**2. Guest User**

An external identity invited to collaborate with the organization.

Example: A third-party vendor or consultant who needs access to specific resources.

### **What are Groups?**

Groups are used to organize multiple users and manage their access collectively.

Instead of assigning permissions individually to 50 developers, administrators can create a group and assign permissions to that group.

### **Types of Groups**

**1. Security Groups**

Used to manage access to applications, resources, and permissions.

**2. Microsoft 365 Groups**

Used for collaboration across Microsoft 365 services such as Teams, Outlook, and SharePoint.

### **Real-time example**

Suppose an organization has:

- 10 DevOps engineers.
- 20 Developers.
- 5 Cloud Administrators.

Instead of assigning permissions to each person individually:

1. Create a DevOps group.
2. Add all DevOps engineers.
3. Create a Developer group.
4. Add all developers.
5. Assign appropriate Azure RBAC roles to each group.

[Module Introduction - KodeKloud](https://images.openai.com/static-rsc-4/GZkM6yayWUoWllpcBdza-fVvxcVCyGU_2vvErXg-RuVRmSVVo5icU2L8dc4jnTykLQ2ak78dEbYILzvXQz5y_-rAvLeCUy_SEBN_UFIkVPGK9FzRx_PuaZLVr_hGOjRazHGaNnGGsQTmIac-qaRg4jU9PIKiVCUj3HIySSsKCZA?purpose=inline)

[notes.kodekloud.com](https://notes.kodekloud.com/docs/Updated-AZ-104-Microsoft-Azure-Administrator/Administer-Identity/Module-Introduction/page?utm_source=chatgpt.com)

### **Azure CLI commands**

List users:

```
az ad user list -o table
```

Show a specific user:

```
az ad user show \
  --id user@example.com
```

Create a user:

```
az ad user create \
  --display-name "John Developer" \
  --user-principal-name john@example.com \
  --password "TemporaryPassword123!"
```

List groups:

```
az ad group list -o table
```

Show group details:

```
az ad group show \
  --group "DevOps-Team"
```

List group members:

```
az ad group member list \
  --group "DevOps-Team" \
  -o table
```

Note: The create-user command is illustrative. In production, use secure password handling and follow organizational identity policies. Never hardcode passwords in scripts.

### **Interview Questions**

**Q1. What is the difference between Users and Groups?**

Users represent individual identities, while groups organize multiple identities and simplify permission management.

**Q2. What is a Guest User?**

A Guest User is an external identity invited to collaborate with an organization using Microsoft Entra External ID capabilities.

**Q3. Why do we use Security Groups?**

Security Groups simplify access management. Instead of assigning permissions to every user individually, we assign permissions to a group and manage membership centrally.

**Q4. Can a group have permissions on an Azure Resource Group?**

Yes. We can assign Azure RBAC roles to a security group at the Resource Group scope.

## **3. Service Principals**

### **What is a Service Principal?**

A Service Principal is an identity representing an application or automation workload in a Microsoft Entra ID tenant.

It allows applications, scripts, and CI/CD pipelines to authenticate to Azure without using an individual employee's account.

In simple terms, a Service Principal is commonly used by automation tools to access Azure resources.

### **Why do we use Service Principals?**

- Authenticate CI/CD pipelines.
- Automate infrastructure deployment.
- Access Azure APIs.
- Deploy applications.
- Execute scripts.
- Avoid using personal user credentials.

### **Important components**

A typical application identity setup involves:

1. Application Registration – Defines the application identity.
2. Application Object – The application's definition in its home tenant.
3. Service Principal – The application's local identity in a particular tenant.
4. Credential – A certificate or client secret, or a federated identity credential, used for authentication.
5. Azure RBAC – Permissions assigned to the Service Principal.

### **Service Principal authentication flow**

[Quickstart: Configurar uma aplicação entre clientes para o Microsoft Planetary Computer Pro | Microsoft Learn](https://images.openai.com/static-rsc-4/xHoYKAhJlvwWnRo2iKB4czguSxEroeOkcHtxAMQ24sWE1nRNsAZwsSpBOGO4aLpDyoqVlqRflD5zZqqmUABMztwK5Vp6WWK0srLQRcJgya6cWziN_Kl-yBVbabBTb2hHtkJLPaMO045GGq9DznHYFz0YluSAM8g2qr39wtmpSN8?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/pt-pt/azure/planetary-computer/configure-cross-tenant-application?utm_source=chatgpt.com)

Example:

1. A DevOps engineer creates an application registration.
2. A Service Principal is created in the tenant.
3. The administrator assigns the required Azure RBAC role.
4. A CI/CD pipeline authenticates using the application identity.
5. Microsoft Entra ID issues an access token.
6. The pipeline uses the token to access authorized Azure resources.

### **Create Service Principal using Azure CLI**

```
az ad sp create-for-rbac \
  --name "devops-service-principal" \
  --role Contributor \
  --scopes /subscriptions/<subscription-id>
```

This creates a Service Principal and assigns the Contributor role at the subscription scope.

**Important:** The command can return a client secret. Store it securely and never commit it to GitHub.

### **Login using Service Principal**

```
az login \
  --service-principal \
  --username <client-id> \
  --password <client-secret> \
  --tenant <tenant-id>
```

### **Important Service Principal details**

| Property             | Description                                                |
| -------------------- | ---------------------------------------------------------- |
| Client ID            | Application's identifier                                   |
| Tenant ID            | Microsoft Entra tenant identifier                          |
| Object ID            | Identifier of the Service Principal object                 |
| Client Secret        | Application password credential                            |
| Certificate          | Alternative credential                                     |
| Federated Credential | Enables trust-based authentication without a stored secret |

### **Real-time DevOps example**

Suppose an Azure DevOps pipeline needs to deploy infrastructure using Terraform.

Instead of providing a developer's username and password, we configure an Azure Resource Manager service connection using an appropriate Service Principal.

The pipeline authenticates using that identity and provisions Azure resources based on its assigned permissions.

### **Interview Questions**

**Q1. What is a Service Principal?**

A Service Principal is an identity representing an application in Microsoft Entra ID. It is used by automation tools, applications, and CI/CD pipelines to authenticate and access Azure resources.

**Q2. Why do DevOps engineers use Service Principals?**

They use Service Principals to authenticate CI/CD pipelines and automate Azure infrastructure deployments without depending on personal user credentials.

**Q3. What is the difference between Client ID and Object ID?**

Client ID identifies the application, whereas Object ID identifies a particular directory object, such as the application's Service Principal in a tenant.

**Q4. Can a Service Principal have Azure permissions?**

Yes. Azure RBAC roles can be assigned to a Service Principal at the appropriate scope.

**Q5. What is the difference between a Service Principal and a user account?**

A user account represents a person, whereas a Service Principal represents an application or automation workload.

## **4. Managed Identities**

### **What is a Managed Identity?**

Managed Identity is a feature of Microsoft Entra ID that allows Azure resources to authenticate securely to other Azure services without storing credentials such as usernames, passwords, or client secrets.

Azure automatically manages the identity and its credentials.

In simple terms, Managed Identity eliminates the need to manually create and maintain application credentials for supported Azure workloads.

### **Why do we use Managed Identities?**

- Avoid storing secrets in application code.
- Avoid managing client secrets manually.
- Securely authenticate Azure resources.
- Access Azure Key Vault.
- Access Azure Storage.
- Connect applications to Azure SQL.
- Improve security in CI/CD and cloud environments.

### **Types of Managed Identities**

There are two types:

**1. System-Assigned Managed Identity**

- Created directly on an Azure resource.
- Lifecycle is tied to that resource.
- Automatically deleted when the associated resource is deleted.
- Has its own identity in Microsoft Entra ID.

Example: Enabling Managed Identity on an Azure Virtual Machine.

**2. User-Assigned Managed Identity**

- Created as an independent Azure resource.
- Can be assigned to multiple Azure resources.
- Exists independently of the lifecycle of those resources.
- Can be reused across different workloads.

Example: Creating one Managed Identity and assigning it to multiple Virtual Machines and Azure App Services.

### **System-Assigned vs User-Assigned**

| Feature    | System-Assigned                  | User-Assigned                    |
| ---------- | -------------------------------- | -------------------------------- |
| Creation   | Enabled on Azure resource        | Created separately               |
| Lifecycle  | Tied to resource                 | Independent                      |
| Sharing    | One resource identity            | Can be shared across resources   |
| Management | Simple                           | More reusable                    |
| Deletion   | Deleted with associated resource | Remains until explicitly deleted |
| Use case   | Single workload                  | Multiple workloads               |

### **Managed Identity Architecture**

[Best practice recommendations for managed system identities - Managed identities for Azure resources | Microsoft Learn](https://images.openai.com/static-rsc-4/ZXCB9Pw6tWp1ZS4n7E18SSSPOSCXb7j06KAz4j7x19tO7nFe0RDSvqoANoAduznwcxe3qUZ1FeMBcD1_MJS6YRBj5vNopbdsMbqCEZo-zkRC-RTKfBZknm-BuC9AVN28gCh_EYtJsC3KgLBILDzyM-rDIe62dG9omRUNaUGEL7o?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/managed-identity-best-practice-recommendations?utm_source=chatgpt.com)

### **Real-time DevOps example**

Suppose an application is running on an Azure Virtual Machine and needs to retrieve database credentials from Azure Key Vault.

Without Managed Identity:

1. Create a Service Principal.
2. Generate a client secret.
3. Store the secret somewhere securely.
4. Configure the application to authenticate using the credentials.
5. Rotate the secret periodically.

With Managed Identity:

1. Enable Managed Identity on the Virtual Machine.
2. Grant the identity the required Key Vault permissions.
3. Configure the application to request a token.
4. The application accesses Key Vault without managing a client secret.

### **Enable System-Assigned Managed Identity using CLI**

```
az vm identity assign \
  --resource-group rg-dev \
  --name my-vm
```

### **Get Managed Identity details**

```
az vm show \
  --resource-group rg-dev \
  --name my-vm \
  --query identity
```

### **Assign permissions to Managed Identity**

For example, assign Storage Blob Data Contributor:

```
az role assignment create \
  --assignee <managed-identity-principal-id> \
  --role "Storage Blob Data Contributor" \
  --scope <storage-account-resource-id>
```

### **Interview Questions**

**Q1. What is Managed Identity in Azure?**

Managed Identity is an identity management feature that allows Azure resources to authenticate to other Azure services without managing credentials manually.

**Q2. What are the two types of Managed Identity?**

System-Assigned and User-Assigned Managed Identity.

**Q3. What is the difference between Managed Identity and Service Principal?**

A Service Principal is an application identity that may require a client secret or certificate, or can use federated authentication. Managed Identity is an Azure-managed identity whose credentials are automatically handled by the platform.

**Q4. Can we use Managed Identity to access Azure Key Vault?**

Yes. We enable Managed Identity on the Azure resource and grant it the required Key Vault data-plane permissions.

**Q5. When would you use User-Assigned Managed Identity?**

When multiple Azure resources need to share the same identity, or when the identity lifecycle must be independent of the resources using it.

**Q6. Is Managed Identity completely passwordless?**

For supported Azure authentication scenarios, the workload obtains tokens without handling a password or client secret. The platform manages the underlying credentials.

## **5. Role-Based Access Control (RBAC)**

### **What is Azure RBAC?**

Azure Role-Based Access Control (RBAC) is an authorization system used to manage who can access Azure resources and what actions they can perform.

It follows the principle of Least Privilege.

This means users should receive only the permissions necessary to perform their assigned responsibilities.

### **Why do we use RBAC?**

- Control access to Azure resources.
- Assign permissions to users and groups.
- Manage application permissions.
- Secure production environments.
- Prevent unauthorized modifications.
- Implement least-privilege access.

### **Main components of Azure RBAC**

Azure RBAC uses three important components:

**1. Security Principal**

The identity receiving permissions.

Examples:

- User.
- Group.
- Service Principal.
- Managed Identity.

**2. Role Definition**

Defines what actions an identity can perform.

Examples:

- Reader.
- Contributor.
- Owner.

**3. Scope**

Defines where the permissions apply.

Examples:

- Management Group.
- Subscription.
- Resource Group.
- Individual Resource.

### **RBAC Architecture**

[Enable Azure role based access control RBAC - KodeKloud](https://images.openai.com/static-rsc-4/GuRmGFg7IUr9R9hfVI90qUgvCcyFnDqyybYCQ5q9UY34v51T4wkZFhNKmKC84wIoHTj_S9pk1_SMkFt47WNoEa3kAwJTDn57MHJo7CkUH0Frg0lK1SIavA_5cPyWea6q17W1HOWRw53jVU0NhyjwUXekFQrfvv27dhkXzASsbRo?purpose=inline)

[notes.kodekloud.com](https://notes.kodekloud.com/docs/Microsoft-Azure-Security-Technologies-AZ-500/Enterprise-Governance/Enable-Azure-role-based-access-control-RBAC/page?utm_source=chatgpt.com)

### **Example**

Suppose a company has three employees:

| User          | Role        | Permission                                     |
| ------------- | ----------- | ---------------------------------------------- |
| Developer     | Contributor | Manage resources                               |
| Auditor       | Reader      | View resources                                 |
| Administrator | Owner       | Full resource management and access delegation |

Instead of giving every employee full access, the administrator assigns roles according to responsibilities.

### **Azure RBAC scope hierarchy**

1. Management Group.
2. Subscription.
3. Resource Group.
4. Individual Resource.

Permissions assigned at a higher scope are generally inherited by child scopes, unless inheritance or applicable conditions change the effective permissions.

### **Assign RBAC using Azure CLI**

Assign Reader role:

```
az role assignment create \
  --assignee user@example.com \
  --role Reader \
  --resource-group rg-dev
```

Assign Contributor role:

```
az role assignment create \
  --assignee user@example.com \
  --role Contributor \
  --resource-group rg-dev
```

List role assignments:

```
az role assignment list \
  --resource-group rg-dev \
  -o table
```

Remove role assignment:

```
az role assignment delete \
  --assignee user@example.com \
  --role Reader \
  --resource-group rg-dev
```

### **RBAC vs Authentication**

| Authentication                    | Authorization                                              |
| --------------------------------- | ---------------------------------------------------------- |
| Verifies identity                 | Determines permissions                                     |
| Answers: Who are you?             | Answers: What can you do?                                  |
| Example: Login with MFA           | Example: Assign Contributor                                |
| Handled through identity services | Controlled through RBAC and other authorization mechanisms |

### **Real-time DevOps example**

Suppose an Azure DevOps pipeline deploys applications to Azure.

The pipeline uses a Service Principal or workload identity federation.

The administrator assigns the Contributor role to the pipeline identity at the required Resource Group scope.

Now the pipeline can manage supported resources within that scope without having unrestricted access to the entire subscription.

### **Interview Questions**

**Q1. What is Azure RBAC?**

Azure RBAC is an authorization mechanism that allows administrators to assign permissions to users, groups, Service Principals, and Managed Identities at different Azure scopes.

**Q2. What are the three main components of RBAC?**

- Security Principal.
- Role Definition.
- Scope.

**Q3. What are the different RBAC scopes?**

Management Group, Subscription, Resource Group, and individual Resource.

**Q4. What is the principle of least privilege?**

It means providing an identity only the minimum permissions required to perform its job.

**Q5. Can we assign RBAC permissions to a group?**

Yes. Assigning permissions to groups is a recommended approach for simplified access management.

## **6. Built-in and Custom Roles**

Azure RBAC provides built-in roles and supports custom roles to control permissions.

### **6.1 Built-in Roles**

Built-in roles are predefined roles provided by Microsoft.

Important examples:

**1. Owner**

- Full access to manage resources.
- Can assign Azure RBAC roles.
- Can manage access permissions.

**2. Contributor**

- Can create resources.
- Can update resources.
- Can delete resources.
- Cannot assign Azure RBAC roles through its permissions alone.

**3. Reader**

- Can view resources.
- Cannot modify resources.
- Cannot create or delete resources.

**4. User Access Administrator**

- Can manage user access to Azure resources.
- Can assign roles within its permitted scope.

**5. Virtual Machine Contributor**

- Can manage virtual machines.
- Can perform supported VM management operations.
- Does not automatically grant unrestricted access to all resources.

**6. Storage Account Contributor**

- Can manage storage accounts.
- Does not automatically grant access to read or write blob data.

**7. Storage Blob Data Contributor**

- Can read, write, and delete blob data.
- Is a data-plane role.

### **Important comparison**

| Role                      | View                         | Create/Update     | Delete            | Assign RBAC                  |
| ------------------------- | ---------------------------- | ----------------- | ----------------- | ---------------------------- |
| Owner                     | Yes                          | Yes               | Yes               | Yes                          |
| Contributor               | Yes                          | Yes               | Yes               | No                           |
| Reader                    | Yes                          | No                | No                | No                           |
| User Access Administrator | Depends on other permissions | Access management | Access management | Yes, within authorized scope |

### **Important interview concept: Control Plane vs Data Plane**

Azure permissions can control two different types of operations.

**Control Plane**

Controls management of Azure resources.

Examples:

- Create Storage Account.
- Delete Virtual Machine.
- Configure networking.
- Change resource settings.

**Data Plane**

Controls access to the data stored inside Azure services.

Examples:

- Read Blob data.
- Upload files.
- Download files.
- Delete stored objects.

Example:

A user with Storage Account Contributor may manage the storage account but may not automatically have permission to read blob contents.

For blob data access, the user may need a role such as Storage Blob Data Reader or Storage Blob Data Contributor.

### **6.2 Custom Roles**

Custom roles are roles created by administrators to provide specific permissions that do not exactly match built-in roles.

### **Why use Custom Roles?**

Suppose a developer needs:

- Permission to start Virtual Machines.
- Permission to restart Virtual Machines.
- Permission to view Virtual Machines.
- No permission to delete Virtual Machines.

The built-in roles might provide more access than required.

We can create a custom role with the specific allowed actions.

### **Example Custom Role JSON**

```
{
  "Name": "VM Operator Custom Role",
  "Description": "Can view, start and restart virtual machines",
  "IsCustom": true,
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/restart/action"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/subscriptions/<subscription-id>"
  ]
}
```

This example grants the listed VM operations but does not grant VM deletion.

### **Create Custom Role**

```
az role definition create \
  --role-definition custom-role.json
```

### **List available roles**

```
az role definition list \
  --output table
```

### **Built-in Roles vs Custom Roles**

| Built-in Roles          | Custom Roles                     |
| ----------------------- | -------------------------------- |
| Predefined by Microsoft | Created by administrators        |
| Ready to use            | Require configuration            |
| Standard permissions    | Specific permissions             |
| Easier to manage        | More flexible                    |
| Example: Reader         | Example: VM Operator Custom Role |

### **Interview Questions**

**Q1. What is the difference between Owner, Contributor, and Reader?**

Owner has full resource management and access delegation permissions. Contributor can manage resources but cannot assign RBAC roles through its standard permissions. Reader can only view resources.

**Q2. Can a Contributor assign permissions to other users?**

No, not through the standard Contributor role. It does not include the required role-assignment permissions.

**Q3. What is a Custom Role?**

A Custom Role is an administrator-defined Azure RBAC role that contains specific permissions based on organizational requirements.

**Q4. What is the difference between Storage Account Contributor and Storage Blob Data Contributor?**

Storage Account Contributor manages the storage account's configuration, while Storage Blob Data Contributor manages blob data such as reading, uploading, and deleting blobs.

**Q5. When should we create a Custom Role?**

When built-in roles provide excessive permissions or do not meet specific access requirements.

## **7. Conditional Access**

### **What is Conditional Access?**

Conditional Access is a Microsoft Entra ID security feature that evaluates different conditions before allowing users to access applications and resources.

It follows the principle of Zero Trust.

The basic principle is:

**Never trust automatically. Always verify access based on available signals and policies.**

### **Why do we use Conditional Access?**

- Improve organizational security.
- Restrict access from risky locations.
- Enforce MFA.
- Control access based on device compliance.
- Block suspicious login attempts.
- Protect sensitive applications.

### **Important conditions**

Conditional Access policies can consider:

1. User identity.
2. Group membership.
3. Application being accessed.
4. User location.
5. Device platform.
6. Device compliance.
7. Sign-in risk.
8. User risk.
9. Client application type.

### **Common Conditional Access actions**

- Require MFA.
- Block access.
- Require a compliant device.
- Require an approved authentication strength.
- Require a specific authentication context.

### **Real-time example**

Suppose employees access company resources from different locations.

The security administrator configures a policy:

- Employees accessing company applications from trusted devices can proceed under normal access requirements.
- Employees accessing sensitive applications must complete MFA.
- High-risk sign-ins may be blocked or require additional controls.

### **Conditional Access flow**

[Microsoft Entra ID Governance: Best Practices for Secure Identity Management](https://images.openai.com/static-rsc-4/HxGwz_UfMn6Yu507TVWsjLkD-kLEwq3BneULh-35XTzaCBodsKlpuGTd0Dd7ULBagImC8sec5bZgNV8mIq2wQDaCAUQA0lP8_v97RN3ZuIW1tGD8-0JmHX3yIuXnephm12kTK3ELvX_j7dXHieV4H5z33dZTsIxGDpxX5eD1w-o?purpose=inline)

[cayosoft.com](https://www.cayosoft.com/microsoft-entra/microsoft-entra-id-governance/?utm_source=chatgpt.com)

### **Interview Questions**

**Q1. What is Conditional Access?**

Conditional Access is a Microsoft Entra ID security feature that evaluates signals such as user identity, device, location, and risk before granting access to applications.

**Q2. What is the difference between MFA and Conditional Access?**

MFA adds additional authentication verification. Conditional Access evaluates access conditions and can require MFA or apply other controls based on those conditions.

**Q3. Can Conditional Access block access from a particular location?**

Yes. Administrators can configure location-based policies to block or restrict access from specified locations.

**Q4. What is Zero Trust?**

Zero Trust is a security model based on continuously verifying access rather than automatically trusting users or devices based on their network location.

## **8. Multi-Factor Authentication (MFA)**

### **What is MFA?**

Multi-Factor Authentication is a security mechanism that requires users to provide more than one type of verification during authentication.

It provides an additional security layer beyond a username and password.

### **Authentication factors**

There are three main authentication factor categories:

**1. Something You Know**

- Password.
- PIN.
- Security answer.

**2. Something You Have**

- Mobile phone.
- Hardware security key.
- Authenticator application.

**3. Something You Are**

- Fingerprint.
- Facial recognition.
- Biometric verification.

### **MFA examples**

- Password + Microsoft Authenticator notification.
- Password + Hardware security key.
- Password + Supported biometric verification.

### **How MFA works**

1. User enters username.
2. User enters password.
3. Microsoft Entra ID validates credentials.
4. MFA requirement is evaluated.
5. User completes the additional verification.
6. Authentication succeeds if all required checks pass.

[Important Changes to USF Security](https://images.openai.com/static-rsc-4/M-H5Pl-grUyHHOGOo9Zp9ys_tORyYhcV3srp8nqViSc96ijEmtwMODiVIA1TcvwpZBlUxRZYMKIEutVse2MeaBCUno8UMRjzDbTpt6BOWBtx3mJoXiURWR755YWKtZuSho1E6Zo9shFHut8y-hakxJunhHMubiX2YOVb4_V8Eh0?purpose=inline)

[usf.edu](https://www.usf.edu/it-updates/2023/mfa-number-matching.aspx?utm_source=chatgpt.com)

### **Why is MFA important for DevOps engineers?**

DevOps engineers often have access to:

- Production environments.
- Azure subscriptions.
- Kubernetes clusters.
- CI/CD pipelines.
- Infrastructure configurations.
- Sensitive application resources.

MFA helps reduce the risk of unauthorized account access.

### **MFA vs Single Sign-On**

| MFA                                      | SSO                                                                     |
| ---------------------------------------- | ----------------------------------------------------------------------- |
| Requires additional verification factors | Allows access to multiple applications using one authentication session |
| Improves authentication security         | Improves access convenience                                             |
| Example: Password + Authenticator        | Example: Login once and access Azure Portal and Microsoft 365           |

### **Interview Questions**

**Q1. What is MFA?**

MFA is an authentication security mechanism that requires two or more verification factors to confirm a user's identity.

**Q2. Why is MFA important?**

It adds another security layer and helps protect accounts even when passwords are compromised.

**Q3. What is the difference between MFA and SSO?**

MFA strengthens authentication using multiple verification factors, whereas SSO allows users to access multiple applications through a shared authentication session.

**Q4. Can MFA be enforced for all users?**

Yes. Organizations can enforce MFA through Conditional Access policies or other supported Microsoft Entra authentication controls, subject to licensing and configuration.

## **9. Azure AD Authentication (Microsoft Entra Authentication)**

### **What is Azure AD Authentication?**

Microsoft Entra authentication is the process of verifying the identity of a user, application, or workload before allowing it to access an application or resource.

Microsoft Entra ID supports modern authentication protocols such as:

1. OAuth 2.0.
2. OpenID Connect (OIDC).
3. SAML 2.0.
4. WS-Federation.

### **Important Authentication Protocols**

**1. OAuth 2.0**

OAuth 2.0 is an authorization framework that allows applications to obtain access tokens to access protected resources.

Example:

A CI/CD pipeline obtains an access token to deploy resources to Azure.

**2. OpenID Connect (OIDC)**

OIDC is an identity authentication layer built on top of OAuth 2.0.

It allows applications to verify the identity of users and obtain identity information.

Example:

A user logs into an application using their Microsoft work account.

**3. SAML 2.0**

SAML is an XML-based authentication and identity federation protocol commonly used for enterprise Single Sign-On.

Example:

An employee logs into a third-party enterprise application using their company credentials.

### **Authentication Flow**

[Quickstart: Sign in and get an access token in a React SPA using the auth code flow | by Ariya Kluankloi | Medium](https://images.openai.com/static-rsc-4/VW-Bn9-OD8Bn3ElKpIPskd20KaAb-Rn0hfySQbf3VIfe4uiXqZ4K2gdA3jK_oRKqwfoQqYRXycwSmJG3aWlWV5kWLU-5EgO-3WhQ0e6yJcqCSHKMREc8IChDGCSQJRRIb5l1QS6QPtKuCSRLyNnn80WXm9tKya8f6om3WaOgRKM?purpose=inline)

[medium.com](https://medium.com/%40ariyakluankloi/quickstart-sign-in-and-get-an-access-token-in-a-react-spa-using-the-auth-code-flow-f02be33b9708?utm_source=chatgpt.com)

Typical application authentication flow:

1. User opens an application.
2. Application redirects the user to Microsoft Entra ID.
3. User authenticates.
4. Microsoft Entra ID evaluates applicable authentication and access policies.
5. An authorization response is returned.
6. The application obtains the required tokens.
7. The application validates the token and provides access according to its authorization rules.

### **Important Tokens**

**Access Token**

Used to access a protected API or resource.

**ID Token**

Contains information about the authenticated user and is used by the application for authentication.

**Refresh Token**

Used to obtain new tokens without requiring the user to authenticate again, subject to applicable policies and token restrictions.

### **Azure Authentication vs Authorization**

| Authentication          | Authorization                            |
| ----------------------- | ---------------------------------------- |
| Verifies identity       | Determines access permissions            |
| Who are you?            | What can you access?                     |
| Username, password, MFA | RBAC roles and application permissions   |
| Microsoft Entra ID      | Azure RBAC and application authorization |

### **Real-time DevOps example**

Suppose an Azure DevOps pipeline needs to deploy infrastructure.

1. The pipeline authenticates using a configured service connection.
2. Microsoft Entra ID validates the workload identity.
3. An access token is issued.
4. The pipeline uses the token to call Azure APIs.
5. Azure checks the identity's RBAC permissions.
6. Deployment proceeds if the requested operations are authorized.

### **Interview Questions**

**Q1. What is Azure AD Authentication?**

Microsoft Entra authentication verifies the identity of users and applications before allowing them to access protected applications and resources.

**Q2. What is OAuth 2.0?**

OAuth 2.0 is an authorization framework that allows applications to obtain access tokens to access protected resources.

**Q3. What is OpenID Connect?**

OpenID Connect is an authentication protocol built on OAuth 2.0 that allows applications to verify user identities.

**Q4. What is the difference between an Access Token and an ID Token?**

An Access Token is used to access protected APIs, whereas an ID Token contains identity information about the authenticated user.

**Q5. What is SAML?**

SAML is an XML-based protocol used for exchanging authentication and authorization-related information between identity providers and applications, commonly for enterprise SSO.

## **10. Application Registration**

### **What is Application Registration?**

Application Registration is a feature in Microsoft Entra ID used to register applications that need to authenticate users or access protected APIs.

It establishes an application's identity and defines how it integrates with Microsoft Entra ID.

When an application is registered, Microsoft Entra ID creates an Application Object.

A corresponding Service Principal represents that application within a tenant when the application is provisioned for use there.

### **Why do we use Application Registration?**

- Enable application authentication.
- Configure Single Sign-On.
- Integrate applications with Microsoft Entra ID.
- Configure API permissions.
- Generate client IDs.
- Configure redirect URIs.
- Configure client credentials.
- Enable workload authentication.

### **Important Application Registration Components**

**1. Application (Client) ID**

A unique identifier assigned to the application registration.

**2. Directory (Tenant) ID**

Identifies the Microsoft Entra ID tenant.

**3. Object ID**

Identifies the application object within its home tenant.

**4. Client Secret**

A credential used by confidential applications to authenticate.

**5. Certificates**

Can be used instead of client secrets for application authentication.

**6. Redirect URI**

The endpoint to which Microsoft Entra ID sends the authentication response.

**7. API Permissions**

Define which APIs and permissions the application requests.

### **How to Register an Application**

1. Open Microsoft Entra Admin Center.
2. Navigate to App registrations.
3. Select New registration.
4. Enter the application name.
5. Select the supported account types.
6. Configure Redirect URI if required.
7. Click Register.
8. Copy the Application (Client) ID.
9. Copy the Directory (Tenant) ID.
10. Configure API permissions and credentials as required.

[Call an ASP.NET Core web API with cURL - Microsoft identity platform | Microsoft Learn](https://images.openai.com/static-rsc-4/pmyX-10rtF_Uhfks2tz9EDO5HKxMIaXR1JMpwwna3FakYGsIOq26q3Ab_qElFK2p-8dkDM7ykbF9mRwfSPpuw-3OKgLAgczsNYBaGwTbbOn2TsobGijDqrisNfYyrdF0rPXCs4VYaNYwJK_77-PJw4bebnBZcsUFS7jpU19YMaU?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/entra/identity-platform/howto-call-a-web-api-with-curl?utm_source=chatgpt.com)

### **Application Registration vs Enterprise Application**

This is a frequently asked interview question.

| Application Registration                  | Enterprise Application                          |
| ----------------------------------------- | ----------------------------------------------- |
| Represents the application definition     | Represents the application instance in a tenant |
| Creates Application Object                | Manages Service Principal                       |
| Defines redirect URIs and API permissions | Manages tenant-specific access and assignments  |
| Defines application configuration         | Controls application access within the tenant   |

### **Application Object vs Service Principal**

| Application Object                                 | Service Principal                                   |
| -------------------------------------------------- | --------------------------------------------------- |
| Application definition                             | Local application identity in a tenant              |
| Created through app registration                   | Created when application is provisioned in a tenant |
| Defines configuration                              | Used for tenant-specific access                     |
| Generally resides in the application's home tenant | Exists in each tenant where the application is used |

### **Real-time DevOps example**

Suppose a pipeline needs to deploy infrastructure using Terraform.

The administrator can register an application in Microsoft Entra ID and create a Service Principal.

Then:

1. Configure authentication.
2. Assign required Azure RBAC permissions.
3. Create an Azure DevOps service connection.
4. Configure the pipeline to use that connection.
5. Execute Terraform deployment.

For new implementations, workload identity federation is preferable to long-lived client secrets when supported.

### **Interview Questions**

**Q1. What is Application Registration in Azure?**

Application Registration allows an application to establish its identity in Microsoft Entra ID and configure authentication, API permissions, redirect URIs, and credentials.

**Q2. What is Client ID?**

Client ID is a unique identifier assigned to an application registration.

**Q3. What is the difference between Application Registration and Service Principal?**

Application Registration creates the application definition, while the Service Principal represents the application's identity in a specific tenant.

**Q4. What is Redirect URI?**

A Redirect URI is the endpoint where Microsoft Entra ID sends the authentication response after a user completes the authentication process.

**Q5. Can we use Application Registration for CI/CD authentication?**

Yes. An application registration and its Service Principal can be used for CI/CD authentication through supported credentials or workload identity federation.

## **11. Access Reviews**

### **What are Access Reviews?**

Access Reviews are a Microsoft Entra ID Identity Governance feature that allows administrators to periodically review and verify whether users, groups, and applications still require access to organizational resources.

It helps organizations remove unnecessary permissions and maintain security.

### **Why do we use Access Reviews?**

- Identify unnecessary access.
- Remove inactive users.
- Review guest user permissions.
- Review group memberships.
- Maintain compliance.
- Implement least-privilege access.
- Reduce security risks.

### **How Access Reviews Work**

1. Administrator creates an Access Review.
2. Selects users, groups, applications, or access to review.
3. Configures the review period.
4. Assigns reviewers.
5. Reviewers examine access permissions.
6. Reviewers approve or deny continued access.
7. Results are applied according to the review configuration.

[Überprüfen des Zugriffs für Gruppen oder Anwendungen mit Zugriffsüberprüfungen - Microsoft Entra ID Governance | Microsoft Learn](https://images.openai.com/static-rsc-4/9eE2z1ElJZRD-lbtV38YkuSZ5JC3YgdwCbDRvQf-fVkUO95x7PDo0W5N8hB8H5ozPSx8J6DepabPZhSbhEz3EAyLaESO-HjqEWmyp1lC8aNyHeDa9DoaRzSBsfHOCoySOVgswPJwM0CAIa7QfglC1dVEULxJDYZ8zR4HXdcU9fY?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/de-de/entra/id-governance/perform-access-review?utm_source=chatgpt.com)

### **Real-time DevOps example**

Suppose an organization has 50 developers with access to a production subscription.

Some developers have moved to other projects but still retain production permissions.

As an administrator:

1. Create an Access Review.
2. Select the production access group.
3. Assign the team manager as reviewer.
4. Review group membership.
5. Remove users who no longer require access.

This reduces unnecessary access to production infrastructure.

### **Access Reviews vs RBAC**

| Access Reviews                | RBAC                                      |
| ----------------------------- | ----------------------------------------- |
| Reviews existing access       | Assigns and controls resource permissions |
| Focuses on access governance  | Focuses on authorization                  |
| Identifies unnecessary access | Defines allowed actions                   |
| Helps remove outdated access  | Grants appropriate permissions            |

### **Interview Questions**

**Q1. What are Access Reviews in Azure?**

Access Reviews are an identity governance feature used to periodically review user, group, and application access to ensure permissions remain appropriate.

**Q2. Why are Access Reviews important?**

They help remove unnecessary access, improve security, maintain compliance, and enforce least privilege.

**Q3. Who can perform Access Reviews?**

Depending on the review configuration and permissions, reviewers can include designated users, group owners, application owners, or administrators.

**Q4. What happens when a reviewer denies access?**

The review outcome can be applied to remove the reviewed access, depending on the review configuration and applicable permissions.

## **12. Privileged Identity Management (PIM)**

### **What is Privileged Identity Management?**

Microsoft Entra Privileged Identity Management (PIM) is an identity governance feature that helps organizations manage, control, and monitor privileged access.

It provides Just-In-Time (JIT) access to sensitive roles instead of granting permanent administrative permissions.

### **Why do we use PIM?**

- Reduce permanent administrator access.
- Implement Just-In-Time access.
- Require approval for privileged roles.
- Enforce MFA for role activation.
- Monitor privileged activities.
- Reduce security risks.
- Maintain audit records.

### **Important PIM Concepts**

**1. Eligible Assignment**

A user is eligible to activate a role when required.

The user does not have active permissions simply because they are eligible.

**2. Active Assignment**

The user currently has the assigned role's permissions.

**3. Just-In-Time Access**

Privileged access is activated only when required, typically for a limited period.

**4. Approval Workflow**

Administrators can configure approval requirements before a privileged role becomes active.

**5. Activation Duration**

An administrator can configure how long an activated role remains active, within applicable limits.

### **How PIM Works**

[Microsoft Entra ID Privileged Identity Management (PIM) Configuration,  – ITCloudAcademy](https://images.openai.com/static-rsc-4/_y32f25FDKLN9RYBWIB_U66LtoRvuqHPXJmsaCQ7G9C-g1WD7vKc4KHrNiA4bmPmOP_M7UQzxjN-kCNG9BNAae1S9Eo9BZAXqJUGME2t5ntCYXFub3ZN4K3okgGdSyMv0doP-3t_kWHTRdjxoh5GUI_5qGVVbAOzGFEhJRaWuN4?purpose=inline)

[itcloudacademy.net](https://www.itcloudacademy.net/blogs/technical-articles/entra-id-privileged-identity-management-pim-guide?utm_source=chatgpt.com)

Example:

A DevOps engineer needs temporary access to the production subscription.

Without PIM:

- The administrator assigns permanent Owner permissions.
- The engineer retains privileged access even when it is not required.

With PIM:

1. Administrator makes the engineer eligible for an appropriate role.
2. Engineer requests activation.
3. Engineer provides a business justification.
4. MFA and approval requirements are evaluated.
5. The role becomes active for the configured duration.
6. Access expires automatically.

### **Important PIM features**

| Feature             | Purpose                                        |
| ------------------- | ---------------------------------------------- |
| Eligible Assignment | Allows users to activate a role when required  |
| Active Assignment   | Grants currently active permissions            |
| Just-In-Time Access | Temporary privileged access                    |
| MFA                 | Additional authentication security             |
| Approval            | Requires authorization before activation       |
| Audit History       | Tracks privileged access activities            |
| Notifications       | Notifies relevant administrators and reviewers |

### **PIM for Azure Resources vs Entra Roles**

PIM supports different privileged access scenarios:

**PIM for Microsoft Entra Roles**

Manages privileged directory roles such as:

- Global Administrator.
- User Administrator.
- Security Administrator.
- Application Administrator.

**PIM for Azure Resources**

Manages privileged Azure RBAC roles such as:

- Owner.
- Contributor.
- User Access Administrator.

### **Real-time DevOps example**

Suppose a DevOps engineer needs to troubleshoot a production deployment issue.

The engineer does not have permanent Contributor or Owner access.

Instead:

1. The engineer is assigned an eligible Azure resource role.
2. The engineer requests temporary activation.
3. The engineer provides a justification.
4. The required approval is obtained.
5. The engineer performs troubleshooting.
6. The role expires after the configured duration.

This helps secure production environments.

### **Interview Questions**

**Q1. What is PIM in Azure?**

Privileged Identity Management is a Microsoft Entra identity governance feature that manages privileged access through temporary role activation, approval, MFA, and access monitoring.

**Q2. What is Just-In-Time access?**

Just-In-Time access means providing privileged permissions only when needed and for a limited period.

**Q3. What is the difference between Eligible and Active Assignment?**

Eligible means the user can activate a role when needed. Active means the user currently has the role's permissions.

**Q4. Why do we use PIM instead of permanent Owner access?**

PIM reduces the risk associated with permanent administrative permissions by providing temporary and controlled access.

**Q5. Can PIM manage Azure RBAC roles?**

Yes. PIM for Azure Resources can manage eligible and active assignments for supported Azure RBAC roles.

**Q6. What happens when a PIM activation expires?**

The temporary role activation ends and the user loses the permissions provided by that activation, unless another active assignment exists.

# **13. Important Practical Scenarios for Azure DevOps Interviews**

These are real-world scenarios that interviewers commonly ask when evaluating Azure IAM knowledge.

### **Scenario 1: Your Azure DevOps pipeline needs access to Azure resources. How would you provide access?**

**Answer:**

I would configure an Azure Resource Manager service connection using an appropriate authentication method, preferably Workload Identity Federation.

I would assign the required Azure RBAC permissions to the pipeline identity at the appropriate scope.

This allows the pipeline to deploy resources without using personal credentials or long-lived secrets.

### **Scenario 2: Your application running on an Azure VM needs to access Azure Key Vault. How would you configure it?**

**Answer:**

I would enable Managed Identity on the Virtual Machine and assign the required Key Vault permissions to that identity.

The application can then request an access token and retrieve authorized secrets from Key Vault without storing client secrets in its configuration.

### **Scenario 3: A developer needs access to production resources for only two hours. What would you use?**

**Answer:**

I would use Privileged Identity Management (PIM).

I would configure an eligible role assignment with the required activation controls, such as MFA, approval, and a limited activation duration.

### **Scenario 4: A developer can log in to Azure Portal but cannot create a Virtual Machine. What would you check?**

**Answer:**

I would verify:

1. Whether authentication is successful.
2. Whether the user has an appropriate RBAC role.
3. Whether the role is assigned at the correct scope.
4. Whether an Azure Policy is blocking VM creation.
5. Whether subscription quotas or resource restrictions are affecting deployment.

### **Scenario 5: An employee leaves the organization but still has access to Azure. What would you do?**

**Answer:**

I would disable the user's account, revoke relevant sessions, review group memberships, and remove unnecessary access assignments. I would also use Access Reviews to identify other outdated permissions.

### **Scenario 6: Your organization wants to prevent login from unauthorized locations. How would you implement it?**

**Answer:**

I would configure Microsoft Entra Conditional Access policies using named locations and appropriate access controls. Depending on the security requirements, I could block access or require additional authentication.

### **Scenario 7: Your company wants to avoid storing client secrets in CI/CD pipelines. What would you implement?**

**Answer:**

I would use Workload Identity Federation with an appropriate Service Principal or application identity.

This establishes trust between the CI/CD platform and Microsoft Entra ID and allows the pipeline to obtain access tokens without maintaining long-lived client secrets.

### **Scenario 8: A user has Contributor permissions but cannot read files inside an Azure Storage Account. Why?**

**Answer:**

Contributor is primarily a control-plane management role. It does not automatically grant access to blob data.

I would assign an appropriate data-plane role, such as Storage Blob Data Reader or Storage Blob Data Contributor, depending on the requirement.

### **Scenario 9: How would you secure production Azure resources?**

**Answer:**

I would implement:

- Microsoft Entra ID for identity management.
- MFA and Conditional Access.
- Azure RBAC with least privilege.
- PIM for temporary privileged access.
- Managed Identities for Azure workloads.
- Access Reviews for periodic permission verification.
- Azure Key Vault for secrets management.
- Audit logging and monitoring.

# **14. Important Azure IAM Differences – Interview Revision**

These comparisons are particularly important because interviewers frequently ask them.

| Comparison                              | Main Difference                                                                       |
| --------------------------------------- | ------------------------------------------------------------------------------------- |
| Entra ID vs Azure RBAC                  | Identity management vs resource authorization                                         |
| User vs Group                           | Individual identity vs collection of identities                                       |
| Service Principal vs Managed Identity   | Application identity with configurable credentials vs Azure-managed workload identity |
| System vs User-Assigned Identity        | Resource lifecycle vs independent lifecycle                                           |
| Authentication vs Authorization         | Verify identity vs determine permissions                                              |
| Owner vs Contributor                    | Both manage resources; Owner can also delegate access                                 |
| Reader vs Contributor                   | View-only vs resource management                                                      |
| Built-in vs Custom Roles                | Microsoft predefined vs administrator-defined                                         |
| MFA vs Conditional Access               | Additional verification vs conditional access decisions                               |
| OAuth vs OIDC                           | Authorization framework vs authentication layer built on OAuth                        |
| Application Object vs Service Principal | Application definition vs tenant-specific application identity                        |
| Access Reviews vs PIM                   | Periodic access verification vs privileged access management                          |
| Eligible vs Active                      | Can activate role vs currently has role                                               |
| Control Plane vs Data Plane             | Manage resources vs access resource data                                              |

# **15. Important Azure CLI Commands – IAM**

Practice these commands for practical interviews.

### **User management**

```
# List users
az ad user list -o table

# Show user
az ad user show --id user@example.com

# List groups
az ad group list -o table

# List group members
az ad group member list \
  --group "DevOps-Team" \
  -o table
```

### **Service Principal management**

```
# Create Service Principal
az ad sp create-for-rbac \
  --name "devops-sp"
```

```
# List Service Principals
az ad sp list -o table
```

### **RBAC management**

```
# List available roles
az role definition list -o table
```

```
# List role assignments
az role assignment list -o table
```

```
# Assign Reader role
az role assignment create \
  --assignee <principal-id> \
  --role Reader \
  --scope <resource-id>
```

```
# Check role assignments
az role assignment list \
  --assignee <principal-id> \
  -o table
```

### **Managed Identity**

```
# Enable Managed Identity on VM
az vm identity assign \
  --resource-group rg-dev \
  --name my-vm
```

```
# Check VM identity
az vm show \
  --resource-group rg-dev \
  --name my-vm \
  --query identity
```

Note: Some Entra ID CLI commands require appropriate Microsoft Graph permissions. Some identity governance capabilities also require specific Microsoft Entra licensing. Access to Azure resources and directory administration are separate permission boundaries.

# **16. Most Important Azure IAM Interview Questions**

Use this as a last-minute revision list.

| No. | Question                                | Key concept                               |
| --- | --------------------------------------- | ----------------------------------------- |
| 1   | What is Microsoft Entra ID?             | Cloud Identity Management                 |
| 2   | What is Azure AD's new name?            | Microsoft Entra ID                        |
| 3   | What is a Security Group?               | Group-based access                        |
| 4   | What is a Guest User?                   | External identity                         |
| 5   | What is a Service Principal?            | Application identity                      |
| 6   | What is Managed Identity?               | Credential-free workload authentication   |
| 7   | What are the types of Managed Identity? | System and User Assigned                  |
| 8   | What is Azure RBAC?                     | Resource authorization                    |
| 9   | What are RBAC components?               | Principal, Role, Scope                    |
| 10  | What is the Owner role?                 | Resource management and access delegation |
| 11  | What is Contributor?                    | Resource management                       |
| 12  | What is Reader?                         | View-only access                          |
| 13  | What is a Custom Role?                  | Custom permissions                        |
| 14  | What is Conditional Access?             | Context-based access control              |
| 15  | What is MFA?                            | Multiple authentication factors           |
| 16  | What is OAuth 2.0?                      | Authorization framework                   |
| 17  | What is OIDC?                           | Authentication protocol                   |
| 18  | What is SAML?                           | Enterprise authentication federation      |
| 19  | What is Application Registration?       | Application identity configuration        |
| 20  | What is Client ID?                      | Application identifier                    |
| 21  | What is Tenant ID?                      | Directory identifier                      |
| 22  | What is Redirect URI?                   | Authentication response endpoint          |
| 23  | What is Access Review?                  | Periodic access verification              |
| 24  | What is PIM?                            | Privileged Identity Management            |
| 25  | What is JIT access?                     | Temporary privileged access               |
| 26  | What is Eligible Assignment?            | Role can be activated                     |
| 27  | What is Active Assignment?              | Currently active role                     |
| 28  | What is Workload Identity Federation?   | Secretless workload authentication        |
| 29  | What is Least Privilege?                | Minimum required permissions              |
| 30  | What is Zero Trust?                     | Never trust, always verify                |

# **17. Hands-on Practical Learning Checklist**

**Azure IAM hands-on progress**

# **0%**

0 / 18 topics completed

Understand Microsoft Entra ID and tenant

Create users and security groups

Add users to groups

Register an application

Understand Application ID and Tenant ID

Create a Service Principal

Assign RBAC roles to a Service Principal

Enable System-Assigned Managed Identity on a VM

Create a User-Assigned Managed Identity

Access Azure resources using Managed Identity

Configure Reader and Contributor roles

Understand Custom RBAC roles

Configure Conditional Access and MFA in a test tenant

Understand OAuth 2.0 and OIDC authentication

Create an Access Review

Configure PIM eligible role assignments

Configure Workload Identity Federation for a CI/CD connection

Review sign-in logs and audit logs

Reset checklist

# **18. Official Microsoft Documentation**

Use these resources for practical learning and interview preparation.

1. [Microsoft Entra ID Documentation](https://learn.microsoft.com/en-us/entra/identity/?utm_source=chatgpt.com)
2. [Users and Groups](https://learn.microsoft.com/en-us/entra/identity/users/?utm_source=chatgpt.com)
3. [Managed Identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview?utm_source=chatgpt.com)
4. [Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview?utm_source=chatgpt.com)
5. [Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview?utm_source=chatgpt.com)
6. [Multi-Factor Authentication](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mfa-howitworks?utm_source=chatgpt.com)
7. [Application Objects and Service Principals](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals?utm_source=chatgpt.com)
8. [Access Reviews](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview?utm_source=chatgpt.com)
9. [Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure?utm_source=chatgpt.com)

## **19. My Recommended Learning Priority for Azure DevOps Interviews**

For an AWS DevOps Engineer preparing for Azure DevOps interviews, prioritize these concepts:

**Must know**

Highest priority

1. Microsoft Entra ID
2. Service Principals
3. Managed Identities
4. Azure RBAC
5. Built-in Roles
6. Application Registration
7. Workload Identity Federation

   **Important**
8. MFA and Conditional Access
9. OAuth 2.0 and OIDC
10. System-Assigned vs User-Assigned Identity
11. Control Plane vs Data Plane
12. PIM and Access Reviews

**A particularly important interview scenario to master:**

"How does an Azure DevOps pipeline securely authenticate to Azure and deploy resources without storing credentials?"

Your answer should cover:

1. Azure DevOps Service Connection.
2. Workload Identity Federation.
3. Microsoft Entra ID.
4. Service Principal / application identity.
5. Access Token.
6. Azure RBAC.
7. Terraform or Azure CLI deployment.

This connects almost every important IAM concept to actual DevOps work.

**Next topic in your Azure learning roadmap:** Azure Networking – Virtual Networks (VNet), Subnets, NSG, ASG, VNet Peering, VPN Gateway, ExpressRoute, Azure Load Balancer, Application Gateway, Azure DNS, Private Endpoints and Network Security.
