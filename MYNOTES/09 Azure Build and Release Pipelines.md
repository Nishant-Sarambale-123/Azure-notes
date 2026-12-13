# **10. Azure Build and Release Pipelines – Interview-Ready Notes**

This is an important topic for Azure DevOps Engineer, AWS DevOps Engineer, and Cloud DevOps Engineer interviews.

Azure Build and Release Pipelines help automate the complete software delivery lifecycle, starting from source code compilation and testing to artifact generation and application deployment.

These notes cover all 15 topics with:

- Detailed concepts and definitions.
- Practical YAML examples.
- Real-time project scenarios.
- Build and deployment workflows.
- Troubleshooting scenarios.
- Frequently asked interview questions.

## **1. Build Pipeline Creation**

### **What is a Build Pipeline?**

A Build Pipeline is an automated workflow that takes source code from a repository, compiles it, runs tests, performs code quality checks, and generates deployable artifacts.

In Azure DevOps, Build Pipelines are primarily used for Continuous Integration (CI).

### **Why do we use Build Pipelines?**

- Automate application compilation.
- Identify errors early.
- Execute unit tests.
- Perform code quality analysis.
- Generate JAR, WAR, DLL, or ZIP files.
- Publish artifacts for deployment.
- Reduce manual build activities.

### **Build Pipeline Workflow**

**Developer pushes code**

Azure Repos / GitHub

**Source code checkout**

Checkout repository

**Dependency installation**

Maven / Gradle / npm

**Application compilation**

Build application

**Unit testing**

JUnit / NUnit / Jest

**Code quality analysis**

SonarQube

**Artifact generation**

JAR / WAR / ZIP / DLL

**Artifact publishing**

Azure Pipeline Artifacts

### **Steps to Create a Build Pipeline**

1. Login to Azure DevOps.
2. Open your Azure DevOps project.
3. Navigate to Pipelines.
4. Click New Pipeline.
5. Select the source repository.
6. Select the repository provider.
7. Choose the appropriate pipeline template or Starter Pipeline.
8. Configure the YAML file.
9. Define the build agent.
10. Add build and testing tasks.
11. Configure artifact publishing.
12. Save and run the pipeline.

### **Example: Basic Maven Build Pipeline**

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self

  - script: mvn clean compile
    displayName: Compile Application

  - script: mvn test
    displayName: Run Unit Tests

  - script: mvn package
    displayName: Package Application

  - task: PublishPipelineArtifact@1
    inputs:
      targetPath: 'target'
      artifact: 'java-build'
      publishLocation: 'pipeline'
```

### **Interview Question: Explain the build pipeline in your project.**

**Answer:**

In my project, we use Azure DevOps YAML pipelines to automate the application build process. Whenever developers push code to the configured branch, the CI pipeline gets triggered.

The pipeline checks out the source code, resolves dependencies using Maven, compiles the application, executes unit tests, performs SonarQube code quality analysis, and generates a JAR artifact. Finally, we publish the artifact so that the release pipeline can download and deploy the same build into different environments.

## **2. Maven Build Integration**

### **What is Maven?**

Apache Maven is a Java build automation and dependency management tool.

It is used to:

- Compile Java source code.
- Download project dependencies.
- Execute unit tests.
- Package applications.
- Generate JAR and WAR files.
- Manage project build lifecycle.

Maven uses an XML configuration file called `pom.xml`.

### **Important Maven Commands**

| Command             | Purpose                                         |
| ------------------- | ----------------------------------------------- |
| `mvn clean`         | Removes previous build output                   |
| `mvn compile`       | Compiles Java source code                       |
| `mvn test`          | Executes unit tests                             |
| `mvn package`       | Creates JAR/WAR package                         |
| `mvn verify`        | Runs verification checks                        |
| `mvn install`       | Installs artifact into local Maven repository   |
| `mvn deploy`        | Publishes artifact to a remote Maven repository |
| `mvn clean install` | Cleans, builds, tests, packages and installs    |

### **Maven Build Lifecycle**

**1. Validate**

**2. Compile**

**3. Test**

**4. Package**

**5. Verify**

**6. Install**

**7. Deploy**

Simplified sequence of Maven's default lifecycle phases. Earlier phases execute when a later phase is invoked.

### **Maven Integration in Azure Pipelines**

Azure DevOps provides a Maven task to execute Maven builds.

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - task: Maven@4
    displayName: Maven Build
    inputs:
      mavenPomFile: 'pom.xml'
      goals: 'clean package'
      publishJUnitResults: true
      testResultsFiles: '**/surefire-reports/TEST-*.xml'
      javaHomeOption: 'JDKVersion'
      jdkVersionOption: '1.17'
```

### **Explanation**

| Property              | Description                  |
| --------------------- | ---------------------------- |
| `Maven@4`             | Maven pipeline task          |
| `mavenPomFile`        | Location of pom.xml          |
| `goals`               | Maven commands to execute    |
| `publishJUnitResults` | Publishes JUnit test results |
| `testResultsFiles`    | Test result file pattern     |
| `jdkVersionOption`    | Java version                 |

### **Real-time Scenario**

Suppose you are working on a Java Spring Boot application.

The developer commits code to the main branch. Azure Pipeline starts automatically, runs `mvn clean package`, generates a JAR file inside the target directory, and publishes it as a pipeline artifact.

The CD pipeline later downloads that JAR and deploys it to the application server.

### **Common Maven Build Failures**

| Issue                        | Possible Solution                               |
| ---------------------------- | ----------------------------------------------- |
| Dependency resolution failed | Verify repository access and dependency version |
| Compilation error            | Check Java source code and JDK compatibility    |
| Java version mismatch        | Configure correct JDK                           |
| Test failures                | Review Surefire test reports                    |
| Maven not found              | Use Maven task or install Maven                 |
| Build timeout                | Optimize dependencies and agent resources       |

