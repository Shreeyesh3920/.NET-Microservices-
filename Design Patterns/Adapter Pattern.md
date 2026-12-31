# Adapter Design Pattern in C#

## 1. What is Adapter Design Pattern?

**Definition:**

Adapter Pattern is a Structural Design Pattern that allows two incompatible interfaces to work together. It acts as a bridge between an existing class and the interface expected by the client.

**In simple words:**

Adapter Pattern converts the interface of an existing class into another interface that the client expects, without modifying the existing class.

### Real-World Example

Imagine you have an old USB-A charger, but your mobile phone supports USB-C.

- Your charger has a USB-A connector.
- Your phone expects a USB-C connector.
- Both are incompatible directly.
- You use a USB adapter to connect them.

Here, the adapter converts the connection so both devices can communicate.

Similarly, in software development, an Adapter converts one interface into another expected interface.

---

## 2. Why do we need Adapter Pattern?

We use Adapter Pattern when:

1. We want to integrate third-party libraries with our existing application.
2. We need to work with legacy code without modifying it.
3. Two classes have incompatible interfaces.
4. We want to reuse existing functionality without changing its implementation.
5. We want to maintain compatibility between different systems.

**Example:**

Suppose our application expects a `SendEmail()` method, but a third-party email library provides a `Send()` method.

Instead of modifying the third-party library or our existing application, we create an Adapter class that connects both interfaces.

---

## 3. Important Components of Adapter Pattern

Adapter Pattern generally contains four components:

| Component | Description |
|---|---|
| Target | Interface expected by the client. |
| Adaptee | Existing class whose interface is incompatible. |
| Adapter | Class that converts the Adaptee interface into the Target interface. |
| Client | Application or class that uses the Target interface. |

### Understanding the components

- **Target:** What our application expects.
- **Adaptee:** What we already have.
- **Adapter:** Converts the existing functionality into the expected interface.
- **Client:** Uses the Adapter through the Target interface.

---

## 4. Adapter Pattern Implementation in C#

### Scenario: Third-Party Payment Integration

Imagine we are developing an e-commerce application.

Our application already uses an `IPaymentService` interface, but a third-party payment SDK provides a different method name.

### Step 1: Create Target Interface

```csharp
public interface IPaymentService
{
    void MakePayment(decimal amount);
}
```

Our application expects every payment service to implement `MakePayment()`.

### Step 2: Existing Third-Party Class (Adaptee)

```csharp
public class RazorpayGateway
{
    public void Pay(decimal amount)
    {
        Console.WriteLine(
            $"Payment of {amount} processed using Razorpay"
        );
    }
}
```

Here, Razorpay provides a `Pay()` method instead of `MakePayment()`.

We cannot directly use this class through our existing `IPaymentService` interface.

### Step 3: Create Adapter Class

```csharp
public class RazorpayAdapter : IPaymentService
{
    private readonly RazorpayGateway _razorpay;

    public RazorpayAdapter(RazorpayGateway razorpay)
    {
        _razorpay = razorpay;
    }

    public void MakePayment(decimal amount)
    {
        _razorpay.Pay(amount);
    }
}
```

**Explanation:**

- `RazorpayAdapter` implements our expected `IPaymentService` interface.
- It contains an instance of `RazorpayGateway`.
- When the client calls `MakePayment()`, the adapter internally calls Razorpay's `Pay()` method.
- Thus, both incompatible interfaces can work together.

### Step 4: Client Code

```csharp
class Program
{
    static void Main()
    {
        IPaymentService paymentService =
            new RazorpayAdapter(new RazorpayGateway());

        paymentService.MakePayment(5000);
    }
}
```

**Output:**

```text
Payment of 5000 processed using Razorpay
```

### Execution Flow

```text
Client
  |
  | Calls MakePayment(5000)
  |
  v
IPaymentService (Target Interface)
  |
  v
RazorpayAdapter (Adapter)
  |
  | Calls Pay(5000)
  |
  v
RazorpayGateway (Adaptee)
  |
  v
Payment Processed
```

