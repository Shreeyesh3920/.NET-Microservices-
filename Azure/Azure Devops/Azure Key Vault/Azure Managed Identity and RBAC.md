# Azure Managed Identity and RBAC

## 1. Managed Identity

### Definition (English)

**Managed Identity is an identity provided and managed by Microsoft
Entra ID for an Azure resource. It allows that resource to authenticate
to other Azure services without the application having to store or
manage credentials such as client secrets.**

In simple terms, an Azure resource gets its own identity. It can use
that identity to request an access token and authenticate to another
Azure service.

### Example

Suppose an application is hosted in **Azure App Service** and needs to
read a database password stored in **Azure Key Vault**.

Without Managed Identity, the application may need credentials such as a
client ID and client secret to authenticate. The application would then
need to store and protect that client secret.

With Managed Identity:

1.  Enable Managed Identity on the Azure App Service.
2.  Azure provides an identity for that App Service through Microsoft
    Entra ID.
3.  The application uses that identity to request an access token.
4.  The application presents the token when accessing Azure Key Vault.
5.  Key Vault identifies which identity is making the request.

The application does not need to store a client secret for this
authentication.

### Hinglish explanation

Maan le tera ek application Azure App Service par running hai. Usko
Azure Key Vault se database password read karna hai.

Normally application ko Azure ke saamne apni identity prove karne ke
liye credentials chahiye hote hain, jaise client ID aur client secret.
Client secret ko securely store aur maintain karna bhi application ki
responsibility ban jaati hai.

Managed Identity enable karne par Azure us App Service ko ek identity
provide karta hai. Ab application us identity ka use karke access token
le sakti hai aur Key Vault ke saamne authenticate kar sakti hai.

**Important:** Managed Identity sirf identity aur authentication provide
karti hai. Iska matlab ye nahi ki application ko automatically Key Vault
access mil gaya.

### Types of Managed Identity

#### System-assigned Managed Identity

-   Created directly for an Azure resource, such as an App Service or
    Virtual Machine.
-   Its lifecycle is tied to that resource.
-   If the Azure resource is deleted, its system-assigned identity is
    also deleted.

**Example:** Enable system-assigned Managed Identity on `my-web-app`.
Azure creates an identity for that App Service.

#### User-assigned Managed Identity

-   Created as a separate Azure resource.
-   Can be assigned to multiple Azure resources.
-   Its lifecycle is independent of the resources using it.

**Example:** Create one user-assigned identity named
`shared-app-identity` and assign it to two App Services.

------------------------------------------------------------------------

## 2. RBAC (Role-Based Access Control)

### Definition (English)

**RBAC is an authorization system that controls what actions an identity
is allowed to perform on a resource, based on the role assigned to that
identity at a particular scope.**

A role assignment connects: - A security principal (for example, a user,
group, service principal, or managed identity) - A role (the permissions
it receives) - A scope (where those permissions apply)

### Example

Suppose an Azure App Service has a Managed Identity and needs to read a
secret from Azure Key Vault.

Enabling Managed Identity only gives the App Service an identity. It
does not automatically grant permission to read secrets.

To allow it to read secrets:

1.  Open the Key Vault.
2.  Go to **Access control (IAM)**.
3.  Add a role assignment.
4.  Select the App Service's Managed Identity as the member.
5.  Assign the **Key Vault Secrets User** role.
6.  Set the scope to the Key Vault.

Now that identity is allowed to read secret values from that Key Vault.

If the identity has no suitable permission, Key Vault denies the request
even if authentication succeeds.

### Hinglish explanation

RBAC ka kaam decide karna hai ki kisi identity ko kisi Azure resource
par kya karne ki permission hai.

Maan le App Service ki Managed Identity successfully authenticate ho
gayi. Ab woh Key Vault ke paas request bhejti hai.

Key Vault check karega:

-   Ye request kis identity se aayi hai?
-   Kya is identity ko secret read karne ki permission di gayi hai?

Agar us identity ko `Key Vault Secrets User` role diya hai, toh woh
secret values read kar sakti hai.

Agar required role assign nahi kiya hai, toh access deny ho jayega.

**Important:** Authentication ka matlab hai "Tum kaun ho?" Authorization
ka matlab hai "Tumhe kya karne ki permission hai?" RBAC authorization ko
control karta hai.

