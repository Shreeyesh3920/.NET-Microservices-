# Azure DevOps CI/CD Pipeline – Deploy .NET Microservice to AKS

## 1. Overview

In this project, we configured an Azure DevOps CI/CD pipeline to automate the testing, building, and deployment of our existing .NET Product Microservice to Azure Kubernetes Service (AKS).

Our application, Dockerfile, ACR, AKS cluster, and Kubernetes dependencies were already configured.

Our main task was to configure Azure DevOps and automate the deployment process.

### Existing Infrastructure

| Component | Name |
|---|---|
| Azure DevOps Project | `eCommerceProject` |
| Git Repository | `eCommerce Products Microservice` |
| Development Branch | `dev` |
| ACR | `shreeyeshcontainerregistry` |
| ACR Repository | `product-service` |
| AKS Cluster | `eCommerceAppCluster` |
| Resource Group | `Demo-Resource-Group` |
| Kubernetes Namespace | `default` |
| Deployment | `product-service-deployment` |

---

## 2. Push Project Code to Azure DevOps Repository

First, we pushed our existing Product Service Microservice project to Azure DevOps Repos.

### Steps

1. Open Azure DevOps.
2. Navigate to the `eCommerceProject`.
3. Open **Repos → Files**.
4. Create or select the repository `eCommerce Products Microservice`.
5. Push the existing local project code to the repository.
6. Create a development branch named `dev`.
7. Push the latest code and Kubernetes manifest to the `dev` branch.

### Git Commands

```bash
git checkout -b dev

git add .

git commit -m "Initial Product Service setup"

git push -u origin dev
```

### Repository Structure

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

**Hinglish:**

Humne existing local project ko Azure DevOps Git repository mein push kiya aur `dev` branch create ki.

Ab pipeline isi branch ke code ko checkout karke build aur deploy karegi.

---

## 3. Create ACR Service Connection

We need an ACR Service Connection so that Azure DevOps can authenticate with our Azure Container Registry and push Docker images.

### Steps

1. Navigate to **Project Settings**.
2. Open **Service connections**.
3. Click **New service connection**.
4. Select **Docker Registry**.
5. Select **Azure Container Registry**.
6. Select the Azure subscription and existing ACR.
7. Enter the service connection name.
8. Save the connection.
9. Authorize the pipeline to use it.

Our pipeline references this connection:

```yaml
dockerRegistryServiceConnection: '8f9fe9e6-1874-4b39-a281-dfe85f4468ba'
```

**Hinglish:**

Ye connection Docker task ko ACR ke saath authenticate karta hai, taaki pipeline successfully Docker image build aur push kar sake.

---

## 4. Create Azure Resource Manager Service Connection

We also need an Azure Resource Manager (ARM) Service Connection to authenticate Azure CLI commands and access our AKS cluster.

### Steps

1. Navigate to **Project Settings → Service connections**.
2. Click **New service connection**.
3. Select **Azure Resource Manager**.
4. Select **App registration (automatic)**.
5. Select **Workload identity federation**.
6. Select the Azure subscription.
7. Configure the required scope.
8. Enter the service connection name:

   `Azure-ARM-eCommerce`

9. Enable pipeline access or authorize the required pipeline.
10. Save the connection.

Our YAML references it using:

```yaml
azureSubscription: 'Azure-ARM-eCommerce'
```

**Hinglish:**

ACR connection sirf Docker registry ke liye tha.

AKS cluster ke credentials retrieve karne ke liye humein Azure authentication chahiye tha. Isliye humne separate ARM Service Connection create kiya.

---

## 5. Create Azure DevOps Environment

We created an Azure DevOps Environment to represent our deployment target.

### Steps

1. Navigate to **Pipelines → Environments**.
2. Click **New Environment**.
3. Enter the environment name:

   `prod`

4. Select the Kubernetes resource type.
5. Select the Azure subscription.
6. Select the existing AKS cluster:

   `eCommerceAppCluster`

7. Select the existing namespace:

   `default`

8. Validate and create the environment/resource.

### Configuration

```text
Azure DevOps Environment: prod

AKS Cluster: eCommerceAppCluster

Kubernetes Namespace: default
```