---

## 5. Can we integrate multiple payment providers?

Yes!

Suppose tomorrow we want to integrate Stripe along with Razorpay.

Stripe provides a different method called `ProcessPayment()`.

```csharp
public class StripeGateway
{
    public void ProcessPayment(decimal amount)
    {
        Console.WriteLine(
            $"Payment of {amount} processed using Stripe"
        );
    }
}
```

We can create another Adapter:

```csharp
public class StripeAdapter : IPaymentService
{
    private readonly StripeGateway _stripe;

    public StripeAdapter(StripeGateway stripe)
    {
        _stripe = stripe;
    }

    public void MakePayment(decimal amount)
    {
        _stripe.ProcessPayment(amount);
    }
}
```

Now both payment providers follow the same interface.

```csharp
IPaymentService razorpay =
    new RazorpayAdapter(new RazorpayGateway());

IPaymentService stripe =
    new StripeAdapter(new StripeGateway());

razorpay.MakePayment(5000);

stripe.MakePayment(2000);
```

**Output:**

```text
Payment of 5000 processed using Razorpay
Payment of 2000 processed using Stripe
```

The client can use different payment providers without knowing their internal implementation.

---

## 6. Adapter Pattern uses Composition or Inheritance?

Adapter Pattern can be implemented using two approaches:

### A. Object Adapter (Composition)

In this approach, the Adapter contains an instance of the existing class.

```csharp
public class RazorpayAdapter : IPaymentService
{
    private readonly RazorpayGateway _razorpay;

    public RazorpayAdapter(RazorpayGateway razorpay)
    {
        _razorpay = razorpay;
    }

    public void MakePayment(decimal amount)
    {
        _razorpay.Pay(amount);
    }
}
```

**Relationship:** Adapter HAS-A RazorpayGateway.

**Advantages:**
- Loose coupling.
- Existing class does not need to be modified.
- Easier to replace the underlying implementation.
- Commonly preferred in C#.

### B. Class Adapter (Inheritance)

In this approach, the Adapter inherits from the existing class and implements the Target interface.

```csharp
public class RazorpayAdapter
    : RazorpayGateway, IPaymentService
{
    public void MakePayment(decimal amount)
    {
        Pay(amount);
    }
}
```

**Relationship:** Adapter IS-A RazorpayGateway.

**Note:** C# does not support multiple class inheritance. However, a class can inherit one class and implement multiple interfaces.

**Interview Point:** Object Adapter uses Composition, whereas Class Adapter uses Inheritance. Object Adapter is commonly preferred because it provides greater flexibility.

---

## 7. Adapter Pattern and SOLID Principles

Adapter Pattern is particularly useful with the following principles:

### Open/Closed Principle (OCP)

**Definition:** Software entities should be open for extension but closed for modification.

**Explanation:**

We can introduce a new payment provider by creating another Adapter without modifying the existing payment business logic.

### Dependency Inversion Principle (DIP)

**Definition:** High-level modules should depend on abstractions rather than concrete implementations.

**Explanation:**

Our application depends on `IPaymentService`, rather than directly depending on `RazorpayGateway` or `StripeGateway`.

### Single Responsibility Principle (SRP)

**Definition:** A class should have only one reason to change.

**Explanation:**

The Adapter is responsible for translating the interface, while the actual payment provider handles payment processing.

---

## 8. Advantages of Adapter Pattern

1. Allows incompatible interfaces to work together.
2. Promotes code reusability.
3. Helps integrate third-party libraries.
4. Avoids modifying existing or legacy code.
5. Reduces dependency on concrete implementations when used with abstractions.
6. Makes it easier to switch between different service providers.

## 9. Disadvantages of Adapter Pattern

