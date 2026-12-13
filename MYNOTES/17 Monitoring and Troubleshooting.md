# 18. Monitoring and Troubleshooting – Azure DevOps Detailed Interview Notes

## 1. Introduction to Monitoring and Troubleshooting

Monitoring and troubleshooting are important responsibilities of an Azure DevOps Engineer.

Monitoring helps us continuously observe the health, availability, performance, and behavior of infrastructure and applications.

Troubleshooting is the process of identifying, analyzing, and resolving problems when something goes wrong.

As a DevOps Engineer, we monitor:

- Azure Virtual Machines
- Azure Kubernetes Service (AKS)
- Azure App Services
- Azure SQL and other databases
- Application performance
- CI/CD pipelines
- Docker containers
- Network connectivity
- CPU and memory utilization
- Application logs
- Infrastructure metrics
- Deployment status

### Why Is Monitoring Important?

1. Identify problems before users are affected.
2. Detect application failures.
3. Monitor infrastructure health.
4. Identify performance bottlenecks.
5. Track CPU and memory utilization.
6. Monitor application availability.
7. Detect failed deployments.
8. Configure alerts for critical events.
9. Reduce application downtime.
10. Improve production reliability.

### Monitoring vs Troubleshooting

| Monitoring | Troubleshooting |
|---|---|
| Continuously observes systems | Investigates identified problems |
| Collects metrics and logs | Analyzes metrics and logs |
| Detects abnormal behavior | Finds the root cause |
| Generates alerts | Implements corrective actions |
| Helps prevent incidents | Helps resolve incidents |

### Monitoring Workflow

```text
Infrastructure / Application
          |
          v
    Metrics and Logs
          |
          v
     Azure Monitor
          |
          v
  Log Analytics Workspace
          |
          v
     KQL Queries
          |
          v
   Dashboards and Alerts
          |
          v
      DevOps Team
          |
          v
  Troubleshooting / RCA
          |
          v
     Issue Resolution
```

---

# 2. Azure Monitor

## What Is Azure Monitor?

Azure Monitor is Microsoft's monitoring platform used to collect, analyze, and act on telemetry data from Azure resources, applications, and supported environments.

It helps monitor infrastructure performance, application availability, resource health, and operational activities.

### Why Do We Use Azure Monitor?

- Monitor Azure resources.
- Collect metrics and logs.
- Track CPU and memory utilization.
- Monitor VM performance.
- Monitor AKS clusters.
- Track application response times.
- Configure alerts.
- Create dashboards.
- Identify infrastructure failures.
- Troubleshoot production issues.

### Important Components of Azure Monitor

1. Metrics
2. Logs
3. Alerts
4. Log Analytics Workspace
5. Application Insights
6. Dashboards
7. Workbooks
8. Diagnostic Settings
9. Activity Logs

### Azure Monitor Architecture

```text
Azure Resources
      |
      +----------------------+
      |                      |
      v                      v
   Metrics                  Logs
      |                      |
      v                      v
Metric Database       Log Analytics
      |                 Workspace
      |                      |
      +----------+-----------+
                 |
                 v
           Azure Monitor
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Alerts   Dashboards  Workbooks
       |
       v
  Action Groups
       |
       v
 Notifications / Automation
```

### Example

Suppose a production VM experiences high CPU utilization.

Azure Monitor can:

1. Collect CPU metrics.
2. Display CPU utilization over time.
3. Evaluate an alert rule.
4. Trigger an alert when the configured threshold is reached.
5. Notify the DevOps team through an Action Group.
6. Help the engineer investigate the cause.

### Interview Questions

**Q1. What is Azure Monitor?**

Azure Monitor is a monitoring platform used to collect, analyze, and act on metrics and logs from Azure infrastructure and applications.

**Q2. What can you monitor using Azure Monitor?**

We can monitor virtual machines, AKS clusters, App Services, databases, application performance, network resources, and other supported services.

**Q3. What is the difference between monitoring and troubleshooting?**

Monitoring continuously observes system health and detects issues. Troubleshooting investigates those issues to identify and resolve their root causes.

---

# 3. Log Analytics Workspace

## What Is a Log Analytics Workspace?

A Log Analytics Workspace is an Azure resource used to collect, store, and analyze log data from different Azure resources and supported data sources.

It is commonly used with Azure Monitor Logs.

We can query collected log data using Kusto Query Language (KQL).

### Why Do We Use Log Analytics Workspace?

- Centralize log collection.
- Analyze application logs.
- Troubleshoot VM issues.
- Investigate AKS events and container logs.
- Monitor security events.
- Analyze resource activity.
- Create log-based alerts.
- Build operational reports.

### Examples of Logs Stored in a Workspace

- Application logs
- VM performance data
- Syslog data
- Windows event logs
- AKS container logs
- Kubernetes events
- Azure resource diagnostic logs
- Security-related logs from configured sources

The available data depends on which diagnostic settings, agents, and monitoring integrations are configured.

### Create a Log Analytics Workspace

```bash
az monitor log-analytics workspace create \
  --resource-group rg-monitoring \
  --workspace-name company-law \
  --location centralindia
```

### List Workspaces

```bash
az monitor log-analytics workspace list \
  --resource-group rg-monitoring \
  --output table
```

### Retrieve Workspace ID

```bash
az monitor log-analytics workspace show \
  --resource-group rg-monitoring \
  --workspace-name company-law \
  --query customerId \
  --output tsv
```

### How Does It Work?

1. Create a Log Analytics Workspace.
2. Configure Azure resources to send logs.
3. Enable diagnostic settings or supported monitoring integrations.
4. Open the Logs experience.
5. Select the correct workspace.
6. Execute KQL queries.
7. Analyze the results.
8. Create alerts or workbooks if required.

### Example

Suppose an application deployed on AKS is returning HTTP 500 errors.

We can collect container logs in a Log Analytics Workspace and query them to identify:

- Which application generated the error.
- When the error occurred.
- Which container generated the log.
- Whether the error is repeated.
- Whether a particular exception is responsible.

### Interview Questions

**Q1. What is a Log Analytics Workspace?**

It is a centralized Azure resource used to collect, store, and analyze log data from Azure resources and supported sources.

**Q2. Why do we use Log Analytics Workspace?**

We use it to centralize logs, troubleshoot application and infrastructure issues, run KQL queries, and create log-based alerts.

**Q3. What is the relationship between Azure Monitor and Log Analytics Workspace?**

Azure Monitor is the overall monitoring platform. Log Analytics Workspace is used by Azure Monitor Logs to store and analyze collected log data.

---

# 4. Application Insights

## What Is Application Insights?

Application Insights is an Application Performance Monitoring (APM) feature of Azure Monitor.

It helps monitor the performance, availability, failures, dependencies, and user requests of applications.

### Why Do We Use Application Insights?

- Monitor application response time.
- Track HTTP requests.
- Identify application exceptions.
- Monitor dependency calls.
- Track failed requests.
- Analyze application performance.
- Monitor application availability.
- Investigate application bottlenecks.

### Important Application Insights Features

**1. Application Requests**

Tracks incoming requests to an application.

Examples:

- HTTP GET requests
- HTTP POST requests
- API requests

**2. Dependencies**

Tracks calls made by the application to external services.

Examples:

- Database calls
- REST API calls
- External service requests
- Supported messaging dependencies

**3. Exceptions**

Tracks application exceptions and errors.

Example:

```text
NullPointerException
Database Connection Timeout
HTTP 500 Internal Server Error
```

**4. Application Performance**

Helps analyze:

- Request duration
- Dependency duration
- Failure rates
- Slow transactions
- Application bottlenecks

**5. Availability Tests**

Availability tests can periodically test whether an application endpoint is reachable and responding as expected.

### Example

Suppose a Java application deployed on Azure App Service is responding slowly.

Application Insights can help identify:

1. Which API endpoint is slow.
2. Average request duration.
3. Whether database calls are taking longer.
4. Whether exceptions are occurring.
5. Whether the problem is application-side or dependency-related.

### Application Insights Architecture

```text
User Request
     |
     v
Azure Application
     |
     v
Application Insights SDK / Agent
     |
     v
Azure Monitor
     |
     v
Application Telemetry
     |
     +------ Requests
     |
     +------ Dependencies
     |
     +------ Exceptions
     |
     +------ Traces
     |
     v
Performance Analysis
```

### Application Insights vs Azure Monitor

| Application Insights | Azure Monitor |
|---|---|
| Focuses on application performance monitoring | Provides broader infrastructure and application monitoring |
| Tracks requests and exceptions | Collects metrics and logs from many resource types |
| Monitors dependencies | Monitors VMs, networks, AKS, and other resources |
| Helps troubleshoot application issues | Helps troubleshoot infrastructure and operational issues |

### Interview Questions

**Q1. What is Application Insights?**

Application Insights is an APM feature of Azure Monitor used to monitor application performance, requests, dependencies, exceptions, and availability.

**Q2. How do you troubleshoot a slow application using Application Insights?**

I check request duration, failed requests, dependency calls, exceptions, and performance details to identify the component responsible for the delay.

**Q3. What is dependency tracking?**

Dependency tracking monitors calls made by an application to external services, such as databases, APIs, and other supported services.

---

# 5. Azure Monitor Metrics

## What Are Azure Monitor Metrics?

Azure Monitor Metrics are numerical measurements collected from Azure resources over time.

They help understand the health and performance of infrastructure and applications.

### Examples of Metrics

| Resource | Metrics |
|---|---|
| Virtual Machine | CPU percentage, network bytes, disk operations |
| App Service | Requests, response time, HTTP errors |
| AKS | Node CPU, memory, and supported cluster metrics |
| Storage Account | Transactions, availability, latency |
| Load Balancer | Data path availability, health probe status |
| Database | CPU utilization, storage, connections |

### Why Do We Use Metrics?

- Monitor resource performance.
- Identify high CPU utilization.
- Detect memory pressure where metrics are available.
- Monitor network throughput.
- Track request volume.
- Configure threshold-based alerts.
- Analyze resource behavior over time.

### Example: CPU Utilization

Suppose a VM normally uses 30% CPU but suddenly reaches 95%.

We can use Azure Monitor Metrics to:

1. View CPU percentage.
2. Check the time when CPU increased.
3. Compare CPU usage with network and disk metrics.
4. Investigate processes running on the VM.
5. Configure an alert for sustained high CPU.

### Metrics vs Logs

| Metrics | Logs |
|---|---|
| Numerical time-series data | Detailed event and diagnostic records |
| Useful for performance monitoring | Useful for troubleshooting and investigation |
| Usually queried using metric tools | Queried using KQL in Log Analytics |
| Example: CPU = 90% | Example: Application connection timeout |
| Efficient for dashboards and threshold alerts | Useful for detailed analysis |

### Interview Questions

**Q1. What are Azure Monitor Metrics?**

They are numerical measurements collected over time to monitor the performance and health of Azure resources.

**Q2. What is the difference between metrics and logs?**

Metrics provide numerical performance measurements, while logs provide detailed event and diagnostic information.

**Q3. How do you monitor high CPU utilization?**

I open Azure Monitor Metrics, select the VM, check CPU percentage over the required time range, and configure an alert if CPU remains above an agreed threshold.

---

# 6. Azure Monitor Logs

## What Are Azure Monitor Logs?

Azure Monitor Logs are records collected from applications, infrastructure, and Azure resources.

They are stored in a Log Analytics Workspace or other supported destinations and can be queried using KQL.

### Why Do We Use Logs?

- Troubleshoot application failures.
- Investigate deployment issues.
- Analyze VM events.
- Monitor AKS workloads.
- Identify HTTP errors.
- Investigate authentication failures.
- Track resource activity.
- Perform root cause analysis.

### Types of Log Data

1. Application logs
2. System logs
3. Security logs
4. Container logs
5. Audit logs
6. Network logs
7. Diagnostic logs

### Example

Suppose an application is returning HTTP 500 errors.

We can inspect the application logs to identify:

- Error message
- Timestamp
- Application component
- Exception details
- Request information
- Related dependency failure

### Common Log Analytics Tables

| Table | Purpose |
|---|---|
| AzureActivity | Azure control-plane activity records |
| Heartbeat | Heartbeat records from connected agents |
| Perf | Performance data collected through supported agent configurations |
| Syslog | Linux system logs collected through supported configurations |
| Event | Windows event logs collected through supported configurations |
| ContainerLogV2 | Container log data when the relevant AKS monitoring configuration is enabled |
| KubePodInventory | Kubernetes pod inventory data when collected |
| AppRequests | Application request telemetry |
| AppExceptions | Application exception telemetry |
| AppDependencies | Application dependency telemetry |

Not every table exists in every workspace. Table availability depends on the configured data sources and monitoring setup.

### Interview Questions

**Q1. What are Azure Monitor Logs?**

Azure Monitor Logs are diagnostic and event records collected from infrastructure, applications, and Azure resources for querying and troubleshooting.

**Q2. How do you analyze Azure logs?**

I open the Log Analytics Workspace, select the relevant tables, write KQL queries, filter by time and resource, and investigate the results.

---

# 7. Kusto Query Language (KQL)

## What Is KQL?

Kusto Query Language (KQL) is a query language used to analyze log data in Azure Monitor Logs, Log Analytics, and other Microsoft data services that support KQL.

It helps filter, search, aggregate, and analyze large volumes of telemetry data.

### Why Do We Use KQL?

- Search application errors.
- Find failed requests.
- Analyze VM performance.
- Investigate AKS pod logs.
- Identify repeated exceptions.
- Calculate average response time.
- Group logs by application.
- Create log-based alerts.

### Basic KQL Structure

```kusto
TableName
| where Condition
| project ColumnName
| summarize Aggregation
| order by ColumnName desc
```

KQL uses the pipe `|` operator to pass results from one operation to the next.

### Important KQL Operators

| Operator | Purpose |
|---|---|
| where | Filters records |
| project | Selects columns |
| extend | Creates calculated columns |
| summarize | Aggregates data |
| count | Counts records |
| order by | Sorts records |
| top | Returns top records |
| distinct | Returns unique values |
| take | Returns a limited number of records |
| render | Visualizes query results |
| join | Combines data from multiple tables |

### Example 1: Get All Azure Activity Records

```kusto
AzureActivity
| take 10
```

### Example 2: Find Failed Azure Activities

```kusto
AzureActivity
| where ActivityStatusValue == "Failure"
| project TimeGenerated, ResourceGroup, OperationNameValue, ActivityStatusValue
| order by TimeGenerated desc
```

### Example 3: Find Application Exceptions

```kusto
AppExceptions
| order by TimeGenerated desc
| take 20
```

### Example 4: Count Application Exceptions

```kusto
AppExceptions
| summarize ExceptionCount = count()
```

### Example 5: Find Failed Application Requests

```kusto
AppRequests
| where Success == false
| project TimeGenerated, Name, ResultCode, DurationMs
| order by TimeGenerated desc
```

### Example 6: Calculate Average Response Time

```kusto
AppRequests
| summarize AverageResponseTime = avg(DurationMs)
```

### Example 7: Find HTTP 500 Errors

```kusto
AppRequests
| where ResultCode startswith "5"
| project TimeGenerated, Name, ResultCode, DurationMs
| order by TimeGenerated desc
```

### Example 8: Count Requests by Result Code

```kusto
AppRequests
| summarize RequestCount = count() by ResultCode
| order by RequestCount desc
```

### Example 9: Find Errors in the Last 24 Hours

```kusto
AppExceptions
| where TimeGenerated > ago(24h)
| project TimeGenerated, ExceptionType, ProblemId
| order by TimeGenerated desc
```

