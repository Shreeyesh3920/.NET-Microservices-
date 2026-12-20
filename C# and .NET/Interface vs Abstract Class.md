# C# Interview Preparation: Interface vs Abstract Class

## Detailed fundamentals, follow-up questions, advanced scenarios and answers

**Target:** C# / ASP.NET MVC / .NET interviews.

**Version note:** Examples focus on C#. Default interface
implementations require C# 8+ and compatible runtime support. Static
abstract interface members require C# 11+.

------------------------------------------------------------------------

# Part 1 -- Fundamentals

## 1. What is an Interface in C#?

**Definition:** An interface defines a contract that a class or struct
agrees to implement. It describes capabilities or operations without
requiring one particular implementation.

**Hinglish explanation:** Maan lo application mein Credit Card, UPI aur
Net Banking payments hain. Teeno ka payment logic alag hai, lekin
application ko ek common operation chahiye: `Pay()`. Hum `IPayment`
interface define karenge, aur har payment class apna implementation
degi.

``` csharp
public interface IPayment
{
    bool Pay(decimal amount);
}

public class CreditCardPayment : IPayment
{
    public bool Pay(decimal amount)
    {
        Console.WriteLine($"Paid {amount} using card");
        return true;
    }
}

public class UpiPayment : IPayment
{
    public bool Pay(decimal amount)
    {
        Console.WriteLine($"Paid {amount} using UPI");
        return true;
    }
}

IPayment payment = new UpiPayment();
payment.Pay(1500);
```

**Why use interfaces?** - Loose coupling: consumers depend on an
abstraction, not a concrete class. - Polymorphism: different
implementations can be used through the same contract. - Testability:
fake/mock implementations can be supplied in tests. - Extensibility: new
implementations can be added. - Multiple capabilities: a class can
implement multiple interfaces.

## 2. What is an Abstract Class in C#?

**Definition:** An abstract class is a class that cannot be instantiated
directly. It can contain abstract members that derived classes must
implement, as well as implemented methods, fields, properties and
constructors.

**Hinglish explanation:** Suppose Permanent Employee aur Contract
Employee dono ke paas EmployeeId, Name aur common details hain. Lekin
salary calculate karne ka logic different hai. Common properties aur
behavior abstract class mein rakh sakte hain, aur salary calculation
derived classes mein implement kar sakte hain.

``` csharp
public abstract class Employee
{
    public int EmployeeId { get; set; }
    public string Name { get; set; }

    protected Employee(int id, string name)
    {
        EmployeeId = id;
        Name = name;
    }

    public void DisplayDetails()
    {
        Console.WriteLine($"{EmployeeId} - {Name}");
    }

    public abstract decimal CalculateSalary();
}

public class PermanentEmployee : Employee
{
    public decimal BasicSalary { get; set; }

    public PermanentEmployee(int id, string name, decimal salary)
        : base(id, name)
    {
        BasicSalary = salary;
    }

    public override decimal CalculateSalary()
    {
        return BasicSalary + 5000;
    }
}

public class ContractEmployee : Employee
{
    public int Days { get; set; }
    public decimal DailyRate { get; set; }

    public ContractEmployee(int id, string name, int days, decimal rate)
        : base(id, name)
    {
        Days = days;
        DailyRate = rate;
    }

    public override decimal CalculateSalary()
    {
        return Days * DailyRate;
    }
}
```

**Why use abstract classes?** - Share common state and implementation. -
Define a common base type for related classes. - Force derived classes
to implement selected operations. - Provide protected helper methods and
common initialization.

## 3. Interface vs Abstract Class -- Main differences

  -----------------------------------------------------------------------
  Feature                 Interface               Abstract class
  ----------------------- ----------------------- -----------------------
  Purpose                 Defines a               Defines a common base
                          contract/capability     with shared behavior

  Instantiation           Cannot instantiate      Cannot instantiate

  Methods                 Contract members;       Abstract and
                          modern C# supports      implemented methods
                          default implementations 

  Instance fields         Cannot declare ordinary Can declare instance
                          instance fields         fields

  Constructors            No instance             Can have constructors
                          constructors            

  Properties              Can declare property    Can have abstract and
                          contracts               implemented properties

  Access                  Interface members are   Supports public,
                          public by default in    protected, private etc.
                          common declarations;    
                          modern C# supports      
                          additional forms        

  Inheritance             A class can implement   A class can inherit one
                          multiple interfaces     base class

  Shared state            No ordinary             Can share per-instance
                          per-instance state      state

  Typical use             Capability, service     Related types sharing
                          contract, abstraction   state/implementation
  -----------------------------------------------------------------------

**Strong interview answer:**