### **Interview Question: What is the difference between&#x20;**`mvn package`**&#x20;and&#x20;**`mvn install`**?**

**Answer:**

`mvn package` compiles, tests, and packages the application into a JAR or WAR file.

`mvn install` performs the earlier lifecycle phases and additionally installs the generated artifact into the local Maven repository so other local projects can use it.

## **3. Gradle Build Integration**

### **What is Gradle?**

Gradle is a build automation tool commonly used for Java, Kotlin, Android, and other application projects.

It supports:

- Dependency management.
- Compilation.
- Unit testing.
- Packaging.
- Build automation.
- Incremental builds.
- Build caching.

Gradle uses files such as:

- `build.gradle`
- `build.gradle.kts`
- `settings.gradle`

### **Important Gradle Commands**

| Command               | Purpose                         |
| --------------------- | ------------------------------- |
| `gradle clean`        | Removes previous build output   |
| `gradle build`        | Builds and tests application    |
| `gradle test`         | Runs unit tests                 |
| `gradle assemble`     | Generates application artifacts |
| `gradle check`        | Runs verification tasks         |
| `gradle dependencies` | Displays project dependencies   |

### **Gradle Build Integration in Azure Pipelines**

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - task: Gradle@3
    displayName: Gradle Build
    inputs:
      gradleWrapperFile: 'gradlew'
      tasks: 'clean build'
      publishJUnitResults: true
      testResultsFiles: '**/build/test-results/test/*.xml'
      javaHomeOption: 'JDKVersion'
      jdkVersionOption: '1.17'
```

### **Explanation**

- `gradleWrapperFile`: Location of Gradle wrapper.
- `tasks`: Gradle tasks to execute.
- `publishJUnitResults`: Publishes test results.
- `testResultsFiles`: Test report location.
- `jdkVersionOption`: Java version.

### **What is Gradle Wrapper?**

Gradle Wrapper is a script that allows developers to execute a specific Gradle version without manually installing Gradle on every machine.

Files:

```
gradlew
gradlew.bat
gradle/wrapper/gradle-wrapper.properties
```

Example:

```
./gradlew clean build
```

### **Maven vs Gradle**

| Feature         | Maven            | Gradle                                 |
| --------------- | ---------------- | -------------------------------------- |
| Configuration   | XML              | Groovy / Kotlin DSL                    |
| Main file       | pom.xml          | build.gradle                           |
| Build execution | Lifecycle-based  | Task-based                             |
| Customization   | Convention-based | Highly flexible                        |
| Build caching   | Supported        | Advanced incremental build and caching |
| Common usage    | Enterprise Java  | Java, Kotlin, Android                  |

**Interview Question: Why would you use Gradle instead of Maven?**

Gradle provides flexible task configuration, incremental builds, and build caching. It can be beneficial for large projects where build performance and customization are important.

## **4. .NET Build Integration**

### **What is .NET Build?**

.NET is a development platform from Microsoft used to build applications using languages such as C# and F#.

Azure Pipelines supports building and testing .NET applications using the .NET CLI and Visual Studio Build tasks.

Common project types include:

- ASP.NET Core applications.
- Web APIs.
- MVC applications.
- Console applications.
- Class libraries.
- Windows applications.

### **Important .NET CLI Commands**

| Command          | Purpose                             |
| ---------------- | ----------------------------------- |
| `dotnet restore` | Restores project dependencies       |
| `dotnet build`   | Compiles the application            |
| `dotnet test`    | Executes unit tests                 |
| `dotnet publish` | Prepares application for deployment |
| `dotnet clean`   | Removes previous build output       |
| `dotnet run`     | Runs the application                |
| `dotnet pack`    | Creates NuGet packages              |

### **.NET Build Pipeline YAML**

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - task: UseDotNet@2
    displayName: Install .NET SDK
    inputs:
      packageType: sdk
      version: '8.x'

  - script: dotnet restore
    displayName: Restore Dependencies

  - script: dotnet build --configuration Release --no-restore
    displayName: Build Application

  - script: dotnet test --configuration Release --no-build
    displayName: Run Unit Tests

  - script: dotnet publish -c Release -o $(Build.ArtifactStagingDirectory)
    displayName: Publish Application

  - task: PublishPipelineArtifact@1
    inputs:
      targetPath: '$(Build.ArtifactStagingDirectory)'
      artifact: 'dotnet-app'
```

### **Explanation**

1. `UseDotNet@2` installs the required .NET SDK.
2. `dotnet restore` downloads dependencies.
3. `dotnet build` compiles the application.
4. `dotnet test` executes automated tests.
5. `dotnet publish` prepares deployment files.
6. `PublishPipelineArtifact` publishes the output.

### **Real-time Scenario**

Suppose your organization develops an ASP.NET Core application.

Whenever developers push code to Azure Repos, the pipeline automatically restores NuGet dependencies, builds the application, executes unit tests, and publishes the deployment package.

The release pipeline downloads the package and deploys it to Azure App Service.

### **Interview Question: What is the difference between dotnet build and dotnet publish?**

**Answer:**

`dotnet build` compiles the application and generates build output. `dotnet publish` prepares the application and its required dependencies into a deployment-ready directory that can be deployed to an environment.

## **5. npm Build Integration**

### **What is npm?**

npm stands for Node Package Manager.

It is used to manage dependencies and build applications developed using JavaScript and Node.js.

Common applications include:

- React.
- Angular.
- Vue.js.
- Node.js.
- Express.js.

npm uses `package.json` to maintain project dependencies, scripts, and configuration.

### **Important npm Commands**

| Command         | Purpose                                       |
| --------------- | --------------------------------------------- |
| `npm install`   | Installs dependencies                         |
| `npm ci`        | Performs clean installation using lock file   |
| `npm run build` | Executes build script                         |
| `npm test`      | Executes test script                          |
| `npm audit`     | Checks dependencies for known vulnerabilities |
| `npm start`     | Executes application start script             |
| `npm run lint`  | Executes linting script if configured         |