### Example 10: Find Application Errors by Time

```kusto
AppExceptions
| summarize ErrorCount = count() by bin(TimeGenerated, 1h)
| render timechart
```

### Example 11: Find Container Logs

When the ContainerLogV2 table is available:

```kusto
ContainerLogV2
| where TimeGenerated > ago(1h)
| project TimeGenerated, PodName, ContainerName, LogMessage
| order by TimeGenerated desc
```

### Example 12: Find Errors in Container Logs

```kusto
ContainerLogV2
| where TimeGenerated > ago(24h)
| where LogMessage contains "error"
| project TimeGenerated, PodName, ContainerName, LogMessage
| order by TimeGenerated desc
```

### Example 13: Find Kubernetes Pod Inventory

When the KubePodInventory table is available:

```kusto
KubePodInventory
| summarize PodCount = count() by ClusterName, Namespace
| order by PodCount desc
```

### Example 14: Find VM Heartbeats

```kusto
Heartbeat
| where TimeGenerated > ago(1h)
| summarize LastHeartbeat = max(TimeGenerated) by Computer
| order by LastHeartbeat desc
```

### Example 15: Find High CPU Usage

When the relevant VM performance data is collected in the Perf table:

```kusto
Perf
| where ObjectName == "Processor"
| where CounterName == "% Processor Time"
| summarize AverageCPU = avg(CounterValue) by Computer
| order by AverageCPU desc
```

The exact performance counters depend on the operating system and collection configuration.

### Important KQL Concepts

**where**

Filters records.

```kusto
AppExceptions
| where TimeGenerated > ago(1h)
```

**project**

Selects required columns.

```kusto
AzureActivity
| project TimeGenerated, ResourceGroup, OperationNameValue
```

**summarize**

Aggregates records.

```kusto
AppRequests
| summarize TotalRequests = count()
```

**extend**

Creates a calculated column.

```kusto
AppRequests
| extend DurationSeconds = DurationMs / 1000
```

**join**

Combines data from multiple tables based on a matching column.

### KQL Interview Questions

**Q1. What is KQL?**

KQL is a query language used to analyze and retrieve information from log data in Azure Monitor and Log Analytics.

**Q2. What is the difference between where and project?**

`where` filters rows based on conditions. `project` selects the columns that should appear in the output.

**Q3. What is summarize in KQL?**

Summarize performs aggregation operations such as count, sum, average, minimum, and maximum.

**Q4. How do you find application errors from the last 24 hours?**

```kusto
AppExceptions
| where TimeGenerated > ago(24h)
| order by TimeGenerated desc
```

**Q5. How do you find failed HTTP requests?**

```kusto
AppRequests
| where Success == false
| project TimeGenerated, Name, ResultCode
```

**Q6. What is the use of ago() in KQL?**

The `ago()` function returns a datetime relative to the current UTC time. For example, `ago(1h)` represents one hour ago.

---

# 8. Activity Logs

## What Are Azure Activity Logs?

Azure Activity Logs provide information about control-plane operations performed on Azure resources.

They help track who performed an operation, what operation was performed, when it happened, and whether it succeeded or failed.

### Why Do We Use Activity Logs?

- Track resource creation.
- Track resource deletion.
- Monitor configuration changes.
- Investigate failed deployment operations.
- Identify who modified a resource.
- Support auditing and incident investigation.

### Examples

- Virtual Machine created.
- Virtual Machine stopped.
- Network Security Group modified.
- Resource Group deleted.
- Role assignment created.
- Storage Account configuration changed.

### Important Activity Log Categories

- Administrative
- Security
- Service Health
- Resource Health
- Alert

Available categories and record details depend on the Azure Activity Log schema and service.

### Example: Query Activity Logs

```kusto
AzureActivity
| where TimeGenerated > ago(24h)
| project TimeGenerated, Caller, OperationNameValue, ActivityStatusValue
| order by TimeGenerated desc
```

### Find Failed Operations

```kusto
AzureActivity
| where ActivityStatusValue == "Failure"
| project TimeGenerated, Caller, OperationNameValue, ResourceGroup
| order by TimeGenerated desc
```

### Activity Logs vs Resource Logs

| Activity Logs | Resource Logs |
|---|---|
| Record control-plane operations | Record service-specific operations and events |
| Show resource management activities | Show what happens inside a resource or service |
| Example: VM created | Example: Storage request failed |
| Available at Azure subscription level | Collected through supported resource diagnostic settings |

### Interview Questions

**Q1. What are Azure Activity Logs?**

Azure Activity Logs record control-plane operations performed on Azure resources, including creation, deletion, updates, and other management activities.

**Q2. How do you identify who deleted an Azure resource?**

I check the Activity Log for the resource or resource group, filter for deletion operations, and inspect the caller, timestamp, operation, and status.

**Q3. What is the difference between Activity Logs and Resource Logs?**

Activity Logs track Azure management operations. Resource Logs capture service-specific diagnostic events generated by supported Azure resources.

---

# 9. Diagnostic Settings

## What Are Diagnostic Settings?

Diagnostic Settings are configurations that control how supported Azure resources send their platform logs and metrics to monitoring destinations.

### Why Do We Use Diagnostic Settings?

- Collect resource logs.
- Centralize monitoring data.
- Send logs to Log Analytics.
- Archive logs in Storage Accounts.
- Stream supported logs to Event Hubs.
- Support auditing and troubleshooting.

### Diagnostic Setting Destinations

1. Log Analytics Workspace
2. Storage Account
3. Event Hubs
4. Supported partner solutions

### Example

Suppose an organization wants to monitor Key Vault operations.

We can configure diagnostic settings to send supported Key Vault audit logs to a Log Analytics Workspace.

Then we can query those logs for operational and security investigations.

### Configure Diagnostic Settings Using Azure CLI

Example for a resource that supports the selected diagnostic categories:

```bash
az monitor diagnostic-settings create \
  --name send-to-law \
  --resource "<RESOURCE_ID>" \
  --workspace "<LOG_ANALYTICS_WORKSPACE_RESOURCE_ID>" \
  --logs '[{"categoryGroup":"allLogs","enabled":true}]'
```

Not every resource supports the same categories or category groups. Check the resource's available diagnostic categories before configuring the setting.

### List Available Diagnostic Categories

```bash
az monitor diagnostic-settings categories list \
  --resource "<RESOURCE_ID>" \
  --output table
```

### Interview Questions

**Q1. What are Diagnostic Settings?**

Diagnostic Settings configure how supported Azure resources export platform logs and metrics to destinations such as Log Analytics, Storage Accounts, and Event Hubs.

**Q2. Why are Diagnostic Settings important?**

They help centralize resource logs for monitoring, troubleshooting, auditing, and security investigations.

**Q3. Are diagnostic settings enabled automatically for every resource?**

No. The required diagnostic settings and log categories often need to be configured for each supported resource.

---

# 10. Alerts and Alert Rules

## What Are Azure Monitor Alerts?

Azure Monitor Alerts notify teams when monitoring data indicates that a condition requiring attention has occurred.

They help detect issues before they cause major service disruption.

### Why Do We Use Alerts?

- Detect high CPU utilization.
- Detect memory pressure where monitored.
- Detect application failures.
- Detect VM availability problems.
- Detect high response time.
- Detect failed requests.
- Detect resource health problems.
- Notify the support team.

### Types of Azure Monitor Alerts

**1. Metric Alerts**

Triggered when a metric meets a configured condition.

Example:

VM CPU utilization is greater than 85% for a defined evaluation period.

**2. Log Search Alerts**

Triggered when a scheduled log query returns results or meets a configured threshold.

Example:

More than 10 application exceptions occur within five minutes.

**3. Activity Log Alerts**

Triggered by specified control-plane events.

Example:

A production resource group is deleted or a critical role assignment is changed.

**4. Smart Detection and Related Application Alerts**

