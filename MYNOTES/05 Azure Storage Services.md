
# 5. Azure Storage Services – Complete Interview Preparation Notes

Azure Storage Services provide scalable, secure, durable, and highly available storage solutions for applications, virtual machines, databases, backups, and enterprise workloads.

Azure Storage supports different types of data, including:

- Unstructured data such as images, videos, documents, and backups.
- File shares.
- Messages and queues.
- Structured NoSQL data.
- Virtual machine disks.

As an Azure DevOps Engineer, you should understand:

- How to create and configure Azure Storage Accounts.
- How to store files using Blob Storage.
- How to configure Azure Files and file shares.
- How to use Queue Storage for asynchronous communication.
- How to store NoSQL data using Table Storage.
- How to manage Azure Managed Disks.
- How to select appropriate storage tiers.
- How to configure storage redundancy.
- How to secure storage using Access Keys and SAS.
- How to manage storage using Azure Storage Explorer.
- How to configure Lifecycle Management.
- How to enable Soft Delete and Versioning.
- How to host static websites using Azure Storage.

---

# 1. Azure Storage Accounts

## What is an Azure Storage Account?

An Azure Storage Account is a top-level resource in Azure that provides access to different Azure Storage services.

It provides a unique namespace for storing data in Azure.

A Storage Account can support services such as:

- Blob Storage.
- Azure Files.
- Queue Storage.
- Table Storage.

It also provides features such as:

- Security.
- Encryption.
- Access control.
- Redundancy.
- Scalability.
- Monitoring.
- Data protection.

## Why do we use Azure Storage Accounts?

- To store application files.
- To store images and videos.
- To store backups.
- To store logs and monitoring data.
- To share files between applications and servers.
- To store infrastructure deployment artifacts.
- To support application data storage.
- To provide durable and scalable storage.

## Important Components of a Storage Account

### 1. Storage Account Name

Every Storage Account has a globally unique name.

Example:

`devopsstorage123`

Storage Account names generally:

- Must contain lowercase letters and numbers.
- Must be between 3 and 24 characters.
- Must be globally unique.

### 2. Resource Group

A Resource Group is a logical container used to manage Azure resources.

Example:

`DevOps-RG`

### 3. Region

The Azure region where the Storage Account is created.

Examples:

- Central India.
- East US.
- West Europe.

### 4. Performance Tier

Azure Storage supports different performance options.

Common options:

- Standard.
- Premium.

Standard storage generally uses cost-effective storage media, while Premium storage provides higher performance for supported workloads.

### 5. Redundancy

Redundancy determines how Azure maintains copies of stored data.

Examples:

- LRS.
- ZRS.
- GRS.
- GZRS.

### 6. Access Tier

Blob Storage supports different access tiers:

- Hot.
- Cool.
- Cold.
- Archive.

The available tiers depend on the storage account type and configuration.

## Types of Storage Accounts

### 1. Standard General-Purpose v2 (GPv2)

This is the recommended general-purpose Storage Account type for most Azure Storage workloads.

It supports:

- Blob Storage.
- Azure Files.
- Queue Storage.
- Table Storage.
- Different blob access tiers.

### 2. Premium Block Blob Accounts

Designed for high-performance block blob workloads.

### 3. Premium File Shares Accounts

Designed for high-performance Azure Files workloads.

### 4. Premium Page Blob Accounts

Designed for workloads requiring high-performance page blobs, including certain disk-related scenarios.

## Example: DevOps Storage Account

Suppose we have an Azure DevOps CI/CD pipeline.

We need storage for:

- Build artifacts.
- Application configuration files.
- Deployment packages.
- Backup files.
- Application logs.

We can create a Storage Account and use Blob Storage to store these files.

## Azure CLI Commands

### Login to Azure

```bash
az login
```

### Create Resource Group

```bash
az group create \
  --name DevOps-RG \
  --location centralindia
```

### Create Storage Account

```bash
az storage account create \
  --name devopsstorage123 \
  --resource-group DevOps-RG \
  --location centralindia \
  --sku Standard_LRS \
  --kind StorageV2
```

### List Storage Accounts

```bash
az storage account list \
  --resource-group DevOps-RG \
  --output table
```

### Show Storage Account Details

```bash
az storage account show \
  --name devopsstorage123 \
  --resource-group DevOps-RG
```

### Delete Storage Account

```bash
az storage account delete \
  --name devopsstorage123 \
  --resource-group DevOps-RG
```

## Important Interview Questions

**Q1. What is an Azure Storage Account?**

An Azure Storage Account is a top-level Azure resource that provides a namespace and access to services such as Blob Storage, Azure Files, Queue Storage, and Table Storage.

**Q2. What are the different Azure Storage services?**

The main services are:

- Blob Storage.
- Azure Files.
- Queue Storage.
- Table Storage.

**Q3. What is the recommended Storage Account type?**

Standard General-Purpose v2 is the recommended account type for most general-purpose storage workloads.

**Q4. What is the difference between Standard and Premium Storage?**

Standard Storage is designed for cost-effective general-purpose workloads, while Premium Storage provides higher performance for supported workloads.

**Q5. Is an Azure Storage Account globally unique?**

Yes. The Storage Account name must be globally unique across Azure.

---

# 2. Azure Blob Storage

## What is Azure Blob Storage?

Azure Blob Storage is an object storage service used to store large amounts of unstructured data.

Blob stands for Binary Large Object.

It is designed to store data such as:

- Images.
- Videos.
- Documents.
- Application logs.
- Backup files.
- JSON files.
- CSV files.
- ZIP files.
- Deployment packages.

## Why do we use Blob Storage?

- To store application files.
- To store backups.
- To store images and videos.
- To store CI/CD artifacts.
- To store logs.
- To host static websites.
- To share files through URLs or controlled access.

## Important Blob Storage Components

### 1. Storage Account

The top-level resource that provides access to Blob Storage.

### 2. Container

A container is a logical grouping of blobs.

Example:

- application-logs
- backups
- images
- deployment-artifacts

### 3. Blob

A blob is an individual object stored inside a container.

Examples:

- application.zip
- backup.tar.gz
- logo.png
- application.log

## Types of Blobs

### 1. Block Blobs

Block blobs are designed to store large amounts of unstructured data.

Use cases:

- Images.
- Videos.
- Documents.
- Backup files.
- Application packages.

They are commonly used for general object storage.

### 2. Append Blobs

Append blobs are optimized for append operations.

Use cases:

- Application logging.
- Log collection.
- Sequential data writing.

New data can be appended to the end of an append blob.

### 3. Page Blobs

Page blobs are optimized for random read and write operations.

They are used in certain scenarios involving Azure VM disks and other random-access workloads.

## Blob Storage Architecture

```text
Azure Storage Account
        |
        v
   Blob Service
        |
        v
    Container
        |
   -------------
   |     |     |
   v     v     v
 file1  file2  file3
 .zip   .log   .png
```

## Example: Store Application Logs

Suppose we have an application running on Azure VMs or AKS.

We need to store application logs for future analysis.

We can upload log files to Blob Storage.

Example container:

`application-logs`

Example files:

- app-2026-12-01.log
- app-2026-12-02.log
- app-2026-12-03.log

## Azure CLI Commands

### Create Blob Container

```bash
az storage container create \
  --name application-logs \
  --account-name devopsstorage123 \
  --auth-mode login
```

### Upload a File

```bash
az storage blob upload \
  --account-name devopsstorage123 \
  --container-name application-logs \
  --name application.log \
  --file application.log \
  --auth-mode login
```

### List Blobs

```bash
az storage blob list \
  --account-name devopsstorage123 \
  --container-name application-logs \
  --output table \
  --auth-mode login
```

### Download a Blob

```bash
az storage blob download \
  --account-name devopsstorage123 \
  --container-name application-logs \
  --name application.log \
  --file downloaded.log \
  --auth-mode login
```

### Delete a Blob

```bash
az storage blob delete \
  --account-name devopsstorage123 \
  --container-name application-logs \
  --name application.log \
  --auth-mode login
```

## Important Interview Questions

**Q1. What is Azure Blob Storage?**

Azure Blob Storage is an object storage service used to store unstructured data such as images, videos, documents, logs, and backups.

**Q2. What are the different types of blobs?**

The three types are:

- Block Blob.
- Append Blob.
- Page Blob.

**Q3. What is a container in Blob Storage?**

A container is a logical grouping of blobs inside a Storage Account.

**Q4. Can we store application logs in Blob Storage?**

Yes. Blob Storage is commonly used to store application logs, backups, and other unstructured files.

**Q5. What is the difference between Blob Storage and a file system?**

Blob Storage is object storage accessed through APIs and supported protocols. A traditional file system provides file and directory operations, including file-system semantics.

---

# 3. Azure Files

## What is Azure Files?

Azure Files is a fully managed file-sharing service in Azure.

It provides cloud-based file shares that can be accessed using supported protocols such as:

- SMB.
- NFS, for supported configurations.

It allows multiple virtual machines and applications to access shared files.

## Why do we use Azure Files?

- To share files between multiple VMs.
- To migrate on-premises file servers to Azure.
- To provide shared application storage.
- To store configuration files.
- To support enterprise file-sharing workloads.
- To provide persistent shared storage.

## Important Azure Files Concepts

### 1. File Share

A File Share is a logical storage location containing directories and files.

Example:

`devops-shared-files`

### 2. Directory

A directory is used to organize files.

Example:

- application-config
- deployment
- scripts
- logs

### 3. File

Individual files stored inside a file share.

### 4. Storage Account

The Storage Account provides the underlying Azure Files service.

## Supported Protocols

### SMB

Server Message Block is commonly used for Windows file sharing.

It is also supported by many Linux systems.

### NFS

Network File System is commonly used for Linux and Unix file-sharing workloads.

NFS support depends on the Azure Files account type and configuration.

## Example: Shared Storage for Multiple VMs

Suppose we have three application VMs.

- App-VM1.
- App-VM2.
- App-VM3.

All three VMs need access to the same configuration files.

We can create an Azure File Share and mount it on all three VMs using a supported protocol.

```text
           Azure File Share
                  |
        ---------------------
        |         |         |
        v         v         v
      VM1       VM2       VM3
        |         |         |
        ---------------------
```

## Azure Files vs Blob Storage

| Feature | Azure Files | Blob Storage |
|---|---|---|
| Storage Type | File Storage | Object Storage |
| Access | SMB/NFS and REST APIs | REST APIs and supported tools |
| Structure | Directories and files | Containers and blobs |
| Use Case | Shared file storage | Images, videos, logs, backups |
| Shared Access | File-share access | Object access |
| Common Scenario | Shared application files | Application artifacts |

## Azure CLI Commands

### Create File Share

```bash
az storage share create \
  --name devops-shared-files \
  --account-name devopsstorage123 \
  --auth-mode login
```

### List File Shares

```bash
az storage share list \
  --account-name devopsstorage123 \
  --output table \
  --auth-mode login
```

### Upload File

```bash
az storage file upload \
  --share-name devops-shared-files \
  --source application.conf \
  --path application.conf \
  --account-name devopsstorage123 \
  --auth-mode login
```

### List Files

```bash
az storage file list \
  --share-name devops-shared-files \
  --account-name devopsstorage123 \
  --output table \
  --auth-mode login
```

## Important Interview Questions

**Q1. What is Azure Files?**

Azure Files is a managed cloud file-sharing service that provides shared file storage using protocols such as SMB and NFS.

**Q2. What is the difference between Azure Files and Blob Storage?**

Azure Files provides shared file storage, while Blob Storage provides object storage for unstructured data.

**Q3. Can multiple VMs access the same Azure File Share?**

Yes. Multiple VMs can access the same file share when network connectivity, protocol support, and permissions are configured correctly.

**Q4. Which protocol is commonly used for Windows file sharing?**

SMB.

**Q5. Which protocol is commonly used for Linux file sharing?**

NFS is commonly used for Linux workloads where supported. SMB can also be used from Linux.

---

# 4. Azure Queue Storage

## What is Azure Queue Storage?

Azure Queue Storage is a messaging service used to store large numbers of messages that can be processed asynchronously.

It allows different application components to communicate without requiring them to execute at the same time.

## Why do we use Queue Storage?

- To implement asynchronous processing.
- To decouple application components.
- To process background jobs.
- To manage task queues.
- To improve application responsiveness.
- To handle temporary workload spikes.

## Important Queue Storage Components

### 1. Storage Account

Provides access to Queue Storage.

### 2. Queue

A queue is a logical collection of messages.

Example:

`order-processing-queue`

### 3. Message

A message contains information about a task or event.

Example:

```json
{
  "orderId": "ORD1001",
  "action": "ProcessOrder"
}
```

## How Does Queue Storage Work?

1. An application creates a message.
2. The message is added to a queue.
3. A worker application reads the message.
4. The worker processes the task.
5. The worker deletes the message after successful processing.

## Queue Storage Architecture

```text
       User Places Order
               |
               v
        Application API
               |
               v
       Azure Queue Storage
               |
               v
        Worker Application
               |
               v
         Process Order
               |
               v
        Delete Message
```

## Example: E-commerce Application

Suppose an e-commerce application receives 10,000 orders.

Instead of processing every order synchronously, the application places order messages into a queue.

Background workers process the messages.

This improves application responsiveness and helps handle traffic spikes.

## Important Queue Storage Concepts

### Message Visibility Timeout

When a worker retrieves a message, the message becomes temporarily invisible to other consumers.

This prevents multiple workers from processing the same message simultaneously during the visibility period.

If the worker does not delete the message before the visibility timeout expires, the message can become visible again.

### Message Time-to-Live (TTL)

Defines how long a message remains available before expiration.

### Poison Messages

A poison message is a message that repeatedly fails processing.

Applications should implement retry limits and an appropriate poison-message handling strategy.

## Queue Storage vs Azure Service Bus

| Feature | Queue Storage | Azure Service Bus |
|---|---|---|
| Purpose | Simple cloud messaging | Enterprise messaging |
| Complexity | Simple | Advanced |
| Message Sessions | Not natively supported | Supported |
| Topics and Subscriptions | No | Yes |
| Duplicate Detection | Not built in as a native broker feature | Supported in configured scenarios |
| Transactions | Limited capabilities | Advanced messaging transactions |
| Use Case | Simple background tasks | Complex enterprise messaging |

## Important Interview Questions

**Q1. What is Azure Queue Storage?**

Azure Queue Storage is a messaging service used to store messages for asynchronous communication between application components.

**Q2. Why do we use Queue Storage?**

We use it to decouple application components and process background tasks asynchronously.

**Q3. What is a visibility timeout?**

It is the period during which a retrieved message is hidden from other consumers while a worker processes it.

**Q4. What is a poison message?**

A poison message is a message that repeatedly fails processing and requires special handling.

**Q5. What is the difference between Queue Storage and Service Bus?**

Queue Storage provides simple queue-based messaging, while Service Bus provides advanced messaging features such as topics, subscriptions, sessions, and broker capabilities.

---

# 5. Azure Table Storage

## What is Azure Table Storage?

Azure Table Storage is a NoSQL key-value storage service used to store large amounts of structured, non-relational data.

It stores data in tables containing entities and properties.

It does not require a fixed relational database schema.

## Why do we use Table Storage?

- To store structured NoSQL data.
- To store application metadata.
- To store device information.
- To store user-related data.
- To store configuration records.
- To support applications requiring scalable key-value storage.

## Important Table Storage Components

### 1. Table

A table is a collection of entities.

Example:

`EmployeeDetails`

### 2. Entity

An entity represents an individual record.

Example:

An employee record.

### 3. Properties

Properties are key-value attributes associated with an entity.

Example:

- EmployeeId.
- EmployeeName.
- Department.
- Location.

### 4. PartitionKey

PartitionKey groups related entities and helps organize data for scalability.

### 5. RowKey

RowKey uniquely identifies an entity within a partition.

The combination of PartitionKey and RowKey uniquely identifies an entity in a table.

## Example

Suppose we store employee information.

| PartitionKey | RowKey | EmployeeName | Department |
|---|---|---|---|
| Pune | 1001 | Rahul | DevOps |
| Pune | 1002 | Amit | Cloud |
| Mumbai | 1003 | Priya | Testing |

Here:

- PartitionKey represents the location.
- RowKey represents the employee identifier.

## Azure Table Storage vs Azure SQL Database

| Feature | Table Storage | Azure SQL Database |
|---|---|---|
| Database Type | NoSQL | Relational SQL |
| Schema | Flexible | Structured schema |
| Query | Key-based and supported OData queries | SQL |
| Relationships | No traditional relational joins | Supports relationships |
| Use Case | Key-value records | Relational application data |

## Azure Table Storage vs Cosmos DB

| Feature | Azure Table Storage | Azure Cosmos DB |
|---|---|---|
| Purpose | Simple NoSQL key-value storage | Globally distributed database |
| Features | Basic table operations | Multiple APIs and advanced capabilities |
| Global Distribution | Limited compared with Cosmos DB | Designed for global distribution |
| Consistency | Service-specific table behavior | Multiple configurable consistency levels |
| Use Case | Simple structured records | Advanced globally distributed applications |

Azure Cosmos DB for Table provides a compatible table API with additional Cosmos DB capabilities. It is a separate offering from the standard Azure Table Storage service.

## Important Interview Questions

**Q1. What is Azure Table Storage?**

Azure Table Storage is a NoSQL key-value storage service used to store structured non-relational data.

**Q2. What is PartitionKey?**

PartitionKey groups entities into partitions and helps organize data for scalable access.

**Q3. What is RowKey?**