### **npm Build Pipeline YAML**

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - task: NodeTool@0
    displayName: Install Node.js
    inputs:
      versionSpec: '20.x'

  - script: npm ci
    displayName: Install Dependencies

  - script: npm test -- --watch=false
    displayName: Run Unit Tests

  - script: npm run build
    displayName: Build Application

  - task: PublishPipelineArtifact@1
    inputs:
      targetPath: 'dist'
      artifact: 'frontend-build'
      publishLocation: 'pipeline'
```

Note: The output directory depends on the application framework. For example, Angular and React projects may use different build output paths. The test command also depends on the project's configured test runner.

### **Real-time Scenario**

Suppose you are working on a React frontend application.

1. Developer pushes code to Git.
2. Azure Pipeline gets triggered.
3. Node.js is installed.
4. npm installs dependencies.
5. Unit tests are executed.
6. The React application is built.
7. Static files are generated.
8. Build files are published as artifacts.
9. CD deploys the application to Azure Static Web Apps or another hosting platform.

### **Interview Question: What is the difference between npm install and npm ci?**

**Answer:**

`npm install` installs dependencies and can update the package lock file when required.

`npm ci` performs a clean and reproducible installation using the existing package-lock.json. It is generally preferred in CI pipelines because it ensures dependency consistency.

## **6. Unit Testing**

### **What is Unit Testing?**

Unit testing is a software testing technique in which individual components or functions of an application are tested independently.

The main objective is to verify that each individual unit of code works as expected.

### **Example**

Consider a Java banking application with the following modules:

- Login.
- Account creation.
- Fund transfer.
- Balance inquiry.

Developers write unit tests to validate individual methods before integrating the complete application.

### **Common Unit Testing Frameworks**

| Technology | Testing Framework    |
| ---------- | -------------------- |
| Java       | JUnit, TestNG        |
| .NET       | NUnit, xUnit, MSTest |
| JavaScript | Jest, Mocha, Vitest  |
| Python     | PyTest, unittest     |
| Angular    | Jasmine, Karma       |

### **Unit Testing in Azure Pipelines**

Example using Maven:

```
steps:
  - script: mvn clean test
    displayName: Execute Unit Tests

  - task: PublishTestResults@2
    displayName: Publish Test Results
    inputs:
      testResultsFormat: JUnit
      testResultsFiles: '**/surefire-reports/TEST-*.xml'
      failTaskOnFailedTests: true
```

### **How does it work?**

1. Developer writes application code.
2. Developer writes unit test cases.
3. Code is pushed to the repository.
4. Azure Pipeline starts automatically.
5. Maven executes JUnit tests.
6. Test results are generated in XML format.
7. Azure DevOps publishes test results.
8. Pipeline fails if configured test failure conditions are met.

### **What is Code Coverage?**

Code coverage measures how much of the application source code is executed during testing.

Example:

Suppose an application contains 100 lines of executable code.

If unit tests execute 80 lines, the approximate line coverage is 80%.

\\[ Coverage = \frac{Executed\ Lines}{Total\ Lines}\times100 \\]

### **Benefits**

- Early bug detection.
- Improved code quality.
- Reduced production issues.
- Better confidence during deployments.
- Faster feedback to developers.

### **Interview Question: What happens if unit tests fail in a CI pipeline?**

**Answer:**

If unit tests fail and the pipeline is configured to fail on test failures, the build pipeline stops or marks the relevant stage as failed. The developer reviews the test reports, fixes the code, pushes the changes, and reruns the pipeline.

## **7. Code Quality Analysis**

### **What is Code Quality Analysis?**

Code Quality Analysis is the process of analyzing source code to identify bugs, security vulnerabilities, code smells, duplication, and maintainability issues.

It helps ensure that application code follows coding standards and quality guidelines.

### **Important Code Quality Parameters**

| Parameter        | Description                               |
| ---------------- | ----------------------------------------- |
| Bugs             | Potential coding defects                  |
| Vulnerabilities  | Security weaknesses                       |
| Code Smells      | Code that may create maintenance problems |
| Code Duplication | Repeated code blocks                      |
| Code Coverage    | Percentage of code executed by tests      |
| Maintainability  | How easily code can be modified           |
| Reliability      | Likelihood of software failure            |

### **Common Code Quality Tools**

- SonarQube.
- SonarCloud.
- Checkstyle.
- PMD.
- ESLint.
- SpotBugs.
- Fortify.

### **Code Quality Workflow**

**Developer pushes source code**

**Azure CI pipeline starts**

**Application build and unit tests**

**Code quality analysis**

**Quality Gate evaluation**

Passed

**Continue pipeline**

Failed

**Stop pipeline**

### **Interview Question: Why is code quality analysis important?**

**Answer:**

Code quality analysis helps identify bugs, vulnerabilities, code duplication, and maintainability problems before the application reaches production. It improves software reliability and reduces technical debt.

## **8. SonarQube Integration**

### **What is SonarQube?**

SonarQube is a code quality and security analysis platform used to inspect source code and identify:

- Bugs.
- Vulnerabilities.
- Code smells.
- Code duplication.
- Security hotspots.
- Code coverage issues.

It can be integrated into Azure DevOps CI pipelines.

### **SonarQube Architecture**

[docs.sonarsource.com](https://docs.sonarsource.com/sonarqube-server/2025.3/analyzing-source-code/analysis-overview?utm_source=chatgpt.com)

### **Important SonarQube Components**

**1. SonarQube Server**

Receives analysis reports and processes code quality information.

**2. SonarScanner**

Scans application source code and sends analysis information to the SonarQube server.

**3. Quality Gate**

Evaluates whether the project meets the configured quality requirements.

**4. SonarQube Dashboard**

Displays analysis results, bugs, vulnerabilities, code smells, and coverage.

### **Steps to Integrate SonarQube with Azure DevOps**

1. Install or access a SonarQube server.
2. Install the SonarQube extension in Azure DevOps.
3. Create a SonarQube service connection.
4. Configure authentication securely.
5. Add SonarQube analysis tasks to the YAML pipeline.
6. Execute the build.
7. Review analysis results in SonarQube.
8. Configure quality gate enforcement.

### **Maven + SonarQube YAML Example**

```
steps:
  - task: Maven@4
    displayName: Build and Test
    inputs:
      mavenPomFile: 'pom.xml'
      goals: 'clean verify'

  - task: SonarQubePrepare@7
    inputs:
      SonarQube: 'SonarQube-Service'
      scannerMode: 'other'
      extraProperties: |
        sonar.projectKey=my-java-app
        sonar.projectName=My Java Application

  - task: Maven@4
    displayName: SonarQube Analysis
    inputs:
      mavenPomFile: 'pom.xml'
      goals: 'clean verify sonar:sonar'

  - task: SonarQubePublish@7
    inputs:
      pollingTimeoutSec: '300'
