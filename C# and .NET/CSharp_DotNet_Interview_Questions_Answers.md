# C# & .NET Interview Handbook — Hinglish Edition

## Part 1 — C# Fundamentals and Advanced Language Concepts (Questions 1–50)

> **Language:** Simple Hinglish with standard English technical terms. Answers are written so you can understand the concept and then explain it naturally in an interview.
>
> **Coverage:** Original question wording preserved. Each answer includes the core explanation, a practical example or mental model, and an interview-ready takeaway.

## How to study
- Pehle explanation samjho; answer word-to-word ratta mat maaro.
- Code ko khud type/run karo, phir bina dekhe explain karo.
- Interview mein definition ke baad example aur trade-off mention karo.

---
## 1. What is the difference between C# and .NET?

**Simple explanation:** C# ek programming language hai; .NET ek development platform hai. C# mein hum instructions likhte hain. .NET un instructions ko run karne ke liye runtime (CLR), base libraries aur application frameworks provide karta hai.

**Example:** `List<int>`, `HttpClient`, `File.ReadAllText()` jaise ready-made APIs .NET libraries ka part hain. Hum C# mein code likhte hain, compiler usse IL mein convert karta hai, aur .NET runtime execute karta hai.

**Interview mein bolo:** “C# is the language; .NET is the platform that provides the runtime and libraries to build and execute applications.”

---

## 2. What is CLR, and what responsibilities does it handle?

**CLR (Common Language Runtime)** .NET application ka execution engine hai. Ye compiled IL code ko run karwata hai aur common services provide karta hai: JIT compilation, memory management/GC, exception handling, type safety, threading support aur security-related runtime checks.

**Flow:** C# compiler IL + metadata banata hai. Application run hone par CLR required methods ko JIT-compile karke machine code banata hai, phir CPU us code ko execute karta hai.

**Example:** Aap `new Customer()` likhte ho; object ki managed memory allocation aur lifetime ko CLR/GC manage karte hain. Aap normally manually memory free nahi karte.

---

## 3. What are CTS and CLS?

**CTS (Common Type System)** define karta hai ki .NET mein types kaise declare, represent aur use honge—jaise `int`, `string`, classes, interfaces, structs. Isse different .NET languages ke types ek doosre ke saath work kar sakte hain.

**CLS (Common Language Specification)** CTS ka commonly usable subset/ruleset hai. Agar library CLS-compliant rules follow karti hai, toh different .NET languages ke developers usse easily consume kar sakte hain.

**Example:** C# library public API mein unsigned types expose kare toh kuch languages ke liye compatibility issue ho sakta hai. CLS-friendly API cross-language reuse ko easier banati hai.

---

## 4. What is IL (Intermediate Language)?

**IL (Intermediate Language)** woh CPU-independent instruction format hai jo C# compiler source code se generate karta hai. Isse CIL/MSIL bhi kaha jata hai. IL directly CPU execute nahi karta; CLR ka JIT compiler IL ko current machine ke native instructions mein convert karta hai.

**Example:** `int total = a + b;` ka C# code compiler ke baad IL instructions banata hai. Same IL assembly supported runtime/architecture par JIT ke through execute ho sakti hai.

**Important:** IL ke saath metadata bhi hota hai—types, methods, references aur assembly information.

---

## 5. What happens internally when you compile and execute a C# application?

**Execution flow step-by-step:**
1. Aap `.cs` files mein C# code likhte ho.
2. C# compiler syntax/type checking karta hai aur assembly (`.dll`/`.exe`) mein IL + metadata emit karta hai.
3. Runtime assembly load karta hai aur required dependencies resolve karta hai.
4. Method pehli baar execute hone par JIT us IL ko native machine code mein compile karta hai (normal JIT deployment mein).
5. CLR execution ke dauran GC, exception handling aur runtime services manage karta hai.

**Example:** `dotnet run` development workflow mein build aur run invoke karta hai; production mein prebuilt app `dotnet MyApp.dll` se chal sakti hai.

---

## 6. What is the difference between value types and reference types?

**Value type** variable ke andar value directly store karta hai; **reference type** variable object ka reference store karta hai. Value types mein `struct`, `enum`, `int`, `bool`; reference types mein `class`, `string`, arrays, delegates.

**Example:** `int a = 10; int b = a; b = 20;` se `a` 10 hi rahega. Lekin `var x = new Person(); var y = x; y.Name = "Raj";` mein `x.Name` bhi Raj dikhega, kyunki dono same object ko refer karte hain.

**Nuance:** Value type hamesha stack par aur reference type hamesha heap par hota hai—ye oversimplification hai. Storage location context par depend karti hai.

---

## 7. What is the difference between class, struct and record?

**class** reference type hai, inheritance aur identity-based behaviour ke liye useful. **struct** value type hai; small data values ke liye useful, assignment par value copy hoti hai. **record** data-centric types ke liye hai aur default value-based equality provide karta hai.

```csharp
public class UserClass { public int Id { get; set; } }
public struct Point { public int X; public int Y; }
public record UserRecord(int Id, string Name);
```

Do alag `UserRecord(1, "A")` instances value ke basis par equal ho sakte hain. Class instances default mein reference identity se compare hote hain. Struct ko generally small, immutable value ke roop mein design karna chahiye.

---

## 8. What is boxing and unboxing? What are its performance implications?

**Boxing** value type ko `object` ya implemented interface reference ke through treat karne ke liye object representation mein wrap karta hai. **Unboxing** us boxed object se original value type nikalta hai.

```csharp
int number = 10;
object boxed = number;       // boxing
int result = (int)boxed;     // unboxing
```

Boxing usually managed heap allocation create karta hai, isliye repeated boxing GC pressure aur performance cost badha sakti hai. Generic collections jaise `List<int>` use karne se old non-generic `ArrayList` ki tarah har integer box karne ki zaroorat nahi hoti.

---

## 9. What is the difference between const, readonly and static readonly?

`const` compile-time constant hota hai; value declaration ke waqt known honi chahiye aur implicitly static hota hai. `readonly` field ko declaration ya constructor mein assign kar sakte ho; phir us field ko reassign nahi kar sakte. `static readonly` ek value poori type ke liye share karta hai aur runtime par initialize ho sakta hai.

```csharp
public const int MaxRetries = 3;
public readonly Guid InstanceId;
public static readonly DateTime StartedAt = DateTime.UtcNow;
```

Public `const` library mein versioning risk hai: consumer compile time par value inline kar sakta hai. Runtime-dependent values ke liye `static readonly` better hai.

---

## 10. What is the difference between ref, out and in?

`ref`: caller ko variable pehle initialize karna hota hai; method usi variable ko read/write kar sakta hai. `out`: caller ko initialize karna zaroori nahi, lekin method return hone se pehle assign karna mandatory hai. `in`: method ko readonly reference deta hai—large structs copy avoid karne mein useful.

```csharp
void Update(ref int x) => x++;
void Create(out int x) => x = 10;
int Read(in LargeStruct value) { return value.Id; }
```

In modifiers ko tab use karo jab reference semantics ka real benefit ho; normal application code mein simple return values often clearer hote hain.

---

## 11. What is the difference between is and as?

`is` type/pattern check karta hai aur modern C# mein pattern match karke variable bhi expose kar sakta hai. `as` compatible reference/nullable type conversion try karta hai; fail hone par exception ke bajay `null` deta hai.

```csharp
if (obj is string text)
    Console.WriteLine(text.Length);

var customer = obj as Customer;
if (customer is not null) { /* use customer */ }
```

Value types ke liye `as` generally direct use nahi hota unless nullable target ho. Cast `(Customer)obj` incompatible type par `InvalidCastException` throw karta hai.

---

## 12. What is the difference between method overloading and method overriding?

**Overloading**: same method name, different parameter list; compiler call ke arguments dekhkar method select karta hai. Ye compile-time polymorphism hai. **Overriding**: derived class base class ke `virtual`/`abstract` method ka implementation replace karti hai; actual object type ke basis par runtime dispatch hota hai.

```csharp
void Print(int value) { }
void Print(string value) { } // overload

class Animal { public virtual void Speak() => Console.WriteLine("..."); }
class Dog : Animal { public override void Speak() => Console.WriteLine("Bark"); }
```

Return type alone overload distinguish nahi kar sakta.

---

## 13. What is method hiding using new?

Method hiding mein derived class `new` keyword se base class ke same-name member ko hide karti hai; ye override jaisa runtime polymorphism nahi deta. Method selection reference ke compile-time type par depend kar sakta hai.

```csharp
class Base { public void Show() => Console.WriteLine("Base"); }
class Child : Base { public new void Show() => Console.WriteLine("Child"); }

Base item = new Child();
item.Show(); // Base
```

Agar derived implementation ko base reference ke through bhi call karwana hai, toh base method `virtual` aur derived method `override` hona chahiye.

---

## 14. What is the difference between an abstract class and an interface?