"An interface defines a contract that implementing classes must follow.
An abstract class provides a common base and can contain both
implemented and abstract members. A class can implement multiple
interfaces but can inherit from only one class. I use an interface for
capabilities and loose coupling, and an abstract class when related
classes need shared state or common implementation."

**Modern C# clarification:** Do not say an interface can never contain
implementation. C# 8+ supports default interface methods.

``` csharp
public interface ILogger
{
    void Log(string message);

    void LogWarning(string message)
    {
        Log("WARNING: " + message);
    }
}
```

The class must implement `Log`; it can use the default `LogWarning`
implementation. Default interface methods do not give the interface
ordinary per-instance fields.

## 4. When should you use an interface vs an abstract class?

**Use an interface when:** - Unrelated classes need the same
capability. - You need multiple contracts on one class. - You want to
substitute implementations. - You are defining a service boundary for
DI.

Examples: `ILogger`, `IEmailSender`, `IPaymentGateway`,
`IRepository<T>`.

**Use an abstract class when:** - Derived classes are closely related. -
They share data/state. - They share substantial implementation. - You
need a base constructor or protected helper methods.

Examples: `Employee`, `DocumentProcessor`, a carefully designed base
domain type.

**Hinglish shortcut:** - Interface: "Tumhare paas ye capability honi
chahiye." - Abstract class: "Tum meri family/type ka part ho; ye common
functionality tumhe milti hai, aur kuch methods tum implement karoge."

Do not create an abstract class merely to reuse one method, and do not
create an interface for every class without a design reason.

------------------------------------------------------------------------

# Part 2 -- Follow-up interview questions

## 5. Can we create an object of an interface?

No. An interface cannot be instantiated directly.

``` csharp
// IPayment payment = new IPayment(); // Not allowed
IPayment payment = new UpiPayment();  // Allowed
```

The actual object is `UpiPayment`; the reference exposes the members of
`IPayment`.

## 6. Can we create an object of an abstract class?

No. But an abstract-class reference can refer to a concrete derived
object.

``` csharp
// Employee e = new Employee(1, "Amit"); // Not allowed
Employee e = new PermanentEmployee(1, "Amit", 50000);
```

## 7. Can an interface contain implemented methods?

Yes. C# 8+ supports default interface implementations.

``` csharp
public interface INotification
{
    void Send(string message);

    void SendImportant(string message)
    {
        Send("[IMPORTANT] " + message);
    }
}

public class EmailNotification : INotification
{
    public void Send(string message) => Console.WriteLine(message);
}

INotification notification = new EmailNotification();
notification.SendImportant("Server is down");
```

A default interface member is generally accessed through an interface
reference; it does not automatically become an ordinary class member.

## 8. Can an abstract class contain a fully implemented method?

Yes.

``` csharp
public abstract class Vehicle
{
    public void Start() => Console.WriteLine("Started");
    public abstract void Drive();
}
```

`Start` is implemented; a concrete derived class must implement `Drive`.

## 9. Can an abstract class have a constructor?

Yes. Its constructor runs as part of constructing a derived object.

``` csharp
public abstract class Person
{
    protected Person(string name)
    {
        Console.WriteLine("Person constructor");
    }
}

public class Developer : Person
{
    public Developer(string name) : base(name)
    {
        Console.WriteLine("Developer constructor");
    }
}

var d = new Developer("Amit");
```

Output:

``` text
Person constructor
Developer constructor
```

Constructors initialize shared base state and enforce common
initialization.

## 10. Can an interface have a constructor?

No. Interfaces do not have instance constructors. Implementing classes
have their own constructors.

## 11. Can an abstract class have fields?

Yes.

``` csharp
public abstract class Account
{
    protected decimal balance;

    public decimal GetBalance() => balance;
}
```

An interface cannot declare an ordinary instance field such as
`private int balance;`.

## 12. Can an interface inherit another interface?

Yes, including multiple interfaces.

``` csharp
public interface IRead { void Read(); }
public interface IWrite { void Write(); }
public interface IReadWrite : IRead, IWrite { void Save(); }
```

## 13. Can an abstract class implement an interface?

Yes. It can implement some members and leave others abstract for
concrete derived classes.

``` csharp
public interface IPrinter { void Print(); }

public abstract class PrinterBase : IPrinter
{
    public abstract void Print();

    public void CheckConnection()
    {
        Console.WriteLine("Connected");
    }
}

public class LaserPrinter : PrinterBase
{
    public override void Print() => Console.WriteLine("Printing");
}
```

## 14. Can a class inherit an abstract class and implement multiple interfaces?

Yes. C# permits one direct base class and multiple interfaces.