```

This example illustrates the integration structure. In a real pipeline, prepare SonarQube before the Maven build/analysis execution and use the supported SonarQube extension version and configuration for your server.

### **What is a Quality Gate?**

A Quality Gate is a set of conditions used to determine whether source code meets the required quality standards.

Example conditions:

- No new critical bugs.
- No new critical vulnerabilities.
- Minimum new-code coverage.
- Maximum allowed code duplication.
- Maintainability requirements.

If the Quality Gate fails, the pipeline can be configured to prevent further deployment.

### **Difference Between SonarQube and SonarScanner**

| SonarQube                   | SonarScanner          |
| --------------------------- | --------------------- |
| Analysis platform/server    | Analysis client       |
| Stores and displays results | Scans source code     |
| Provides dashboard          | Sends analysis report |
| Evaluates Quality Gate      | Executes scanning     |

### **Interview Question: How do you integrate SonarQube into Azure DevOps?**

**Answer:**

First, I configure the SonarQube server and create a service connection in Azure DevOps. Then I add the SonarQube preparation, analysis, and publishing tasks to the CI pipeline. After the build and testing process, SonarQube analyzes the source code and publishes the results to its dashboard. I configure Quality Gate conditions to ensure that code meets the required quality standards before deployment.

## **9. Artifact Publishing**

### **What is Artifact Publishing?**

Artifact publishing is the process of uploading build output files to Azure DevOps so they can be consumed by subsequent pipeline stages or release pipelines.

Artifacts are generated after successful application compilation and packaging.

### **Examples of Build Artifacts**

| Technology | Artifact                          |
| ---------- | --------------------------------- |
| Java       | JAR / WAR                         |
| .NET       | DLL / ZIP / published application |
| Angular    | dist folder                       |
| React      | build/dist folder                 |
| Python     | Wheel / ZIP                       |
| Docker     | Container image in a registry     |

### **Why do we publish artifacts?**

Imagine a Java application.

The CI pipeline generates:

`payment-service.jar`

Instead of rebuilding the application during every deployment, we publish this JAR as an artifact.

The CD pipeline downloads the same artifact and deploys it to multiple environments.

### **YAML Example**

```
steps:
  - script: mvn clean package
    displayName: Build Java Application

  - task: PublishPipelineArtifact@1
    displayName: Publish Artifact
    inputs:
      targetPath: 'target'
      artifact: 'payment-service'
      publishLocation: 'pipeline'
```

### **Important Variables**

| Variable                            | Purpose                               |
| ----------------------------------- | ------------------------------------- |
| `$(Build.ArtifactStagingDirectory)` | Staging directory for build artifacts |
| `$(Pipeline.Workspace)`             | Pipeline workspace                    |
| `$(Build.BuildId)`                  | Unique build ID                       |
| `$(Build.BuildNumber)`              | Build number                          |

### **Interview Question: Why should we build once and deploy multiple times?**

**Answer:**

Building once and deploying the same artifact across environments ensures consistency. It avoids differences caused by rebuilding source code separately in Dev, QA, UAT, and Production. It also improves traceability and makes rollback easier.

## **10. Artifact Downloading**

### **What is Artifact Downloading?**

Artifact downloading is the process of retrieving previously published build artifacts for deployment or further processing.

For example:

- CI pipeline publishes a JAR.
- CD pipeline downloads the JAR.
- Deployment process copies it to a server.
- Application is restarted.

### **YAML Example**

```
steps:
  - task: DownloadPipelineArtifact@2
    displayName: Download Build Artifact
    inputs:
      artifact: 'payment-service'
      path: '$(Pipeline.Workspace)/download'

  - script: |
      echo "Downloaded artifact"
      ls -la $(Pipeline.Workspace)/download
```

### **Download Artifact from a Previous Pipeline**

If you need to download an artifact from another pipeline, you can use pipeline resources.

```
resources:
  pipelines:
    - pipeline: ci
      source: Java-CI
      trigger: true

steps:
  - download: ci
    artifact: java-build
