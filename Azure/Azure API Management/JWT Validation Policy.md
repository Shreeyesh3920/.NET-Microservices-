# Azure API Management (APIM) – JWT Validation Policy

## 1. What is JWT Validation in APIM?

Azure API Management (APIM) provides a policy called **Validate JWT (`validate-jwt`)**.

It checks the JWT token received from the client before forwarding the request to the backend service.

In simple words:

- Client sends an API request with a JWT token.
- APIM checks the token.
- If the token is missing or invalid, APIM returns `401 Unauthorized`.
- If the token passes validation, APIM forwards the request to Product Service.

**Hinglish:** APIM ek security gate ki tarah kaam karta hai. Backend tak request bhejne se pehle APIM token check karta hai.

## 2. Our Project Architecture

Our eCommerce project uses this architecture:

```text
Client / Postman
       |
       | HTTP Request + JWT
       v
Azure API Management
       |
       | Validate JWT Policy
       |
       | Invalid / Missing Token
       |          |
       |          v
       |     401 Unauthorized
       |
       | Valid Token
       v
Product Service API
       |
       v
MySQL Database
```

APIM validates the incoming JWT before forwarding the request directly to Product Service.

## 3. Step 1 – Configure Product Service API in APIM

We expose our Product Service endpoints through APIM.

For example, our Product Service has this endpoint:

```http
GET /api/products/{productId:guid}
```

We created a new operation in APIM.

| Field | Value |
|---|---|
| Display name | Get Product By ID |
| Name | get-product-by-id |
| Method | GET |
| URL template | /products/{productId} |

Template parameter:

| Name | Type | Required |
|---|---|---|
| productId | string | Yes |

APIM forwards the request to the configured Product Service backend.

**Important:** The APIM URL template and backend URL mapping must match the actual Product Service route.

## 4. Step 2 – Add the Validate JWT Policy

We opened:

```text
Azure Portal
    → API Management
    → APIs
    → Products API
    → Inbound processing
    → Code editor
```

We added the `validate-jwt` policy inside the `<inbound>` section.

### Complete XML policy

```xml
<policies>
    <inbound>
        <base />

        <validate-jwt
            header-name="Authorization"
            failed-validation-httpcode="401"
            failed-validation-error-message="User is not authorized"
            require-scheme="Bearer"
            require-expiration-time="true"
            require-signed-tokens="true"
            clock-skew="0">

            <issuer-signing-keys>
                <key>{{jwt-signing-key}}</key>
            </issuer-signing-keys>

            <audiences>
                <audience>ECommerceAPI</audience>
            </audiences>

            <issuers>
                <issuer>ECommerceAuth</issuer>
            </issuers>

        </validate-jwt>
    </inbound>

    <backend>
        <base />
    </backend>

    <outbound>
        <base />
    </outbound>

    <on-error>
        <base />
    </on-error>
</policies>
```

### Understanding the important XML properties

| Property | Meaning |
|---|---|
| header-name | APIM reads the token from the Authorization header. |
| failed-validation-httpcode | Returns HTTP 401 if validation fails. |
| failed-validation-error-message | Custom error message. |
| require-scheme | Requires the Bearer scheme. |
| require-expiration-time | Requires an expiry (`exp`) claim. |
| require-signed-tokens | Requires a signed JWT. |
| clock-skew | Allowed clock difference in seconds. |
| issuer-signing-keys | Contains the key used to verify the JWT signature. |
| audiences | Checks the token's audience (`aud`). |
| issuers | Checks who issued the token (`iss`). |

### Why did we use these values?

Our .NET JWT configuration contains:

```json
{
  "Jwt": {
    "Issuer": "ECommerceAuth",
    "Audience": "ECommerceAPI"
  }
}
```

Therefore, we configured the same issuer and audience in APIM.

**Hinglish:** Issuer aur Audience APIM mein wahi hone chahiye jo login ke time generate hone wale JWT token mein hain.

## 5. Step 3 – Why did we use Azure Key Vault?

We don't want to directly expose sensitive signing secrets inside our application configuration or APIM policy.

We use Azure Key Vault to store sensitive values securely.

Our Key Vault:

```text
products-pipeline
```

The JWT signing secret is stored as a secret in this vault.

APIM needs access to this secret to use it for JWT signature validation.

## 6. Step 4 – Enable Managed Identity in APIM

To allow APIM to access Key Vault, we enabled its **System-assigned Managed Identity**.

Steps:

1. Open the APIM resource in Azure Portal.
2. Go to Managed identities.
3. Open System assigned.
4. Change Status to On.
5. Save.

### What is Managed Identity?

Managed Identity allows an Azure resource to access another Azure resource without storing usernames, passwords or client secrets in code.

In our case:

```text
APIM
  |
  | System-assigned Managed Identity
  v
Azure Key Vault
  |
  v
JWT Signing Secret
```