RowKey uniquely identifies an entity within a partition.

**Q4. Is Azure Table Storage relational?**

No. It is a NoSQL service and does not provide traditional relational database functionality.

---

# 6. Azure Managed Disks

## What are Azure Managed Disks?

Azure Managed Disks are block-level storage volumes managed by Azure and used with Azure Virtual Machines.

They provide persistent storage for VM operating systems and application data.

Azure manages the underlying storage infrastructure.

## Why do we use Managed Disks?

- To store VM operating systems.
- To store application data.
- To provide persistent storage.
- To support VM snapshots.
- To support disk encryption.
- To improve storage management.
- To support high-performance workloads.

## Types of Managed Disks

### 1. Standard HDD

Uses hard disk drive-based storage.

Use cases:

- Development environments.
- Testing.
- Less performance-sensitive workloads.

### 2. Standard SSD

Uses solid-state storage and provides better performance than Standard HDD.

Use cases:

- General-purpose development and production workloads.
- Web servers.
- Applications requiring moderate disk performance.

### 3. Premium SSD

Provides higher performance for workloads requiring low latency and higher IOPS.

Use cases:

- Production databases.
- Enterprise applications.
- High-performance application workloads.

### 4. Premium SSD v2

Provides configurable performance and capacity for supported workloads.

### 5. Ultra Disk

Designed for very high-performance workloads requiring low latency and high IOPS.

Use cases:

- High-performance databases.
- Mission-critical workloads.

Availability and supported features depend on VM size, region, and disk configuration.

## Types of VM Disks

### 1. OS Disk

Stores the operating system.

Example:

Ubuntu or Windows Server.

### 2. Data Disk

Stores application data, databases, and other files.

### 3. Temporary Disk

Provides temporary local storage for supported VM sizes.

Important: Temporary disk data is not persistent and should not be used for important application data.

## Managed Disks vs Unmanaged Disks

| Feature | Managed Disks | Unmanaged Disks |
|---|---|---|
| Management | Managed by Azure | Customer manages storage accounts and VHD placement |
| Storage Account | No manual storage-account management required | Requires storage accounts |
| Scalability | Simplified | More manual management |
| Reliability | Azure-managed capabilities | More customer responsibility |
| Recommendation | Recommended for modern deployments | Legacy approach |

## Managed Disks vs AWS EBS

| Feature | Azure Managed Disks | AWS EBS |
|---|---|---|
| Purpose | Block storage for Azure VMs | Block storage for EC2 |
| Integration | Azure VM | EC2 |
| Disk Types | HDD, SSD options | gp, io, st, sc families |
| Snapshots | Supported | Supported |
| Encryption | Supported | Supported |

## Azure CLI Commands

### List VM Disks

```bash
az disk list \
  --resource-group DevOps-RG \
  --output table
```

### Create Managed Disk

```bash
az disk create \
  --resource-group DevOps-RG \
  --name ApplicationDisk \
  --size-gb 128 \
  --sku StandardSSD_LRS
```

### Attach Disk to VM

```bash
az vm disk attach \
  --resource-group DevOps-RG \
  --vm-name Linux-VM \
  --name ApplicationDisk
```

### Detach Disk

```bash
az vm disk detach \
  --resource-group DevOps-RG \
  --vm-name Linux-VM \
  --name ApplicationDisk
```

## Important Interview Questions

**Q1. What are Azure Managed Disks?**

Azure Managed Disks are persistent block storage volumes used by Azure Virtual Machines.

**Q2. What are the different types of Managed Disks?**

Standard HDD, Standard SSD, Premium SSD, Premium SSD v2, and Ultra Disk.

**Q3. What is an OS Disk?**

An OS Disk stores the virtual machine's operating system.

**Q4. What is a Data Disk?**

A Data Disk provides additional persistent storage for application data and other workloads.

**Q5. What is a Temporary Disk?**

A Temporary Disk is local temporary storage associated with a VM. Its data may be lost during certain VM lifecycle events.

**Q6. What is the difference between Managed and Unmanaged Disks?**

Managed Disks are managed by Azure, whereas Unmanaged Disks require customers to manage the storage accounts containing the underlying VHD files.

---

# 7. Azure Storage Tiers

## What are Azure Storage Tiers?

Storage Tiers define the performance and cost characteristics of storage.

They help organizations optimize storage costs based on how frequently data is accessed.

Different Azure Storage services have different tiering models.

For Blob Storage, the main access tiers include:

- Hot.
- Cool.
- Cold.
- Archive.

Premium performance is a separate performance option, not another access tier in the same sense.

## Why do we use Storage Tiers?

- To reduce storage costs.
- To optimize application performance.
- To manage frequently accessed and rarely accessed data.
- To reduce long-term storage expenses.
- To implement data retention strategies.

## Important Factors

When selecting a storage tier, consider:

- Data access frequency.
- Data retrieval cost.
- Storage cost.
- Minimum storage duration.
- Data retrieval latency.
- Data retention requirements.

## Example

Suppose an organization stores application logs.

- Current logs: Hot tier.
- Older logs: Cool tier.
- Long-term logs: Archive tier.

This helps optimize storage expenses.

## Important Interview Questions

**Q1. What are Azure Storage Tiers?**

Storage tiers define different cost and access characteristics for stored data.

**Q2. Why do we use storage tiers?**

We use them to optimize storage cost based on how frequently data is accessed.

**Q3. Which tier is suitable for frequently accessed data?**

Hot tier.

---

# 8. Hot, Cool, Cold and Archive Tiers

## What is the Hot Tier?

The Hot Tier is designed for data that is accessed frequently.

Characteristics:

- Higher storage cost compared with less frequently accessed tiers.
- Lower access costs compared with cooler tiers.
- Suitable for frequently accessed data.

Use cases:

- Active application files.
- Current logs.
- Frequently accessed images.
- Application content.

## What is the Cool Tier?

The Cool Tier is designed for data that is accessed infrequently but still needs online availability.

Characteristics:

- Lower storage cost than Hot.
- Higher access costs than Hot.
- Minimum storage duration generally applies.

Use cases:

- Older application logs.
- Monthly reports.
- Infrequently accessed backups.

## What is the Cold Tier?

The Cold Tier is designed for data that is accessed very infrequently but still requires online availability.

Characteristics:

- Lower storage cost than Cool.
- Higher access costs than Hot and Cool.
- Minimum storage duration generally applies.

Use cases:

- Long-term operational records.
- Rarely accessed application data.
- Older reports that must remain online.

## What is the Archive Tier?

The Archive Tier is designed for rarely accessed long-term data.

Characteristics:

- Lowest storage cost among the common Blob access tiers.
- Data is offline while archived.
- Rehydration is required before normal access.
- Rehydration can take hours depending on the selected priority and operation.
- Higher retrieval and transaction costs may apply.
- Minimum storage duration generally applies.

Use cases:

- Long-term compliance records.
- Historical backups.
- Old application logs.
- Regulatory data retention.

## Hot vs Cool vs Cold vs Archive

| Feature | Hot | Cool | Cold | Archive |
|---|---|---|---|---|
| Access Frequency | Frequent | Infrequent | Very infrequent | Rare |
| Availability | Online | Online | Online | Offline |
| Storage Cost | Higher | Lower | Lower still | Lowest |
| Access Cost | Lower | Higher | Higher | Rehydration and retrieval costs |
| Retrieval | Immediate | Immediate | Immediate | Requires rehydration |
| Typical Use | Active files | Older files | Rarely accessed files | Long-term retention |

## Important Points

- Hot, Cool, and Cold are online access tiers.
- Archive is an offline tier.
- Archive data must be rehydrated before normal reading.
- Minimum storage duration and early-deletion charges may apply.
- Access tiers are primarily a Blob Storage concept.
- Not every storage account type supports every tier.

## Example: Application Log Retention

Suppose we need to retain logs for one year.

| Log Age | Storage Tier |
|---|---|
| 0–30 days | Hot |
| 31–90 days | Cool |
| 91–180 days | Cold |
| 181–365 days | Archive |

This is an example policy. The actual tier transitions should be designed based on access patterns, retention rules, and transaction costs.

## Important Interview Questions

**Q1. What is the difference between Hot and Cool tiers?**

Hot is designed for frequently accessed data, whereas Cool is designed for infrequently accessed data with lower storage costs and higher access costs.

**Q2. What is the Archive Tier?**

Archive is an offline storage tier for rarely accessed long-term data.

**Q3. Can we directly read data from the Archive Tier?**

No. We must rehydrate the archived blob before normal access.

**Q4. Which tier is best for application logs?**

It depends on the age and access frequency of the logs. Hot is suitable for recent logs, Cool or Cold for older logs, and Archive for long-term retention.

**Q5. What is rehydration?**

Rehydration is the process of moving an archived blob back to an online access tier so it can be accessed.

---

# 9. LRS, ZRS, GRS and GZRS

## What is Storage Redundancy?

