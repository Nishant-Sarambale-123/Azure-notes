# **Azure DevOps Fundamentals – Complete Interview Notes**

These notes cover Azure DevOps fundamentals from beginner to advanced level, with practical examples, commands, real-world DevOps scenarios, and interview questions. They are useful for both Azure DevOps Engineer and AWS DevOps Engineer interviews.

## **1. What is Azure DevOps?**

**Azure DevOps** is a Microsoft platform that provides tools to manage the complete software development lifecycle (SDLC).

It helps development and operations teams collaborate, manage source code, automate builds, deploy applications, track work items, execute tests, and manage packages.

### **Main features of Azure DevOps**

Azure DevOps provides six major services:

| Service               | Purpose                                                            |
| --------------------- | ------------------------------------------------------------------ |
| Azure Boards          | Work management, Agile planning, tasks, bugs, and user stories     |
| Azure Repos           | Source code management using Git or TFVC                           |
| Azure Pipelines       | CI/CD automation for building, testing, and deploying applications |
| Azure Test Plans      | Manual and exploratory testing                                     |
| Azure Artifacts       | Package management for Maven, npm, NuGet, Python, and more         |
| Azure DevOps Services | Cloud platform that brings these services together                 |

### **Real-time example**

Suppose a development team is building a Java application.

1. Developers write Java code.
2. They push code into Azure Repos.
3. Azure Pipelines automatically triggers a CI pipeline.
4. Maven builds the application.
5. SonarQube performs code-quality analysis.
6. Docker builds a container image.
7. The image is pushed to Azure Container Registry (ACR).
8. A CD pipeline deploys the application to AKS.
9. Azure Boards tracks development tasks and bugs.

**Interview answer:**

Azure DevOps is a Microsoft DevOps platform that provides services such as Boards, Repos, Pipelines, Test Plans, and Artifacts. It helps automate the software delivery lifecycle, from source code management to continuous integration and continuous deployment.

## **2. Azure DevOps Services vs Azure DevOps Server**

Azure DevOps is available in two deployment models:

- Azure DevOps Services
- Azure DevOps Server

### **Azure DevOps Services**

Azure DevOps Services is Microsoft's cloud-based DevOps platform.

It is hosted and managed by Microsoft.

**Features:**

- No infrastructure installation required.
- Accessible through a web browser.
- Microsoft manages platform updates and maintenance.
- Supports cloud-based CI/CD.
- Integrates with Azure, AWS, Kubernetes, GitHub, and other tools.
- Supports Microsoft-hosted agents and self-hosted agents.

Example:

A company uses Azure DevOps Services to manage repositories and deploy applications to AKS without maintaining its own Azure DevOps application server.

### **Azure DevOps Server**

Azure DevOps Server is an on-premises version of Azure DevOps.

Organizations install and maintain it on their own infrastructure.

**Features:**

- Installed on company-managed servers.
- Requires infrastructure and maintenance.
- Organizations control upgrades and configuration.
- Can be integrated with internal enterprise systems.
- Suitable for organizations with strict data-location or network requirements.

### **Comparison**

| Feature        | Azure DevOps Services                 | Azure DevOps Server                            |
| -------------- | ------------------------------------- | ---------------------------------------------- |
| Hosting        | Microsoft cloud                       | On-premises                                    |
| Infrastructure | Managed by Microsoft                  | Managed by organization                        |
| Installation   | Not required                          | Required                                       |
| Updates        | Microsoft-managed                     | Organization-managed                           |
| Accessibility  | Internet or configured network access | Usually corporate network or configured access |
| Maintenance    | Lower operational effort              | Higher operational effort                      |
| Scalability    | Cloud-managed                         | Depends on infrastructure                      |
| Best for       | Cloud-first organizations             | Organizations requiring on-premises control    |

**Interview question: What is the difference between Azure DevOps Services and Server?**

Azure DevOps Services is a cloud-based platform managed by Microsoft, whereas Azure DevOps Server is installed and maintained on an organization's own infrastructure. Services reduces infrastructure management, while Server provides more control over the hosting environment.

## **3. Azure DevOps vs GitHub**

Both Azure DevOps and GitHub are widely used for software development and DevOps automation.