``` csharp
public interface IPrintable { void Print(); }
public interface IScannable { void Scan(); }

public abstract class Machine
{
    public void PowerOn() { }
}

public class OfficeMachine : Machine, IPrintable, IScannable
{
    public void Print() { }
    public void Scan() { }
}
```

## 15. Does C# support multiple inheritance?

Not for classes. A class cannot inherit from two classes. It can
implement multiple interfaces.

``` csharp
public class Worker : IDisposable, ICloneable
{
    public void Dispose() { }
    public object Clone() => MemberwiseClone();
}
```

## 16. Difference between abstract, virtual and override?

-   `abstract`: no base implementation; concrete derived classes must
    implement it.
-   `virtual`: has a base implementation; derived classes may override
    it.
-   `override`: supplies a derived implementation of an inherited
    virtual/abstract member.

``` csharp
public abstract class Shape
{
    public abstract double GetArea();

    public virtual void Display()
    {
        Console.WriteLine("Shape");
    }
}

public class Circle : Shape
{
    public double Radius { get; set; }

    public override double GetArea() => Math.PI * Radius * Radius;

    public override void Display()
    {
        Console.WriteLine("Circle");
    }
}
```

## 17. What if a derived class does not implement an abstract method?

It must also be abstract. Otherwise compilation fails.

``` csharp
public abstract class Animal
{
    public abstract void MakeSound();
}

public abstract class Mammal : Animal { }

public class Dog : Mammal
{
    public override void MakeSound() => Console.WriteLine("Bark");
}
```

## 18. Can an abstract class contain no abstract methods?

Yes. It can be abstract simply to prevent direct instantiation.

``` csharp
public abstract class BaseRepository
{
    public void Log() => Console.WriteLine("Repository operation");
}
```

## 19. Can an interface contain properties?

Yes. It declares the property contract; the implementing type supplies
the required accessors and storage/behavior.

``` csharp
public interface IUser
{
    int Id { get; set; }
    string Name { get; }
}

public class User : IUser
{
    public int Id { get; set; }
    public string Name { get; private set; }

    public User(int id, string name)
    {
        Id = id;
        Name = name;
    }
}
```

## 20. Can an interface contain static members?

Yes. Newer C# also supports static abstract and static virtual interface
members. Static abstract members are useful in generic algorithms.

``` csharp
public interface IParsableValue<TSelf>
    where TSelf : IParsableValue<TSelf>
{
    static abstract TSelf Parse(string value);
}
```

This feature requires C# 11 or later and compatible tooling.

## 21. What is explicit interface implementation?

It implements a member using the interface-qualified name. The member is
accessed through an interface reference, not as a normal public class
member.

``` csharp
public interface IPrinter { void Start(); }
public interface IScanner { void Start(); }

public class OfficeMachine : IPrinter, IScanner
{
    void IPrinter.Start() => Console.WriteLine("Printer started");
    void IScanner.Start() => Console.WriteLine("Scanner started");
}

var machine = new OfficeMachine();
// machine.Start(); // Not accessible
((IPrinter)machine).Start();
((IScanner)machine).Start();
```

Useful when interfaces have same-named members with different meanings,
or when you want to hide a member from the class's normal public API.

## 22. What if two interfaces have the same method signature?

One public method can implement both if the contracts are compatible.
Use explicit implementation if behavior must differ.

``` csharp
public interface IA { void Execute(); }
public interface IB { void Execute(); }

public class Worker : IA, IB
{
    public void Execute() => Console.WriteLine("Shared implementation");
}
```

## 23. Can we override a non-abstract method in an abstract class?

Only if it is virtual, abstract, or an overridable override. A normal
non-virtual method cannot be overridden.

``` csharp
public abstract class Base
{
    public void A() { }
    public virtual void B() { }
}

public class Derived : Base
{
    // public override void A() { } // Compile error
    public override void B() { }
}
```

## 24. Difference between overriding and method hiding?

Overriding uses `virtual`/`abstract` and `override`; runtime type
determines the implementation. Hiding uses `new`; a normal call is
selected based on the reference's compile-time type.

``` csharp
public class Base
{
    public virtual void Show() => Console.WriteLine("Base");
}

public class Derived : Base
{
    public override void Show() => Console.WriteLine("Derived");
}

Base x = new Derived();
x.Show(); // Derived
```

Hiding:

``` csharp
public class Base2
{
    public void Show() => Console.WriteLine("Base2");
}

public class Derived2 : Base2
{
    public new void Show() => Console.WriteLine("Derived2");
}

Base2 y = new Derived2();
y.Show(); // Base2
```

## 25. Can an interface reference hold an implementing object?

Yes. This is polymorphism.

