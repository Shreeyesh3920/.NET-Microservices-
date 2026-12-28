# Singleton Design Pattern in C# – Hinglish Notes

## 1. What is Singleton Pattern?

**Definition:** Singleton is a creational design pattern that ensures a class has only one instance and provides a single, shared way to access that instance.

### Hinglish explanation

Suppose application mein ek aisa object chahiye jo baar-baar `new` karke create nahi hona chahiye. Humein poori application mein usi object ko reuse karna hai.

Singleton pattern ensure karta hai ki class ka ek hi instance create ho aur jab bhi uski zaroorat pade, wahi existing instance mile.

**Simple example:** Application-wide configuration/cache manager jaisa shared object.

---

## 2. Why do we use Singleton?

Imagine:

```csharp
var logger1 = new Logger();
var logger2 = new Logger();
var logger3 = new Logger();
```

Yahan 3 different objects create honge.

Agar requirement hai ki application ke sab components same shared logger object use karein, toh Singleton useful ho sakta hai.

```text
Component A ──┐
Component B ──┼──> Same Singleton Instance
Component C ──┘
```

Benefits:

- Avoids creating multiple instances of a shared object.
- Provides one shared access point.
- Can keep shared in-memory state in one place.
- Useful when one application-level coordinator/resource is required.

**Important:** Singleton automatically makes an application faster nahi bana deta. Use it only when one shared instance is actually required.

---

## 3. Basic Singleton Implementation in C#

A common thread-safe implementation uses `Lazy<T>`.

```csharp
public sealed class AppConfiguration
{
    private static readonly Lazy<AppConfiguration> _instance =
        new Lazy<AppConfiguration>(() => new AppConfiguration());

    private AppConfiguration()
    {
        Console.WriteLine("AppConfiguration object created");
    }

    public static AppConfiguration Instance
    {
        get
        {
            return _instance.Value;
        }
    }

    public void DisplayMessage()
    {
        Console.WriteLine("Using shared configuration instance");
    }
}
```

### Line-by-line explanation

**1. `public sealed class AppConfiguration`**

- `public` means other classes can access this class.
- `sealed` means another class cannot inherit from it.
- Singleton ke liye `sealed` technically mandatory nahi hai, but inheritance se singleton behaviour ko accidentally complicate hone se rokta hai.

**2. `private static readonly Lazy<AppConfiguration> _instance`**

Is line mein 3 important keywords hain:

- `private`: Ye field sirf isi class ke andar accessible hai.
- `static`: Ye field class-level hai, object-level nahi. Iski ek shared copy hoti hai, har object ke andar alag copy nahi.
- `readonly`: Is field ko constructor/static initialization ke baad kisi doosri `Lazy<AppConfiguration>` object se reassign nahi kar sakte.
- `Lazy<AppConfiguration>`: Actual `AppConfiguration` object ko tab create karta hai jab `.Value` first time access hoti hai.

**Why static?**

Normally instance fields har object ke saath alag hote hain.

Lekin humein ek shared reference chahiye jo class ke sab callers ke liye same rahe. Isliye `static` use karte hain.

**Why readonly?**

Taaki `_instance` reference ko baad mein accidentally kisi naye Lazy object se replace na kiya ja sake.

**3. `new Lazy<AppConfiguration>(() => new AppConfiguration())`**

- `Lazy<T>` object ko create karta hai.
- Lambda `() => new AppConfiguration()` batati hai ki actual object kaise create karna hai.
- Actual `AppConfiguration` object tab create hota hai jab `_instance.Value` first time access hoti hai.

Isko **Lazy Initialization** kehte hain.

**4. `private AppConfiguration()`**

Constructor private hai.

Iska matlab:

```csharp
var config = new AppConfiguration(); // Not allowed
```

Class ke bahar se `new` use karke object create nahi kar sakte.

Object creation ki responsibility Singleton class ke paas hi rahegi.

**5. `public static AppConfiguration Instance`**

Ye public static property hai jiske through caller shared instance access karta hai.

`static` hone ki wajah se property access karne ke liye object create karne ki zaroorat nahi.

**6. `return _instance.Value;`**

`.Value` actual `AppConfiguration` object return karti hai.

First access par object create hota hai. Subsequent accesses par wahi object return hota hai.

**7. `DisplayMessage()`**

Ye normal instance method hai. Isko shared instance ke through call karenge.

---

## 4. How to use Singleton?

```csharp
class Program
{
    static void Main()
    {
        var first = AppConfiguration.Instance;
        var second = AppConfiguration.Instance;

        first.DisplayMessage();

        Console.WriteLine(
            ReferenceEquals(first, second)
        );
    }
}
```

Output:

```text
AppConfiguration object created
Using shared configuration instance
True
```

### Hinglish explanation

- First call par `AppConfiguration.Instance` actual object create karta hai.
- Second call par new object create nahi hota; same object return hota hai.
- `ReferenceEquals(first, second)` check karta hai ki dono variables same object ko refer kar rahe hain ya nahi.
- `True` ka matlab dono references same instance ko point kar rahe hain.

---

## 5. Why is `Lazy<T>` used? Is it mandatory?

No. `Lazy<T>` Singleton pattern ki mandatory requirement nahi hai.

It is used for **lazy initialization** and thread-safe creation.

### Without Lazy<T> – eager initialization

```csharp
public sealed class AppConfiguration
{
    private static readonly AppConfiguration _instance =
        new AppConfiguration();

    private AppConfiguration()
    {
    }

    public static AppConfiguration Instance => _instance;
}
```