### **Azure DevOps**

Azure DevOps provides an integrated set of services for enterprise software development.

Its main services include:

- Boards
- Repos
- Pipelines
- Test Plans
- Artifacts

It is useful when an organization wants integrated work tracking, source control, CI/CD, testing, and package management.

### **GitHub**

GitHub is primarily a Git-based source code hosting and collaboration platform.

It provides:

- Git repositories
- Pull requests
- Issues and project management
- GitHub Actions
- GitHub Packages
- Code security features
- Collaboration and code reviews

### **Comparison**

| Feature            | Azure DevOps                              | GitHub                               |
| ------------------ | ----------------------------------------- | ------------------------------------ |
| Source control     | Azure Repos                               | GitHub Repositories                  |
| CI/CD              | Azure Pipelines                           | GitHub Actions                       |
| Work tracking      | Azure Boards                              | Issues and Projects                  |
| Package management | Azure Artifacts                           | GitHub Packages                      |
| Testing            | Azure Test Plans                          | Integrations and other testing tools |
| Code review        | Pull Requests                             | Pull Requests                        |
| Integration        | Microsoft ecosystem and third-party tools | Broad developer ecosystem            |
| Best suited for    | Integrated enterprise DevOps workflows    | Code collaboration and automation    |

### **Can we use GitHub with Azure DevOps?**

Yes.

For example:

1. Store source code in GitHub.
2. Configure Azure Pipelines to connect to GitHub.
3. Trigger a pipeline whenever a developer pushes code.
4. Build the application using Maven.
5. Build and push a Docker image.
6. Deploy the application to AKS.

**Interview answer:**

Azure DevOps and GitHub both support Git repositories and CI/CD. Azure DevOps offers an integrated suite with Boards, Repos, Pipelines, Test Plans, and Artifacts. GitHub focuses on source code collaboration and provides GitHub Actions for automation. Both platforms can be integrated into the same DevOps workflow.

## **4. Azure DevOps Organization**

An **Azure DevOps Organization** is the top-level container used to manage projects, users, permissions, billing, and organization-level settings.

It provides a central place to manage an organization's development activities.

### **Key responsibilities**

- Create and manage projects.
- Manage users and access.
- Configure permissions.
- Manage billing and usage.
- Configure organization-level policies.
- Manage extensions.
- Configure security settings.

### **Example**

Suppose a company named ABC Technologies uses Azure DevOps.

It creates an organization:

`https://dev.azure.com/abctechnologies`

Inside this organization, it creates multiple projects:

- Banking-Application
- E-Commerce
- Payment-Gateway
- Infrastructure-Automation

Each project can have its own repositories, pipelines, boards, and artifacts.

### **Organization hierarchy**

```
Azure DevOps Organization
          |
          |---- Project 1
          |       |---- Boards
          |       |---- Repos
          |       |---- Pipelines
          |       |---- Test Plans
          |       |---- Artifacts
          |
          |---- Project 2
          |       |---- Boards
          |       |---- Repos
          |       |---- Pipelines
          |
          |---- Project 3
                  |---- Boards
                  |---- Repos
                  |---- Pipelines
```

**Interview question: What is an Azure DevOps Organization?**

An Azure DevOps Organization is the top-level administrative boundary used to manage projects, users, permissions, billing, and organization settings.

## **5. Azure DevOps Projects**

A **Project** is a logical container inside an Azure DevOps organization.

It contains the resources required for a particular application, product, or team.

### **Project components**

- Boards
- Repositories
- Pipelines
- Test Plans
- Artifacts
- Project-level permissions
- Service connections
- Agent pools and pipeline configurations

### **Example**

A banking organization creates a project called `Banking-Application`.

Inside this project:

- Developers store Java code in Azure Repos.
- Azure Boards tracks development tasks.
- Azure Pipelines builds and deploys the application.
- Azure Artifacts stores Maven packages.
- Test Plans manages manual testing.

### **Project creation steps**

1. Open Azure DevOps.
2. Select the organization.
3. Click **New Project**.
4. Enter the project name.
5. Select visibility: Private or Public.
6. Choose the version control system, generally Git.
7. Select a work item process such as Agile or Scrum.
8. Click Create.