Storage redundancy defines how Azure maintains copies of data to protect against hardware failures and other infrastructure outages.

It is an important part of Azure Storage availability and durability.

## 1. LRS – Locally Redundant Storage

LRS maintains multiple synchronous copies of data within a single physical datacenter in the primary region.

Characteristics:

- Data copies are maintained within one datacenter.
- Protects against certain hardware failures.
- Does not protect against the loss of the entire datacenter.
- Generally the lowest-cost redundancy option.

Use cases:

- Development environments.
- Testing workloads.
- Data that can be recreated.
- Workloads with other recovery mechanisms.

## 2. ZRS – Zone-Redundant Storage

ZRS replicates data synchronously across multiple availability zones in the primary region.

Characteristics:

- Protects against a zone-level failure.
- Data copies are maintained across separate zones.
- Supports high availability within a region.
- Does not by itself provide cross-region replication.

Use cases:

- Production applications.
- Critical application data.
- Workloads requiring zone-level resilience.

## 3. GRS – Geo-Redundant Storage

GRS maintains multiple copies in the primary region and asynchronously replicates data to a secondary region.

Conceptually:

- Primary region: LRS replication.
- Secondary region: LRS replication.

Characteristics:

- Protects against regional disasters.
- Replication to the secondary region is asynchronous.
- The secondary copy is generally not directly readable unless the account uses a supported read-access configuration or a failover occurs.

Use cases:

- Disaster recovery.
- Business-critical data.
- Long-term data protection.

## 4. GZRS – Geo-Zone-Redundant Storage

GZRS combines zone redundancy in the primary region with asynchronous replication to a secondary region.

Conceptually:

- Primary region: ZRS.
- Secondary region: LRS.

Characteristics:

- Protects against zone-level failures in the primary region.
- Provides cross-region disaster recovery.
- Secondary-region replication is asynchronous.

Use cases:

- Mission-critical applications.
- Enterprise workloads.
- Applications requiring both zone and regional resilience.

## Read-Access Options

Azure also provides read-access variants:

- RA-GRS: Read-access geo-redundant storage.
- RA-GZRS: Read-access geo-zone-redundant storage.

These options allow read access to the secondary region before a failover, subject to service support and configuration.

## Storage Redundancy Architecture

### LRS

```text
       Primary Region
             |
         Datacenter
             |
       -------------
       |     |     |
       v     v     v
     Copy1 Copy2 Copy3
```

### ZRS

```text
        Primary Region
              |
      -------------------
      |        |        |
      v        v        v
    Zone 1   Zone 2   Zone 3
      |        |        |
     Copy     Copy     Copy
```

### GRS

```text
       Primary Region
             |
            LRS
             |
      Async Replication
             |
             v
      Secondary Region
             |
            LRS
```

### GZRS

```text
       Primary Region
             |
            ZRS
             |
      Async Replication
             |
             v
      Secondary Region
             |
            LRS
```

## LRS vs ZRS vs GRS vs GZRS

| Feature | LRS | ZRS | GRS | GZRS |
|---|---|---|---|---|
| Primary Region | Yes | Yes | Yes | Yes |
| Copies Across Zones | No | Yes | No | Yes |
| Secondary Region | No | No | Yes | Yes |
| Regional DR | No | No | Yes | Yes |
| Zone Failure Protection | No | Yes | No | Yes |
| Replication to Secondary | No | No | Async | Async |

## Important Interview Questions

**Q1. What is LRS?**

LRS stores multiple copies of data within a single physical datacenter in the primary region.

**Q2. What is ZRS?**

ZRS synchronously replicates data across multiple availability zones in the primary region.

**Q3. What is GRS?**

GRS maintains local redundancy in the primary region and asynchronously replicates data to a secondary region.

**Q4. What is GZRS?**

GZRS combines zone redundancy in the primary region with asynchronous replication to a secondary region.

**Q5. What is the difference between GRS and GZRS?**

GRS uses local redundancy in the primary region, while GZRS uses zone redundancy in the primary region.

**Q6. What is RA-GRS?**

RA-GRS provides read access to the secondary region in addition to geo-redundant storage.

**Q7. Which redundancy option would you select for a critical production workload?**

I would evaluate ZRS, GRS, or GZRS depending on the availability and disaster recovery requirements, supported regions, application architecture, and budget.

---

# 10. Storage Access Keys

## What are Azure Storage Access Keys?

Storage Account Access Keys are account-level credentials that provide access to the data services of a Storage Account.

A Storage Account generally has two access keys:

- Key1.
- Key2.

These keys can be used to authenticate applications and tools that support Shared Key authentication.

## Why do we use Storage Access Keys?

- To authenticate applications.
- To access Blob Storage.
- To access Azure Files.
- To access Queue Storage.
- To access Table Storage.
- To integrate applications with Azure Storage.

## Important Features

### 1. Two Access Keys

Azure provides two keys so administrators can rotate keys without immediately interrupting all applications.

### 2. Key Rotation

Key rotation means replacing an existing key with a new one.

Example:

1. Applications currently use Key1.
2. Update applications to use Key2.
3. Validate application access.
4. Regenerate Key1.
5. Move applications to the newly rotated key when appropriate.

### 3. Key Security

Access keys must be protected because they can grant broad access to the Storage Account.

Avoid:

- Hardcoding keys in source code.
- Committing keys to GitHub.
- Sharing keys in email or chat.
- Printing keys in pipeline logs.
- Storing keys in plain-text configuration files.

## Best Practices

- Prefer Microsoft Entra ID authentication where supported.
- Use managed identities for Azure-hosted applications.
- Store unavoidable secrets in Azure Key Vault.
- Rotate access keys regularly.
- Restrict access to key-management permissions.
- Disable Shared Key authorization when it is not needed and supported by your workload.
- Monitor storage access.

## Azure CLI Commands

### List Storage Account Keys

```bash
az storage account keys list \
  --account-name devopsstorage123 \
  --resource-group DevOps-RG
```

### Regenerate Key

```bash
az storage account keys renew \
  --account-name devopsstorage123 \
  --resource-group DevOps-RG \
  --key key1
```

**Important:** Regenerating a key immediately invalidates its previous value. Update dependent applications and verify the impact before rotating it.

## Important Interview Questions

**Q1. What are Storage Account Access Keys?**

They are account-level credentials used to authenticate requests to Azure Storage through Shared Key authentication.

**Q2. How many access keys does an Azure Storage Account have?**

Generally, two keys: Key1 and Key2.

**Q3. Why does Azure provide two access keys?**

They allow administrators to rotate keys while maintaining application availability.

**Q4. What is key rotation?**

Key rotation is the process of replacing an existing credential with a new one.

**Q5. How do you secure Storage Account Access Keys?**

I avoid hardcoding keys, use Key Vault when keys are required, restrict permissions, rotate keys, and prefer managed identity or Microsoft Entra ID authentication where supported.

---

# 11. Shared Access Signatures (SAS)

## What is a Shared Access Signature?

A Shared Access Signature (SAS) is a token that provides delegated, limited access to Azure Storage resources.

It allows users or applications to access specific storage resources without sharing the full Storage Account Access Key.

A SAS token can define:

- Which resource can be accessed.
- Which operations are permitted.
- When access starts.
- When access expires.
- Which IP addresses can access the resource.
- Which protocol is allowed.

## Why do we use SAS?

- To provide temporary access to files.
- To allow external applications to upload data.
- To share files securely.
- To provide restricted permissions.
- To avoid sharing Storage Account Access Keys.
- To control access duration.

## Types of SAS

### 1. User Delegation SAS

A User Delegation SAS is signed using a user delegation key obtained through Microsoft Entra ID authentication.

It is supported for Blob Storage and provides an identity-based way to delegate access.

It is generally preferred over account-key-signed SAS for Blob Storage when applicable.

### 2. Service SAS

A Service SAS provides access to a specific storage service resource.

Examples:

- Blob.
- Container.
- File.
- Queue.

It is signed using a Storage Account Access Key.

### 3. Account SAS

An Account SAS can delegate access to one or more supported storage services and resource types within a Storage Account.

It is signed using a Storage Account Access Key.

## Important SAS Permissions

Common permissions include:

- Read (r).
- Write (w).
- Delete (d).
- List (l).
- Create (c).
- Add (a).
- Update (u).
- Process (p).

The available permissions depend on the resource and SAS type.

## Example: Share a File Temporarily

Suppose a developer needs to download a deployment package from Blob Storage.

Instead of sharing the Storage Account Access Key, we generate a read-only SAS token.

Configuration:

- Resource: Specific blob.
- Permission: Read.
- Expiry: 1 hour.
- Protocol: HTTPS only.

The developer can access the file only within the configured scope and validity period.

## SAS Security Best Practices

