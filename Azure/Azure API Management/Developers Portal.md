Bhai, ye dono concepts APIM mein connected hain. Pehle Developer Portal samajhte hain, phir Product aur Subscription ko ek practical example se connect karte hain.

# **1. What is Developer Portal?**

### **Definition (English)**

**The Developer Portal is a customizable website provided by Azure API Management where API consumers can discover APIs, read documentation, test API operations, request access, and subscribe to API products.**

### **Hinglish explanation**

Maan le tune ek company mein 5 APIs develop ki hain. Ab company chahti hai ki external developers bhi in APIs ko use kar sakein.

Ab har developer ko individually API URLs, request parameters, headers aur request body explain karega kya?

Iske liye APIM Developer Portal provide karta hai.

Ye ek website hoti hai jahan developers:

- Available APIs dekh sakte hain.
- API documentation padh sakte hain.
- API endpoints aur request/response formats samajh sakte hain.
- API ko directly test kar sakte hain.
- Products ko subscribe kar sakte hain.
- Subscription keys obtain kar sakte hain.

Microsoft documentation:&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **Example: E-commerce company**

Suppose teri company ye APIs provide karti hai:

| API         | Operations                      |
| ----------- | ------------------------------- |
| Product API | GET products, GET product by ID |
| Order API   | GET orders, POST order          |
| User API    | GET user, UPDATE user           |

Company ek Developer Portal publish karti hai.

