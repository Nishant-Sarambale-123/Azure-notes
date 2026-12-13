# 19. Azure Backup and Disaster Recovery – Detailed Interview Notes

## 1. Introduction to Backup and Disaster Recovery

### What is Backup?

Backup is the process of creating a copy of important data, applications, databases, or virtual machines so that they can be restored if the original data is lost, corrupted, deleted, or damaged.

Examples:
- Taking daily backups of Azure Virtual Machines.
- Backing up databases before application upgrades.
- Protecting files from accidental deletion.
- Keeping backup copies for compliance and auditing.

### What is Disaster Recovery (DR)?

Disaster Recovery is the process of restoring IT infrastructure, applications, and services after a major failure or disaster.

Examples:
- Recovering an application after a complete Azure region outage.
- Replicating virtual machines to another region.
- Switching application traffic to a secondary region.
- Restoring business services after ransomware or infrastructure failure.

### Backup vs Disaster Recovery

| Backup | Disaster Recovery |
|---|---|
| Protects data | Restores IT services |
| Creates copies of data | Recovers applications and infrastructure |
| Used for accidental deletion or corruption | Used for major outages or disasters |
| Focuses on data recovery | Focuses on service availability |
| Example: Azure Backup | Example: Azure Site Recovery |

**Important:** Backup and disaster recovery are complementary. Backup helps recover data, while disaster recovery helps restore business services.

---

## 2. Azure Backup

### What is Azure Backup?

Azure Backup is a cloud-based backup service provided by Microsoft Azure. It protects data and workloads by creating and managing backup copies in Azure.

It helps organizations protect their infrastructure without maintaining their own physical backup servers.

### Features of Azure Backup

- Automatic scheduled backups.
- Centralized backup management.
- Policy-based backup configuration.
- Retention management.
- Backup monitoring and reporting.
- Secure backup storage.
- Recovery of files, folders, and virtual machines.
- Protection against accidental deletion.
- Support for multiple Azure and on-premises workloads.

### What Can Azure Backup Protect?

Azure Backup supports several workloads, depending on the configuration and supported service:

- Azure Virtual Machines.
- Azure Files.
- Azure SQL workloads running in Azure VMs.
- SAP HANA databases in Azure VMs.
- SQL Server databases in Azure VMs.
- On-premises Windows Server workloads using Microsoft Azure Recovery Services (MARS) agent.
- On-premises workloads using Microsoft System Center Data Protection Manager (DPM) or Microsoft Azure Backup Server (MABS).

### How Azure Backup Works

1. Create a Recovery Services Vault.
2. Select the workload to protect.
3. Configure a backup policy.
4. Enable backup for the resource.
5. Azure performs scheduled backups.
6. Recovery points are stored in the vault.
7. Restore the data or workload when required.

### Example

Suppose an organization runs a production application on an Azure Virtual Machine.

The organization wants to protect the VM against accidental deletion or operating system corruption.

Solution:
- Create a Recovery Services Vault.
- Enable VM backup.
- Configure daily backups.
- Set retention requirements.
- Monitor backup jobs.
- Restore the VM when required.

### Azure CLI Example

Create a Recovery Services Vault:

```bash
az backup vault create \
  --resource-group my-resource-group \
  --name my-recovery-vault \
  --location eastus
```

Enable backup protection for an Azure VM:

```bash
az backup protection enable-for-vm \
  --resource-group my-resource-group \
  --vault-name my-recovery-vault \
  --vm my-vm \
  --policy-name DefaultPolicy
```

List backup jobs:

```bash
az backup job list \
  --resource-group my-resource-group \
  --vault-name my-recovery-vault \
  --output table
```

Note: The vault, VM, and backup policy must exist and be configured appropriately. The VM and vault must meet Azure Backup's regional and workload requirements.

---

## 3. Recovery Services Vault

### What is a Recovery Services Vault?

A Recovery Services Vault is an Azure storage and management entity used to store and manage backup data and recovery points.

It is used by Azure Backup and Azure Site Recovery for supported workloads.

It provides centralized management of backup and disaster recovery operations.

### Features

- Stores backup recovery points.
- Manages backup policies.
- Tracks backup jobs.
- Supports VM restoration.
- Supports Azure Site Recovery configuration.
- Provides monitoring and reporting capabilities.
- Supports security controls such as soft delete and immutability options where available.

### Steps to Create a Recovery Services Vault

