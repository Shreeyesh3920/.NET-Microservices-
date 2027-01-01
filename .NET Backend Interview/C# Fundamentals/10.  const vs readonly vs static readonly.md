# const vs readonly vs static readonly in C#

## 1. const

- When we declare a variable as `const`, we must assign its value immediately.
- Once assigned, we cannot change its value.
- If we try to change it, we get a compilation error.
- Its value must be known at compile time.

```csharp
const int age = 24;

age = 25; // Compilation error
```

## 2. readonly

- We can assign its value at the time of declaration or inside the constructor of the class.
- Once the object is created and the constructor finishes, we cannot change its value from outside the class.
- If we don't assign a value, it gets the default value. For a string, it will be `null`; for an int, it will be `0`.
- Each object can have its own different value.

```csharp
class Employee
{
    public readonly string Name;

    public Employee(string name)
    {
        Name = name;
    }
}

Employee emp1 = new Employee("Shreeyesh");
Employee emp2 = new Employee("Rahul");

Console.WriteLine(emp1.Name); // Shreeyesh
Console.WriteLine(emp2.Name); // Rahul

// emp1.Name = "Amit"; // Compilation error
```

## 3. static readonly

- `static readonly` combines two keywords: `static` and `readonly`.
- It is similar to readonly, but the main difference is that it belongs to the class instead of individual objects.
- Only one shared value exists for the entire class.
- We can assign its value at declaration or inside the static constructor.
- We don't need to create an object to access it. We can access it using the class name.
- We cannot change its value after initialization.

```csharp
class Employee
{
    public static readonly string CompanyName = "NEC";

    public readonly string Name;

    public Employee(string name)
    {
        Name = name;
    }
}

Employee emp1 = new Employee("Shreeyesh");
Employee emp2 = new Employee("Rahul");

Console.WriteLine(emp1.Name); // Shreeyesh
Console.WriteLine(emp2.Name); // Rahul

Console.WriteLine(Employee.CompanyName); // NEC

// Employee.CompanyName = "Microsoft"; // Compilation error
```

Here:
- `Name` is different for every object.
- `CompanyName` is shared by all Employee objects.
- We access `CompanyName` using the class name.

## Quick Revision

| Keyword | Where can we assign value? | Value belongs to |
|---|---|---|
| const | Declaration only | Class |
| readonly | Declaration or instance constructor | Individual object |
| static readonly | Declaration or static constructor | Entire class |

### Remember:

- `const` → Value is fixed from declaration.
- `readonly` → Value can be assigned during object initialization, then cannot be changed.
- `static readonly` → One fixed value shared by the entire class.
