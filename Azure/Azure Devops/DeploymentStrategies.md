# Kubernetes Deployment Strategies & Azure DevOps CI/CD

## Interview Preparation Notes --- English Definitions + Hinglish Explanations

> **Context used throughout:** An eCommerce application with a
> `.NET ProductServiceAPI`, Docker, Azure Container Registry (ACR),
> Azure Kubernetes Service (AKS), and an Azure DevOps YAML pipeline.

------------------------------------------------------------------------

# 1. CI/CD: The Big Picture

## English introduction

**Continuous Integration (CI)** is the practice of frequently
integrating code changes into a shared repository and automatically
building and testing those changes.

**Continuous Delivery/Deployment (CD)** extends CI by preparing or
automatically releasing the tested application to one or more deployment
environments.

## Hinglish explanation

Maan le tu ProductServiceAPI mein discount feature develop karta hai.

1.  Tu local `dev` branch par code change karta hai.
2.  Changes commit aur push karta hai.
3.  Azure DevOps pipeline trigger hoti hai because YAML mein `dev`
    branch trigger configured hai.
4.  TEST stage unit tests execute karti hai.
5.  BUILD stage Docker image build karti hai.
6.  Image Azure Container Registry (ACR) mein push hoti hai.
7.  Deployment stage image ko AKS mein deploy karti hai.

**Important:** Agar pipeline sirf TEST, BUILD aur PUSH TO ACR tak hai,
toh application AKS mein automatically update nahi hoti. AKS deployment
ke liye actual deployment job/task aur cluster connection bhi chahiye.

## CI vs CD

  -----------------------------------------------------------------------
  Concept                 Meaning                 Example
  ----------------------- ----------------------- -----------------------
  CI                      Build and test code     Run MSTest tests and
                          changes                 build Docker image

  Continuous Delivery     Keep software ready for Pipeline prepares
                          release; production     production deployment
                          release may require     and waits for approval
                          approval                

  Continuous Deployment   Automatically deploy    Successful pipeline
                          every change that       automatically deploys
                          passes the required     to the configured
                          checks                  environment
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 2. Understand the Components: Git, ACR, AKS and Azure DevOps

## 2.1 Git branches and Pull Requests

**Definition:** A Git branch is an independent line of development. A
Pull Request (PR) is a review process for proposing changes from one
branch into another.

### Hinglish example

Tera workflow:

``` text
master
  |
  +---- dev
          |
          +---- feature/discount
```

-   Developer feature branch par code change karta hai.
-   Feature branch ka PR `dev` mein create hota hai.
-   Lead code review aur approval karta hai.
-   PR complete/merge hone par changes `dev` mein aate hain.
-   Release ready hone par PR `dev` → `master` create hota hai.

**PR approval and deployment approval are different:**

-   PR approval = code merge karne ki permission.
-   Environment approval = kisi environment mein deployment continue
    karne ki permission.

## 2.2 Azure Container Registry (ACR)

**Definition:** ACR is a managed private container registry used to
store and manage container images.

### Hinglish example

Docker image build hone ke baad Azure DevOps usko ACR mein push karta
hai:

``` text
shreeyeshcontainerregistry.azurecr.io/product-service:105
```

-   `shreeyeshcontainerregistry.azurecr.io` = ACR login server
-   `product-service` = image repository
-   `105` = image tag, for example a pipeline Build ID

ACR image store karta hai. ACR khud application run nahi karta.

**Important:** New image push karne se AKS automatically new image run
nahi karta. AKS ko deployment update instruction dena zaroori hai.

## 2.3 Azure Kubernetes Service (AKS)

**Definition:** AKS is Azure's managed Kubernetes service. Kubernetes
orchestrates containers running in a cluster.

### Hinglish example

AKS ACR se Docker image pull karke Pods mein application run karta hai.

Kubernetes can: - Run and manage Pods. - Restart failed containers. -
Maintain desired replica count. - Perform rolling updates. - Expose
applications through Kubernetes Services or ingress/gateway components.

## 2.4 Kubernetes objects you should know

  -----------------------------------------------------------------------
  Object                              Simple explanation
  ----------------------------------- -----------------------------------
  Cluster                             Kubernetes infrastructure/control
                                      plane and worker resources

  Namespace                           Logical separation of resources
                                      inside a cluster

  Pod                                 Smallest deployable Kubernetes
                                      unit; contains one or more
                                      containers

  Deployment                          Manages ReplicaSets and application
                                      Pod replicas

  ReplicaSet                          Maintains the desired number of
                                      matching Pods

  Service                             Stable network endpoint that routes
                                      traffic to selected Pods

  Ingress/Gateway                     HTTP/HTTPS entry and routing into
                                      cluster services

  ConfigMap                           Non-sensitive configuration

  Secret                              Sensitive configuration data;
                                      secure handling and
                                      encryption/access controls still
                                      matter
  -----------------------------------------------------------------------

### Namespace example

One AKS cluster can contain separate namespaces:

``` text
AKS Cluster
  |
  +-- dev namespace
  |     +-- ProductService Deployment
  |
  +-- qa namespace
  |     +-- ProductService Deployment
  |
  +-- uat namespace
  |     +-- ProductService Deployment
  |
  +-- prod namespace
        +-- ProductService Deployment
```

Namespaces provide logical separation, not the same level of isolation
as separate clusters. Teams may choose separate clusters for stronger
isolation, security, compliance, or capacity boundaries.