1. Open Azure Portal.
2. Search for Recovery Services Vaults.
3. Click Create.
4. Select the subscription.
5. Select the resource group.
6. Enter the vault name.
7. Select the Azure region.
8. Review and create the vault.

### Important Considerations

- A Recovery Services Vault is regional.
- The vault location affects which resources and workloads it can protect.
- Backup storage redundancy must be selected based on business requirements.
- Configure access controls using Azure RBAC.
- Enable appropriate security features.
- Monitor backup jobs regularly.

### Azure Backup Vault vs Recovery Services Vault

Azure also provides a Backup vault for workloads supported by the newer Azure Backup architecture.

| Recovery Services Vault | Backup Vault |
|---|---|
| Used by traditional Azure Backup workloads | Used by newer supported backup workloads |
| Supports Azure VM backup and Azure Site Recovery | Supports selected newer workloads |
| Has established backup management capabilities | Provides workload-specific backup management |
| Common in many existing Azure environments | Used for supported newer services |

Always verify the vault type required by the workload before configuring protection.

---

## 4. Backup Policies

### What is a Backup Policy?

A Backup Policy defines how frequently backups are taken and how long recovery points are retained.

It helps automate backup operations.

### Important Backup Policy Settings

1. Backup frequency
2. Backup schedule
3. Retention duration
4. Daily retention
5. Weekly retention
6. Monthly retention
7. Yearly retention

### Example Backup Policy

Suppose a company wants to back up production VMs.

| Setting | Configuration |
|---|---|
| Backup frequency | Daily |
| Backup time | 11:00 PM |
| Daily retention | 30 days |
| Weekly retention | 12 weeks |
| Monthly retention | 12 months |
| Yearly retention | 5 years |

The exact options depend on the selected workload and backup policy type.

### Why Are Backup Policies Important?

- Automate backups.
- Maintain consistent recovery points.
- Reduce manual work.
- Meet compliance requirements.
- Control retention costs.
- Support business recovery requirements.

### Best Practices

- Define backup policies based on application criticality.
- Keep longer retention for critical business data when required.
- Monitor backup failures.
- Test restoration regularly.
- Protect backup configurations from unauthorized changes.
- Consider regulatory and legal retention requirements.

---

## 5. Azure VM Backup

### What is Azure VM Backup?

Azure VM Backup protects Azure Virtual Machines by creating recovery points that can be used to restore the VM or recover its data.

It helps protect:
- Operating system disks.
- Supported data disks.
- VM configuration and recovery information.

### How Azure VM Backup Works

1. Create a Recovery Services Vault.
2. Select Backup.
3. Choose Azure Virtual Machine as the workload.
4. Select the VM.
5. Assign a backup policy.
6. Enable backup.
7. Azure creates scheduled recovery points.
8. Restore the VM or its data when required.

### Types of VM Restore Operations

**1. Create a new VM**

Restore the VM as a new virtual machine.

Useful when:
- Original VM is corrupted.
- Original VM was deleted.
- A separate recovery environment is required.

**2. Replace existing disks**

Restore the VM's disks and replace the existing disks.

Useful when:
- VM operating system or disk data is corrupted.
- The VM configuration can be retained.

**3. Restore individual files**

Recover individual files from supported VM backup recovery points.

Useful when:
- A user accidentally deletes an important file.
- Only selected data needs to be recovered.

**4. Restore disks**

Restore the backed-up disks, then create a VM or attach the disks as needed.

### Azure CLI Example

List protected VMs:

```bash
az backup item list \
  --resource-group my-resource-group \
  --vault-name my-recovery-vault \
  --backup-management-type AzureIaasVM \
  --workload-type VM
```

List recovery points:

```bash
az backup recoverypoint list \
  --resource-group my-resource-group \
  --vault-name my-recovery-vault \
  --container-name my-container \
  --item-name my-vm \
  --output table
```

Note: Backup item and container names may differ from the VM name. Use the actual values returned by Azure Backup commands.

### Real-Time Scenario

A production VM running a web application becomes corrupted after a failed operating system update.

As a DevOps Engineer:

1. Check the VM health.
2. Check recent backup jobs.
3. Identify a valid recovery point.
4. Select the required restore option.
5. Restore the VM or disks.
6. Validate application services.
7. Verify network and security configurations.
8. Confirm application availability.

---

## 6. Azure Site Recovery (ASR)

### What is Azure Site Recovery?