Application Insights and Azure Monitor provide additional capabilities for detecting abnormal application behavior, depending on the configuration and supported features.

### Important Alert Rule Components

- Scope
- Signal
- Condition
- Evaluation frequency
- Lookback period
- Threshold
- Severity
- Action Group

### Example: High CPU Alert

Suppose we want an alert when VM CPU exceeds 85%.

Configuration:

| Setting | Example |
|---|---|
| Resource | Production VM |
| Signal | Percentage CPU |
| Condition | Greater than |
| Threshold | 85 |
| Evaluation | 5 minutes |
| Severity | 2 - Warning |
| Action Group | DevOps Email Notification |

These are example values; production thresholds should be based on workload behavior and service requirements.

### Azure CLI Example

```bash
az monitor metrics alert create \
  --name high-cpu-alert \
  --resource-group rg-monitoring \
  --scopes "<VM_RESOURCE_ID>" \
  --condition "avg Percentage CPU > 85" \
  --description "Alert when VM CPU exceeds 85 percent"
```

### Interview Questions

**Q1. What is an Azure Monitor Alert?**

An Azure Monitor Alert notifies users or automation systems when a defined metric, log query, or activity condition is met.

**Q2. What are the types of alerts?**

Common types include metric alerts, log search alerts, and activity log alerts.

**Q3. How do you configure a CPU alert?**

I select the VM, choose the Percentage CPU metric, configure the threshold and evaluation period, set the severity, and associate an Action Group.

---

# 11. Action Groups

## What Is an Action Group?

An Action Group is a reusable collection of notification and automation actions that can be triggered by Azure Monitor Alerts.

It defines what should happen when an alert is triggered.

### Why Do We Use Action Groups?

- Send email notifications.
- Send SMS notifications where supported.
- Trigger voice notifications where supported.
- Invoke supported webhooks.
- Trigger Azure Functions or Logic Apps through supported integrations.
- Notify operations teams.
- Automate incident-response workflows.

### Example

Suppose a production VM CPU alert is triggered.

The Action Group can:

1. Send an email to the DevOps team.
2. Notify the support team through a configured integration.
3. Trigger an automation workflow.
4. Initiate incident-management processing.

### Action Group Workflow

```text
Azure Monitor Alert
        |
        v
    Action Group
        |
   +----+----+
   |    |    |
   v    v    v
 Email SMS Webhook
        |
        v
   DevOps Team
```

### Interview Questions

**Q1. What is an Action Group?**

An Action Group is a reusable collection of notification and automation actions triggered by Azure Monitor Alerts.

**Q2. What is the difference between an Alert Rule and an Action Group?**

An Alert Rule defines when an alert should be triggered. An Action Group defines what actions should happen when the alert is triggered.

---

# 12. Dashboards

## What Are Azure Dashboards?

Azure Dashboards provide a visual representation of important Azure resource metrics, logs, and operational information.

They help teams monitor system health from a centralized view.

### Why Do We Use Dashboards?

- Monitor production infrastructure.
- Display CPU and memory usage.
- Track application response times.
- View resource availability.
- Monitor AKS clusters.
- Display alert status.
- View important operational metrics.

### Example Dashboard Components

A DevOps dashboard may contain:

| Dashboard Widget | Information |
|---|---|
| VM CPU | CPU utilization |
| VM Availability | VM status |
| AKS Nodes | Node health |
| Application Requests | Request volume |
| HTTP Failures | Failed requests |
| Application Response Time | Request duration |
| Alerts | Active alert status |
| Storage | Capacity and transaction metrics |

### Example

A production monitoring dashboard can display:

- VM CPU utilization
- VM availability
- AKS node status
- Pod health
- Application request count
- HTTP 500 errors
- Response time
- Active alerts

This helps the team quickly identify unusual behavior.

### Interview Questions

**Q1. What are Azure Dashboards?**

Azure Dashboards are customizable visual interfaces used to display important metrics, logs, and monitoring information from Azure resources.

**Q2. Why are dashboards useful for DevOps teams?**

They provide a centralized view of infrastructure and application health, allowing engineers to quickly identify operational issues.

---

# 13. Workbooks

## What Are Azure Workbooks?

Azure Workbooks are interactive reporting and analysis tools in Azure Monitor.

They combine metrics, logs, parameters, visualizations, and text to create detailed monitoring reports.

### Why Do We Use Workbooks?

- Create interactive reports.
- Analyze infrastructure performance.
- Combine multiple monitoring sources.
- Build operational views.
- Investigate application behavior.
- Provide customized monitoring reports.

### Workbook Features

- Charts
- Tables
- Text
- Parameters
- KQL queries
- Metrics
- Interactive filters
- Conditional formatting

### Dashboard vs Workbook

| Dashboard | Workbook |
|---|---|
| Provides a visual overview | Provides detailed interactive analysis |
| Displays tiles and charts | Combines queries, text, parameters, and visualizations |
| Useful for quick monitoring | Useful for detailed investigation |
| Can contain pinned monitoring visualizations | Supports richer reporting and filtering |

### Example

A workbook for AKS monitoring can include:

- Cluster CPU usage.
- Node memory usage.
- Pod restart counts.
- Namespace-level resource usage.
- Container errors.
- Kubernetes events.

### Interview Questions

**Q1. What are Azure Workbooks?**

Azure Workbooks are interactive reporting tools that combine metrics, logs, charts, and text to analyze monitoring data.

**Q2. What is the difference between a Dashboard and a Workbook?**

Dashboards provide a quick visual overview, while Workbooks support detailed interactive analysis using queries, parameters, and visualizations.

---

# 14. VM Monitoring

## What Is Azure VM Monitoring?

VM Monitoring is the process of observing the health, performance, availability, and resource utilization of Azure Virtual Machines.

### Important VM Metrics

- CPU percentage
- Memory utilization, when collected through the required monitoring solution
- Disk read and write operations
- Disk latency
- Network incoming bytes
- Network outgoing bytes
- VM availability
- Heartbeat status

### VM Monitoring Tools

- Azure Monitor
- VM Insights
- Log Analytics Workspace
- Azure Monitor Metrics
- Azure Monitor Alerts
- Azure Activity Logs
- Azure Resource Health

### VM Insights

VM Insights provides monitoring capabilities for supported virtual machines.

It helps analyze:

- VM performance
- CPU usage
- Memory usage
- Disk performance
- Network activity
- Process and dependency information, where configured

The required agent and data collection configuration depend on the operating system and monitoring feature.

### How to Troubleshoot a High CPU VM

1. Open Azure Portal.
2. Navigate to Virtual Machines.
3. Select the affected VM.
4. Open Monitoring or Metrics.
5. Check CPU utilization.
6. Check memory and disk data if collected.
7. Review logs and heartbeat information.
8. Connect to the VM if authorized.
9. Identify resource-intensive processes.
10. Take corrective action.

### Linux VM Commands

Check CPU and memory:

```bash
top
```

Check memory:

```bash
free -h
```

Check disk usage:

```bash
df -h
```

Check disk I/O:

```bash
iostat
```

Check running processes:

```bash
ps aux --sort=-%cpu | head
```

Check system logs:

```bash
journalctl -xe
```

### Windows VM Commands

Check running processes:

```powershell
Get-Process | Sort-Object CPU -Descending
```

Check memory:

```powershell
Get-CimInstance Win32_OperatingSystem |
Select-Object TotalVisibleMemorySize,FreePhysicalMemory
```

### Interview Questions

**Q1. How do you monitor Azure Virtual Machines?**

I use Azure Monitor Metrics, VM Insights, Log Analytics, and alerts to monitor CPU, memory, disk, network, heartbeat, and availability.

**Q2. How do you troubleshoot a VM with high CPU usage?**

I check Azure Monitor CPU metrics, connect to the VM, identify resource-intensive processes using tools such as top or Task Manager, review logs, and investigate the workload causing high CPU utilization.

**Q3. What is VM Insights?**

