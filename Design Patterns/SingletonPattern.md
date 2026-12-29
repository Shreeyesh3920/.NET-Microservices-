# Singleton Design Pattern in C# — Basic and Thread-Safe (Lock)
## 1. What is Singleton Pattern?

**Definition:** Singleton is a creational design pattern that ensures a class has only one instance and provides a common access point to that instance.

**Hinglish:** Maan le application mein `Singleton` class ka ek hi object chahiye. Har baar `new Singleton()` karke naya object create nahi karna. Isliye constructor private rakhte hain aur object access karne ke liye ek public static method dete hain.
<img width="1046" height="345" alt="image" src="https://github.com/user-attachments/assets/c7f9dd66-94e9-4168-bab2-a94fbfb2263c" />

## 2. Basic Singleton in C#

```csharp
public class Singleton
{
    private static Singleton instance;

    private Singleton() { }

    public static Singleton GetInstance()
    {
        if (instance == null)
        {
            instance = new Singleton();
        }

        return instance;
    }
}
```

### Line-by-line explanation

**`public class Singleton`**

Hamari class. Is class ka sirf ek instance maintain karna hai.

**`private static Singleton instance;`**

- `private`: Is variable ko class ke bahar directly access nahi kar sakte.
- `static`: Variable class ka hai, kisi individual object ka nahi. Isliye ek shared reference rahega.
- `Singleton`: Variable ka type bhi `Singleton` class hi hai.
- `instance`: Is variable mein created object ka reference store hoga.

**`private Singleton() { }`**

Constructor private hai. Isliye class ke bahar ye allowed nahi hoga:

```csharp
Singleton obj = new Singleton(); // Error: constructor is inaccessible
```

Object creation sirf isi class ke andar ho sakta hai.

**`public static Singleton GetInstance()`**

Ye method object return karega.

- `public`: Doosri classes is method ko call kar sakti hain.
- `static`: Method ko call karne ke liye pehle Singleton object banana nahi padega.
- `Singleton`: Method ka return type.
- `GetInstance()`: Method ka naam.

**`if (instance == null)`**

Check karta hai ki instance pehle create hua hai ya nahi.

**`instance = new Singleton();`**

Agar instance null hai, toh naya object create karke `instance` variable mein store karte hain.

**`return instance;`**

Existing instance return hota hai. Agli baar method call karoge toh naya object create nahi hoga, same object return hoga.

### How to use it

```csharp
class Program
{
    static void Main()
    {
        Singleton obj1 = Singleton.GetInstance();
        Singleton obj2 = Singleton.GetInstance();

        Console.WriteLine(ReferenceEquals(obj1, obj2));
    }
}
```

Output:

```text
True
```

`ReferenceEquals()` check karta hai ki dono variables same object ko refer kar rahe hain ya nahi. `True` means same instance.

## 3. Is the basic Singleton thread-safe?

**No.** Ye basic implementation multiple threads ke liye thread-safe nahi hai.

Maan le Thread 1 aur Thread 2 same time par `GetInstance()` call karte hain:

```text
Thread 1                     Thread 2
   |                            |
   v                            v
instance == null?          instance == null?
   |                            |
   v                            v
Yes                          Yes
   |                            |
   v                            v
Creates Object A            Creates Object B
```

Dono threads null check kar sakte hain before either thread assigns the instance. Isliye do objects create ho sakte hain.

Is problem ko **race condition** kehte hain.

## 4. Thread-Safe Singleton using `lock`

Ab same simple code mein `lock` add karte hain:

```csharp
public class Singleton
{
    private static Singleton instance;
    private static readonly object lockObject = new object();

    private Singleton() { }

    public static Singleton GetInstance()
    {
        lock (lockObject)
        {
            if (instance == null)
            {
                instance = new Singleton();
            }

            return instance;
        }
    }
}
```

### Kya change kiya?

Sirf ek shared lock object add kiya aur `if` check + object creation ko `lock` ke andar rakha.

**`private static readonly object lockObject = new object();`**

