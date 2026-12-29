# Repository Pattern in .NET – Interview Notes

## 1. What is Repository Pattern?

**Repository Pattern is a design pattern that separates database-related code from business logic.**

In simple words:

- Controller or Service asks for data.
- Repository gets the data from the database.
- Controller or Service does not write database queries directly.

Think of a Repository as a middle layer between your application and the database.

## 2. Why do we use it? What problem does it solve?

Imagine an e-commerce application.

`ProductController`, `OrderService`, and `CartService` all need product data.

Without Repository Pattern, each class may write its own EF Core queries:

```csharp
_context.Products.ToListAsync();
_context.Products.FindAsync(id);
_context.Products.Where(p => p.Stock > 0).ToListAsync();
```

**Problems:**
- Database code gets repeated in different classes.
- If a common query changes, you may need to update multiple places.
- Controllers and services become tightly connected to EF Core.

### With Repository Pattern

Create one `ProductRepository` that handles Product database operations.

```text
ProductController ----\
OrderService ----------+--> IProductRepository
CartService -----------/           |
                                   v
                           ProductRepository
                                   |
                                   v
                              AppDbContext
                                   |
                                   v
                                Database
```

Now all these classes can call the repository instead of writing the same queries.

### Real example to explain in an interview

Suppose your e-commerce application has a rule:

"Show only active products that have stock."

The query is used by the product page, cart service, and order service.

Instead of repeating this query everywhere, keep it in `ProductRepository`:

```csharp
public async Task<List<Product>> GetAvailableProductsAsync()
{
    return await _context.Products
        .Where(p => p.IsActive && p.Stock > 0)
        .ToListAsync();
}
```

Now all the services can call:

```csharp
await _productRepository.GetAvailableProductsAsync();
```

If the rule changes, you update the query in one place.

**Interview point:** Repository Pattern helps centralize reusable data-access logic and keeps controllers/services separate from database implementation details.

---

## 3. Implement Repository Pattern using EF Core – Step by Step

We will create a simple Product API.

### Step 1: Create a Web API project

```bash
dotnet new webapi -n ProductApi
cd ProductApi
```

Install EF Core SQL Server packages:

```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
```

### Step 2: Create Product model

`Models/Product.cs`

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public bool IsActive { get; set; }
}
```

### Step 3: Create DbContext

`Data/AppDbContext.cs`

```csharp
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }

    public DbSet<Product> Products { get; set; }
}
```

`DbContext` manages the database connection and tracks entity changes. `DbSet<Product>` represents the Product entity set.

### Step 4: Add connection string

In `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=ProductDb;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

Change the connection details to match your SQL Server setup.

### Step 5: Register DbContext in Program.cs

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));
```

### Step 6: Create repository interface

`Repositories/IProductRepository.cs`

```csharp
public interface IProductRepository
{
    Task<List<Product>> GetAllAsync();
    Task<Product?> GetByIdAsync(int id);
    Task AddAsync(Product product);
    void Update(Product product);
    void Delete(Product product);
    Task SaveChangesAsync();
}
```

The interface defines **what operations are available**. It does not contain the database implementation.

### Step 7: Implement the repository

`Repositories/ProductRepository.cs`

```csharp
using Microsoft.EntityFrameworkCore;

public class ProductRepository : IProductRepository
{
    private readonly AppDbContext _context;

    public ProductRepository(AppDbContext context)
    {
        _context = context;
    }

    public async Task<List<Product>> GetAllAsync()
    {
        return await _context.Products.ToListAsync();
    }

    public async Task<Product?> GetByIdAsync(int id)
    {
        return await _context.Products.FindAsync(id);
    }

    public async Task AddAsync(Product product)
    {
        await _context.Products.AddAsync(product);
    }

    public void Update(Product product)
    {
        _context.Products.Update(product);
    }

    public void Delete(Product product)
    {
        _context.Products.Remove(product);
    }

    public async Task SaveChangesAsync()
    {
        await _context.SaveChangesAsync();
    }
}
```

**Understand the flow:**
- Repository receives `AppDbContext` through its constructor.
- It uses EF Core to query or modify Product data.
- `AddAsync`, `Update`, and `Delete` mark changes in the DbContext.
- `SaveChangesAsync` sends those changes to the database.

### Step 8: Register repository in Program.cs

```csharp
builder.Services.AddScoped<IProductRepository, ProductRepository>();
```

This tells Dependency Injection to provide `ProductRepository` whenever a class asks for `IProductRepository`.

### Step 9: Use it in the controller

`Controllers/ProductsController.cs`

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductRepository _repository;

    public ProductsController(IProductRepository repository)
    {
        _repository = repository;
    }

    [HttpGet]
    public async Task<IActionResult> GetAll()
    {
        var products = await _repository.GetAllAsync();
        return Ok(products);
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        var product = await _repository.GetByIdAsync(id);

        if (product == null)
            return NotFound();

        return Ok(product);
    }

    [HttpPost]
    public async Task<IActionResult> Add(Product product)
    {
        await _repository.AddAsync(product);
        await _repository.SaveChangesAsync();

        return Ok(product);
    }
}
```