VM Insights provides monitoring capabilities for virtual machines, including performance and dependency information where the required data collection is configured.

---

# 15. AKS Monitoring

## What Is AKS Monitoring?

AKS Monitoring is the process of monitoring the health, performance, availability, and behavior of Kubernetes clusters and their workloads.

### Why Do We Monitor AKS?

- Monitor cluster health.
- Monitor node utilization.
- Monitor pod health.
- Detect pod restarts.
- Identify CrashLoopBackOff.
- Detect ImagePullBackOff.
- Monitor CPU and memory usage.
- Analyze container logs.
- Investigate deployment failures.
- Monitor Kubernetes events.

### Important AKS Monitoring Components

1. Azure Monitor
2. Azure Monitor managed service for Prometheus
3. Azure Managed Grafana
4. Container Insights
5. Log Analytics Workspace
6. Kubernetes Events
7. Container Logs
8. Metrics and Alerts

The exact monitoring configuration depends on which AKS monitoring features are enabled.

### Container Insights

Container Insights helps monitor containerized workloads and Kubernetes environments.

It can provide information about:

- Cluster health
- Node utilization
- Pod utilization
- Container performance
- Container logs
- Kubernetes events

### Important AKS Metrics

| Metric | Description |
|---|---|
| Node CPU | CPU utilization of Kubernetes nodes |
| Node Memory | Memory utilization of nodes |
| Pod CPU | CPU usage of pods |
| Pod Memory | Memory usage of pods |
| Pod Restart Count | Number of container restarts |
| Node Status | Node health and readiness |
| Pod Status | Pod lifecycle state |
| Container Logs | Application logs from containers |

### Useful Kubernetes Commands

Get cluster credentials:

```bash
az aks get-credentials \
  --resource-group rg-aks \
  --name aks-dev
```

Check nodes:

```bash
kubectl get nodes
```

Check pods:

```bash
kubectl get pods -A
```

Check deployments:

```bash
kubectl get deployments -A
```

Check services:

```bash
kubectl get services -A
```

Check pod details:

```bash
kubectl describe pod <POD_NAME> -n <NAMESPACE>
```

Check container logs:

```bash
kubectl logs <POD_NAME> -n <NAMESPACE>
```

Check previous container logs:

```bash
kubectl logs <POD_NAME> -n <NAMESPACE> --previous
```

Check resource usage:

```bash
kubectl top nodes
kubectl top pods -A
```

`kubectl top` requires the Kubernetes Metrics API to be available, typically through Metrics Server.

### AKS Monitoring Architecture

```text
AKS Cluster
    |
    +------ Nodes
    |
    +------ Pods
    |
    +------ Containers
    |
    +------ Kubernetes Events
    |
    v
Azure Monitor / Prometheus
    |
    v
Log Analytics / Metrics
    |
    +------ Container Insights
    |
    +------ Azure Managed Grafana
    |
    v
Alerts and Dashboards
```

### Interview Questions

**Q1. How do you monitor AKS clusters?**

I use Azure Monitor, Container Insights, Log Analytics, and Prometheus-based metrics to monitor nodes, pods, CPU, memory, container logs, and Kubernetes events.

**Q2. How do you troubleshoot a pod in CrashLoopBackOff?**

I check the pod status, describe the pod, inspect current and previous container logs, review events, verify environment variables, secrets, resource limits, and application startup configuration.

**Q3. What is Container Insights?**

Container Insights is an Azure Monitor capability used to collect and analyze monitoring data from supported Kubernetes clusters and container workloads.

**Q4. How do you check pod CPU and memory usage?**

```bash
kubectl top pods -A
```

**Q5. What is the difference between Prometheus and Log Analytics?**

Prometheus is commonly used for time-series metrics collection and querying. Log Analytics is used to store and analyze logs using KQL. Both can contribute to Kubernetes monitoring.

---

# 16. Application Performance Monitoring

## What Is Application Performance Monitoring (APM)?

Application Performance Monitoring is the process of tracking application behavior, performance, availability, and errors.

It helps identify slow requests, application failures, dependency problems, and performance bottlenecks.

### Important APM Metrics

1. Response time
2. Request count
3. Error rate
4. Throughput
5. Dependency duration
6. Exception count
7. Availability
8. Database response time
9. Application latency

### Four Golden Signals

The four golden signals are commonly used to monitor services.

**1. Latency**

Time taken to process a request.

Example: An API takes 3 seconds to return a response.

**2. Traffic**

How much demand the application is receiving.

Example: 1,000 requests per minute.

**3. Errors**

The number or percentage of failed requests.

Example: HTTP 500 errors.

**4. Saturation**

How much of the available system capacity is being used.

Example: CPU or memory usage is approaching its limit.

### Application Insights for APM

Application Insights helps monitor:

- Requests
- Dependencies
- Exceptions
- Response times
- Application availability
- Distributed traces, where configured

### Example: Slow API Troubleshooting

Suppose an API is taking 5 seconds to respond.

Steps:

1. Open Application Insights.
2. Check request duration.
3. Identify the slow API.
4. Review dependency calls.
5. Check database response time.
6. Review application exceptions.
7. Identify the bottleneck.
8. Fix the application or dependency issue.
9. Verify performance after deployment.

### Interview Questions

**Q1. What is APM?**

APM is the process of monitoring application performance, availability, requests, errors, dependencies, and response times.

**Q2. What are the four golden signals?**

Latency, traffic, errors, and saturation.

**Q3. How do you identify a slow API?**

I use Application Insights to check request duration, dependency calls, exceptions, and distributed traces to identify where the delay occurs.

---

# 17. Pipeline Logs

## What Are Pipeline Logs?

Pipeline Logs contain detailed information about the execution of CI/CD pipeline tasks and stages.

They help engineers understand what happened during a build or deployment.

### Why Do We Use Pipeline Logs?

- Identify failed tasks.
- Debug build issues.
- Investigate deployment failures.
- Check authentication errors.
- Verify command execution.
- Review test results.
- Identify missing dependencies.
- Understand pipeline execution flow.

### Types of Pipeline Logs

1. Job logs
2. Task logs
3. Build logs
4. Test logs
5. Deployment logs
6. Agent logs
7. Debug logs

### How to Check Pipeline Logs in Azure DevOps

1. Open Azure DevOps.
2. Select the required project.
3. Open Pipelines.
4. Select the pipeline.
5. Open the failed pipeline run.
6. Select the failed stage or job.
7. Open the failed task.
8. Review the error message.
9. Check the logs before and after the failure.
10. Identify the root cause.

### Example Pipeline Logs

```text
Starting: Maven Build

[INFO] Scanning for projects...
[INFO] Building ecommerce-app

[ERROR] Failed to execute goal

BUILD FAILURE

Error:
Could not resolve dependencies
```

Possible root causes:

- Maven repository unavailable.
- Incorrect dependency version.
- Network issue.
- Authentication failure.
- Invalid `pom.xml`.

### Enable Debug Logging

Azure Pipelines supports the `System.Debug` variable.

Example:

```yaml
variables:
  System.Debug: true
```

Debug logs provide additional execution details. Use them carefully because verbose logs can expose sensitive information if scripts or tools print credentials.

### Interview Questions

**Q1. What are pipeline logs?**

Pipeline logs contain execution details from CI/CD stages, jobs, and tasks. They help identify build and deployment failures.

**Q2. How do you troubleshoot a failed pipeline?**

I identify the failed stage and task, review the error message, inspect the surrounding logs, verify configuration and dependencies, reproduce the issue where possible, and apply the fix.

---

# 18. Failed Pipeline Troubleshooting

## What Is Pipeline Troubleshooting?

Pipeline troubleshooting is the process of identifying and resolving failures during CI/CD pipeline execution.

### Common Pipeline Failure Reasons