### Why do we need an Environment?

Azure DevOps Environments help us organize and track deployments to a particular target.

We reference this environment in our deployment job:

```yaml
environment: $(deploymentEnvironment)
```

**Important:** Azure DevOps Environment and Kubernetes Namespace are different concepts.

- `prod` is our Azure DevOps Environment.
- `default` is our Kubernetes namespace.

---

## 6. Create Azure DevOps YAML Pipeline

We created a YAML-based pipeline to automate the complete CI/CD process.

### Steps

1. Navigate to **Pipelines → Pipelines**.
2. Click **New Pipeline**.
3. Select **Azure Repos Git**.
4. Select the repository:

   `eCommerce Products Microservice`

5. Select **Existing Azure Pipelines YAML file**.
6. Select the `dev` branch.
7. Select `azure-pipelines.yml`.
8. Save and run the pipeline.

### Configure Pipeline Trigger

We configured the pipeline to trigger automatically whenever changes are pushed to the `dev` branch.

```yaml
trigger:
- dev
```

---

# 7. Configure Three Pipeline Stages

Our pipeline contains three stages:

1. Test
2. Build
3. Deploy

```text
Developer pushes code to dev
             |
             v
       TEST STAGE
       Unit Tests
             |
             v
       BUILD STAGE
      Docker Build
             |
             v
       Push Image to ACR
             |
             v
       DEPLOY STAGE
       Connect to AKS
             |
             v
       Apply Kubernetes
          Manifest
             |
             v
       Product Service
          Pods
```

## Stage 1: Test

**Purpose:** Execute unit tests before building the Docker image.

We use two Azure DevOps tasks.

### 1. UseDotNet@2

```yaml
- task: UseDotNet@2
  displayName: Install .NET 8 SDK
  inputs:
    packageType: sdk
    version: '8.x'
```

This installs the .NET 8 SDK on the pipeline agent.

### 2. DotNetCoreCLI@2

```yaml
- task: DotNetCoreCLI@2
  displayName: Run Product Service Unit Tests
  inputs:
    command: test
    projects: '**/eCommerce.ProductService.Tests.csproj'
    arguments: '--configuration Release'
    publishTestResults: true
```

This executes our Product Service unit tests and publishes the test results.

**Hinglish:**

Sabse pehle pipeline .NET SDK install karti hai aur hamare unit tests execute karti hai.

Agar tests fail hote hain, toh Build aur Deploy stages execute nahi honge.

---

## Stage 2: Build and Push Docker Image

**Purpose:** Build the Docker image and push it to ACR.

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

### Important Variables

```yaml
imageRepository: 'product-service'

containerRegistry: 'shreeyeshcontainerregistry.azurecr.io'

dockerfilePath: '$(Build.SourcesDirectory)/ProductServiceAPI/Dockerfile'

tag: '$(Build.BuildId)'
```

### How does the image tag work?

We use the Azure DevOps predefined variable:

```yaml
tag: '$(Build.BuildId)'
```

For example, if the pipeline Build ID is `13`, the image becomes:

```text
shreeyeshcontainerregistry.azurecr.io/product-service:13
```

### What does buildAndPush do?

It performs two operations:

1. Builds the Docker image using our existing Dockerfile.
2. Pushes the generated image to the configured ACR repository.

**Hinglish:**

Is stage mein Dockerfile use karke application ki image build hoti hai.

Uske baad image ACR mein push hoti hai. Har pipeline run ke liye `Build.BuildId` se new image tag generate hota hai.

---

## Stage 3: Deploy Product Service to AKS

**Purpose:** Deploy the newly built Docker image to our existing AKS cluster.

This stage contains the following operations:

1. Checkout repository.
2. Authenticate with AKS.
3. Retrieve AKS credentials.
4. Update image tag in Kubernetes manifest.
5. Apply the Kubernetes manifest.
6. Verify deployment rollout.

### 3.1 Create Deployment Job

```yaml
- deployment: DeployProductService
  displayName: Deploy Product Service

  environment: $(deploymentEnvironment)
```

We use a deployment job because we are deploying our application to an Azure DevOps Environment.