``` csharp
IPayment payment = new CreditCardPayment();
payment.Pay(1000);

payment = new UpiPayment();
payment.Pay(2000);
```

## 26. What is Dependency Inversion Principle (DIP), and how are interfaces related?

DIP says high-level policy should not depend directly on low-level
implementation details; both should depend on abstractions.

Hinglish: Business logic ko directly `SmtpEmailSender` ya
`SqlRepository` par depend nahi karna chahiye. Business logic interface
par depend kare, aur actual implementation DI se mile.

``` csharp
public interface IEmailSender
{
    Task SendAsync(string to, string message);
}

public class SmtpEmailSender : IEmailSender
{
    public Task SendAsync(string to, string message)
    {
        // SMTP implementation
        return Task.CompletedTask;
    }
}

public class NotificationService
{
    private readonly IEmailSender _sender;

    public NotificationService(IEmailSender sender)
    {
        _sender = sender;
    }

    public Task NotifyAsync(string to)
        => _sender.SendAsync(to, "Hello");
}
```

ASP.NET Core registration:

``` csharp
builder.Services.AddScoped<IEmailSender, SmtpEmailSender>();
builder.Services.AddScoped<NotificationService>();
```

DI is a technique; DIP is a design principle. They are related but not
the same.

## 27. Does using an interface automatically make code loosely coupled?

No. The consumer must actually depend on the abstraction and avoid
assumptions about concrete implementations.

Bad example:

``` csharp
public class OrderService
{
    public OrderService(IEmailSender sender)
    {
        if (sender is SmtpEmailSender)
        {
            // Concrete implementation assumption: tight coupling.
        }
    }
}
```

## 28. Can a struct implement an interface?

Yes.

``` csharp
public interface IPrintable { void Print(); }

public struct Receipt : IPrintable
{
    public void Print() => Console.WriteLine("Receipt");
}
```

Converting a struct to an interface reference can box it. Generic
constraints and runtime optimizations can avoid boxing in some cases.

## 29. Interface vs abstract class in unit testing?

Both can be used as test abstractions. Interfaces are commonly used for
external dependencies and substitution.

``` csharp
public interface IClock
{
    DateTime Now { get; }
}

public class ReportService
{
    private readonly IClock _clock;

    public ReportService(IClock clock)
    {
        _clock = clock;
    }

    public string GetDate() => _clock.Now.ToString("yyyy-MM-dd");
}

public class FakeClock : IClock
{
    public DateTime Now => new DateTime(2026, 1, 1);
}
```

A fake clock makes the test deterministic. An interface is not mandatory
for mocking; suitable virtual class members can also be mocked by many
frameworks.

## 30. What is Interface Segregation Principle (ISP)?

Clients should not be forced to depend on methods they do not use.

Bad:

``` csharp
public interface IWorker
{
    void Work();
    void Eat();
}

public class Robot : IWorker
{
    public void Work() { }
    public void Eat() => throw new NotSupportedException();
}
```

Better:

``` csharp
public interface IWorkable { void Work(); }
public interface IEatable { void Eat(); }

public class Human : IWorkable, IEatable
{
    public void Work() { }
    public void Eat() { }
}

public class Robot : IWorkable
{
    public void Work() { }
}
```

## 31. Difference between abstract and sealed class?

An abstract class cannot be instantiated and is intended for
inheritance. A sealed class cannot be inherited.

``` csharp
public abstract class BaseService { }
public sealed class TokenValidator { }
```

## 32. Can an abstract class inherit another abstract class?

Yes.

``` csharp
public abstract class A
{
    public abstract void First();
}

public abstract class B : A
{
    public abstract void Second();
}

public class C : B
{
    public override void First() { }
    public override void Second() { }
}
```

## 33. What happens if you add a new member to an interface?

Adding a required abstract member generally means existing implementers
must implement it when rebuilt. A default interface implementation can
reduce this breaking-change risk in supported C#/.NET environments.
Consider a separate interface or contract version for public APIs.

## 34. Can an abstract class explicitly implement an interface?

Yes.

``` csharp
public interface IReadable { void Read(); }

public abstract class DocumentBase : IReadable
{
    void IReadable.Read()
    {
        Console.WriteLine("Common read behavior");
    }
}
```

Derived instances can call `Read` through `IReadable`.

------------------------------------------------------------------------

# Part 3 -- Advanced scenario-based questions

## Scenario 1. Payment application: Credit Card, UPI and Net Banking. Interface or abstract class?

Use an interface for the common capability. Add an abstract base class
only if implementations later share meaningful state or behavior.