Azure Site Recovery is Microsoft's disaster recovery service. It helps replicate workloads to a secondary location and recover them when the primary location becomes unavailable.

It supports disaster recovery for supported Azure VMs, on-premises VMware and physical servers, and Hyper-V environments.

### Why Do We Use Azure Site Recovery?

- Protect applications from regional failures.
- Replicate workloads to a secondary region.
- Reduce application downtime.
- Perform planned failovers.
- Perform unplanned failovers.
- Test disaster recovery without disrupting production.
- Support business continuity.

### How Azure Site Recovery Works

Consider a production application running in East US.

The organization wants to protect it in West US.

1. Create or configure the required Site Recovery infrastructure.
2. Select the source VM.
3. Configure the target region.
4. Configure replication settings.
5. Start replication.
6. Monitor replication health.
7. Create a recovery plan.
8. Perform a test failover.
9. Perform an actual failover during a disaster.
10. Fail back when the primary environment is available and the recovery process supports it.

### Architecture

```text
              PRIMARY REGION
                  East US
                     |
              Production VM
                     |
                     |
              Azure Site Recovery
                     |
              Continuous Replication
                     |
                     |
              SECONDARY REGION
                  West US
                     |
                Replica VM
                     |
              Recovery Environment
```

### Important ASR Concepts

**Replication**

Copies changes from the source workload to the target location.

**Recovery Point**

Represents the replicated state of the workload at a particular point in time.

**Recovery Plan**

A collection of failover steps used to coordinate recovery of multiple machines and application tiers.

**Test Failover**

Tests disaster recovery by starting workloads in an isolated test environment without disrupting production replication.

**Failover**

Starts the workload in the recovery location.

**Failback**

Returns the workload to the original or designated primary location after recovery, following the supported reprotection and replication process.

### Azure Site Recovery vs Azure Backup

| Azure Backup | Azure Site Recovery |
|---|---|
| Protects data | Protects workload availability |
| Creates backup recovery points | Replicates workloads |
| Used for data restoration | Used for disaster recovery |
| Helps recover deleted or corrupted data | Helps recover services after outages |
| Example: Restore a VM from backup | Example: Run a replica VM in another region |

**Interview Point:** Azure Backup is not a replacement for Azure Site Recovery. They solve different problems and are often used together.

---

## 7. Disaster Recovery

### What is Disaster Recovery?

Disaster Recovery is a documented strategy and technical process for recovering systems after an unexpected failure.

Disasters can include:

- Azure region outages.
- Data center failures.
- Network failures.
- Ransomware attacks.
- Database corruption.
- Accidental deletion.
- Hardware failures.
- Human errors.

### Disaster Recovery Strategies

**1. Backup and Restore**

Back up data and restore it when required.

- Usually simpler and less expensive.
- Recovery can take longer.
- Suitable for workloads that can tolerate longer downtime.

**2. Pilot Light**

Keep essential infrastructure and data replication ready in a secondary region.

- Deploy or scale the remaining application components during a disaster.
- Lower running costs than a fully active secondary environment.
- Recovery requires additional deployment and scaling steps.

**3. Warm Standby**

Maintain a smaller but operational version of the production environment in another region.

- Faster recovery than backup and restore.
- Requires ongoing infrastructure costs.
- Capacity may need to be increased during failover.

**4. Active-Active**

Run production workloads in multiple regions simultaneously.

- Supports high availability and rapid regional recovery.
- Higher infrastructure and operational costs.
- Requires careful traffic management and data consistency design.

### Disaster Recovery Strategy Comparison

| Strategy | Cost | Recovery Speed |
|---|---|---|
| Backup and Restore | Low | Slower |
| Pilot Light | Low to Medium | Moderate |
| Warm Standby | Medium to High | Faster |
| Active-Active | High | Very Fast |

The actual recovery speed depends on application architecture, data replication, automation, and testing.

### Real-Time Scenario

A company hosts an e-commerce application in East US.

If East US becomes unavailable:
1. Detect the regional outage.
2. Evaluate the impact.
3. Initiate the DR process.
4. Fail over workloads to West US.
5. Update traffic routing using the configured traffic management solution.
6. Validate application and database connectivity.
7. Monitor the recovery environment.

---

## 8. Business Continuity

### What is Business Continuity?

Business Continuity is the ability of an organization to continue delivering essential services during and after unexpected disruptions.

It includes more than IT disaster recovery.