- Use minimum required permissions.
- Set short expiration times.
- Restrict IP addresses when practical.
- Use HTTPS only.
- Avoid exposing SAS tokens in logs.
- Revoke or invalidate access when required.
- Prefer User Delegation SAS for Blob Storage when suitable.
- Use stored access policies where supported by the SAS type.
- Treat SAS tokens as secrets.

## Azure CLI Example

Generate a Blob SAS URL using a Storage Account key:

```bash
az storage blob generate-sas \
  --account-name devopsstorage123 \
  --container-name deployment-artifacts \
  --name application.zip \
  --permissions r \
  --expiry 2026-12-14T18:00Z \
  --https-only \
  --auth-mode key \
  --as-user false \
  --full-uri
```

This example uses account-key authentication. In production, use the appropriate authentication method and expiry for the workload.

## Storage Access Key vs SAS

| Feature | Access Key | SAS |
|---|---|---|
| Access Scope | Broad account-level access | Limited delegated access |
| Permissions | Broad | Configurable |
| Expiration | No built-in expiry | Can have expiry |
| Security | High impact if leaked | More limited if properly scoped |
| Use Case | Trusted applications and administration | Temporary or restricted access |

## Important Interview Questions

**Q1. What is SAS in Azure?**

SAS is a token that provides limited and time-bound access to Azure Storage resources.

**Q2. Why do we use SAS instead of Storage Access Keys?**

SAS provides restricted permissions and expiry settings, while account keys can provide broad account-level access.

**Q3. What are the types of SAS?**

- User Delegation SAS.
- Service SAS.
- Account SAS.

**Q4. Can SAS access be restricted?**

Yes. We can restrict permissions, resources, validity period, IP addresses, and protocols.

**Q5. What happens when a SAS token expires?**

Requests using the expired token are rejected.

**Q6. Is SAS a replacement for Microsoft Entra ID authentication?**

Not completely. SAS is a delegated-access mechanism. Microsoft Entra ID and managed identities are often preferable for identity-based access control.

---

# 12. Azure Storage Explorer

## What is Azure Storage Explorer?

Azure Storage Explorer is a graphical desktop application provided by Microsoft to manage Azure Storage resources.

It allows users to access and manage storage data without executing every operation through the command line.

## Why do we use Azure Storage Explorer?

- To browse Storage Accounts.
- To manage Blob Containers.
- To upload and download files.
- To manage Azure File Shares.
- To inspect queues and messages.
- To manage tables and entities.
- To generate certain SAS access URLs.
- To troubleshoot storage access.

## Important Features

### 1. Blob Management

We can:

- Create containers.
- Upload blobs.
- Download blobs.
- Delete blobs.
- View blob properties.

### 2. File Share Management

We can:

- Create file shares.
- Upload files.
- Download files.
- Create directories.
- Manage file-share content.

### 3. Queue Management

We can:

- Create queues.
- Add messages.
- View messages.
- Manage messages.

### 4. Table Management

We can:

- Create tables.
- Insert entities.
- View entities.
- Edit supported entity properties.

### 5. Authentication

Storage Explorer supports authentication methods such as Microsoft Entra ID and other supported connection methods.

## Example

Suppose an application uploads log files to Blob Storage.

We can open Azure Storage Explorer, connect to the Storage Account, navigate to the log container, and download a specific log file for troubleshooting.

## Storage Explorer vs Azure Portal

| Feature | Storage Explorer | Azure Portal |
|---|---|---|
| Interface | Desktop application | Web-based portal |
| Storage Data Management | Main focus | Resource and data management |
| Upload/Download | Yes | Yes |
| Blob Management | Yes | Yes |
| File Share Management | Yes | Yes |
| Queue Management | Yes | Yes |
| Resource Configuration | Limited | Broad Azure resource management |

## Important Interview Questions

**Q1. What is Azure Storage Explorer?**

It is a Microsoft desktop application used to manage Azure Storage resources through a graphical interface.

**Q2. Can we upload files using Storage Explorer?**

Yes. We can upload and download blobs and files.

**Q3. Which Azure Storage services can be managed using Storage Explorer?**

It supports Blob Storage, Azure Files, Queue Storage, and Table Storage.

**Q4. How is Storage Explorer useful for DevOps engineers?**

It helps inspect deployment artifacts, logs, backups, queues, and shared files during development and troubleshooting.

---

# 13. Azure Storage Lifecycle Management

## What is Lifecycle Management?

Azure Blob Storage Lifecycle Management allows organizations to automatically move or delete blobs based on configured rules.

It helps optimize storage costs and manage data retention.

## Why do we use Lifecycle Management?

- To reduce storage expenses.
- To move old data to cheaper tiers.
- To delete expired data.
- To automate storage maintenance.
- To manage long-term log retention.
- To implement data lifecycle policies.

## How Does Lifecycle Management Work?

We create a lifecycle policy containing rules.

A rule can identify blobs based on conditions such as:

- Blob age.
- Creation time.
- Last modified time.
- Last access time, when supported and enabled.
- Blob type.
- Container or prefix filters.

Actions can include:

- Move blobs to Cool.
- Move blobs to Cold.
- Move blobs to Archive.
- Delete blobs.

The availability of actions depends on the storage account and blob configuration.

## Example

Suppose an organization needs to retain application logs for one year.

We configure:

- After 30 days: Move to Cool.
- After 90 days: Move to Cold.
- After 180 days: Move to Archive.
- After 365 days: Delete, if permitted by retention requirements.

## Lifecycle Management JSON Example

```json
{
  "rules": [
    {
      "enabled": true,
      "name": "MoveOldLogs",
      "type": "Lifecycle",
      "definition": {
        "filters": {
          "blobTypes": [
            "blockBlob"
          ],
          "prefixMatch": [
            "application-logs/"
          ]
        },
        "actions": {
          "baseBlob": {
            "tierToCool": {
              "daysAfterModificationGreaterThan": 30
            },
            "tierToCold": {
              "daysAfterModificationGreaterThan": 90
            },
            "tierToArchive": {
              "daysAfterModificationGreaterThan": 180
            },
            "delete": {
              "daysAfterModificationGreaterThan": 365
            }
          }
        }
      }
    }
  ]
}
```

This is an illustrative policy. Validate tier-transition rules, minimum retention requirements, and account support before applying it.

## Lifecycle Management vs Manual Tier Management

| Feature | Lifecycle Management | Manual Management |
|---|---|---|
| Execution | Automated policy | User or application action |
| Cost Optimization | Automatic transitions | Requires ongoing effort |
| Rules | Configurable | Individual operations |
| Use Case | Long-term retention | One-time tier changes |

## Important Interview Questions

**Q1. What is Azure Storage Lifecycle Management?**

It is a feature that automatically moves or deletes blobs based on configured lifecycle rules.

**Q2. Why do we use Lifecycle Management?**

To reduce storage costs and automate data retention.

**Q3. Can Lifecycle Management move blobs to Archive?**

Yes, for supported blob configurations.

**Q4. Can Lifecycle Management delete old blobs?**

Yes. We can configure rules to delete blobs after a specified period.

**Q5. Give a real-time example.**

We can keep recent logs in Hot, older logs in Cool or Cold, and historical logs in Archive before deleting them according to the retention policy.

---

# 14. Soft Delete

## What is Soft Delete?

Soft Delete is a data protection feature that allows deleted storage objects to be recovered during a configured retention period.

Instead of being permanently removed immediately, deleted data remains recoverable for a specified period.

Azure supports soft-delete capabilities for supported storage services and resource types.

Examples include:

- Blob soft delete.
- Container soft delete.
- Azure Files share soft delete.

## Why do we use Soft Delete?

- To recover accidentally deleted files.
- To protect important application data.
- To recover deleted containers.
- To reduce the impact of accidental operations.
- To improve data protection.

## How Does Blob Soft Delete Work?

1. Enable Blob Soft Delete.
2. Configure the retention period.
3. A user or application deletes a blob.
4. The blob becomes soft-deleted.
5. The blob remains recoverable during the retention period.
6. Restore the blob if required.
7. After retention expires, the deleted data is permanently removed according to the service's behavior.

## Example

Suppose a developer accidentally deletes:

`application-backup.zip`

Blob Soft Delete is enabled with a 7-day retention period.

The administrator can restore the deleted blob during that period.

## Soft Delete vs Permanent Delete

| Feature | Soft Delete | Permanent Delete |
|---|---|---|
| Recovery | Possible during retention period | Generally not possible |
| Data | Retained temporarily | Permanently removed |
| Purpose | Accidental deletion protection | Final data removal |
| Retention | Configurable | No recovery window |

## Important Interview Questions

**Q1. What is Soft Delete?**

Soft Delete is a protection feature that allows deleted data to be recovered during a configured retention period.

**Q2. Why do we enable Soft Delete?**

To protect against accidental deletion of important files, containers, and shares.

**Q3. Can we restore a deleted blob?**

Yes, if Blob Soft Delete was enabled and the retention period has not expired.

**Q4. Is Soft Delete the same as backup?**