### **Project visibility**

| Type    | Description                                      |
| ------- | ------------------------------------------------ |
| Private | Only authorized users can access the project     |
| Public  | Anyone can view supported public project content |

**Interview question: Can one organization contain multiple projects?**

Yes. An Azure DevOps organization can contain multiple projects. Each project can manage its own repositories, pipelines, boards, permissions, and other development resources.

## **6. Azure Boards**

**Azure Boards** is a work management service used to plan, track, and manage software development activities.

It helps teams follow Agile, Scrum, and Kanban methodologies.

### **Main components**

**1. Work Items**

Work items represent individual units of work.

Examples:

- Epic
- Feature
- User Story
- Product Backlog Item
- Task
- Bug
- Issue

**2. Boards**

Boards provide a visual representation of work items and their progress.

Typical Kanban columns:

```
New → Active → Resolved → Closed
```

**3. Backlogs**

Backlogs help teams prioritize and organize upcoming work.

**4. Sprints**

Sprints are fixed development periods during which teams complete planned work.

**5. Queries**

Queries help users search and filter work items.

### **Example**

Suppose the team is developing a banking application.

Azure Boards contains:

| Work Item  | Example                              |
| ---------- | ------------------------------------ |
| Epic       | Banking Application                  |
| Feature    | User Authentication                  |
| User Story | As a user, I want to log in securely |
| Task       | Develop login API                    |
| Bug        | Login API returns HTTP 500           |

### **How DevOps engineers use Azure Boards**

A DevOps engineer may receive tasks such as:

- Create CI/CD pipelines.
- Configure Kubernetes deployment.
- Fix pipeline failures.
- Implement monitoring.
- Configure infrastructure using Terraform.

The engineer updates the work item status as the work progresses.

**Interview question: What is the difference between a User Story and a Task?**

A User Story describes a requirement or functionality from the user's perspective. A Task represents a smaller technical activity required to complete that requirement.

## **7. Azure Repos**

**Azure Repos** is a source control management service that allows developers to store, manage, and collaborate on source code.

It supports two version control systems:

1. Git
2. Team Foundation Version Control (TFVC)

### **Git**

Git is a distributed version control system.

Every developer has a local copy of the repository and its history.

Common Git commands:

```
# Clone repository
git clone https://dev.azure.com/org/project/_git/repo

# Check current branch
git branch

# Create feature branch
git checkout -b feature/login

# Check changes
git status

# Stage changes
git add .

# Commit changes
git commit -m "Add login functionality"

# Push branch
git push origin feature/login

# Pull latest changes
git pull origin main
```

### **TFVC**

TFVC is a centralized version control system.

The repository is centrally managed, and developers work with files from the central server.

### **Pull Requests (PR)**

Pull Requests allow developers to propose changes to a target branch.

Typical PR workflow:

1. Developer creates a feature branch.
2. Developer makes code changes.
3. Developer commits and pushes changes.
4. Developer creates a Pull Request.
5. Reviewers review the code.
6. Build validation runs.
7. Required approvals are completed.
8. PR is merged into the target branch.

### **Branch policies**

Branch policies help protect important branches such as `main` and `release`.

Common policies:

- Require minimum reviewers.
- Require linked work items.
- Require successful build validation.
- Check for comment resolution.
- Limit merge strategies.
- Restrict direct pushes through permissions.

**Interview question: Why do we use Pull Requests?**

Pull Requests help review code before merging it into important branches. They improve code quality, provide traceability, enforce approvals, and allow automated validation before merging.

## **8. Azure Pipelines**

**Azure Pipelines** is a CI/CD service used to automate building, testing, and deploying applications.

It supports multiple programming languages, platforms, and deployment environments.

### **Main capabilities**

- Continuous Integration (CI)
- Continuous Delivery (CD)
- Continuous Deployment
- Automated testing
- Build automation
- Deployment automation
- Infrastructure deployment
- Multi-stage pipelines

### **CI pipeline**

Continuous Integration automatically builds and tests code whenever developers push changes or create pull requests.

Example:

```
Developer
    |
    v
Git Repository
    |
    v
Azure Pipeline Trigger
    |
    v
Maven Build
    |
    v
Unit Testing
    |
    v
SonarQube Analysis
    |
    v
Build Artifact
```