Notice the difference:

Without repository:

```csharp
_context.Products.ToListAsync();
```

With repository:

```csharp
_repository.GetAllAsync();
```

The controller asks for data; the repository handles data access.

### Step 10: Create the database

```bash
dotnet tool install --global dotnet-ef
dotnet ef migrations add InitialCreate
dotnet ef database update
```

---

## 4. How do we use Repository Pattern in Unit Tests?

Suppose we want to test `ProductsController.GetById()`.

We need to test two cases:

1. Product exists → return `200 OK`.
2. Product does not exist → return `404 Not Found`.

We do not need a real database for this controller unit test. We can **mock** the repository.

**Mock means a fake object whose response we control during testing.**

### Step 1: Create test project and install Moq

```bash
dotnet new xunit -n ProductApi.Tests
dotnet add ProductApi.Tests reference ProductApi
dotnet add ProductApi.Tests package Moq
```

### Step 2: Write the test

```csharp
using Microsoft.AspNetCore.Mvc;
using Moq;

public class ProductsControllerTests
{
    [Fact]
    public async Task GetById_ProductExists_ReturnsOk()
    {
        // Arrange
        var product = new Product
        {
            Id = 1,
            Name = "Laptop",
            Price = 50000
        };

        var mockRepository = new Mock<IProductRepository>();

        mockRepository
            .Setup(x => x.GetByIdAsync(1))
            .ReturnsAsync(product);

        var controller = new ProductsController(mockRepository.Object);

        // Act
        var result = await controller.GetById(1);

        // Assert
        var okResult = Assert.IsType<OkObjectResult>(result);
        var returnedProduct = Assert.IsType<Product>(okResult.Value);

        Assert.Equal("Laptop", returnedProduct.Name);
    }

    [Fact]
    public async Task GetById_ProductDoesNotExist_ReturnsNotFound()
    {
        // Arrange
        var mockRepository = new Mock<IProductRepository>();

        mockRepository
            .Setup(x => x.GetByIdAsync(99))
            .ReturnsAsync((Product?)null);

        var controller = new ProductsController(mockRepository.Object);

        // Act
        var result = await controller.GetById(99);

        // Assert
        Assert.IsType<NotFoundResult>(result);
    }
}
```

Run:

```bash
dotnet test
```

### Understand the important part

```csharp
mockRepository
    .Setup(x => x.GetByIdAsync(1))
    .ReturnsAsync(product);
```

This means:

"When `GetByIdAsync(1)` is called, return this fake product."

The controller receives the mock instead of the real repository. So no database query runs.

**Important interview distinction:**
- Mock repository test checks controller/service behavior.
- It does not test the actual EF Core SQL query.
- Use an integration test with a test database to test real database interaction.

---

## 5. What is Generic Repository Pattern?

Imagine you have multiple entities:

- Product
- Order
- Customer

All of them need common CRUD operations: Get All, Get By ID, Add, Update and Delete.

Instead of writing the same CRUD code in three repositories, we can write it once using a generic type `T`.

**Generic Repository is a reusable repository implementation that works with different entity types.**

### Generic interface

```csharp
public interface IGenericRepository<T> where T : class
{
    Task<List<T>> GetAllAsync();
    Task<T?> GetByIdAsync(int id);
    Task AddAsync(T entity);
    void Update(T entity);
    void Delete(T entity);
}
```

`T` is a placeholder for an entity type.

- `IGenericRepository<Product>` → T is Product.
- `IGenericRepository<Order>` → T is Order.

`where T : class` means T must be a reference type.

### Generic implementation

```csharp
public class GenericRepository<T> : IGenericRepository<T>
    where T : class
{
    private readonly AppDbContext _context;
    private readonly DbSet<T> _dbSet;

    public GenericRepository(AppDbContext context)
    {
        _context = context;
        _dbSet = _context.Set<T>();
    }

    public async Task<List<T>> GetAllAsync()
    {
        return await _dbSet.ToListAsync();
    }

    public async Task<T?> GetByIdAsync(int id)
    {
        return await _dbSet.FindAsync(id);
    }

    public async Task AddAsync(T entity)
    {
        await _dbSet.AddAsync(entity);
    }

    public void Update(T entity)
    {
        _dbSet.Update(entity);
    }

    public void Delete(T entity)
    {
        _dbSet.Remove(entity);
    }
}
```