[Gambaran umum portal pengembang di Azure API Management - Azure API Management | Microsoft Learn](https://images.openai.com/static-rsc-4/vFaKGLnbfEo9DC8VY7xZI5zdX6Nwogqb_yfi93zaoUueDUpyYjE-JYzoNjy_VzEvxIonJB27XMdk8IB5dYGCsy_glypjUuqvY3sM1K-wQIC1yQ59OJVxhRQyG09M1GtnkTdWauIyLjeycKQGeVDq7wdODMXwKf7LWgToT7BMI-A?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/id-id/azure/api-management/developer-portal-overview?utm_source=chatgpt.com)

Suppose ek external developer portal open karta hai.

Usko Product API dikhti hai.

Woh `GET /products` select karta hai, documentation padhta hai aur Try It functionality se API test karta hai.

Matlab Developer Portal ek centralized website hai jahan API consumers ko APIs use karne ke liye required information aur tools milte hain.

## **2. Developer Portal ka actual use kya hai?**

Let's say tu ek third-party developer hai jo company ki Product API consume karna chahta hai.

Tera workflow:

1. **Open Developer Portal**

   Company ka Developer Portal open karega.
2. **Explore APIs**

   Available APIs aur unki documentation dekhega.
3. **Understand API**

   Endpoints, HTTP methods, parameters aur response formats samjhega.
4. **Subscribe to a Product**

   Required APIs wale product ko subscribe karega.
5. **Get Subscription Key**

   Subscription ke through API key milegi, agar product subscription-protected hai.
6. **Call the API**

   Apni application se APIM Gateway ko request bhejega.

**One important point:** Developer Portal by default anonymous browsing allow kar sakta hai. Lekin subscriptions aur protected functionality ke liye user ko sign in karna pad sakta hai.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



# **3. What is a Product in Azure APIM?**

### **Definition (English)**

**A Product in Azure API Management is a package of one or more APIs that can be published and offered to API consumers.**

### **Hinglish explanation**

Maan le teri company ke paas 10 APIs hain.

Lekin har developer ko saari 10 APIs ki access dene ki zaroorat nahi.

Toh tu related APIs ko group karke ek Product bana sakta hai.

For example:

**Product: Basic E-commerce**

Published

**Included APIs**

- Product API
- User API

**Product: Premium E-commerce**

- Product API
- User API
- Order API
- Payment API

Ab company different developers ko different products offer kar sakti hai.

- Basic developers → Basic E-commerce product.
- Premium developers → Premium E-commerce product.

Is tarah company decide kar sakti hai ki kaunse developers ko kaunsi APIs available hongi.

**Important:** Product APIs ka package hai, individual API nahi. Product open bhi ho sakta hai ya protected bhi.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn



# **4. What is a Subscription in Azure APIM?**

### **Definition (English)**

**A Subscription in Azure API Management represents an API consumer's access to a product or API. It provides subscription keys that can be used to access subscription-protected APIs through the APIM Gateway.**

### **Hinglish explanation**

Ab maan le tune `Basic E-commerce` naam ka Product create kiya.

Ek developer ko ye product use karna hai.

Toh woh us product ko subscribe karega.

Subscription create hone par APIM usko do keys provide karta hai:

- Primary Key
- Secondary Key

Ye keys API requests ke saath bheji jaati hain.

For example:

```
GET https://my-apim.azure-api.net/products

Ocp-Apim-Subscription-Key: your-subscription-key
```

APIM subscription key check karta hai. Agar valid hai aur subscription active hai, toh subscription-based access check pass ho sakta hai.

**Important:** Subscription key ko JWT authentication ka replacement mat samajhna. Subscription key APIM subscription identify karti hai; JWT user/application identity aur claims validate karta hai.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1

# **5. Product vs Subscription — actual difference**

Ye sabse important difference hai:

| Product                                 | Subscription                                            |
| --------------------------------------- | ------------------------------------------------------- |
| Package of APIs                         | Access/subscription to a product or API                 |
| Created by API publisher                | Created by publisher or requested by API consumer       |
| Defines which APIs are offered together | Provides subscription keys for protected access         |
| Example: Basic E-commerce               | Example: Developer A's subscription to Basic E-commerce |

Simple analogy:

- **Product = Membership plan**
- **Subscription = Kisi developer ka us plan ka membership lena**
- **Subscription Key = Membership access ke liye diya gaya key**

# **6. Complete workflow — how everything connects**

Suppose teri company APIM use kar rahi hai.

1. **API Publisher creates APIs**

   Product API, Order API and User API APIM mein configure karta hai.
2. **Publisher creates a Product**

   `Basic E-commerce` product banata hai aur Product API aur User API usmein add karta hai.
3. **Product is published**

   Product Developer Portal mein available hota hai for eligible users/groups.
4. **Developer visits the Developer Portal**

   Documentation dekhta hai aur Basic E-commerce product select karta hai.
5. **Developer subscribes**

   Subscription request karta hai. Approval automatic ya admin approval required ho sakta hai.
6. **APIM creates subscription keys**

   Primary aur Secondary keys generate hoti hain.
7. **Developer calls API**

   Request APIM Gateway ko subscription key ke saath bhejta hai.
8. **Gateway validates and forwards**

   APIM subscription validate karta hai aur configured policies apply karke backend API ko request forward karta hai.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1

## **7. One more important concept: Subscription Scope**

APIM mein subscription different scopes par ho sakti hai:

| Scope    | Meaning                                                          |
| -------- | ---------------------------------------------------------------- |
| All APIs | Subscription can provide access to all APIs in the APIM instance |
| Product  | Subscription provides access to APIs in a particular product     |
| API      | Subscription provides access to a particular API                 |

For example, agar developer ne `Basic E-commerce` product subscribe kiya hai, toh us subscription ke through product mein included APIs access kar sakta hai, subject to other configured authorization policies.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn

## **8. Quick interview revision**

**Q: What is Developer Portal?**

A: A customizable website where API consumers discover APIs, read documentation, test operations and subscribe to API products.

**Q: What is a Product?**

A: A package of one or more APIs offered to API consumers.

**Q: What is a Subscription?**

A: A subscription represents a consumer's access to a product or API and provides subscription keys when subscription-key protection is used.

**Q: What is the difference between Product and Subscription?**

A: Product groups APIs together, whereas Subscription allows a consumer to obtain access to that product or API.

**Q: What are Primary and Secondary Subscription Keys?**

A: APIM provides two keys for a subscription. They allow key rotation by replacing one key while the other continues to be used.

**Q: Does subscribing to a Product automatically mean JWT authentication is completed?**

A: No. Subscription keys and JWT authentication are separate mechanisms. Both can be required by an API.

**Official Microsoft documentation:**

- [Developer Portal Overview](https://learn.microsoft.com/en-us/azure/api-management/developer-portal-overview?utm_source=chatgpt.com)
- [APIM Key Concepts – Products and Subscriptions](https://learn.microsoft.com/en-us/azure/api-management/api-management-key-concepts?utm_source=chatgpt.com)
- [Create and Manage Subscriptions](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-create-subscriptions?utm_source=chatgpt.com)

**Mera suggestion:** Ab ek baar Azure Portal mein APIM instance open karke `Products → Add` aur `Subscriptions` sections explore kar. Tab Product aur Subscription ka difference practically bhi clear ho jayega.