### **CD pipeline**

Continuous Delivery or Deployment automates releasing the application into different environments.

Example:

```
Build Artifact
      |
      v
Development
      |
      v
QA Testing
      |
      v
UAT Approval
      |
      v
Production Deployment
```

### **Types of Azure Pipelines**

**1. YAML Pipelines**

Pipeline configuration is written in a YAML file, usually named `azure-pipelines.yml`.

Advantages:

- Pipeline as Code.
- Version-controlled configuration.
- Reusable templates.
- Easier code review.
- Supports multi-stage pipelines.

**2. Classic Pipelines**

Classic pipelines are configured using the Azure DevOps graphical user interface.

They are useful for teams that prefer GUI-based pipeline configuration.

### **Sample Azure Pipeline YAML**

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "Starting CI Pipeline"
    displayName: "Start Pipeline"

  - script: mvn clean package
    displayName: "Build Java Application"

  - script: echo "Build Completed"
    displayName: "Complete Pipeline"
```

### **Important pipeline concepts**

| Concept     | Description                               |
| ----------- | ----------------------------------------- |
| Trigger     | Defines when a pipeline starts            |
| Stage       | Logical phase of a pipeline               |
| Job         | Collection of steps executed on an agent  |
| Step        | Individual task or command                |
| Task        | Reusable unit of work                     |
| Artifact    | Output generated by a pipeline            |
| Variable    | Stores reusable configuration values      |
| Environment | Represents a deployment target            |
| Approval    | Controls whether a deployment can proceed |

**Interview question: What is the difference between CI and CD?**

CI automatically builds and tests code changes to identify issues early. CD automates the release and deployment process so validated application versions can be delivered to different environments.

## **9. Azure Test Plans**

**Azure Test Plans** is a testing management service used to plan, execute, and track software testing activities.

It supports manual testing, exploratory testing, and user acceptance testing workflows.

### **Main components**

- Test Plans
- Test Suites
- Test Cases
- Test Runs
- Test Results
- Exploratory Testing

### **Example**

Suppose developers release a banking application.

The QA team creates test cases:

| Test Case        | Expected Result                          |
| ---------------- | ---------------------------------------- |
| Valid login      | User should log in successfully          |
| Invalid password | Error message should appear              |
| Account balance  | Correct balance should be displayed      |
| Fund transfer    | Transaction should complete successfully |

### **Test execution workflow**

```
Create Test Plan
       |
       v
Create Test Suite
       |
       v
Create Test Cases
       |
       v
Execute Test Cases
       |
       v
Record Results
       |
       v
Create Bug if Failed
```

### **How DevOps engineers use Test Plans**

DevOps engineers may integrate automated testing results into pipelines and work with QA teams to ensure deployments meet testing requirements.

**Interview question: What is Azure Test Plans?**

Azure Test Plans is a service used to manage manual and exploratory testing, organize test cases, execute test runs, and track test results.

## **10. Azure Artifacts**

**Azure Artifacts** is a package management service used to create, host, share, and manage software packages.

It helps teams manage dependencies and internally developed packages.

### **Supported package types**

- Maven
- npm
- NuGet
- Python
- Universal Packages
- Cargo

### **What is an Artifact Feed?**

A feed is a container used to store and manage packages.

Example:

A Java development team creates a reusable library:

`payment-common-1.0.0.jar`

The team publishes it to Azure Artifacts.

Other applications can download and use the package as a dependency.

### **Azure Artifacts workflow**

```
Developer Code
      |
      v
Build Application
      |
      v
Create Package
      |
      v
Publish to Azure Artifacts
      |
      v
Other Applications
      |
      v
Download and Reuse Package
```

### **Example Maven configuration**

A Maven project can use an Azure Artifacts Maven feed as a repository.

A simplified `pom.xml` repository configuration:

```
<repositories>
    <repository>
        <id>company-feed</id>
        <url>https://pkgs.dev.azure.com/ORG/PROJECT/_packaging/FEED/maven/v1</url>
    </repository>