Important line:

```csharp
_dbSet = _context.Set<T>();
```

`Set<T>()` gets the DbSet for the given entity type.

For example:
- For Product, it gets `DbSet<Product>`.
- For Order, it gets `DbSet<Order>`.

### Register it in Program.cs

```csharp
builder.Services.AddScoped(
    typeof(IGenericRepository<>),
    typeof(GenericRepository<>));
```

This tells .NET to use the matching generic repository implementation for each entity type.

**Remember:** Generic Repository is good for common CRUD operations. Product-specific queries should usually stay in a Product-specific repository.

---

## 6. If EF Core already has DbSet<T>, do we really need Repository Pattern?

This is a very common interview question.

EF Core already gives us:

```csharp
_context.Products.ToListAsync();
_context.Products.FindAsync(id);
_context.Products.Add(product);
_context.Products.Update(product);
_context.Products.Remove(product);
await _context.SaveChangesAsync();
```

Our repository may just wrap the same calls:

```csharp
_repository.GetAllAsync();
_repository.GetByIdAsync(id);
_repository.AddAsync(product);
```

So are we adding another layer without a real benefit?

**Yes, a basic repository that only forwards DbSet methods can be redundant.**

### What does EF Core already provide?

- `DbSet<T>` provides repository-like operations for an entity.
- `DbContext` tracks entities and coordinates changes.
- `SaveChangesAsync()` saves tracked changes and provides Unit-of-Work-like behavior.

### Does Repository Pattern make it easier to switch database technology?

Yes. This is another benefit of depending on a repository interface instead of using EF Core directly throughout the application.

For example, the application service depends on:

```csharp
public class ProductService
{
    private readonly IProductRepository _repository;

    public ProductService(IProductRepository repository)
    {
        _repository = repository;
    }
}
```

Today, the interface may be implemented using EF Core and SQL Server:

```text
IProductRepository
       |
       v
SqlServerProductRepository (EF Core)
       |
       v
SQL Server
```

If later you move to MongoDB or use Dapper, you can create another implementation:

```text
IProductRepository
       |
       v
MongoProductRepository
       |
       v
MongoDB
```

The service can continue using `IProductRepository`; you change the implementation and its Dependency Injection registration.

**Important:** This does not mean switching databases is automatic or requires zero changes. If the new database has different query capabilities, transaction behavior, or data structure, the repository implementation (and possibly the interface) may need changes. The benefit is that those changes can be isolated mainly to the data-access layer instead of being spread throughout controllers and services.

### When is a custom repository useful?

Use one when it adds real value, for example:

1. You have complex or reusable queries that should live in one place.
2. You want a clear boundary around data access.
3. You want application services to depend on your own interface instead of EF Core directly.
4. You want to mock that interface when unit-testing the service or controller.

### When can you skip it?

- Your application is small.
- Your queries are simple.
- Using `DbContext` directly in services is clear and manageable.
- Your repository only forwards calls to `DbSet` and adds no value.

### Strong interview answer

"EF Core already provides DbSet, which has repository-like functionality, and DbContext provides Unit-of-Work-like functionality. So a generic repository that only wraps Add, Update, Delete and GetById can be redundant.

I would use a custom repository when it helps centralize complex or reusable queries, creates a clear data-access boundary, or keeps application services independent of EF Core. I would not add this abstraction just because it is a design pattern. I would add it only when it solves an actual problem."

---

## 7. Quick interview revision

| Question | Short answer |
|---|---|
| What is Repository Pattern? | Separates data-access logic from application logic. |
| Why use it? | To centralize reusable queries and keep data access separate. |
| What is Generic Repository? | One common CRUD implementation for multiple entity types. |
| Why use an interface? | So the caller depends on an abstraction, not a concrete class. |
| How does it help unit testing? | We can mock the repository interface. |
| Does mocking test SQL queries? | No. Integration tests check real database interaction. |
| Is Repository Pattern mandatory with EF Core? | No. |
| Can it be redundant? | Yes, if it only wraps DbSet methods without adding value. |

## 8. 30-second interview answer

"Repository Pattern separates data-access logic from the rest of the application. For example, in an e-commerce application, ProductController and OrderService may both need product data. Instead of writing EF Core queries in both places, I can create an IProductRepository and put reusable Product queries in ProductRepository. Both classes then use the repository interface.

It also allows me to mock the repository when unit-testing the controller or service.

A Generic Repository can reuse common CRUD operations across entities. However, EF Core already provides DbSet and DbContext, so a repository that simply wraps those methods may be redundant. I use a custom repository only when it provides a real benefit, such as reusable complex queries or a clear data-access boundary."