### 3.2 Checkout Repository

```yaml
- checkout: self
  displayName: Checkout Repository
```

Deployment jobs do not automatically checkout the source repository by default.

Therefore, we explicitly use `checkout: self` to download our Git repository.

Our Kubernetes manifest is located at:

```text
K8s/product-deployment.yml.yaml
```

The complete pipeline path is:

```bash
$(Build.SourcesDirectory)/K8s/product-deployment.yml.yaml
```

**Hinglish:**

Pipeline agent ek temporary machine hoti hai.

Humein Git repository se Kubernetes manifest chahiye, isliye `checkout: self` use karte hain. Isse current pipeline branch ka code agent par download hota hai.

### 3.3 Authenticate with AKS

We use the `AzureCLI@2` task.

```yaml
- task: AzureCLI@2
  displayName: Authenticate with AKS

  inputs:
    azureSubscription: $(azureSubscription)
    scriptType: bash
    scriptLocation: inlineScript

    inlineScript: |
      set -euo pipefail

      az aks get-credentials \
        --resource-group "$(resourceGroup)" \
        --name "$(aksCluster)" \
        --overwrite-existing

      kubectl get nodes
```

### What happens here?

1. AzureCLI authenticates using the Azure Resource Manager Service Connection.
2. `az aks get-credentials` retrieves the AKS cluster credentials.
3. Kubernetes credentials are configured on the pipeline agent.
4. `kubectl get nodes` verifies connectivity to the AKS cluster.

**Hinglish:**

Yaha Azure DevOps ARM Service Connection use karke Azure mein login karta hai.

Uske baad AKS cluster ke credentials retrieve hote hain. Ab pipeline agent `kubectl` commands execute kar sakta hai.

### 3.4 Update Image Tag in Kubernetes Manifest

Our original Kubernetes manifest contains:

```yaml
image: shreeyeshcontainerregistry.azurecr.io/product-service:v1
```

But our Build stage generates a new image tag for every run.

For example:

```text
product-service:13
product-service:14
product-service:15
```

Therefore, we need to update the image reference before applying the manifest.

First, define the manifest paths and image:

```bash
SOURCE_MANIFEST="$(Build.SourcesDirectory)/K8s/product-deployment.yml.yaml"

DEPLOY_MANIFEST="$(Build.ArtifactStagingDirectory)/product-deployment.yml"

IMAGE="$(containerRegistry)/$(imageRepository):$(tag)"
```

Here:

- `SOURCE_MANIFEST`: Original Kubernetes manifest from Git.
- `DEPLOY_MANIFEST`: Temporary updated manifest.
- `IMAGE`: Newly built Docker image reference.

### Replace the Image Reference

```bash
sed "s|shreeyeshcontainerregistry.azurecr.io/product-service:v1|$IMAGE|g" \
  "$SOURCE_MANIFEST" > "$DEPLOY_MANIFEST"
```

Example:

Before:

```yaml
image: shreeyeshcontainerregistry.azurecr.io/product-service:v1
```

After:

```yaml
image: shreeyeshcontainerregistry.azurecr.io/product-service:13
```

We create a temporary copy instead of modifying the original Kubernetes manifest in Git.

**Hinglish:**

Har build ke saath naya image tag generate hota hai.

Original manifest mein `v1` hardcoded hai. Isliye `sed` command use karke old image reference ko current build image se replace karte hain.

Original Git file modify nahi hoti. Updated manifest temporary location par create hota hai.

### 3.5 Apply Kubernetes Manifest

```bash
kubectl apply \
  -f "$DEPLOY_MANIFEST" \
  -n "$(kubernetesNamespace)"
```

This applies the updated Kubernetes manifest to our AKS cluster.

Our namespace:

```text
default
```

Kubernetes compares the desired configuration with the existing resources.

If the image tag has changed, the existing Deployment is updated and Kubernetes starts a rolling update.

**Hinglish:**

`kubectl apply` command manifest ki configuration AKS cluster par apply karti hai.

Agar Docker image tag change hua hai, toh existing Deployment update hota hai aur naye image ke Pods create hone lagte hain.