1. Incorrect YAML syntax.
2. Missing pipeline variables.
3. Invalid service connections.
4. Expired credentials.
5. Permission issues.
6. Network connectivity problems.
7. Build agent problems.
8. Missing tools.
9. Incorrect task versions.
10. Repository access issues.
11. Dependency download failures.
12. Incorrect artifact paths.

### Troubleshooting Steps

**Step 1: Identify the Failed Stage**

Check whether the failure occurred during:

- Source checkout
- Build
- Test
- Code analysis
- Docker build
- Image push
- Deployment

**Step 2: Identify the Failed Task**

Open the failed job and task logs.

**Step 3: Check the Error Message**

Look for:

- Authentication failed
- Permission denied
- Command not found
- File not found
- Timeout
- Dependency resolution failure

**Step 4: Validate Configuration**

Check:

- YAML syntax
- Variables
- Service connections
- Repository permissions
- Agent pool
- Environment configuration

**Step 5: Reproduce the Issue**

Run the failing command locally or in a controlled environment when possible.

**Step 6: Fix and Rerun**

Apply the correction and rerun the pipeline.

### Example: Authentication Failure

Error:

```text
Authentication failed
401 Unauthorized
```

Possible reasons:

- Expired token.
- Invalid credentials.
- Incorrect service connection.
- Missing permissions.
- Incorrect tenant or subscription.

Resolution:

1. Validate the service connection.
2. Check the identity configuration.
3. Verify the required RBAC permissions.
4. Renew or replace credentials if required.
5. Rerun the pipeline.

### Example: Agent Failure

Error:

```text
No agent found in the pool
```

Possible reasons:

- Incorrect agent pool.
- No available agents.
- Agent offline.
- Agent does not meet job demands.

Resolution:

1. Check agent pool configuration.
2. Verify agent status.
3. Check agent capabilities.
4. Confirm that the pipeline uses the correct pool.
5. Check parallel-job availability.

### Interview Questions

**Q1. How do you troubleshoot a failed Azure DevOps pipeline?**

I first identify the failed stage and task, review the logs, identify the error, validate variables and service connections, check permissions and dependencies, and rerun the pipeline after fixing the issue.

**Q2. What are common pipeline failures?**

Common failures include YAML syntax errors, authentication issues, missing dependencies, agent problems, incorrect variables, network issues, and deployment configuration errors.

---

# 19. Build Failure Troubleshooting

## What Is a Build Failure?

A build failure occurs when the CI process cannot successfully compile, package, or validate application code.

### Common Build Failures

1. Compilation errors.
2. Missing dependencies.
3. Incorrect JDK or runtime version.
4. Invalid Maven configuration.
5. Unit test failures.
6. Incorrect Dockerfile.
7. Insufficient disk space.
8. Network issues.
9. Incorrect build commands.
10. Missing environment variables.

### Example: Maven Build Failure

Command:

```bash
mvn clean package
```

Error:

```text
Failed to execute goal
Compilation failure
```

Troubleshooting:

1. Check the compilation error.
2. Verify the JDK version.
3. Check the Maven version.
4. Validate `pom.xml`.
5. Verify dependencies.
6. Check source-code errors.
7. Run the build locally.
8. Rerun the pipeline.

### Check Java Version

```bash
java -version
```

### Check Maven Version

```bash
mvn -version
```

### Example: Dependency Resolution Failure

Error:

```text
Could not resolve dependencies
```

Possible causes:

- Repository unavailable.
- Incorrect dependency version.
- Network connectivity issue.
- Repository authentication issue.
- Proxy configuration problem.

Resolution:

1. Validate dependency coordinates.
2. Check repository availability.
3. Verify network connectivity.
4. Check repository credentials.
5. Retry the build.

### Example: Docker Build Failure

Command:

```bash
docker build -t ecommerce-app:v1 .
```

Common reasons:

- Dockerfile not found.
- Incorrect COPY path.
- Missing build files.
- Invalid Dockerfile instruction.
- Dependency download failure.
- Docker daemon unavailable.
- Insufficient disk space.

Troubleshooting commands:

```bash
docker version
docker info
docker images
docker system df
```

### Interview Questions

**Q1. How do you troubleshoot a Maven build failure?**

I review the Maven error logs, verify the Java and Maven versions, check the `pom.xml`, validate dependencies, and run the build locally to reproduce the issue.

**Q2. What causes Docker build failures?**

Common causes include an invalid Dockerfile, missing files, incorrect COPY paths, dependency download failures, Docker daemon problems, and insufficient disk space.

---

# 20. Deployment Failure Troubleshooting

## What Is a Deployment Failure?

A deployment failure occurs when an application cannot be successfully deployed to its target environment.

Examples:

- Azure App Service deployment fails.
- AKS deployment fails.
- Kubernetes pods do not start.
- Docker image cannot be pulled.
- Application health checks fail.
- Deployment authentication fails.

### Common Deployment Failures

1. Incorrect deployment configuration.
2. Invalid Kubernetes YAML.
3. ImagePullBackOff.
4. CrashLoopBackOff.
5. Missing ConfigMap.
6. Missing Secret.
7. Insufficient CPU or memory.
8. RBAC permission issues.
9. Network connectivity problems.
10. Application startup failure.

### Troubleshooting Deployment in AKS

**Step 1: Check Pods**

```bash
kubectl get pods -n dev
```

**Step 2: Describe the Pod**

```bash
kubectl describe pod <POD_NAME> -n dev
```

**Step 3: Check Logs**

```bash
kubectl logs <POD_NAME> -n dev
```

**Step 4: Check Previous Logs**

```bash
kubectl logs <POD_NAME> -n dev --previous
```

**Step 5: Check Deployment**

```bash
kubectl get deployment -n dev
```

**Step 6: Check Events**

```bash
kubectl get events -n dev --sort-by=.lastTimestamp
```

**Step 7: Verify Image**

```bash
kubectl describe pod <POD_NAME> -n dev
```

Check whether the image name, tag, and registry are correct.

### Common Kubernetes Deployment Errors

| Error | Possible Cause |
|---|---|
| ImagePullBackOff | Image missing, wrong tag, or registry authentication problem |
| CrashLoopBackOff | Application repeatedly crashes |
| Pending | Insufficient resources or scheduling constraints |
| CreateContainerConfigError | Missing ConfigMap, Secret, or invalid configuration |
| ErrImagePull | Image pull operation failed |
| OOMKilled | Container exceeded its memory limit |
| Readiness probe failed | Application is not passing its readiness check |

### Interview Questions

**Q1. How do you troubleshoot an AKS deployment failure?**

I check deployment and pod status, describe the affected pod, inspect container logs and events, verify image availability, check ConfigMaps and Secrets, and validate resource limits and health probes.

**Q2. What is ImagePullBackOff?**

ImagePullBackOff occurs when Kubernetes cannot pull the requested container image and retries with increasing delays.

**Q3. What is CrashLoopBackOff?**

CrashLoopBackOff indicates that a container repeatedly starts and exits, so Kubernetes waits before attempting another restart.

**Q4. How do you troubleshoot OOMKilled?**

I check container memory limits, inspect memory usage, review application logs, identify memory leaks or excessive consumption, and adjust resources or application behavior as appropriate.

---

# 21. Network Troubleshooting

## What Is Network Troubleshooting?

Network troubleshooting is the process of identifying and resolving connectivity problems between applications, servers, cloud resources, and external systems.

### Common Network Issues

1. DNS resolution failure.
2. Firewall blocking traffic.
3. NSG rule blocking traffic.
4. Incorrect IP address.
5. Incorrect route table.
6. Port not listening.
7. Load balancer health probe failure.
8. Private DNS resolution issue.
9. TLS certificate problem.
10. Network timeout.

### Important Network Troubleshooting Commands

**1. ping**

Checks basic IP connectivity where ICMP is permitted.

```bash
ping google.com
```

**2. curl**

Tests HTTP or HTTPS connectivity.

```bash
curl -I https://example.com
```

**3. nslookup**

