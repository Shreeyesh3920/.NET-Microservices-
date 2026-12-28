## CQRS: Command Query Responsibility Segregation
CQRS separates the responsibility of changing data from the responsibility of reading data.
<img width="961" height="483" alt="image" src="https://github.com/user-attachments/assets/baa06cc2-9b1f-4d25-b46c-742df7df65e3" />

> **CQRS = Command Query Responsibility Segregation**
>
> CQRS separates the responsibility of changing data from the responsibility of reading data.

## 1. What is CQRS?

CQRS is an architectural pattern in which **write operations (Commands)** and **read operations (Queries)** are handled separately.

- **Command:** Represents an instruction to change application state.
- **Query:** Represents a request to retrieve information without changing application state.

### Hinglish explanation

Normal CRUD application mein GET, POST, PUT aur DELETE operations same service/repository use kar sakte hain.

CQRS mein hum read aur write responsibilities separate karte hain. Isse dono sides ko independently maintain aur optimize kar sakte hain.

**Main goal:** Separation of responsibilities, maintainability and independent optimization.

---

## 2. Command vs Query

### Command

**Definition:** A command represents an instruction to change the application state.

Examples:

- `CreateProductCommand`
- `UpdateProductCommand`
- `DeleteProductCommand`
- `ApproveDocumentCommand`
- `UploadDocumentCommand`

Hinglish: Jab application mein kuch create, update ya delete karna ho, toh command use hoti hai.

A command may return a result, such as the newly created record ID. It does not have to return `void`.

### Query

**Definition:** A query retrieves information without changing the application state.

Examples:

- `GetProductByIdQuery`
- `GetAllProductsQuery`
- `SearchProductsQuery`
- `GetDocumentHistoryQuery`

Hinglish: Jab database se information read/retrieve karni ho, tab query use hoti hai.

| Command | Query |
|---|---|
| Changes application state | Reads application state |
| Performs write operations | Performs read operations |
| Create, Update, Delete | Get, List, Search |
| May return an ID or result | Returns requested information |
| Can contain business rules | Focuses on retrieving data |

**Important:** A query should not modify application state. A command represents an intention to change application state.

---

## 3. CQRS Architecture

CQRS divides the application into two logical sides:

1. **Command Side:** Handles write operations.
2. **Query Side:** Handles read operations.

### Architecture diagram – Separate read and write responsibilities

```mermaid
flowchart TB
    CLIENT["Client / Frontend"]
    API["ASP.NET Core API"]

    CLIENT -->|"HTTP Request"| API

    subgraph WRITE["COMMAND SIDE — WRITE"]
        direction TB
        CC["Command Endpoint / Controller"]
        CMD["Command"]
        CH["Command Handler / Application Service"]
        CR["Command Repository"]
        CC --> CMD --> CH --> CR
    end

    subgraph READ["QUERY SIDE — READ"]
        direction TB
        QC["Query Endpoint / Controller"]
        QRY["Query"]
        QH["Query Handler / Application Service"]
        QR["Query Repository"]
        QC --> QRY --> QH --> QR
    end

    API --> CC
    API --> QC

    CR -->|"Insert / Update / Delete"| DB[("SQL Server Database")]
    QR -->|"Select / Read"| DB
```

> This diagram shows separate logical read/write paths. Both paths can use the same physical database. A single controller can also expose both GET and POST endpoints; separate controllers are not mandatory.

### Command flow

```mermaid
sequenceDiagram
    participant Client
    participant API as Products API
    participant Service as Product Command Service
    participant Repo as Product Command Repository
    participant DB as SQL Server

    Client->>API: POST /api/products
    API->>Service: CreateProduct(command)
    Service->>Repo: AddProduct(product)
    Repo->>DB: INSERT product
    DB-->>Repo: Generated Product ID
    Repo-->>Service: Product ID
    Service-->>API: Product ID
    API-->>Client: 200 OK / Created
```

### Query flow

```mermaid
sequenceDiagram
    participant Client
    participant API as Products API
    participant Service as Product Query Service
    participant Repo as Product Query Repository
    participant DB as SQL Server

    Client->>API: GET /api/products
    API->>Service: GetAllProducts()
    Service->>Repo: GetAllProducts()
    Repo->>DB: SELECT products
    DB-->>Repo: Product records
    Repo-->>Service: Product list
    Service-->>API: Product list
    API-->>Client: 200 OK + products
```

### Hinglish explanation

Product create karte waqt request Command Side par jayegi. Command Service business rules handle karegi aur Command Repository database mein changes karegi.