- `private`: Lock variable sirf class ke andar accessible hai.
- `static`: Sab threads same lock object use karenge.
- `readonly`: `lockObject` reference ko baad mein kisi doosre object se assign nahi kar sakte.
- `object`: C# `lock` statement ko ek object ke saath use karte hain.
- `new object()`: Lock karne ke liye ek object create kiya.

**`lock (lockObject)`**

Ek time par sirf ek thread is block ke andar execute kar sakta hai. Agar Thread 1 lock le chuka hai, Thread 2 wait karega.

**Lock ke andar `if (instance == null)`**

Thread ko lock milne ke baad check hota hai ki instance already create hua hai ya nahi. Pehla thread object create karega. Wait kar raha doosra thread baad mein aayega, instance already set milega aur wahi return karega.

### Thread flow

```text
Thread 1                     Thread 2
   |                            |
   v                            v
Acquires lock                Waits
   |
   v
instance == null?
   |
   v
Creates instance
   |
   v
Exits lock
                                |
                                v
                            Acquires lock
                                |
                                v
                         instance == null?
                                |
                                v
                         No — already created
                                |
                                v
                         Returns same instance
```

## 5. Basic vs Thread-Safe Singleton

| Basic Singleton | Singleton with `lock` |
|---|---|
| Uses only `if (instance == null)` | Uses `lock` around the null check |
| Simple, but not thread-safe | Thread-safe instance initialization |
| Multiple threads may create multiple objects | Only one thread at a time can perform initialization |

## 5. Interview Questions

**Q1. What is Singleton Pattern?**

Singleton is a creational design pattern that ensures a class has only one instance and provides a common access point to it.

**Q2. Why is the constructor private?**

To prevent other classes from creating instances directly using the `new` keyword.

**Q3. Why is the instance field static?**

Because the instance reference must be shared at class level and accessible without creating an object first.

**Q4. Why do we need `lock` in Singleton?**

Without synchronization, two threads may both see the instance as null and create separate objects. `lock` allows only one thread at a time to execute the initialization block.

**Q5. Why is the lock object static?**

All threads must synchronize on the same lock object. If each thread used a different lock object, they would not block one another.

**Q6. Is the basic null-check Singleton thread-safe?**

No. Two threads can check for null at the same time and both create an instance.

**Q7. Does `lock` make every method of the Singleton thread-safe?**

No. In this example, `lock` protects instance initialization. If multiple threads modify shared data inside other methods, that data may need its own synchronization.

**Q8. What is a race condition?**

A race condition happens when the result depends on the timing or order of multiple threads accessing shared data.

## 6. Quick Revision

- **Singleton:** One instance of a class.
- **Private constructor:** Prevents outside code from directly creating objects.
- **Static instance field:** Holds one shared reference.
- **Static property:** Gives callers access to the shared instance.
- **Basic implementation:** Uses a null check, but is not thread-safe.
- **Race condition:** Multiple threads may pass the null check at the same time.
- **`lock`:** Allows only one thread at a time inside the protected block.
- **Static lock object:** Ensures all threads synchronize using the same lock.

### Interview-ready answer

"To implement Singleton in C#, I use a private constructor, a static instance field and a public static property to expose the instance. A simple null check is not thread-safe because two threads can create separate instances concurrently. To prevent that, I use a shared static lock object and put the null check and object creation inside a `lock` block."

---

## 10. Advantages and Disadvantages

### Advantages

- Ensures one shared instance.
- Avoids repeated creation of the same shared object.
- Provides a common access point.
- Can be useful for application-wide shared services.

### Disadvantages

- Shared mutable state can create thread-safety problems.
- Creates global access, which can make dependencies less obvious.
- Can make unit testing harder if code directly depends on a concrete Singleton.
- Can introduce hidden coupling between components.
- In a multi-server application, one Singleton instance exists per process/service provider, not globally across every server.

**Important:** Singleton does not mean one object across the entire distributed system. If an application runs on three separate server processes, each process can have its own Singleton instance.

---

## 11. Interview Questions

These are representative questions documented in public C#/.NET interview-preparation material and developer interview discussions. They are not a claim that every interviewer asks the exact same wording.