</repositories>
```

Authentication must also be configured before Maven can access a private feed.

### **Why use Azure Artifacts?**

- Centralized package management.
- Package versioning.
- Dependency sharing.
- Access control.
- Integration with CI/CD pipelines.
- Reduced dependency on public package repositories.

**Interview question: What is the difference between Azure Repos and Azure Artifacts?**

Azure Repos stores source code, whereas Azure Artifacts stores compiled packages and dependencies such as JAR, npm, NuGet, and Python packages.

## **11. Azure DevOps Agents**

An **Azure DevOps Agent** is software that executes pipeline jobs.

When a pipeline runs, Azure DevOps assigns a job to an available agent. The agent executes the required steps and sends logs and results back to Azure DevOps.

### **What does an agent do?**

An agent can:

- Check out source code.
- Execute shell scripts.
- Run Maven or Gradle builds.
- Execute unit tests.
- Build Docker images.
- Push images to container registries.
- Deploy applications to Kubernetes.
- Run Terraform commands.
- Execute infrastructure automation scripts.

### **Agent workflow**

```
Developer Pushes Code
         |
         v
Azure Pipeline Triggered
         |
         v
Azure DevOps Schedules Job
         |
         v
Agent Picks Up Job
         |
         v
Agent Executes Steps
         |
         v
Logs and Results Sent Back
         |
         v
Pipeline Completed
```

### **Example**

A pipeline requires these steps:

```
steps:
  - script: mvn clean package
    displayName: "Build Application"

  - script: docker build -t banking-app:1.0 .
    displayName: "Build Docker Image"
```

The agent executes these commands.

If the agent does not have Maven or Docker installed, the relevant steps may fail.

**Interview question: What is an Azure DevOps Agent?**

An Azure DevOps Agent is a software component that runs pipeline jobs. It executes build, test, deployment, and automation tasks and sends the execution results back to Azure DevOps.

## **12. Microsoft-hosted Agents**

Microsoft-hosted agents are virtual machines provided and managed by Microsoft for running Azure Pipelines jobs.

You do not need to create or maintain the agent infrastructure.

### **Features**

- Microsoft manages the virtual machine.
- Agents are provisioned for pipeline jobs.
- Common tools are preinstalled.
- Supports Windows, Linux, and macOS images.
- The environment is generally fresh for each job.
- Microsoft handles underlying infrastructure maintenance.

### **Example YAML**

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - script: |
      echo "Running on Microsoft-hosted agent"
      uname -a
    displayName: "Check Agent"
```

### **Common hosted images**

Examples include:

- `ubuntu-latest`
- `windows-latest`
- `macOS-latest`

The exact available images and preinstalled software can change.

### **Advantages**

- No infrastructure management.
- Easy to configure.
- Suitable for standard build and deployment jobs.
- Scales without managing your own VM fleet.

### **Limitations**

- Limited control over the underlying machine.
- Job execution time and parallelism depend on your plan.
- Private network resources may require additional connectivity configuration.
- Custom tools may need to be installed during the pipeline.

**Interview question: When would you use a Microsoft-hosted agent?**

I would use a Microsoft-hosted agent when the pipeline requires a standard build environment and does not need persistent custom infrastructure or direct access to private internal systems.

## **13. Self-hosted Agents**

Self-hosted agents are agents installed and managed by the organization on its own infrastructure.

They can run on:

- Azure Virtual Machines
- AWS EC2 instances
- On-premises servers
- Linux machines
- Windows machines
- Container-based environments

### **Features**

- Full control over the machine.
- Custom software and tools can be installed.
- Can connect to private networks.
- Can access internal resources.
- Can retain machine-level configuration between jobs.

### **Example**

Suppose a company has an application deployed in a private AKS cluster.

The AKS API endpoint is accessible only through a private network.

A Microsoft-hosted agent may not have network connectivity to that cluster.

The company can install a self-hosted agent on an Azure VM inside the connected virtual network.

The agent can then execute deployment commands against the private AKS cluster.

### **Self-hosted agent setup overview**

1. Create a Linux or Windows VM.
2. Install the required tools.
3. Create or select an agent pool in Azure DevOps.
4. Download the agent package.
5. Configure the agent using the provided instructions.
6. Register the agent with the organization.
7. Start the agent service.
8. Select the agent pool in the pipeline.