Checks DNS resolution.

```bash
nslookup example.com
```

**4. traceroute**

Checks the network path on Linux.

```bash
traceroute example.com
```

On Windows:

```powershell
tracert example.com
```

**5. netstat**

Checks listening ports and network connections.

```bash
netstat -tulnp
```

**6. ss**

Checks sockets and listening ports on Linux.

```bash
ss -tulnp
```

**7. telnet**

Tests whether a TCP port can be reached if the tool is installed.

```bash
telnet <HOST> 443
```

**8. nc**

Tests TCP connectivity.

```bash
nc -zv <HOST> 443
```

### Azure Network Troubleshooting Tools

- Network Watcher
- IP Flow Verify
- Connection Troubleshoot
- Next Hop
- NSG diagnostics
- Connection Monitor
- Azure Firewall logs
- Load Balancer health probes

### Example: Application Cannot Connect to Database

Suppose an application cannot connect to an Azure database.

Troubleshooting:

1. Check the database hostname.
2. Validate DNS resolution.
3. Verify the destination port.
4. Check NSG rules.
5. Check firewall rules.
6. Verify Private Endpoint DNS if used.
7. Check database availability.
8. Validate application credentials.
9. Review application logs.
10. Test connectivity from the application environment.

### Interview Questions

**Q1. How do you troubleshoot network connectivity issues?**

I check DNS resolution, IP connectivity, listening ports, firewall rules, NSGs, routing, and application logs. I also use Azure Network Watcher tools where appropriate.

**Q2. What is Network Watcher?**

Azure Network Watcher provides tools to monitor, diagnose, and troubleshoot network connectivity in Azure.

**Q3. What is the difference between NSG and route table?**

NSG controls which network traffic is allowed or denied. A route table controls where network traffic is forwarded.

**Q4. How do you troubleshoot DNS issues?**

I use nslookup or dig to verify DNS resolution, check DNS records and private DNS zone links, and validate the configured DNS servers.

---

# 22. Container Troubleshooting

## What Is Container Troubleshooting?

Container troubleshooting is the process of identifying and resolving problems related to Docker containers, images, runtime configuration, networking, storage, and Kubernetes workloads.

### Common Container Issues

1. Container exits immediately.
2. Container keeps restarting.
3. Image not found.
4. Image pull authentication failure.
5. Application port not exposed or published correctly.
6. Container cannot connect to another service.
7. Volume mount failure.
8. Permission denied.
9. Container runs out of memory.
10. Application startup failure.

### Important Docker Troubleshooting Commands

**1. List Running Containers**

```bash
docker ps
```

**2. List All Containers**

```bash
docker ps -a
```

**3. Check Container Logs**

```bash
docker logs <CONTAINER_ID>
```

**4. Follow Container Logs**

```bash
docker logs -f <CONTAINER_ID>
```

**5. Inspect Container**

```bash
docker inspect <CONTAINER_ID>
```

**6. Check Container Resource Usage**

```bash
docker stats
```

**7. Execute a Command Inside a Container**

```bash
docker exec -it <CONTAINER_ID> /bin/sh
```

**8. Check Images**

```bash
docker images
```

**9. Check Docker Networks**

```bash
docker network ls
```

**10. Check Docker Volumes**

```bash
docker volume ls
```

### Example: Container Exits Immediately

Command:

```bash
docker ps -a
```

Output:

```text
CONTAINER ID   IMAGE          STATUS
123abc         ecommerce:v1   Exited (1)
```

Troubleshooting:

1. Check container logs.
2. Inspect the exit code.
3. Validate the CMD and ENTRYPOINT.
4. Verify environment variables.
5. Check application configuration.
6. Confirm that required dependencies are available.

### Example: Container Cannot Connect to Database

Troubleshooting:

1. Verify the database hostname.
2. Check whether the database is running.
3. Check the Docker network.
4. Validate the port.
5. Check firewall rules.
6. Verify credentials.
7. Check DNS resolution from the container.

### Container Troubleshooting in Kubernetes

```bash
kubectl get pods -A
kubectl describe pod <POD_NAME> -n <NAMESPACE>
kubectl logs <POD_NAME> -n <NAMESPACE>
kubectl logs <POD_NAME> -n <NAMESPACE> --previous
kubectl get events -n <NAMESPACE>
kubectl top pods -n <NAMESPACE>
```

### Common Kubernetes Container Problems

| Problem | Troubleshooting |
|---|---|
| CrashLoopBackOff | Check current and previous logs, startup command, and configuration |
| ImagePullBackOff | Verify image name, tag, registry access, and image pull permissions |
| OOMKilled | Check memory usage and container memory limits |
| Pending | Check node resources, taints, tolerations, and scheduling constraints |
| Readiness probe failed | Check application startup, health endpoint, and probe settings |
| Liveness probe failed | Check application health and probe configuration |

### Interview Questions

**Q1. How do you troubleshoot a Docker container that is not starting?**

I check `docker ps -a`, inspect the container logs, verify the image, inspect the container configuration, and check the application startup command and environment variables.

**Q2. How do you troubleshoot a container running out of memory?**

I check Docker stats or Kubernetes resource metrics, inspect application logs, review memory limits, and investigate memory leaks or excessive memory consumption.

**Q3. How do you check logs from a previous Kubernetes container instance?**

```bash
kubectl logs <POD_NAME> --previous -n <NAMESPACE>
```

**Q4. What is the difference between Docker logs and Kubernetes logs?**

Docker logs show the output of a Docker container. Kubernetes logs are retrieved through Kubernetes tooling and provide access to container output from pods managed by the cluster.

---

# 23. End-to-End Monitoring Scenario

## Scenario: Production Application Deployed on AKS Is Slow

Suppose an organization runs a Java application on AKS.

Users report that the application is responding slowly and sometimes returning HTTP 500 errors.

As a DevOps Engineer, we need to investigate the issue.

### Step 1: Check Application Insights

Check:

- Request duration.
- Failed request percentage.
- HTTP 500 responses.
- Application exceptions.
- Dependency response time.

### Step 2: Check Azure Monitor

Check:

- AKS node CPU.
- Node memory.
- Pod CPU.
- Pod memory.
- Cluster health.
- Resource availability.

### Step 3: Check Log Analytics

Use KQL to identify application exceptions.

```kusto
AppExceptions
| where TimeGenerated > ago(1h)
| order by TimeGenerated desc
```

### Step 4: Check Failed Requests

```kusto
AppRequests
| where TimeGenerated > ago(1h)
| where Success == false
| project TimeGenerated, Name, ResultCode, DurationMs
| order by TimeGenerated desc
```

### Step 5: Check Kubernetes Pods

```bash
kubectl get pods -A
```

### Step 6: Check Pod Logs

```bash
kubectl logs <POD_NAME> -n production
```

### Step 7: Check Pod Events

```bash
kubectl describe pod <POD_NAME> -n production
```

### Step 8: Identify Root Cause

Possible findings:

- Database queries are taking too long.
- Pods are reaching memory limits.
- Application is repeatedly restarting.
- CPU usage is too high.
- A downstream API is unavailable.
- A recent deployment introduced a bug.

### Step 9: Fix the Issue

Depending on the root cause:

- Optimize application queries.
- Fix application code.
- Increase resources when justified.
- Correct the configuration.
- Restore a previous application version.
- Resolve network or dependency issues.

### Step 10: Verify and Monitor

- Confirm application health.
- Check response times.
- Verify error rates.
- Monitor pod restarts.
- Review alerts.
- Document the root cause and corrective action.

---

# 24. Monitoring and Troubleshooting Interview Questions

### Q1. What is Azure Monitor?

Azure Monitor is a platform used to collect and analyze metrics and logs from Azure resources and applications.

### Q2. What is Log Analytics Workspace?

It is a centralized workspace used to collect and analyze logs using KQL.

### Q3. What is Application Insights?

