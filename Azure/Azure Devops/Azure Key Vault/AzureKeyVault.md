## Azure Key Vault
Azure Key Vault is a cloud service provided by Microsoft Azure that allows you to securely store and manage sensitive information used by your applications.

In simple words, instead of storing passwords, API keys, connection strings, and certificates directly in your application code or configuration files, you store them in Azure Key Vault and retrieve them securely whenever required.

Why do we need Azure Key Vault?
Suppose you have a .NET application connecting to SQL Server.

Normally, you might store the connection string in appsettings.json:
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=MyDB;User Id=sa;Password=MyPassword123;"
  }
}


## Problem:
- Passwords are exposed in configuration files.
- Developers might accidentally push credentials to GitHub.
- If credentials change, you need to update configuration.
- Managing secrets across Development, QA, and Production becomes difficult.

# Azure Key Vault Integration with Azure DevOps Pipeline

## Objective

Use Azure Key Vault to store the Docker image repository name and
retrieve it during the Azure DevOps pipeline instead of hardcoding it in
`azure-pipelines.yml`.

For this demo:

-   **Key Vault:** `product-pipeline`
-   **Secret name:** `imageRepository`
-   **Secret value:** `product-service`
-   **Azure DevOps service connection:**
    `ecommerce-resource-group-connection`
-   **Pipeline trigger:** `dev`
-   **Container Registry:** `shreeyeshcontainerregistry.azurecr.io`
-   **AKS cluster:** `eCommerceAppCluster`
-   **Resource group:** `Demo-Resource-Group`

> `product-service` is a configuration value, not a sensitive
> credential. It is being stored in Key Vault here to demonstrate the
> integration. In a real project, Key Vault is commonly used for
> database credentials, API keys, certificates, and other sensitive
> values.

------------------------------------------------------------------------

## 1. Create the Azure Key Vault

1.  Open the Azure Portal.
2.  Search for **Key vaults** and select **Create**.
3.  Select the subscription and resource group.
4.  Enter the Key Vault name: `product-pipeline`.
5.  Select the required region and review the configuration.
6.  Create the Key Vault.

## 2. Give your user account permission to manage the Key Vault

This permission is for managing the vault through the Azure Portal. It
is separate from the permission that the Azure DevOps pipeline will
need.

1.  Open the `product-pipeline` Key Vault.
2.  Go to **Access control (IAM)**.
3.  Open **View access to this resource** or **Add role assignment**.
4.  Select the **Key Vault Administrator** role.
5.  Under **Assign access to**, select **User, group, or service
    principal**.
6.  Select your own user account under **Select members**.
7.  Review and assign the role.

After the assignment, your account should appear as a Key Vault
Administrator for the selected scope.

**Note:** Key Vault Administrator is a broad administrative role. If an
account only needs to create and manage secret values, the narrower
**Key Vault Secrets Officer** role may be sufficient. Use the least
privilege needed.

## 3. Create the Key Vault secret

1.  In the Key Vault, go to **Objects → Secrets**.
2.  Select **Generate/Import**.
3.  Create this secret:

  Field          Value
  -------------- -------------------
  Name           `imageRepository`
  Secret value   `product-service`

4.  Create the secret.

The secret name is important because Azure DevOps exposes the retrieved
secret as a pipeline variable with that name.

## 4. Create an Azure Resource Manager service connection

The pipeline needs an Azure identity to authenticate to Azure and
request the Key Vault secret.

1.  Open the Azure DevOps project.

2.  Go to **Project settings → Service connections**.

3.  Select **New service connection**.

4.  Choose **Azure Resource Manager**.

5.  Configure the connection using the appropriate subscription and
    authentication method.

6.  Use this service connection name:

    `ecommerce-resource-group-connection`

7.  Save the service connection.

The service connection is the pipeline's authentication mechanism. It
does not automatically grant access to every resource in the selected
resource group. Its associated identity must have the required Azure
role assignments at the relevant scopes.

## 5. Give the service connection identity permission to read Key Vault secrets

