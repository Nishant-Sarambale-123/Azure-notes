# **Docker and Container Integration – Complete Interview Notes**

These notes cover Docker fundamentals, architecture, Dockerfiles, images, containers, volumes, networking, Docker Compose, ACR, image security, Azure Pipelines integration, and deployment to AKS.

# Docker and Container Integration – Complete Notes

## 1. Container Fundamentals

### What is Containerization?

Containerization is a technology used to package an application along with its dependencies, libraries, configuration files, and runtime into a single portable unit called a container.

A container provides an isolated environment to run an application.

It ensures that an application behaves consistently across different environments.

### Why Do We Need Containers?

Before containerization, applications were deployed directly on physical servers or virtual machines.

This created several problems:

- Application dependency conflicts.
- Different runtime versions.
- Environment configuration issues.
- Difficult application migration.
- Slow deployment.
- Resource consumption.
- Inconsistent development and production environments.

Containers solve these problems by packaging applications and their dependencies together.

### What is Docker?

Docker is a containerization platform used to build, package, distribute, and run applications inside containers.

Docker helps developers and DevOps engineers create consistent application environments.

### Benefits of Docker

- Portability across environments.
- Faster application deployment.
- Lightweight compared to virtual machines.
- Application isolation.
- Easy scaling.
- Consistent development and production environments.
- Simplified CI/CD integration.
- Better resource utilization.

### Containers vs Virtual Machines

| Feature        | Containers                               | Virtual Machines                             |
| -------------- | ---------------------------------------- | -------------------------------------------- |
| Virtualization | OS-level virtualization                  | Hardware-level virtualization                |
| OS             | Share host kernel                        | Each VM has its own guest OS                 |
| Startup time   | Usually seconds or less                  | Usually longer                               |
| Resource usage | Lightweight                              | More resource-intensive                      |
| Isolation      | Process and namespace isolation          | Stronger OS-level isolation boundary         |
| Portability    | Highly portable                          | Portable but generally larger                |
| Use case       | Microservices and application deployment | Full OS environments and legacy applications |

### Containerization Architecture

```
+----------------------------------+
|          Application             |
+----------------------------------+
|       Application Libraries     |
+----------------------------------+
|       Container Runtime          |
+----------------------------------+
|          Host OS Kernel          |
+----------------------------------+
|          Infrastructure          |
+----------------------------------+
```

### Container Lifecycle

1. Developer writes application code.
2. Dockerfile is created.
3. Docker image is built.
4. Image is pushed to a container registry.
5. Container is created from the image.
6. Application runs inside the container.
7. Container is monitored and managed.
8. Container is stopped or removed when no longer needed.

### Container Use Cases

- Microservices architecture.
- CI/CD pipelines.
- Application modernization.
- Development and testing.
- Cloud-native applications.
- Kubernetes deployments.
- Scalable web applications.

---

## 2. Docker Architecture

### What is Docker Architecture?

Docker follows a client-server architecture.

It consists of the following main components:

1. Docker Client.
2. Docker Daemon.
3. Docker Host.
4. Docker Images.
5. Docker Containers.
6. Docker Registry.

### Docker Client

Docker Client is the command-line interface used to interact with Docker.

Examples:

```
docker build
docker pull
docker push
docker run
docker ps
docker stop
```

The Docker client sends requests to the Docker daemon through the Docker API.

### Docker Daemon

Docker Daemon (`dockerd`) is a background service responsible for managing Docker objects.

It manages:

- Images.
- Containers.
- Networks.
- Volumes.
- Container lifecycle operations.

### Docker Host

Docker Host is the machine where Docker Engine runs.

It can be:

- Linux server.
- Windows server with supported container configuration.
- Developer laptop.
- Cloud virtual machine.

### Docker Registry

A Docker Registry stores and distributes Docker images.

Examples:

- Docker Hub.
- Azure Container Registry (ACR).
- Amazon Elastic Container Registry (ECR).
- Google Artifact Registry.
- Private container registries.

### Docker Architecture Diagram

```
          Developer
              |
              v
       Docker Client
              |
         Docker API
              |
              v
       Docker Daemon
              |
      +-------+-------+
      |       |       |
      v       v       v
   Images  Containers Networks
              |
              v
         Docker Host
              |
              v
       Container Registry
```

### Docker Engine

Docker Engine is the core technology used to build and run containers.

It includes:

- Docker daemon.
- Docker CLI.
- Docker APIs.
- Container runtime integration.

Modern Docker Engine commonly uses containerd and lower-level runtime components such as runc to manage containers.

### Docker Architecture Interview Question

**Q: Explain Docker architecture.**

Docker follows a client-server architecture. The Docker client sends commands to the Docker daemon through the Docker API. The daemon builds images, creates containers, manages networks and volumes, and communicates with registries to pull or push images.

---

## 3. Dockerfile

### What is a Dockerfile?

A Dockerfile is a text file containing instructions used to build a Docker image.

It defines:

- Base image.
- Working directory.
- Application dependencies.
- Application files.
- Environment variables.
- Network port metadata.
- Startup commands.

### Why Do We Need a Dockerfile?

A Dockerfile automates image creation.

Instead of manually configuring an environment every time, we define the steps once and build a consistent image.

### Important Dockerfile Instructions

