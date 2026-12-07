# Deploy .NET Microservices to Azure Kubernetes Service (AKS) using Azure DevOps CI/CD

## 1. Introduction

In this project, we deploy our .NET Product Microservice to Azure Kubernetes Service (AKS) using an Azure DevOps CI/CD pipeline.

We use the following Azure services and tools:

| Service / Tool | Purpose |
|---|---|
| Azure Container Registry (ACR) | Stores Docker images |
| Azure Kubernetes Service (AKS) | Runs and manages containers |
| Azure DevOps Repos | Stores source code and Kubernetes manifests |
| Azure DevOps Pipelines | Automates testing, building, and deployment |
| Azure Service Connections | Connects Azure DevOps to Azure resources |
| Docker | Packages the application into an image |
| Kubernetes | Manages containers, Pods, Deployments, and Services |

### Overall CI/CD Architecture

```text
Developer
    |
    | Push code to dev branch
    v
Azure DevOps Repository
    |
    v
CI/CD Pipeline
    |
    +--------------------------+
    |                          |
    v                          |
Stage 1: TEST                  |
    |                          |
    | Run Unit Tests           |
    v                          |
Stage 2: BUILD                 |
    |                          |
    | Build Docker Image       |
    | Push Image               |
    v                          |
Azure Container Registry      |
    |                          |
    | Store Docker Image       |
    v                          |
Stage 3: DEPLOY                |
    |                          |
    | Connect to AKS           |
    | Apply Kubernetes YAML    |
    v                          |
Azure Kubernetes Service      |
    |                          |
    v                          |
Kubernetes Deployment
    |
    v
Product Service Pods
```

**Hinglish:**

Developer jab `dev` branch mein code push karta hai, tab pipeline automatically trigger hoti hai.

Pipeline pehle unit tests execute karti hai, phir Docker image build karke ACR mein push karti hai. Finally, AKS cluster mein Kubernetes manifest apply karke application deploy karti hai.

---

# PART 1: Azure Resource Creation

## 2. Create an Azure Resource Group

A Resource Group is a logical container used to organize and manage related Azure resources.

For this project, we created:

```text
Resource Group: Demo-Resource-Group
```

### Steps

1. Open Azure Portal.
2. Search for **Resource Groups**.
3. Click **Create**.
4. Select your Azure subscription.
5. Enter the Resource Group name:

   `Demo-Resource-Group`

6. Select the required Azure region.
7. Click **Review + Create**.
8. Click **Create**.

**Hinglish:**

Resource Group ek container ki tarah hota hai. Iske andar hum apne related Azure resources jaise ACR, AKS etc. organize kar sakte hain.

---

## 3. Create Azure Container Registry (ACR)

Azure Container Registry is a private Docker image registry.

It stores Docker images that can later be pulled by AKS or other container platforms.

### Steps

1. Open Azure Portal.
2. Search for **Container Registries**.
3. Click **Create**.
4. Select the subscription.
5. Select the Resource Group:

   `Demo-Resource-Group`

6. Enter a unique registry name.
7. Select the required region.
8. Select the required pricing tier.
9. Click **Review + Create**.
10. Click **Create**.

### Our ACR Configuration

```text
ACR Name:
shreeyeshcontainerregistry

Login Server:
shreeyeshcontainerregistry.azurecr.io

Repository:
product-service
```

### Understanding ACR

ACR stores Docker images in repositories.

For example:

```text
shreeyeshcontainerregistry.azurecr.io/product-service:13
```

Breaking it down:

| Part | Meaning |
|---|---|
| `shreeyeshcontainerregistry.azurecr.io` | ACR login server |
| `product-service` | Repository name |
| `13` | Image tag |

**Hinglish:**

Docker image ko directly AKS mein store nahi karte. Pehle image ACR mein push karte hain.

AKS deployment ke time ACR se image pull karta hai aur us image ka container run karta hai.

---

## 4. Create Azure Kubernetes Service (AKS)

AKS is a managed Kubernetes service provided by Microsoft Azure.

It allows us to deploy, manage, and scale containerized applications.

