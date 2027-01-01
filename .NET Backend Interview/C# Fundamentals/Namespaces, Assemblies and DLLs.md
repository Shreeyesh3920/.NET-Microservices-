# Namespaces, Assemblies and DLLs in C#

## 1. Namespace

A **Namespace** is used to logically organize related classes, interfaces, structs, and other types in C#.

It helps avoid naming conflicts and keeps code organized.

### Example

```csharp
namespace DocProtector.Controllers
{
    public class UserController
    {
        public void GetUsers()
        {
            Console.WriteLine("Getting users...");
        }
    }
}
```

Here:
- `DocProtector.Controllers` is the namespace.
- `UserController` is a class inside that namespace.
- Namespace helps us organize classes based on their purpose.

We can use the `using` keyword to access types from another namespace.

```csharp
using DocProtector.Controllers;

UserController controller = new UserController();
```

**Remember:** Namespace is a logical organization. It is not a physical file or folder.

---

## 2. Assembly

An **Assembly** is a compiled unit of a .NET application.

When we build a C# project, the C# compiler converts our source code into Intermediate Language (IL) and generates an assembly.

An assembly contains:

- IL code
- Metadata (information about classes, methods, properties, etc.)
- Assembly Manifest (information about the assembly, its identity and references)

### Example

Suppose we have a project named `DocProtector`.

After building the project, we get:

```text
DocProtector.dll
```

This `DocProtector.dll` is a .NET Assembly.

An assembly can contain:
- Multiple namespaces
- Multiple classes
- Methods and other types

**Remember:** Assembly is the compiled unit of a .NET application.

---

## 3. DLL (Dynamic Link Library)

DLL stands for **Dynamic Link Library**.

It is a file format used to store code and other resources that can be used by applications.

In .NET, a DLL commonly contains a .NET Assembly.

Example:

```text
DocProtector.dll
```

In this example:
- `DocProtector.dll` is the physical DLL file.
- It is also a .NET Assembly because it contains compiled .NET code, metadata and manifest.

A DLL can also be a native DLL created using languages like C++. Such a DLL is not necessarily a .NET Assembly.

**Remember:** DLL is a file format. A .NET DLL is commonly used to store a .NET Assembly.

---

## 4. Where are DLL and Assembly Generated?

When we build a .NET project in Visual Studio, the output is generally generated inside the `bin` folder.

Example:

```text
DocProtector/
│
├── Controllers/
├── Models/
├── Program.cs
├── DocProtector.csproj
│
├── bin/
│   └── Debug/
│       └── net8.0/
│           ├── DocProtector.dll
│           └── DocProtector.exe
│
└── obj/
```

### What is the bin folder?

- Contains the final build output.
- Contains the compiled assembly (`.dll`).
- May also contain an executable app host (`.exe`) for an application.

### What is the obj folder?

- Contains intermediate files generated during the build process.
- Used by the build system.
- Not normally where we look for the final application output.

---

## 5. What Did We See in ILDASM?

We opened `DocProtector.dll` in ILDASM.

ILDASM stands for **Intermediate Language Disassembler**.

It allows us to inspect the contents of a compiled .NET Assembly.

We saw:

- Manifest
- Namespaces
- Classes
- Methods

When we double-clicked a method (pink icon), ILDASM displayed its IL instructions.

### Example

Original C# code:

```csharp
public int Add(int a, int b)
{
    return a + b;
}
```

Simplified IL representation:

```il
ldarg.1
ldarg.2
add
ret
```

Meaning:

- `ldarg.1` - Load first argument.
- `ldarg.2` - Load second argument.
- `add` - Add both values.
- `ret` - Return the result.

ILDASM only helps us inspect the IL. It does not execute the application.

---

## 6. Difference Between Namespace, Assembly and DLL

| Concept | Meaning | Example |
|---|---|---|
| Namespace | Logical organization of types | `DocProtector.Controllers` |
| Assembly | Compiled unit of a .NET application | `DocProtector.dll` |
| DLL | Dynamic Link Library file format | `DocProtector.dll` |

### How are they related?

```text
C# Source Code
      |
      v
C# Compiler
      |
      v
.NET Assembly
      |
      v
DocProtector.dll
      |
      v
Contains:
  - Assembly Manifest
  - Namespaces
  - Classes
  - Methods
  - IL Instructions
```

A single assembly can contain multiple namespaces, and each namespace can contain multiple classes.

**Important:** A .NET DLL file itself is the assembly. There is no separate assembly inside that DLL.

---

## 7. Interview Questions

**Q1. What is a namespace in C#?**

A namespace is used to logically organize related classes and other types. It also helps avoid naming conflicts.

**Q2. What is an assembly in .NET?**

An assembly is a compiled unit of a .NET application that contains IL code, metadata and an assembly manifest.

**Q3. Are DLL and Assembly the same?**

Not exactly. DLL is a file format, whereas an assembly is a compiled unit of .NET. A .NET assembly is commonly stored in a DLL file.

**Q4. Can one assembly contain multiple namespaces?**

Yes. One assembly can contain multiple namespaces, and each namespace can contain multiple classes.

**Q5. What is ILDASM?**

ILDASM is a tool used to inspect the contents of a compiled .NET assembly, including its IL instructions, types and metadata.

---

## Quick Revision

- **Namespace:** Organizes related classes and types.
- **Assembly:** Compiled unit of a .NET application.
- **DLL:** Dynamic Link Library file format.
- **Manifest:** Contains information about an assembly.
- **Metadata:** Describes types, methods, properties and other information.
- **ILDASM:** Tool used to inspect compiled .NET assemblies.
- **bin:** Stores final build output.
- **obj:** Stores intermediate build files.