| Instruction | Description                                                                    |
| ----------- | ------------------------------------------------------------------------------ |
| FROM        | Defines the base image                                                         |
| WORKDIR     | Sets the working directory                                                     |
| COPY        | Copies files from build context                                                |
| ADD         | Copies files and supports additional features such as local archive extraction |
| RUN         | Executes commands during image build                                           |
| ENV         | Sets environment variables                                                     |
| ARG         | Defines build-time variables                                                   |
| EXPOSE      | Documents the intended container listening port                                |
| USER        | Sets the user for subsequent instructions and runtime                          |
| CMD         | Defines the default command and arguments                                      |
| ENTRYPOINT  | Defines the executable to run                                                  |
| LABEL       | Adds image metadata                                                            |
| VOLUME      | Declares a mount point for persistent or external data                         |

### Example Dockerfile for Java Application

```
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY target/application.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Explanation

- `FROM`: Uses Java 17 runtime as the base image.
- `WORKDIR`: Sets `/app` as the working directory.
- `COPY`: Copies the application JAR into the image.
- `EXPOSE`: Documents port 8080.
- `ENTRYPOINT`: Starts the Java application.

### Example Dockerfile for Python Application

```
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

### Example Dockerfile for Node.js Application

```
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### CMD vs ENTRYPOINT

| Feature     | CMD                                         | ENTRYPOINT                             |
| ----------- | ------------------------------------------- | -------------------------------------- |
| Purpose     | Default command or arguments                | Main executable                        |
| Override    | Easily overridden by `docker run` command   | Can be overridden using `--entrypoint` |
| Usage       | Default application arguments or command    | Fixed application startup executable   |
| Combination | Can provide default arguments to ENTRYPOINT | Can work together with CMD             |

Example:

```
FROM ubuntu:24.04

ENTRYPOINT ["echo"]

CMD ["Hello Docker"]
```

Run:

```
docker run my-image
```

Output:

```
Hello Docker
```

Override CMD:

```
docker run my-image "Hello DevOps"
```

Output:

```
Hello DevOps
```

### COPY vs ADD

| COPY                                     | ADD                                                         |
| ---------------------------------------- | ----------------------------------------------------------- |
| Copies files and directories             | Copies files and directories                                |
| Simple and predictable                   | Supports additional features                                |
| Preferred for normal file copying        | Can extract local tar archives                              |
| Does not automatically fetch remote URLs | Remote URL support has security and behavior considerations |

**Best Practice:** Prefer `COPY` unless an `ADD` feature is specifically required.

### ARG vs ENV

| ARG                                                              | ENV                                            |
| ---------------------------------------------------------------- | ---------------------------------------------- |
| Build-time variable                                              | Environment variable                           |
| Available during image build                                     | Available to build instructions and containers |
| Can be passed using `--build-arg`                                | Can be overridden at runtime                   |
| Not automatically persisted as runtime environment configuration | Persists in the image configuration            |

Example:

```
ARG APP_VERSION=1.0

ENV APP_ENV=production
```

Build:

```
docker build --build-arg APP_VERSION=2.0 -t my-app:v2 .
```

### Dockerfile Best Practices

- Use trusted base images.
- Prefer minimal images.
- Use specific image versions instead of `latest`.
- Use multi-stage builds.
- Avoid running applications as root.
- Do not store passwords or API keys in Dockerfiles.
- Use `.dockerignore`.
- Minimize unnecessary layers.
- Keep images updated.
- Scan images for vulnerabilities.

### .dockerignore

A `.dockerignore` file prevents unnecessary files from being included in the Docker build context.

Example:

```
.git
node_modules
target
.env
*.log
README.md
```

This helps reduce image build time and avoids accidentally including sensitive or unnecessary files.

---

## 4. Docker Images

### What is a Docker Image?

A Docker image is an immutable, read-only template used to create containers.

It contains:

- Application code.
- Runtime.
- Dependencies.
- Libraries.
- Configuration.
- Image metadata.

### Image Layers

Docker images are built using layers.

Each Dockerfile instruction can create a new filesystem layer or modify image configuration.

Example:

```
FROM ubuntu:24.04

RUN apt-get update

RUN apt-get install -y nginx

COPY index.html /var/www/html/index.html

CMD ["nginx", "-g", "daemon off;"]
```

Image layer concept:

```
+------------------------------+
|          CMD                 |
+------------------------------+
|        COPY files            |
+------------------------------+
|       Install NGINX          |
+------------------------------+
|       apt-get update         |
+------------------------------+
|       Ubuntu Base Image      |
+------------------------------+
```

### What is Docker Image Layering?

Each image is composed of filesystem layers.

Docker can reuse unchanged layers from previous builds, reducing build time and storage usage.

### List Docker Images

```
docker images
```

### Pull Image

```
docker pull nginx:latest
```

### Build Image

```
docker build -t my-app:v1 .
```

### Inspect Image

```
docker inspect my-app:v1
```

### Remove Image

```
docker rmi my-app:v1
```

### Remove Unused Images

```
docker image prune
```

### Docker Image vs Container

| Image                           | Container                                |
| ------------------------------- | ---------------------------------------- |
| Template                        | Running or stopped instance              |
| Read-only image layers          | Writable container layer on top of image |
| Used to create containers       | Created from an image                    |
| Stored locally or in a registry | Managed by container runtime             |

---

## 5. Docker Containers

### What is a Docker Container?

A Docker container is an isolated running instance of a Docker image.

It contains the application process and its runtime environment.

Containers share the host OS kernel but have isolated process, filesystem, and networking views.

### Create and Run Container

```
docker run -d --name my-nginx -p 8080:80 nginx
```

Explanation:

- `-d`: Runs container in the background.
- `--name`: Assigns a container name.
- `-p`: Maps host port 8080 to container port 80.
- `nginx`: Image name.

### List Running Containers

```
docker ps
```

### List All Containers

```
docker ps -a
```

### Start Container

```
docker start my-nginx
```

### Stop Container

```
docker stop my-nginx
```

### Restart Container

```
docker restart my-nginx
```

### Remove Container

```
docker rm my-nginx
```

### Execute Command Inside Container

```
docker exec -it my-nginx /bin/sh
```

### View Container Logs

```
docker logs my-nginx
```

Follow logs:

```
docker logs -f my-nginx
```

### Inspect Container

```
docker inspect my-nginx
```

### Check Container Resource Usage

```
docker stats
```

### Container Lifecycle

```
Created
   |
   v