### Steps

1. Open Azure Portal.
2. Search for **Kubernetes Services**.
3. Click **Create → Kubernetes cluster**.
4. Select the subscription.
5. Select the Resource Group:

   `Demo-Resource-Group`

6. Enter the cluster name:

   `eCommerceAppCluster`

7. Select the required region.
8. Configure the Kubernetes version.
9. Configure the node pool and virtual machine size.
10. Configure networking and authentication.
11. Review the configuration.
12. Click **Create**.

### Our AKS Configuration

```text
AKS Cluster:
eCommerceAppCluster

Resource Group:
Demo-Resource-Group

Namespace:
default

Node Count:
2 nodes
```

### What happens after creating AKS?

Azure provisions the Kubernetes cluster and its worker nodes.

The worker nodes are responsible for running our application Pods.

**Hinglish:**

AKS ko ek managed Kubernetes environment samajh sakte hain.

Hum directly servers manage nahi karte. Azure Kubernetes cluster manage karne mein help karta hai, aur hum apne application deployments Kubernetes manifests ke through manage karte hain.

---

## 5. Understanding Kubernetes Components

Before deploying the application, understand these important Kubernetes concepts.

### 5.1 Cluster

A Kubernetes cluster is a collection of worker nodes managed by Kubernetes.

Our cluster:

```text
eCommerceAppCluster
```

### 5.2 Node

A Node is a machine inside the Kubernetes cluster.

Our AKS cluster has two worker nodes.

### 5.3 Pod

A Pod is the smallest deployable unit in Kubernetes.

A Pod contains one or more containers.

In our project, each Product Service Pod runs the Product Service Docker container.

### 5.4 Deployment

A Deployment manages the desired number of application Pods.

Our Deployment configuration:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: product-service-deployment

spec:
  replicas: 2
```

This tells Kubernetes to maintain two Product Service Pods.

If one Pod fails, Kubernetes attempts to create another Pod to maintain the desired replica count.

### 5.5 Namespace

A Namespace logically separates Kubernetes resources inside a cluster.

We use:

```text
default
```

Our Product Service Deployment and its related application dependencies are deployed in the `default` namespace.

### 5.6 Kubernetes Manifest

A Kubernetes manifest is a YAML file that defines the desired configuration of Kubernetes resources.

For example:

- Deployment
- Service
- ConfigMap
- Secret

Instead of manually creating resources, we define them in YAML and apply the manifest using:

```bash
kubectl apply -f product-deployment.yml
```

**Hinglish:**

Manifest basically ek configuration file hai jisme hum Kubernetes ko batate hain ki humein kitne Pods chahiye, kaunsi Docker image use karni hai, kaunse ports expose karne hain aur environment variables kya hone chahiye.

---

# PART 2: Configure AKS and ACR Access

## 6. Connect to AKS using Azure CLI

We can connect to our AKS cluster using Azure CLI.

### Install Azure CLI

Install Azure CLI on your local machine.

Documentation:

https://learn.microsoft.com/cli/azure/install-azure-cli

### Login to Azure

```bash
az login
```

This opens the browser and allows us to authenticate with our Azure account.

### Get AKS Credentials

```bash
az aks get-credentials \
  --resource-group Demo-Resource-Group \
  --name eCommerceAppCluster
```

This downloads and merges the cluster credentials into the local kubeconfig file.

### Verify AKS Connection

```bash
kubectl get nodes
```

Expected output should show the AKS worker nodes with `Ready` status.

### Verify Kubernetes Namespaces

```bash
kubectl get namespaces
```

### Verify Pods

```bash
kubectl get pods -n default
```

**Hinglish:**

`az aks get-credentials` command local machine ko AKS cluster ke saath connect karne ke liye kubeconfig credentials provide karta hai.

Uske baad hum `kubectl` commands use karke Kubernetes resources manage kar sakte hain.

---

## 7. Configure ACR Access for AKS

AKS needs permission to pull Docker images from ACR.

One way to configure this is by attaching ACR to AKS using Azure CLI:

```bash
az aks update \
  --resource-group Demo-Resource-Group \
  --name eCommerceAppCluster \
  --attach-acr shreeyeshcontainerregistry