### Q1. What is the Singleton Design Pattern?

Singleton is a creational design pattern that ensures a class has only one instance and provides a shared access point to it.

### Q2. How do you implement Singleton in C#?

Use a private constructor, a static reference to the instance, and a public static property or method to access it. Use a thread-safe initialization approach such as `Lazy<T>`.

### Q3. Why is the constructor private?

To prevent other classes from creating objects using the `new` keyword.

### Q4. Why do we use static in Singleton?

The instance reference and access property are static so they belong to the class rather than individual objects. This lets callers access the shared instance without first creating an object.

### Q5. Why do we use sealed?

To prevent inheritance. It is a defensive design choice; a private constructor already prevents ordinary external subclassing.

### Q6. Is Singleton thread-safe by default?

No. It depends on the implementation. `Lazy<T>` is thread-safe by default, while a simple null-check implementation can allow multiple instances under concurrent access.

### Q7. What is Lazy Initialization?

Creating an object only when it is first required, instead of creating it earlier.

### Q8. What is the difference between Singleton and Static class?

A Singleton is an object with one instance. A static class cannot be instantiated and contains only static members.

### Q9. Can a Singleton class implement an interface?

Yes. A Singleton is a normal class with a controlled instance count, so it can implement interfaces.

### Q10. Can a Singleton have constructor parameters?

It can, but the design must define how the one instance is configured. If different callers need different instances for different parameters, Singleton may not be the right pattern.

### Q11. Is Singleton suitable for a database connection or DbContext?

Not automatically. A shared `DbContext` is unsafe because EF Core `DbContext` is not thread-safe. In ASP.NET Core, `DbContext` is normally Scoped.

### Q12. What happens if an application runs on multiple servers?

Each process/server can have its own Singleton instance. Singleton does not provide distributed global uniqueness.

### Q13. What is the difference between Singleton pattern and AddSingleton in .NET DI?

The Singleton pattern is a design pattern. `AddSingleton` configures the .NET DI container to manage one instance per service provider.

### Q14. Can Singleton cause problems in unit testing?

Yes. Global state and direct static access can make tests dependent on each other. Dependency injection and interfaces make shared services easier to replace in tests.

---

## 12. Quick Revision

| Concept | Remember |
|---|---|
| Singleton | Only one instance |
| Private constructor | Prevents external object creation |
| Static field | Holds one shared reference |
| Static property | Provides access without creating an object |
| Readonly | Prevents reassignment of the field |
| Sealed | Prevents inheritance |
| Lazy<T> | Creates object on first access |
| Lock | Protects initialization from concurrent access |
| Thread safety | Safe access from multiple threads |
| AddSingleton | Registers a DI-managed singleton lifetime |

### Interview-ready answer

"Singleton is a creational design pattern that ensures only one instance of a class is created and provides a shared access point to it. In C#, we commonly use a private constructor, a static instance reference and a public static property. For thread-safe lazy initialization, we can use `Lazy<T>`. In ASP.NET Core, we can also register a service using `AddSingleton`, allowing the dependency injection container to manage its lifetime."

---

## References

1. [Microsoft Learn – Dependency Injection Service Lifetimes](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes)
2. [Microsoft Learn – Dependency Injection Guidelines and Thread Safety](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)
3. [Microsoft Learn – Lazy Initialization](https://learn.microsoft.com/en-us/dotnet/framework/performance/lazy-initialization)
4. [Jon Skeet – Implementing the Singleton Pattern in C#](https://csharpindepth.com/articles/Singleton)
5. [HackerRank – C# Interview Questions, Singleton Implementation](https://www.hackerrank.com/blog/c-sharp-interview-questions-every-developer-should-know/)
6. [Reddit – .NET Interview Questions](https://www.reddit.com/r/dotnetjobs/comments/1r27gad/dotnet_interview_questions/)
7. [Reddit – .NET DI Lifetime Interview Discussion](https://www.reddit.com/r/dotnet/comments/1b79m9s/interview_question_when_registering_a_net_service/)

> Interview note: Public interview-preparation pages and community posts show representative topics, not a verified universal list of questions asked by all companies.
