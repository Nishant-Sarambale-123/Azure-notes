# **Azure Pipelines – CI/CD Interview-Ready Notes**

Azure Pipelines is one of the most important topics for an Azure DevOps Engineer / AWS DevOps Engineer / Cloud DevOps Engineer interview.

These notes cover all the topics from fundamentals to practical implementation, YAML examples, real-time project scenarios, troubleshooting, and interview questions.

The focus is on understanding how to build, test, package, and deploy applications using Azure Pipelines.

# **1. Continuous Integration (CI)**

## **What is Continuous Integration?**

Continuous Integration (CI) is a DevOps practice where developers frequently integrate their code changes into a shared repository.

Whenever developers push code or create a pull request, an automated pipeline gets triggered to:

1. Checkout source code.
2. Install dependencies.
3. Compile the application.
4. Run unit tests.
5. Perform code quality analysis.
6. Perform security scanning.
7. Generate build artifacts.

**Example:**

Suppose multiple developers are working on a Java application.

- Developer 1 modifies the login module.
- Developer 2 modifies the payment module.
- Developer 3 modifies the user module.

Whenever developers push code to Git, Azure Pipeline automatically starts the CI process.

It validates the code and identifies issues before merging or releasing it.

### **CI Workflow**

**Developer commits code**

Git / Azure Repos / GitHub

**Azure Pipeline Triggered**

**Build Application**

Maven / Gradle / npm

**Run Tests and Code Quality**

JUnit / SonarQube / Checkstyle

**Generate Build Artifact**

JAR / WAR / ZIP / Container image

### **Benefits of CI**

- Early identification of bugs.
- Faster feedback to developers.
- Reduced integration issues.
- Automated build and testing.
- Improved code quality.
- Consistent build process.

### **Interview Question: What is CI?**

**Answer:**

Continuous Integration is a practice where developers frequently commit code into a shared repository. Whenever code changes are pushed, Azure Pipelines automatically triggers the build and testing process. This helps identify bugs early and ensures that the application code is stable before deployment.

# **2. Continuous Delivery (CD)**

## **What is Continuous Delivery?**

Continuous Delivery is a software development practice in which application changes are automatically built, tested, and prepared for deployment into production.

However, production deployment generally requires manual approval.

**Example:**

A developer pushes code to the main branch.

1. CI pipeline builds the application.
2. Unit tests are executed.
3. SonarQube checks code quality.
4. Docker image is created.
5. Image is pushed to Azure Container Registry.
6. CD pipeline deploys the application to Dev and QA.
7. Production deployment waits for approval.

### **Continuous Delivery Workflow**

**Developer pushes code**

**CI build and testing**

**Generate artifact / Docker image**

**Deploy to Dev environment**

**Deploy to QA environment**

**Manual approval**

**Production deployment**

### **Important Point**

Continuous Delivery does not necessarily mean automatic production deployment. The final production release can require manual approval.

# **3. Continuous Deployment**

## **What is Continuous Deployment?**

Continuous Deployment is a practice where every code change that successfully passes all automated tests and quality checks is automatically deployed to production without manual approval.

### **Example**

1. Developer commits code.
2. CI pipeline starts.
3. Build and unit tests execute.
4. Security and quality checks pass.
5. Docker image is created.
6. Application is deployed automatically to production.

### **CI vs Continuous Delivery vs Continuous Deployment**

| Feature                          | CI                  | Continuous Delivery             | Continuous Deployment |
| -------------------------------- | ------------------- | ------------------------------- | --------------------- |
| Code integration                 | Automated           | Automated                       | Automated             |
| Build                            | Automated           | Automated                       | Automated             |
| Testing                          | Automated           | Automated                       | Automated             |
| Deployment to lower environments | Optional            | Automated                       | Automated             |
| Production deployment            | Not included        | Usually manual approval         | Automated             |
| Manual approval                  | Not required for CI | Usually required for production | Not required          |

**Interview Question: What is the difference between Continuous Delivery and Continuous Deployment?**

Answer:

In Continuous Delivery, the application is automatically built, tested, and prepared for production, but production deployment generally requires manual approval.

In Continuous Deployment, every successfully validated code change is automatically deployed to production without manual intervention.

# **4. Classic Pipelines**

## **What are Classic Pipelines?**

Classic Pipelines are traditional Azure DevOps pipelines configured through the graphical user interface (GUI).

Instead of writing YAML code, DevOps engineers configure pipeline tasks, variables, agents, and deployment stages using the Azure DevOps portal.

There are two major types:

1. Classic Build Pipeline.
2. Classic Release Pipeline.

### **Classic Build Pipeline**

Used for CI activities such as:

- Source code checkout.
- Maven build.
- Unit testing.
- SonarQube analysis.
- Artifact generation.
- Publishing build artifacts.

### **Classic Release Pipeline**

Used for CD activities such as:

- Deploying applications.
- Managing multiple environments.
- Configuring pre-deployment approvals.
- Managing deployment tasks.
- Performing rollback activities.

### **How to create a Classic Pipeline?**

1. Open Azure DevOps.
2. Navigate to Pipelines.
3. Select Pipelines.
4. Click New Pipeline or use the classic editor option where available.
5. Select the repository.
6. Select an appropriate build template.
7. Add required tasks.
8. Configure the agent pool.
9. Save and run the pipeline.

### **Advantages**

- Easy for beginners.
- GUI-based configuration.
- No need to write YAML.
- Easy to configure individual tasks.

### **Disadvantages**

- Difficult to maintain at scale.
- Configuration is not naturally version-controlled with source code.
- Reusability is limited compared with YAML templates.
- Changes are harder to review through pull requests.