Running
   |
   v
Stopped
   |
   v
Removed
```

### Docker Container vs Virtual Machine

A container shares the host kernel, whereas a VM runs its own guest operating system on virtualized hardware.

Containers are generally faster to start and more resource-efficient for application workloads.

---

## 6. Docker Volumes

### What is a Docker Volume?

A Docker volume is a mechanism used to persist data outside the container's writable layer.

Container data stored only in the writable layer can disappear when the container is removed.

Volumes allow data to survive container replacement.

### Why Do We Need Volumes?

Examples:

- Database storage.
- Application uploads.
- Logs.
- Reports.
- Configuration files.
- Shared application data.

### Types of Docker Storage

1. Volumes.
2. Bind mounts.
3. tmpfs mounts.

### Docker Volumes

Volumes are managed by Docker.

Create volume:

```
docker volume create app-data
```

List volumes:

```
docker volume ls
```

Inspect volume:

```
docker volume inspect app-data
```

Run container with volume:

```
docker run -d \
  --name mysql-db \
  -v mysql-data:/var/lib/mysql \
  mysql:8
```

Remove volume:

```
docker volume rm app-data
```

### Bind Mounts

Bind mounts connect a specific host directory or file to a container path.

Example:

```
docker run -d \
  --name nginx \
  -v /home/user/html:/usr/share/nginx/html \
  -p 8080:80 \
  nginx
```

### Volume vs Bind Mount

| Feature     | Volume                    | Bind Mount                          |
| ----------- | ------------------------- | ----------------------------------- |
| Managed by  | Docker                    | Host filesystem                     |
| Host path   | Managed by Docker         | Explicit host path                  |
| Portability | Generally better          | Depends on host directory structure |
| Use case    | Persistent container data | Development and sharing host files  |

### Important Interview Point

Docker volumes are useful for standalone containers and Docker Compose. In Kubernetes, persistent data is typically managed through PersistentVolumes, PersistentVolumeClaims, and StorageClasses.

---

## 7. Docker Networks

### What is Docker Networking?

Docker networking allows containers to communicate with:

- Other containers.
- The Docker host.
- External systems.
- Internet services.

### Docker Network Types

#### Bridge Network

- Default network driver for many standalone Docker containers.
- Containers on the same user-defined bridge can communicate with each other.
- Supports port publishing for external access.

Create network:

```
docker network create app-network
```

Run container:

```
docker run -d \
  --name app1 \
  --network app-network \
  nginx
```

#### Host Network

- Container shares the host network namespace on supported Linux configurations.
- No separate container network isolation.
- Port publishing is generally unnecessary and ignored.

```
docker run --network host nginx
```

#### None Network

Disables normal container network connectivity.

```
docker run --network none nginx
```

#### Overlay Network

An overlay network enables communication between containers across multiple Docker hosts when used with an appropriate multi-host networking setup, such as Docker Swarm.

### Docker Network Commands

List networks:

```
docker network ls
```

Create network:

```
docker network create my-network
```

Inspect network:

```
docker network inspect my-network
```

Connect container:

```
docker network connect my-network my-container
```

Disconnect container:

```
docker network disconnect my-network my-container
```

Delete network:

```
docker network rm my-network
```

### Docker Network Drivers

| Driver  | Purpose                                                                 |
| ------- | ----------------------------------------------------------------------- |
| Bridge  | Communication between containers on a Docker host                       |
| Host    | Uses host networking                                                    |
| None    | Disables normal networking                                              |
| Overlay | Multi-host container networking                                         |
| Macvlan | Assigns containers MAC addresses and connects them to physical networks |

---

## 8. Docker Compose

### What is Docker Compose?

Docker Compose is a tool used to define and run multi-container applications using a YAML configuration file.

It allows multiple services to run together.

Example application:

- Frontend.
- Backend.
- Database.
- Redis.

Instead of starting each container manually, we define all services in `compose.yaml`.

### Why Use Docker Compose?

- Manage multiple containers.
- Define services in YAML.
- Configure networks.
- Configure volumes.
- Simplify local development.
- Start and stop the application together.
- Reproduce application environments.

### Docker Compose File

Example:

```
services:
  frontend:
    image: nginx:1.27
    ports:
      - "8080:80"
    depends_on:
      - backend

  backend:
    build: ./backend
    environment:
      DB_HOST: database
    depends_on:
      - database

  database:
    image: postgres:16
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: change-me
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

**Security note:** The example password is only a placeholder. Do not commit real database credentials to Git. Use a secure secret-management approach for sensitive values.

### Docker Compose Commands

Start services:

```
docker compose up -d
```

Build and start:

```
docker compose up -d --build
```

List services:

```
docker compose ps
```