```

### **Artifact Publishing vs Downloading**

| Publishing                   | Downloading                   |
| ---------------------------- | ----------------------------- |
| Uploads build output         | Retrieves build output        |
| Generally performed in CI    | Generally performed in CD     |
| Uses PublishPipelineArtifact | Uses DownloadPipelineArtifact |
| Creates reusable artifacts   | Consumes reusable artifacts   |

### **Interview Question: How do you pass artifacts between build and release pipelines?**

**Answer:**

I publish the build output using the Publish Pipeline Artifact task. In the deployment pipeline, I use the Download Pipeline Artifact task to retrieve the same artifact. Then I deploy it to the required environment without rebuilding the source code.

## **11. Release Pipelines**

### **What is a Release Pipeline?**

A Release Pipeline is an automated workflow used to deploy application artifacts into different environments.

It is mainly associated with Continuous Delivery and Continuous Deployment.

Azure DevOps provides two approaches:

1. Classic Release Pipelines.
2. YAML Multi-stage Pipelines.

### **Release Pipeline Workflow**

**Build Pipeline**

Build, test, scan and package

**Artifact**

JAR / WAR / ZIP / Container image

**Release Pipeline**

**Dev**

**QA**

**UAT**

**Production**

### **Classic Release Pipeline Creation**

1. Navigate to Azure DevOps.
2. Open Pipelines.
3. Select Releases.
4. Click New Pipeline.
5. Select an appropriate deployment template.
6. Add an artifact source.
7. Configure Dev, QA, UAT, and Production stages.
8. Add deployment tasks.
9. Configure environment variables.
10. Configure approvals and deployment conditions.
11. Save and create a release.

### **YAML Release Pipeline Example**

```
trigger: none

pool:
  vmImage: ubuntu-latest

stages:
  - stage: DeployDev
    jobs:
      - deployment: DeployDev
        environment: Dev
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  artifact: java-build

                - script: echo "Deploying to Dev"

  - stage: DeployProd
    dependsOn: DeployDev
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

For this example, the artifact must have been published by an earlier stage in the same pipeline run. A separate CI pipeline can instead be connected through a pipeline resource.

### **Interview Question: What is the difference between Build Pipeline and Release Pipeline?**

**Answer:**

A Build Pipeline is responsible for compiling source code, running tests, performing code quality checks, and generating artifacts.

A Release Pipeline is responsible for taking those artifacts and deploying them into environments such as Dev, QA, UAT, and Production.

## **12. Deployment Strategies**

### **What are Deployment Strategies?**

Deployment strategies define how a new application version is released into an environment.

They help minimize downtime, reduce deployment risks, and ensure application availability during releases.

Common deployment strategies include:

1. Rolling Deployment.
2. Blue-Green Deployment.
3. Canary Deployment.
4. Recreate Deployment.
5. A/B Testing (related traffic experimentation approach).

### **Why do we need deployment strategies?**

Suppose an organization runs an online banking application.

A new application version needs to be deployed.

We need to ensure:

- Existing users can continue accessing the application.
- Deployment downtime is minimized.
- New versions are tested safely.
- Failed deployments can be rolled back.
- Production stability is maintained.

### **Comparison of Deployment Strategies**

| Strategy   | How it works                              | Downtime / Risk                |
| ---------- | ----------------------------------------- | ------------------------------ |
| Rolling    | Gradually replaces old instances          | Low downtime, gradual exposure |
| Blue-Green | Switches traffic between two environments | Low downtime, quick switching  |
| Canary     | Releases to a small subset first          | Limited initial exposure       |
| Recreate   | Stops old version and starts new version  | Potential downtime             |

## **13. Rolling Deployment**

### **What is Rolling Deployment?**

Rolling Deployment is a deployment strategy where the existing application instances are gradually replaced with new application instances.

Instead of stopping the entire application, we update instances in batches.

### **Example**

Suppose we have an application running on 5 Kubernetes pods.

Current version:

`Application v1`

We need to deploy:

`Application v2`

During rolling deployment:

1. One old pod is terminated.
2. One new pod starts.
3. The new pod becomes healthy.
4. Another old pod is replaced.
5. This continues until all pods run v2.

### **Rolling Deployment Architecture**