**Abstract class** common state, constructors aur implemented methods share kar sakti hai; ek class sirf ek base class inherit kar sakti hai. **Interface** contract define karta hai aur class multiple interfaces implement kar sakti hai. Interface generally unrelated classes ke common capability ko represent karta hai.

```csharp
abstract class Animal { public abstract void Speak(); }
interface ILoggable { void Log(); }
```

Base class tab choose karo jab genuine shared identity/state/implementation ho. Interface tab jab caller ko capability/contract chahiye aur implementation interchangeable honi chahiye—jaise `IEmailSender`.

---

## 15. Can an interface contain implementations?

Haan. Modern C# interfaces mein method implementations, static members, static abstract members aur default implementations ho sakti hain (language/runtime version ke hisaab se).

```csharp
public interface ILogger
{
    void Log(string message);
    void LogError(string message) => Log("ERROR: " + message);
}
```

Default implementation existing interface mein naya method add karne par purane implementers ko immediately break hone se bacha sakti hai. Lekin interfaces ko large base classes jaisa mat banao; interface ka main purpose contract define karna hai.

---

## 16. What are default interface methods?

Default interface method woh method hai jiska implementation interface ke andar diya hota hai. Implementing class chahe toh apna implementation provide kar sakti hai; nahi toh default body use hoti hai.

**Why introduced?** Public interfaces evolve karte waqt naya member add karne se saare existing implementers break ho sakte the. Default method backward-compatible extension ka option deta hai.

**Example:** `IRepository` mein default `ExistsAsync()` method add karna. Lekin complex shared business logic ke liye separate service/base class zyada clear ho sakti hai.

---

## 17. What is explicit interface implementation?

Explicit interface implementation mein class interface member ko fully qualified form mein implement karti hai. Woh member class ke concrete object par directly visible nahi hota; interface reference ke through access hota hai.

```csharp
interface IPrinter { void Print(); }
class Device : IPrinter
{
    void IPrinter.Print() => Console.WriteLine("Printing");
}

var d = new Device();
// d.Print();             // compile error
((IPrinter)d).Print();    // works
```

Useful jab do interfaces mein same member name ho, ya interface-specific API ko concrete class surface se hide rakhna ho.

---

## 18. What is polymorphism? Explain compile-time and runtime polymorphism.

Polymorphism ka matlab same contract/call se different objects ka apna behaviour execute karna. **Compile-time polymorphism** mostly overloading/operator overloading se hota hai; compiler decide karta hai kaunsa method call hoga. **Runtime polymorphism** virtual/override ya interface dispatch se hota hai.

```csharp
IShape shape = new Circle();
shape.Draw(); // Circle.Draw executes
```

Benefit: caller concrete class par depend nahi karta. Naya `Rectangle` add karne par caller ka code same interface use kar sakta hai.

---

## 19. What are encapsulation, inheritance and abstraction?

**Encapsulation:** data aur us par operations ko ek unit mein rakhna, aur invalid state ko prevent karna. **Inheritance:** existing type se specialised type banana. **Abstraction:** unnecessary implementation details hide karke essential contract expose karna.

Example: `BankAccount` ka `Balance` private setter ho aur `Withdraw()` insufficient funds reject kare—encapsulation. `SavingsAccount : BankAccount` inheritance. `IRepository` se caller ko database details nahi pata—abstraction.

Interview mein in concepts ko definitions ke saath maintainability, reuse aur controlled access se connect karo.

---

## 20. What is the difference between shallow copy and deep copy?

**Shallow copy** top-level object ki copy banati hai, lekin nested reference objects ke references same reh sakte hain. **Deep copy** nested mutable objects ko bhi copy karti hai, taaki original aur copy independent ho.

```csharp
var original = new Person { Address = new Address { City = "Panvel" } };
var shallow = original.MemberwiseClone(); // illustrative: nested Address shared
```

Deep copy ka exact method object graph par depend karta hai—manual copy, copy constructor ya carefully configured serialization. Blind serialization-based cloning costly aur fragile ho sakti hai.

---

## 21. What are delegates, and how do they work internally?

Delegate ek type-safe reference hai jo kisi method ko point karta hai. Iska signature (parameters aur return type) delegate declaration se match hona chahiye. Delegate ko variable mein store, parameter ke roop mein pass aur baad mein invoke kar sakte hain.

```csharp
public delegate int Calculate(int a, int b);
Calculate operation = (a, b) => a + b;
int total = operation(4, 5);
```

Internally delegate method target/reference maintain karta hai; instance method ke liye target object bhi associated ho sakta hai. Callbacks, events aur strategy-style behaviour mein useful hai.

---

## 22. What is the difference between Func, Action and Predicate?

`Action` predefined delegate hai jo zero ya more parameters leta hai aur `void` return karta hai. `Func` parameters leta hai aur last generic type return type hota hai. `Predicate<T>` ek `T` leta hai aur `bool` return karta hai.

```csharp
Action<string> log = s => Console.WriteLine(s);
Func<int, int, int> add = (a, b) => a + b;
Predicate<int> isEven = n => n % 2 == 0;
```

Inse har callback ke liye custom delegate declare karne ki zaroorat kam hoti hai.

---

## 23. What are multicast delegates?

Multicast delegate ek hi delegate instance mein multiple methods hold kar sakta hai. Invoke karne par methods invocation list ke order mein execute hote hain.

```csharp
Action notify = SendEmail;
notify += SendSms;
notify += WriteAuditLog;
notify();
```

Agar invocation list mein method exception throw kare, normal invocation mein subsequent handlers execute nahi honge. Return value wale multicast delegates mein generally last executed handler ka return value milta hai. Independent handlers ko safely run karna ho toh invocation list manually iterate karke exceptions handle karo.

---

## 24. What is an event in C#? How is it different from a delegate?

Event delegate-based publish/subscribe mechanism hai. Delegate method references hold karta hai; event us delegate ko controlled access ke saath expose karta hai—outside class subscribers `+=`/`-=` kar sakte hain, lekin normally event ko raise nahi kar sakte.

```csharp
public event EventHandler? Saved;
protected virtual void OnSaved() => Saved?.Invoke(this, EventArgs.Empty);
```

Events UI notifications, domain notifications aur callbacks ke liye useful hain. Long-lived publisher se subscriber unsubscribe na kare toh memory leak ho sakta hai.

---

## 25. What is the difference between IEnumerable and IEnumerator?

`IEnumerable<T>` batata hai ki collection/sequence ko enumerate kiya ja sakta hai; uska `GetEnumerator()` ek `IEnumerator<T>` deta hai. `IEnumerator<T>` actual iteration state maintain karta hai: `MoveNext()` next item par move karta hai aur `Current` current item deta hai.

```csharp
IEnumerable<int> numbers = new[] { 10, 20 };
using var iterator = numbers.GetEnumerator();
while (iterator.MoveNext())
    Console.WriteLine(iterator.Current);
```

`foreach` compiler automatically enumerator acquire, loop aur dispose pattern generate karta hai.

---

## 26. What is deferred execution in LINQ?

Deferred execution ka matlab LINQ query define karne ke waqt data process nahi hota; query enumerate hone par execute hoti hai.

```csharp
var query = numbers.Where(x => x > 10); // abhi filter nahi chala
numbers.Add(30);                        // List source ho toh change visible
var result = query.ToList();            // yahan execution
```

Benefit: query composition aur unnecessary work avoid. Risk: source badal sakta hai aur same query baar-baar enumerate karne par work repeat ho sakta hai.

---

## 27. What is the difference between deferred execution and immediate execution?

Deferred execution mein query baad mein, enumeration par run hoti hai—`Where`, `Select` jaise operators. Immediate execution method call par result calculate/materialize kar deta hai—`ToList`, `ToArray`, `Count`, `First`.

**Example:** `var q = users.Where(u => u.Active);` deferred hai. `var list = q.ToList();` immediate hai aur current matching users ki list memory mein bana deta hai.

Large datasets par unnecessary `ToList()` avoid karo, especially database queries mein.

---

## 28. What is the difference between IEnumerable`<T>`{=html} and IQueryable`<T>`{=html}?

`IEnumerable<T>` sequence ko application process mein enumerate karta hai. `IQueryable<T>` expression tree represent karta hai jise provider (jaise EF Core) SQL mein translate kar sakta hai.

```csharp
IQueryable<User> query = db.Users.Where(u => u.IsActive);
var users = await query.ToListAsync();
```

EF Core mein filter SQL server par execute ho sakta hai. Agar pehle `AsEnumerable()`/`ToList()` call kar diya, uske baad ke operators application memory mein run ho sakte hain. Provider translation support bhi matter karta hai.

---

## 29. What is the difference between IQueryable`<T>`{=html} and IAsyncEnumerable`<T>`{=html}?

`IQueryable<T>` query ko expression tree ke roop mein represent karta hai, usually database provider usse SQL banata hai. `IAsyncEnumerable<T>` asynchronous streaming sequence hai—items ko `await foreach` se ek-ek karke consume kar sakte ho.