```

This configures the AKS identity with the required ACR pull access, subject to the registry's authentication and authorization configuration.

Verify that the AKS identity has the required image-pull permission.

**Important:** Creating an ACR does not automatically mean every AKS cluster can pull images from it. The required identity permissions must be configured.

---

# PART 3: Prepare the Application for Kubernetes

## 8. Create Kubernetes Deployment Manifest

In our Git repository, we created a Kubernetes manifest under the `K8s` folder.

Repository structure:

```text
eCommerce Products Microservice/
│
├── ProductServiceAPI/
│   ├── ProductServiceAPI.csproj
│   └── Dockerfile
│
├── ProductService.Tests/
│
├── K8s/
│   └── product-deployment.yml.yaml
│
└── azure-pipelines.yml
```

### Product Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: product-service-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: product-service

  template:
    metadata:
      labels:
        app: product-service

    spec:
      containers:
        - name: product-service

          image: shreeyeshcontainerregistry.azurecr.io/product-service:v1

          ports:
            - containerPort: 8080

          env:
            - name: ASPNETCORE_ENVIRONMENT
              value: "Development"

            - name: ASPNETCORE_URLS
              value: "http://+:8080"

            - name: MYSQL_HOST
              value: "mysql"

            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: MYSQL_ROOT_PASSWORD

            - name: REDIS_CONNECTION_STRING
              value: "redis:6379"

            - name: RabbitMQConfiguration__HostName
              value: "rabbitmq"

            - name: RabbitMQConfiguration__Port
              value: "5672"

            - name: RabbitMQConfiguration__UserName
              value: "ecommerce"

            - name: RabbitMQConfiguration__Password
              valueFrom:
                secretKeyRef:
                  name: rabbitmq-secret
                  key: RABBITMQ_PASSWORD
```

### Understanding the Important Properties

| Property | Purpose |
|---|---|
| `apiVersion` | Kubernetes API version |
| `kind` | Resource type |
| `metadata.name` | Deployment name |
| `replicas` | Desired number of Pods |
| `selector.matchLabels` | Identifies Pods managed by Deployment |
| `template` | Defines how Pods should be created |
| `containers` | Defines containers inside the Pod |
| `image` | Docker image to run |
| `containerPort` | Port exposed by the container |
| `env` | Environment variables passed to the container |
| `secretKeyRef` | Reads sensitive configuration from a Kubernetes Secret |

**Important:** Kubernetes Secrets referenced by the manifest must already exist in the target namespace.

For our application, the manifest references:

```text
mysql-secret
rabbitmq-secret
```

### Why do we use service names like mysql, redis and rabbitmq?

Our application dependencies are also running inside Kubernetes.

Kubernetes provides DNS-based service discovery.

For example:

```text
MYSQL_HOST=mysql
REDIS_CONNECTION_STRING=redis:6379
RabbitMQConfiguration__HostName=rabbitmq
```

The application connects to these services using their Kubernetes Service names.

---

# PART 4: Azure DevOps Configuration

## 9. Push the Project to Azure DevOps Repository

We created an Azure DevOps project and repository to store our microservice source code.

### Steps

1. Open Azure DevOps.
2. Create or open the project:

   `eCommerceProject`

3. Open **Repos → Files**.
4. Create or connect the Git repository.
5. Push the local project code to the repository.
6. Create the `dev` branch.
7. Push the latest code and Kubernetes manifest to `dev`.

### Git Commands

```bash
git checkout -b dev

git add .

git commit -m "Add Product Service and Kubernetes deployment manifest"

git push -u origin dev
```

### Why do we use a dev branch?

We configured the pipeline to trigger whenever code is pushed to the `dev` branch.

This allows us to automatically test, build, and deploy changes from that branch.

---

## 10. Create Azure DevOps Service Connections

A Service Connection allows Azure DevOps Pipelines to authenticate with external services such as Azure Container Registry and Azure Resource Manager.