[Blue-Green vs Canary vs Rolling Deployments in Kubernetes: How to Choose the Right One](https://images.openai.com/static-rsc-4/3LXyl-0FMSRR7YCez8-Np0TsVLSzxCjVjnPdigO5gd0u6mJ7m8jgSikBbWwrmxM-VEKI3_TXfvxTEGsxMB_GOzmxaKFwuRgdkea5tfVQUSp8TapS53gKD2l7ek8I9wV3n124c8G-aF5RtPJlEKYnHeNnS6ax4amXCBU2vzpa8Sw?purpose=inline)

[cloudoptimo.com](https://www.cloudoptimo.com/blog/blue-green-vs-canary-vs-rolling-deployments-in-kubernetes-how-to-choose-the-right-one/?utm_source=chatgpt.com)

### **Kubernetes YAML Example**

```
apiVersion: apps/v1
kind: Deployment

metadata:
  name: payment-app

spec:
  replicas: 5

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1

  selector:
    matchLabels:
      app: payment-app

  template:
    metadata:
      labels:
        app: payment-app

    spec:
      containers:
        - name: payment-app
          image: myacr.azurecr.io/payment-app:v2
          ports:
            - containerPort: 8080
```

### **Important Parameters**

**maxSurge: 1**

Allows Kubernetes to create one additional pod above the desired replica count during the update.

**maxUnavailable: 1**

Allows one pod to be unavailable during the update.

### **Advantages**

- Minimal downtime.
- No need for a complete second environment.
- Gradual deployment.
- Suitable for Kubernetes applications.

### **Disadvantages**

- Old and new versions run simultaneously during deployment.
- Rollback can take time.
- Database compatibility must be considered.

### **Real-time Scenario**

Suppose a banking application runs on AKS with 10 replicas.

During a new release, Kubernetes gradually replaces old pods with new pods while maintaining application availability.

Azure Pipelines triggers the deployment using Helm or Kubernetes manifests.

### **Interview Question: How do you perform rolling deployment in AKS?**

**Answer:**

I use Kubernetes Deployment resources with the RollingUpdate strategy. I configure parameters such as `maxSurge` and `maxUnavailable`, update the container image version, and monitor pod health using Kubernetes rollout status commands.

Useful commands:

```
kubectl rollout status deployment/payment-app

kubectl get pods

kubectl describe deployment payment-app

kubectl rollout history deployment/payment-app
```

## **14. Blue-Green Deployment**

### **What is Blue-Green Deployment?**

Blue-Green Deployment is a deployment strategy where two identical environments are maintained:

- Blue Environment: Currently running production version.
- Green Environment: New application version.

The new version is deployed to Green while Blue continues serving production traffic.

After successful testing, traffic is switched from Blue to Green.

### **Example**

Suppose:

- Blue runs Application v1.
- Green runs Application v2.

Initially, users access Blue.

After the Green environment is tested successfully, the load balancer or routing configuration is updated to send production traffic to Green.

### **Blue-Green Architecture**

[What is your deployment strategy? | by Migara Pramod | Geek Culture | Medium](https://images.openai.com/static-rsc-4/4MBgYCPMaei7xmkcYHdcAkXxKPpsW2grzWcYZ2hPyELGdCWcKqWIa4M5fyTcp8nE4WDhku8-ATG7rHqTz3ZnRTyZAeJJKmVqvEe7f7MD8dgeMrXwRk3lsIngIqIAE6ip0jd0AOEO4yvhOwdg0sZSy5aGxbeV_sNz84zcZqJoDEA?purpose=inline)

[medium.com](https://medium.com/geekculture/what-is-your-deployment-strategy-51811b4ed973?utm_source=chatgpt.com)

### **Deployment Workflow**

1. Blue environment is serving users.
2. Deploy the new version to Green.
3. Perform smoke testing on Green.
4. Verify application health.
5. Switch production traffic to Green.
6. Monitor application performance.
7. Keep Blue available temporarily for rollback.

### **Advantages**

- Minimal downtime.
- Easy rollback.
- New version can be tested before switching.
- Clear separation between old and new environments.

### **Disadvantages**

- Requires additional infrastructure.
- Can increase cloud costs.
- Database changes may complicate rollback.
- Traffic switching needs careful configuration.

### **Example Using Kubernetes Services**

Suppose two deployments exist:

```
payment-blue
payment-green
```

Initially, the Kubernetes Service selects:

```
selector:
  app: payment-blue
```

After validating Green, change the service selector:

```
selector:
  app: payment-green
```

Now traffic is routed to the Green pods.

This is a simplified example; production implementations should also account for readiness, connection draining, and service compatibility.

### **Interview Question: How do you implement Blue-Green Deployment?**

**Answer:**

I maintain two separate application environments, Blue and Green. The existing production version runs in Blue, while the new version is deployed to Green. After successful testing and health checks, I switch traffic using a load balancer or Kubernetes Service. If any issue occurs, I can switch traffic back to Blue, provided the previous version remains compatible with shared data and dependencies.

## **15. Canary Deployment**

### **What is Canary Deployment?**

Canary Deployment is a deployment strategy where a new application version is initially released to a small percentage of users or traffic.

If the new version performs successfully, traffic is gradually increased.

If errors or performance issues are detected, the deployment can be stopped or rolled back.

### **Example**

Suppose an e-commerce application has 10,000 active users.

We want to release Application v2.

Instead of sending all users to the new version:

- 5% traffic goes to v2.
- 95% traffic remains on v1.

After monitoring the new version, traffic can be increased:

- 25% to v2.
- 50% to v2.
- 100% to v2.

The percentages are illustrative and depend on the deployment strategy.

### **Canary Deployment Architecture**

[Release Strategies in Kubernetes: From Canary Deployments to Progressive Delivery | by Salwan Mohamed | Medium](https://images.openai.com/static-rsc-4/cJv-pV783BplnCagXuIGxMXBqXegytfCgb2d41e4L1IX2b9mRyj1mQ3xopxBN8MN81iTAJ39b2j7Osb6AhkIOuVlX5tNp4hJOVoSgoWRxWZeSjggWFFNZ4gCgGwEMAct72L7vXbZddVK5lE8azgCzPT-izJFcsihlrKBHd54J3A?purpose=inline)

[medium.com](https://medium.com/%40salwan.mohamed/release-strategies-in-kubernetes-from-canary-deployments-to-progressive-delivery-b8ea8fdf7906?utm_source=chatgpt.com)

### **Canary Deployment Workflow**

1. Existing application version serves all traffic.
2. Deploy a new application version.
3. Route a small percentage of traffic to the new version.
4. Monitor error rates, latency, and application health.
5. Increase traffic gradually if metrics are healthy.
6. Complete the rollout.
7. Roll back if the new version causes problems.

### **Advantages**

- Limited initial exposure.
- Real production testing.
- Reduced deployment risk.
- Gradual rollout.
- Easy to stop a problematic release.

### **Disadvantages**

- Requires traffic routing configuration.
- Monitoring is essential.
- More complicated deployment architecture.
- Old and new versions must coexist.

### **Canary Deployment in Kubernetes**

Canary deployments can be implemented using:

- Ingress controllers.
- Service meshes such as Istio.
- Gateway API implementations.
- Progressive delivery tools such as Argo Rollouts.
- Traffic management capabilities of supported cloud platforms.

A standard Kubernetes Deployment does not automatically provide percentage-based traffic splitting.

### **Interview Question: What is the difference between Blue-Green and Canary Deployment?**

| Blue-Green                              | Canary                              |
| --------------------------------------- | ----------------------------------- |
| Two separate environments               | Gradual exposure to new version     |
| Traffic switches between environments   | Traffic is split progressively      |
| Usually a larger traffic switch         | Starts with a small percentage      |
| Fast rollback through traffic switch    | Stop rollout and route traffic back |
| Requires duplicate environment capacity | Requires traffic management         |

**Interview Answer:**

In Blue-Green deployment, we maintain two environments and switch traffic from the old environment to the new environment after validation.

In Canary deployment, we gradually release the new version to a small percentage of users and increase traffic based on monitoring results.

# **16. Rollback Strategies**

### **What is Rollback?**

Rollback is the process of reverting an application to a previously stable version when a new deployment causes issues.

Rollback is important in production environments because deployments may introduce:

- Application bugs.
- Performance issues.
- Configuration errors.
- Database connectivity issues.
- Dependency failures.
- Unexpected application crashes.

### **Why do we need Rollback?**

Suppose we deployed:

`payment-service:v2`

After deployment, users start experiencing payment failures.

The previous stable version was:

`payment-service:v1`

We need to restore the previous working version as quickly as possible.

### **Common Rollback Strategies**

**1. Kubernetes Rollback**

Revert to a previous Kubernetes Deployment revision.

```
kubectl rollout history deployment/payment-app

kubectl rollout undo deployment/payment-app

kubectl rollout status deployment/payment-app
```

To revert to a specific revision:

```
kubectl rollout undo deployment/payment-app --to-revision=2
```

**2. Docker Image Rollback**

Deploy the previously tested Docker image.

```
kubectl set image deployment/payment-app \
  payment-app=myacr.azurecr.io/payment-app:v1
```

**3. Blue-Green Rollback**

Switch production traffic back to the previous stable environment.

**4. Canary Rollback**

Stop the progressive rollout and route traffic back to the stable application version.

**5. Artifact-based Rollback**

Download the previously published stable artifact and redeploy it.

### **Rollback Workflow**

**Deploy Application v2**

**Health Checks and Monitoring**

Healthy

**Continue v2**

Unhealthy

**Rollback**

**Restore Previous Stable Version v1**

### **Rollback Best Practices**

- Maintain versioned artifacts.
- Use immutable Docker image tags.
- Maintain deployment history.
- Configure health checks.
- Monitor application metrics.
- Keep previous stable versions available.
- Automate rollback where appropriate.
- Test rollback procedures regularly.
- Use backward-compatible database migrations.

### **Important: Application Rollback vs Database Rollback**

Application rollback is generally easier because we can redeploy an earlier application version.

Database rollback can be more complicated because data may already have been modified by the new application version.

For example, if a new release adds a database column and starts storing new data, reverting the application does not automatically undo the database changes.

A safer approach is to use backward-compatible database migrations and carefully planned recovery procedures.

### **Interview Question: How do you perform rollback in production?**

**Answer:**

First, I identify the failed deployment and check application health, logs, and monitoring metrics. If the new version is causing production issues, I redeploy the previous stable artifact or Docker image.

For Kubernetes applications, I can use `kubectl rollout undo` to revert the Deployment to its previous revision. After rollback, I verify pod health, service availability, and application functionality.

# **17. Real-Time Project Scenario – End-to-End Build and Release Pipeline**

This is one of the most important areas for interviews.

### **Project: Java Spring Boot Application on AKS**

**Technology Stack**

| Component            | Technology               |
| -------------------- | ------------------------ |
| Source Code          | Azure Repos / GitHub     |
| Build Tool           | Maven                    |
| Programming Language | Java                     |
| Unit Testing         | JUnit                    |
| Code Quality         | SonarQube                |
| Containerization     | Docker                   |
| Container Registry   | Azure Container Registry |
| Deployment           | Azure Kubernetes Service |
| CI/CD                | Azure Pipelines          |
| Monitoring           | Azure Monitor / Grafana  |

### **Complete Architecture**

[Making Java Spring Boot (with containerization) work with Azure DevOps | by Eason | Medium](https://images.openai.com/static-rsc-4/3fUJF59--WBnBeJFkt0ycDIN78xBgcCoxHYLovWmTm_O-_69Cvd5ojLdzyiW_UwC-8fbM8iktJqe8sj8nPBzMYUOG6sjI6lcp-ntyNDx51AXgX1gWcZF2I1irPGWhRJGbYa7G4jUabEuAqOhpsLRact5XqdWZjYT9Qlw0x5zO7Q?purpose=inline)

[medium.com](https://medium.com/%40easonlai888/making-java-spring-boot-with-containerization-work-with-azure-devops-f29ee1b4b377?utm_source=chatgpt.com)

### **Step-by-step Project Explanation**

**Step 1: Developer Commit**

Developers push Java application code to Azure Repos.

**Step 2: Build Pipeline Trigger**

The CI pipeline automatically triggers when code is pushed to the main or develop branch.

**Step 3: Maven Build**

Maven downloads dependencies, compiles source code, and generates the application JAR.

**Step 4: Unit Testing**

JUnit executes automated test cases to validate application functionality.

**Step 5: SonarQube Analysis**

SonarQube analyzes source code for bugs, vulnerabilities, code smells, and code coverage.

**Step 6: Docker Image Creation**

The Docker image is created using the application Dockerfile.

**Step 7: Push Image to ACR**

The Docker image is pushed to Azure Container Registry using a service connection.

**Step 8: Artifact Publishing**

Build artifacts and deployment-related files are published for downstream stages.

**Step 9: Release Pipeline**

The deployment pipeline downloads the required artifacts and deploys the application to AKS.

**Step 10: Environment Deployment**

The application is deployed to Dev, QA, UAT, and Production.

**Step 11: Production Approval**

The production environment requires approval from the authorized release manager.

**Step 12: Monitoring and Rollback**

After deployment, application logs, pod health, CPU, memory, and application performance are monitored. If deployment fails, we can roll back to the previous stable version.

# **18. Frequently Asked Interview Questions**

These are important questions to practise for 3+ years DevOps Engineer interviews.

### **Build Pipeline Questions**

**Q1. What is a Build Pipeline?**

A Build Pipeline is an automated process that compiles source code, resolves dependencies, executes unit tests, performs code quality analysis, and generates deployable artifacts.

**Q2. What is the difference between Maven and Gradle?**

Maven uses XML-based configuration through `pom.xml`, whereas Gradle uses Groovy or Kotlin DSL. Gradle provides flexible task configuration and advanced build caching.

**Q3. What is the purpose of npm ci?**

It installs dependencies using the existing package-lock.json and provides a clean, reproducible dependency installation for CI environments.

**Q4. What is the difference between dotnet build and dotnet publish?**

`dotnet build` compiles the application, whereas `dotnet publish` prepares deployment-ready application files.

**Q5. What happens when a build fails?**

The pipeline reports a failed status. I inspect the failed task logs, identify the root cause, fix the issue, and rerun the pipeline.

### **Testing and Code Quality Questions**

**Q6. What is unit testing?**

Unit testing validates individual functions or components independently to ensure they work correctly.

**Q7. What is SonarQube?**

SonarQube is a code quality and security analysis platform used to identify bugs, vulnerabilities, code smells, duplication, and coverage issues.

**Q8. What is a Quality Gate?**

A Quality Gate is a set of predefined conditions that determines whether source code meets the required quality standards.

**Q9. What is the difference between code coverage and code quality?**

Code coverage measures how much code is executed during testing. Code quality evaluates characteristics such as bugs, vulnerabilities, maintainability, and duplication.

### **Artifact Questions**

**Q10. What is an artifact?**

An artifact is a file or collection of files generated during the build process that can be used for deployment or further processing.

**Q11. Why do we publish artifacts?**

We publish artifacts so that deployment pipelines can retrieve and deploy the same tested application package without rebuilding it.

**Q12. What is the difference between artifact publishing and downloading?**

Publishing uploads generated files to Azure DevOps, whereas downloading retrieves those files for deployment or other pipeline activities.

### **Deployment Questions**

**Q13. What is a Release Pipeline?**

A Release Pipeline automates application deployment to different environments such as Dev, QA, UAT, and Production.

**Q14. What is Rolling Deployment?**

Rolling deployment gradually replaces old application instances with new instances without taking down the entire application.

**Q15. What is Blue-Green Deployment?**

Blue-Green deployment maintains two separate environments and switches production traffic to the new environment after successful validation.

**Q16. What is Canary Deployment?**

Canary deployment initially releases a new application version to a small percentage of users and gradually increases traffic based on monitoring results.

**Q17. What is the difference between Rolling and Blue-Green Deployment?**

Rolling deployment replaces instances gradually within an environment. Blue-Green deployment uses two separate environments and switches traffic between them.

**Q18. What is rollback?**

Rollback is the process of restoring a previously stable application version after a failed or problematic deployment.

**Q19. How do you implement zero-downtime deployment?**

I use deployment strategies such as Rolling or Blue-Green, configure health checks and readiness probes, maintain sufficient application replicas, and monitor application availability during deployment.

**Q20. How do you ensure the same artifact is deployed across environments?**

I build the application once, publish the artifact, and download the same artifact for deployment to Dev, QA, UAT, and Production. I maintain environment-specific configurations separately.

# **19. Practical Hands-on Tasks**

Practise these activities in an Azure DevOps organization. They will help you explain implementation rather than just definitions.

**Hands-on learning tracker**

0/20

Create a Java Maven build pipeline

Integrate Gradle build into Azure Pipelines

Create a .NET build pipeline

Create an npm build pipeline

Configure Java JUnit unit testing

Publish test results in Azure DevOps

Configure code coverage reporting

Integrate SonarQube with Azure Pipelines

Configure SonarQube Quality Gate

Publish JAR/WAR files as Pipeline Artifacts

Download artifacts in a deployment stage

Create a Classic Release Pipeline

Create a YAML multi-stage release pipeline

Deploy application to Dev and QA environments

Configure Production approval

Implement Kubernetes Rolling Deployment

Practise Blue-Green Deployment

Understand Canary Deployment using traffic splitting

Perform Kubernetes rollback using kubectl

Implement deployment health checks

Reset progress

# **20. Important Topics – Last-Minute Interview Revision**

| Topic                | What you must know                 |
| -------------------- | ---------------------------------- |
| Build Pipeline       | Source code to build artifact      |
| Maven                | pom.xml, lifecycle, goals          |
| Gradle               | build.gradle, tasks, wrapper       |
| .NET                 | restore, build, test, publish      |
| npm                  | install, ci, build, test           |
| Unit Testing         | JUnit, NUnit, Jest                 |
| Code Quality         | Bugs, vulnerabilities, code smells |
| SonarQube            | Scanner, server, Quality Gate      |
| Artifact Publishing  | PublishPipelineArtifact            |
| Artifact Downloading | DownloadPipelineArtifact           |
| Release Pipeline     | Artifact to deployment             |
| Rolling              | Gradually replace instances        |
| Blue-Green           | Switch between two environments    |
| Canary               | Gradual traffic exposure           |
| Rollback             | Restore previous stable version    |

## **21. Important Commands to Remember**

```
# Maven
mvn clean package
mvn clean verify

# Gradle
./gradlew clean build
./gradlew test

# .NET
dotnet restore
dotnet build
dotnet test
dotnet publish

# npm
npm ci
npm test
npm run build

# Docker
docker build -t payment-app:v1 .
docker push myacr.azurecr.io/payment-app:v1

# Kubernetes deployment
kubectl get pods
kubectl get deployments
kubectl rollout status deployment/payment-app
kubectl rollout history deployment/payment-app
kubectl rollout undo deployment/payment-app
```

**My recommendation for your AWS DevOps Engineer interview preparation:** Give maximum attention to Maven/Gradle builds, SonarQube, artifact management, Docker image publishing, deployment strategies, and Kubernetes rollback. These concepts are transferable to AWS CodeBuild, CodePipeline, ECR, and EKS.

The most important practical exercise is to build one complete pipeline:

**Git → Maven → JUnit → SonarQube → Docker → ECR/ACR → EKS/AKS → Monitoring → Rollback.**