# **5. YAML Pipelines**

## **What are YAML Pipelines?**

YAML pipelines are pipelines defined using YAML (Yet Another Markup Language) files.

The pipeline configuration is stored in the source code repository, usually in a file named:

`azure-pipelines.yml`

YAML pipelines support:

- CI/CD automation.
- Version control.
- Multi-stage pipelines.
- Reusable templates.
- Variables and parameters.
- Conditional execution.
- Pipeline triggers.
- Environment approvals.

### **Example: Basic YAML Pipeline**

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self

  - task: Maven@4
    inputs:
      mavenPomFile: 'pom.xml'
      goals: 'clean package'
      publishJUnitResults: true
      testResultsFiles: '**/surefire-reports/TEST-*.xml'
```

### **Explanation**

| Keyword  | Description                              |
| -------- | ---------------------------------------- |
| trigger  | Defines when pipeline executes           |
| pool     | Defines the agent pool                   |
| vmImage  | Defines the Microsoft-hosted agent image |
| steps    | Contains pipeline execution steps        |
| checkout | Checks out source code                   |
| task     | Executes a predefined pipeline task      |
| inputs   | Provides task configuration              |

### **Classic vs YAML Pipelines**

| Feature                       | Classic                           | YAML                    |
| ----------------------------- | --------------------------------- | ----------------------- |
| Configuration                 | GUI                               | YAML file               |
| Version control               | Limited                           | Yes                     |
| Reusability                   | Limited                           | Templates               |
| Code review                   | Limited                           | Pull requests           |
| Multi-stage support           | Separate build/release experience | Native multi-stage YAML |
| Automation                    | Yes                               | Yes                     |
| Preferred for modern projects | Less common                       | Yes                     |

**Interview Answer:**

YAML pipelines are preferred in modern DevOps environments because pipeline definitions are stored as code in the repository. This enables version control, code reviews, reusable templates, and consistent CI/CD implementation.

# **6. Pipeline Structure**

An Azure YAML pipeline generally contains the following components:

- Trigger
- Pool
- Variables
- Parameters
- Stages
- Jobs
- Steps
- Tasks
- Conditions

### **Basic Structure**

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

variables:
  appName: my-java-app

stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - script: echo "Building application"

          - script: mvn clean package
            displayName: Maven Build
```

### **Pipeline hierarchy**

**Pipeline**

**Stages**

**Jobs**

**Steps**

**Tasks / Scripts**

# **7. Stages, Jobs and Steps**

These are the most important components of Azure YAML pipelines.

## **A. Stages**

A stage is a logical section of a pipeline that represents a major phase of the CI/CD process.

Examples:

- Build Stage.
- Test Stage.
- Code Quality Stage.
- Deploy Dev Stage.
- Deploy QA Stage.
- Deploy Production Stage.

Example:

```
stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - script: echo "Building application"

  - stage: Deploy
    jobs:
      - job: DeployJob
        steps:
          - script: echo "Deploying application"
```

Stages can execute sequentially or in parallel depending on their dependencies and conditions.

## **B. Jobs**

A job is a collection of steps that execute on an agent.

Each job generally runs on an agent, and jobs can run in parallel if sufficient agents and parallel-job capacity are available.

Example:

```
jobs:
  - job: Build
    steps:
      - script: echo "Build Job"

  - job: Test
    steps:
      - script: echo "Test Job"
```

## **C. Steps**

A step is an individual action inside a job.

Examples:

- Execute Shell script.
- Run Maven command.
- Run unit tests.
- Publish artifact.
- Execute Docker build.

Example:

```
steps:
  - script: echo "Starting pipeline"

  - script: mvn clean package

  - script: echo "Build completed"
```

### **Difference Between Stage, Job and Step**

| Component | Meaning              | Example       |
| --------- | -------------------- | ------------- |
| Stage     | Major phase          | Build, Deploy |
| Job       | Collection of steps  | BuildJob      |
| Step      | Individual operation | Maven build   |

**Interview Question: Can we have multiple jobs in one stage?**

Yes. A stage can contain multiple jobs. These jobs can run sequentially or in parallel, depending on their dependencies and available agents.

# **8. Tasks**

## **What are Tasks in Azure Pipelines?**

Tasks are predefined units of work used to perform specific operations in a pipeline.

Azure DevOps provides built-in tasks for common CI/CD operations.

### **Common Azure Pipeline Tasks**

| Task                      | Purpose                      |
| ------------------------- | ---------------------------- |
| Maven\@4                  | Build Java applications      |
| Gradle\@3                 | Build Gradle applications    |
| Docker\@2                 | Build and push Docker images |
| NodeTool\@0               | Install Node.js              |
| Bash\@3                   | Execute Bash scripts         |
| PowerShell\@2             | Execute PowerShell scripts   |
| PublishBuildArtifacts\@1  | Publish build artifacts      |
| DownloadBuildArtifacts\@1 | Download build artifacts     |
| PublishTestResults\@2     | Publish test results         |
| SonarQubePrepare\@7       | Configure SonarQube analysis |
| SonarQubeAnalyze\@7       | Execute analysis             |
| SonarQubePublish\@7       | Publish quality gate results |

*Task versions and availability can vary by installed extensions and Azure DevOps configuration.*

### **Example: Docker Build and Push**

```
steps:
  - task: Docker@2
    displayName: Build and Push Docker Image
    inputs:
      containerRegistry: 'ACR-ServiceConnection'
      repository: 'my-java-app'
      command: 'buildAndPush'
      Dockerfile: '**/Dockerfile'
      tags: |
        $(Build.BuildId)
```