Creating the service connection authenticates the pipeline, but the
identity still needs permission to read secrets from the Key Vault.

1.  In Azure DevOps, open the service connection.
2.  Use **Manage App Registration** or the relevant identity details to
    locate its associated Microsoft Entra service principal.
3.  Identify the **Object ID** of the service principal (Enterprise
    Application). Do not confuse this with the service connection ID or
    the Application/Client ID.
4.  In Azure Portal, open the `product-pipeline` Key Vault.
5.  Go to **Access control (IAM) → Add role assignment**.
6.  Select **Key Vault Secrets User**.
7.  Under **Assign access to**, select **User, group, or service
    principal**.
8.  Select the service principal associated with
    `ecommerce-resource-group-connection`.
9.  Review and assign the role.

The `Key Vault Secrets User` role allows the identity to read secret
contents. Assign it at the Key Vault scope unless there is a deliberate
reason to use a different scope.

Allow time for role assignment changes to propagate.

### Important distinction

There are two separate identities in this setup:

-   **Your user account:** Used to manage the Key Vault in the Azure
    Portal.
-   **Service connection identity:** Used by Azure DevOps to
    authenticate to Azure and read the Key Vault secret.

Giving your personal account Key Vault Administrator does not
automatically give the pipeline permission to read secrets.

The service connection also needs any separate permissions required by
the deployment, such as the appropriate AKS access. Key Vault access
alone does not grant AKS deployment permissions. The ACR Docker service
connection is also separate.

------------------------------------------------------------------------

## 6. How the pipeline retrieves the secret

Azure DevOps provides the `AzureKeyVault@2` task.

Example:

``` yaml
- task: AzureKeyVault@2
  displayName: Fetch secrets from Azure Key Vault
  inputs:
    azureSubscription: 'ecommerce-resource-group-connection'
    KeyVaultName: 'product-pipeline'
    SecretsFilter: 'imageRepository'
    RunAsPreJob: false
```

The task:

1.  Authenticates to Azure using the service connection.
2.  Connects to the `product-pipeline` Key Vault.
3.  Retrieves the `imageRepository` secret.
4.  Exposes the retrieved secret as a pipeline variable named
    `imageRepository` for subsequent tasks in the same job.

The value can then be referenced as:

``` yaml
$(imageRepository)
```

### Why retrieve it in both Build and Deploy?

The Build and Deploy stages run in separate jobs. Variables created by
`AzureKeyVault@2` are available to subsequent tasks in the same job;
they are not automatically shared with another stage/job.

For this pipeline, the straightforward approach is to retrieve the
secret separately in each stage that needs it:

-   **Build stage:** Uses it as the Docker repository name.
-   **Deploy stage:** Uses it to construct the image name in the
    deployment script.

------------------------------------------------------------------------

## 7. Complete updated `azure-pipelines.yml`

The pipeline below keeps the Test → Build → Deploy structure. The
hardcoded `imageRepository` variable is removed, and the Key Vault task
is added to the Build and Deploy jobs.