### 3.6 Verify Deployment Rollout

```bash
kubectl rollout status \
  deployment/product-service-deployment \
  -n "$(kubernetesNamespace)" \
  --timeout=180s
```

This command waits until the Deployment rollout completes successfully.

### 3.7 Verify Pods

```bash
kubectl get deployments -n default

kubectl get pods -n default
```

We verify that both Product Service Pods are running and ready.

**Hinglish:**

Finally, rollout command check karta hai ki naye Pods successfully ready hue hain ya nahi.

`kubectl get pods` se hum actual Pod status verify karte hain.

---

# 8. Important Pipeline Concepts

## CI – Continuous Integration

CI focuses on integrating and validating code changes.

In our pipeline:

- Checkout repository.
- Run unit tests.
- Build Docker image.
- Push image to ACR.

## CD – Continuous Deployment

CD focuses on deploying the application to the target environment.

In our pipeline:

- Authenticate with Azure.
- Connect to AKS.
- Update image reference.
- Apply Kubernetes manifest.
- Verify deployment.

## Service Connection vs Environment

| Service Connection | Environment |
|---|---|
| Used for authentication | Represents the deployment target |
| Connects Azure DevOps to Azure services | Organizes and tracks deployments |
| We created ACR and ARM connections | We created `prod` |

## ACR vs AKS

| ACR | AKS |
|---|---|
| Stores Docker images | Runs application containers |
| Image registry | Kubernetes cluster |
| Used during image push | Used during application deployment |

---

# 9. Troubleshooting Issues We Encountered

### Issue 1: Azure ARM Service Connection Not Found

Cause: The referenced service connection did not exist or was not authorized.

Solution:
- Create Azure Resource Manager Service Connection.
- Match the exact name in YAML.
- Authorize the pipeline.

### Issue 2: Environment Not Found

Cause: Kubernetes resource name was used instead of the actual Azure DevOps Environment name.

Solution:

```yaml
environment: prod
```

### Issue 3: Kubernetes Manifest Not Found

Cause: Incorrect manifest filename/path and missing repository checkout in the deployment job.

Solution:

```yaml
- checkout: self
```

Correct path:

```bash
$(Build.SourcesDirectory)/K8s/product-deployment.yml.yaml
```

### Issue 4: ImagePullBackOff

Possible causes:
- Incorrect Docker image reference.
- Image does not exist in ACR.
- AKS does not have permission to pull the image.

Check:

```bash
kubectl describe pod <pod-name> -n default
```

### Issue 5: Pod Not Starting

Check Pod details:

```bash
kubectl describe pod <pod-name> -n default
```

Check application logs:

```bash
kubectl logs <pod-name> -n default
```

---

# 10. Final Deployment Flow

```text
Push Code to dev Branch
          |
          v
   Azure DevOps Pipeline
          |
          v
      TEST STAGE
    Run Unit Tests
          |
          v
      BUILD STAGE
    Build Docker Image
          |
          v
    Push Image to ACR
          |
          v
     DEPLOY STAGE
          |
          v
    Checkout Repository
          |
          v
    Authenticate with Azure
          |
          v
    Get AKS Credentials
          |
          v
    Update Image Tag
    in Kubernetes YAML
          |
          v
    kubectl apply
          |
          v
    Kubernetes Rolling Update
          |
          v
    Verify Deployment
          |
          v
    Product Service Pods
       Running and Ready
```

## Quick Revision

| Step | What we configured |
|---|---|
| 1 | Pushed existing project to Azure DevOps Repos |
| 2 | Created and used `dev` branch |
| 3 | Created ACR Service Connection |
| 4 | Created Azure Resource Manager Service Connection |
| 5 | Created Azure DevOps `prod` Environment |
| 6 | Created YAML pipeline |
| 7 | Configured Test stage |
| 8 | Configured Build and Push stage |
| 9 | Configured Deploy stage |
| 10 | Connected pipeline to AKS |
| 11 | Applied Kubernetes manifest |
| 12 | Verified Deployment and Pods |

**Complete flow:**

`Git → Test → Build → ACR → Azure Authentication → AKS → Kubernetes Deployment → Pods`