------------------------------------------------------------------------

# 3. Azure DevOps Environments vs Kubernetes Environments

## English definition

An **Azure DevOps Environment** is a logical resource that represents a
deployment target and provides deployment history, traceability, and
controls such as approvals and checks.

A **Kubernetes cluster/namespace** is the actual infrastructure location
where Kubernetes workloads run.

They are related, but they are not the same thing.

## Hinglish explanation

Jab tu Azure DevOps mein:

`Pipelines → Environments → New Environment → Kubernetes`

select karta hai, aur existing AKS cluster choose karta hai, toh tu
Azure DevOps ko batata hai ki deployment kis Kubernetes target par
track/manage karna hai.

For example: - Azure DevOps Environment: `Dev` - AKS cluster:
`Demo-Kubernetes-Cluster` - Kubernetes namespace: `dev`

Environment create karna alone ProductService deploy/update nahi karta.

A Kubernetes deployment task/job must still apply the Kubernetes
manifest or Helm release.

## What happens when registering an AKS Kubernetes resource?

Depending on the selected provider and integration flow, Azure DevOps
validates/connects to the selected AKS cluster and registers the
Kubernetes resource. The AKS resource registration flow can create a
Kubernetes ServiceAccount and namespace-scoped RBAC resources such as a
RoleBinding for the integration.

**Do not assume every Azure DevOps Environment registration method
creates exactly the same objects.** Inspect the cluster and the chosen
connection method before relying on specific generated resources.

## Example mapping

  Azure DevOps Environment   AKS target
  -------------------------- ---------------------------------
  Dev                        Cluster A / `dev` namespace
  QA                         Cluster A / `qa` namespace
  UAT                        Cluster A / `uat` namespace
  Staging                    Cluster A / `staging` namespace
  Prod                       Cluster A / `prod` namespace

You can also use separate AKS clusters for these targets.

## Important interview point

Creating an Azure DevOps Environment does not automatically: - Create a
new AKS cluster. - Deploy your application. - Update running Pods. -
Build a Docker image.

It registers/represents a deployment target and enables deployment
tracking and checks. The deployment task does the actual work.

------------------------------------------------------------------------

# 4. Service Connections and Authentication

## English definition

A **service connection** is a configured connection that allows an Azure
DevOps pipeline to authenticate to an external service, such as Azure,
ACR, or Kubernetes.

A **service principal** is an application identity in Microsoft Entra ID
that can be granted permissions to Azure resources.

## Hinglish explanation

Pipeline ko ACR mein image push karni hai, toh usko ACR ke against
authenticate hona padega.

Pipeline ko AKS mein deployment karna hai, toh usko AKS/Kubernetes API
ke against authorized access chahiye.

These are separate permissions and connection purposes.

  -----------------------------------------------------------------------
  Connection                          Purpose
  ----------------------------------- -----------------------------------
  ACR/Docker Registry service         Authenticate to ACR to push/pull
  connection                          images

  Azure Resource Manager service      Authenticate to Azure resources and
  connection                          perform permitted Azure operations

  Kubernetes service connection       Authenticate to a Kubernetes API
                                      using the configured
                                      credentials/authentication method
  -----------------------------------------------------------------------

**Important:** ACR service connection alone does not grant Kubernetes
deployment access. Also, an Azure DevOps Environment registration and a
Kubernetes service connection are related concepts but are not
interchangeable in every pipeline task.

Use least-privilege permissions. Avoid broad cluster-admin permissions
unless there is a justified requirement.

------------------------------------------------------------------------

# 5. Deployment Strategies --- Introduction

## English definition

A **deployment strategy** defines how a new version of an application is
introduced into an environment and how traffic moves from the old
version to the new version.

We will cover four commonly discussed strategies:

1.  Recreate
2.  Rolling Update
3.  Blue-Green
4.  Canary

A/B testing is also discussed separately because it is often confused
with Canary deployment.

## Common example

Assume ProductServiceAPI currently runs version `v1.0` with three Pods.

``` text
ProductService v1.0

Pod 1       Pod 2       Pod 3
 v1.0        v1.0        v1.0
```

A developer has built version `v2.0`, which contains a new discount
feature. The goal is to release v2.0 safely.

------------------------------------------------------------------------

# 6. Recreate Deployment

## English definition

Recreate is a deployment strategy in which the existing Pods are
terminated before the new version's Pods are created.

## Hinglish explanation

Pehle saare old Pods band honge. Uske baad new version ke Pods start
honge.

``` text
Step 1: Old version running

Pod 1       Pod 2       Pod 3
 v1.0        v1.0        v1.0

Step 2: Old Pods terminated

No ProductService Pods running
Potential downtime

Step 3: New version starts

Pod 1       Pod 2       Pod 3
 v2.0        v2.0        v2.0
```

## Kubernetes YAML example

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
spec:
  replicas: 3
  strategy:
    type: Recreate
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
          image: shreeyeshcontainerregistry.azurecr.io/product-service:v2
          ports:
            - containerPort: 8080