**Example:** `db.Products.AsAsyncEnumerable()` results ko asynchronously stream karne mein help kar sakta hai. IQueryable ka focus query composition/translation hai; IAsyncEnumerable ka focus asynchronous iteration hai. Async enumeration ka matlab automatically database query parallel hona nahi hai.

---

## 30. What is an expression tree?

Expression tree code ko executable delegate ke bajay data structure ke roop mein represent karta hai. Is structure ko inspect, modify ya translate kiya ja sakta hai.

```csharp
Expression<Func<Product, bool>> filter = p => p.Price > 100;
```

EF Core expression tree ko inspect karke equivalent SQL generate karne ki koshish karta hai. Normal `Func<Product,bool>` compiled code hota hai; provider uska logic reliably inspect/translate nahi kar sakta. Isliye `IQueryable.Where()` expression accept karta hai.

---

## 31. How does LINQ translate expressions into SQL?

EF Core `IQueryable` ke expression tree ko provider inspect karta hai. Query translator supported LINQ operators ko SQL representation mein convert karta hai, parameters create karta hai, phir database command execute hota hai aur rows entities/DTOs mein materialize hoti hain.

```csharp
var products = await db.Products
    .Where(p => p.Price > 100)
    .Select(p => new ProductDto(p.Id, p.Name))
    .ToListAsync();
```

Har C# method SQL mein translate nahi hota. Translation failure ya client evaluation behaviour version/operator par depend karta hai; generated SQL/logs check karo.

---

## 32. What happens when you call ToList() in the middle of a LINQ query?

LINQ query ke beech `ToList()` call karne se us point tak ki query execute hoti hai aur result memory mein list ban jata hai. Uske baad ke operators in-memory list par execute honge, database par nahi.

```csharp
var list = db.Products.ToList();       // all rows loaded
var expensive = list.Where(p => p.Price > 100);
```

Better:
```csharp
var products = await db.Products
    .Where(p => p.Price > 100)
    .ToListAsync();
```

Pehle example mein unnecessary rows network aur memory consume kar sakti hain.

---

## 33. What is the difference between Select and SelectMany?

`Select` har source item ko ek output item mein transform karta hai. `SelectMany` har source item se multiple items/sequence nikalta hai aur un sequences ko flatten karta hai.

```csharp
var names = departments.Select(d => d.Name);
var employees = departments.SelectMany(d => d.Employees);
```

Agar departments ke andar employee lists hain, `SelectMany` sab employees ki single sequence deta hai. SQL joins/one-to-many projections mein iska concept useful hai.

---

## 34. What is the difference between First, FirstOrDefault, Single and SingleOrDefault?

`First()` first matching item deta hai; item nahi mila toh exception. `FirstOrDefault()` item nahi mila toh default value (`null` for reference types) deta hai. `Single()` exactly one item expect karta hai; zero ya multiple dono par exception. `SingleOrDefault()` zero allow karta hai, lekin multiple par exception.

**Choose:** unique key lookup mein `SingleOrDefault` useful ho sakta hai; first match chahiye toh `FirstOrDefault`. `Single` uniqueness assumption ko validate bhi karta hai.

---

## 35. What are extension methods, and how does the compiler resolve them?

Extension method static method hota hai jo `this` modifier ke through kisi existing type par instance-method syntax se call ho sakta hai.

```csharp
public static class StringExtensions
{
    public static bool HasText(this string? value) =>
        !string.IsNullOrWhiteSpace(value);
}
```

Call: `"hello".HasText()`. Compiler imported namespace mein applicable static extension methods search karta hai. Extension method actual type mein add nahi hota aur normal instance member ko override nahi karta.

---

## 36. What are generics and generic constraints?

Generics se reusable, type-safe classes/methods bante hain bina `object` casts aur unnecessary boxing ke.

```csharp
public class Repository<T> where T : class
{
    public T? Find(int id) => default;
}
```

Constraints compiler ko allowed types ke baare mein guarantee dete hain: `where T : class`, `struct`, `notnull`, `new()`, base class ya interface. Example: `where T : IEntity` lagane par generic code safely `T.Id` access kar sakta hai.

---

## 37. What is covariance and contravariance in C#?

Covariance (`out`) ka matlab generic type ko more specific type se less specific type ke context mein safely use kar sakna; contravariance (`in`) iska reverse input direction hai.

```csharp
IEnumerable<string> names = new List<string>();
IEnumerable<object> objects = names; // covariance
```

`IEnumerable<out T>` sirf T produce karta hai, isliye safe. `Action<in T>` T consume karta hai, isliye contravariant. Mutable `List<T>` invariant hai, kyunki otherwise wrong type add karke type safety break ho sakti hai.

---

## 38. What is the difference between object, dynamic and var?

`var` compile-time type inference hai—compiler declaration ke right-hand side se fixed type decide karta hai. `dynamic` member binding ko runtime tak defer karta hai. `object` static base type hai; use karne se pehle cast/pattern match chahiye.

```csharp
var count = 5;       // int at compile time
object value = 5;    // object reference; cast/check required
dynamic data = 5;    // operations resolved at runtime
```

`dynamic` runtime binder errors ka risk rakhta hai; routine code mein `var` type-safe hai.

---

## 39. What are nullable reference types?

Nullable reference types C# compiler ki static analysis feature hai jo batati hai ki reference null ho sakta hai ya nahi. `string` non-null intent aur `string?` nullable intent show karta hai.

```csharp
string name = "Asha";
string? nickname = null;
Console.WriteLine(nickname?.Length);
```

Ye runtime null ko automatically prevent nahi karta; compiler warnings deta hai. Public API contracts, validation aur null checks phir bhi important hain. Nullable context project mein enable kiya ja sakta hai.

---

## 40. What are pattern matching and switch expressions?

Pattern matching se value ka type, shape ya condition check karke concise code likh sakte hain. `switch` expression multiple cases ko value produce karne ke liye useful hai.

```csharp
string Describe(object value) => value switch
{
    int n when n > 0 => "Positive number",
    string s => $"Text with {s.Length} chars",
    null => "No value",
    _ => "Other"
};
```

Patterns: type, constant, relational, property, positional, list patterns. `_` discard/fallback case hai. Exhaustive switch design readability improve karta hai.

---

## 41. What are records and how does value-based equality work?

Record data-centric type hai jisme equality default se values ke basis par hoti hai, object identity ke basis par nahi.

```csharp
public record Person(int Id, string Name);
var a = new Person(1, "Mira");
var b = new Person(1, "Mira");
Console.WriteLine(a == b); // true
```

Records `with` expression se non-destructive copy support karte hain: `var updated = a with { Name = "Riya" };`. Record class reference type hota hai; record struct value type hota hai. Nested mutable references automatically deep-copy nahi hote.

---

## 42. What are init-only setters?

`init` accessor property ko object initialization ke waqt set karne deta hai, lekin object initialize hone ke baad normal code se reassign nahi kar sakte.

```csharp
public class Product
{
    public int Id { get; init; }
    public string Name { get; init; } = "";
}
var p = new Product { Id = 1, Name = "Keyboard" };
// p.Name = "Mouse"; // compile-time error
```

Ye immutable-style models, DTOs aur configuration objects ke liye useful hai. Ye deep immutability guarantee nahi karta—property ke andar mutable object ho sakta hai.

---

## 43. What is the difference between yield return and returning a collection?

`yield return` iterator method ko ek time par ek item produce karne deta hai, bina poori collection pehle banaye.

```csharp
IEnumerable<int> GetNumbers()
{
    for (int i = 1; i <= 3; i++)
        yield return i;
}
```

Caller enumerate karega tab method incrementally execute hota hai. Large/generated sequences mein memory bachti hai. Lekin iterator ko multiple times enumerate karne se underlying work repeat ho sakta hai, aur iterator state/disposal behaviour samajhna chahiye.

---

## 44. What are iterators and how are they implemented by the compiler?

Iterator woh mechanism hai jo sequence ke items one-by-one expose karta hai. C# compiler `yield return` wale method ko state machine mein transform karta hai. Generated object current state store karta hai; `MoveNext()` next step execute karke next item provide karta hai.

**Example:** File lines read karne wala iterator poori file memory mein load kiye bina lines produce kar sakta hai. Iterator lazy hota hai; execution enumeration start hone par hoti hai.

---

## 45. What is the difference between lock, Monitor and SemaphoreSlim?

`lock` C# ka simple mutual-exclusion syntax hai; internally `Monitor.Enter/Exit` use karta hai. `Monitor` lower-level API deta hai, jaise `TryEnter` aur wait/pulse coordination. `SemaphoreSlim` limited number of callers ko enter karne deta hai aur async wait (`WaitAsync`) support karta hai.

```csharp
private readonly object _gate = new();
lock (_gate) { /* critical section */ }

await _semaphore.WaitAsync(ct);
try { /* limited concurrent work */ }
finally { _semaphore.Release(); }
```