We then granted APIM's managed identity permission to read secrets from Key Vault.

For Azure RBAC, we assigned:

```text
Key Vault Secrets User
```

This role allows APIM to retrieve secrets from the vault.

## 7. Step 5 – Create a Named Value in APIM

Now APIM can access Key Vault, but we also need a way to reference the secret inside our policy.

For that, we use **Named Values**.

Steps:

1. Open APIM.
2. Go to Named values.
3. Click + Add.
4. Enter the following details:

| Field | Value |
|---|---|
| Name identifier | jwt-signing-key |
| Display name | jwt-signing-key |
| Type | Key vault |
| Key Vault secret | Select our JWT signing secret |
| Client identity | System-assigned Managed Identity |

5. Click Create.

### What is a Named Value?

A Named Value is a reusable value that we can reference inside APIM policies.

Instead of writing the actual secret inside XML, we reference it using its name.

For example:

```xml
<issuer-signing-keys>
    <key>{{jwt-signing-key}}</key>
</issuer-signing-keys>
```

Here:

- `jwt-signing-key` is our APIM Named Value.
- APIM resolves the Named Value using the secret configured in Key Vault.
- The actual secret is not written directly inside the XML policy.

**Hinglish:** Simple words mein, XML mein hum actual secret nahi likhte. Hum uska Named Value reference use karte hain, aur APIM Key Vault se secret retrieve karta hai.

### Complete Secret Flow

```text
Azure Key Vault
      |
      | Stores JWT signing secret
      v
APIM Managed Identity
      |
      | Gets permission to read secrets
      v
APIM Named Value
      |
      | jwt-signing-key
      v
JWT Validation Policy
      |
      | {{jwt-signing-key}}
      v
JWT Signature Validation
```

## 8. Step 6 – Test JWT Validation

We tested our API directly from the APIM Test tab.

### Test 1: Without JWT Token

We selected:

```http
GET /products/{productId}
```

We did not provide an Authorization header.

Response:

```http
HTTP/1.1 401 Unauthorized
```

Response body:

```json
{
    "statusCode": 401,
    "message": "User is not authorized"
}
```

This demonstrated that APIM was rejecting the request when the required token was missing.

### Test 2: With JWT Token

Next, we generated a JWT using our Login API.

We added the following header in APIM Test:

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

Then we sent the request again.

Expected result: If the token is valid and its signature and claims pass validation, APIM should forward the request to Product Service.

## 9. Does Product Service Also Need RequireAuthorization()?

No, not if APIM is the only layer enforcing authentication.

For example, our Minimal API endpoint can be:

```csharp
endpoints.MapGet(
    "/api/products/{productId:guid}",
    async (Guid productId,
           CancellationToken cancellationToken,
           IProductService productService) =>
    {
        var product = await productService.GetProductByIdAsync(productId);

        if (product is null)
            return Results.NotFound();

        return Results.Ok(product);
    });
```

We don't have to add:

```csharp
.RequireAuthorization();
```

if we want APIM alone to enforce authentication.

However, in a real application, backend authorization should also be enabled where necessary. Otherwise, someone who can directly access Product Service may bypass APIM.

## 10. Authentication at Different Levels

| Configuration | What happens? |
|---|---|
| APIM Validate JWT only | APIM validates the token. |
| Backend RequireAuthorization only | ASP.NET Core validates the token. |
| Both | Both APIM and backend validate the token. |
| Neither | No JWT authentication is enforced by these two layers. |

## 11. Important Note About HS256

Our existing .NET JWT uses:

```text
HS256
```

Before considering the integration complete, verify that the signing algorithm is supported by APIM's `validate-jwt` policy.

Adding the signing key to the Named Value does not automatically guarantee that APIM can validate the token.

## 12. Quick Revision – What Did We Achieve?

1. Exposed Product Service endpoints through APIM.
2. Created a Get Product By ID operation in APIM.
3. Added a Validate JWT policy in the inbound section.
4. Configured the Authorization header and Bearer scheme.
5. Configured the expected Issuer and Audience.
6. Enabled System-assigned Managed Identity in APIM.
7. Granted APIM permission to access Key Vault secrets.
8. Created an APIM Named Value called `jwt-signing-key`.
9. Referenced that Named Value inside the XML policy.
10. Tested the endpoint without a token and received `401 Unauthorized`.

**Final takeaway:**

Azure API Management acts as a security gateway in front of our Product Service. It can validate incoming JWT tokens before forwarding requests to the backend. Azure Key Vault stores the sensitive signing secret, Managed Identity allows APIM to access it, and Named Values make the secret reusable inside APIM policies.

### Microsoft Documentation

- [Validate JWT Policy](https://learn.microsoft.com/en-us/azure/api-management/validate-jwt-policy)
- [Named Values in APIM](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-properties)
- [Managed Identity in APIM](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-use-managed-service-identity)