``` csharp
public interface IPaymentGateway
{
    Task<bool> PayAsync(decimal amount);
}

public class UpiGateway : IPaymentGateway
{
    public Task<bool> PayAsync(decimal amount)
    {
        Console.WriteLine("UPI payment");
        return Task.FromResult(true);
    }
}

public class CardGateway : IPaymentGateway
{
    public Task<bool> PayAsync(decimal amount)
    {
        Console.WriteLine("Card payment");
        return Task.FromResult(true);
    }
}

public class CheckoutService
{
    private readonly IPaymentGateway _gateway;

    public CheckoutService(IPaymentGateway gateway)
    {
        _gateway = gateway;
    }

    public Task<bool> Checkout(decimal amount)
        => _gateway.PayAsync(amount);
}
```

**Why?** Checkout depends on the payment contract, not a particular
provider.

## Scenario 2. Three related classes share 80% of implementation. What would you choose?

Consider an abstract base class, plus an interface if callers need a
public capability contract.

``` csharp
public interface IReportGenerator
{
    byte[] Generate();
}

public abstract class ReportGeneratorBase : IReportGenerator
{
    protected string Title { get; }

    protected ReportGeneratorBase(string title)
    {
        Title = title;
    }

    public byte[] Generate()
    {
        Validate();
        return GenerateCore();
    }

    protected virtual void Validate()
    {
        if (string.IsNullOrWhiteSpace(Title))
            throw new InvalidOperationException("Title required");
    }

    protected abstract byte[] GenerateCore();
}
```

This is an example of the Template Method pattern.

## Scenario 3. A class needs logging, serialization and disposal capabilities. What do you use?

Use multiple focused interfaces because these are separate capabilities.

``` csharp
public class ReportFile : IDisposable, ICloneable
{
    public void Dispose() { }
    public object Clone() => MemberwiseClone();
}
```

Choose interfaces that represent actual behavior; do not add them just
for decoration.

## Scenario 4. A service directly creates a SQL repository with `new`. What is the issue?

It is tightly coupled to SQL implementation.

``` csharp
// Tight coupling
public class EmployeeService
{
    private readonly SqlEmployeeRepository _repo =
        new SqlEmployeeRepository();
}
```

Better:

``` csharp
public interface IEmployeeRepository
{
    Employee GetById(int id);
}

public class SqlEmployeeRepository : IEmployeeRepository
{
    public Employee GetById(int id)
    {
        // Database query
        return new Employee();
    }
}

public class EmployeeService
{
    private readonly IEmployeeRepository _repo;

    public EmployeeService(IEmployeeRepository repo)
    {
        _repo = repo;
    }
}
```

Register the implementation in DI. This allows SQL to be replaced by an
API or in-memory implementation without changing service logic.

## Scenario 5. What is constructor execution order in inheritance?

Base constructor runs before derived constructor body.

``` csharp
public abstract class A
{
    protected A() => Console.WriteLine("A");
}

public class B : A
{
    public B() => Console.WriteLine("B");
}

public class C : B
{
    public C() => Console.WriteLine("C");
}

var obj = new C();
```

Output:

``` text
A
B
C
```

Avoid calling virtual methods from constructors because derived state
may not yet be initialized.

## Scenario 6. A virtual method is overridden. What happens through a base reference?

Runtime polymorphism invokes the derived override.

``` csharp
public abstract class Notification
{
    public virtual void Send() => Console.WriteLine("Base");
}

public class SmsNotification : Notification
{
    public override void Send() => Console.WriteLine("SMS");
}

Notification n = new SmsNotification();
n.Send(); // SMS
```

## Scenario 7. Two interfaces have the same method name but different behavior.

Use explicit interface implementation.

``` csharp
public interface IAdmin { void Access(); }
public interface ICustomer { void Access(); }

public class User : IAdmin, ICustomer
{
    void IAdmin.Access() => Console.WriteLine("Admin");
    void ICustomer.Access() => Console.WriteLine("Customer");
}

var user = new User();
((IAdmin)user).Access();
((ICustomer)user).Access();
```

## Scenario 8. A derived class does not need a base method. What should you do?

Reconsider the base contract. If some derived types cannot honor it, the
design may violate Liskov Substitution Principle. Split capabilities
into smaller interfaces or redesign the hierarchy instead of throwing
`NotSupportedException`.

## Scenario 9. `Bird` has `Fly()`, but Penguin cannot fly. What is the problem?

Not every bird can fly. A `Penguin` that throws from `Fly()` violates
substitutability.

``` csharp
public abstract class Bird
{
    public abstract void Eat();
}

public interface IFlyable
{
    void Fly();
}

public class Eagle : Bird, IFlyable
{
    public override void Eat() { }
    public void Fly() { }
}

public class Penguin : Bird
{
    public override void Eat() { }
}
```