### Common Azure RBAC roles

  -----------------------------------------------------------------------
  Role                                General permission
  ----------------------------------- -----------------------------------
  Reader                              View resources; cannot make changes

  Contributor                         Create and manage resources, but
                                      cannot assign Azure RBAC roles

  Owner                               Full resource management access,
                                      including assigning Azure RBAC
                                      roles

  Key Vault Secrets User              Read secret contents when the vault
                                      uses the Azure RBAC permission
                                      model

  Key Vault Administrator             Broad Key Vault data-plane
                                      permissions, including managing
                                      keys, secrets, and certificates
  -----------------------------------------------------------------------

Always choose the least-privileged role that provides the required
access.

### What is Scope in RBAC?

Scope defines **where** the assigned permissions apply.

Common scopes: - Management Group - Subscription - Resource Group -
Individual Resource

**Example:** If `Key Vault Secrets User` is assigned at the scope of one
Key Vault, the identity receives that role's permissions on that vault,
not automatically on every Key Vault in the subscription.

------------------------------------------------------------------------

## 3. Managed Identity and RBAC Together

Managed Identity and RBAC solve two different parts of resource access.

-   **Managed Identity:** Provides an identity that an Azure resource
    can use to authenticate.
-   **RBAC:** Defines what that identity is allowed to do.

### Complete example: App Service reading a Key Vault secret

``` text
Azure App Service
       |
       | Managed Identity enabled
       v
Microsoft Entra ID
       |
       | Issues an access token
       v
Azure App Service presents the token
       |
       v
Azure Key Vault
       |
       | 1. Authentication: Which identity is this?
       | 2. Authorization: Does it have permission to read secrets?
       |
       v
Secret value returned if access is allowed
```

### Steps

1.  Enable Managed Identity on the Azure App Service.
2.  Open the Azure Key Vault.
3.  Assign the `Key Vault Secrets User` RBAC role to the App Service's
    Managed Identity.
4.  In the application, use an Azure authentication library such as
    `DefaultAzureCredential` to obtain a token.
5.  Use that token to access Key Vault.
6.  Key Vault authenticates the identity and checks its RBAC
    permissions.
7.  If the identity has the required permission, Key Vault returns the
    secret.

**Note:** The Key Vault must use the Azure role-based access control
permission model for Azure RBAC role assignments to control Key Vault
data access.

------------------------------------------------------------------------

## 4. Service Connection vs Managed Identity

They are related because both can provide an identity/authentication
path to Azure, but they are used in different contexts.

  -----------------------------------------------------------------------
  Azure DevOps Service Connection     Managed Identity
  ----------------------------------- -----------------------------------
  Used by Azure DevOps pipelines to   Used by supported Azure
  connect to Azure services           resources/workloads to authenticate
                                      to Azure services

  Can use a service principal with a  Azure manages the identity and its
  secret/certificate or workload      credentials
  identity federation, depending on   
  configuration                       

  Commonly used during CI/CD tasks,   Commonly used by a running
  such as deploying to Azure or       application, such as an App Service
  accessing Azure resources           reading from Key Vault
  -----------------------------------------------------------------------

### Example

-   **Pipeline:** Azure DevOps uses an Azure Resource Manager service
    connection to authenticate and deploy an application to Azure.
-   **Running application:** After deployment, the application uses its
    Managed Identity to access Key Vault at runtime.

The service connection and the application's Managed Identity are
separate identities/configurations. Giving permissions to one does not
automatically give permissions to the other.

------------------------------------------------------------------------

## 5. Authentication vs Authorization

  -----------------------------------------------------------------------
  Concept                 Question it answers     Example
  ----------------------- ----------------------- -----------------------
  Authentication          Who are you?            Key Vault verifies the
                                                  access token and
                                                  identifies the Managed
                                                  Identity

  Authorization           What are you allowed to RBAC checks whether
                          do?                     that identity can read
                                                  secrets
  -----------------------------------------------------------------------

### Remember

-   **Identity:** Who or what is making the request?
-   **Managed Identity:** An Azure-managed identity for an Azure
    resource.
-   **Authentication:** Verifies the identity.
-   **RBAC:** Assigns permissions through roles at a scope.
-   **Authorization:** Checks whether the identity is allowed to perform
    the requested action.

**One-line summary:** Managed Identity helps an Azure resource prove its
identity; RBAC decides what that identity can access or do.
