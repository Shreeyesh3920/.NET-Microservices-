# C# vs .NET – Fundamentals

## 1. C# – Programming Language

**Definition:**

C# is a modern, object-oriented, strongly typed programming language developed by Microsoft. It is used to build different types of applications, including web applications, desktop applications, APIs and cloud-based services.

**Key Points:**

- C# is a programming language.
- It follows Object-Oriented Programming (OOP) principles.
- It is strongly typed.
- It is used to write application logic.
- It works with the .NET platform.

---

## 2. .NET – Development Platform

**Definition:**

.NET is a free, open-source, cross-platform development platform used to build, run and deploy different types of applications.

**Key Points:**

- .NET is a development platform, not a programming language.
- It supports languages like C# and F#.
- It provides libraries, tools and runtime environments.
- It supports web APIs, MVC applications, microservices, desktop applications and cloud-based applications.

---

## 3. .NET SDK – Software Development Kit

**Definition:**

.NET SDK is a collection of tools, libraries and utilities required to develop, build, test and publish .NET applications.

**Hinglish Explanation:**

Jab tu development karta hai, tujhe different tools ki requirement hoti hai.

For example:

1. Code compile karna.
2. Project create karna.
3. Dependencies restore karna.
4. Application build karna.
5. Application publish karna.

Ye saare development-related tools SDK mein available hote hain.

**Important .NET CLI Commands:**

```bash
# Create a new Web API project
dotnet new webapi

# Restore dependencies
dotnet restore

# Build application
dotnet build

# Run application
dotnet run

# Publish application
dotnet publish
```

**Remember:** SDK is required to DEVELOP and BUILD .NET applications.

---

## 4. .NET Runtime – Execution Environment

**Definition:**

.NET Runtime is the execution environment responsible for running .NET applications. It provides services such as memory management, garbage collection, exception handling and code execution through the CLR.

**Hinglish Explanation:**

SDK se application develop aur build ho gayi.

Ab application ko actually execute kaun karega?

**.NET Runtime!**

Runtime application ko run karne ke liye required environment provide karta hai.

**Important Responsibilities:**

1. Execute application code.
2. Manage memory.
3. Perform Garbage Collection.
4. Handle exceptions.
5. Manage threads.
6. Provide security-related execution services.

**Remember:** Runtime is required to RUN .NET applications.

**Important:** .NET SDK includes the runtime components needed for development and execution. However, a production machine can install only the Runtime if it only needs to execute an already-built application.

---

## 6. Quick Revision

| Term              | Meaning                                      |
| ----------------- | -------------------------------------------- |
| C#                | Programming Language                         |
| .NET              | Development Platform                         |
| arbage Collection | Runtime service included                     |
| .NET Runtime      | Environment required to execute applications |

## 7. .NET Framework vs .NET Core vs Modern .NET
.NET Framework was primarily Windows-focused, .NET Core brought cross-platform and open-source development, and Modern .NET unified the platform for future development.

| Platform       | Version   | Release year |
| -------------- | --------- | ------------ |
| .NET Framework | 1.0       | 2002         |
| .NET Framework | 4.8       | 2019         |
| .NET Framework | 4.8.1     | 2022         |
| .NET Core      | 1.0       | 2016         |
| .NET Core      | 3.0       | 2019         |
| .NET Core      | 3.1 (LTS) | 2019         |
| Modern .NET    | 5         | 2020         |
| Modern .NET    | 11        | 2026         |

- Microsoft skipped .NET Core 4 to avoid confusion with .NET Framework 4.x.
- From .NET 5 onwards, Microsoft dropped the word "Core" from the platform name.
  (Core hatane ka main reason naming simplify karna aur .NET ko main unified platform banana tha.)