This demonstrates LSP: derived types should be usable wherever the base
type is expected without breaking expected behavior.

## Scenario 10. Twenty classes implement an interface. You need to add a method. What do you consider?

1.  A required abstract member can break all implementers when rebuilt.
2.  Check whether all implementers support the new behavior.
3.  Consider a separate smaller interface.
4.  A default interface implementation may help if target runtimes
    support it.
5.  Consider versioning public contracts.

``` csharp
public interface IExportable
{
    byte[] Export();
}

public interface IExportableWithMetadata : IExportable
{
    string GetMetadata();
}
```

## Scenario 11. How do you unit-test a service that sends emails without sending real emails?

Inject an interface and supply a fake.

``` csharp
public interface IEmailSender
{
    Task SendAsync(string email, string message);
}

public class FakeEmailSender : IEmailSender
{
    public string LastEmail { get; private set; }

    public Task SendAsync(string email, string message)
    {
        LastEmail = email;
        return Task.CompletedTask;
    }
}
```

The service receives `IEmailSender`; the test injects `FakeEmailSender`.

## Scenario 12. An abstract base class has 10 methods, but one derived class supports only 6. What is wrong?

The base class may be too broad. Separate optional capabilities into
interfaces or split the base hierarchy. Do not implement unsupported
methods by throwing exceptions merely to satisfy inheritance.

## Scenario 13. An interface and class have a method with the same name. Which runs?

A public class method can implement the interface member. Calling
through either the class reference or interface reference invokes that
implementation. With explicit implementation, call through the interface
reference.

## Scenario 14. What if an interface has a default implementation and the class has a method with the same name?

The class implementation is used for the interface member when it
implements that member. Otherwise, the default interface implementation
can be used.

``` csharp
public interface ILogger
{
    void Log() => Console.WriteLine("Default");
}

public class FileLogger : ILogger
{
    public void Log() => Console.WriteLine("File logger");
}

ILogger logger = new FileLogger();
logger.Log(); // File logger
```

## Scenario 15. SQL Server, MongoDB and in-memory storage need to support the same operations. What do you use?

Define a repository/store interface if the operations form a meaningful
abstraction. Implement it for each provider and inject the required
implementation.

``` csharp
public interface IProductStore
{
    Task<Product> GetAsync(int id);
    Task SaveAsync(Product product);
}
```

Do not force radically different stores into a leaky abstraction. Model
only operations the application actually needs.

## Scenario 16. Share an algorithm but allow derived classes to customize one step. Which pattern?

Template Method, often implemented with an abstract class.

``` csharp
public abstract class DocumentProcessor
{
    public void Process()
    {
        Read();
        Validate();
        ProcessCore();
        Save();
    }

    protected virtual void Read() { }
    protected virtual void Validate() { }
    protected abstract void ProcessCore();
    protected virtual void Save() { }
}

public class PdfProcessor : DocumentProcessor
{
    protected override void ProcessCore()
    {
        Console.WriteLine("Processing PDF");
    }
}
```

The base class controls the sequence; derived classes customize a step.

## Scenario 17. A class needs shared state and also needs to be substitutable through a contract. Can you use both?

Yes. A class can inherit an abstract class and implement interfaces.

``` csharp
public interface IAuditable
{
    void Audit();
}

public abstract class Document
{
    public int Id { get; set; }

    protected Document(int id) => Id = id;

    public abstract void Open();
}

public class PdfDocument : Document, IAuditable
{
    public PdfDocument(int id) : base(id) { }
    public override void Open() => Console.WriteLine("Open PDF");
    public void Audit() => Console.WriteLine("Audit PDF");
}
```

## Scenario 18. Two implementations of the same interface are registered in ASP.NET Core DI. What happens?

The built-in DI container supports multiple registrations. Resolving a
single service normally returns the last registration. Resolving
`IEnumerable<T>` returns all registered implementations in registration
order.

``` csharp
builder.Services.AddScoped<INotificationSender, EmailSender>();
builder.Services.AddScoped<INotificationSender, SmsSender>();
```

A single `INotificationSender` normally resolves to `SmsSender`.

``` csharp
public class NotificationService
{
    public NotificationService(
        IEnumerable<INotificationSender> senders)
    {
        foreach (var sender in senders)
        {
            // Use each registered sender
        }
    }
}
```

Use a factory, strategy registry or keyed services (where supported) for
explicit runtime selection. Do not make business logic depend
accidentally on registration order.

## Scenario 19. Can DI inject an abstract class?

Yes, when it is registered against a concrete implementation.

``` csharp
builder.Services.AddScoped<ReportGeneratorBase, PdfReportGenerator>();
```