We created two separate service connections.

### 10.1 ACR Service Connection

Purpose: Authenticate Docker tasks with Azure Container Registry.

Steps:

1. Open Azure DevOps.
2. Go to **Project Settings**.
3. Select **Service connections**.
4. Click **New service connection**.
5. Select **Docker Registry**.
6. Select **Azure Container Registry**.
7. Select the Azure subscription and registry.
8. Enter the service connection name.
9. Save the connection.
10. Authorize the pipeline to use it.

Our pipeline references the ACR service connection using:

```yaml
dockerRegistryServiceConnection: '8f9fe9e6-1874-4b39-a281-dfe85f4468ba'
```

### 10.2 Azure Resource Manager Service Connection

Purpose: Authenticate Azure CLI commands with Azure.

We use it to connect to AKS and retrieve Kubernetes credentials.

Steps:

1. Open **Project Settings → Service connections**.
2. Click **New service connection**.
3. Select **Azure Resource Manager**.
4. Select **App registration (automatic)**.
5. Select **Workload identity federation**.
6. Select the Azure subscription.
7. Select the required scope.
8. Enter the service connection name:

   `Azure-ARM-eCommerce`

9. Grant access to the required pipelines.
10. Save the connection.

Our pipeline references it using:

```yaml
azureSubscription: 'Azure-ARM-eCommerce'
```

### Difference Between These Connections

| ACR Connection | ARM Connection |
|---|---|
| Used for Docker Registry authentication | Used for Azure authentication |
| Allows Docker task to push images to ACR | Allows Azure CLI to access Azure resources |
| Used in Docker@2 | Used in AzureCLI@2 |

**Hinglish:**

Dono Service Connections ka purpose alag hai.

ACR connection Docker image ko registry mein push karne ke liye use hota hai.

ARM connection Azure subscription authenticate karne ke liye use hota hai, jiske through hum AKS cluster ke credentials retrieve karte hain.

---

## 11. Create Azure DevOps Environment

Azure DevOps Environments provide a way to organize and track deployments to environments such as Development, QA, Staging, and Production.

We created an environment named:

```text
prod
```

### Steps

1. Open Azure DevOps.
2. Navigate to **Pipelines → Environments**.
3. Click **New Environment**.
4. Enter the environment name:

   `prod`

5. Select the Kubernetes resource type if registering the AKS resource.
6. Select the Azure subscription.
7. Select the AKS cluster:

   `eCommerceAppCluster`

8. Select the existing Kubernetes namespace:

   `default`

9. Validate and create the environment/resource.

### Important Difference

Azure DevOps Environment and Kubernetes Namespace are two different things.

```text
Azure DevOps Environment: prod

AKS Cluster: eCommerceAppCluster

Kubernetes Namespace: default
```

We reference the Azure DevOps Environment in the deployment job:

```yaml
environment: $(deploymentEnvironment)
```

And the Kubernetes namespace is used in kubectl commands:

```bash
kubectl apply -f product-deployment.yml -n default
```

---

# PART 5: Create the Azure DevOps Pipeline

## 12. Create a YAML Pipeline

We use a YAML-based pipeline because it allows us to define our complete CI/CD process as code.

### Steps

1. Open Azure DevOps.
2. Navigate to **Pipelines → Pipelines**.
3. Click **New Pipeline**.
4. Select **Azure Repos Git**.
5. Select the repository:

   `eCommerce Products Microservice`

6. Select **Existing Azure Pipelines YAML file** if the YAML file already exists.
7. Select the `dev` branch.
8. Select:

   `azure-pipelines.yml`

9. Save and run the pipeline.

### Configure Trigger

At the beginning of the YAML file:

```yaml
trigger:
- dev
```

This means the pipeline automatically triggers when changes are pushed to the `dev` branch.

---

# PART 6: Understand the Three Pipeline Stages

Our CI/CD pipeline contains three stages:

1. Test
2. Build
3. Deploy

Each stage depends on the successful completion of the previous stage.

## 13. Stage 1: Test

Purpose: Execute unit tests before building the Docker image.