### **Example YAML**

```
pool:
  name: My-Self-Hosted-Pool

steps:
  - script: |
      echo "Running on self-hosted agent"
      docker --version
      terraform --version
    displayName: "Check Installed Tools"
```

### **Advantages**

- Full machine-level control.
- Custom software installation.
- Private network access.
- Useful for specialized build environments.
- Can retain installed dependencies and caches.

### **Limitations**

- Organization manages maintenance.
- Requires patching and security updates.
- Requires monitoring and capacity planning.
- Poorly isolated agents can create security risks.
- Persistent workspaces and credentials must be cleaned and protected.

**Interview question: When would you use a self-hosted agent?**

I would use a self-hosted agent when the pipeline needs access to private network resources, custom tools, specialized hardware, or a controlled build environment.

## **14. Agent Pools**

An **Agent Pool** is a collection of agents that can execute pipeline jobs.

It provides a way to organize and manage agents.

### **Why do we use agent pools?**

- Group agents by environment or purpose.
- Distribute pipeline jobs across available agents.
- Manage access to agents.
- Separate production and non-production workloads.
- Support different operating systems and build requirements.

### **Example**

An organization creates these agent pools:

| Agent Pool      | Purpose                    |
| --------------- | -------------------------- |
| Linux-Pool      | Linux-based builds         |
| Windows-Pool    | Windows-based builds       |
| Docker-Pool     | Docker image builds        |
| Production-Pool | Production deployment jobs |
| Kubernetes-Pool | Kubernetes deployment jobs |

### **YAML example**

```
pool:
  name: Linux-Pool

steps:
  - script: echo "Executing on Linux agent pool"
```

### **Agent pool vs agent**

| Agent Pool                         | Agent                                |
| ---------------------------------- | ------------------------------------ |
| Collection of agents               | Individual machine or agent instance |
| Manages agent grouping             | Executes pipeline jobs               |
| Can contain multiple agents        | Runs assigned jobs                   |
| Selected in pipeline configuration | Selected by the pool scheduler       |

**Interview question: Can multiple agents exist in one agent pool?**

Yes. An agent pool can contain multiple agents. Azure DevOps schedules eligible jobs on available agents according to pool availability and job requirements.

## **15. Parallel Jobs**

Parallel jobs determine how many pipeline jobs an organization can execute simultaneously.

They are important when multiple teams or pipelines run at the same time.

### **Example**

Suppose an organization has five pipelines:

- Pipeline A: Java build
- Pipeline B: Docker build
- Pipeline C: Terraform deployment
- Pipeline D: Kubernetes deployment
- Pipeline E: Automated testing

If the organization has two available parallel jobs, only two eligible jobs can run simultaneously under that parallel-job capacity. Other jobs wait until capacity becomes available.

### **Parallel jobs example**

**Two parallel jobs available**

Running

**Pipeline A**

Java build

Running

**Pipeline B**

Docker build

Waiting

**Pipeline C**

Terraform deployment

Waiting

**Pipeline D**

Kubernetes deployment

Illustrative example: actual parallel-job availability depends on the organization's purchased or granted capacity and agent availability.

### **Important points**

- Parallel jobs are different from the number of agents.
- Having multiple agents does not automatically mean unlimited parallel execution.
- Parallel-job capacity depends on the organization's Azure DevOps entitlement.
- Microsoft-hosted and self-hosted parallel-job arrangements have different licensing and capacity considerations.

**Interview question: What happens when all parallel jobs are occupied?**

New jobs that require parallel capacity remain queued until an existing job finishes and capacity becomes available.

## **16. Service Connections**

A **Service Connection** is a configuration in Azure DevOps that allows pipelines to authenticate and communicate with external services.

It is commonly used to connect Azure DevOps with Azure resources, container registries, Kubernetes clusters, and other platforms.

### **Why do we use service connections?**

A pipeline may need access to:

- Azure subscriptions
- Azure Resource Manager
- Azure Container Registry
- Kubernetes clusters
- Docker registries
- GitHub
- External services

Instead of hardcoding credentials inside YAML files, we configure a service connection and securely reference it in the pipeline.

### **Common service connection types**