It covers:
- IT infrastructure.
- Business applications.
- Employees and operations.
- Communication.
- Data protection.
- Customer services.
- Business processes.

### Business Continuity vs Disaster Recovery

| Business Continuity | Disaster Recovery |
|---|---|
| Broader business strategy | IT recovery strategy |
| Focuses on continuing business operations | Focuses on restoring IT systems |
| Includes people, processes, and technology | Primarily includes infrastructure and applications |
| Includes DR as one component | Supports business continuity |

### Example

An organization experiences a regional Azure outage.

Its business continuity plan may include:
- Switching application traffic to another region.
- Informing customers about service availability.
- Enabling employees to use alternate systems.
- Restoring critical databases.
- Monitoring business transactions.
- Communicating recovery progress.

### DevOps Engineer Responsibilities

- Automate infrastructure deployment.
- Maintain backup and recovery configurations.
- Monitor application health.
- Maintain deployment documentation.
- Participate in DR testing.
- Validate applications after recovery.
- Maintain infrastructure as code in source control.

---

## 9. RPO and RTO

RPO and RTO are two of the most important disaster recovery concepts.

### What is RPO (Recovery Point Objective)?

RPO defines the maximum acceptable amount of data loss measured in time.

It answers:

**How much data can the organization afford to lose?**

Example:

If RPO is 15 minutes, the organization aims to recover data with no more than 15 minutes of data loss.

A smaller RPO generally requires more frequent backups or more frequent replication.

### What is RTO (Recovery Time Objective)?

RTO defines the maximum acceptable time to restore a service after an outage.

It answers:

**How long can the application remain unavailable?**

Example:

If RTO is 1 hour, the organization aims to restore the application within one hour after the disruption.

A smaller RTO generally requires more automation and ready-to-use recovery infrastructure.

### RPO vs RTO

| RPO | RTO |
|---|---|
| Recovery Point Objective | Recovery Time Objective |
| Measures acceptable data loss | Measures acceptable downtime |
| Time between recoverable data states | Time required to restore service |
| Focuses on data recovery | Focuses on service recovery |

### Example

Suppose an organization defines:

- RPO = 15 minutes
- RTO = 1 hour

This means:
- The organization aims to limit data loss to 15 minutes.
- The organization aims to restore the service within 1 hour.

### Visual Example

```text
Incident occurs
      |
      v
Data recovery point
      |
      |<------ RPO ------->
      |
Incident time
      |
      |<------------- RTO ------------>
      |
Service restored
```

### Practical Interview Scenario

**Question: How would you design a DR solution for an application with an RPO of 15 minutes and RTO of 1 hour?**

Answer:

I would first understand the application's dependencies and business requirements. Then I would configure replication to a secondary Azure region using Azure Site Recovery for supported VMs. I would also configure database replication or backup according to the data platform.

I would automate infrastructure deployment using Terraform or Bicep, configure traffic routing, create recovery plans, and regularly test failover. Finally, I would monitor replication health and validate that actual recovery meets the agreed RPO and RTO.

---

## 10. Geo-Redundancy

### What is Geo-Redundancy?

Geo-redundancy means maintaining copies of data or workloads in geographically separate locations to protect against regional failures.

Azure provides different storage redundancy options.

### Azure Storage Redundancy Options

**1. LRS – Locally Redundant Storage**

- Stores multiple copies within a single physical location in one region.
- Protects against certain local storage hardware failures.
- Does not protect against a regional outage.

**2. ZRS – Zone-Redundant Storage**

- Replicates data across availability zones within a region.
- Protects against failure of an individual availability zone.
- Does not provide cross-region replication by itself.

**3. GRS – Geo-Redundant Storage**

- Stores data redundantly in the primary region.
- Asynchronously replicates data to a secondary paired region.
- Provides protection against a regional outage.
- Secondary-region data is generally not directly readable until failover.

**4. GZRS – Geo-Zone-Redundant Storage**

- Uses zone redundancy in the primary region.
- Also asynchronously replicates data to a secondary region.
- Combines availability-zone protection and geographic protection.

### Storage Redundancy Comparison

| Option | Local Copies | Availability Zones | Secondary Region |
|---|---|---|---|
| LRS | Yes | No | No |
| ZRS | Yes | Yes | No |
| GRS | Yes | No | Yes |
| GZRS | Yes | Yes | Yes |

The exact redundancy capabilities and availability depend on the Azure region and storage account type.

### When Should We Use Geo-Redundancy?