``` yaml
trigger:
- dev

# =====================================================
# VARIABLES
# =====================================================

variables:

  # ACR Service Connection
  dockerRegistryServiceConnection: '8f9fe9e6-1874-4b39-a281-dfe85f4468ba'

  # ACR Configuration
  containerRegistry: 'shreeyeshcontainerregistry.azurecr.io'

  # Docker Configuration
  dockerfilePath: '$(Build.SourcesDirectory)/ProductServiceAPI/Dockerfile'

  # Image Tag
  tag: '$(Build.BuildId)'

  # Azure Resource Manager Service Connection
  azureSubscription: 'ecommerce-resource-group-connection'

  # Azure Key Vault Configuration
  keyVaultName: 'product-pipeline'

  # AKS Configuration
  resourceGroup: 'Demo-Resource-Group'
  aksCluster: 'eCommerceAppCluster'
  kubernetesNamespace: 'default'

  # Azure DevOps Environment
  deploymentEnvironment: 'prod'

  # Agent
  vmImageName: 'ubuntu-latest'


# =====================================================
# STAGES
# =====================================================

stages:

# =====================================================
# TEST STAGE
# =====================================================

- stage: Test
  displayName: Run Unit Tests

  jobs:
  - job: RunTests
    displayName: Execute MSTest Cases

    pool:
      vmImage: $(vmImageName)

    steps:

    - checkout: self
      displayName: Checkout Repository

    - task: UseDotNet@2
      displayName: Install .NET 8 SDK
      inputs:
        packageType: sdk
        version: '8.x'

    - task: DotNetCoreCLI@2
      displayName: Run Product Service Unit Tests
      inputs:
        command: test
        projects: '**/eCommerce.ProductService.Tests.csproj'
        arguments: '--configuration Release'
        publishTestResults: true


# =====================================================
# BUILD AND PUSH STAGE
# =====================================================

- stage: Build
  displayName: Build and Push Docker Image

  dependsOn: Test
  condition: succeeded()

  jobs:
  - job: Build
    displayName: Build Docker Image

    pool:
      vmImage: $(vmImageName)

    steps:

    - checkout: self
      displayName: Checkout Repository

    # ---------------------------------------------
    # FETCH SECRET FROM AZURE KEY VAULT
    # ---------------------------------------------

    - task: AzureKeyVault@2
      displayName: Fetch Secrets from Azure Key Vault
      inputs:
        azureSubscription: $(azureSubscription)
        KeyVaultName: $(keyVaultName)
        SecretsFilter: 'imageRepository'
        RunAsPreJob: false

    # ---------------------------------------------
    # BUILD AND PUSH DOCKER IMAGE
    # ---------------------------------------------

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


# =====================================================
# DEPLOY STAGE
# =====================================================

- stage: Deploy
  displayName: Deploy Product Service to AKS

  dependsOn: Build
  condition: succeeded()

  jobs:

  - deployment: DeployProductService
    displayName: Deploy Product Service

    environment: $(deploymentEnvironment)

    strategy:
      runOnce:
        deploy:
          steps:

          # ---------------------------------------------
          # CHECKOUT SOURCE CODE
          # ---------------------------------------------

          - checkout: self
            displayName: Checkout Repository

          # ---------------------------------------------
          # FETCH SECRET FROM AZURE KEY VAULT
          # ---------------------------------------------

          - task: AzureKeyVault@2
            displayName: Fetch Secrets from Azure Key Vault
            inputs:
              azureSubscription: $(azureSubscription)
              KeyVaultName: $(keyVaultName)
              SecretsFilter: 'imageRepository'
              RunAsPreJob: false

          # ---------------------------------------------
          # GET AKS CREDENTIALS
          # ---------------------------------------------

          - task: AzureCLI@2
            displayName: Authenticate with AKS

            inputs:
              azureSubscription: $(azureSubscription)
              scriptType: bash
              scriptLocation: inlineScript

              inlineScript: |
                set -euo pipefail

                echo "Connecting to AKS cluster..."

                az aks get-credentials \
                  --resource-group "$(resourceGroup)" \
                  --name "$(aksCluster)" \
                  --overwrite-existing

                echo "Checking AKS connection..."

                kubectl get nodes


          # ---------------------------------------------
          # UPDATE IMAGE TAG AND DEPLOY MANIFEST
          # ---------------------------------------------

          - task: AzureCLI@2
            displayName: Deploy Product Service Manifest

            inputs:
              azureSubscription: $(azureSubscription)
              scriptType: bash
              scriptLocation: inlineScript

              inlineScript: |
                set -euo pipefail

                # Kubernetes manifest from dev branch
                SOURCE_MANIFEST="$(Build.SourcesDirectory)/K8s/product-deployment.yml.yaml"

                # Temporary deployment manifest
                DEPLOY_MANIFEST="$(Build.ArtifactStagingDirectory)/product-deployment.yml"

                # Newly built Docker image
                IMAGE="$(containerRegistry)/$(imageRepository):$(tag)"

                echo "======================================"
                echo "Deploying Product Service"
                echo "======================================"

                echo "Source manifest: $SOURCE_MANIFEST"
                echo "Docker image: $IMAGE"

                # Verify manifest exists
                if [ ! -f "$SOURCE_MANIFEST" ]; then
                  echo "ERROR: Kubernetes manifest not found!"
                  echo "Available YAML files:"
                  find "$(Build.SourcesDirectory)" -type f \
                    \( -iname "*.yml" -o -iname "*.yaml" \)
                  exit 1
                fi

                # Replace image tag with current build tag
                sed "s|shreeyeshcontainerregistry.azurecr.io/product-service:v1|$IMAGE|g" \
                  "$SOURCE_MANIFEST" > "$DEPLOY_MANIFEST"

                echo "Updated deployment image:"
                grep 'image:' "$DEPLOY_MANIFEST"

                # Apply Kubernetes manifest
                echo "Applying Kubernetes deployment manifest..."

                kubectl apply \
                  -f "$DEPLOY_MANIFEST" \
                  -n "$(kubernetesNamespace)"

                # Wait for rollout
                echo "Waiting for deployment rollout..."

                kubectl rollout status \
                  deployment/product-service-deployment \
                  -n "$(kubernetesNamespace)" \
                  --timeout=180s

                # Display deployment details
                echo "======================================"
                echo "Deployment completed successfully!"
                echo "======================================"

                kubectl get deployments \
                  -n "$(kubernetesNamespace)"

                kubectl get pods \
                  -n "$(kubernetesNamespace)"
```