No. Soft Delete is a recovery feature for supported deleted objects, while Azure Backup provides broader backup and restoration capabilities.

---

# 15. Blob Versioning

## What is Blob Versioning?

Blob Versioning is a feature that automatically maintains previous versions of a blob when it is modified or overwritten.

It allows users to access and restore earlier versions of data.

## Why do we use Blob Versioning?

- To recover previous file versions.
- To protect against accidental overwrites.
- To track changes.
- To restore older application artifacts.
- To improve data protection.
- To maintain historical copies of important files.

## How Does Blob Versioning Work?

1. Enable Blob Versioning on the Storage Account.
2. Upload a blob.
3. Modify or overwrite the blob.
4. Azure creates a new version.
5. Previous versions remain available.
6. Restore or access an earlier version when required.

## Example

Suppose we have a configuration file:

`application.json`

Version 1:

```json
{
  "environment": "development",
  "replicas": 2
}
```

Version 2:

```json
{
  "environment": "production",
  "replicas": 5
}
```

If the new configuration causes an issue, we can recover the earlier version.

## Blob Versioning vs Soft Delete

| Feature | Blob Versioning | Soft Delete |
|---|---|---|
| Purpose | Maintain previous versions | Recover deleted objects |
| Trigger | Blob modification or overwrite | Blob deletion |
| Recovery | Restore earlier version | Recover deleted data |
| Use Case | Accidental overwrite | Accidental deletion |

## Blob Versioning vs Backup

Blob Versioning is useful for recovering earlier versions of blobs.

However, it is not a complete replacement for backup because it does not independently protect against every possible data-loss or account-level disaster scenario.

## Important Interview Questions

**Q1. What is Blob Versioning?**

Blob Versioning automatically maintains previous versions of a blob when it is modified or overwritten.

**Q2. Why do we use Blob Versioning?**

To recover earlier versions of files and protect against accidental overwrites.

**Q3. What is the difference between Versioning and Soft Delete?**

Versioning protects against unwanted modifications and overwrites, while Soft Delete protects against accidental deletion.

**Q4. Can Blob Versioning increase storage costs?**

Yes. Previous versions consume storage, so lifecycle policies and retention strategies should be configured.

---

# 16. Static Website Hosting

## What is Static Website Hosting in Azure Storage?

Azure Blob Storage provides a static website hosting feature that allows us to host static website content directly from a Storage Account.

A static website contains files such as:

- HTML.
- CSS.
- JavaScript.
- Images.
- Fonts.

It does not require a server-side application runtime.

## Why do we use Static Website Hosting?

- To host simple websites.
- To host frontend applications.
- To host documentation websites.
- To host landing pages.
- To reduce infrastructure management.
- To provide cost-effective static content hosting.

## Important Components

### 1. Storage Account

The Storage Account provides the Blob Storage service.

### 2. Static Website Feature

We enable static website hosting in the Storage Account.

### 3. $web Container

Azure automatically creates a special container named:

`$web`

The website files are stored inside this container.

### 4. Index Document

The index document is the default page.

Example:

`index.html`

### 5. Error Document

The error document is displayed for supported error scenarios.

Example:

`404.html`

## How to Host a Static Website

1. Create a Storage Account.
2. Open the Storage Account.
3. Navigate to the Static Website setting.
4. Enable static website hosting.
5. Configure the index document.
6. Configure the error document.
7. Upload website files to the `$web` container.
8. Access the generated website endpoint.

## Example Website Structure

```text
$web/
   |
   |---- index.html
   |
   |---- 404.html
   |
   |---- css/
   |       |
   |       |---- style.css
   |
   |---- js/
   |       |
   |       |---- app.js
   |
   |---- images/
           |
           |---- logo.png
```

## Example index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Azure Static Website</title>
</head>
<body>
    <h1>Welcome to Azure Static Website Hosting</h1>
    <p>Hosted using Azure Blob Storage.</p>
</body>
</html>
```

## Example: Deploy Static Website Using Azure CLI

### Enable Static Website

```bash
az storage blob service-properties update \
  --account-name devopsstorage123 \
  --static-website \
  --index-document index.html \
  --404-document 404.html \
  --auth-mode login
```

### Upload Website Files

```bash
az storage blob upload-batch \
  --account-name devopsstorage123 \
  --destination '$web' \
  --source ./website \
  --auth-mode login
```

### Get Static Website Endpoint

```bash
az storage account show \
  --name devopsstorage123 \
  --resource-group DevOps-RG \
  --query "primaryEndpoints.web" \
  --output tsv
```

## Static Website Hosting vs Azure App Service

| Feature | Static Website Hosting | Azure App Service |
|---|---|---|
| Purpose | Host static content | Host web apps and APIs |
| Server-side Code | Not supported by static hosting itself | Supported |
| Infrastructure | Blob Storage | Managed application platform |
| Backend | Requires separate backend service | Can host supported backend applications |
| Use Case | HTML, CSS, JavaScript | Dynamic websites and APIs |

## Static Website Hosting vs AWS S3 Static Website Hosting

| Feature | Azure Static Website | AWS S3 Static Website |
|---|---|---|
| Provider | Azure | AWS |
| Storage | Blob Storage | S3 |
| Website Files | $web container | S3 bucket |
| Index Document | Supported | Supported |
| Error Document | Supported | Supported |
| CDN Integration | Azure Front Door or supported CDN options | Amazon CloudFront |

## Important Interview Questions

**Q1. What is Static Website Hosting in Azure?**

It is a feature of Azure Blob Storage that allows us to host static website files such as HTML, CSS, JavaScript, and images.

**Q2. What is the $web container?**

It is the special container where Azure stores static website files.

**Q3. Can we host a dynamic backend application using static website hosting?**

No. Static website hosting itself does not execute server-side code. We need a separate backend service such as Azure App Service or Azure Functions.

**Q4. Can we deploy a React frontend using Azure Static Website Hosting?**

Yes. We can build the React application into static files and upload the generated build output to the $web container.

**Q5. How can we configure a custom domain?**

We can configure a custom domain using supported Azure DNS and domain validation options. HTTPS can be provided through an appropriate supported solution such as Azure Front Door.

---

# 17. Important Azure Storage Services Comparisons

## 17.1 Blob Storage vs Azure Files vs Queue Storage vs Table Storage

| Feature | Blob | Files | Queue | Table |
|---|---|---|---|---|
| Storage Type | Object | File | Message | NoSQL |
| Data | Images, videos, logs | Shared files | Messages | Structured entities |
| Structure | Containers and blobs | Shares and directories | Queues and messages | Tables and entities |
| Main Use | File/object storage | Shared file storage | Asynchronous processing | Key-value data |

## 17.2 Azure Files vs Managed Disks

| Feature | Azure Files | Managed Disks |
|---|---|---|
| Storage Type | File storage | Block storage |
| Access | Shared file access | Attached to VMs |
| Sharing | Designed for file shares | Sharing depends on disk type and supported configuration |
| Use Case | Shared files | VM OS and application disks |
| Protocol | SMB/NFS | Block storage interface |

## 17.3 Access Keys vs SAS vs Managed Identity

| Feature | Access Keys | SAS | Managed Identity |
|---|---|---|---|
| Authentication | Shared Key | Delegated token | Microsoft Entra ID |
| Permissions | Broad account-level | Restricted scope and operations | RBAC-based |
| Expiration | No built-in expiry | Can expire | No application-managed secret |
| Secret Management | Required | Token protection required | Azure manages identity credentials |
| Recommended Use | Specific trusted integrations | Temporary delegated access | Azure-hosted applications |

## 17.4 LRS vs ZRS vs GRS vs GZRS

| Feature | LRS | ZRS | GRS | GZRS |
|---|---|---|---|---|
| Local Copies | Yes | Across zones | Yes | Across zones |
| Zone Protection | No | Yes | No | Yes |
| Geo Replication | No | No | Yes | Yes |
| Regional DR | No | No | Yes | Yes |

## 17.5 Hot vs Cool vs Cold vs Archive

| Feature | Hot | Cool | Cold | Archive |
|---|---|---|---|---|
| Access | Frequent | Infrequent | Very infrequent | Rare |
| Storage Cost | Higher | Lower | Lower still | Lowest |
| Retrieval Cost | Lower | Higher | Higher | Rehydration required |
| Online | Yes | Yes | Yes | No |

## 17.6 Soft Delete vs Versioning

| Feature | Soft Delete | Versioning |
|---|---|---|
| Protects Against | Deletion | Modification and overwrite |
| Recovery | Deleted object | Previous version |
| Purpose | Accidental deletion recovery | Historical data recovery |

---

# 18. Real-Time DevOps Scenario: Azure Storage in a CI/CD Pipeline

## Scenario

Suppose an organization has a Java Spring Boot application.

The application is built using Azure DevOps and deployed to Azure infrastructure.

We need Azure Storage for build artifacts, application logs, and configuration files.

## Step 1: Create Storage Account

Create a Storage Account named:

`devopsstorage123`

Configure:

- Resource Group.
- Region.
- Standard GPv2.
- Suitable redundancy.
- Appropriate network and security settings.

## Step 2: Create Blob Containers

Create:

- build-artifacts.
- application-logs.
- backup-files.
- deployment-config.

## Step 3: Upload Build Artifacts

The Azure DevOps pipeline builds the application using Maven.

The generated JAR or ZIP file can be uploaded to Blob Storage if the deployment architecture requires it.

## Step 4: Secure Storage Access

Use:

- Managed Identity.
- Microsoft Entra ID.
- Azure RBAC.
- SAS where delegated access is required.
- Azure Key Vault for secrets that must be stored.

Avoid hardcoding Storage Account keys in the pipeline.

## Step 5: Configure Lifecycle Management

Configure automatic movement of older logs to lower-cost tiers.

Example:

- Recent logs: Hot.
- Older logs: Cool.
- Long-term logs: Archive.

## Step 6: Enable Data Protection

Enable:

- Blob Soft Delete.
- Container Soft Delete.
- Versioning where required.
- Appropriate backup and retention mechanisms.

## Step 7: Configure Monitoring

Use Azure Monitor and diagnostic settings to collect relevant storage metrics and logs.

Monitor:

- Storage transactions.
- Availability.
- Latency.
- Egress.
- Capacity.
- Authentication failures.

## CI/CD Architecture

```text
       Developer
           |
           v
      GitHub / Azure Repos
           |
           v
      Azure DevOps Pipeline
           |
           v
       Maven Build
           |
           v
       Unit Testing
           |
           v
      SonarQube Scan
           |
           v
     Build Artifact
           |
           v
     Azure Blob Storage
           |
           v
      Deployment Stage
           |
           v
     Azure Application
           |
           v
      Application Logs
           |
           v
     Azure Blob Storage