View logs:

```
docker compose logs
```

Follow logs:

```
docker compose logs -f
```

Stop services:

```
docker compose stop
```

Stop and remove containers and networks:

```
docker compose down
```

Remove containers, networks, and named volumes:

```
docker compose down -v
```

### Docker Run vs Docker Compose

| Docker Run                              | Docker Compose                          |
| --------------------------------------- | --------------------------------------- |
| Runs individual containers              | Manages multi-container applications    |
| Uses command-line arguments             | Uses YAML configuration                 |
| Suitable for simple containers          | Suitable for multi-service applications |
| Manual configuration for each container | Centralized configuration               |

---

## 9. Docker Image Tagging

### What is Docker Image Tagging?

Docker image tagging assigns a version or identifier to an image.

It helps identify application versions and manage deployments.

Image naming format:

```
registry/repository:tag
```

Example:

```
myregistry.azurecr.io/java-app:v1.0
```

Components:

- Registry: `myregistry.azurecr.io`
- Repository: `java-app`
- Tag: `v1.0`

### Why Use Image Tags?

- Version control.
- Environment-specific deployments.
- Rollback.
- Release management.
- Traceability.
- CI/CD automation.

### Tag Image

```
docker tag java-app:latest java-app:v1.0
```

### Tag for ACR

```
docker tag java-app:v1.0 \
  myregistry.azurecr.io/java-app:v1.0
```

### Build with Specific Tag

```
docker build -t java-app:v1.0 .
```

### Recommended Tagging Strategy

Examples:

```
java-app:dev
java-app:uat
java-app:prod
java-app:v1.0.0
java-app:build-125
java-app:<git-commit-sha>
```

### Best Practices

- Avoid relying on `latest` for production deployments.
- Use immutable version tags or commit SHA tags.
- Maintain image traceability.
- Promote the same tested image between environments.
- Use image digests for stronger deployment immutability.

### What is an Image Digest?

An image digest is a content-based identifier, commonly based on SHA-256.

Example:

```
myregistry.azurecr.io/java-app@sha256:<digest>
```

It identifies the exact image content rather than relying only on a mutable tag.

---

## 10. Azure Container Registry (ACR)

### What is Azure Container Registry?

Azure Container Registry is a managed private registry service provided by Microsoft Azure.

It stores and manages container images and related supported artifacts.

It integrates with:

- Azure Kubernetes Service.
- Azure Pipelines.
- GitHub Actions.
- Docker.
- Azure services that consume container images.

### Why Use ACR?

- Store private Docker images.
- Manage application image versions.
- Integrate with Azure DevOps.
- Integrate with AKS.
- Control access using Microsoft Entra ID and Azure RBAC.
- Support image scanning integrations and security workflows.
- Replicate registry content using supported configurations.

### ACR Architecture

```
Developer
    |
    v
Source Code
    |
    v
Docker Build
    |
    v
Docker Image
    |
    v
Azure Container Registry
    |
    v
Azure Kubernetes Service
    |
    v
Application Pods
```

### Create Resource Group

```
az group create \
  --name rg-container-dev \
  --location centralindia
```

### Create ACR

```
az acr create \
  --resource-group rg-container-dev \
  --name myregistry123 \
  --sku Basic
```

The registry name must be globally unique and meet Azure naming requirements.

### Login to Azure

```
az login
```

### Login to ACR

```
az acr login --name myregistry123
```

### Check ACR Details

```
az acr show \
  --name myregistry123 \
  --resource-group rg-container-dev
```

### List ACR Repositories

```
az acr repository list \
  --name myregistry123 \
  --output table
```

### List Image Tags

```
az acr repository show-tags \
  --name myregistry123 \
  --repository java-app \
  --output table
```

### ACR SKU Types

| SKU      | Description                                                                                 |
| -------- | ------------------------------------------------------------------------------------------- |
| Basic    | Entry-level registry for learning and lower-scale requirements                              |
| Standard | Higher storage and throughput capabilities                                                  |
| Premium  | Advanced enterprise capabilities, including geo-replication and private networking features |

Choose the SKU according to storage, throughput, availability, and networking requirements.

---

## 11. Push and Pull Images

### What is Docker Image Push?

Pushing means uploading a local Docker image to a remote container registry.

### What is Docker Image Pull?

Pulling means downloading an image from a container registry to a Docker host or container runtime.

### Step 1: Build Docker Image

```
docker build -t java-app:v1 .
```

### Step 2: Login to ACR

```
az acr login --name myregistry123
```

### Step 3: Tag Image

```
docker tag java-app:v1 \
  myregistry123.azurecr.io/java-app:v1
```

### Step 4: Push Image

```
docker push myregistry123.azurecr.io/java-app:v1
```

### Step 5: Verify Image in ACR

```
az acr repository list \
  --name myregistry123 \
  --output table
```

### Step 6: Pull Image

```
docker pull myregistry123.azurecr.io/java-app:v1
```

### Step 7: Run Container

```
docker run -d \
  --name java-container \
  -p 8080:8080 \
  myregistry123.azurecr.io/java-app:v1
```

### Complete Push and Pull Flow

```
Build Application
       |
       v
Create Docker Image
       |
       v
Tag Image
       |
       v
Login to ACR
       |
       v
Push Image to ACR
       |
       v
Verify Image
       |
       v
Pull Image
       |
       v
Run Container / Deploy to AKS
```

### Common Push and Pull Issues