```

## Real-world scenario

Suppose an internal admin application is used only during office hours.
The team has a planned maintenance window at night. A few minutes of
downtime are acceptable.

Recreate may be suitable.

## Advantages

-   Simple to understand and configure.
-   Old and new Pods do not intentionally run side by side as part of
    the rollout.
-   Useful when old and new versions cannot safely run simultaneously.

## Disadvantages

-   Downtime is expected while old Pods are stopped and new Pods start.
-   If the new version fails to start, the application can remain
    unavailable.
-   Rollback requires deploying the previous version again or restoring
    a previous Deployment revision.

## When to use

Use when downtime is acceptable or the application cannot support old
and new versions running concurrently.

## Interview answer

**Q: What is Recreate deployment?**

A: Recreate terminates all existing application Pods before creating
Pods for the new version. It is simple but can cause downtime, so it is
suitable only when downtime is acceptable or simultaneous versions are
not supported.

------------------------------------------------------------------------

# 7. Rolling Update Deployment

## English definition

Rolling Update gradually replaces old Pods with new Pods. Kubernetes
creates new Pods and terminates old Pods in controlled batches according
to the rollout configuration.

It is the default update strategy for a Kubernetes Deployment.

## Hinglish explanation

Maan le 3 old Pods chal rahe hain. Kubernetes saare Pods ek saath band
nahi karega. Woh new Pods start karega, unki readiness check karega, aur
phir old Pods ko gradually remove karega.

``` text
Initial:
v1       v1       v1

During rollout:
v1       v1       v2

Later:
v2       v1       v2

Final:
v2       v2       v2
```

The exact order and temporary Pod count depend on the rollout settings,
available cluster resources, readiness, and scheduling.

## maxSurge and maxUnavailable

These two settings control the pace and availability of a Rolling
Update.

### maxSurge

**English definition:** The maximum number of Pods that can be created
above the desired replica count during a Rolling Update.

**Hinglish:** Normally 3 Pods chahiye. `maxSurge: 1` ka matlab update ke
time Kubernetes 1 extra Pod temporarily bana sakta hai. Maximum 4 Pods
ho sakte hain.

### maxUnavailable

**English definition:** The maximum number of desired Pods that can be
unavailable during the Rolling Update.

**Hinglish:** 3 replicas hain aur `maxUnavailable: 1` hai, toh rollout
ke dauran maximum 1 Pod unavailable ho sakta hai. Minimum 2 Pods
available rehne chahiye.

### Example A: maxSurge 1, maxUnavailable 0

``` yaml
replicas: 3
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

Meaning: - Desired replicas = 3. - Up to 1 extra Pod can be created. -
No planned reduction below 3 available Pods during the rollout. - The
cluster needs enough capacity to schedule the extra Pod. - Readiness
checks must correctly indicate when a new Pod can receive traffic.

Conceptually:

``` text
Before:       v1  v1  v1            (3 Pods)
During:       v1  v1  v1  v2        (4 Pods)
After:        v1  v1  v2            (3 Pods)
Final:        v2  v2  v2            (3 Pods)
```

### Example B: maxSurge 0, maxUnavailable 1

``` yaml
replicas: 3
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 0
    maxUnavailable: 1
```

Meaning: - No extra Pod is allowed above the desired count. - Up to one
Pod can be unavailable. - At least two of the three desired Pods should
remain available during the rollout.

### Comparison

  -----------------------------------------------------------------------
  Configuration           Meaning                 With 3 replicas
  ----------------------- ----------------------- -----------------------
  `maxSurge: 1`           One extra Pod allowed   Up to 4 total Pods

  `maxUnavailable: 1`     One desired Pod may be  At least 2 available
                          unavailable             

  `maxSurge: 1`,          Extra capacity allowed, Up to 4 Pods, at least
  `maxUnavailable: 0`     no planned availability 3 available
                          reduction               

  `maxSurge: 0`,          No extra Pod, one       At least 2 available
  `maxUnavailable: 1`     unavailable allowed     
  -----------------------------------------------------------------------

Kubernetes also accepts integer or percentage values for these fields.
Defaults for a Deployment RollingUpdate are typically `25%` for both
fields when omitted.

## Full Kubernetes YAML example

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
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
          image: shreeyeshcontainerregistry.azurecr.io/product-service:v2
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
```

The readiness endpoint must actually exist and return success when the
application is ready.

## Real-world scenario

An eCommerce Product API is being used by customers to browse products.
The team wants to deploy a new version without intentionally taking all
application Pods offline.

Rolling Update gradually replaces old Pods while maintaining available
capacity.

## Advantages

-   Usually minimizes downtime.
-   Kubernetes manages the rollout.
-   No separate Blue and Green application deployments are required.
-   Rollout status can be monitored.
-   Previous Deployment revisions can be rolled back if available.

## Disadvantages

-   Old and new versions can run simultaneously during the rollout.
-   They must be compatible with shared dependencies and database
    schemas.
-   Bad readiness/liveness probes can cause rollout problems.
-   It does not guarantee zero downtime by itself.

## Rollback command

``` bash
kubectl rollout undo deployment/product-service
```

Check rollout:

``` bash
kubectl rollout status deployment/product-service
```

View history:

``` bash
kubectl rollout history deployment/product-service
```

## When to use

Use for ordinary application updates where old and new versions can
safely coexist and gradual replacement is acceptable.

## Interview answer

**Q: What is Rolling Update?**

A: Rolling Update gradually replaces old Pods with new Pods. Kubernetes
uses `maxSurge` to control how many extra Pods can be created and
`maxUnavailable` to control how many desired Pods may be unavailable
during the rollout. It is the default strategy for Kubernetes
Deployments.

**Q: Does Rolling Update guarantee zero downtime?**

A: No. It can minimize downtime, but correct readiness probes,
sufficient capacity, compatible application versions, and healthy
dependencies are required.

------------------------------------------------------------------------

# 8. Blue-Green Deployment

## English definition

Blue-Green deployment maintains two separate application environments or
versions. One is currently live (Blue), while the other (Green) receives
the new version. After testing the new version, traffic is switched to
it.

## Hinglish explanation

Maan le ProductService v1.0 currently live hai. Customers Blue version
use kar rahe hain.

Tu v2.0 ko Green deployment mein separately deploy karta hai. Green ko
test karta hai. Sab sahi hai toh Service ka traffic selector Blue se
Green kar deta hai.

``` text
BLUE (v1.0)                 GREEN (v2.0)
Currently live              Prepared and tested
Pod 1                       Pod 1
Pod 2                       Pod 2
Pod 3                       Pod 3

             Traffic initially goes to BLUE