```

---

# 19. Scenario-Based Azure Storage Interview Questions

## Scenario 1: Application Needs to Store Images and Videos

**Question:** Which Azure Storage service would you use?

**Answer:**

I would use Azure Blob Storage because it is designed for storing large amounts of unstructured data such as images, videos, documents, and application files.

## Scenario 2: Multiple VMs Need to Access the Same Files

**Question:** Which Azure Storage service would you use?

**Answer:**

I would use Azure Files because it provides managed shared file storage that multiple VMs can access using supported protocols such as SMB or NFS.

## Scenario 3: Application Needs Background Job Processing

**Question:** Which Azure Storage service would you use?

**Answer:**

I would use Azure Queue Storage to store messages and allow worker applications to process background tasks asynchronously.

For more advanced enterprise messaging requirements, I would consider Azure Service Bus.

## Scenario 4: Application Needs NoSQL Key-Value Storage

**Question:** Which Azure Storage service would you use?

**Answer:**

I would use Azure Table Storage for simple structured NoSQL records that can be accessed using PartitionKey and RowKey.

For more advanced globally distributed database requirements, I would evaluate Azure Cosmos DB.

## Scenario 5: A Developer Accidentally Deletes a Blob

**Question:** How will you recover the file?

**Answer:**

If Blob Soft Delete was enabled before deletion and its retention period has not expired, I can restore the deleted blob.

If versioning or another suitable protection mechanism is configured, I will also check the available recovery options.

## Scenario 6: A Developer Overwrites an Important Configuration File

**Question:** How will you recover the previous configuration?

**Answer:**

If Blob Versioning was enabled, I can identify the previous blob version and restore the required version.

## Scenario 7: Storage Costs Are Increasing

**Question:** How will you optimize Azure Storage costs?

**Answer:**

I will:

1. Analyze storage usage and access patterns.
2. Move infrequently accessed blobs to Cool or Cold.
3. Move eligible long-term data to Archive.
4. Configure Lifecycle Management.
5. Delete expired data according to retention policies.
6. Review unnecessary blob versions and snapshots.
7. Review redundancy requirements.
8. Monitor transaction and retrieval costs.

## Scenario 8: Application Needs Temporary Access to a File

**Question:** How will you provide secure access?

**Answer:**

I can generate a SAS token with read-only permissions and a short expiry time.

I will restrict the token to HTTPS and the required resource.

I will avoid sharing the Storage Account Access Key.

## Scenario 9: A Production Storage Account Must Survive a Zone Failure

**Question:** Which redundancy option would you choose?

**Answer:**

I would evaluate ZRS because it synchronously replicates data across availability zones in the primary region.

If cross-region disaster recovery is also required, I would consider GZRS.

## Scenario 10: A Production Storage Account Must Survive a Regional Disaster

**Question:** Which redundancy option would you choose?

**Answer:**

I would consider GRS or GZRS depending on whether zone-level resilience is also required in the primary region.

I would also define and test the appropriate disaster recovery and failover strategy.

## Scenario 11: You Need to Host a React Frontend

**Question:** Which Azure Storage feature would you use?

**Answer:**

I can use Azure Static Website Hosting.

I will build the React application, upload the generated static files to the $web container, and configure the website endpoint.

## Scenario 12: A Storage Access Key Was Exposed in GitHub

**Question:** What will you do?

**Answer:**

I will:

1. Treat the key as compromised.
2. Identify the applications using the exposed key.
3. Rotate the compromised key using the other key where possible.
4. Update dependent applications and pipelines.
5. Verify application access.
6. Remove the exposed secret from the repository and address its Git history exposure.
7. Review access logs for suspicious activity.
8. Move to managed identity or Microsoft Entra ID authentication where supported.

## Scenario 13: A Blob Upload Is Failing

**Question:** How will you troubleshoot?

**Answer:**

I will check:

1. Storage Account availability.
2. Network connectivity.
3. Storage firewall and network rules.
4. RBAC permissions.
5. SAS token validity, if used.
6. Storage Account key validity, if used.
7. Blob container permissions.
8. File size and supported operation limits.
9. Application or pipeline logs.

## Scenario 14: Archive Data Is Not Readable

**Question:** What will you do?

**Answer:**

I will check the blob's access tier.

If it is in Archive, I will initiate a rehydration operation to move it to an online tier.

After rehydration completes, I will verify that the blob is accessible.

## Scenario 15: How Would You Share Configuration Files Between Azure VMs?

**Answer:**

If the application requires shared file-system access, I would use Azure Files.

If the application only needs to download configuration objects, Blob Storage may be a better fit.

The choice depends on the application's access pattern.

---

# 20. Important Azure CLI Commands

## 1. Login to Azure

```bash
az login
```

## 2. List Subscriptions

```bash
az account list --output table
```

## 3. Create Resource Group

```bash
az group create \
  --name DevOps-RG \
  --location centralindia
```

## 4. Create Storage Account

```bash
az storage account create \
  --name devopsstorage123 \
  --resource-group DevOps-RG \
  --location centralindia \
  --sku Standard_LRS \
  --kind StorageV2
```

## 5. List Storage Accounts

```bash
az storage account list --output table
```

## 6. Show Storage Account

```bash
az storage account show \
  --name devopsstorage123 \
  --resource-group DevOps-RG
```

## 7. Create Blob Container

```bash
az storage container create \
  --name deployment-artifacts \
  --account-name devopsstorage123 \
  --auth-mode login
```

## 8. Upload Blob

```bash
az storage blob upload \
  --account-name devopsstorage123 \
  --container-name deployment-artifacts \
  --name application.zip \
  --file application.zip \
  --auth-mode login
```

## 9. Download Blob

```bash
az storage blob download \
  --account-name devopsstorage123 \
  --container-name deployment-artifacts \
  --name application.zip \
  --file downloaded-application.zip \
  --auth-mode login
```

## 10. List Blobs

```bash
az storage blob list \
  --account-name devopsstorage123 \
  --container-name deployment-artifacts \
  --output table \
  --auth-mode login
```

## 11. Delete Blob

```bash
az storage blob delete \
  --account-name devopsstorage123 \
  --container-name deployment-artifacts \
  --name application.zip \
  --auth-mode login
```

## 12. Create File Share

```bash
az storage share create \
  --name devops-shared-files \
  --account-name devopsstorage123 \
  --auth-mode login
```

## 13. List File Shares

```bash
az storage share list \
  --account-name devopsstorage123 \
  --output table \
  --auth-mode login
```

## 14. Create Queue

```bash
az storage queue create \
  --name order-processing-queue \
  --account-name devopsstorage123 \
  --auth-mode login
```

## 15. List Queues

```bash
az storage queue list \
  --account-name devopsstorage123 \
  --output table \
  --auth-mode login
```

## 16. List Storage Account Keys

```bash
az storage account keys list \
  --account-name devopsstorage123 \
  --resource-group DevOps-RG
```

Do not print or share the returned keys in terminal logs or CI/CD output.

## 17. Enable Blob Versioning

```bash
az storage account blob-service-properties update \
  --account-name devopsstorage123 \
  --resource-group DevOps-RG \
  --enable-versioning true