| Issue                   | Possible Cause                          |
| ----------------------- | --------------------------------------- |
| Unauthorized            | Authentication or authorization issue   |
| Repository not found    | Incorrect repository name               |
| Manifest unknown        | Image tag does not exist                |
| Denied                  | Missing push or pull permission         |
| Timeout                 | Network or firewall issue               |
| ImagePullBackOff in AKS | Incorrect image or registry pull access |

---

## 12. Image Scanning

### What is Container Image Scanning?

Container image scanning is the process of analyzing Docker images to identify security vulnerabilities, exposed secrets, misconfigurations, and outdated packages.

### Why is Image Scanning Important?

Docker images may contain vulnerable operating system packages or application dependencies.

Deploying vulnerable images can expose applications to security threats.

Image scanning helps identify these problems before deployment.

### What Does Image Scanning Check?

- Operating system vulnerabilities.
- Application dependency vulnerabilities.
- Known CVEs.
- Exposed secrets.
- Misconfigured packages.
- Outdated libraries.
- Risky image configurations.

### Common Image Scanning Tools

| Tool                         | Description                                                                                    |
| ---------------------------- | ---------------------------------------------------------------------------------------------- |
| Trivy                        | Scans container images, filesystems, repositories, and configurations                          |
| Microsoft Defender for Cloud | Provides cloud security capabilities, including supported container image security assessments |
| Snyk                         | Scans images and application dependencies                                                      |
| Grype                        | Scans container images for vulnerabilities                                                     |
| Docker Scout                 | Provides Docker image security and software supply-chain insights                              |

### Trivy Image Scanning

Install Trivy according to its official installation instructions.

Scan Docker image:

```
trivy image java-app:v1
```

Scan image from ACR:

```
trivy image myregistry123.azurecr.io/java-app:v1
```

Scan only high and critical vulnerabilities:

```
trivy image \
  --severity HIGH,CRITICAL \
  myregistry123.azurecr.io/java-app:v1
```

Generate JSON report:

```
trivy image \
  --format json \
  --output trivy-report.json \
  java-app:v1
```

### Fail Pipeline on Vulnerabilities

```
trivy image \
  --exit-code 1 \
  --severity HIGH,CRITICAL \
  java-app:v1
```

If matching vulnerabilities are found, Trivy returns a non-zero exit code.

### Image Scanning in CI/CD

```
Developer Pushes Code
        |
        v
Build Application
        |
        v
Run Unit Tests
        |
        v
Build Docker Image
        |
        v
Scan Docker Image
        |
        v
Vulnerability Check
        |
        +------ Vulnerabilities Found
        |              |
        |              v
        |         Fail Pipeline
        |
        +------ No Blocking Findings
                       |
                       v
                  Push to ACR
                       |
                       v
                  Deploy to AKS
```

### Image Security Best Practices

- Use trusted base images.
- Scan images before pushing to production.
- Keep dependencies updated.
- Use minimal images.
- Avoid embedding secrets.
- Use non-root users.
- Use image signing and verification where supported.
- Use immutable image references.
- Review critical vulnerabilities.
- Rebuild images regularly.

---

## 13. Docker Integration with Azure Pipelines

### What is Azure Pipelines?

Azure Pipelines is a CI/CD service in Azure DevOps used to build, test, and deploy applications.

It supports:

- Continuous Integration.
- Continuous Delivery.
- YAML pipelines.
- Build automation.
- Container image creation.
- Registry publishing.
- Kubernetes deployment.

### Why Integrate Docker with Azure Pipelines?

Docker integration automates:

- Docker image building.
- Image tagging.
- Image scanning.
- Image publishing.
- Application deployment.

### Prerequisites

- Azure DevOps project.
- Git repository.
- Dockerfile.
- Azure Container Registry.
- Azure Resource Manager service connection or another supported authentication method.
- Docker build agent.

### Create Service Connection

In Azure DevOps:

1. Open Project Settings.
2. Select Service Connections.
3. Select New Service Connection.
4. Choose the appropriate Azure Resource Manager connection.
5. Configure authentication.
6. Select the required subscription and scope.
7. Grant the pipeline access to the connection.

Use least-privilege permissions. The pipeline identity needs the required registry push permissions.

### Azure Pipelines Docker Tasks

Common tasks include:

| Task                       | Purpose                                                                            |
| -------------------------- | ---------------------------------------------------------------------------------- |
| Docker\@2                  | Build, push, login, logout, and other Docker operations                            |
| AzureCLI\@2                | Run Azure CLI commands                                                             |
| PublishBuildArtifacts\@1   | Publish build artifacts                                                            |
| PublishPipelineArtifact\@1 | Publish pipeline artifacts                                                         |
| KubernetesManifest\@1      | Deploy Kubernetes manifests and perform supported Kubernetes deployment operations |

### Example Azure Pipeline – Build and Push Docker Image

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

variables:
  imageRepository: java-app
  dockerfilePath: Dockerfile
  tag: $(Build.BuildId)

steps:
  - task: Docker@2
    displayName: Build and Push Docker Image
    inputs:
      command: buildAndPush
      repository: $(imageRepository)
      dockerfile: $(dockerfilePath)
      containerRegistry: acr-service-connection
      tags: |
        $(tag)