### **What is the difference between a task and a script?**

- Task: Predefined operation provided by Azure DevOps or an extension.
- Script: Custom commands written by the DevOps engineer.

Example:

```
steps:
  - script: echo "Hello DevOps"

  - task: Docker@2
    inputs:
      command: build
      Dockerfile: '**/Dockerfile'
```

# **9. Variables and Variable Groups**

## **What are Variables?**

Variables are used to store reusable values in Azure Pipelines.

Instead of hardcoding values multiple times, we define variables and reuse them throughout the pipeline.

### **Example**

```
variables:
  appName: payment-service
  environment: dev
  dockerTag: latest

steps:
  - script: |
      echo "Application: $(appName)"
      echo "Environment: $(environment)"
      echo "Docker Tag: $(dockerTag)"
```

### **Types of Variables**

1. YAML-defined variables.
2. Pipeline UI variables.
3. Variable group variables.
4. System variables.
5. Output variables.

### **System Variables**

Azure DevOps provides predefined variables.

| Variable                            | Purpose                    |
| ----------------------------------- | -------------------------- |
| `$(Build.BuildId)`                  | Unique build ID            |
| `$(Build.BuildNumber)`              | Build number               |
| `$(Build.SourceBranch)`             | Source branch              |
| `$(Build.Repository.Name)`          | Repository name            |
| `$(Build.ArtifactStagingDirectory)` | Artifact staging directory |
| `$(Agent.Name)`                     | Agent name                 |
| `$(System.TeamProject)`             | Project name               |

### **What is a Variable Group?**

A variable group is a centralized collection of variables that can be shared across multiple pipelines.

Example:

Suppose we have three pipelines:

- Java application pipeline.
- Python application pipeline.
- Docker deployment pipeline.

All pipelines require the same Docker registry URL and environment configuration.

Instead of defining the same variables repeatedly, we can create a variable group.

### **How to create a Variable Group?**

1. Open Azure DevOps.
2. Navigate to Pipelines.
3. Select Library.
4. Click Variable Groups.
5. Create a new variable group.
6. Add variables.
7. Link the group to the required pipelines.

Example:

```
variables:
  - group: Dev-Environment-Variables

steps:
  - script: |
      echo "Application: $(appName)"
      echo "Environment: $(environment)"
```

### **Secret Variables**

Secret variables store sensitive information such as:

- Passwords.
- API tokens.
- Access keys.
- Database credentials.

Secret variables are masked in pipeline logs, but masking is not a substitute for secure handling.

Important best practices:

- Never hardcode credentials.
- Use Azure Key Vault for sensitive secrets.
- Restrict pipeline access.
- Avoid printing secrets in logs.

**Interview Question: What is the difference between variables and variable groups?**

Variables are generally defined within a pipeline, while variable groups provide centralized reusable variables that can be shared across multiple pipelines.

# **10. Parameters**

## **What are Parameters?**

Parameters are used to pass values into a pipeline at compile time.

They make pipelines reusable and customizable.

Unlike variables, parameters are resolved during pipeline template expansion.

### **Example**

```
parameters:
  - name: environment
    type: string
    default: dev
    values:
      - dev
      - qa
      - prod

steps:
  - script: echo "Deploying to ${{ parameters.environment }}"
```

When the pipeline runs, the user can select the environment.

### **Parameters vs Variables**

| Feature        | Parameters              | Variables                          |
| -------------- | ----------------------- | ---------------------------------- |
| Evaluation     | Compile time            | Usually runtime                    |
| Data types     | Strongly typed          | Primarily string-based             |
| Default values | Supported               | Supported                          |
| User input     | Supported               | Supported                          |
| Secret values  | Not suitable            | Supported through secret variables |
| Reusability    | Templates and pipelines | Pipeline configuration             |

**Interview Question: When do you use parameters instead of variables?**

I use parameters when I want to customize pipeline structure or pass compile-time values, such as selecting an environment or choosing which deployment steps should be included. I use variables for runtime values such as build IDs, environment URLs, and application configuration.

# **11. Templates**

## **What are Templates?**

Templates are reusable YAML files that help avoid duplicating pipeline code.

Suppose an organization has 20 microservices.

All applications require:

- Maven build.
- Unit testing.
- SonarQube scanning.
- Docker image creation.
- Artifact publishing.

Instead of writing the same pipeline configuration 20 times, we create a common template.

Each application pipeline references that template.

### **Example: Main Pipeline**

`azure-pipelines.yml`

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

stages:
  - template: templates/build-template.yml
```

### **Template File**

`templates/build-template.yml`

```
stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - script: mvn clean package
            displayName: Maven Build

          - script: echo "Build Completed"
```

### **Types of Templates**

1. Step templates.
2. Job templates.
3. Stage templates.
4. Variable templates.

### **Benefits**

- Code reusability.
- Standardization.
- Reduced duplication.
- Easier maintenance.
- Centralized pipeline management.

**Interview Question: Why do we use templates?**

We use templates to create reusable pipeline components. If multiple applications require similar CI/CD processes, we define common stages, jobs, or steps in templates and reference them from different pipelines.

# **12. Conditions**

## **What are Conditions?**

Conditions control whether a particular stage, job, or step should execute.

Conditions are useful when we need different execution logic based on branch names, pipeline status, or variables.

### **Common Conditions**

| Condition             | Purpose                                             |
| --------------------- | --------------------------------------------------- |
| `succeeded()`         | Runs when dependencies succeed                      |
| `failed()`            | Runs when dependencies fail                         |
| `always()`            | Runs regardless of success or failure               |
| `succeededOrFailed()` | Runs after success or failure, but not cancellation |
| `eq()`                | Checks equality                                     |
| `ne()`                | Checks inequality                                   |
| `and()`               | Combines conditions                                 |
| `or()`                | Checks multiple conditions                          |

### **Example 1: Run only on main branch**

```
steps:
  - script: echo "Production deployment"
    condition: eq(variables['Build.SourceBranch'], 'refs/heads/main')