`await` ko `lock` block ke andar use nahi kar sakte.

---

## 46. What are Span`<T>`{=html} and Memory`<T>`{=html}?

`Span<T>` contiguous memory ka lightweight view hai; array/string/buffer ke part ko copy kiye bina access karne deta hai. `Memory<T>` similar view hai lekin heap par store ho sakta hai aur async boundaries ke across retain kiya ja sakta hai.

```csharp
int[] data = { 1, 2, 3, 4 };
Span<int> middle = data.AsSpan(1, 2);
middle[0] = 20;
```

Span stack-only (`ref struct`) restrictions follow karta hai. Parsing, slicing aur high-performance buffer processing mein useful; normal code mein unnecessary complexity add mat karo.

---

## 47. What is stackalloc, and when should you avoid it?

`stackalloc` stack par small memory block allocate karta hai, commonly `Span<T>` ke saath.

```csharp
Span<int> values = stackalloc int[4];
values[0] = 10;
```

Ye heap allocation avoid kar sakta hai, lekin stack limited hota hai. Large ya user-controlled size stackalloc karna stack overflow risk hai. `stackalloc` memory method scope ke bahar survive nahi karti. Small fixed-size buffers ke liye hi use karo; otherwise array/ArrayPool better ho sakte hain.

---

## 48. What are ref structs and why do they have restrictions?

`ref struct` aisa struct hai jise compiler stack-bound safety rules ke under restrict karta hai. `Span<T>` iska common example hai. Isse managed heap par box/store karna, normal class field mein rakhna, ya unsafe lifetime escape karna generally prohibited hai (language version ke mutabik kuch newer relaxations hain).

**Why?** Span unmanaged/managed memory ke temporary region ko safely point kar sakta hai; agar woh reference lifetime se zyada survive kare toh invalid memory access ho sakta hai. Compiler restrictions is risk ko prevent karti hain.

---

## 49. What are source generators in .NET?

Source generator build time par source code inspect karke additional C# source generate karta hai. Ye Roslyn compiler platform ka feature hai. Runtime reflection se unlike, generated code compile time par available hota hai.

**Example:** Serializer generator model properties inspect karke serialization code generate kar sakta hai, jisse runtime reflection cost aur trimming/AOT issues reduce ho sakte hain.

Generators repetitive boilerplate reduce karte hain, lekin generated code debugging, diagnostics aur build complexity ko dhyan mein rakhna chahiye.

---

## 50. What is the difference between a normal method and a local function?

Normal method class/type ka member hota hai. Local function kisi method ke andar declare hota hai aur usually sirf us containing method ke scope mein accessible hota hai.

```csharp
int Calculate(int x)
{
    int Square(int n) => n * n;
    return Square(x) + 1;
}
```

Local function helper logic ko nearby rakhta hai, private class-level method banane ki zaroorat nahi. Ye outer method ke local variables capture kar sakta hai; capture se allocation/lifetime implications ho sakte hain, especially delegates banane par.

---


## Part 2 — Memory Management and Garbage Collection (Questions 51–80)

> Simple Hinglish explanations. GC/memory answers focus on what happens internally, why it matters in real APIs, and how to investigate issues in production.

---
## 51. How does Garbage Collection work in .NET?

**GC (Garbage Collector)** .NET ka automatic memory manager hai. Jab aap `new` se managed object banate ho, memory managed heap se allocate hoti hai. GC periodically check karta hai kaunse objects ab reachable nahi hain, unki memory reclaim karta hai, aur zaroorat par live objects ko compact bhi karta hai.

**Example:** Request ke dauran `new CustomerDto()` create hua. Request khatam hone ke baad agar koi reachable reference us object ko hold nahi kar raha, future GC uski memory reclaim kar sakta hai.

GC deterministic cleanup ka replacement nahi hai—file/DB connection jaise unmanaged resources ko `Dispose()` karna hota hai.

---

## 52. Explain Generation 0, Generation 1 and Generation 2.

GC objects ko age/survival ke basis par generations mein manage karta hai. **Gen 0** mein naye, short-lived objects hote hain; **Gen 1** intermediate buffer hai; **Gen 2** long-lived objects ke liye hai. Most temporary objects Gen 0 mein hi collect ho jaate hain, isliye GC ko poore heap ko har baar scan nahi karna padta.

**Example:** API request ke temporary LINQ objects Gen 0 mein collect ho sakte hain. Application-wide cache mein rakha object survive karke Gen 2 tak promote ho sakta hai. Gen 2 collection comparatively expensive hota hai.

---

## 53. What is the Large Object Heap (LOH)?

**Large Object Heap (LOH)** par large objects allocate hote hain—commonly around 85,000 bytes ya usse bade objects. Large arrays aur large strings ismein aa sakte hain. LOH ko traditionally Gen 2 collection ke saath collect kiya jata hai, kyunki large objects ko move karna expensive ho sakta hai.

**Example:** API ek 5 MB byte array mein poori uploaded file read karti hai. Frequent large allocations LOH pressure/fragmentation create kar sakti hain. Streaming ya pooled buffers use karna better ho sakta hai.

---

## 54. What is the difference between Stack and Heap?

**Stack** per-thread execution memory hai jo method calls, local values aur call frames manage karta hai. Method return hone par uska stack frame unwind hota hai. **Managed heap** objects ki memory rakhta hai; GC unki lifetime manage karta hai.

Important: “value type = stack, reference type = heap” exact rule nahi. Value type class ke field ke andar heap object ka part ho sakta hai; local reference variable stack par ho sakta hai, jabki referenced object heap par.

Interview mein storage ko type category se nahi, lifetime/context se explain karo.

---

## 55. How does the GC identify objects that can be collected?

GC object references ko roots se trace karta hai. Roots mein active thread stack/register references, static fields, GC handles aur runtime ke kuch internal references shamil ho sakte hain. Roots se reachable objects live maane jaate hain; jo reachable nahi, woh collectable hote hain.

**Example:** Static dictionary mein 1 lakh objects store hain toh GC unhe collect nahi karega, kyunki static root se reachable hain—even agar business logic unhe ab use nahi karti. Isi wajah se accidental cache growth memory leak jaisa behaviour de sakta hai.

---

## 56. What are GC roots?

**GC roots** woh starting references hain jahan se GC object graph traverse karta hai. Examples: static fields, currently executing methods ke local references, CPU registers, active handles aur runtime references.

Agar root se object tak reference chain exist karti hai, object alive hai. Isliye memory leak ka matlab sirf “GC kaam nahi kar raha” nahi; kabhi-kabhi application unwanted object ko root se reachable rakhti hai.

**Example:** Singleton service ka `List<Customer>` old requests ke objects hold kar raha hai, toh woh objects collect nahi honge.

---

## 57. What is object promotion between generations?

Object promotion tab hota hai jab object ek generation ke GC collection ke baad survive karta hai. New object Gen 0 mein hota hai; Gen 0 collection survive kare toh Gen 1, aur Gen 1 survive kare toh Gen 2 promote ho sakta hai.

Reason: GC assume karta hai ki recently created objects mostly short-lived hain, aur old objects comparatively long-lived. Isse frequent collections chhote region par efficient ho sakti hain.

**Example:** Application startup par load hua configuration/cache object long time survive karke Gen 2 mein ho sakta hai.

---

## 58. What is the difference between workstation GC and server GC?

**Workstation GC** client/desktop-style workloads ke liye tuned hota hai; latency aur responsiveness important ho sakti hai. **Server GC** server applications ke liye throughput-oriented hota hai aur multiple heaps/GC threads use kar sakta hai, available CPU cores ke according.

ASP.NET Core server deployments mein runtime configuration/environment ke basis par Server GC common choice hai, lekin actual setting deployment and runtime configuration se verify karni chahiye.

Interview point: Server GC always “better” nahi; memory footprint, CPU count, latency requirement aur workload matter karte hain.

---

## 59. What is a memory leak in a garbage-collected language?

Garbage-collected language mein memory leak tab bhi ho sakta hai jab objects logically useless hain, lekin application unke references hold kar rahi hai. GC reachable object ko free nahi karega.

**Example:** Static collection mein every request ke user/session objects add hote rahein aur remove na hon. Technically GC correct kaam kar raha hai, lekin memory continuously grow hogi.

Common causes: static collections, event subscriptions, unbounded caches, timers, long-lived closures aur objects retained by background tasks. Diagnose heap dump/object retention paths se karo.

---

## 60. How can static events cause memory leaks?

Static event ka publisher type-level long-lived hota hai. Jab instance subscriber static event ko subscribe karta hai, publisher ka delegate subscriber object ko reference hold karta hai. Subscriber ka normal scope khatam ho jaane ke baad bhi woh reachable reh sakta hai.

```csharp
SomeStaticPublisher.Changed += subscriber.HandleChanged;
// subscriber no longer used...
SomeStaticPublisher.Changed -= subscriber.HandleChanged;
```