Use geo-redundancy when:
- Applications are business-critical.
- Regional failures must be considered.
- Data must survive a regional outage.
- Business continuity requirements demand cross-region protection.

**Important:** Geo-redundant storage is not the same as a complete disaster recovery solution. Application infrastructure, databases, networking, identity, and traffic routing must also be considered.

---

## 11. Failover and Failback

### What is Failover?

Failover is the process of switching application workloads from a failed primary environment to a secondary recovery environment.

Example:

```text
Primary Region: East US
        |
    Region Failure
        |
        v
Failover Process
        |
        v
Secondary Region: West US
        |
   Application Running
```

### Types of Failover

**1. Planned Failover**

Used when the primary environment is still available and a controlled transition is possible.

Examples:
- Planned maintenance.
- Data center migration.
- Testing infrastructure changes.

**2. Unplanned Failover**

Used when the primary environment becomes unavailable unexpectedly.

Examples:
- Regional outage.
- Major infrastructure failure.
- Severe network disruption.

**3. Test Failover**

Used to validate the DR solution without affecting production workloads.

### What is Failback?

Failback is the process of returning workloads to the original primary environment or another designated production environment after the disaster has been resolved.

### Failover vs Failback

| Failover | Failback |
|---|---|
| Moves workloads to recovery environment | Returns workloads to primary or designated environment |
| Used during disaster or planned transition | Used after primary environment is ready |
| Restores service in secondary location | Restores the intended primary operating arrangement |

### Failover Process

1. Detect the failure.
2. Assess the incident.
3. Confirm the recovery point.
4. Initiate failover.
5. Start workloads in the secondary region.
6. Validate application services.
7. Redirect user traffic.
8. Monitor the recovered environment.

### Failback Process

1. Repair the original environment.
2. Re-establish replication in the required direction.
3. Synchronize data.
4. Validate the primary environment.
5. Plan the return operation.
6. Perform failback.
7. Verify application functionality.
8. Resume normal monitoring.

The exact steps depend on the workload and the replication technology.

---

## 12. Backup Restoration

### What is Backup Restoration?

Backup restoration is the process of recovering data, files, disks, databases, or complete virtual machines from a previously created backup.

### Common Restoration Scenarios

- Accidental file deletion.
- VM operating system corruption.
- Database corruption.
- Ransomware recovery.
- Application deployment failure.
- Data loss after a configuration change.

### Types of Restoration

**1. Full VM Restore**

Restores a complete virtual machine using a selected recovery point.

**2. Disk Restore**

Restores VM disks that can be used to recreate or repair a VM.

**3. File-Level Restore**

Restores individual files from a supported backup recovery point.

**4. Database Restore**

Restores databases using the backup solution configured for that database workload.

### Steps to Restore an Azure VM

1. Open Azure Portal.
2. Navigate to Recovery Services Vault.
3. Select Backup Items.
4. Select Azure Virtual Machine.
5. Select the protected VM.
6. Open the list of recovery points.
7. Select the required recovery point.
8. Choose the restore operation.
9. Configure the destination and required settings.
10. Start the restore job.
11. Monitor the restoration job.
12. Validate the restored VM and application.

### Monitoring Restore Jobs

Use Azure Portal to check:
- Restore job status.
- Start and completion time.
- Failure details.
- Recovery point information.
- Resource creation status.

### Best Practices

- Test restoration regularly.
- Keep documented recovery procedures.
- Verify application data after restoration.
- Monitor backup and restore jobs.
- Restrict access to backup resources.
- Protect backup copies against accidental deletion and malicious changes.

**Interview Point:** A successful backup job does not guarantee a successful recovery. Restoration testing is essential.

---

## 13. High Availability (HA)

### What is High Availability?

High Availability is the ability of an application or infrastructure to remain operational with minimal downtime, even when individual components fail.

The goal is to reduce service interruptions.

### Azure High Availability Features

- Availability Zones.
- Availability Sets.
- Azure Load Balancer.
- Application Gateway.
- Virtual Machine Scale Sets.
- Azure Kubernetes Service (AKS) with multiple nodes and suitable zone configuration.
- Azure SQL high availability features.
- Zone-redundant services where supported.

### Availability Sets

Availability Sets distribute VMs across fault domains and update domains within a data center infrastructure.

**Fault Domain:** A group of infrastructure components that share a common power and network arrangement.

**Update Domain:** A group of VMs that can be rebooted together during planned maintenance.

