# var vs dynamic in C#

Both `var` and `dynamic` are used to declare variables, but they work differently.

## 1. var

- Compiler automatically identifies the datatype during compilation.
- Once the datatype is identified, it cannot change.
- Invalid datatype assignments give compilation errors.

```csharp
var a = 10;

a = 20;       // Valid
a = "Hello";  // Compilation Error
```

**Output:**
```text
Compilation Error
```

Here, `a` is identified as `int`, so we cannot assign a string to it.

## 2. dynamic

- A variable declared using `dynamic` can hold different datatypes.
- The compiler checks dynamic operations at runtime instead of compilation time.
- Invalid operations can give runtime errors.

```csharp
dynamic a = 10;

a = "Hello";
a = true;

Console.WriteLine(a);
```

**Output:**
```text
True
```

Here, `a` can hold an integer, string or boolean value.

## 3. Difference Between var and dynamic

| Feature | var | dynamic |
|---|---|---|
| Type determination | Compile time | Actual value has a runtime type |
| Type checking | Compile time | Runtime |
| Can datatype change? | No | Yes |
| Initialization | Required | Not required |
| Invalid operation | Compilation Error | Runtime Error |

## 4. Coding Examples with Answers

### Example 1: var

```csharp
var name = "Shree";

Console.WriteLine(name);
Console.WriteLine(name.Length);
```

**Output:**
```text
Shree
5
```

### Example 2: Changing datatype using var

```csharp
var age = 24;

age = "Twenty Four";
```

**Answer:** Compilation Error.

Reason: `age` is already identified as an `int`.

### Example 3: dynamic

```csharp
dynamic value = 100;

Console.WriteLine(value);

value = "Hello";

Console.WriteLine(value);
```

**Output:**
```text
100
Hello
```

### Example 4: Invalid operation using dynamic

```csharp
dynamic name = "Shree";

Console.WriteLine(name.Length);
Console.WriteLine(name.ABC);
```

**Output:**
```text
5
```

Then a `RuntimeBinderException` occurs because `ABC` does not exist on a string.

### Example 5: var with dynamic

```csharp
dynamic b = "Hello";

var a = b;

a = 100;

Console.WriteLine(a);
```

**Output:**
```text
100
```

**Reason:** When the right-hand side is a dynamic expression, `var` infers `dynamic`, not `string`.

## 5. Quick Revision

- `var` → Compiler identifies the datatype during compilation. Datatype cannot change.
- `dynamic` → Can hold different datatypes. Operations are checked at runtime.
- `var` → Invalid assignments generally give compilation errors.
- `dynamic` → Invalid operations generally give runtime errors.
- Prefer `var` for normal coding. Use `dynamic` only when runtime binding is needed.