We use:

- `UseDotNet@2`
- `DotNetCoreCLI@2`

### Install .NET SDK

```yaml
- task: UseDotNet@2
  displayName: Install .NET 8 SDK
  inputs:
    packageType: sdk
    version: '8.x'
```

This installs the .NET 8 SDK on the pipeline agent.

### Run Unit Tests

```yaml
- task: DotNetCoreCLI@2
  displayName: Run Product Service Unit Tests
  inputs:
    command: test
    projects: '**/eCommerce.ProductService.Tests.csproj'
    arguments: '--configuration Release'
    publishTestResults: true
```

This executes the Product Service unit tests.

### Why do we need this stage?

We should not build and deploy an application if its unit tests are failing.

If the Test stage fails, the Build and Deploy stages will not execute because they depend on successful completion of previous stages.

**Hinglish:**

Sabse pehle pipeline application ke unit tests run karti hai.

Agar tests pass hote hain, tabhi next stage execute hota hai. Agar tests fail hue, toh Docker image build aur deployment proceed nahi honge.

---

## 14. Stage 2: Build and Push Docker Image

Purpose: Build the Docker image and push it to ACR.

We use the `Docker@2` task.

```yaml
- task: Docker@2
  displayName: Build and Push Image to ACR

  inputs:
    command: buildAndPush
    repository: $(imageRepository)
    dockerfile: $(dockerfilePath)
    buildContext: '$(Build.SourcesDirectory)'
    containerRegistry: $(dockerRegistryServiceConnection)

    tags: |
      $(tag)
```

### Understanding the Properties

| Property | Purpose |
|---|---|
| `command` | Performs Docker build and push |
| `repository` | ACR repository name |
| `dockerfile` | Location of the Dockerfile |
| `buildContext` | Files available during Docker build |
| `containerRegistry` | ACR service connection |
| `tags` | Version tag assigned to the image |

### How is the Image Tag Generated?

We configured:

```yaml
tag: '$(Build.BuildId)'
```

`Build.BuildId` is an Azure DevOps predefined variable.

For example:

```text
Build ID = 13
```

The generated image becomes:

```text
shreeyeshcontainerregistry.azurecr.io/product-service:13
```

### What does buildAndPush do?

It performs two operations:

**1. Build**

Docker builds the image using our Dockerfile.

**2. Push**

The generated image is pushed to the configured ACR repository.

### Why do we use ACR?

Instead of building Docker images directly inside AKS, we store the image in a central registry.

AKS pulls the required image from ACR when creating application Pods.

**Hinglish:**

Is stage mein hum Dockerfile ke through application ki image banate hain.

Uske baad image ACR mein push karte hain.

Har pipeline run ke liye `Build.BuildId` ke through unique image tag generate hota hai.

---

## 15. Stage 3: Deploy to AKS

Purpose: Deploy the newly built Docker image to our AKS cluster.

We use:

- `deployment` job
- Azure DevOps Environment
- `AzureCLI@2`
- `az aks get-credentials`
- `kubectl apply`
- `kubectl rollout status`

### 15.1 Why use a Deployment Job?

Unlike a normal job, a deployment job is specifically designed to deploy applications to an environment.

Example:

```yaml
- deployment: DeployProductService
  displayName: Deploy Product Service

  environment: $(deploymentEnvironment)
```

Our deployment environment is:

```text
prod
```

### 15.2 Checkout Repository

```yaml
- checkout: self
  displayName: Checkout Repository
```

This downloads the source repository into the pipeline agent.

**Why is this required?**

Deployment jobs do not automatically check out the source repository by default.

We need the Kubernetes manifest from our Git repository, so we explicitly add:

```yaml
- checkout: self
```

The manifest is located at:

```text
$(Build.SourcesDirectory)/K8s/product-deployment.yml.yaml
```

**Hinglish:**

Pipeline agent ek temporary machine hoti hai.

Us machine par repository ka code checkout karna zaroori hai, tabhi deployment script Kubernetes YAML file read kar sakti hai.

### 15.3 Authenticate with AKS