Product list retrieve karte waqt request Query Side par jayegi. Query Service read-related logic handle karegi aur Query Repository data retrieve karegi.

Dono sides alag responsibilities handle karte hain. Dono same database use kar sakte hain.

---

## 4. Traditional CRUD vs CQRS

### Traditional CRUD architecture

```mermaid
flowchart LR
    API["Products Controller"]
    S["Product Service"]
    R["Product Repository"]
    DB[("Database")]

    API --> S --> R --> DB
```

In a traditional CRUD design, the same service and repository may handle both read and write operations.

### CQRS architecture

```mermaid
flowchart TB
    API["Products API"]

    API --> CS["Product Command Service"]
    API --> QS["Product Query Service"]

    CS --> CR["Product Command Repository"]
    QS --> QR["Product Query Repository"]

    CR --> DB[("Same Database")]
    QR --> DB
```

### Main difference

In traditional CRUD, read and write operations can share the same application logic and data-access layer.

In CQRS, these responsibilities are separated. This allows each side to have different implementations.

For example:

- Write side can use Entity Framework Core for transactions and business rules.
- Read side can use Dapper or optimized SQL queries to retrieve DTOs.
- Both can still access the same database.

---

## 5. Real-world use cases

CQRS is useful when read and write operations have different requirements, complexity or performance needs.

### Example 1: Document Management System

**Commands:**

- `UploadDocument`
- `DeleteDocument`
- `ApproveDocument`
- `UpdateDocument`
- `AssignDocument`

**Queries:**

- `GetDocumentDetails`
- `SearchDocuments`
- `GetDocumentHistory`
- `GetAllDocuments`

**Why CQRS?**

Uploading a document may involve permission checks, file storage, metadata creation, version management and audit logging.

Searching documents may involve filters, sorting, pagination and optimized database queries.

These operations have different responsibilities, so separating them can make the application easier to maintain.

### Example 2: E-commerce application

**Commands:** `PlaceOrder`, `CancelOrder`, `UpdateProduct`, `AddProduct`

**Queries:** `GetOrderDetails`, `SearchProducts`, `GetOrderHistory`, `GetProductList`

### Example 3: Banking application

**Commands:** `DepositMoney`, `WithdrawMoney`, `TransferMoney`

**Queries:** `GetAccountBalance`, `GetTransactionHistory`

---

## 6. CQRS implementation in C# – Separate services and repositories

We will implement a simple Product API using:

- ASP.NET Core Web API
- C#
- Entity Framework Core
- SQL Server

This example uses **separate Command and Query services/repositories without MediatR**, so the separation is easy to see.

### Project structure

```text
ProductCQRS
│
├── Controllers
│   └── ProductsController.cs
│
├── Models
│   └── Product.cs
│
├── Data
│   └── ApplicationDbContext.cs
│
├── Commands
│   └── CreateProductCommand.cs
│
├── Queries
│   └── GetProductsQuery.cs
│
├── Services
│   ├── Commands
│   │   ├── IProductCommandService.cs
│   │   └── ProductCommandService.cs
│   │
│   └── Queries
│       ├── IProductQueryService.cs
│       └── ProductQueryService.cs
│
└── Repositories
    ├── Commands
    │   ├── IProductCommandRepository.cs
    │   └── ProductCommandRepository.cs
    │
    └── Queries
        ├── IProductQueryRepository.cs
        └── ProductQueryRepository.cs
```

### Step 1: Product model

**Product.cs**

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
    public string Description { get; set; }
}
```

This is our Product entity.

### Step 2: Create a command

**CreateProductCommand.cs**

```csharp
public class CreateProductCommand
{
    public string Name { get; set; }
    public decimal Price { get; set; }
    public string Description { get; set; }
}
```

This class represents the request/instruction to create a product.

Hinglish: Command mein woh data rahega jo product create karne ke liye required hai.

### Step 3: Command repository

**IProductCommandRepository.cs**

```csharp
public interface IProductCommandRepository
{
    Task<int> AddProductAsync(Product product);
}
```

**ProductCommandRepository.cs**

```csharp
public class ProductCommandRepository : IProductCommandRepository
{
    private readonly ApplicationDbContext _context;

    public ProductCommandRepository(ApplicationDbContext context)
    {
        _context = context;
    }