```

After switching:

``` text
Customer
   |
   v
Kubernetes Service
   |
   v
GREEN Pods (v2.0)
```

If v2.0 has a serious issue, switch the Service selector back to Blue,
provided Blue is still healthy and compatible with the current
database/state.

## Does Blue-Green require new Azure DevOps Environments?

No. Separate Azure DevOps Environments named Blue and Green are not
mandatory.

Blue and Green are commonly represented by separate Kubernetes
Deployments (and often separate sets of Pods) inside the same Kubernetes
namespace.

An Azure DevOps `Prod` Environment can track the deployment. The
pipeline can have separate deployment/test/traffic-switch jobs.

## Kubernetes architecture

``` text
AKS Cluster
  |
  +-- Namespace: prod
        |
        +-- Deployment: product-blue
        |      +-- Pods running v1
        |
        +-- Deployment: product-green
        |      +-- Pods running v2
        |
        +-- Service: product-service
               |
               +-- selector: version=blue
```

## Blue Deployment example

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: product-service
      version: blue
  template:
    metadata:
      labels:
        app: product-service
        version: blue
    spec:
      containers:
        - name: product-service
          image: shreeyeshcontainerregistry.azurecr.io/product-service:v1
          ports:
            - containerPort: 8080
```

## Green Deployment example

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: product-service
      version: green
  template:
    metadata:
      labels:
        app: product-service
        version: green
    spec:
      containers:
        - name: product-service
          image: shreeyeshcontainerregistry.azurecr.io/product-service:v2
          ports:
            - containerPort: 8080
```

## Kubernetes Service initially routes to Blue

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: product-service
spec:
  selector:
    app: product-service
    version: blue
  ports:
    - port: 80
      targetPort: 8080
```

To switch to Green, change:

``` yaml
selector:
  app: product-service
  version: green
```

To roll back, change it to:

``` yaml
selector:
  app: product-service
  version: blue
```

## Azure DevOps pipeline flow

A possible pipeline structure:

``` text
Build image v2
    |
    v
Deploy Green
    |
    v
Test Green
    |
    v
Approval / release check (optional)
    |
    v
Switch Service selector to Green
    |
    v
Monitor
    |
    +---- If healthy: keep Green live
    |
    +---- If faulty: switch back to Blue
```

Possible YAML structure:

``` yaml
- stage: Deploy_Blue_Green
  dependsOn: Build

  jobs:
  - deployment: DeployGreen
    environment: Prod
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Apply product-green deployment manifest"

  - job: TestGreen
    dependsOn: DeployGreen
    steps:
    - script: echo "Run smoke tests against Green"

  - deployment: SwitchTraffic
    dependsOn: TestGreen
    environment: Prod
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Apply Service manifest selecting Green"
```

This is a structural illustration. Replace the `echo` commands with
actual Kubernetes manifest/Helm tasks and the appropriate service
connection.

## Advantages

-   New version can be tested before customer traffic is switched.
-   Traffic switch is usually fast.
-   Rollback can be fast by switching back to the old version.
-   Clear separation between the live and candidate versions.

## Disadvantages

-   Requires resources for both versions.
-   Database/schema changes must be backward compatible.
-   Background workers, scheduled jobs, queues, and external side
    effects need special handling to avoid duplicate processing.
-   Traffic switching and session handling must be planned.

## Real-world scenario

An eCommerce platform is preparing for a major sale. The team wants to
deploy a new Product API version and test it separately before exposing
it to customers.

Blue-Green allows the team to prepare and validate Green, then switch
traffic when ready.

## When to use

Use when fast traffic switching and a relatively straightforward
rollback are important, and the infrastructure can support both versions
at once.

## Interview answer

**Q: What is Blue-Green deployment?**

A: Blue-Green maintains two separate application versions/environments.
The current version serves traffic while the new version is deployed and
tested separately. Traffic is then switched to the new version. If a
problem occurs, traffic can be switched back to the previous version,
assuming it remains compatible with the current data and dependencies.

------------------------------------------------------------------------

# 9. Canary Deployment

## English definition

Canary deployment gradually exposes a new application version to a small
portion of production traffic before increasing exposure to all users.

## Hinglish explanation

Maan le eCommerce application par 10,000 customers hain.

ProductService v1.0 stable hai. Tune v2.0 mein new discount calculation
logic add kiya.

Tu directly sabhi customers ko v2.0 nahi dena chahta.

Pehle small percentage of traffic new version ko dega, monitor karega,
aur sab sahi hone par rollout increase/promote karega.

## Canary architecture