Application Insights is an APM feature used to monitor application requests, dependencies, exceptions, response times, and availability.

### Q4. What is KQL?

KQL is a query language used to retrieve and analyze log data.

### Q5. What is the difference between metrics and logs?

Metrics are numerical measurements such as CPU utilization. Logs are detailed records of events, errors, and operations.

### Q6. What are Activity Logs?

Activity Logs record control-plane operations performed on Azure resources, such as creation, deletion, and modification.

### Q7. What are Diagnostic Settings?

Diagnostic Settings configure how supported Azure resources export logs and metrics to monitoring destinations.

### Q8. What are Azure Monitor Alerts?

Alerts notify users or automation systems when defined monitoring conditions are met.

### Q9. What is an Action Group?

An Action Group defines the notifications and automation actions that should happen when an alert is triggered.

### Q10. What is the difference between a Dashboard and a Workbook?

A Dashboard provides a quick visual overview, while a Workbook supports interactive analysis using queries, parameters, and visualizations.

### Q11. How do you monitor AKS?

I use Azure Monitor, Container Insights, Prometheus-based metrics, Log Analytics, and Kubernetes commands to monitor nodes, pods, containers, events, and application logs.

### Q12. How do you troubleshoot CrashLoopBackOff?

I check pod details, current and previous logs, Kubernetes events, application startup configuration, environment variables, secrets, probes, and resource limits.

### Q13. How do you troubleshoot ImagePullBackOff?

I verify the image name and tag, registry availability, authentication, image pull permissions, and Kubernetes image pull configuration.

### Q14. How do you troubleshoot high CPU on an Azure VM?

I check CPU metrics in Azure Monitor, connect to the VM, identify resource-intensive processes, review system logs, and investigate the application or workload causing high utilization.

### Q15. How do you troubleshoot a slow application?

I check Application Insights request duration, failed requests, dependency calls, exceptions, and infrastructure metrics. I then identify the bottleneck and validate the fix.

### Q16. How do you troubleshoot a failed Azure DevOps pipeline?

I identify the failed stage and task, inspect pipeline logs, check configuration, credentials, permissions, dependencies, and agent availability, then fix and rerun the pipeline.

### Q17. What is the difference between Azure Monitor and Application Insights?

Azure Monitor provides broad monitoring for Azure infrastructure and applications. Application Insights focuses on application performance monitoring.

### Q18. What is the difference between Azure Monitor and Log Analytics?

Azure Monitor is the overall monitoring platform. Log Analytics is the log analysis capability that uses workspaces and KQL.

### Q19. What are the four golden signals?

Latency, traffic, errors, and saturation.

### Q20. What is root cause analysis?

Root Cause Analysis (RCA) is the process of identifying the underlying reason for an incident rather than only fixing its visible symptoms.

---

# 25. Important Monitoring and Troubleshooting Commands

## Azure CLI

Create Log Analytics Workspace:

```bash
az monitor log-analytics workspace create \
  --resource-group rg-monitoring \
  --workspace-name company-law \
  --location centralindia
```

List Workspaces:

```bash
az monitor log-analytics workspace list \
  --output table
```

List Diagnostic Settings:

```bash
az monitor diagnostic-settings list \
  --resource "<RESOURCE_ID>"
```

List Available Diagnostic Categories:

```bash
az monitor diagnostic-settings categories list \
  --resource "<RESOURCE_ID>"
```

List Activity Logs:

```bash
az monitor activity-log list \
  --resource-group rg-monitoring
```

## Kubernetes Commands

```bash
kubectl get nodes
kubectl get pods -A
kubectl get deployments -A
kubectl get services -A
kubectl describe pod <POD_NAME> -n <NAMESPACE>
kubectl logs <POD_NAME> -n <NAMESPACE>
kubectl logs <POD_NAME> -n <NAMESPACE> --previous
kubectl get events -n <NAMESPACE>
kubectl top nodes
kubectl top pods -A
```

## Linux Commands

```bash
top
free -h
df -h
du -sh *
ps aux
journalctl -xe
systemctl status <SERVICE_NAME>
ss -tulnp
curl -I https://example.com
nslookup example.com
```

## Docker Commands

```bash
docker ps
docker ps -a
docker logs <CONTAINER_ID>
docker inspect <CONTAINER_ID>
docker stats
docker images
docker network ls
docker volume ls
```

---

# 26. Quick Revision – Monitoring and Troubleshooting

| Topic | Key Point |
|---|---|
| Azure Monitor | Overall monitoring platform |
| Log Analytics Workspace | Centralized log storage and analysis |
| Application Insights | Application performance monitoring |
| Azure Monitor Metrics | Numerical performance measurements |
| Azure Monitor Logs | Detailed event and diagnostic records |
| KQL | Query language for log analysis |
| Activity Logs | Azure control-plane activity |
| Diagnostic Settings | Export resource logs and metrics |
| Alerts | Detect defined monitoring conditions |
| Action Groups | Define alert notifications and actions |
| Dashboards | Visual monitoring overview |
| Workbooks | Interactive monitoring reports |
| VM Monitoring | CPU, memory, disk, network, and availability |
| AKS Monitoring | Nodes, pods, containers, events, and logs |
| APM | Application performance and availability monitoring |
| Pipeline Logs | CI/CD execution information |
| Failed Pipeline Troubleshooting | Identify failed stages, tasks, and root causes |
| Build Failure Troubleshooting | Resolve compilation, dependency, and build errors |
| Deployment Troubleshooting | Investigate deployment and runtime failures |
| Network Troubleshooting | Diagnose DNS, connectivity, routing, and firewall issues |
| Container Troubleshooting | Investigate image, runtime, resource, and application problems |

---

# 27. Practical Interview Preparation Priority

For an Azure DevOps Engineer or AWS DevOps Engineer interview, prioritize these topics:

1. Azure Monitor architecture.
2. Azure Monitor Metrics vs Logs.
3. Log Analytics Workspace.
4. Application Insights and APM.
5. KQL queries for application errors.
6. Activity Logs and Diagnostic Settings.
7. Alerts and Action Groups.
8. VM monitoring and high CPU troubleshooting.
9. AKS monitoring and Container Insights.
10. Kubernetes CrashLoopBackOff and ImagePullBackOff troubleshooting.
11. Azure DevOps pipeline log analysis.
12. Build and deployment failure troubleshooting.
13. Network troubleshooting commands.
14. Docker container troubleshooting.
15. Root Cause Analysis (RCA).

## AWS Equivalent Services – Interview Comparison

| Azure | AWS Equivalent |
|---|---|
| Azure Monitor | Amazon CloudWatch |
| Log Analytics Workspace | CloudWatch Logs |
| Application Insights | CloudWatch Application Signals / AWS X-Ray and related observability tools |
| Azure Monitor Metrics | CloudWatch Metrics |
| Azure Monitor Logs | CloudWatch Logs |
| KQL | CloudWatch Logs Insights query language |
| Azure Activity Logs | AWS CloudTrail |
| Diagnostic Settings | CloudWatch Logs and metric delivery integrations |
| Azure Monitor Alerts | CloudWatch Alarms |
| Action Groups | CloudWatch alarm actions / Amazon SNS |
| Azure Dashboards | CloudWatch Dashboards |
| Azure Workbooks | CloudWatch dashboards and related observability views |
| AKS Monitoring | EKS Monitoring |
| Container Insights | CloudWatch Container Insights |
| Azure VM Monitoring | EC2 Monitoring |

**Interview tip:** If you have experience with CloudWatch, Prometheus, Grafana, Loki, or ELK, connect those concepts to Azure Monitor, Log Analytics, Application Insights, and KQL. Explain the monitoring objective first, then the Azure service used to achieve it.

**Important:** Effective monitoring is not just collecting metrics and logs. A DevOps Engineer must understand what to monitor, establish useful alert thresholds, investigate failures, identify root causes, implement fixes, and verify that the application has recovered.