An interface is not technically required for dependency injection.

## Scenario 20. When should you avoid creating an interface?

Avoid it when it provides no meaningful abstraction, substitution point,
architectural boundary or testing value. Excessive
one-interface-per-class design adds indirection without necessarily
improving the design.

------------------------------------------------------------------------

# Part 4 -- Tricky code-output questions

## 35. What is the output?

``` csharp
public interface ITest { void Print(); }

public class Demo : ITest
{
    public void Print() => Console.WriteLine("Demo");
}

ITest obj = new Demo();
obj.Print();
```

**Answer:** `Demo`. The object is `Demo`, which implements the
interface.

## 36. What is the output?

``` csharp
public abstract class A
{
    public virtual void Show() => Console.WriteLine("A");
}

public class B : A
{
    public override void Show() => Console.WriteLine("B");
}

A obj = new B();
obj.Show();
```

**Answer:** `B`, because virtual dispatch calls the derived override.

## 37. What is the output?

``` csharp
public class A
{
    public void Show() => Console.WriteLine("A");
}

public class B : A
{
    public new void Show() => Console.WriteLine("B");
}

A obj = new B();
obj.Show();
```

**Answer:** `A`. `new` hides; it does not override. The reference type
is `A`.

## 38. Will this compile?

``` csharp
public abstract class A
{
    public abstract void Test();
}

public class B : A { }
```

**Answer:** No. `B` must implement `Test()` or itself be abstract.

## 39. Will this compile?

``` csharp
public interface IA { void Test(); }

public class A : IA
{
    public void Test() { }
}
```

**Answer:** Yes. `A` implements the interface member.

## 40. Will this compile?

``` csharp
public interface IA { void Test(); }

public class A : IA
{
    void IA.Test() { }
}

A obj = new A();
obj.Test();
```

**Answer:** No. Explicit implementation is called through `IA`:

``` csharp
IA obj = new A();
obj.Test();
```

## 41. Will this compile?

``` csharp
public abstract class A
{
    public abstract void Test()
    {
        Console.WriteLine("Hello");
    }
}
```

**Answer:** No. An abstract method has no body. Use `virtual` if it
needs a default body.

## 42. What is the output?

``` csharp
public interface IA
{
    void Print() => Console.WriteLine("Interface");
}

public class A : IA { }

IA obj = new A();
obj.Print();
```

**Answer:** `Interface`, in a C# 8+ environment supporting default
interface implementations.

------------------------------------------------------------------------

# Part 5 -- Real-world .NET design examples

## 43. Design an email and SMS notification system

``` csharp
public interface INotificationSender
{
    Task SendAsync(string recipient, string message);
}

public class EmailSender : INotificationSender
{
    public Task SendAsync(string recipient, string message)
    {
        Console.WriteLine($"Email sent to {recipient}");
        return Task.CompletedTask;
    }
}

public class SmsSender : INotificationSender
{
    public Task SendAsync(string recipient, string message)
    {
        Console.WriteLine($"SMS sent to {recipient}");
        return Task.CompletedTask;
    }
}
```

Use a notification service that depends on `INotificationSender`. Select
the implementation through DI, a factory, a strategy registry or keyed
services.

## 44. Design a PDF, Word and Excel document processor

Use an interface as the capability contract and an abstract class for
shared validation/logging/flow.

``` csharp
public interface IDocumentProcessor
{
    Task ProcessAsync(string filePath);
}

public abstract class DocumentProcessorBase : IDocumentProcessor
{
    public async Task ProcessAsync(string filePath)
    {
        ValidateFile(filePath);
        await ProcessDocumentAsync(filePath);
        LogCompletion(filePath);
    }

    protected virtual void ValidateFile(string filePath)
    {
        if (!File.Exists(filePath))
            throw new FileNotFoundException(filePath);
    }

    protected abstract Task ProcessDocumentAsync(string filePath);

    protected virtual void LogCompletion(string filePath)
    {
        Console.WriteLine($"Processed: {filePath}");
    }
}

public class PdfProcessor : DocumentProcessorBase
{
    protected override Task ProcessDocumentAsync(string filePath)
    {
        Console.WriteLine("Processing PDF");
        return Task.CompletedTask;
    }
}
```

## 45. Design a repository layer for ASP.NET MVC

``` csharp
public interface IEmployeeRepository
{
    Task<Employee> GetByIdAsync(int id);
    Task<List<Employee>> GetAllAsync();
    Task AddAsync(Employee employee);
}

public class EmployeeService
{
    private readonly IEmployeeRepository _repository;

    public EmployeeService(IEmployeeRepository repository)
    {
        _repository = repository;
    }

    public Task<Employee> GetEmployeeAsync(int id)
        => _repository.GetByIdAsync(id);
}
```