1. Introduces additional classes into the application.
2. Can increase code complexity for simple scenarios.
3. Debugging can become slightly difficult because of the additional abstraction layer.
4. Poorly designed adapters can introduce unnecessary dependencies.

---

## 10. Adapter vs Decorator vs Facade

| Feature | Adapter | Decorator | Facade |
|---|---|---|---|
| Purpose | Makes incompatible interfaces compatible. | Adds additional functionality. | Simplifies a complex subsystem. |
| Main Focus | Interface conversion. | Behaviour enhancement. | Simplified interface. |
| Example | Payment gateway integration. | Adding logging to a service. | One service to access multiple subsystems. |

### Easy way to remember

- **Adapter:** Makes things compatible.
- **Decorator:** Adds extra functionality.
- **Facade:** Makes complex things easier to use.

---

# Interview Questions and Answers

### Q1. What is Adapter Design Pattern?

**Answer:**

Adapter Pattern is a Structural Design Pattern that allows incompatible interfaces to work together. It converts the interface of an existing class into an interface expected by the client without modifying the existing class.

### Q2. When should we use Adapter Pattern?

**Answer:**

We should use Adapter Pattern when integrating third-party libraries, working with legacy systems, or connecting two classes that have incompatible interfaces.

### Q3. What are the main components of Adapter Pattern?

**Answer:**

The main components are:

1. Target: Interface expected by the client.
2. Adaptee: Existing incompatible class.
3. Adapter: Converts the Adaptee interface into the Target interface.
4. Client: Uses the Target interface.

### Q4. What is the difference between Object Adapter and Class Adapter?

**Answer:**

Object Adapter uses Composition, where the Adapter contains an instance of the Adaptee class.

Class Adapter uses Inheritance, where the Adapter inherits from the Adaptee class.

Object Adapter is generally preferred in C# because it provides more flexibility.

### Q5. Does Adapter Pattern modify the existing class?

**Answer:**

No. Adapter Pattern generally allows us to reuse an existing class without modifying its implementation. The Adapter provides a compatible interface for the client.

### Q6. Is Adapter Pattern a Structural Design Pattern?

**Answer:**

Yes. Adapter Pattern is a Structural Design Pattern because it focuses on how different classes and objects are connected to work together.

### Q7. What is the difference between Adapter and Decorator?

**Answer:**

Adapter changes the interface of an existing class to make it compatible with the client.

Decorator adds additional functionality to an existing object without changing its interface.

### Q8. Can we use Adapter Pattern with third-party APIs?

**Answer:**

Yes. Adapter Pattern is commonly used to integrate third-party APIs or SDKs with an application's existing interfaces.

For example, if our application expects `SendNotification()` but a third-party notification service provides `SendMessage()`, we can create an Adapter to connect both.

### Q9. Which OOP concept is used in Adapter Pattern?

**Answer:**

Adapter Pattern commonly uses Composition and Polymorphism.

- Composition: Adapter contains an instance of the Adaptee.
- Polymorphism: Client interacts with different Adapters through the same Target interface.

### Q10. Why is Composition preferred over Inheritance in Adapter Pattern?

**Answer:**

Composition provides loose coupling because the Adapter contains an instance of the Adaptee instead of inheriting its implementation.

It also makes it easier to replace the Adaptee implementation without changing the Adapter's inheritance hierarchy.

---

## 11. Quick Revision

| Topic | Remember |
|---|---|
| Design Pattern Type | Structural |
| Main Purpose | Interface compatibility |
| Target | Expected interface |
| Adaptee | Existing incompatible class |
| Adapter | Converts one interface into another |
| Client | Uses the Target interface |
| Common Implementation | Composition |
| OOP Concepts | Composition and Polymorphism |
| SOLID Principles | OCP and DIP |
| Real-world Example | USB Adapter |
| Software Example | Third-party Payment Gateway Integration |

**One-line Revision:**

Adapter Pattern = Converts an existing incompatible interface into the interface expected by the client without modifying the existing implementation.