| Service Connection     | Purpose                                                     |
| ---------------------- | ----------------------------------------------------------- |
| Azure Resource Manager | Access Azure resources                                      |
| Docker Registry        | Authenticate with container registries                      |
| Kubernetes             | Connect to Kubernetes clusters                              |
| GitHub                 | Connect to GitHub repositories                              |
| Generic                | Connect to external services using supported authentication |

### **Example: Azure Resource Manager service connection**

Suppose a pipeline needs to deploy an application to an Azure App Service.

Workflow:

1. Create an Azure Resource Manager service connection.
2. Configure the authentication method.
3. Authorize the pipeline to use it.
4. Reference it in the deployment task.
5. Run the pipeline.

### **Example YAML**

```
steps:
  - task: AzureCLI@2
    inputs:
      azureSubscription: 'Azure-Service-Connection'
      scriptType: bash
      scriptLocation: inlineScript
      inlineScript: |
        az account show
        az group list --output table
```

Here, `Azure-Service-Connection` is the name of the configured service connection.

### **Authentication methods**

Depending on the connection type and supported configuration, Azure Resource Manager service connections can use:

- Workload identity federation.
- Service principal authentication.
- Managed identity in supported scenarios.

**Workload identity federation** is particularly useful because it avoids storing long-lived client secrets for supported Azure service connections.

### **Security best practices**

- Follow least-privilege access.
- Avoid storing passwords in YAML files.
- Prefer workload identity federation where supported.
- Restrict service connection permissions.
- Authorize only the required pipelines.
- Review and rotate credentials where applicable.
- Avoid granting unnecessary subscription-level permissions.

**Interview question: What is a service connection in Azure DevOps?**

A service connection is a secure configuration that allows Azure Pipelines to authenticate with external platforms such as Azure subscriptions, container registries, and Kubernetes clusters. It helps pipelines access resources without hardcoding credentials in YAML files.

# **17. Real-Time DevOps Project Scenario**

Consider a Java-based banking application deployed on AKS.

The team uses Azure DevOps for source control, CI/CD, and work tracking.

### **Architecture**

**Developer**

Writes Java application code

**Azure Repos**

Git repository and Pull Requests

**Azure Pipelines – CI**

Maven build → Unit tests → SonarQube

**Docker and ACR**

Build and push container image

**Azure Pipelines – CD**

Deploy using Helm or Kubernetes manifests

**Azure Kubernetes Service (AKS)**

Application running in Kubernetes

### **How the DevOps engineer works**

1. Create an Azure DevOps project.
2. Create a Git repository.
3. Configure branch policies for the `main` branch.
4. Create CI and CD YAML pipelines.
5. Configure an agent pool.
6. Configure service connections for Azure and ACR.
7. Build the Java application using Maven.
8. Run unit tests and code-quality checks.
9. Build the Docker image.
10. Push the image to ACR.
11. Deploy the application to AKS.
12. Track work through Azure Boards.

# **18. Important Interview Questions and Answers**

**Q1. What are the main services in Azure DevOps?**

Azure Boards, Azure Repos, Azure Pipelines, Azure Test Plans, and Azure Artifacts.

**Q2. What is the difference between Azure Repos and GitHub?**

Azure Repos is the source control service within Azure DevOps. GitHub is a separate Git-based platform that provides repository hosting, collaboration, and GitHub Actions.

**Q3. What is the difference between Azure Pipelines and Azure DevOps Agents?**

Azure Pipelines manages CI/CD workflows. Agents execute the individual jobs and steps defined in those workflows.

**Q4. What is the difference between Microsoft-hosted and self-hosted agents?**

Microsoft-hosted agents are managed by Microsoft, whereas self-hosted agents are installed and maintained by the organization.

**Q5. What is an agent pool?**

An agent pool is a collection of agents that are available to execute pipeline jobs.

**Q6. What is a parallel job?**

A parallel job represents the capacity to execute a pipeline job simultaneously with other jobs.

**Q7. What is a service connection?**

A service connection allows Azure Pipelines to securely authenticate with external services such as Azure, Docker registries, and Kubernetes.

**Q8. What is the difference between a pipeline and a pipeline job?**