**Architecture note:** EF Core's `DbContext` already provides
repository/unit-of-work-like behavior. Do not add a generic repository
automatically if it merely duplicates EF functionality. Add an
abstraction when it gives meaningful domain operations, isolation or
testability.

------------------------------------------------------------------------

# Part 6 -- Common mistakes

1.  **"Interface cannot contain implementation."** Outdated. Default
    interface implementations exist in modern C#.
2.  **"Abstract class is always better for reuse."** No. An interface is
    often better for unrelated types sharing a capability.
3.  **"DI requires interfaces."** No. DI can inject concrete or abstract
    classes too.
4.  **"An interface cannot have properties."** It can declare
    properties.
5.  **"C# supports multiple inheritance through interfaces."** C#
    supports multiple interface implementation, not multiple class
    inheritance.
6.  **"Every class should have an interface."** No. Add abstractions
    when they provide value.
7.  **"An interface automatically makes code loosely coupled."**
    No. Consumers must avoid concrete implementation assumptions.

------------------------------------------------------------------------

# Part 7 -- Rapid-fire revision

  -----------------------------------------------------------------------
  Question                            Short answer
  ----------------------------------- -----------------------------------
  What is an interface?               A contract/capability implemented
                                      by types.

  What is an abstract class?          A non-instantiable base class with
                                      possible shared state and behavior.

  Can interface be instantiated?      No.

  Can abstract class be instantiated? No.

  Can interface have constructor?     No instance constructor.

  Can abstract class have             Yes.
  constructor?                        

  Can interface have properties?      Yes.

  Can abstract class have fields?     Yes.

  Can interface have method body?     Yes, default interface
                                      implementation in modern C#.

  Can a class implement multiple      Yes.
  interfaces?                         

  Can a class inherit multiple        No.
  classes?                            

  Can abstract class implement        Yes.
  interface?                          

  Can interface inherit another       Yes, including multiple.
  interface?                          

  Can abstract class have no abstract Yes.
  methods?                            

  What is virtual?                    Base implementation that may be
                                      overridden.

  What is abstract?                   No base implementation; concrete
                                      derived type must implement.

  What is override?                   Derived implementation of
                                      virtual/abstract member.

  What is explicit implementation?    Interface-qualified implementation
                                      called through interface reference.

  What is DIP?                        High-level and low-level modules
                                      depend on abstractions.

  What is ISP?                        Clients should not depend on
                                      methods they do not use.

  What is LSP?                        Derived types should honor the base
                                      type's expected behavior.

  Can structs implement interfaces?   Yes.

  Can DI inject abstract class?       Yes, mapped to a concrete
                                      implementation.

  Does DI require interface?          No.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Part 8 -- Polished interview answer

If asked, **"Explain the difference between an interface and an abstract
class"**, say:

"An interface defines a contract that tells us what a type should be
capable of doing. An abstract class provides a common base for related
classes and can contain both shared implementation and abstract members
that derived classes must implement.

For example, if I am developing a payment system with UPI, credit card
and net banking, I would define an `IPaymentGateway` interface because
all providers should follow the same payment contract, but their
implementations are different.

On the other hand, if I have different types of employees that share
common properties such as EmployeeId and Name, and common behavior such
as displaying employee details, I can use an abstract `Employee` class.
Each derived employee type can implement its own salary calculation.

A class can implement multiple interfaces, but it can inherit from only
one class. So I generally use interfaces for capabilities and loose
coupling, and abstract classes when related types need shared state or
implementation. Modern C# also supports default interface methods, so an
interface can provide some default behavior, but it still cannot hold
ordinary per-instance fields like an abstract class."

------------------------------------------------------------------------

# Final practice checklist

-   [ ] Explain interface vs abstract class in 60--90 seconds.
-   [ ] Write one interface with two implementations.
-   [ ] Write an abstract class with constructor, concrete method and
    abstract method.
-   [ ] Explain `abstract`, `virtual`, `override` and `new`.
-   [ ] Explain explicit interface implementation.
-   [ ] Explain multiple interfaces vs single class inheritance.
-   [ ] Explain default interface methods.
-   [ ] Explain DI and DIP using a repository or email-service example.
-   [ ] Identify ISP and LSP violations.
-   [ ] Explain how to unit-test a service with a fake dependency.
-   [ ] Explain when not to create an interface.
-   [ ] Explain how to evolve a public interface without breaking
    implementers.

**Final tip:** Do not memorize every code snippet. Understand why the
abstraction exists, what problem it solves and what trade-off it
introduces. Interviewers often change the scenario slightly to check
whether you understand the design.
