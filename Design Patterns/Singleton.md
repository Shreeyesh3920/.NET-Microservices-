# Singleton Design Pattern in C# — Basic and Thread-Safe (Lock)

> Is note mein sirf do implementations hain: Basic Singleton aur Thread-safe Singleton using `lock`.
> `Lazy<T>` aur Eager/Lazy initialization abhi scope mein nahi hain.

## 1. What is Singleton Pattern?

**Definition:** Singleton is a creational design pattern that ensures a class has only one instance and provides a common access point to that instance.

**Hinglish:** Maan le application mein `AppSettings` ka ek hi shared object chahiye. Har jagah `new AppSettings()` karke alag objects create nahi karne. Singleton ensure karta hai ki class ka ek instance ho aur sab callers usi instance ko access karein.

## 2. Basic Singleton Implementation
<img width="1046" height="345" alt="image" src="https://github.com/user-attachments/assets/c7f9dd66-94e9-4168-bab2-a94fbfb2263c" />

```csharp
public sealed class AppSettings
{
    private static AppSettings _instance;

    private AppSettings()
    {
        Console.WriteLine("AppSettings object created");
    }

    public static AppSettings Instance
    {
        get
        {
            if (_instance == null)
            {
                _instance = new AppSettings();
            }

            return _instance;
        }
    }

    public void Display()
    {
        Console.WriteLine("Using AppSettings");
    }
}
```

### Line-by-line explanation

**`public sealed class AppSettings`**
- `public`: Doosri classes is class ko access kar sakti hain.
- `sealed`: Is class ko inherit nahi kar sakte. Singleton ke liye compulsory nahi, but inheritance prevent karta hai.

**`private static AppSettings _instance;`**
- `private`: Field sirf isi class ke andar accessible hai.
- `static`: Field class-level hai. Iski ek shared copy hoti hai, har object ke andar alag copy nahi.
- `AppSettings`: Field ka type hamari class hai.
- `_instance`: Singleton object ka reference yahan store hoga.

**`static` kyun?** Humein ek shared reference chahiye. Static field class ki hoti hai, isliye object banaye bina access ho sakti hai.

**`private AppSettings()`**
Constructor private hai, taaki doosri classes `new AppSettings()` karke object create na kar sakein. Object creation ka control isi class ke paas rahega.

**`public static AppSettings Instance`**
Ye public static property instance access karne ka entry point hai. Static hone ki wajah se property access karne ke liye pehle object banana zaroori nahi.

**`if (_instance == null)`**
Check karta hai ki object pehle create hua hai ya nahi. Null hai toh create karo; warna existing object return karo.

**`_instance = new AppSettings();`**
Actual object yahan create hota hai. Private constructor isi class ke andar call ho sakta hai.

**`return _instance;`**
Caller ko existing instance ka reference milta hai.

### How to use it

```csharp
class Program
{
    static void Main()
    {
        AppSettings first = AppSettings.Instance;
        AppSettings second = AppSettings.Instance;

        first.Display();

        Console.WriteLine(ReferenceEquals(first, second));
    }
}
```

Output:

```text
AppSettings object created
Using AppSettings
True
```

`ReferenceEquals(first, second)` check karta hai ki dono variables same object ko refer kar rahe hain ya nahi. `True` ka matlab dono same instance hain.

### Important limitation: Basic Singleton is NOT thread-safe

Single-threaded situation mein ye implementation ek instance return karega. Lekin multiple threads same time par `Instance` access karein, toh race condition ho sakti hai.

```text
Thread 1                         Thread 2
   |                                |
   v                                v
Checks _instance == null       Checks _instance == null
   |                                |
   v                                v
Gets true                         Gets true
   |                                |
   v                                v
Creates Object A                 Creates Object B
```

Dono threads null check pass kar sakte hain aur do objects create ho sakte hain. Is problem ko **race condition** kehte hain.

## 3. Thread-Safe Singleton Using `lock`

Ab isi implementation ko `lock` se protect karte hain.

```csharp
public sealed class AppSettings
{
    private static AppSettings _instance;
    private static readonly object _lock = new object();

    private AppSettings()
    {
        Console.WriteLine("AppSettings object created");
    }

    public static AppSettings Instance
    {
        get
        {
            lock (_lock)
            {
                if (_instance == null)
                {
                    _instance = new AppSettings();
                }

                return _instance;
            }
        }
    }
}
```

### Line-by-line explanation

**`private static AppSettings _instance;`**
Ye shared reference hai jisme Singleton object store hoga.

**`private static readonly object _lock = new object();`**
- `private`: Lock object sirf isi class ke andar accessible hai.
- `static`: Sab threads ke liye ek hi shared lock object hona chahiye.
- `readonly`: `_lock` ko baad mein kisi doosre object se replace nahi kar sakte.
- `object`: C# ka `lock` kisi object ke monitor lock ko use karta hai.
- `new object()`: Ek lock object create karta hai.

**`_lock` static kyun?** Sab threads ko same lock object par synchronize karna hai. Agar har caller ke paas alag lock object hota, toh threads ek doosre ko block nahi karte.

**`lock (_lock)`**
Ek time par sirf ek thread protected block execute kar sakta hai. Jo thread lock acquire nahi kar pata, woh wait karta hai.

**`if (_instance == null)`**
Lock ke andar check karte hain ki instance already create hua hai ya nahi.

**`_instance = new AppSettings();`**
Agar instance nahi hai, toh object create karke shared field mein store kar dete hain.

**`return _instance;`**
Existing instance return hota hai. Return hone par `lock` automatically release ho jaata hai.

### Thread flow

```text
Thread 1                 Thread 2
   |                        |
   v                        v
Acquire lock             Wait for lock
   |
   v
_instance == null?
   |
   v
Create instance
   |
   v
Release lock
                            |
                            v
                         Acquire lock
                            |
                            v
                       _instance == null?
                            |
                            v
                       No — instance exists
                            |
                            v
                       Return same instance
```

## 4. Basic Singleton vs Lock-Based Singleton

| Basic Singleton | Lock-Based Singleton |
|---|---|
| Uses a null check | Uses `lock` plus a null check |
| Simple implementation | Synchronizes instance creation |
| Not thread-safe | Thread-safe initialization |
| Concurrent calls can create multiple instances | Concurrent calls cannot create multiple instances through this property |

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