Unsubscribe karna important hai, especially UI components, scoped services ya short-lived objects ke liye. Weak-event patterns kuch scenarios mein help karte hain, lekin explicit unsubscribe usually simplest hai.

---

## 61. What is the purpose of IDisposable?

`IDisposable` deterministic cleanup contract hai. Iska `Dispose()` method caller ko unmanaged resources ya owned disposable objects promptly release karne deta hai—jaise file handles, streams, sockets, DB connections.

```csharp
using var stream = File.OpenRead(path);
// use stream
// Dispose automatically at end of scope
```

GC managed memory reclaim karta hai, lekin file handle kab release hoga uski timing guarantee nahi karta. Isliye resources ko `using`/`Dispose` se close karo. DI container created scoped services ko scope end par dispose karta hai.

---

## 62. What is the difference between Dispose() and a finalizer?

`Dispose()` explicit cleanup hai; caller ya `using` deterministic time par invoke karta hai. **Finalizer** runtime/GC ka fallback mechanism hai jo object collect hone ke aas-paas unmanaged resource cleanup attempt kar sakta hai, lekin exact timing guaranteed nahi.

Finalizers expensive hain: object finalization queue mein ja sakta hai aur at least ek extra GC cycle survive kar sakta hai. Managed disposable fields ko finalizer se directly dispose karna generally safe nahi, kyunki unka order uncertain hai.

Prefer `SafeHandle` for native handles; finalizer tabhi jab unmanaged resource ownership genuinely ho.

---

## 63. What is the using statement and how does it work internally?

`using` statement compiler ko `try/finally` pattern generate karne deta hai, jisse scope exit par `Dispose()` call hota hai—even exception aaye tab bhi.

```csharp
using (var stream = File.OpenRead(path))
{
    // read file
}
```

Modern C# mein `using var stream = ...;` bhi use kar sakte ho; dispose current scope ke end par hoga. `await using` async-disposable resource ke liye hai. `using` object ki memory immediately free nahi karta; resource cleanup invoke karta hai.

---

## 64. What is IAsyncDisposable?

`IAsyncDisposable` asynchronous cleanup contract hai. Jab disposal ko asynchronous I/O karna pad sakta hai, `DisposeAsync()` await kar sakte ho.

```csharp
await using var resource = new AsyncResource();
// work
```

`await using` scope exit par `DisposeAsync()` await karta hai. Example: aisa resource jo shutdown par buffered data flush karta hai ya asynchronous network operation complete karta hai. Har `IDisposable` ko `IAsyncDisposable` banana zaroori nahi; sirf jab cleanup genuinely async ho.

---

## 65. What is the difference between GC.Collect() and normal automatic GC?

`GC.Collect()` manually GC collection request karta hai. Normal applications mein runtime allocation pressure, heap size aur heuristics dekhkar collection decide karta hai. Manual collection performance ko hurt kar sakta hai, kyunki unnecessary full collection pause/CPU work cause kar sakta hai.

**Example:** Har HTTP request ke end par `GC.Collect()` call karna wrong hai. Isse throughput gir sakta hai aur Gen 2 collections unnecessary badh sakte hain.

Use only for specialised, measured scenarios (e.g. controlled phase transition), and benchmark evidence ke bina call mat karo.

---

## 66. What is a pinned object?

Pinned object woh managed object hai jise GC move nahi kar sakta, usually because native code ko uska stable memory address chahiye. Pinning interop operations mein useful hai, lekin excessive/long-lived pinning heap compaction ko difficult bana sakti hai.

```csharp
fixed (byte* p = buffer)
{
    // native API uses stable pointer inside this scope
}
```

`fixed` pinning ko limited scope mein rakhta hai. Modern interop mein `Memory<T>`, `GCHandle` ya APIs designed for safe buffers ko prefer karo; pinning duration minimum rakho.

---

## 67. What is LOH fragmentation?

LOH fragmentation tab hoti hai jab large objects allocate/free hone ke baad heap mein free memory ke gaps bachte hain. Total free bytes enough lag sakte hain, lekin required contiguous block milna difficult ho sakta hai.

Common trigger: repeated large arrays with varying sizes. Mitigation: large buffers pool/reuse karo, streaming use karo, allocation size patterns reduce karo, aur memory dump/GC counters se confirm karo. LOH compaction supported scenarios mein possible hai, but blindly force karna normal fix nahi.

---

## 68. What is ArrayPool`<T>`{=html} and when would you use it?

`ArrayPool<T>` reusable arrays ka pool provide karta hai. Har operation par new large array allocate karne ke bajay `Rent()` se buffer lo aur use ke baad `Return()` karo.

```csharp
var buffer = ArrayPool<byte>.Shared.Rent(16 * 1024);
try
{
    // use only the required portion of buffer
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer, clearArray: true);
}
```

Rented array requested size se larger ho sakta hai. Return karna mandatory hai; sensitive data ho toh clearing consider karo. Pooling allocation/GC pressure reduce kar sakta hai, but complexity add karta hai.

---

## 69. What is ObjectPool`<T>`{=html}?

`ObjectPool<T>` reusable objects ka pool hai. Expensive-to-create objects ko destroy/recreate karne ke bajay reuse kiya ja sakta hai—jaise reusable buffers, builders ya expensive helper objects.

Object pool tab useful hai jab profiling prove kare ki frequent object creation costly hai aur object reset/reuse safely ho sakta hai. Har object pool beneficial nahi: retained memory badh sakti hai, stale state leak ho sakta hai, aur thread-safety/reset logic complex hota hai.

ASP.NET Core mein `Microsoft.Extensions.ObjectPool` available hai.

---

## 70. How would you investigate increasing memory consumption in production?

Production memory growth investigate karne ka practical process:
1. `dotnet-counters` se working set, GC heap size, allocation rate, Gen 2 collections aur LOH size monitor karo.
2. `dotnet-gcdump` ya process dump collect karke `dotnet-dump`/profiler mein largest types aur retention paths dekho.
3. Check karo memory live objects ki wajah se hai ya native/unmanaged memory ki.
4. Suspect static collections, caches, event subscriptions, timers, buffers aur request retention.
5. Fix ke baad same traffic profile mein before/after compare karo.

Sirf process memory high dekhkar GC ko blame mat karo.

---

## 71. Can an object be alive even when there are no obvious references to it?

Haan. Object ke direct obvious variable references na dikhne par bhi woh alive ho sakta hai, kyunki indirect reference chain ya runtime root us tak pahunch sakta hai.

**Example:** `SingletonService -> Cache -> Customer -> Address` chain. Code mein local `customer` variable nahi hai, lekin singleton cache object ko hold kar raha hai.

Async state machine, closures, event delegates, static fields aur active tasks hidden retention create kar sakte hain. Memory profiler mein “Path to GC root” dekhna useful hai.

---

## 72. What is the difference between weak references and strong references?

**Strong reference** object ko reachable rakhta hai; jab tak strong reference chain exist karti hai, GC object collect nahi karega. **WeakReference** object ko observe karne deta hai bina uski lifetime forcefully extend kiye.

```csharp
var weak = new WeakReference<MyObject>(obj);
if (weak.TryGetTarget(out var target))
{
    // object is still alive
}
```

Weak references cache scenarios mein useful ho sakte hain, but cache correctness ke liye unpar depend mat karo—GC kab object collect karega guaranteed nahi.

---

## 73. How do finalization queues work?

Finalizable object ko GC unreachable detect karta hai, lekin immediately memory reclaim karne ke bajay finalization queue/finalizer processing path mein schedule karta hai. Finalizer thread object ka finalizer execute karta hai. Uske baad object future GC mein reclaim ho sakta hai.

Isliye finalizable object at least ek extra collection cycle survive kar sakta hai aur cleanup delayed hoti hai. Finalizers ko fast, non-blocking aur exception-safe rakhna chahiye. Most application classes ko finalizer ki zaroorat nahi; `SafeHandle` prefer karo.

---

## 74. What is the difference between GC.SuppressFinalize() and GC.KeepAlive()?

`GC.SuppressFinalize(this)` GC ko batata hai ki object ka finalizer execute karne ki zaroorat nahi—commonly `Dispose()` successful cleanup ke baad call hota hai. Isse finalization overhead avoid hota hai.

`GC.KeepAlive(obj)` ensure karta hai ki given object current point tak GC ke liye alive maana jaye, even if JIT otherwise uska last use pehle consider kare.

Dono unrelated purposes serve karte hain: one finalization suppress karta hai, second lifetime ko specific code point tak extend karta hai.

---

## 75. How would excessive object allocation affect application throughput?

Excessive allocation se GC frequently run hota hai. GC CPU time consume karta hai aur kuch collection modes mein application threads pause ho sakte hain. Result: higher latency, lower throughput aur p95/p99 response time spikes.

**Example:** API har record ke liye unnecessary temporary lists/strings create karti hai. 10,000 requests per second par small per-request allocation bhi huge total allocation rate ban sakti hai.