    public async Task<int> AddProductAsync(Product product)
    {
        await _context.Products.AddAsync(product);
        await _context.SaveChangesAsync();

        return product.Id;
    }
}
```

**Explanation:** This repository handles write data access. It inserts the product and returns the generated ID.

### Step 4: Command service

**IProductCommandService.cs**

```csharp
public interface IProductCommandService
{
    Task<int> CreateProductAsync(CreateProductCommand command);
}
```

**ProductCommandService.cs**

```csharp
public class ProductCommandService : IProductCommandService
{
    private readonly IProductCommandRepository _repository;

    public ProductCommandService(
        IProductCommandRepository repository)
    {
        _repository = repository;
    }

    public async Task<int> CreateProductAsync(
        CreateProductCommand command)
    {
        var product = new Product
        {
            Name = command.Name,
            Price = command.Price,
            Description = command.Description
        };

        return await _repository.AddProductAsync(product);
    }
}
```

**Explanation:** The Command Service handles application logic for creating a product. It maps the command data to a Product entity and calls the Command Repository.

Business validations and domain rules can also be handled here or in the domain layer.

### Step 5: Create a query

**GetProductsQuery.cs**

```csharp
public class GetProductsQuery
{
}
```

This represents a request to retrieve all products. It has no properties because no input is required for this example.

### Step 6: Query repository

**IProductQueryRepository.cs**

```csharp
public interface IProductQueryRepository
{
    Task<List<Product>> GetAllProductsAsync();
}
```

**ProductQueryRepository.cs**

```csharp
using Microsoft.EntityFrameworkCore;

public class ProductQueryRepository : IProductQueryRepository
{
    private readonly ApplicationDbContext _context;

    public ProductQueryRepository(ApplicationDbContext context)
    {
        _context = context;
    }

    public async Task<List<Product>> GetAllProductsAsync()
    {
        return await _context.Products
            .AsNoTracking()
            .ToListAsync();
    }
}
```

**Explanation:** This repository handles read data access.

`AsNoTracking()` tells EF Core not to track the retrieved entities. This is useful when we only need to read the data and do not plan to update those entities through the same context.

### Step 7: Query service

**IProductQueryService.cs**

```csharp
public interface IProductQueryService
{
    Task<List<Product>> GetAllProductsAsync();
}
```

**ProductQueryService.cs**

```csharp
public class ProductQueryService : IProductQueryService
{
    private readonly IProductQueryRepository _repository;

    public ProductQueryService(
        IProductQueryRepository repository)
    {
        _repository = repository;
    }

    public async Task<List<Product>> GetAllProductsAsync()
    {
        return await _repository.GetAllProductsAsync();
    }
}
```

**Explanation:** The Query Service handles read-related application logic and calls the Query Repository to retrieve products.

Notice that it does not use the Command Repository.

### Step 8: Products controller

**ProductsController.cs**

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductCommandService _commandService;
    private readonly IProductQueryService _queryService;

    public ProductsController(
        IProductCommandService commandService,
        IProductQueryService queryService)
    {
        _commandService = commandService;
        _queryService = queryService;
    }

    [HttpPost]
    public async Task<IActionResult> CreateProduct(
        CreateProductCommand command)
    {
        var productId =
            await _commandService.CreateProductAsync(command);

        return Ok(productId);
    }

    [HttpGet]
    public async Task<IActionResult> GetProducts()
    {
        var products =
            await _queryService.GetAllProductsAsync();

        return Ok(products);
    }
}
```

**Explanation:**

- POST calls `ProductCommandService`.
- GET calls `ProductQueryService`.
- The controller routes each HTTP request to the appropriate side.

We can also create separate Command and Query controllers, but that is not mandatory. The important part is separating the read and write responsibilities.

### Step 9: Dependency injection

Register the services and repositories in `Program.cs`.

```csharp
builder.Services.AddScoped<
    IProductCommandRepository,
    ProductCommandRepository>();

builder.Services.AddScoped<
    IProductQueryRepository,
    ProductQueryRepository>();

builder.Services.AddScoped<
    IProductCommandService,
    ProductCommandService>();

builder.Services.AddScoped<
    IProductQueryService,
    ProductQueryService>();
```

Register the `ApplicationDbContext` with SQL Server as usual.

---

## 7. Where does MediatR fit?

**MediatR is a .NET library that implements the Mediator Pattern.**

It is optional. CQRS can be implemented without MediatR.

### Without MediatR

The controller directly calls the appropriate service:

```text
Controller
   |
   ├── Command Service
   |       |
   |       └── Command Repository
   |
   └── Query Service
           |
           └── Query Repository
```

### With MediatR

The controller sends a request through `IMediator`. MediatR dispatches it to the matching handler:

```text
Controller
    |
    v
IMediator.Send(request)
    |
    v
MediatR
    |
    ├── CreateProductCommandHandler
    |
    └── GetProductsQueryHandler
```

### What does MediatR provide?

- **Request dispatching:** Sends a command/query to its matching handler.
- **Loose coupling:** The controller does not need to directly depend on each handler.
- **Pipeline Behaviours:** Supports common tasks such as validation, logging, performance monitoring and transaction handling around handlers.

**Remember:** CQRS separates read and write responsibilities. MediatR helps dispatch requests to handlers. MediatR is not CQRS itself and is not mandatory.

---

## 8. Same database vs separate databases

### Simplified CQRS

```mermaid
flowchart TB
    C["Command Side"] -->|"Write"| DB[("Same SQL Server Database")]
    Q["Query Side"] -->|"Read"| DB
```

Both sides have separate application logic but use the same physical database.

This is a valid and common starting point for CQRS.

### Advanced CQRS with separate databases

```mermaid
flowchart TB
    C["Command Side"] --> W[("Write Database")]
    W --> E["Events / Data Synchronization"]
    E --> R[("Read Database")]
    Q["Query Side"] --> R
```

Here, write and read sides use separate databases. The read database is updated from changes on the write side, often asynchronously.

### What is eventual consistency?

**Eventual consistency means the read side may take some time to reflect changes made by the write side.**

Hinglish: Agar Command Side ne product create kiya aur Read Database asynchronously update hota hai, toh kuch time ke liye GET request ko latest product nahi dikhega. Synchronization complete hone ke baad latest data available hoga.

---

## 9. Advantages of CQRS

1. **Separation of responsibilities:** Read and write logic are maintained independently.
2. **Independent optimization:** Read and write operations can use different technologies and optimization strategies.
3. **Maintainability:** Complex business operations become easier to organize.
4. **Scalability:** Read and write workloads can be scaled independently when separate infrastructure is used.
5. **Flexibility:** Read models can be designed according to application requirements.

## 10. Disadvantages of CQRS

1. More classes and interfaces.
2. Additional development and maintenance complexity.
3. More code compared to traditional CRUD.
4. Eventual consistency can make the system harder to manage when separate read/write databases are used.

**Important:** CQRS is not always the best choice for simple CRUD applications.

---

## 11. Interview questions

**Q1. What is CQRS?**

CQRS is an architectural pattern that separates read operations from write operations.

**Q2. What is the difference between a Command and a Query?**

A Command changes application state, whereas a Query retrieves information without modifying application state.

**Q3. Does CQRS require separate databases?**

No. Both sides can use the same physical database. Separate databases are an optional advanced implementation.

**Q4. Can CQRS be implemented without MediatR?**

Yes. Controllers can directly call separate Command and Query services. MediatR is optional.

**Q5. Can we use Entity Framework Core for both sides?**

Yes. We can use EF Core for both. Alternatively, we can use EF Core for writes and Dapper for optimized reads.

**Q6. Why separate Command and Query repositories?**

To keep read and write data-access responsibilities independent and allow different implementations when required.

**Q7. What is eventual consistency?**

It means the read side may take some time to reflect changes made by the write side when synchronization is asynchronous.

**Q8. What is the difference between CQRS and Event Sourcing?**

CQRS separates read and write responsibilities. Event Sourcing stores changes as a sequence of events instead of storing only the latest state. They can be used together, but they are different patterns.

**Q9. Are separate Command and Query controllers mandatory?**

No. A single controller can expose both read and write endpoints and delegate to separate services or handlers.

**Q10. When should we use CQRS?**

When read and write operations have different business requirements, complexity, performance or scaling needs.

---

## 12. Quick revision

| Term | Meaning |
|---|---|
| CQRS | Separation of read and write responsibilities |
| Command | Represents a write operation |
| Query | Represents a read operation |
| Command Service | Handles write-related application logic |
| Query Service | Handles read-related application logic |
| Command Repository | Handles write data access |
| Query Repository | Handles read data access |
| Handler | Processes a particular command or query |
| MediatR | Dispatches requests to their respective handlers |
| Eventual Consistency | Read data catches up after asynchronous synchronization |

### Final takeaway

CQRS separates read and write responsibilities at the application architecture level.

It does not necessarily require separate controllers, databases, microservices or MediatR.

A simple implementation can use separate Command and Query services and repositories with a single database. More advanced implementations can introduce separate databases and asynchronous synchronization when the requirements justify the complexity.