```yaml
- task: AzureCLI@2
  displayName: Authenticate with AKS

  inputs:
    azureSubscription: $(azureSubscription)
    scriptType: bash
    scriptLocation: inlineScript

    inlineScript: |
      az aks get-credentials \
        --resource-group "$(resourceGroup)" \
        --name "$(aksCluster)" \
        --overwrite-existing

      kubectl get nodes
```

### What happens here?

First, AzureCLI authenticates using our Azure Resource Manager Service Connection.

Then:

```bash
az aks get-credentials
```

Downloads and configures the Kubernetes credentials for the AKS cluster.

After that:

```bash
kubectl get nodes
```

Verifies that the pipeline agent can communicate with the Kubernetes cluster.

**Hinglish:**

Yaha Azure DevOps ARM Service Connection use karke Azure mein authenticate hota hai.

Uske baad AKS cluster ke credentials retrieve karta hai. Ab pipeline agent `kubectl` commands execute kar sakta hai.

### 15.4 Update Docker Image Tag in Kubernetes Manifest

Our original Kubernetes manifest contains:

```yaml
image: shreeyeshcontainerregistry.azurecr.io/product-service:v1
```

But every pipeline run creates a new image tag.

For example:

```text
product-service:13
product-service:14
product-service:15
```

We need to update the image reference before applying the manifest.

First, define the paths:

```bash
SOURCE_MANIFEST="$(Build.SourcesDirectory)/K8s/product-deployment.yml.yaml"

DEPLOY_MANIFEST="$(Build.ArtifactStagingDirectory)/product-deployment.yml"

IMAGE="$(containerRegistry)/$(imageRepository):$(tag)"
```

Here:

- `SOURCE_MANIFEST` points to the original Git repository manifest.
- `DEPLOY_MANIFEST` points to a temporary updated manifest.
- `IMAGE` contains the newly built Docker image reference.

### Replace the Image Tag

```bash
sed "s|shreeyeshcontainerregistry.azurecr.io/product-service:v1|$IMAGE|g" \
  "$SOURCE_MANIFEST" > "$DEPLOY_MANIFEST"
```

This replaces the old image reference with the new image reference.

For example:

Before:

```yaml
image: shreeyeshcontainerregistry.azurecr.io/product-service:v1
```

After:

```yaml
image: shreeyeshcontainerregistry.azurecr.io/product-service:13
```

We create a temporary deployment manifest instead of modifying the original file in the Git repository.

**Hinglish:**

Har build ke saath naya image tag generate hota hai.

Lekin original Kubernetes manifest mein `v1` hardcoded hai.

Isliye deployment ke time `sed` command use karke old image reference ko current build image se replace karte hain.

Isse original Git file modify nahi hoti. Updated copy temporary location mein create hoti hai.

### 15.5 Apply Kubernetes Manifest

```bash
kubectl apply \
  -f "$DEPLOY_MANIFEST" \
  -n "$(kubernetesNamespace)"
```

This command applies the Kubernetes configuration to the AKS cluster.

Our namespace:

```text
default
```

Kubernetes compares the desired configuration in the manifest with the existing resources.

If changes are detected, Kubernetes updates the resources accordingly.

For example, when the Docker image tag changes, the Deployment is updated and Kubernetes starts a rolling update.

**Hinglish:**

`kubectl apply` Kubernetes ko batata hai ki manifest mein jo desired configuration define hai, cluster mein usko maintain karo.

Agar image tag change hua hai, toh existing Deployment update hota hai aur naye image ke Pods create hone lagte hain.

### 15.6 Verify Deployment Rollout

```bash
kubectl rollout status \
  deployment/product-service-deployment \
  -n "$(kubernetesNamespace)" \
  --timeout=180s
```

This command waits for the Deployment rollout to complete.

If the new Pods become ready and the Deployment successfully reaches its desired state, the command succeeds.

If the rollout does not complete within the timeout, the command fails.

### 15.7 Verify Pods

```bash
kubectl get deployments -n default

kubectl get pods -n default
```