Availability Sets help reduce the impact of certain hardware and planned maintenance failures. They do not provide the same regional or zone-level protection as Availability Zones.

### Availability Zones

Availability Zones are physically separate locations within an Azure region.

They have independent power, cooling, and networking infrastructure.

Deploying application instances across multiple availability zones helps protect against an individual zone failure.

### Load Balancer

Azure Load Balancer distributes network traffic across healthy backend instances.

If one backend becomes unhealthy, health probes can help prevent traffic from being sent to that instance.

### Example HA Architecture

```text
              Users
                |
                v
         Azure Load Balancer
                |
       ---------------------
       |                   |
       v                   v
   Zone 1                Zone 2
   VM/App                VM/App
       |                   |
       ---------------------
                |
                v
          Database Tier
       (HA configured separately)
```

### High Availability vs Disaster Recovery

| High Availability | Disaster Recovery |
|---|---|
| Handles component failures | Handles major outages and disasters |
| Focuses on minimal downtime | Focuses on restoring services after disruption |
| Often implemented within a region | Often includes a secondary region |
| Uses zones, load balancing, scaling | Uses replication, backup, failover |
| Example: Multi-zone application | Example: Cross-region DR |

### Important Interview Point

High Availability does not eliminate the need for Disaster Recovery.

An application can be highly available within one Azure region but still be unavailable if the entire region experiences a major outage.

---

## 14. Backup and Disaster Recovery Best Practices

### Backup Best Practices

- Create backup policies based on business requirements.
- Schedule regular backups.
- Configure suitable retention periods.
- Monitor backup failures.
- Test restoration periodically.
- Use appropriate storage redundancy.
- Restrict access using Azure RBAC.
- Enable soft delete and other supported security protections.
- Keep backup data isolated from ordinary workload administration where practical.
- Document recovery procedures.

### Disaster Recovery Best Practices

- Define RPO and RTO for every critical application.
- Identify application dependencies.
- Configure cross-region replication where needed.
- Create recovery plans.
- Perform regular test failovers.
- Automate infrastructure deployment.
- Configure DNS or traffic routing for recovery.
- Monitor replication health.
- Document failover and failback procedures.
- Review DR plans after major application changes.

### Security Best Practices

- Follow the principle of least privilege.
- Use managed identities where supported.
- Protect vault access with appropriate RBAC.
- Enable supported immutability and soft-delete protections.
- Monitor administrative activities.
- Secure recovery credentials and keys.
- Avoid storing secrets in scripts or source repositories.

---

## 15. Azure Backup and DR Monitoring

As a DevOps Engineer, monitoring backup and disaster recovery operations is important.

### What Should We Monitor?

- Backup job success and failure.
- Backup policy compliance.
- Recovery point availability.
- Replication health.
- Replication lag.
- Vault security configuration.
- Restore job status.
- Failover test results.
- Recovery time.
- Backup storage consumption.

### Azure Monitoring Services

**Azure Monitor**

Used to monitor Azure resources and collect metrics and logs.

**Azure Monitor Alerts**

Used to notify teams when backup or replication conditions require attention, where the relevant signals and alert rules are configured.

**Recovery Services Vault Monitoring**

Provides backup job and protected item information.

**Azure Business Continuity Center**

Provides centralized visibility and management for supported business continuity and disaster recovery resources.

### Example Monitoring Scenario

A scheduled production VM backup fails.

As a DevOps Engineer:

1. Open the Recovery Services Vault.
2. Navigate to Backup Jobs.
3. Identify the failed job.
4. Check the detailed error message.
5. Verify VM connectivity and backup configuration.
6. Check permissions and resource health.
7. Resolve the issue.
8. Retry the backup if appropriate.
9. Confirm successful completion.
10. Configure monitoring and alerting to detect future failures.

---

## 16. Real-Time Production Scenario

### Scenario: Production Application Failure in Azure

Suppose a company runs a banking application in Azure.

Architecture:
- Azure Virtual Machines.
- Azure SQL Database.
- Azure Load Balancer.
- Recovery Services Vault.
- Azure Site Recovery.
- Azure Monitor.

The application is hosted in East US, and the organization has configured disaster recovery in West US.

A major outage affects the primary region.

### How Would You Handle It as a DevOps Engineer?

**Step 1: Identify the Issue**

- Check Azure Service Health.
- Check Azure Monitor alerts.
- Verify application availability.
- Identify whether the issue is application-level or region-level.