``` text
                 Customers
                     |
                     v
               Traffic Router
                  /      \
                 /        \
             90%            10%
              |              |
              v              v
        Stable v1.0       Canary v2.0
        Pods              Pod(s)
```

The traffic router may be an ingress controller, gateway, service mesh,
or another traffic-management component.

## Does Canary require a new Azure DevOps Environment?

No. A separate Azure DevOps Environment is not mandatory.

Canary typically creates additional Kubernetes workload resources for
the candidate version in the same target environment/namespace.

For example:

``` text
AKS Cluster
  |
  +-- Namespace: prod
        |
        +-- Stable Deployment
        |      +-- Pods running v1
        |
        +-- Canary Deployment
               +-- Pod(s) running v2
```

## How is traffic split?

This is the important technical detail.

A normal Kubernetes Service selects matching Pods. It does not, by
itself, provide arbitrary request-level percentage routing between two
versions.

Traffic splitting can be implemented using: - An ingress controller with
traffic-splitting support. - A service mesh such as Istio. - A Gateway
API implementation that supports weighted routing. - Progressive
delivery tools such as Argo Rollouts.

### Pod-based distribution vs request-based distribution

These are not identical.

-   Pod-based distribution changes the number of stable and canary
    endpoints. It can produce an approximate traffic share, depending on
    endpoint selection and load balancing.
-   Request-level weighted routing directs a configured percentage of
    requests to each version using a traffic router/service mesh.

Do not claim that a 10% Pod count always means exactly 10% of HTTP
requests.

## Example traffic progression

``` text
Stage 1:
Stable v1 = 95%
Canary v2 = 5%

Stage 2:
Stable v1 = 75%
Canary v2 = 25%

Stage 3:
Stable v1 = 50%
Canary v2 = 50%

Stage 4:
Stable v1 = 0%
Canary v2 = 100%
```

At each stage, monitor: - Error rate - HTTP 5xx responses - Response
latency - CPU and memory - Business metrics such as successful discount
calculations or checkout completion

If metrics are unhealthy, stop or reject the rollout and route traffic
back to the stable version.

## Azure DevOps KubernetesManifest@1 Canary support

Azure Pipelines provides a Kubernetes Manifest task with Canary-related
actions.

A simplified illustrative task:

``` yaml
- task: KubernetesManifest@1
  displayName: Deploy Canary
  inputs:
    action: deploy
    kubernetesServiceConnection: 'AKS-Service-Connection'
    namespace: prod
    strategy: canary
    percentage: '25'
    manifests: |
      k8s/product-deployment.yml
      k8s/product-service.yml
    containers: |
      shreeyeshcontainerregistry.azurecr.io/product-service:$(Build.BuildId)
```

The task supports actions such as: - `deploy` - `promote` - `reject`

Example promote:

``` yaml
- task: KubernetesManifest@1
  displayName: Promote Canary
  inputs:
    action: promote
    kubernetesServiceConnection: 'AKS-Service-Connection'
    namespace: prod
    strategy: canary
    manifests: |
      k8s/product-deployment.yml
      k8s/product-service.yml
```

Example reject:

``` yaml
- task: KubernetesManifest@1
  displayName: Reject Canary
  inputs:
    action: reject
    kubernetesServiceConnection: 'AKS-Service-Connection'
    namespace: prod
    strategy: canary
    manifests: |
      k8s/product-deployment.yml
      k8s/product-service.yml
```

**Important implementation note:** The exact task behavior depends on
the manifest structure and configured Kubernetes resources. The
KubernetesManifest task can create baseline and canary resources and
manage the supported rollout actions. Its `percentage` setting must not
be interpreted as a guaranteed request-level percentage in every setup.
For precise HTTP request weights, configure a compatible traffic
router/service mesh and verify the integration.

## Advantages

-   New version is exposed gradually.
-   Production behavior can be observed with real traffic.
-   Problems can be detected before all users are affected.
-   Rollout can be stopped/rejected if metrics are unhealthy.

## Disadvantages

-   More complex traffic routing and monitoring.
-   Requires reliable observability and rollout controls.
-   Old and new versions must coexist safely.
-   Database and message contract compatibility matter.
-   A small traffic percentage does not eliminate risk.

## Real-world scenario

The Product API has a new discount calculation algorithm. A wrong
calculation can affect customers and revenue.

The team releases v2.0 to a small share of traffic, monitors errors and
business outcomes, and gradually increases traffic only if the new
version behaves correctly.

## When to use

Use for risky changes where gradual exposure and production monitoring
are important.

## Interview answer

**Q: What is Canary deployment?**

A: Canary deployment releases a new version to a small portion of
production traffic first. The team monitors technical and business
metrics, then gradually increases traffic or promotes the version. If
problems occur, the rollout can be stopped and traffic can remain on or
return to the stable version.

------------------------------------------------------------------------

# 10. Blue-Green vs Canary --- Important Difference

  -----------------------------------------------------------------------
  Topic                   Blue-Green              Canary
  ----------------------- ----------------------- -----------------------
  New version             Deployed separately in  Deployed as a smaller
                          full                    candidate workload

  Initial customer        Usually stays on old    Small portion goes to
  traffic                 version                 new version

  Traffic switch          Usually a switch from   Gradual increase in
                          old to new              exposure

  Rollback                Switch traffic to old   Stop/reject rollout and
                          version                 keep or restore stable
                                                  traffic

  Infrastructure          Often needs capacity    Needs capacity for
                          for both complete       stable plus canary
                          versions                workloads

  Main goal               Validate new version    Reduce release risk
                          and switch quickly      through gradual
                                                  exposure
  -----------------------------------------------------------------------