```

### Explanation

- `trigger`: Runs the pipeline when changes are pushed to main.
- `pool`: Uses a Microsoft-hosted Ubuntu agent.
- `imageRepository`: Defines the image repository name.
- `dockerfilePath`: Defines the Dockerfile location.
- `tag`: Uses the Azure Pipeline build ID.
- `Docker@2`: Builds and pushes the Docker image.
- `containerRegistry`: References the configured Docker registry service connection.

### Build and Push Separate Steps

```
steps:
  - task: Docker@2
    displayName: Build Docker Image
    inputs:
      command: build
      repository: java-app
      dockerfile: Dockerfile
      containerRegistry: acr-service-connection
      tags: |
        $(Build.BuildId)

  - task: Docker@2
    displayName: Push Docker Image
    inputs:
      command: push
      repository: java-app
      containerRegistry: acr-service-connection
      tags: |
        $(Build.BuildId)
```

### Add Trivy Scanning to Azure Pipeline

Example for an agent where Trivy is installed:

```
steps:
  - script: |
      trivy image \
        --exit-code 1 \
        --severity HIGH,CRITICAL \
        java-app:$(Build.BuildId)
    displayName: Scan Docker Image
```

The image must exist locally on the agent before this step runs. A complete pipeline should build the image, scan it, and push it only after it passes the configured security policy.

### End-to-End Docker Pipeline

```
Git Repository
      |
      v
Azure Pipeline Trigger
      |
      v
Checkout Source Code
      |
      v
Build Application
      |
      v
Run Unit Tests
      |
      v
Build Docker Image
      |
      v
Scan Image using Trivy
      |
      v
Push Image to ACR
      |
      v
Deploy to AKS
      |
      v
Verify Deployment
```

---

## 14. Docker Deployment to AKS

### What is Docker Deployment to AKS?

Docker deployment to AKS means deploying container images to a Kubernetes cluster running on Azure.

Docker is used to package the application into an image, ACR stores the image, and AKS runs it as Kubernetes Pods.

### Architecture

```
Developer
    |
    v
GitHub / Azure Repos
    |
    v
Azure Pipeline
    |
    v
Build Application
    |
    v
Docker Image
    |
    v
Image Scanning
    |
    v
Azure Container Registry
    |
    v
Azure Kubernetes Service
    |
    v
Deployment
    |
    v
Pods
    |
    v
Service / Ingress
    |
    v
Application Users
```

### Step 1: Build Docker Image

```
docker build -t java-app:v1 .
```

### Step 2: Login to ACR

```
az acr login --name myregistry123
```

### Step 3: Tag Docker Image

```
docker tag java-app:v1 \
  myregistry123.azurecr.io/java-app:v1
```

### Step 4: Push Image to ACR

```
docker push myregistry123.azurecr.io/java-app:v1
```

### Step 5: Attach ACR to AKS

```
az aks update \
  --resource-group rg-container-dev \
  --name aks-dev-cluster \
  --attach-acr myregistry123
```

This configures supported AKS managed identity permissions for pulling images from ACR.

### Step 6: Connect to AKS

```
az aks get-credentials \
  --resource-group rg-container-dev \
  --name aks-dev-cluster
```

### Step 7: Create Deployment YAML

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-app
  namespace: dev
spec:
  replicas: 3
  selector:
    matchLabels:
      app: java-app
  template:
    metadata:
      labels:
        app: java-app
    spec:
      containers:
        - name: java-app
          image: myregistry123.azurecr.io/java-app:v1
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
```

### Step 8: Deploy Application

```
kubectl create namespace dev
kubectl apply -f deployment.yaml
```

### Step 9: Verify Pods

```
kubectl get pods -n dev
```

### Step 10: Create Service

```
apiVersion: v1
kind: Service
metadata:
  name: java-service
  namespace: dev
spec:
  type: LoadBalancer
  selector:
    app: java-app
  ports:
    - port: 80
      targetPort: 8080
```

Apply:

```
kubectl apply -f service.yaml
```

### Step 11: Verify Service

```
kubectl get svc -n dev
```

### Step 12: Verify Application

```
kubectl rollout status deployment/java-app -n dev
kubectl get pods -n dev -o wide
kubectl describe deployment java-app -n dev
```

### Important Deployment Concepts

- Docker image: Packages the application.
- ACR: Stores the Docker image.
- AKS: Runs the application.
- Deployment: Manages Pods.
- Service: Provides a stable network endpoint.
- Ingress: Provides HTTP/HTTPS routing.
- HPA: Scales application Pods.
- Azure Monitor: Monitors the cluster and workloads.

---

## 15. Docker Troubleshooting

### Common Docker Issues

| Issue                            | Possible Cause                 | Solution                                      |
| -------------------------------- | ------------------------------ | --------------------------------------------- |
| Image build failed               | Dockerfile error               | Review build logs                             |
| Image not found                  | Incorrect image or tag         | Verify image name                             |
| Container exits immediately      | Application process exits      | Check logs and startup command                |
| Port not accessible              | Incorrect port mapping         | Verify `-p` configuration                     |
| Permission denied                | File or user permissions       | Review ownership and user configuration       |
| Container out of memory          | Memory limit too low           | Review resource usage                         |
| Registry push denied             | Missing registry permission    | Check authentication and authorization        |
| Container cannot access database | Network or configuration issue | Check Docker network and application settings |

### Troubleshoot Container

```
docker ps -a
```

Check logs:

```
docker logs <CONTAINER_ID>
```

Inspect:

```
docker inspect <CONTAINER_ID>
```

Check resource usage:

```
docker stats
```

### Troubleshoot Image Build

```
docker build --no-cache -t java-app:v1 .
```

### Troubleshoot Registry Authentication

```
az login
az acr login --name myregistry123
```