A pipeline defines the overall automation workflow. A job is a logical unit inside a pipeline that runs on an agent.

**Q9. What is a YAML pipeline?**

A YAML pipeline is a pipeline defined using a YAML configuration file, usually stored in the source repository.

**Q10. What happens if an Azure DevOps agent goes offline during a job?**

The job may fail or become interrupted depending on the failure and recovery conditions. The engineer should check agent status, service logs, network connectivity, and pipeline logs before retrying.

**Q11. Can Azure DevOps deploy applications to AWS?**

Yes. Azure Pipelines can deploy to AWS using supported AWS integrations, service connections or credentials, AWS CLI, and deployment tools.

**Q12. Can Azure DevOps use Kubernetes?**

Yes. Azure Pipelines can deploy applications to Kubernetes clusters such as AKS and Amazon EKS using Kubernetes manifests, Helm, and supported authentication methods.

# **19. Practical Commands for Azure DevOps Engineers**

### **Azure CLI**

Install and authenticate:

```
az --version
az login
az account show
```

List subscriptions:

```
az account list --output table
```

Set subscription:

```
az account set --subscription "SUBSCRIPTION_ID"
```

### **Git commands**

```
git clone <repository-url>
git checkout -b feature/test
git status
git add .
git commit -m "Add new feature"
git push origin feature/test
git pull origin main
```

### **Agent troubleshooting commands – Linux**

```
# Check agent process
ps -ef | grep Agent

# Check disk space
df -h

# Check memory
free -m

# Check CPU and running processes
top

# Check network connectivity
ping google.com

# Check Docker
docker --version

# Check Java
java -version

# Check Maven
mvn -version
```

# **20. Hands-on Practice Checklist**

Use this checklist to track your practical learning.

**Azure DevOps practical progress**

# **0%**

0 of 16 completed

Create an Azure DevOps organization

Create an Azure DevOps project

Create a Git repository

Clone the repository locally

Create a feature branch and push code

Create a Pull Request

Configure branch policies

Create a YAML CI pipeline

Run a pipeline using a Microsoft-hosted agent

Create a self-hosted agent

Create an agent pool

Configure a service connection

Publish a package to Azure Artifacts

Create and track work items in Azure Boards

Explore Azure Test Plans

Deploy an application using Azure Pipelines

Reset progress

# **21. Official Microsoft Documentation**

- [What is Azure DevOps?](https://learn.microsoft.com/en-us/azure/devops/user-guide/what-is-azure-devops?utm_source=chatgpt.com)
- [Azure DevOps Organizations](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/organization-management?utm_source=chatgpt.com)
- [Azure DevOps Projects](https://learn.microsoft.com/en-us/azure/devops/organizations/projects/about-projects?utm_source=chatgpt.com)
- [Azure Boards](https://learn.microsoft.com/en-us/azure/devops/boards/?utm_source=chatgpt.com)
- [Azure Repos](https://learn.microsoft.com/en-us/azure/devops/repos/?utm_source=chatgpt.com)
- [Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/?utm_source=chatgpt.com)
- [Azure Pipelines Agents](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/agents?utm_source=chatgpt.com)
- [Service Connections](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/service-endpoints?utm_source=chatgpt.com)
- [Azure Artifacts](https://learn.microsoft.com/en-us/azure/devops/artifacts/?utm_source=chatgpt.com)
- [Azure Test Plans](https://learn.microsoft.com/en-us/azure/devops/test/?utm_source=chatgpt.com)

## **Recommended interview preparation priority**

| Priority  | Topics                                 |
| --------- | -------------------------------------- |
| Very High | Azure Pipelines, CI/CD, YAML           |
| Very High | Azure Repos, Git, Pull Requests        |
| Very High | Agents, Agent Pools, Parallel Jobs     |
| Very High | Service Connections and authentication |
| High      | Azure Artifacts                        |
| High      | Azure Boards                           |
| Medium    | Azure Test Plans                       |
| Medium    | Azure DevOps Services vs Server        |

**My recommendation:** For an AWS DevOps Engineer interview, focus especially on Azure Pipelines, YAML, Git, agents, service connections, Docker, and Kubernetes integration. These concepts transfer well to Jenkins, GitHub Actions, AWS, and EKS.