**Memory trick:** - Blue-Green = Prepare the whole new version, then
switch. - Canary = Give the new version a small audience first.

------------------------------------------------------------------------

# 11. A/B Testing vs Canary

These are often confused.

## A/B Testing --- English definition

A/B testing compares two or more variants to understand which performs
better against a business or user-experience metric.

## Hinglish example

-   Group A sees old product page.
-   Group B sees redesigned product page.
-   Team compares clicks, purchases, and conversion rate.

## Difference

  -----------------------------------------------------------------------
  Canary                              A/B Testing
  ----------------------------------- -----------------------------------
  Main goal is safe release and       Main goal is compare user/business
  operational validation              outcomes

  Monitor errors, latency,            Monitor conversion, clicks,
  reliability, and business health    engagement, etc.

  Exposure is increased as confidence Variants may be kept available for
  grows                               the duration of the experiment
  -----------------------------------------------------------------------

A/B testing can use traffic-routing infrastructure, but it is not the
same as a deployment rollout strategy.

------------------------------------------------------------------------

# 12. All Four Deployment Strategies --- Comparison

  --------------------------------------------------------------------------
  Strategy       How it works   Downtime       Complexity     Common
                                                              scenario
  -------------- -------------- -------------- -------------- --------------
  Recreate       Stop old Pods, Expected       Low            Planned
                 then start new                               maintenance
                 Pods                                         window

  Rolling        Gradually      Usually        Low--Medium    Normal
                 replace old    minimal if                    application
                 Pods           configured                    release
                                well                          

  Blue-Green     Deploy full    Usually        Medium--High   Major release
                 new version    minimal during                with fast
                 separately,    switch                        rollback
                 then switch                                  requirement
                 traffic                                      

  Canary         Route a small  Usually        High           Risky release
                 portion of     minimal                       requiring
                 traffic to new                               gradual
                 version first                                exposure
  --------------------------------------------------------------------------

------------------------------------------------------------------------

# 13. Database Compatibility --- A Very Important Production Concept

Deployment strategies do not automatically solve database compatibility.

Suppose v1.0 expects a database column called:

``` text
ProductName
```

New v2.0 expects that column to be renamed to:

``` text
DisplayName
```

During Rolling, Blue-Green, or Canary, old and new application versions
may run at the same time.

If the database is changed in a breaking way, v1.0 may fail while v2.0
is running.

## Expand-and-Contract approach

1.  **Expand:** Add the new column while keeping the old column.
2.  Deploy code that can work with both columns.
3.  Migrate/backfill data.
4.  Move all application versions to use the new column.
5.  **Contract:** Remove the old column only after old code no longer
    needs it.

### Hinglish

Pehle database ko aisa update kar ki old aur new dono code chal sakein.
Saare Pods new version par aa jaayein aur old code ki dependency khatam
ho jaaye, tab old column remove kar.

This is especially important for Rolling, Blue-Green, and Canary
releases.

------------------------------------------------------------------------

# 14. Readiness Probe, Liveness Probe and Startup Probe

These probes are important for safe Kubernetes deployments.

  -----------------------------------------------------------------------
  Probe                               Purpose
  ----------------------------------- -----------------------------------
  Readiness probe                     Checks whether the Pod is ready to
                                      receive traffic

  Liveness probe                      Checks whether the container should
                                      be restarted

  Startup probe                       Gives slow-starting applications
                                      time to start before other probes
                                      take effect
  -----------------------------------------------------------------------

## Hinglish example

Suppose new ProductService Pod start hua.

-   Application process start ho gaya, but database connection abhi
    ready nahi.
-   Readiness probe fail hoti hai, toh Pod Service ke through traffic
    receive karne ke liye ready nahi maana jaata.
-   Application stuck ho gayi toh liveness probe restart trigger kar
    sakti hai.
-   Application ko start hone mein zyada time lagta hai toh startup
    probe help karti hai.

Example:

``` yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5

livenessProbe:
  httpGet:
    path: /health/live
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 10
```

The endpoints must be implemented in the application and should reflect
the intended health checks.

------------------------------------------------------------------------

# 15. Rollback vs Roll Forward

## Rollback

Return to a previous known-good application version/configuration.

Example:

``` bash
kubectl rollout undo deployment/product-service
```

## Roll Forward

Fix the issue and deploy a newer corrected version.

### Hinglish example

v2.0 mein bug mila.

-   Rollback: v1.0 par wapas ja.
-   Roll Forward: v2.1 fix bana aur deploy kar.

Rollback is not always safe if the new version has made irreversible
database or external-system changes.

------------------------------------------------------------------------

# 16. End-to-End Azure DevOps Pipeline --- How Everything Connects

## Current CI pipeline

``` text
Developer
   |
   | git push origin dev
   v
Azure DevOps Pipeline Trigger
   |
   v
TEST Stage
   |
   v
BUILD Stage
   |
   v
Docker Build
   |
   v
Push image to ACR
   |
   v
Pipeline ends
```

If the pipeline ends here, the new image is stored in ACR but the
running AKS application is not automatically updated.

## Extended CI/CD pipeline