Profile first; then avoid repeated materialization, use streaming/projection, reduce temporary strings, and pool buffers only where measurements justify it.

---

## 76. How can boxing increase GC pressure?

Boxing value type ko object/interface reference ke form mein wrap karta hai. Is process mein allocation ho sakti hai; high-frequency boxing temporary objects aur GC work increase kar sakta hai.

```csharp
int id = 42;
object value = id; // boxing
```

Non-generic APIs, `object`-based logging/formatting, interface conversions aur value-type enumeration patterns boxing trigger kar sakte hain. Generics (`List<int>`) and strongly typed APIs prefer karo. Profiling mein allocation call stacks se boxing identify kar sakte ho.

---

## 77. How would you identify LOH allocation issues?

LOH issue identify karne ke liye GC counters mein LOH size/allocation trends dekho, allocation profiler se large array/string creation call stacks identify karo, aur memory dump mein large object types inspect karo. Check karo large allocations frequent hain ya retained hain.

Typical culprit: large file uploads ko full byte array mein read karna, huge JSON serialization buffers, image processing arrays. Streaming (`Stream`), chunked processing aur `ArrayPool<byte>` evaluate karo. Fix ke baad LOH size, Gen 2 GC frequency aur latency compare karo.

---

## 78. What is the difference between latency mode and throughput-oriented GC?

GC latency modes collection behaviour ko application ki responsiveness requirement ke according tune karte hain. Throughput-oriented mode zyada work per time complete karne ko optimise karta hai; low-latency modes certain periods mein blocking collections avoid/reduce karne ki koshish karte hain, potentially memory use badhakar.

Example: interactive app ke short critical UI phase mein low-latency mode useful ho sakta hai. Web server par blindly low latency set karna memory pressure create kar sakta hai. Default GC behaviour usually best starting point hai; tune only after profiling.

---

## 79. How does Span`<T>`{=html} help reduce allocations?

`Span<T>` existing contiguous memory ka slice/view provide karta hai, bina new array allocate ya data copy kiye.

```csharp
string input = "ID:12345";
ReadOnlySpan<char> digits = input.AsSpan(3);
```

Parsing logic span ke selected characters directly inspect kar sakti hai. Isse temporary substring allocations avoid ho sakte hain. Span stack-only hai, isliye async method ke across normally retain nahi kar sakte; async boundary ke across `Memory<T>` use karo. Performance gain ko benchmark se verify karo.

---

## 80. How would you optimize an allocation-heavy API without sacrificing maintainability?

Allocation-heavy API optimize karne ka sensible approach:
1. Benchmark/profile se identify karo kaunse endpoint aur call stacks allocations create kar rahe hain.
2. DTO projection use karo; unnecessary EF entities/navigation graphs load mat karo.
3. Large data ko stream/page karo; huge `ToList()` avoid karo.
4. Repeated string concatenation/serialization buffers aur boxing inspect karo.
5. `ArrayPool<T>`/`ObjectPool<T>` only hot paths mein measurement ke baad use karo.
6. Tests + load test se correctness, throughput, allocations/request aur p95 latency compare karo.

Goal “zero allocations” nahi; maintainable code ke saath meaningful reduction hai.

---


## Part 3 — Async, Tasks and Multithreading (Questions 81–120)

> Async/await, Task, ThreadPool, concurrency, cancellation and production troubleshooting. Hinglish explanation ke saath practical C# patterns included hain.

---
## 81. What is the difference between synchronous and asynchronous programming?

Synchronous code mein caller operation complete hone tak wait karta hai; agar operation slow hai toh current thread block ho sakta hai. Asynchronous code operation start karke caller ko await karne deta hai. I/O wait ke dauran thread ko block rakhna zaroori nahi hota.

**Example:** `File.ReadAllText()` synchronous call hai; `await File.ReadAllTextAsync()` asynchronous I/O use karta hai.

Async ka main benefit I/O-bound server workloads mein thread scalability hai—not automatically faster CPU execution.

---

## 82. What is the difference between a Task and a Thread?

**Thread** OS/runtime scheduling unit hai jisme instructions execute hoti hain. **Task** ek abstraction hai jo future mein complete hone wale operation/result ko represent karta hai. Task kisi dedicated thread ke equal nahi hota.

```csharp
Task<string> task = httpClient.GetStringAsync(url);
string body = await task;
```

Network response wait karte waqt dedicated thread block nahi hona chahiye. Task completion ko represent karta hai; underlying implementation I/O completion, ThreadPool work ya other mechanism use kar sakti hai.

---

## 83. Does async/await create a new thread?

Nahi. `async`/`await` khud automatically new thread create nahi karta. Ye compiler ko asynchronous method ka state machine generate karne deta hai. Jab method incomplete Task await karta hai, method return ho sakta hai; operation complete hone par continuation resume hoti hai.

**Example:** `await httpClient.GetAsync(url)` network I/O wait karta hai; usually extra thread create karne ki zaroorat nahi. CPU-heavy work ko background thread par run karna ho toh suitable case mein `Task.Run()` use kar sakte ho.

---

## 84. How does the compiler transform an async method?

Compiler `async` method ko state machine mein transform karta hai. Method ka code await points ke around split hota hai. Agar awaited task already complete hai toh execution synchronously continue ho sakti hai; otherwise state save hoti hai aur method caller ko incomplete Task return karta hai. Task complete hone par continuation remaining code resume karti hai.

Isliye `async` method ka return type `Task`, `Task<T>` ya supported async return type hota hai. `async void` mainly event handlers ke liye reserve karo.

---

## 85. What is a Task state machine?

Task state machine compiler-generated structure hai jo async method ka state maintain karti hai. Ismein current state, awaiter aur method ke locals jo await ke across survive karne chahiye, store ho sakte hain.

**Mental model:** `await` par method “pause” hota hai, state save hoti hai aur caller ko control wapas milta hai. Awaited operation complete hone par continuation saved state se aage chalti hai. Ye necessarily same thread par resume ho, aisa universal guarantee nahi.

---

## 86. What is the difference between Task, Task`<T>`{=html} and ValueTask`<T>`{=html}?

`Task` future completion represent karta hai, bina result ke. `Task<T>` completion ke saath `T` result deta hai. `ValueTask<T>` ek value-type wrapper hai jo result synchronously available hone par allocation avoid karne mein help kar sakta hai, while still supporting asynchronous completion.

```csharp
Task SaveAsync();
Task<Product> GetAsync();
ValueTask<int> TryReadAsync();
```

Default choice `Task`/`Task<T>` rakho. `ValueTask<T>` advanced optimization hai aur consumption restrictions/complexity laata hai.

---

## 87. When should you use ValueTask instead of Task?

`ValueTask<T>` tab consider karo jab method frequently synchronously complete hota hai (e.g. cache hit) aur profiling show kare ki `Task<T>` allocations meaningful cost hain.

**Example:** In-memory cache se value immediately milti hai, lekin cache miss par async fetch hota hai. `ValueTask<T>` sync result ko wrap kar sakta hai.

Caution: ValueTask ko generally ek baar await/consume karo; repeatedly await/store/combine karna Task se zyada tricky hai. Pehle benchmark karo—normal APIs ke liye Task simpler aur preferred hai.

---

## 88. What happens when you call .Result or .Wait() on an asynchronous operation?

`.Result` aur `.Wait()` asynchronous Task ko synchronously block kar dete hain. Agar completion ke liye continuation ko wahi blocked context/thread chahiye, deadlock ho sakta hai. Server par blocking ThreadPool threads occupy karta hai aur throughput reduce kar sakta hai.

Bad:
```csharp
var user = GetUserAsync().Result;
```
Better:
```csharp
var user = await GetUserAsync();
```

Async call chain ko end-to-end async rakho. Sync entry point unavoidable ho toh design carefully karo; `.Result` ko quick fix mat banao.

---

## 89. What is sync-over-async?

Sync-over-async ka matlab asynchronous operation ko synchronous tarike se block karke wait karna—jaise `.Result`, `.Wait()` ya `GetAwaiter().GetResult()`.

Isse thread blocked rehta hai jabki I/O complete hone ka wait hai. High-load ASP.NET Core app mein ThreadPool starvation, request queueing aur latency spikes ho sakte hain. Kuch environments mein SynchronizationContext deadlock bhi possible hai.

Correct approach: caller method ko async banao aur `await` use karo. Legacy boundary par sync bridge unavoidable ho toh carefully isolate aur test karo.

---

## 90. What is a deadlock in asynchronous programming?

Async deadlock common case mein tab hota hai jab method async operation ko synchronously block kar deta hai aur continuation ko us context par resume hona hota hai jo blocked hai.

Classic UI/old ASP.NET example: UI thread `.Result` se block; awaited continuation UI SynchronizationContext par schedule; UI thread free nahi, so deadlock. ASP.NET Core mein default SynchronizationContext nahi hota, lekin blocking phir bhi ThreadPool starvation cause kar sakta hai.