------------------------------------------------------------------------

## 8. Final execution flow

When code is pushed to the `dev` branch:

1.  **Test stage:** Checks out the repository, installs the .NET 8 SDK,
    and runs MSTest cases.
2.  **Build stage:** Retrieves `imageRepository` from Key Vault, builds
    the Docker image, and pushes it to ACR.
3.  **Deploy stage:** Retrieves `imageRepository` again, authenticates
    with AKS, updates the deployment manifest with the current build
    tag, applies the manifest, and waits for rollout.

The resulting image name will look like:

``` text
shreeyeshcontainerregistry.azurecr.io/product-service:<Build.BuildId>
```

## 9. Troubleshooting

  -----------------------------------------------------------------------
  Error / symptom                     What to check
  ----------------------------------- -----------------------------------
  Caller is not authorized            Confirm the service connection's
                                      service principal has Key Vault
                                      Secrets User at the Key Vault
                                      scope.

  Secret not found                    Check the exact secret name:
                                      `imageRepository`.

  Authentication failure              Check the Azure Resource Manager
                                      service connection.

  Key Vault network error             Check Key Vault firewall,
                                      networking and agent access.

  AKS authorization error             Check the service connection's AKS
                                      and Kubernetes permissions
                                      separately.

  Docker push failure                 Check the ACR Docker service
                                      connection and its registry
                                      permissions.
  -----------------------------------------------------------------------

If the role assignment was just created, allow time for permissions to
propagate before retrying.

------------------------------------------------------------------------

## 10. Important concepts to remember

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Azure Key Vault                     Stores secrets centrally.

  Azure DevOps service connection     Allows the pipeline to authenticate
                                      with Azure.

  Service principal                   Identity associated with the
                                      service connection in this setup.

  Key Vault Administrator             Allows an authorized user to
                                      administer the vault.

  Key Vault Secrets User              Allows the pipeline identity to
                                      read secret contents.

  `AzureKeyVault@2`                   Retrieves Key Vault secrets during
                                      pipeline execution.

  `$(imageRepository)`                References the secret retrieved as
                                      a pipeline variable.
  -----------------------------------------------------------------------

**Important:** This implementation uses the Azure DevOps service
connection identity to access Key Vault. It does not yet configure
Managed Identity for the ProductService application running in AKS. AKS
Workload Identity is a separate integration that can be implemented
later.