**Step 2: Assess the Impact**

- Identify affected VMs.
- Check database availability.
- Check network connectivity.
- Confirm business impact and recovery requirements.

**Step 3: Initiate Disaster Recovery**

- Follow the approved DR procedure.
- Use Azure Site Recovery to fail over supported replicated workloads.
- Select an appropriate recovery point.
- Start the recovery environment.

**Step 4: Validate the Application**

- Check VM health.
- Verify database connectivity.
- Validate application services.
- Test API endpoints.
- Check logs and monitoring dashboards.

**Step 5: Redirect Traffic**

- Update the configured traffic management or DNS routing solution.
- Ensure users reach the recovery environment.
- Validate end-to-end connectivity.

**Step 6: Monitor the Recovery Environment**

- Monitor CPU and memory.
- Monitor application errors.
- Check database performance.
- Validate business transactions.

**Step 7: Failback**

After the primary region becomes healthy:

- Reconfigure replication as required.
- Synchronize data.
- Plan the return operation.
- Perform failback.
- Validate production services.

**Step 8: Post-Incident Review**

- Document the incident.
- Analyze the root cause.
- Verify actual RPO and RTO.
- Identify improvement opportunities.
- Update DR documentation.

---

## 17. Azure Backup and DR Interview Questions and Answers

### Q1. What is Azure Backup?

Azure Backup is a cloud-based service that protects data and workloads by creating recovery points. It supports scheduled backups and restoration of supported resources such as Azure VMs and Azure Files.

### Q2. What is a Recovery Services Vault?

A Recovery Services Vault is an Azure management and storage entity used to manage backup data and recovery points for supported workloads. It is also used for Azure Site Recovery.

### Q3. What is Azure Site Recovery?

Azure Site Recovery is a disaster recovery service that replicates supported workloads to a secondary location and helps recover them during a failure.

### Q4. What is the difference between Azure Backup and Azure Site Recovery?

Azure Backup protects data through recovery points, while Azure Site Recovery replicates workloads to help restore application availability after a disaster.

### Q5. What is RPO?

RPO stands for Recovery Point Objective. It defines the maximum acceptable amount of data loss measured in time.

### Q6. What is RTO?

RTO stands for Recovery Time Objective. It defines the target maximum time required to restore a service after an outage.

### Q7. What is geo-redundancy?

Geo-redundancy means maintaining copies of data in geographically separate Azure regions to protect against regional failures.

### Q8. What is failover?

Failover is the process of switching workloads from a failed primary environment to a secondary recovery environment.

### Q9. What is failback?

Failback is the process of returning workloads to the original or designated primary environment after recovery.

### Q10. What is a backup policy?

A backup policy defines backup frequency, schedule, and retention settings.

### Q11. What is a test failover?

A test failover validates the disaster recovery solution in a test environment without disrupting production replication.

### Q12. What is the difference between HA and DR?

High Availability minimizes downtime during component failures, while Disaster Recovery restores workloads after major outages or disasters.

### Q13. Why is backup restoration testing important?

Because a successful backup operation does not guarantee that the data can be restored successfully. Restoration testing validates the recovery process.

### Q14. What is GRS?

GRS stands for Geo-Redundant Storage. It maintains redundant data in the primary region and asynchronously replicates it to a secondary region.

### Q15. What is GZRS?

GZRS stands for Geo-Zone-Redundant Storage. It combines zone redundancy in the primary region with asynchronous replication to a secondary region.

### Q16. Can Azure Backup replace Azure Site Recovery?

No. Azure Backup focuses on data protection and restoration, whereas Azure Site Recovery focuses on workload replication and disaster recovery. Both can be used together.

### Q17. How do you monitor Azure Backup failures?

I check backup jobs in the Recovery Services Vault, inspect error details, verify VM health and connectivity, check permissions and policies, and configure alerts for future failures.

### Q18. How would you reduce application downtime during a regional outage?

I would design a multi-region DR architecture, replicate critical workloads and data, automate infrastructure deployment, configure traffic routing, and regularly test failover against the required RTO and RPO.

### Q19. What is a Recovery Plan in Azure Site Recovery?

A Recovery Plan is a collection of coordinated recovery steps that helps fail over multiple workloads in the correct order. It can include groups, sequencing, and supported automation.

### Q20. What is the difference between LRS and ZRS?

LRS stores redundant copies within a single physical location, while ZRS replicates data across availability zones within a region.