``` text
Developer pushes code to dev
          |
          v
       TEST
          |
          v
       BUILD
          |
          v
     Push image to ACR
          |
          v
    Deploy to DEV AKS
          |
          v
     QA validation
          |
          v
    Deploy to QA / UAT
          |
          v
      Release approval
          |
          v
    Deploy to Production
```

A team can implement this as one multi-stage pipeline or separate CI and
CD pipelines.

## Example YAML structure

This is an architectural illustration, not a complete drop-in pipeline.
Actual service connection names, manifests, namespaces, permissions, and
task inputs must match the project.

``` yaml
trigger:
- dev

stages:

- stage: Test
  displayName: Run Unit Tests
  jobs:
  - job: RunTests
    steps:
    - script: dotnet test --configuration Release

- stage: Build
  displayName: Build and Push
  dependsOn: Test
  condition: succeeded()
  jobs:
  - job: BuildImage
    steps:
    - script: echo "Build Docker image and push to ACR"

- stage: Deploy_Dev
  displayName: Deploy to Development
  dependsOn: Build
  condition: succeeded()
  jobs:
  - deployment: DeployProductService
    environment: Dev
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Deploy the tested image to AKS Dev namespace"

- stage: Deploy_QA
  displayName: Deploy to QA
  dependsOn: Deploy_Dev
  condition: succeeded()
  jobs:
  - deployment: DeployToQA
    environment: QA
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Deploy the same image to AKS QA namespace"
```

For a real deployment, replace the illustrative script with a
KubernetesManifest task or Helm deployment using a valid Kubernetes/ARM
service connection.

## Same image promotion

Suppose Build ID is `105`.

The image is:

``` text
shreeyeshcontainerregistry.azurecr.io/product-service:105
```

Ideally, the exact same tested image tag/digest is promoted through Dev,
QA, UAT, Staging, and Production.

Do not rebuild a different image at each environment if the objective is
to promote the exact artifact that was tested.

Environment-specific configuration can differ, such as database
connection strings, API URLs, and secrets.

------------------------------------------------------------------------

# 17. Approvals and Checks

## English definition

Approvals and checks are controls that must be satisfied before a
pipeline stage/job can use a protected resource or proceed with a
deployment.

## Hinglish example

Suppose Production environment par approval configured hai.

1.  Pipeline reaches the Production deployment.
2.  Azure DevOps pauses at the configured approval check.
3.  Approver receives a request.
4.  Approver reviews and approves or rejects.
5.  If approved, pipeline continues.
6.  If rejected, the protected deployment does not proceed.

## PR approval vs Environment approval

  -----------------------------------------------------------------------
  PR approval                         Environment approval
  ----------------------------------- -----------------------------------
  Reviews source code                 Controls deployment

  Usually before merging branches     Before/while a deployment uses a
                                      protected environment

  Lead checks code and changes        Release approver authorizes
                                      deployment
  -----------------------------------------------------------------------

## Important

Creating an Environment does not automatically add approval.
Approval/checks must be configured on the relevant resource, and the
pipeline must actually reference that protected resource.

------------------------------------------------------------------------

# 18. Useful Kubernetes Commands for Interviews and Practice

Check current context:

``` bash
kubectl config current-context
```

List namespaces:

``` bash
kubectl get namespaces
```

List deployments across namespaces:

``` bash
kubectl get deployments -A
```

List Pods across namespaces:

``` bash
kubectl get pods -A
```

List Services:

``` bash
kubectl get services -A
```

Describe a Deployment:

``` bash
kubectl describe deployment product-service -n dev
```

Apply a manifest:

``` bash
kubectl apply -f product-deployment.yml
```

Check rollout:

``` bash
kubectl rollout status deployment/product-service -n dev
```

View rollout history:

``` bash
kubectl rollout history deployment/product-service -n dev
```

Undo the previous rollout:

``` bash
kubectl rollout undo deployment/product-service -n dev
```

See Pods and their image versions:

``` bash
kubectl get pods -n dev -o wide
```

Check a Pod's logs:

``` bash
kubectl logs <pod-name> -n dev
```

------------------------------------------------------------------------

# 19. Common Interview Questions and Answers

## Q1. What is a deployment strategy?

A deployment strategy defines how a new application version is released
and how traffic moves from the old version to the new version.

## Q2. Which strategy is the default for Kubernetes Deployment?

RollingUpdate.

## Q3. What is maxSurge?

The maximum number of extra Pods Kubernetes can create above the desired
replica count during a Rolling Update.

## Q4. What is maxUnavailable?

The maximum number of desired Pods that may be unavailable during a
Rolling Update.

## Q5. What is the difference between Blue-Green and Canary?

Blue-Green deploys the full new version separately and switches traffic
after validation. Canary initially sends a small portion of production
traffic to the new version and increases exposure gradually.

## Q6. Does creating an Azure DevOps Environment deploy the application?

No. It registers/represents a deployment target and supports deployment
tracking and checks. A deployment job/task must perform the actual
deployment.

## Q7. Does pushing an image to ACR automatically update AKS?

No. A deployment process must update the Kubernetes workload to use the
new image.

## Q8. What is the role of a Kubernetes Service?

It provides a stable network endpoint and routes traffic to Pods
selected by its selector.

## Q9. Can Blue and Green exist in the same namespace?

Yes. They can be separate Deployments with different labels in the same
namespace. Separate namespaces or clusters are also possible if stronger
isolation is needed.

## Q10. Does Canary require a separate Azure DevOps Environment?

No. Canary can be implemented as separate stable/canary Kubernetes
workloads in the same target environment. Traffic routing must also be
configured.