```

### **Example 2: Run only if the previous task succeeds**

```
steps:
  - script: echo "Build Application"

  - script: echo "Deploy Application"
    condition: succeeded()
```

### **Example 3: Run cleanup even if the pipeline fails**

```
steps:
  - script: echo "Cleanup temporary files"
    condition: always()
```

### **Example 4: Run deployment only for main branch and successful build**

```
condition: and(
  succeeded(),
  eq(variables['Build.SourceBranch'], 'refs/heads/main')
)
```

**Interview Question: What is the use of always() in Azure Pipelines?**

The `always()` condition is used to execute a task even if previous tasks fail or are canceled. It is useful for cleanup operations, log collection, and publishing diagnostic information.

# **13. Triggers**

## **What are Triggers?**

Triggers define when a pipeline should start automatically.

Azure Pipelines supports several types of triggers.

### **A. CI Trigger**

Triggers the pipeline whenever code is pushed to a specified branch.

```
trigger:
  branches:
    include:
      - main
      - develop
```

### **B. Pull Request Trigger**

Triggers pipeline validation when a pull request targets a configured branch.

```
pr:
  branches:
    include:
      - main
      - develop
```

Note: PR trigger behavior depends on the repository provider. Azure Repos Git commonly uses branch policies and build validation rather than the YAML `pr` trigger.

### **C. Path-based Trigger**

Runs the pipeline only when files in specific paths are modified.

```
trigger:
  branches:
    include:
      - main

  paths:
    include:
      - src/*
      - pom.xml
    exclude:
      - README.md
```

### **D. Disable CI Trigger**

```
trigger: none
```

### **E. Pipeline Completion Trigger**

A pipeline can be triggered after another pipeline completes.

```
resources:
  pipelines:
    - pipeline: BuildPipeline
      source: Java-CI
      trigger: true
```

**Interview Question: What is the difference between CI trigger and PR trigger?**

CI trigger starts the pipeline when code is pushed to a configured branch. PR trigger validates code changes when a pull request is created or updated, helping ensure the changes pass checks before merging.

# **14. Scheduled Pipelines**

## **What are Scheduled Pipelines?**

Scheduled pipelines execute automatically at a predefined time.

They are useful for:

- Nightly builds.
- Regression testing.
- Security scanning.
- Dependency checks.
- Daily reports.
- Periodic cleanup.

Azure Pipelines uses cron expressions for scheduled triggers.

### **Example: Run Every Day at 2 AM UTC**

```
schedules:
  - cron: "0 2 * * *"
    displayName: Daily Build
    branches:
      include:
        - main
    always: true
```

### **Cron Expression Structure**

`Minute Hour Day Month DayOfWeek`

Example:

| Cron           | Meaning                  |
| -------------- | ------------------------ |
| `0 2 * * *`    | Every day at 2 AM        |
| `0 0 * * 0`    | Every Sunday at midnight |
| `30 3 * * 1-5` | Weekdays at 3:30 AM      |
| `0 */6 * * *`  | Every 6 hours            |

Important: Azure Pipelines scheduled cron expressions use UTC. Also, `always: true` makes the schedule run even when there have been no source changes.

# **15. Pipeline Artifacts**

## **What are Pipeline Artifacts?**

Pipeline Artifacts are files generated by a pipeline and stored in Azure DevOps so that they can be downloaded and consumed by subsequent jobs or pipelines.

Examples:

- JAR files.
- WAR files.
- ZIP files.
- Deployment manifests.
- Helm charts.
- Configuration files.

### **Example: Publish Pipeline Artifact**

```
steps:
  - script: mvn clean package

  - task: PublishPipelineArtifact@1
    inputs:
      targetPath: 'target'
      artifact: 'java-artifact'
      publishLocation: 'pipeline'
```

### **Download Pipeline Artifact**

```
steps:
  - task: DownloadPipelineArtifact@2
    inputs:
      artifact: 'java-artifact'
      path: '$(Pipeline.Workspace)/download'
```

### **Why do we use artifacts?**

Suppose a CI pipeline generates a Java JAR file.

We publish that JAR as an artifact.

The CD pipeline downloads the same artifact and deploys it to Dev, QA, and Production.

This ensures we deploy the same tested build across different environments.

# **16. Build Artifacts**

## **What are Build Artifacts?**

Build Artifacts are files generated during a build process and published for later use.

Azure DevOps provides the older Build Artifacts mechanism through tasks such as:

- PublishBuildArtifacts\@1
- DownloadBuildArtifacts\@1

### **Example: Publish Build Artifact**

```
steps:
  - script: mvn clean package

  - task: PublishBuildArtifacts@1
    inputs:
      PathtoPublish: 'target'
      ArtifactName: 'drop'
      publishLocation: 'Container'