Here, the instance is initialized when the type is initialized, rather than waiting for the first `Instance` property access.

### With Lazy<T>

```csharp
private static readonly Lazy<AppConfiguration> _instance =
    new Lazy<AppConfiguration>(() => new AppConfiguration());

public static AppConfiguration Instance => _instance.Value;
```

Here, the actual `AppConfiguration` object is created only when `.Value` is first accessed.

By default, `Lazy<T>` uses thread-safe initialization.

**Hinglish:** Agar object expensive hai aur ho sakta hai ki application usko use hi na kare, toh lazy initialization unnecessary early object creation avoid kar sakti hai.

---

## 6. What is Thread Safety and why does Singleton need it?

**Thread safety means multiple threads can access shared code/data without causing incorrect results or race conditions.**

Imagine two threads request the Singleton instance at exactly the same time.

Without thread-safe initialization, both threads could see `instance == null` and create separate objects.

```text
Thread 1                 Thread 2
   |                        |
   v                        v
instance == null?       instance == null?
   |                        |
   v                        v
Create Object A         Create Object B
```

Now two objects exist, which breaks the Singleton requirement.

`Lazy<T>` with its default thread-safe mode handles safe initialization.

**Important:** Thread-safe creation does not automatically make all properties and methods of the Singleton thread-safe. If multiple threads modify shared mutable data, that data still needs appropriate synchronization.

---

## 7. Singleton using lock – another implementation

You may also see the lock-based approach in interviews.

```csharp
public sealed class AppConfiguration
{
    private static AppConfiguration _instance;
    private static readonly object _lock = new object();

    private AppConfiguration()
    {
    }

    public static AppConfiguration Instance
    {
        get
        {
            lock (_lock)
            {
                if (_instance == null)
                {
                    _instance = new AppConfiguration();
                }

                return _instance;
            }
        }
    }
}
```

### Important explanation

- `_instance` stores the single object reference.
- `_lock` is a shared lock object.
- `lock` allows only one thread at a time to execute the protected block.
- `if (_instance == null)` ensures the object is created only once.
- Later calls return the existing object.

**Why is `_lock` static?**

Because the lock must be shared by all callers. If each caller had a different lock object, they would not block one another.

**Which implementation should I prefer?**

For a normal C# Singleton, `Lazy<T>` is a simple and readable thread-safe option. Know the `lock` approach too because interviewers may ask how to implement thread safety manually.

---

## 8. Where is Singleton used in real applications?

Use Singleton when one shared instance is genuinely appropriate.

Examples:

1. **Application configuration provider:** One shared object exposes loaded application configuration.
2. **In-memory cache manager:** One shared cache service manages application-level cached values.
3. **Logging service:** A shared logging service can coordinate access to logging infrastructure.
4. **Application-wide coordinator:** One object manages a shared process-level resource.

### Important .NET example: Dependency Injection

In ASP.NET Core, we often do not manually implement the Singleton pattern. We register a service with Singleton lifetime:

```csharp
builder.Services.AddSingleton<IAppCache, AppCache>();
```

This tells the built-in DI container to provide the same service instance whenever that service is requested from that service provider.

Example:

```csharp
public interface IAppCache
{
    void Set(string key, string value);
    string Get(string key);
}

public class AppCache : IAppCache
{
    private readonly Dictionary<string, string> _data = new();

    public void Set(string key, string value)
    {
        _data[key] = value;
    }

    public string Get(string key)
    {
        return _data.TryGetValue(key, out var value)
            ? value
            : null;
    }
}
```

Registration:

```csharp
builder.Services.AddSingleton<IAppCache, AppCache>();
```

Now the DI container manages the shared instance.

**Thread-safety warning:** This simple `Dictionary` example is not safe for concurrent writes. A real shared cache must use thread-safe storage or synchronization, such as `ConcurrentDictionary`, where appropriate.

### Singleton vs Scoped vs Transient in ASP.NET Core DI

| Lifetime | Instance behavior |
|---|---|
| Singleton | Same instance for the lifetime of the service provider |
| Scoped | One instance per DI scope; in a typical web API, one per HTTP request |
| Transient | A new instance each time it is requested from the container |

Example:

```csharp
builder.Services.AddSingleton<IService, MyService>();
builder.Services.AddScoped<IService, MyService>();
builder.Services.AddTransient<IService, MyService>();
```

**Important real-world warning:**

Do not register EF Core `DbContext` as Singleton. `DbContext` is generally registered as Scoped because it is designed for a unit-of-work/request scope and is not thread-safe. Also, a Singleton service should not directly capture a Scoped dependency such as a request-scoped `DbContext`.

---

## 9. Singleton vs Static Class

This is a common interview comparison.

| Static Class | Singleton |
|---|---|
| Cannot be instantiated | Has one instance |
| Access members through class name | Access instance through a property/method or DI |
| Cannot implement instance-based interfaces | Can implement interfaces |
| Cannot be passed as an instance dependency | Can be injected as a dependency |
| No instance lifecycle to manage | Instance lifecycle can be managed |

### Example

Static:

```csharp
public static class MathHelper
{
    public static int Add(int a, int b)
    {
        return a + b;
    }
}
```

Singleton:

```csharp
public sealed class AppConfiguration
{
    private static readonly Lazy<AppConfiguration> _instance =
        new(() => new AppConfiguration());

    private AppConfiguration()
    {
    }

    public static AppConfiguration Instance => _instance.Value;
}
```

**Hinglish:** Static class mein object hi nahi hota. Singleton mein actual object hota hai, bas us object ka ek hi instance maintain kiya jaata hai.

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