Solution: async all the way, `.Result` avoid; library code mein context capture requirement samajhkar `ConfigureAwait(false)` use karo.

---

## 91. What is ConfigureAwait(false)?

`ConfigureAwait(false)` await continuation ko captured SynchronizationContext par resume karne ki requirement remove karta hai. Library code jo UI/request context par depend nahi karta, usmein unnecessary context capture avoid karne ke liye use ho sakta hai.

```csharp
var data = await stream.ReadAsync(buffer).ConfigureAwait(false);
```

ASP.NET Core mein default SynchronizationContext generally absent hota hai, isliye classic ASP.NET/UI wala benefit often relevant nahi. `ConfigureAwait(false)` thread switch force nahi karta; sirf context capture behaviour affect karta hai.

---

## 92. What is SynchronizationContext?

`SynchronizationContext` abstraction hai jo decide kar sakta hai ki asynchronous continuation kis context par post/resume ho—e.g. UI thread par. UI frameworks mein controls ko UI thread se hi update karna hota hai, isliye context important hai.

ASP.NET Core request processing normally custom SynchronizationContext use nahi karta. Isliye har await par same request thread par wapas aana required nahi. `ConfigureAwait(false)` context capture suppress kar sakta hai in environments where one exists.

---

## 93. What is TaskScheduler?

`TaskScheduler` Tasks ko execute karne ke liye scheduling policy provide karta hai. Default scheduler usually ThreadPool par tasks schedule karta hai. Custom scheduler execution ko serialize, limit ya special environment mein route kar sakta hai.

`SynchronizationContext` aur `TaskScheduler` related but same nahi: SynchronizationContext context-specific posting abstraction hai; TaskScheduler Task execution scheduling control karta hai. Most ASP.NET Core applications mein custom scheduler ki zaroorat nahi hoti.

---

## 94. What is the difference between Task.Run() and directly awaiting an asynchronous method?

Direct async API ko await karna I/O-bound operation ke liye preferred hai. `Task.Run()` ThreadPool par delegate queue karta hai; ye CPU-bound work ko request thread se offload kar sakta hai, lekin extra scheduling overhead bhi hai.

```csharp
await httpClient.GetAsync(url);             // async I/O
var result = await Task.Run(() => CpuWork()); // CPU-bound offload
```

ASP.NET Core mein har I/O call ko `Task.Run()` mein wrap mat karo; underlying API already async ho toh unnecessary thread usage hoga.

---

## 95. What is the difference between CPU-bound and I/O-bound operations?

**I/O-bound** operation external resource ka wait karta hai—HTTP, SQL, file, Redis. Async I/O se wait ke dauran thread release ho sakta hai. **CPU-bound** operation processor time consume karta hai—image resize, encryption, large calculations.

I/O-bound: `await db.Products.ToListAsync()`. CPU-bound: image resize/complex calculation. CPU work ko parallel karna useful ho sakta hai, lekin CPU cores limited hain; excessive parallel tasks throughput ko hurt kar sakte hain.

---

## 96. What is the ThreadPool?

ThreadPool reusable worker threads ka pool hai jise .NET tasks, timers, async continuations aur other work ke liye use karta hai. Har operation ke liye naya OS thread create karne ke bajay existing workers reuse hote hain.

ThreadPool thread injection/retirement ko workload ke according manage karta hai. Agar application workers ko `.Result`, locks ya long blocking operations se occupy kar de, new work delay ho sakta hai—isse starvation kehte hain.

---

## 97. What is ThreadPool starvation?

ThreadPool starvation tab hoti hai jab queued work available hota hai lekin free worker threads insufficient hote hain. Common cause sync-over-async, blocking I/O, long locks ya excessive CPU work.

**Symptoms:** Request latency badhti hai, requests queue hoti hain, CPU low/normal ho sakta hai, ThreadPool queue length aur thread count rise kar sakte hain.

Investigate using `dotnet-counters`, traces and stack dumps. Fix blocking calls, make I/O async, bound concurrency and reduce long critical sections. Sirf min thread count increase karna root cause fix nahi.

---

## 98. What is the difference between Task.WhenAll() and Task.WhenAny()?

`Task.WhenAll()` tab complete hota hai jab saare supplied tasks complete ho jaate hain. `Task.WhenAny()` pehle complete hone wale task ko return karta hai; baaki tasks automatically cancel nahi hote.

```csharp
await Task.WhenAll(call1, call2, call3);

Task<string> first = await Task.WhenAny(call1, call2);
```

WhenAny timeout/racing scenarios mein useful hai, but losing task ko cancel karne ke liye CancellationTokenSource use karo. WhenAll independent operations ko concurrently await karne ka common pattern hai.

---

## 99. How does Task.WhenAll() handle multiple exceptions?

Agar `Task.WhenAll()` ke multiple tasks fail hote hain, returned Task faulted hota hai aur exceptions aggregate form mein associated hoti hain. `await Task.WhenAll(...)` usually ek exception throw karta hai; full exception set `task.Exception` ke `AggregateException` mein inspect kiya ja sakta hai.

```csharp
var all = Task.WhenAll(tasks);
try { await all; }
catch
{
    var failures = all.Exception?.Flatten().InnerExceptions;
}
```

Tasks complete hone ka wait hota hai; WhenAll fail hone par baaki tasks automatically stop nahi hote.

---

## 100. What is CancellationToken?

`CancellationToken` cooperative cancellation signal pass karta hai. Caller `CancellationTokenSource.Cancel()` call karta hai; callee token check karta hai ya token-aware API ko pass karta hai, phir gracefully operation stop kar sakta hai.

```csharp
public async Task<Product?> GetAsync(int id, CancellationToken ct)
{
    return await db.Products.FirstOrDefaultAsync(p => p.Id == id, ct);
}
```

Token khud thread ko forcefully kill nahi karta. Cancellation request hai; code/dependency ko cooperate karna hota hai.

---

## 101. How does cooperative cancellation work?

Cooperative cancellation mein caller cancellation request signal karta hai, aur operation safe points par token observe karke stop hota hai. `ThrowIfCancellationRequested()` exception throw kar sakta hai; async APIs token accept karke internal wait cancel kar sakti hain.

```csharp
for (int i = 0; i < items.Count; i++)
{
    ct.ThrowIfCancellationRequested();
    await ProcessAsync(items[i], ct);
}
```

Cleanup `finally`/`using` se karo. Cancellation ko normal error ke jaise log karne se avoid karo jab caller ne intentionally cancel kiya ho.

---

## 102. What happens if a method ignores a cancellation token?

Agar method token ignore karta hai, caller cancel request bhej sakta hai lekin method apna kaam continue karega jab tak naturally complete na ho. Request disconnect hone ke baad bhi downstream DB/HTTP work chal sakta hai, resources consume kar sakta hai.

Fix: token ko controller se service, repository aur `HttpClient`/EF Core tak propagate karo; long loops mein periodically check karo. Third-party API cancellation support nahi karti toh operation immediately stop karna possible nahi ho sakta—timeout aur bounded execution use karo.

---

## 103. What is a race condition?

Race condition tab hoti hai jab result execution timing/order par depend kare, especially multiple threads same shared state ko unsafely read/write kar rahe hon.

Example: balance 100 hai; do threads simultaneously 80 read karte hain, dono 10 deduct karte hain, aur final balance 90 ho sakta hai instead of 80. Isse lost update kehte hain.

Protection: lock/SemaphoreSlim for in-process shared state; database transaction, atomic SQL update ya optimistic concurrency for multi-instance applications.

---

## 104. What is a thread-safe application?

Thread-safe application ka matlab concurrent threads ke use ke bawajood shared state consistent/correct rahe. Thread safety sirf collection type se guarantee nahi hoti; compound operations bhi atomic/synchronised hone chahiye.

`ConcurrentDictionary` individual operations thread-safe banata hai, lekin “check then add” multi-step business operation ko automatically atomic nahi banata. `lock`, Interlocked, immutable state ya database concurrency controls choose karo based on scope. Shared mutable state minimise karna often simplest design hai.

---

## 105. What is the difference between lock and SemaphoreSlim?

`lock` ek time par sirf ek thread ko critical section enter karne deta hai; synchronous code ke liye suitable. `SemaphoreSlim` ek ya multiple permits allow karta hai aur `WaitAsync()` support karta hai, so async workflows mein useful.

```csharp
await semaphore.WaitAsync(ct);
try { await CallDependencyAsync(ct); }
finally { semaphore.Release(); }
```

`lock` ke andar `await` nahi kar sakte. Cross-process coordination ke liye in-process lock enough nahi; shared DB/Redis coordination ya atomic operation chahiye.

---

## 106. What is a deadlock in multithreaded programming?

Multithreaded deadlock tab hota hai jab threads ek doosre ke held locks/resources ka wait karte rehte hain, aur koi progress nahi hoti.