### Troubleshoot AKS ImagePullBackOff

```
kubectl get pods -n dev
kubectl describe pod <POD_NAME> -n dev
```

Check:

- Image repository.
- Image tag.
- ACR pull permission.
- Registry network access.
- AKS identity configuration.

---

## 16. Docker Best Practices

### Image Best Practices

- Use trusted base images.
- Use specific version tags.
- Prefer minimal base images.
- Use multi-stage builds.
- Scan images regularly.
- Avoid embedding secrets.
- Remove unnecessary packages.
- Use image digests where appropriate.

### Container Best Practices

- Run containers as non-root users.
- Configure CPU and memory limits.
- Use health checks.
- Avoid unnecessary privileges.
- Keep containers stateless where possible.
- Store persistent data in volumes or external storage.
- Send logs to centralized logging systems.

### Dockerfile Best Practices

- Use `.dockerignore`.
- Use `COPY` for normal file copying.
- Minimize unnecessary layers.
- Order instructions to maximize cache reuse.
- Use multi-stage builds.
- Avoid copying credentials.
- Use explicit startup commands.

### CI/CD Best Practices

- Automate Docker builds.
- Use immutable image tags.
- Scan images before deployment.
- Push images to a private registry.
- Promote the same image across environments.
- Use secure service connections.
- Use least-privilege permissions.
- Verify deployments after release.

---

## 17. Multi-Stage Docker Builds

### What is a Multi-Stage Build?

Multi-stage builds use multiple `FROM` instructions in a Dockerfile.

The application is built in one stage, and only the required runtime artifacts are copied into the final image.

### Why Use Multi-Stage Builds?

- Reduce final image size.
- Remove build tools from runtime images.
- Improve security.
- Separate build and runtime dependencies.
- Simplify production images.

### Java Multi-Stage Dockerfile

```
FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8080

USER 10001

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Explanation

Stage 1:

- Uses Maven and JDK.
- Copies source code.
- Builds the application JAR.

Stage 2:

- Uses a smaller Java runtime image.
- Copies only the built JAR.
- Runs the application as a non-root user.

The final image does not need the Maven build environment.

---

## 18. Docker Security

### Container Security Risks

- Vulnerable base images.
- Running containers as root.
- Exposed secrets.
- Excessive container privileges.
- Untrusted images.
- Outdated dependencies.
- Insecure registry access.

### Security Best Practices

1. Use trusted and minimal base images.
2. Scan images for CVEs.
3. Run applications as non-root users.
4. Avoid hardcoding passwords and tokens.
5. Use read-only filesystems where practical.
6. Restrict container capabilities.
7. Use secure registry authentication.
8. Sign and verify images where supported.
9. Keep Docker Engine and dependencies updated.
10. Apply least-privilege access.

### Docker Secrets

Docker Swarm supports Docker Secrets for managing sensitive data in Swarm services.

For standalone Docker and Kubernetes-based environments, use an appropriate secret-management mechanism such as Azure Key Vault or Kubernetes Secrets with appropriate security controls.

---

## 19. Docker vs Kubernetes vs AKS

| Feature              | Docker                                | Kubernetes                        | AKS                           |
| -------------------- | ------------------------------------- | --------------------------------- | ----------------------------- |
| Purpose              | Build and run containers              | Orchestrate containers            | Managed Kubernetes service    |
| Container packaging  | Yes                                   | No                                | No                            |
| Container scheduling | Basic host-level management           | Yes                               | Yes                           |
| Scaling              | Manual or external tooling            | Yes                               | Yes                           |
| Self-healing         | Limited container restart behavior    | Yes                               | Yes                           |
| Load balancing       | Docker networking and port publishing | Services and Ingress integrations | Azure networking integrations |
| Cloud management     | Runs on supported hosts               | Self-managed or managed service   | Azure-managed control plane   |

### Important Concept

Docker and Kubernetes are not replacements for each other.

Docker is commonly used to build container images. Kubernetes orchestrates container workloads. AKS provides a managed Kubernetes platform on Azure.

Kubernetes clusters commonly use containerd as their container runtime; Docker Engine is not required on AKS worker nodes.

---

## 20. Docker Interview Questions and Answers

### Q1. What is Docker?

Docker is a containerization platform used to package applications and their dependencies into portable containers.

### Q2. What is containerization?

Containerization is the process of packaging an application and its dependencies into an isolated container environment.

### Q3. What is the difference between Docker and a virtual machine?

Docker containers share the host OS kernel, while virtual machines run separate guest operating systems.

### Q4. Explain Docker architecture.

Docker follows a client-server architecture. Docker Client sends commands to Docker Daemon through Docker API. The daemon manages images, containers, networks, and volumes.

### Q5. What is a Dockerfile?

A Dockerfile is a text file containing instructions to build a Docker image.

### Q6. What is a Docker image?

A Docker image is an immutable template containing application code, dependencies, libraries, and runtime configuration.

### Q7. What is a Docker container?

A Docker container is an isolated instance created from a Docker image.

### Q8. What is the difference between an image and a container?

An image is a template, whereas a container is a running or stopped instance of that image.

### Q9. What is the purpose of FROM in a Dockerfile?

FROM specifies the base image used to build the Docker image.

### Q10. What is the difference between CMD and ENTRYPOINT?

CMD provides default commands or arguments, while ENTRYPOINT defines the main executable for the container.

### Q11. What is the difference between COPY and ADD?

COPY copies files and directories. ADD also supports features such as local archive extraction. COPY is preferred for normal file copying.

### Q12. What is the difference between ARG and ENV?

ARG is primarily used for build-time variables, while ENV defines environment variables that persist in the image configuration and are available to the container.

### Q13. What is a Docker volume?

A Docker volume is persistent storage managed by Docker that allows data to survive container removal.

### Q14. What is Docker networking?

Docker networking allows containers to communicate with each other, the host, and external systems.

### Q15. What is Docker Compose?

Docker Compose is a tool used to define and manage multi-container applications through a YAML file.

### Q16. What is Docker image tagging?

Image tagging assigns version identifiers to images, helping manage releases and deployments.

### Q17. What is Azure Container Registry?

ACR is a managed private container registry service in Azure used to store and manage container images.

### Q18. How do you push an image to ACR?

```
az acr login --name myregistry123