```

### **Difference Between Build Artifacts and Pipeline Artifacts**

| Feature           | Build Artifacts                     | Pipeline Artifacts                                        |
| ----------------- | ----------------------------------- | --------------------------------------------------------- |
| Task              | PublishBuildArtifacts               | PublishPipelineArtifact                                   |
| Download          | DownloadBuildArtifacts              | DownloadPipelineArtifact                                  |
| Usage             | Traditional build/release pipelines | Modern YAML pipelines                                     |
| Performance       | Generally slower for many scenarios | Generally faster                                          |
| Recommended usage | Legacy compatibility                | Preferred for Azure Pipeline-to-Pipeline artifact sharing |

**Interview Question: Why do we publish artifacts?**

We publish artifacts to store the output of the build process so that deployment pipelines can download and deploy the same tested application package without rebuilding the source code.

# **17. Deployment Jobs**

## **What are Deployment Jobs?**

Deployment jobs are special types of jobs designed specifically for deploying applications to environments.

They provide deployment history, environment tracking, and integration with approvals and checks.

### **Normal Job vs Deployment Job**

| Normal Job                       | Deployment Job                          |
| -------------------------------- | --------------------------------------- |
| General-purpose execution        | Deployment-specific execution           |
| Runs scripts and tasks           | Deploys applications                    |
| No automatic environment history | Supports environment deployment history |
| Uses `job` keyword               | Uses `deployment` keyword               |

### **Example: Deployment Job**

```
stages:
  - stage: Deploy
    jobs:
      - deployment: DeployDev
        displayName: Deploy to Dev
        environment: dev

        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Deploying application to Dev"
```

### **Deployment Strategies**

Azure Pipelines supports deployment strategies such as:

1. Run Once.
2. Rolling.
3. Canary.

**Run Once:** Executes the deployment once.

**Rolling:** Deploys changes gradually across groups of target resources, where supported.

**Canary:** Gradually exposes a new version to a subset of users or infrastructure before broader rollout. Actual traffic management may require additional infrastructure configuration.

# **18. Environments**

## **What are Environments in Azure DevOps?**

Environments represent logical deployment targets where applications are deployed and monitored.

Examples:

- Development.
- QA.
- UAT.
- Staging.
- Production.

### **Why do we use Environments?**

- Track deployment history.
- Control deployment permissions.
- Configure approvals and checks.
- Track deployment targets.
- Improve deployment visibility.

### **How to Create an Environment?**

1. Open Azure DevOps.
2. Navigate to Pipelines.
3. Select Environments.
4. Click New Environment.
5. Enter the environment name.
6. Configure resources if required.
7. Save.

### **Example**

```
stages:
  - stage: DeployQA
    jobs:
      - deployment: DeployQA
        environment: QA

        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Deploying to QA"
```

### **Real-time Scenario**

Suppose an application is deployed across four environments:

- Dev.
- QA.
- UAT.
- Production.

After successful deployment to Dev, the pipeline moves to QA.

After QA validation, the pipeline moves to UAT.

Production deployment requires approval from the release manager.

# **19. Approvals and Checks**

## **What are Approvals and Checks?**

Approvals and Checks are controls used to manage when a pipeline can access a protected resource or proceed with a deployment.

They are commonly used to prevent unauthorized or accidental production deployments.

### **Types of Approvals and Checks**

1. Manual Approval.
2. Branch Control.
3. Business Hours.
4. Required Template.
5. Exclusive Lock.
6. REST API Check.
7. Azure Function Check.
8. Invoke Azure DevOps Pipeline Check.
9. Query Azure Monitor Alerts.

### **Example: Production Approval**

Suppose a pipeline successfully deploys an application to UAT.

Before deploying to Production, the pipeline waits for approval from the release manager.

Workflow:

**Deploy to UAT**

**Production Approval**

Release manager reviews deployment

**Approved**

Continue deployment

**Rejected**

Stop deployment

### **How to Configure Approvals?**

1. Open Azure DevOps.
2. Navigate to Pipelines.
3. Select Environments.
4. Open the Production environment.
5. Select Approvals and Checks.
6. Add Approval.
7. Configure authorized approvers.
8. Save the configuration.

Important: Approvals and checks are configured on protected resources such as environments, service connections, and variable groups. They are not simply controlled by adding a YAML `approval` step.

**Interview Question: How do you restrict production deployment?**

I configure an Azure DevOps Production environment and add manual approval checks. Only authorized approvers can approve the deployment. I can also configure branch control, business hours, and exclusive locks to ensure controlled production releases.

# **20. Pipeline Caching**

## **What is Pipeline Caching?**

Pipeline caching is used to store dependencies or files between pipeline runs to reduce build execution time.

Instead of downloading dependencies every time, Azure Pipelines can reuse previously cached dependencies when the cache key matches.

### **Example**

In a Java Maven project, Maven downloads dependencies from remote repositories.

During every build, downloading all dependencies can take additional time.

Using caching, we can reuse the Maven dependency cache.

### **YAML Example**

```
steps:
  - task: Cache@2
    inputs:
      key: 'maven | "$(Agent.OS)" | pom.xml'
      restoreKeys: |
        maven | "$(Agent.OS)"
      path: $(HOME)/.m2/repository

  - script: mvn clean package
    displayName: Maven Build
```

### **Benefits**

- Faster pipeline execution.
- Reduced dependency downloads.
- Reduced network usage.
- Improved build efficiency.

### **Cache vs Artifact**

| Cache                          | Artifact                                         |
| ------------------------------ | ------------------------------------------------ |
| Improves build performance     | Stores build output                              |
| Used for reusable dependencies | Used for deployment packages                     |
| Reusable across pipeline runs  | Passed to subsequent stages or pipelines         |
| Can be discarded and recreated | Usually retained according to retention settings |

**Interview Question: What happens if the cache key changes?**

Azure Pipelines will not find an exact match for the previous cache. It attempts to restore using the configured restore keys, if available. Otherwise, it creates a new cache after the job completes successfully.

# **21. Parallel Execution**

## **What is Parallel Execution?**

Parallel execution means running multiple jobs or stages simultaneously instead of waiting for one to complete before starting another.

It helps reduce total pipeline execution time.

### **Example**

Suppose an application has three testing modules:

- Unit Testing.
- Integration Testing.
- Security Testing.

Instead of executing them sequentially, we can run them in parallel.

### **YAML Example**

```
jobs:
  - job: UnitTest
    steps:
      - script: echo "Running Unit Tests"

  - job: IntegrationTest
    steps:
      - script: echo "Running Integration Tests"

  - job: SecurityScan
    steps:
      - script: echo "Running Security Scan"
