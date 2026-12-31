# Factory Pattern and Abstract Factory Pattern

## 1. Factory Pattern

### What is Factory Pattern?

**Interview Definition:**

Factory Pattern is a creational design pattern that centralizes object creation. It allows us to create objects without exposing the object creation logic to the client.

**Simple Explanation (Hinglish):**

Maan le application mein Mobile aur Laptop products hain. Client ko decide karna hai ki kaunsa object chahiye, but object create karne ka logic Factory handle karegi.

**Factory Pattern: Mobile ya Laptop ka object create kar.**

### Implementation in C#

**Step 1: Create an interface**

```csharp
public interface IProduct
{
    void Display();
}
```

**Step 2: Create concrete classes**

```csharp
public class Mobile : IProduct
{
    public void Display()
    {
        Console.WriteLine("Mobile Product");
    }
}

public class Laptop : IProduct
{
    public void Display()
    {
        Console.WriteLine("Laptop Product");
    }
}
```

**Step 3: Create Factory**

```csharp
public class ProductFactory
{
    public IProduct CreateProduct(string type)
    {
        if (type == "Mobile")
            return new Mobile();

        if (type == "Laptop")
            return new Laptop();

        throw new Exception("Invalid product type");
    }
}
```

**Step 4: Use Factory**

```csharp
ProductFactory factory = new ProductFactory();

IProduct product = factory.CreateProduct("Mobile");

product.Display();
```

**Output:**

```text
Mobile Product
```

### Why should we use Factory Pattern?

- Centralizes object creation logic.
- Avoids repeating `new` object creation logic in multiple places.
- Keeps client code separate from concrete classes.
- Makes it easier to add new product types.

**Real-world example:**

In an e-commerce application, a ProductFactory can create Mobile, Laptop or Headphones objects based on the product type.

---

## 2. Abstract Factory Pattern

### What is Abstract Factory Pattern?

**Interview Definition:**

Abstract Factory Pattern provides an interface to create families of related objects without specifying their concrete classes.
Abstract Factory is a design pattern that creates a group of related objects using a common factory interface

**Simple Explanation (Hinglish):**

Maan le tere application mein Samsung aur Apple products hain.

Samsung has:
- Samsung Mobile
- Samsung Laptop

Apple has:
- Apple Mobile
- Apple Laptop

Pehle decide karna hai ki Samsung ya Apple ki factory use karni hai. Uske baad selected factory se Mobile ya Laptop create karna hai.

**Abstract Factory: Pehle Samsung ya Apple ki factory choose kar, phir us family ka Mobile ya Laptop create kar.**

### Abstract Factory mein 2 decisions hote hain:

1. **Pehle:** Kaunsi factory use karni hai? Samsung ya Apple?
2. **Uske baad:** Selected factory se kya banana hai? Mobile ya Laptop?

### Implementation in C#

**Step 1: Create a common product interface**

```csharp
public interface IProduct
{
    void Display();
}
```

**Step 2: Create concrete product classes**

```csharp
public class SamsungMobile : IProduct
{
    public void Display() => Console.WriteLine("Samsung Mobile");
}

public class AppleMobile : IProduct
{
    public void Display() => Console.WriteLine("Apple Mobile");
}

public class SamsungLaptop : IProduct
{
    public void Display() => Console.WriteLine("Samsung Laptop");
}

public class AppleLaptop : IProduct
{
    public void Display() => Console.WriteLine("Apple Laptop");
}
```

**Step 3: Create Abstract Factory interface**

```csharp
public interface IProductFactory
{
    IProduct CreateMobile();
    IProduct CreateLaptop();
}
```

This interface defines what every brand factory must create.

**Step 4: Create Samsung Factory**

```csharp
public class SamsungFactory : IProductFactory
{
    public IProduct CreateMobile()
    {
        return new SamsungMobile();
    }

    public IProduct CreateLaptop()
    {
        return new SamsungLaptop();
    }
}
```

**Step 5: Create Apple Factory**

```csharp
public class AppleFactory : IProductFactory
{
    public IProduct CreateMobile()
    {
        return new AppleMobile();
    }

    public IProduct CreateLaptop()
    {
        return new AppleLaptop();
    }
}
```

**Step 6: Use Abstract Factory**

```csharp
IProductFactory factory = new SamsungFactory();

IProduct mobile = factory.CreateMobile();
IProduct laptop = factory.CreateLaptop();

mobile.Display();
laptop.Display();
```

**Output:**

```text
Samsung Mobile
Samsung Laptop
```

If you want Apple products, just change the factory:

```csharp
IProductFactory factory = new AppleFactory();

IProduct mobile = factory.CreateMobile();
IProduct laptop = factory.CreateLaptop();
```

Now you get Apple Mobile and Apple Laptop.

### Why should we use Abstract Factory?

- Creates families of related objects.
- Ensures that related products belong to the same family.
- Makes it easy to switch between product families.
- Client code does not need to know the concrete product classes.

**Real-world example:**

An application that supports multiple cloud providers:

- AWS Factory → AWS Storage and AWS Message Queue.
- Azure Factory → Azure Storage and Azure Service Bus.

The application selects a provider factory, then creates the related services from that provider.

---

## 3. Actual Difference Between Factory and Abstract Factory

| Factory Pattern | Abstract Factory Pattern |
|---|---|
| Creates an object. | Creates families of related objects. |
| Decides which object to create. | First selects a factory, then creates objects from that family. |
| Example: Mobile or Laptop. | Example: Samsung or Apple factory, then Mobile or Laptop. |
| Usually one product creation method. | Provides multiple product creation methods. |

### Easy way to remember

**Factory Pattern:**

"Mobile ya Laptop ka object create kar."

**Abstract Factory Pattern:**

"Pehle Samsung ya Apple ki factory choose kar, phir us family ka Mobile ya Laptop create kar."

---

## 4. When should we use them?

**Use Factory Pattern when:**
- You have multiple types of objects.
- Object creation logic is repeated in different places.
- You want to centralize object creation.

Example: Creating different payment methods such as UPI, Credit Card and PayPal.

**Use Abstract Factory when:**
- You have multiple families of related objects.
- Objects from the same family should be used together.
- You want to switch between complete product families.

Example: Supporting AWS and Azure services in the same application.

---

## 5. Quick Interview Revision

**Q1. What is Factory Pattern?**

Factory Pattern centralizes object creation and hides the creation logic from the client.

**Q2. What is Abstract Factory Pattern?**

Abstract Factory provides an interface to create families of related objects without specifying their concrete classes.

**Q3. What is the main difference?**

Factory creates an object, whereas Abstract Factory creates families of related objects.

**Q4. Why use Abstract Factory instead of Factory?**

When we need multiple related objects that belong to the same family, Abstract Factory helps us create them together and switch between families easily.

**Q5. Is Abstract Factory a Factory of Factories?**

Yes, it is commonly described as a factory of factories because it provides an interface for creating different concrete factories, and those factories create related products.