docker tag java-app:v1 myregistry123.azurecr.io/java-app:v1

docker push myregistry123.azurecr.io/java-app:v1
```

### Q19. How do you pull an image from ACR?

```
docker pull myregistry123.azurecr.io/java-app:v1
```

### Q20. What is image scanning?

Image scanning analyzes container images for known vulnerabilities, exposed secrets, and security misconfigurations.

### Q21. Which tools are used for Docker image scanning?

Common tools include Trivy, Snyk, Grype, Docker Scout, and supported Microsoft Defender for Cloud capabilities.

### Q22. How do you integrate Docker with Azure Pipelines?

Use the Docker\@2 task to build and push Docker images to ACR. Configure a Docker registry service connection and appropriate permissions.

### Q23. How do you deploy Docker images to AKS?

Build the image, push it to ACR, configure AKS registry access, create Kubernetes Deployment and Service manifests, and apply them using kubectl or Helm.

### Q24. What is a multi-stage Docker build?

A multi-stage build uses multiple build stages so that the final image contains only the runtime components and required application artifacts.

### Q25. What is a Docker registry?

A Docker registry stores and distributes Docker images. Examples include Docker Hub, ACR, and ECR.

### Q26. What is the difference between Docker Hub and ACR?

Docker Hub is a widely used container registry service, while ACR is Microsoft's managed registry integrated with Azure identity, networking, and services.

### Q27. What is ImagePullBackOff in Kubernetes?

It means Kubernetes cannot pull the requested image. Common reasons include incorrect image names, missing tags, authentication failures, or network restrictions.

### Q28. What is CrashLoopBackOff?

It means a container repeatedly exits and Kubernetes is delaying subsequent restart attempts.

### Q29. How do you check Docker container logs?

```
docker logs <CONTAINER_NAME>
```

### Q30. How do you check running containers?

```
docker ps
```

---

## 21. Hands-On Practice Checklist

### Docker Fundamentals

- Install Docker Desktop or Docker Engine.
- Verify Docker installation.
- Pull an NGINX image.
- Run a container.
- Stop and start containers.
- Inspect container logs.
- Execute commands inside containers.

### Dockerfile

- Create a Dockerfile for a Java application.
- Create a Dockerfile for a Python application.
- Build Docker images.
- Understand CMD and ENTRYPOINT.
- Use ARG and ENV.
- Create `.dockerignore`.
- Implement multi-stage builds.

### Docker Images

- List images.
- Pull images.
- Tag images.
- Remove unused images.
- Understand image layers.
- Use image digests.

### Docker Storage and Networking

- Create Docker volumes.
- Mount volumes in containers.
- Create bind mounts.
- Create bridge networks.
- Connect multiple containers.
- Test container-to-container communication.

### Docker Compose

- Create a Compose YAML file.
- Run frontend and backend containers.
- Connect backend to database.
- Configure persistent volumes.
- Start and stop the application using Compose.

### ACR Integration

- Create Azure Container Registry.
- Login to ACR.
- Tag Docker image.
- Push image to ACR.
- Pull image from ACR.
- Verify repository and image tags.

### Security

- Scan images using Trivy.
- Understand CVEs.
- Use non-root containers.
- Avoid hardcoded secrets.
- Use minimal base images.

### Azure Pipelines and AKS

- Create Azure Pipeline.
- Configure ACR service connection.
- Build Docker image in pipeline.
- Scan Docker image.
- Push image to ACR.
- Connect AKS to ACR.
- Deploy image to AKS.
- Expose application through Service.
- Verify application deployment.
- Implement rollout and rollback.

---

## 22. Important Topics to Revise Before Interviews

Prioritize the following:

1. Containerization vs Virtualization.
2. Docker Architecture.
3. Dockerfile instructions.
4. CMD vs ENTRYPOINT.
5. COPY vs ADD.
6. ARG vs ENV.
7. Docker Images and Layers.
8. Docker Containers and Lifecycle.
9. Docker Volumes and Bind Mounts.
10. Docker Networking.
11. Docker Compose.
12. Image Tagging and Digests.
13. Azure Container Registry.
14. Docker Image Push and Pull.
15. Image Scanning using Trivy.
16. Docker Integration with Azure Pipelines.
17. Multi-Stage Docker Builds.
18. Docker Security Best Practices.
19. Docker Deployment to AKS.
20. Docker vs Kubernetes vs AKS.

**Interview priority:** Focus especially on Dockerfile creation, multi-stage builds, image tagging, ACR push/pull, Trivy scanning, Docker\@2 in Azure Pipelines, and the complete Docker-to-ACR-to-AKS deployment flow. These are highly transferable to AWS ECR and EKS as well.