---

## 18. Azure vs AWS Backup and Disaster Recovery

Since many DevOps roles require AWS knowledge, understand the equivalent services.

| Azure Service / Concept | AWS Equivalent |
|---|---|
| Azure Backup | AWS Backup |
| Recovery Services Vault | AWS Backup vault (conceptually similar) |
| Azure Site Recovery | AWS Elastic Disaster Recovery |
| Azure Storage LRS | S3 data stored with regional redundancy; not an exact equivalent |
| Azure Storage ZRS | S3 availability-zone resilience; not an exact equivalent |
| Azure Storage GRS | S3 Cross-Region Replication (different implementation) |
| Azure Storage GZRS | S3 Cross-Region Replication plus suitable regional architecture |
| Azure Monitor | Amazon CloudWatch |
| Azure Service Health | AWS Health |
| Availability Zones | AWS Availability Zones |
| Azure Load Balancer | Elastic Load Balancing |
| Azure Virtual Machines | Amazon EC2 |
| Azure SQL Database | Amazon RDS / Aurora (depending on workload) |
| Azure Site Recovery Recovery Plans | AWS DR orchestration and automation solutions |

**Important:** These are conceptual comparisons, not exact feature-to-feature replacements. Azure and AWS implement storage durability, replication, backup, and recovery differently.

### AWS CLI Example – List Backup Recovery Points

```bash
aws backup list-recovery-points-by-backup-vault \
  --backup-vault-name my-backup-vault
```

### AWS CLI Example – List Backup Jobs

```bash
aws backup list-backup-jobs
```

### AWS CLI Example – Start a Restore Job

```bash
aws backup start-restore-job \
  --recovery-point-arn <recovery-point-arn> \
  --metadata file://restore-metadata.json \
  --iam-role-arn <iam-role-arn>
```

The restore metadata depends on the resource type being restored.

---

## 19. Quick Revision – Important Interview Points

| Topic | Key Point |
|---|---|
| Azure Backup | Protects data and workloads |
| Recovery Services Vault | Manages backup data and recovery points for supported workloads |
| Backup Policy | Defines frequency and retention |
| VM Backup | Protects Azure Virtual Machines |
| Azure Site Recovery | Replicates workloads for disaster recovery |
| Disaster Recovery | Restores IT services after major failures |
| Business Continuity | Keeps essential business operations running |
| RPO | Maximum acceptable data loss measured in time |
| RTO | Target maximum service recovery time |
| Geo-Redundancy | Protects data across geographical locations |
| Failover | Switches workloads to recovery environment |
| Failback | Returns workloads to primary or designated environment |
| Backup Restoration | Recovers data or workloads from recovery points |
| High Availability | Minimizes downtime during component failures |
| LRS | Local redundancy |
| ZRS | Availability-zone redundancy |
| GRS | Cross-region replication |
| GZRS | Zone and cross-region redundancy |

## 20. Hands-On Practice Checklist

Practice these tasks in an Azure test subscription:

- [ ] Create a Resource Group.
- [ ] Create an Azure Virtual Machine.
- [ ] Create a Recovery Services Vault.
- [ ] Configure a VM backup policy.
- [ ] Enable VM backup.
- [ ] Run an on-demand backup.
- [ ] Check backup job status.
- [ ] View available recovery points.
- [ ] Restore a VM or disk in a test environment.
- [ ] Configure backup monitoring.
- [ ] Explore Azure Storage redundancy options.
- [ ] Understand Azure Site Recovery architecture.
- [ ] Configure replication for a supported test VM.
- [ ] Create a recovery plan.
- [ ] Perform a test failover.
- [ ] Understand the failback workflow.
- [ ] Document the application's RPO and RTO.

## Final Interview Preparation Advice

For an Azure DevOps Engineer interview, focus especially on:

1. Azure Backup vs Azure Site Recovery.
2. Recovery Services Vault and backup policies.
3. VM backup and restoration.
4. RPO vs RTO.
5. Failover vs failback.
6. LRS, ZRS, GRS, and GZRS.
7. High Availability vs Disaster Recovery.
8. Real-time production disaster recovery scenarios.
9. Backup monitoring and troubleshooting.
10. AWS equivalents such as AWS Backup and AWS Elastic Disaster Recovery.

**Practical interview tip:** Be ready to explain how you would protect a production application, restore a corrupted VM, and recover an application in another region while meeting the business RPO and RTO.