## Q11. Does a 10% Canary Pod count guarantee exactly 10% of HTTP requests?

No. Pod counts and request-level weights are different. Exact
request-level percentages require a traffic router/service mesh that
supports weighted routing.

## Q12. What happens if a new Rolling Update Pod fails its readiness probe?

It is not considered ready to receive Service traffic. The rollout may
pause or fail to progress depending on the Deployment's progress
settings and timeout.

## Q13. Why is backward compatibility important?

During rolling, Blue-Green, and Canary releases, old and new application
versions can coexist. They must safely work with the same database,
APIs, messages, and other shared dependencies.

## Q14. What is the difference between rollback and roll forward?

Rollback restores a previous known-good version. Roll forward deploys a
newer corrected version.

## Q15. What is the purpose of an approval in CD?

It adds a human or policy-controlled gate before a deployment proceeds
to a protected environment.

## Q16. What is the difference between ACR and AKS?

ACR stores container images. AKS runs and orchestrates containers using
Kubernetes.

## Q17. What is the difference between a Pod and a Deployment?

A Pod runs the application container(s). A Deployment manages the
desired number of Pods and handles rollout/rollback behavior for the
workload.

## Q18. Can a Kubernetes Service itself perform a Blue-Green switch?

A Service can route traffic to Pods selected by labels. Updating its
selector can switch traffic between Blue and Green Pods, provided the
labels and endpoints are configured correctly.

## Q19. Why are readiness probes important during Rolling Update?

They prevent a Pod from being considered ready for traffic before the
application is actually ready. This helps Kubernetes perform safer
rollouts.

## Q20. Which deployment strategy would you choose for a normal .NET Web API?

Rolling Update is a common starting point when old and new versions are
compatible. Blue-Green or Canary may be used when release risk, traffic
control, or rollback requirements justify their additional complexity.

------------------------------------------------------------------------

# 20. Scenario-Based Interview Questions

### Scenario 1

You have 3 replicas. You want Kubernetes to create at most one extra Pod
and keep all 3 desired Pods available during rollout.

**Answer:**

``` yaml
maxSurge: 1
maxUnavailable: 0
```

### Scenario 2

Your application is used only internally and can be unavailable during a
planned maintenance window.

**Answer:** Recreate can be suitable.

### Scenario 3

You want to deploy a complete new version, test it separately, and then
switch all customer traffic.

**Answer:** Blue-Green.

### Scenario 4

You want to expose a new version to only a small portion of production
traffic first.

**Answer:** Canary.

### Scenario 5

Your new version works, but its database migration breaks the old
version.

**Answer:** The release is not safely backward compatible. Use an
expand-and-contract migration approach and ensure both versions can
coexist before rollout.

### Scenario 6

The pipeline successfully pushes a new image to ACR, but AKS is still
running the old version.

**Answer:** Pushing to ACR does not update the Kubernetes Deployment.
The pipeline must update the Deployment image or apply the appropriate
manifest/Helm release.

### Scenario 7

A Kubernetes Deployment has 3 replicas and `maxUnavailable: 1`. How many
desired Pods must remain available during the rollout?

**Answer:** At least 2, assuming the rollout can progress and other
health/capacity conditions are satisfied.

### Scenario 8

You created an Azure DevOps Environment named `Prod`, selected an
existing AKS cluster and namespace, but no application changed.

**Answer:** Environment registration alone does not deploy an
application. A deployment job/task must apply the application manifest
or Helm release.

------------------------------------------------------------------------

# 21. Final Revision --- One-Minute Summary

  -----------------------------------------------------------------------
  Term                                Remember this
  ----------------------------------- -----------------------------------
  CI                                  Build and test code

  CD                                  Release/deploy the tested
                                      application

  ACR                                 Stores Docker images

  AKS                                 Runs containers using Kubernetes

  Azure DevOps Environment            Represents/tracks a deployment
                                      target and provides checks

  Namespace                           Logical separation inside
                                      Kubernetes cluster

  Service Connection                  Authentication/authorization
                                      connection for pipeline access

  Recreate                            Stop old Pods, then start new Pods

  Rolling                             Gradually replace old Pods

  maxSurge                            Maximum extra Pods allowed

  maxUnavailable                      Maximum desired Pods allowed to be
                                      unavailable

  Blue-Green                          Deploy full new version separately,
                                      then switch traffic

  Canary                              Send a small portion of traffic to
                                      new version first

  A/B Testing                         Compare variants using
                                      business/user metrics

  Readiness Probe                     Is the Pod ready for traffic?

  Liveness Probe                      Should the container be restarted?

  Rollback                            Return to a previous version

  Roll Forward                        Deploy a newer corrected version

  Approval                            Permission/check before a protected
                                      deployment proceeds
  -----------------------------------------------------------------------

## The key mental model

``` text
Git Push
   |
   v
Azure DevOps CI
   |
   +--> TEST
   |
   +--> BUILD
   |
   +--> Push Docker image to ACR
                 |
                 v
          Azure DevOps CD
                 |
                 v
          Connect to AKS
                 |
                 v
        Apply Kubernetes manifests
                 |
                 v
        Kubernetes updates Pods
                 |
                 v
          Application runs
```

**Remember:** ACR stores the image, AKS runs the application, Kubernetes
controls the workload and traffic, and Azure DevOps orchestrates the
build/deployment workflow and its approvals.