```

All three jobs can run in parallel if sufficient agent capacity is available.

### **Sequential vs Parallel Execution**

**Sequential execution**

Unit Test

Integration Test

Security Scan

**Parallel execution**

Unit Test

Integration Test

Security Scan

All jobs can start together, subject to agent availability and pipeline parallel-job limits.

### **Benefits**

- Faster execution.
- Better resource utilization.
- Reduced overall pipeline time.
- Independent test execution.

# **22. Multi-stage Pipelines**

## **What are Multi-stage Pipelines?**

Multi-stage pipelines allow us to define multiple CI/CD phases in a single YAML file.

For example:

- Build.
- Test.
- Deploy Dev.
- Deploy QA.
- Deploy Production.

Each stage can have its own jobs, conditions, dependencies, and approvals.

### **Real-time Project Example**

Suppose we have a Java Spring Boot microservice deployed on AKS.

Our pipeline performs:

1. Checkout source code.
2. Maven build.
3. Unit testing.
4. SonarQube analysis.
5. Docker image creation.
6. Push image to ACR.
7. Deploy to Dev.
8. Deploy to QA.
9. Obtain production approval.
10. Deploy to Production.

### **Complete Multi-stage YAML Example**

```
trigger:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

variables:
  imageName: my-java-app
  dockerRegistry: myacr.azurecr.io

stages:

# Stage 1: Build
- stage: Build
  displayName: Build Application

  jobs:
  - job: BuildJob
    steps:
    - checkout: self

    - script: mvn clean package
      displayName: Maven Build

    - task: PublishPipelineArtifact@1
      inputs:
        targetPath: 'target'
        artifact: 'java-artifact'
        publishLocation: 'pipeline'

# Stage 2: Test
- stage: Test
  displayName: Run Tests
  dependsOn: Build

  jobs:
  - job: TestJob
    steps:
    - script: echo "Executing automated tests"

# Stage 3: Deploy Dev
- stage: DeployDev
  displayName: Deploy to Dev
  dependsOn: Test

  jobs:
  - deployment: DeployDev
    environment: Dev

    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Deploying to Dev"

# Stage 4: Deploy QA
- stage: DeployQA
  displayName: Deploy to QA
  dependsOn: DeployDev

  jobs:
  - deployment: DeployQA
    environment: QA

    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Deploying to QA"

# Stage 5: Deploy Production
- stage: DeployProd
  displayName: Deploy to Production
  dependsOn: DeployQA

  condition: succeeded()

  jobs:
  - deployment: DeployProd
    environment: Production

    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Deploying to Production"
```

**Important:** This is a simplified learning example. The Production environment must have its approval checks configured separately in Azure DevOps. The example's Maven artifact publishing and deployment scripts are illustrative; a real pipeline should download and deploy the published artifact or a versioned container image.

### **Benefits of Multi-stage Pipelines**

- Complete CI/CD in one YAML file.
- Easy visibility of deployment stages.
- Better environment management.
- Easier approval integration.
- Reusable and maintainable pipeline definitions.

# **23. Reusable Pipeline Templates**

This is an important topic for enterprise-level DevOps projects.

## **Why do we need reusable templates?**

Consider an organization having 50 microservices.

Each microservice needs:

- Source code checkout.
- Maven build.
- Unit testing.
- SonarQube scanning.
- Docker image creation.
- Artifact publishing.

Maintaining 50 separate pipeline YAML files becomes difficult.

Instead, we create common pipeline templates and reference them from individual application pipelines.

### **Example Project Structure**

```
azure-devops-project/
│
├── azure-pipelines.yml
│
├── templates/
│   ├── build-template.yml
│   ├── test-template.yml
│   ├── docker-template.yml
│   └── deploy-template.yml
│
└── src/
    └── application/
```

### **Main Pipeline**

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

stages:

- template: templates/build-template.yml

- template: templates/test-template.yml
```

### **Build Template**

```
stages:
- stage: Build
  jobs:
  - job: BuildJob
    steps:
    - script: mvn clean package
      displayName: Maven Build
```

### **Test Template**

```
stages:
- stage: Test
  jobs:
  - job: TestJob
    steps:
    - script: mvn test
      displayName: Run Unit Tests
```

### **Advantages**

- Centralized pipeline logic.
- Less code duplication.
- Standardized CI/CD processes.
- Easier maintenance.
- Faster onboarding of new applications.

### **Templates vs Variable Groups**

| Templates                         | Variable Groups                    |
| --------------------------------- | ---------------------------------- |
| Reuse YAML pipeline logic         | Reuse configuration values         |
| Contain stages, jobs, steps       | Contain variables and secrets      |
| Used for pipeline standardization | Used for centralized configuration |

# **24. Real-Time Azure DevOps CI/CD Project Scenario**

This is an important interview topic. Interviewers may ask:

**Explain how you implemented CI/CD using Azure Pipelines in your project.**

Consider a Java-based microservices application deployed on AKS.