This displays the Deployment and its Pods.

Expected result: two Product Service Pods should be running and ready.

**Hinglish:**

Finally, rollout command check karta hai ki naye Pods successfully create aur ready hue ya nahi.

Uske baad `kubectl get pods` se hum verify karte hain ki application ke Pods `Running` state mein hain.

---

# PART 7: Understand the Complete Pipeline YAML Structure

## 16. Pipeline Configuration

### Trigger

```yaml
trigger:
- dev
```

Automatically triggers the pipeline on changes to the `dev` branch.

### Variables

```yaml
variables:

  dockerRegistryServiceConnection: '8f9fe9e6-1874-4b39-a281-dfe85f4468ba'

  imageRepository: 'product-service'

  containerRegistry: 'shreeyeshcontainerregistry.azurecr.io'

  dockerfilePath: '$(Build.SourcesDirectory)/ProductServiceAPI/Dockerfile'

  tag: '$(Build.BuildId)'

  azureSubscription: 'Azure-ARM-eCommerce'

  resourceGroup: 'Demo-Resource-Group'

  aksCluster: 'eCommerceAppCluster'

  kubernetesNamespace: 'default'

  deploymentEnvironment: 'prod'

  vmImageName: 'ubuntu-latest'
```

Variables help us avoid repeating values throughout the pipeline.

### Stages

```yaml
stages:

- stage: Test

- stage: Build
  dependsOn: Test

- stage: Deploy
  dependsOn: Build
```

`dependsOn` defines the execution dependency between stages.

By default, the stages execute sequentially.

Our pipeline:

```text
Test → Build → Deploy
```

---

# PART 8: Important Commands for Revision

## 17. Azure CLI Commands

Login:

```bash
az login
```

List subscriptions:

```bash
az account list --output table
```

Set subscription:

```bash
az account set --subscription "Azure subscription 1"
```

Get AKS credentials:

```bash
az aks get-credentials \
  --resource-group Demo-Resource-Group \
  --name eCommerceAppCluster
```

List AKS clusters:

```bash
az aks list --output table
```

Attach ACR to AKS:

```bash
az aks update \
  --resource-group Demo-Resource-Group \
  --name eCommerceAppCluster \
  --attach-acr shreeyeshcontainerregistry
```

## 18. kubectl Commands

Get Nodes:

```bash
kubectl get nodes
```

Get Namespaces:

```bash
kubectl get namespaces
```

Get Pods:

```bash
kubectl get pods -n default
```

Get Deployments:

```bash
kubectl get deployments -n default
```

Get Services:

```bash
kubectl get services -n default
```

Describe Deployment:

```bash
kubectl describe deployment product-service-deployment -n default
```

View Pod Logs:

```bash
kubectl logs <pod-name> -n default
```

Apply Manifest:

```bash
kubectl apply -f product-deployment.yml -n default
```

Check Rollout:

```bash
kubectl rollout status deployment/product-service-deployment -n default
```

Check Rollout History:

```bash
kubectl rollout history deployment/product-service-deployment -n default
```

---

# PART 9: Troubleshooting

## 19. Common Issues We Encountered

### Issue 1: Azure ARM Service Connection Not Found

Error:

```text
Step input azureSubscription references service connection
Azure-ARM-eCommerce which could not be found.
```

Cause:

The referenced service connection did not exist, was disabled, or was not authorized.

Solution:

- Create the Azure Resource Manager Service Connection.
- Use the exact service connection name in YAML.
- Authorize the pipeline to use it.

### Issue 2: Environment Not Found

Error:

```text
Environment prod-eCommerceAppCluster-default could not be found.
```

Cause:

The generated Kubernetes resource name was used instead of the Azure DevOps Environment name.

Solution:

Use the actual Azure DevOps Environment name:

```yaml
environment: prod
```

The Kubernetes namespace remains:

```text
default
```

### Issue 3: Kubernetes Manifest Not Found

Error:

```text
sed: can't read .../K8s/product-deployment.yml:
No such file or directory
```

Cause:

The manifest path or filename was incorrect. Also, deployment jobs need explicit repository checkout.

Solution:

```yaml
- checkout: self
```

Use the correct repository path:

```bash
SOURCE_MANIFEST="$(Build.SourcesDirectory)/K8s/product-deployment.yml.yaml"
```

### Issue 4: Image Pull Error

Possible Pod status:

```text
ImagePullBackOff
```

Possible causes:

- Incorrect image name.
- Incorrect image tag.
- AKS does not have permission to pull from ACR.
- Image does not exist in ACR.

Check:

```bash
kubectl describe pod <pod-name> -n default
```

Verify ACR repository and image tag.

### Issue 5: Pod Not Starting

Possible Pod statuses:

```text
CrashLoopBackOff
CreateContainerConfigError
Pending
```

Check Pod details:

```bash
kubectl describe pod <pod-name> -n default
```

Check logs:

```bash
kubectl logs <pod-name> -n default
```

For `CreateContainerConfigError`, check whether the referenced Kubernetes Secrets exist in the same namespace.

---

# PART 10: Important Concepts to Remember

## 20. CI vs CD

### Continuous Integration (CI)

CI focuses on automatically integrating, building, and testing code changes.

In our pipeline:

- Checkout code.
- Run unit tests.
- Build Docker image.
- Push image to ACR.

### Continuous Deployment (CD)

CD focuses on deploying the application to the target environment.

In our pipeline:

- Authenticate with Azure.
- Connect to AKS.
- Update the manifest image tag.
- Apply Kubernetes configuration.
- Verify the deployment.

## 21. Why Do We Need Both ACR and AKS?

**ACR:**

Stores the Docker image.

**AKS:**

Runs the Docker image using Kubernetes.

Think of it this way:

```text
ACR = Image Storage

AKS = Application Runtime
```

## 22. What Happens When We Push New Code?

Suppose we make a code change and push it to the `dev` branch.

1. Azure DevOps detects the new commit.
2. The pipeline starts automatically.
3. Test stage executes unit tests.
4. If tests pass, Build stage creates a Docker image.
5. Docker image is pushed to ACR with a new build ID.
6. Deploy stage checks out the repository.
7. Azure CLI authenticates with Azure.
8. Pipeline retrieves AKS credentials.
9. The Kubernetes manifest image tag is updated.
10. `kubectl apply` updates the existing Deployment.
11. Kubernetes performs a rolling update.
12. Rollout status verifies that the new Pods are ready.

The application is now running with the newly built Docker image.

---

# Final Architecture Summary

```text
                    DEVELOPER
                        |
                        v
              Azure DevOps Git Repo
                     (dev)
                        |
                        v
                CI/CD PIPELINE
                        |
           +------------+------------+
           |            |            |
           v            v            v
         TEST         BUILD        DEPLOY
           |            |            |
       Unit Tests   Docker Build   Azure Login
                        |            |
                    Docker Push   AKS Credentials
                        |            |
                        v            v
                       ACR       kubectl apply
                        |            |
                        |            v
                        +-------> AKS
                                     |
                                     v
                              Kubernetes
                               Deployment
                                     |
                                     v
                              Product Service
                                  Pods
```

## Quick Revision

| Component | What it does |
|---|---|
| Azure Resource Group | Organizes Azure resources |
| ACR | Stores Docker images |
| AKS | Runs Kubernetes workloads |
| Node | Worker machine in the cluster |
| Pod | Runs application containers |
| Deployment | Maintains the desired Pod replicas |
| Namespace | Logically separates Kubernetes resources |
| Manifest | Defines desired Kubernetes configuration |
| Service Connection | Authenticates Azure DevOps with Azure services |
| Environment | Represents the deployment target in Azure DevOps |
| Pipeline | Automates CI/CD |
| Test Stage | Executes unit tests |
| Build Stage | Builds and pushes Docker image |
| Deploy Stage | Deploys application to AKS |
| kubectl | Communicates with Kubernetes API |

**Remember the complete flow:**

`Developer → Git → Test → Docker Build → ACR → AKS → Deployment → Pods`