```

## 18. Enable Blob Soft Delete

```bash
az storage account blob-service-properties update \
  --account-name devopsstorage123 \
  --resource-group DevOps-RG \
  --enable-delete-retention true \
  --delete-retention-days 7
```

## 19. Get Storage Account Endpoints

```bash
az storage account show \
  --name devopsstorage123 \
  --resource-group DevOps-RG \
  --query primaryEndpoints
```

## 20. Enable Static Website

```bash
az storage blob service-properties update \
  --account-name devopsstorage123 \
  --static-website \
  --index-document index.html \
  --404-document 404.html \
  --auth-mode login
```

## 21. Upload Static Website Files

```bash
az storage blob upload-batch \
  --account-name devopsstorage123 \
  --destination '$web' \
  --source ./website \
  --auth-mode login
```

## 22. Get Static Website URL

```bash
az storage account show \
  --name devopsstorage123 \
  --resource-group DevOps-RG \
  --query "primaryEndpoints.web" \
  --output tsv
```

---

# 21. Azure Storage Troubleshooting

As a DevOps engineer, you should know how to troubleshoot common Azure Storage issues.

## Issue 1: Authorization Failure

Possible causes:

- Incorrect Storage Account key.
- Expired SAS token.
- Missing RBAC permissions.
- Incorrect authentication method.
- Missing data-plane permissions.

Troubleshooting:

```bash
az account show
az role assignment list \
  --assignee <user-or-identity> \
  --output table
```

Check the required data role, such as Storage Blob Data Contributor, where appropriate.

## Issue 2: Blob Upload Failure

Check:

- Storage Account availability.
- Network access rules.
- Authentication.
- Container permissions.
- SAS token expiry.
- File size and upload configuration.

## Issue 3: Storage Account Not Accessible

Check:

- Storage firewall.
- Virtual network rules.
- Private Endpoint configuration.
- DNS resolution.
- Network routing.
- RBAC permissions.
- Public network access settings.

## Issue 4: High Storage Costs

Check:

- Blob access tiers.
- Data retention.
- Old versions.
- Snapshots.
- Transaction volume.
- Data retrieval costs.
- Replication configuration.

## Issue 5: Application Cannot Access Azure Files

Check:

- SMB or NFS configuration.
- Network connectivity.
- Required ports.
- File-share permissions.
- Storage Account firewall.
- Identity and authentication configuration.
- Mount configuration.

## Issue 6: Static Website Is Not Working

Check:

- Static Website hosting is enabled.
- index.html exists in $web.
- Correct website endpoint is used.
- Files uploaded successfully.
- Required files and paths are correct.
- Access and network configuration are appropriate.

---

# 22. Azure Storage Services Hands-On Practice Checklist

## Storage Accounts

- [ ] Create an Azure Storage Account.
- [ ] Understand General-Purpose v2.
- [ ] Configure redundancy.
- [ ] Understand Standard and Premium performance.
- [ ] Explore Storage Account networking.
- [ ] Explore Storage Account security settings.

## Blob Storage

- [ ] Create a Blob Container.
- [ ] Upload a file.
- [ ] Download a blob.
- [ ] Delete a blob.
- [ ] Explore Block, Append, and Page Blobs.
- [ ] Configure Blob access tiers.
- [ ] Generate a SAS token.

## Azure Files

- [ ] Create an Azure File Share.
- [ ] Upload files.
- [ ] Create directories.
- [ ] Explore SMB and NFS.
- [ ] Understand how to mount file shares on VMs.

## Queue and Table Storage

- [ ] Create a Queue.
- [ ] Add a queue message.
- [ ] Retrieve a message.
- [ ] Understand visibility timeout.
- [ ] Create a Table.
- [ ] Insert an entity.
- [ ] Understand PartitionKey and RowKey.

## Managed Disks

- [ ] Create a Managed Disk.
- [ ] Attach a disk to an Azure VM.
- [ ] Detach a disk.
- [ ] Understand OS and Data Disks.
- [ ] Explore snapshots.
- [ ] Compare disk performance tiers.

## Security and Data Protection

- [ ] Understand Storage Access Keys.
- [ ] Practice key rotation.
- [ ] Understand SAS.
- [ ] Explore Microsoft Entra ID authentication.
- [ ] Configure Azure RBAC.
- [ ] Enable Blob Soft Delete.
- [ ] Enable Blob Versioning.
- [ ] Configure Lifecycle Management.

## Static Website Hosting

- [ ] Enable Static Website Hosting.
- [ ] Upload index.html.
- [ ] Upload CSS and JavaScript files.
- [ ] Configure the error document.
- [ ] Access the website endpoint.
- [ ] Understand custom-domain and HTTPS options.

---

# 23. Most Important Interview Topics – Revision Priority

For an Azure DevOps Engineer / AWS DevOps Engineer interview, prioritize these topics.

## High Priority

1. Azure Storage Accounts.
2. Blob Storage.
3. Azure Files.
4. Managed Disks.
5. Hot, Cool, Cold, and Archive Tiers.
6. LRS, ZRS, GRS, and GZRS.
7. Storage Access Keys.
8. Shared Access Signatures.
9. Lifecycle Management.
10. Soft Delete.
11. Blob Versioning.
12. Static Website Hosting.

## Medium Priority

1. Queue Storage.
2. Table Storage.
3. Azure Storage Explorer.
4. Storage Account key rotation.
5. Storage redundancy and disaster recovery.
6. Storage troubleshooting.

## Important Concepts to Remember

- Storage Account = Top-level Azure storage resource.
- Blob Storage = Object storage.
- Azure Files = Managed shared file storage.
- Queue Storage = Asynchronous messaging.
- Table Storage = NoSQL key-value storage.
- Managed Disks = Persistent block storage for VMs.
- Hot = Frequently accessed data.
- Cool = Infrequently accessed data.
- Cold = Very infrequently accessed online data.
- Archive = Offline long-term storage.
- LRS = Local redundancy.
- ZRS = Zone redundancy.
- GRS = Geo redundancy.
- GZRS = Geo-zone redundancy.
- Access Key = Account-level Shared Key credential.
- SAS = Restricted delegated access token.
- Storage Explorer = GUI for managing Azure Storage.
- Lifecycle Management = Automated data tiering and deletion.
- Soft Delete = Recovery from deletion.
- Versioning = Recovery of previous blob versions.
- Static Website = Host static content using the $web container.

---

# 24. Official Microsoft Documentation

Use these Microsoft Learn resources for additional learning.

## Azure Storage Overview

https://learn.microsoft.com/azure/storage/common/storage-introduction

## Storage Account Overview

https://learn.microsoft.com/azure/storage/common/storage-account-overview

## Blob Storage

https://learn.microsoft.com/azure/storage/blobs/storage-blobs-introduction

## Azure Files

https://learn.microsoft.com/azure/storage/files/storage-files-introduction

## Queue Storage

https://learn.microsoft.com/azure/storage/queues/storage-queues-introduction

## Table Storage

https://learn.microsoft.com/azure/storage/tables/table-storage-overview

## Managed Disks

https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview

## Blob Access Tiers

https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview

## Storage Redundancy

https://learn.microsoft.com/azure/storage/common/storage-redundancy

## Storage Account Keys

https://learn.microsoft.com/azure/storage/common/storage-account-keys-manage

## Shared Access Signatures

https://learn.microsoft.com/azure/storage/common/storage-sas-overview

## Azure Storage Explorer

https://learn.microsoft.com/azure/vs-azure-tools-storage-manage-with-storage-explorer

## Lifecycle Management

https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview

## Blob Soft Delete

https://learn.microsoft.com/azure/storage/blobs/soft-delete-blob-overview

## Blob Versioning

https://learn.microsoft.com/azure/storage/blobs/versioning-overview

## Static Website Hosting

https://learn.microsoft.com/azure/storage/blobs/storage-blob-static-website

---

# Final Interview Preparation Advice

For an Azure DevOps Engineer interview, focus on practical storage scenarios rather than memorizing only definitions.

You should be able to explain:

1. How to create a Storage Account and Blob Container.
2. How to upload and download files using Azure CLI.
3. How to share files between multiple VMs using Azure Files.
4. How to use Queue Storage for background processing.
5. How to select the right storage tier.
6. How LRS, ZRS, GRS, and GZRS differ.
7. How to secure storage using RBAC, managed identities, and SAS.
8. How to configure lifecycle policies.
9. How to recover deleted blobs using Soft Delete.
10. How to restore previous blob versions.
11. How to host a React or HTML website using Azure Static Website Hosting.
12. How to troubleshoot storage authorization and connectivity failures.

For practical DevOps preparation, focus especially on Blob Storage, Azure Files, Managed Disks, Storage Tiers, Redundancy, SAS, Lifecycle Management, and Storage Security.