[Making Java Spring Boot (with containerization) work with Azure DevOps | by Eason | Medium](https://images.openai.com/static-rsc-4/3fUJF59--WBnBeJFkt0ycDIN78xBgcCoxHYLovWmTm_O-_69Cvd5ojLdzyiW_UwC-8fbM8iktJqe8sj8nPBzMYUOG6sjI6lcp-ntyNDx51AXgX1gWcZF2I1irPGWhRJGbYa7G4jUabEuAqOhpsLRact5XqdWZjYT9Qlw0x5zO7Q?purpose=inline)

[medium.com](https://medium.com/%40easonlai888/making-java-spring-boot-with-containerization-work-with-azure-devops-f29ee1b4b377?utm_source=chatgpt.com)

### **Project Architecture**

```
Developer
    |
    v
Azure Repos / GitHub
    |
    v
Azure CI Pipeline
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
Docker Build
    |
    v
Azure Container Registry
    |
    v
Azure CD Pipeline
    |
    v
AKS Cluster
    |
    v
Dev -> QA -> UAT -> Production
```

### **Step-by-step Explanation**

**Step 1: Code Commit**

Developers commit code to Azure Repos or GitHub.

**Step 2: Pipeline Trigger**

The CI pipeline is automatically triggered when code is pushed to the configured branch.

**Step 3: Source Code Checkout**

Azure Pipeline checks out the latest source code using the checkout step.

**Step 4: Maven Build**

Maven compiles the Java application and packages it into a JAR file.

**Step 5: Unit Testing**

JUnit tests execute to validate application functionality.

**Step 6: SonarQube Analysis**

SonarQube analyzes the code for bugs, vulnerabilities, code smells, and maintainability issues.

**Step 7: Docker Image Creation**

The Docker task builds an image using the application Dockerfile.

**Step 8: Push to ACR**

The Docker image is pushed to Azure Container Registry using an Azure DevOps service connection.

**Step 9: Deployment**

The CD pipeline deploys the image to AKS using Kubernetes manifests or Helm charts.

**Step 10: Production Approval**

Before production deployment, the release manager approves the deployment through Azure DevOps environment checks.

**Step 11: Monitoring**

After deployment, the application is monitored using Azure Monitor, Log Analytics, and Application Insights.

# **25. Important Azure Pipeline Troubleshooting Interview Questions**

| Problem                 | Possible Reason                    | Solution                             |
| ----------------------- | ---------------------------------- | ------------------------------------ |
| Pipeline not triggering | Incorrect trigger configuration    | Verify branch and path filters       |
| Maven build failure     | Dependency or compilation issue    | Check Maven logs and pom.xml         |
| Docker build failure    | Incorrect Dockerfile               | Validate Dockerfile path             |
| Docker push failure     | Authentication issue               | Verify ACR service connection        |
| Artifact not found      | Incorrect artifact name or path    | Check publish/download configuration |
| Agent unavailable       | No available parallel capacity     | Check agent pool and job limits      |
| Permission denied       | Insufficient permissions           | Verify service connection and RBAC   |
| Deployment failed       | Incorrect Kubernetes configuration | Check manifests and cluster access   |
| Approval pending        | Approver has not responded         | Check environment approvals          |
| Cache not restored      | Cache key mismatch                 | Verify key and restoreKeys           |

### **Interview Question: How do you troubleshoot a failed Azure Pipeline?**

**Answer:**

First, I open the failed pipeline run and identify the stage and job where the failure occurred. Then I review the task logs and error messages to identify the root cause.

Depending on the failure, I check source code, dependencies, agent availability, service connections, permissions, variables, artifacts, and deployment configurations. After fixing the issue, I rerun the pipeline and verify that all stages complete successfully.

# **26. Frequently Asked Azure Pipelines Interview Questions**

These questions are important for Azure DevOps Engineer and AWS DevOps Engineer interviews.

### **Q1. What is Azure Pipelines?**

Azure Pipelines is a CI/CD service provided by Microsoft Azure DevOps. It automates application building, testing, and deployment across different environments.

### **Q2. What is the difference between Classic and YAML pipelines?**

Classic pipelines are configured through a GUI, whereas YAML pipelines are configured using YAML files stored in source control.

### **Q3. What is the difference between stages, jobs, and steps?**

A stage represents a major phase of a pipeline. A job is a collection of steps, and a step represents an individual operation such as running a script or executing a task.

### **Q4. What is an agent in Azure Pipelines?**

An agent is a computing infrastructure that executes pipeline jobs.

Types:

- Microsoft-hosted agents.
- Self-hosted agents.

### **Q5. What is the difference between Microsoft-hosted and self-hosted agents?**

Microsoft-hosted agents are managed by Microsoft and provide fresh virtual machines for jobs. Self-hosted agents are managed by the organization and can use custom tools, configurations, and internal network access.

### **Q6. What is a service connection?**

A service connection is a secure connection between Azure DevOps and an external service, such as Azure, AWS, Kubernetes, or Docker Registry.

It allows pipelines to authenticate and interact with external resources.

### **Q7. What is a pipeline artifact?**

A pipeline artifact is a file or collection of files generated by a pipeline and published for later use in subsequent jobs or pipelines.

### **Q8. What is the difference between a pipeline and a release?**

A pipeline is the automation workflow that can perform build, testing, and deployment. A release is the delivery of an application version to an environment. Classic Release Pipelines are a specific Azure DevOps CD mechanism.

### **Q9. What is a deployment job?**

A deployment job is a special job designed to deploy applications to environments and maintain deployment history.

### **Q10. How do you implement approval before production deployment?**

I create a Production environment and configure manual approval checks. The deployment pauses until an authorized person approves it.

### **Q11. What is the purpose of pipeline caching?**

Caching stores reusable dependencies between pipeline runs to reduce build execution time.

### **Q12. What is a pipeline template?**

A template is a reusable YAML file containing common pipeline logic such as stages, jobs, steps, or variables.

### **Q13. What is the difference between parameters and variables?**

Parameters are compile-time inputs, while variables are primarily used for runtime configuration and dynamic values.

### **Q14. What is the purpose of&#x20;**`dependsOn`**?**

`dependsOn` defines dependencies between stages or jobs. It controls execution order.

### **Q15. What is the purpose of&#x20;**`condition`**?**

Conditions determine whether a stage, job, or step should execute based on pipeline status, branch name, or variable values.

### **Q16. How do you deploy the same artifact across multiple environments?**

I build the application once, publish the artifact, and download that same artifact during deployment to Dev, QA, UAT, and Production. Environment-specific configurations are managed separately.

### **Q17. How do you secure secrets in Azure Pipelines?**

I use secret variables, variable groups linked to Azure Key Vault, managed identities where supported, and secure service connections. I avoid hardcoding credentials in YAML files.

### **Q18. Can multiple stages execute in parallel?**

Yes. Multiple stages can execute in parallel when their dependencies permit it and sufficient agent capacity is available.

### **Q19. What is a pipeline schedule?**

A schedule is a cron-based configuration that triggers a pipeline automatically at a predefined time.

### **Q20. What is the difference between&#x20;**`succeeded()`**&#x20;and&#x20;**`always()`**?**

`succeeded()` executes when previous dependencies succeed. `always()` executes regardless of success or failure, including cancellation scenarios, subject to the pipeline execution context.

# **27. Important YAML Syntax for Interview Revision**

Keep these frequently used YAML keywords ready.

| Keyword       | Purpose                              |
| ------------- | ------------------------------------ |
| `trigger`     | CI trigger                           |
| `pr`          | Pull request trigger where supported |
| `schedules`   | Scheduled execution                  |
| `pool`        | Agent pool                           |
| `vmImage`     | Hosted agent image                   |
| `variables`   | Define variables                     |
| `parameters`  | Define parameters                    |
| `stages`      | Define stages                        |
| `stage`       | Create a stage                       |
| `jobs`        | Define jobs                          |
| `job`         | Create a job                         |
| `deployment`  | Deployment job                       |
| `steps`       | Define steps                         |
| `script`      | Execute commands                     |
| `task`        | Execute predefined task              |
| `dependsOn`   | Define dependency                    |
| `condition`   | Control execution                    |
| `environment` | Deployment target                    |
| `strategy`    | Deployment strategy                  |
| `template`    | Reuse YAML configuration             |
| `checkout`    | Checkout repository                  |
| `publish`     | Publish pipeline artifact            |
| `download`    | Download pipeline artifact           |

# **28. Practical Hands-on Tasks**

For interview preparation, don't just read the topics. Practice these tasks in an Azure DevOps project.

**Azure Pipelines practical checklist**

0/22 completed

Create an Azure DevOps organization and project

Create an Azure Repos Git repository

Create a basic YAML pipeline

Configure CI trigger for main and develop branches

Build a Java application using Maven

Publish JUnit test results

Integrate SonarQube into the pipeline

Create and use pipeline variables

Create a variable group

Create parameters for Dev, QA and Prod

Create a reusable step template

Create multiple stages and jobs

Publish and download pipeline artifacts

Configure a Docker build and push task

Connect Azure Container Registry using service connection

Create Dev, QA and Production environments

Configure production approval checks

Configure pipeline caching

Run multiple jobs in parallel

Create a scheduled pipeline

Deploy a Docker application to AKS

Troubleshoot a failed pipeline

Reset checklist

# **29. Most Important Topics to Prepare for Interviews**

For an Azure DevOps Engineer / AWS DevOps Engineer role, prioritize these topics:

**High-priority topics**

Focus first

1. YAML Pipelines and pipeline structure.
2. Stages, Jobs, Steps and Tasks.
3. CI and CD implementation.
4. Variables and Variable Groups.
5. Parameters and Templates.
6. Triggers and Conditions.
7. Artifacts and artifact management.
8. Multi-stage pipelines.
9. Deployment Jobs and Environments.
10. Approvals and Checks.
11. Docker integration.
12. Kubernetes / AKS deployment.
13. Pipeline troubleshooting.

    **Additional topics**

- Pipeline caching.
- Parallel execution.
- Scheduled pipelines.
- Classic pipelines.
- Reusable templates.

## **Final Interview Preparation Tip**

Since you are preparing for AWS DevOps Engineer roles, understand how Azure Pipelines concepts map to AWS CI/CD tools:

| Azure DevOps                              | AWS Equivalent                                                                 |
| ----------------------------------------- | ------------------------------------------------------------------------------ |
| Azure Pipelines                           | AWS CodePipeline                                                               |
| Azure Repos                               | AWS CodeCommit (legacy service; no longer available to new customers) / GitHub |
| Azure Artifacts                           | AWS CodeArtifact                                                               |
| Azure Container Registry                  | Amazon ECR                                                                     |
| Azure Kubernetes Service                  | Amazon EKS                                                                     |
| Azure Key Vault                           | AWS Secrets Manager                                                            |
| Azure Resource Manager service connection | AWS service connection / IAM-based authentication                              |
| Azure Environments                        | Deployment targets and deployment stages                                       |

**My recommendation:** Practise one complete YAML CI/CD pipeline using Maven → SonarQube → Docker → ECR → EKS, and another using Maven → SonarQube → Docker → ACR → AKS. Understanding the common CI/CD concepts across both cloud platforms will help you answer cross-cloud DevOps interview questions confidently.