Example: Thread A lock1 hold karke lock2 wait karta hai; Thread B lock2 hold karke lock1 wait karta hai. Dono stuck.

Prevention: locks ko consistent order mein acquire karo, critical section short rakho, nested locks avoid karo, timeout/try-lock consider karo. Production mein dump se blocked thread stacks aur lock ownership analyse karo.

---

## 107. What is the difference between parallelism and concurrency?

**Concurrency** multiple operations ke progress ko overlapping manner mein manage karna hai; woh same time par execute hon zaroori nahi. **Parallelism** multiple operations literally same time par multiple CPU cores par execute hote hain.

Async I/O concurrency example: 100 HTTP requests await ho sakti hain bina 100 threads block kiye. Parallelism example: 4 CPU-heavy calculations 4 cores par run ho sakti hain.

I/O-bound workloads mein async concurrency; CPU-bound workloads mein measured parallelism use karo.

---

## 108. What is Parallel.ForEachAsync()?

`Parallel.ForEachAsync()` collection items ko asynchronous delegate ke through process karta hai aur maximum parallel operations configure karne deta hai.

```csharp
await Parallel.ForEachAsync(items,
    new ParallelOptions { MaxDegreeOfParallelism = 5, CancellationToken = ct },
    async (item, token) => await ProcessAsync(item, token));
```

Ye 10,000 items ko ek saath fire karne se better controlled concurrency deta hai. Degree ko DB connection pool, downstream rate limits aur server capacity ke according set karo.

---

## 109. What is a producer-consumer pattern?

Producer-consumer pattern mein producer work/items create karta hai aur consumer unhe process karta hai. Dono ke beech queue/buffer decoupling provide karta hai.

Example: API incoming image-processing jobs ko bounded `Channel<WorkItem>` mein enqueue karti hai; background worker channel se items read karke process karta hai. Bounded capacity backpressure create karti hai—queue full ho toh producer wait/reject kar sakta hai.

Production mein durable work chahiye toh in-memory Channel ke bajay RabbitMQ/Azure Service Bus jaise broker consider karo.

---

## 110. How would you limit the number of concurrent API calls?

Concurrent API calls limit karne ke liye `SemaphoreSlim` ya `Parallel.ForEachAsync` use kar sakte ho.

```csharp
using var semaphore = new SemaphoreSlim(10);
var tasks = urls.Select(async url =>
{
    await semaphore.WaitAsync(ct);
    try { await client.GetAsync(url, ct); }
    finally { semaphore.Release(); }
});
await Task.WhenAll(tasks);
```

Ye ek process ke andar limit apply karta hai. Multiple app instances par global limit chahiye toh gateway/distributed rate limiter/shared coordination use karo.

---

## 111. Your API suddenly experiences high CPU usage and increasing request latency. How would you investigate ThreadPool starvation?

High CPU + latency mein ThreadPool starvation ka evidence collect karo; CPU high alone starvation prove nahi karta. `dotnet-counters monitor System.Runtime` se ThreadPool thread count, queue length, completed work items, CPU aur allocation/GC metrics dekho. `dotnet-trace`/dump se worker stacks inspect karo.

Common cause: `.Result`/`.Wait()`, sync database/HTTP calls, long-running work on ThreadPool, lock contention. Fix async I/O, remove blocking, bound CPU work and shorten locks. Before/after load test se verify karo.

---

## 112. You have 10 independent API calls. How would you execute them concurrently without creating unnecessary threads?

10 independent I/O calls ko sequential await karoge toh total latency roughly calls ke wait times ka sum ho sakti hai. Tasks start karke `Task.WhenAll` use karo:

```csharp
var tasks = ids.Select(id => client.GetProductAsync(id, ct));
Product[] products = await Task.WhenAll(tasks);
```

Har call ko `Task.Run()` mein wrap karne ki zaroorat nahi; HTTP client already async hai. Agar number large/variable hai, concurrency limit lagao. Also decide failure behaviour: one call fail ho toh full operation fail kare ya partial results acceptable hain.

---

## 113. One task fails inside Task.WhenAll(). What happens to the remaining tasks?

`Task.WhenAll()` supplied tasks ke complete hone ka wait karta hai. Ek task fail ho jaye toh baaki tasks automatically cancel nahi hote; woh run karte rehte hain until completion/cancellation. Final WhenAll task faulted hota hai.

Agar fail-fast behaviour chahiye, linked `CancellationTokenSource` use karke failure par cancellation request bhejo, aur operations ko token respect karna hoga. Har task ka exception observe karo. External side effects (payments/writes) ke liye cancellation alone rollback guarantee nahi deta.

---

## 114. Your application processes 10,000 records. How would you process them concurrently while limiting database connections?

10,000 records ko bounded batches mein process karo; sab tasks ek saath create mat karo. `Parallel.ForEachAsync` with `MaxDegreeOfParallelism`, `Channel<T>` with fixed consumers, ya paging + worker pattern use kar sakte ho.

Concurrency limit DB connection pool aur SQL capacity ke according choose karo. EF Core `DbContext` thread-safe nahi hai—parallel tasks ke beech same context share mat karo; per operation scope/context create karo. Batch size, retry policy, cancellation aur partial failure handling define karo.

---

## 115. Two threads simultaneously update the same account balance. How would you prevent inconsistent data?

Agar balance same process ke memory mein shared hai toh critical read-modify-write operation ko lock/Interlocked strategy se protect karna hoga. Lekin real banking/account data DB mein hota hai aur multiple app instances ho sakte hain; local lock enough nahi.

Database transaction + atomic update use karo, e.g. `UPDATE Accounts SET Balance = Balance - @amount WHERE Id = @id AND Balance >= @amount`; affected rows check karo. Optimistic concurrency (`rowversion`) bhi option hai. Business invariant database mein enforce hona chahiye.

---

## 116. Your API receives a cancellation request, but a downstream HTTP request continues running. How would you fix it?

Cancellation token ko inbound request se downstream HTTP call tak pass karo:

```csharp
public Task<User?> GetUserAsync(int id, CancellationToken ct) =>
    _httpClient.GetFromJsonAsync<User>($"/users/{id}", ct);
```

Controller action ka `CancellationToken` ASP.NET Core request cancellation se link ho sakta hai. Ensure custom service method token accept kare aur `HttpClient` API ko pass kare. Agar downstream library token ignore karti hai, timeout set karo aur operation ko bounded rakho. Cancellation exception ko expected cancellation ke roop mein handle karo.

---

## 117. How would you implement a background worker that processes messages without blocking incoming HTTP requests?

HTTP request ke andar long-running message processing mat karo. Request validate/persist karke durable broker (RabbitMQ, Azure Service Bus) par message publish kare aur accepted response return kare. `BackgroundService`/worker queue se messages consume kare.

Worker mein DI scope per message create karo (e.g. `IServiceScopeFactory`) because hosted service singleton hota hai, while `DbContext` scoped hai. Ack message only after successful processing; transient failure retry, poison message dead-letter. Processing idempotent rakho because message redelivery possible hai.

---

## 118. How would you troubleshoot a deadlock that occurs only occasionally in production?

Occasional production deadlock diagnose karne ke liye time of incident par process dump/trace collect karo, thread stacks aur lock waits inspect karo. Correlation IDs se affected requests link karo; application logs mein lock acquisition order/timing add karna useful ho sakta hai.

Look for opposite lock acquisition order, sync-over-async, locks held during I/O and callbacks while holding locks. Reproduce with stress/concurrency tests. Fix lock ordering, reduce critical sections, avoid holding locks across `await`/network calls. Production dump mein sensitive data handling ka dhyan rakho.

---

## 119. When would you use Channel`<T>`{=html} instead of ConcurrentQueue`<T>`{=html}?

`ConcurrentQueue<T>` thread-safe FIFO queue hai, lekin built-in bounded capacity, async wait aur backpressure provide nahi karti. `Channel<T>` producer-consumer coordination ke liye designed hai: bounded/unbounded capacity, async read/write, completion and cancellation support.

Use `ConcurrentQueue` jab simple in-memory thread-safe queue chahiye aur caller khud signalling/capacity manage kare. Use `Channel<T>` jab asynchronous producer-consumer pipeline aur backpressure chahiye. Dono process memory mein hain; process crash par queued items lost ho sakte hain.

---

## 120. How would you implement a thread-safe singleton without introducing unnecessary locking?

Modern .NET mein simplest thread-safe singleton often DI container ka singleton lifetime hai:

```csharp
services.AddSingleton<ReportCache>();
```

Agar language-level singleton class chahiye, static readonly field initialization thread-safe hoti hai:

```csharp
public sealed class AppConfig
{
    public static AppConfig Instance { get; } = new();
    private AppConfig() { }
}
```

`Lazy<T>` bhi thread-safe lazy initialization provide karta hai. ASP.NET Core mein DI prefer karo, kyunki dependencies, testing aur lifetime management container handle karta hai.

---
