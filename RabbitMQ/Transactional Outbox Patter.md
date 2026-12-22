Transactional Outbox Pattern
1. What is the Transactional Outbox Pattern?
The Transactional Outbox Pattern is a reliability pattern used in distributed systems and microservice architectures. It ensures that a service does not lose an event when it updates its database but fails to publish the corresponding message to a message broker such as RabbitMQ.
It solves the dual-write problem: an application needs to perform two operations that must remain consistent:
Save business data in its database.
Publish an event to a message broker.
These operations do not normally participate in the same local ACID transaction. A database transaction can protect database changes, but it cannot automatically guarantee that a RabbitMQ publish succeeds.
Example architecture
Customer
   |
   v
Order Service (Producer)
   |
   |  One SQL transaction
   |  - Insert Order
   |  - Insert OutboxMessage
   v
SQL Server
   |
   | Background worker polls Outbox
   v
Outbox Dispatcher
   |
   | Publish OrderCreated
   v
RabbitMQ
   |
   v
Inventory Service (Consumer)
   |
   | Reserve inventory
   v
Inventory Database
2. Why do we need it?
Consider an Order Service that creates an order and publishes an OrderCreated event.
A naive implementation might look like this:
public async Task CreateOrderAsync(CreateOrderRequest request)
{
    var order = new Order
    {
        Id = Guid.NewGuid(),
        ProductId = request.ProductId,
        Quantity = request.Quantity,
        Status = "Created"
    };

    _dbContext.Orders.Add(order);
    await _dbContext.SaveChangesAsync();

    await _rabbitMqPublisher.PublishAsync(
        new OrderCreatedEvent
        {
            OrderId = order.Id,
            ProductId = order.ProductId,
            Quantity = order.Quantity
        });
}
The failure scenario: database succeeds, RabbitMQ fails
The Order Service inserts the order into SQL Server.
SQL Server commits successfully.
The service tries to publish OrderCreated to RabbitMQ.
RabbitMQ is unavailable or the network connection fails.
The order exists, but Inventory Service never receives the event.
The system is now inconsistent from a business perspective: an order was created, but the inventory workflow was not started.
This is the dual-write problem.
Why a normal database transaction is not enough
A SQL transaction can make multiple SQL statements atomic:
BEGIN TRANSACTION
    INSERT Order
    UPDATE Customer
COMMIT
But RabbitMQ is an external system. Committing a SQL transaction and publishing to RabbitMQ are not automatically one atomic operation.
The Outbox Pattern avoids trying to atomically write to two separate systems. Instead, it writes the business change and the intention to publish an event into the same database transaction.
3. How the pattern works
The Order Service does not publish directly to RabbitMQ as part of the order-creation request.
Instead, it:
Creates the Order.
Creates an Outbox record containing the event payload.
Saves both records in the same database transaction.
Commits the transaction.
A background worker later reads the Outbox record and publishes it to RabbitMQ.
Scenario A: Everything works
Customer places an order.
Order Service creates the Order entity.
Order Service creates an OutboxMessage entity.
Both are committed in one SQL transaction.
Background worker claims the pending Outbox record.
Worker publishes the event to RabbitMQ.
RabbitMQ positively confirms the publication.
Worker marks the Outbox record as Published.
Inventory Service consumes the event and reserves stock.
Scenario B: RabbitMQ is unavailable
Order and Outbox records are committed successfully.
Background worker attempts publication.
RabbitMQ is unavailable.
Publication fails or times out.
The Outbox record remains eligible for retry, or is marked as retryable failure.
The worker retries later according to the retry policy.
When RabbitMQ becomes available, the event can be published.
Key idea: the event is durably stored in the database before the service attempts to publish it. A temporary broker outage therefore does not automatically mean the event is lost.
4. Outbox table design
A common table name is OutboxMessages.
Column                  Example type            Purpose
Id                      UNIQUEIDENTIFIER        Unique ID of the message
MessageType             NVARCHAR(256)           Event type, e.g. OrderCreatedEvent
Payload                 NVARCHAR(MAX)           Serialized event JSON
AggregateId             UNIQUEIDENTIFIER        ID of the business entity, e.g. Order ID
AggregateType           NVARCHAR(128)           Entity type, e.g. Order
CorrelationId           UNIQUEIDENTIFIER        Links related operations across services
EventVersion            INT                     Event schema version
Status                  INT                     Current Outbox processing state
RetryCount              INT                     Number of publication attempts
CreatedAt               DATETIME2               When the event was created
NextRetryAt             DATETIME2, nullable     Earliest time the event can be retried
PublishedAt             DATETIME2, nullable     When publication was confirmed
LockedBy                NVARCHAR(128), nullable Worker currently holding the lease
LockedUntil             DATETIME2, nullable     Lease expiry time
ErrorMessage            NVARCHAR(MAX), nullable Most recent publication error
Optional fields depend on the application. For example, Destination or RoutingKey can be stored if different event types need different destinations.
Example Outbox record
Column          Value
Id              MSG-001 MessageType     OrderCreatedEvent AggregateId     ORD-101 CorrelationId   COR-123 Status          Pending RetryCount      0 PublishedAt     NULL
Example payload:
{
  "OrderId": "ORD-101",
  "ProductId": "PROD-101",
  "Quantity": 2,
  "TotalAmount": 1500,
  "CorrelationId": "COR-123"
}
The Outbox table is not merely an application log. It is a durable queue of outgoing messages stored in the service's database.
Important identifiers
MessageId: uniquely identifies one event/message. It is useful for duplicate detection.
CorrelationId: connects related operations or messages belonging to the same business flow.
AggregateId: identifies the business entity that produced the event, such as an Order.
EventVersion: helps consumers understand which version of an event schema they are receiving.
A correlation ID and a message ID are not interchangeable. One business flow can contain multiple messages, each with a different message ID but the same correlation ID.
5. Outbox message statuses
A practical status lifecycle is:
Pending
   |
   v
Processing
   |
   +------ Publication confirmed ------> Published
   |
   +------ Temporary failure ----------> Failed / Retryable
   |                                      |
   |                                      +--> Processing (later retry)
   |
   +------ Retry limit exceeded -------> DeadLettered
Status                              Meaning
Pending                             Event is saved and waiting to be claimed
Processing                          A worker has claimed the event and is attempting publication
Published                           RabbitMQ positively confirmed publication and routing handling succeeded
Failed                              An attempt failed; the event is eligible for retry
DeadLettered                        Automatic retries have stopped; investigation or manual replay is required
A Draft state is usually unnecessary. The Outbox record is inserted as Pending in the same transaction as the business record. If the transaction rolls back, neither record is committed.
Published does not mean the consumer processed the message. It means the broker confirmed the publisher's message. Consumer processing is a separate stage.
6. Do we need a separate service?
There are two common implementation options.
Option 1: BackgroundService inside the producer service
For example, the Order Service contains:
OrderService
├── Controllers
├── Services
├── Data
├── Entities
└── OutboxBackgroundService
Advantages:
Simple to develop and deploy.
No additional service to operate.
Uses the same database and application configuration.
Good starting point for learning and many applications.
Option 2: Separate Outbox Dispatcher worker
Order API  ---> SQL Server <--- Outbox Dispatcher Worker
                                  |
                                  v
                               RabbitMQ
Advantages:
Dispatcher can be scaled independently.
API request handling and message publishing have separate runtime lifecycles.
Useful when message volume or operational requirements justify a separate worker.
The dispatcher is not required to be a separate microservice. A .NET BackgroundService can run continuously and poll the Outbox table every few seconds. It does not have to be a cron job.
7. .NET implementation
The following is a learning-oriented example using:
.NET 8
C#
Entity Framework Core
SQL Server
RabbitMQ.Client 7.x
BackgroundService
For production, use the concurrency, confirmation, recovery, and idempotency considerations explained later in this document.
Suggested project structure
OrderService/
├── Data/
│   └── OrderDbContext.cs
├── Entities/
│   ├── Order.cs
│   └── OutboxMessage.cs
├── Events/
│   └── OrderCreatedEvent.cs
├── Services/
│   ├── OrderService.cs
│   ├── OutboxPublisher.cs
│   └── OutboxBackgroundService.cs
├── Controllers/
│   └── OrdersController.cs
└── Program.cs
Step 1: Order entity
public class Order
{
    public Guid Id { get; set; }
    public Guid ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal TotalAmount { get; set; }
    public string Status { get; set; } = "Created";
    public DateTime CreatedAt { get; set; }
}
Step 2: Outbox entity and status enum
public enum OutboxStatus
{
    Pending = 0,
    Processing = 1,
    Published = 2,
    Failed = 3,
    DeadLettered = 4
}
public class OutboxMessage
{
    public Guid Id { get; set; }

    public string MessageType { get; set; } = string.Empty;
    public string Payload { get; set; } = string.Empty;

    public Guid AggregateId { get; set; }
    public Guid CorrelationId { get; set; }

    public OutboxStatus Status { get; set; }

    public int RetryCount { get; set; }

    public DateTime CreatedAt { get; set; }
    public DateTime? PublishedAt { get; set; }
    public DateTime? NextRetryAt { get; set; }

    public DateTime? LockedUntil { get; set; }
    public string? LockedBy { get; set; }

    public string? ErrorMessage { get; set; }
}
Step 3: Integration event
public class OrderCreatedEvent
{
    public Guid OrderId { get; set; }
    public Guid ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal TotalAmount { get; set; }
    public Guid CorrelationId { get; set; }
}
Remember:
OutboxMessage is the database entity.
OrderCreatedEvent is the integration event.
Payload stores the serialized JSON representation of the event.
Step 4: DbContext
public class OrderDbContext : DbContext
{
    public OrderDbContext(
        DbContextOptions<OrderDbContext> options)
        : base(options)
    {
    }

    public DbSet<Order> Orders => Set<Order>();

    public DbSet<OutboxMessage> OutboxMessages =>
        Set<OutboxMessage>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<OutboxMessage>()
            .HasIndex(x => new
            {
                x.Status,
                x.NextRetryAt,
                x.CreatedAt
            });

        modelBuilder.Entity<OutboxMessage>()
            .Property(x => x.Status)
            .HasConversion<int>();
    }
}
Step 5: Create Order and Outbox record in one transaction
This is the core of the pattern.
The Order Service does not publish to RabbitMQ here. It only persists the business entity and the event in the same database transaction.
public class OrderService
{
    private readonly OrderDbContext _dbContext;

    public OrderService(OrderDbContext dbContext)
    {
        _dbContext = dbContext;
    }

    public async Task<Guid> CreateOrderAsync(
        CreateOrderRequest request,
        CancellationToken cancellationToken = default)
    {
        var orderId = Guid.NewGuid();
        var correlationId = Guid.NewGuid();

        var order = new Order
        {
            Id = orderId,
            ProductId = request.ProductId,
            Quantity = request.Quantity,
            TotalAmount = request.TotalAmount,
            Status = "Created",
            CreatedAt = DateTime.UtcNow
        };

        var orderEvent = new OrderCreatedEvent
        {
            OrderId = orderId,
            ProductId = request.ProductId,
            Quantity = request.Quantity,
            TotalAmount = request.TotalAmount,
            CorrelationId = correlationId
        };

        var outboxMessage = new OutboxMessage
        {
            Id = Guid.NewGuid(),
            MessageType = nameof(OrderCreatedEvent),
            Payload = JsonSerializer.Serialize(orderEvent),
            AggregateId = orderId,
            CorrelationId = correlationId,
            Status = OutboxStatus.Pending,
            RetryCount = 0,
            CreatedAt = DateTime.UtcNow
        };

        await using var transaction =
            await _dbContext.Database.BeginTransactionAsync(
                cancellationToken);

        try
        {
            _dbContext.Orders.Add(order);
            _dbContext.OutboxMessages.Add(outboxMessage);

            await _dbContext.SaveChangesAsync(cancellationToken);

            await transaction.CommitAsync(cancellationToken);

            return orderId;
        }
        catch
        {
            await transaction.RollbackAsync(cancellationToken);
            throw;
        }
    }
}
Both inserts are committed together.
If the transaction fails, both inserts roll back. If it commits, both the Order and the pending event are durably stored.
Step 6: RabbitMQ publisher
Install the client:
dotnet add package RabbitMQ.Client
A simplified RabbitMQ.Client 7.x publisher can look like this:
public class OutboxPublisher : IAsyncDisposable
{
    private readonly IConnection _connection;
    private readonly IChannel _channel;

    public OutboxPublisher(
        IConnection connection,
        IChannel channel)
    {
        _connection = connection;
        _channel = channel;
    }

    public async Task PublishAsync(
        OutboxMessage message,
        CancellationToken cancellationToken)
    {
        var body = Encoding.UTF8.GetBytes(message.Payload);

        var properties = new BasicProperties
        {
            Persistent = true,
            MessageId = message.Id.ToString(),
            CorrelationId = message.CorrelationId.ToString(),
            Type = message.MessageType
        };

        await _channel.BasicPublishAsync(
            exchange: "orders.exchange",
            routingKey: "order.created",
            mandatory: true,
            basicProperties: properties,
            body: body,
            cancellationToken: cancellationToken);
    }

    public async ValueTask DisposeAsync()
    {
        await _channel.DisposeAsync();
        await _connection.DisposeAsync();
    }
}
This illustrates the message metadata and publishing call. It is not a complete production connection manager.
For reliable publishing:
Declare a durable exchange.
Declare durable queues and the required bindings.
Enable publisher confirmations on the channel.
Handle positive and negative publisher confirmations.
Handle returned messages when mandatory publishing finds no route.
Only mark the Outbox record as Published after the publication is positively confirmed and routing has been handled.
Handle connection recovery and channel recreation.
Persistent = true requests persistent message delivery. It does not, by itself, guarantee that the message was successfully stored and routed.
Avoid synchronously blocking on asynchronous connection creation in production. Use asynchronous initialization and lifecycle management.
Step 7: Background worker
A basic polling worker demonstrates the processing flow:
public class OutboxBackgroundService : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly OutboxPublisher _publisher;
    private readonly ILogger<OutboxBackgroundService> _logger;

    public OutboxBackgroundService(
        IServiceScopeFactory scopeFactory,
        OutboxPublisher publisher,
        ILogger<OutboxBackgroundService> logger)
    {
        _scopeFactory = scopeFactory;
        _publisher = publisher;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                using var scope = _scopeFactory.CreateScope();

                var dbContext = scope.ServiceProvider
                    .GetRequiredService<OrderDbContext>();

                var messages = await dbContext.OutboxMessages
                    .Where(x =>
                        x.Status == OutboxStatus.Pending ||
                        (x.Status == OutboxStatus.Failed &&
                         (x.NextRetryAt == null ||
                          x.NextRetryAt <= DateTime.UtcNow)))
                    .OrderBy(x => x.CreatedAt)
                    .Take(50)
                    .ToListAsync(stoppingToken);

                foreach (var message in messages)
                {
                    try
                    {
                        await _publisher.PublishAsync(
                            message,
                            stoppingToken);

                        message.Status = OutboxStatus.Published;
                        message.PublishedAt = DateTime.UtcNow;
                        message.ErrorMessage = null;
                    }
                    catch (Exception ex)
                    {
                        message.RetryCount++;
                        message.ErrorMessage = ex.Message;

                        message.Status =
                            message.RetryCount >= 5
                                ? OutboxStatus.DeadLettered
                                : OutboxStatus.Failed;

                        message.NextRetryAt =
                            DateTime.UtcNow.AddSeconds(
                                Math.Pow(2, message.RetryCount));

                        _logger.LogError(
                            ex,
                            "Failed to publish Outbox message {MessageId}",
                            message.Id);
                    }

                    await dbContext.SaveChangesAsync(stoppingToken);
                }
            }
            catch (OperationCanceledException)
                when (stoppingToken.IsCancellationRequested)
            {
                break;
            }
            catch (Exception ex)
            {
                _logger.LogError(
                    ex,
                    "Error processing Outbox messages");
            }

            await Task.Delay(
                TimeSpan.FromSeconds(5),
                stoppingToken);
        }
    }
}
Important limitations of this teaching example:
It does not atomically claim records, so multiple worker instances can publish the same record.
It does not implement lease recovery.
The publisher must be configured to wait for broker confirmation and detect unroutable messages before the worker marks a record as Published.
A timeout can leave the publisher uncertain whether RabbitMQ accepted the message.
A shared RabbitMQ channel must not be concurrently used without suitable synchronization.
Retry and dead-letter handling should distinguish transient errors from permanent configuration or serialization errors.
Use the next section to understand how to make the dispatcher safe for concurrent workers.
Step 8: Register services
builder.Services.AddDbContext<OrderDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));

builder.Services.AddScoped<OrderService>();

// Register an appropriately managed RabbitMQ connection/channel
// and OutboxPublisher implementation.

builder.Services.AddHostedService<OutboxBackgroundService>();
Example configuration:
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=OrderDB;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "RabbitMQ": {
    "Host": "localhost",
    "Username": "guest",
    "Password": "guest"
  }
}
Do not store production credentials in source-controlled configuration files. Use environment variables, a secret manager, or a vault.
8. Production concern: Multiple workers and atomic claiming
Imagine three Order Service instances are running, and each instance has an Outbox BackgroundService.
Without coordination:
Worker 1 ----\
Worker 2 -----+----> Same Pending Outbox record
Worker 3 ----/
All three could fetch and publish the same event.
The solution is to claim records atomically before publishing them.
For SQL Server, one approach is to use UPDLOCK and READPAST:
BEGIN TRANSACTION;

;WITH MessagesToProcess AS
(
    SELECT TOP (50) *
    FROM OutboxMessages WITH (UPDLOCK, READPAST, ROWLOCK)
    WHERE
        Status = 0
        OR
        (
            Status = 3
            AND (NextRetryAt IS NULL
                 OR NextRetryAt <= SYSUTCDATETIME())
        )
        OR
        (
            Status = 1
            AND LockedUntil < SYSUTCDATETIME()
        )
    ORDER BY CreatedAt
)
UPDATE MessagesToProcess
SET
    Status = 1,
    LockedBy = @WorkerId,
    LockedUntil = DATEADD(
        MINUTE, 2, SYSUTCDATETIME())
OUTPUT inserted.*;

COMMIT TRANSACTION;
This is an illustrative claiming query. In production, validate the query against your SQL Server isolation settings, indexes, and workload. ROWLOCK is a hint, not a guarantee.
The dispatcher should:
Claim records in a short database transaction.
Commit the claim.
Publish outside the database transaction.
Update the record only if the worker still owns the claim.
Reclaim records when their leases expire.
Renew leases if publishing can take longer than the lease duration.
Do not hold a SQL transaction open while waiting for RabbitMQ. The database and broker are separate systems, and long-held database locks can hurt performance.
9. Critical failure scenario: RabbitMQ receives the message, but the worker crashes
This is one of the most important concepts in the Outbox Pattern.
Consider this sequence:
Dispatcher publishes OrderCreated.
RabbitMQ accepts the message.
RabbitMQ sends a publisher confirmation.
Dispatcher crashes before updating the Outbox record to Published.
The Outbox record is later retried.
The same message is published again.
Outbox record: Pending
       |
       v
Publish to RabbitMQ
       |
       v
RabbitMQ confirms
       |
       v
Worker crashes before SQL update
       |
       v
Outbox record is still not Published
       |
       v
Retry publishes the message again
       |
       v
Duplicate delivery
This is why the Outbox Pattern generally provides at-least-once delivery, not exactly-once delivery.
A duplicate is possible because the publisher cannot atomically commit a RabbitMQ publish and an SQL status update.
10. Idempotent Consumer Pattern
To handle duplicate messages, the Inventory Service should implement idempotent processing.
An operation is idempotent when performing it more than once has the same business effect as performing it once.
Create a table such as ProcessedMessages:
MessageId   ProcessedAt
MSG-001     2026-12-22
Add a unique constraint on MessageId.
Example entity:
public class ProcessedMessage
{
    public Guid MessageId { get; set; }

    public DateTime ProcessedAt { get; set; }
}
Consumer handler:
public async Task HandleOrderCreatedAsync(
    OrderCreatedEvent message,
    Guid messageId)
{
    await using var transaction =
        await _dbContext.Database.BeginTransactionAsync();

    var alreadyProcessed =
        await _dbContext.ProcessedMessages
            .AnyAsync(x => x.MessageId == messageId);

    if (alreadyProcessed)
    {
        await transaction.CommitAsync();
        return;
    }

    var inventory = await _dbContext.Inventory
        .FirstAsync(x => x.ProductId == message.ProductId);

    if (inventory.AvailableQuantity < message.Quantity)
    {
        throw new InvalidOperationException(
            "Insufficient inventory");
    }

    inventory.AvailableQuantity -= message.Quantity;

    _dbContext.ProcessedMessages.Add(
        new ProcessedMessage
        {
            MessageId = messageId,
            ProcessedAt = DateTime.UtcNow
        });

    await _dbContext.SaveChangesAsync();

    await transaction.CommitAsync();
}
The consumer should ACK the RabbitMQ delivery only after the database transaction commits successfully.
If processing fails, do not ACK it as successfully processed. Apply an appropriate retry and dead-letter strategy.
The unique constraint is important because two duplicate deliveries can arrive concurrently. The database must be the final authority preventing duplicate processing.
How Outbox and Idempotent Consumer work together
Pattern                             Responsibility
Transactional Outbox                Durably stores outgoing events with the business database update
Idempotent Consumer                 Prevents duplicate deliveries from causing duplicate business effects
11. RabbitMQ Publisher Confirms vs Consumer ACK
These are different acknowledgements.
Publisher Confirm
The producer asks RabbitMQ to publish a message and receives confirmation that the broker accepted it.
Order Service
     |
     | Publish message
     v
RabbitMQ
     |
     | Publisher ACK
     v
Order Service
     |
     v
Outbox Status = Published
Consumer ACK
The consumer acknowledges that it has successfully processed a delivery.
RabbitMQ
     |
     | Deliver message
     v
Inventory Service
     |
     | Update inventory and commit DB transaction
     v
Consumer ACK
     |
     v
RabbitMQ can remove the acknowledged delivery
Publisher confirms do not mean the consumer has processed the message.
Consumer ACKs do not tell the original producer that the business workflow is complete.
12. Retry strategy and Dead Letter handling
Do not retry a failed publication continuously without limits.
A typical retry strategy includes:
Maximum retry count.
Exponential backoff.
Random jitter.
Error logging and monitoring.
Dead-letter status after the retry limit.
Manual replay after investigation.
Example exponential backoff:
var delaySeconds = Math.Pow(2, retryCount);
Retry attempt                                     Delay
1                                             2 seconds 2                                             4 seconds 3                                             8 seconds 4                                            16 seconds 5                 Stop automatic retries / DeadLettered
Add jitter in production to avoid multiple workers retrying at exactly the same time.
A DeadLettered Outbox record should retain its payload and error details. It should be possible to inspect and deliberately replay it after the root cause has been fixed.
Distinguish between:
Outbox dead-letter status: the dispatcher gave up publishing this database record.
RabbitMQ dead-letter queue (DLQ): RabbitMQ routed a message there based on queue dead-letter rules, such as rejection, expiration, or queue length policies.
They are related operational concepts, but they are not the same thing.
13. Event ordering
Suppose the Order Service produces:
OrderCreated
OrderCancelled
If multiple workers publish concurrently, the messages may reach RabbitMQ or the consumer in an unexpected order.
If strict ordering is required, consider:
Grouping or partitioning events by AggregateId.
Publishing sequentially for the same aggregate.
Using event version numbers.
Preventing later events for an aggregate from overtaking earlier events.
Designing consumers to detect and handle version gaps.
Ordering by CreatedAt in a SQL query alone does not guarantee end-to-end ordering when multiple workers and broker consumers are involved.
14. Correlation ID vs Message ID
These identifiers serve different purposes.
Message ID
Identifies one particular message.
Example:
MessageId = MSG-001
It is used for:
Duplicate detection.
Message tracing.
Consumer idempotency.
Correlation ID
Identifies a broader business flow.
Example:
Customer places order
       |
       | CorrelationId = COR-123
       v
OrderCreated
       |
       | CorrelationId = COR-123
       v
InventoryReserved
       |
       | CorrelationId = COR-123
       v
PaymentRequested
All these events can have different MessageIds but share the same CorrelationId.
15. Outbox vs Inbox vs Saga
These patterns solve different problems and are often used together.
Pattern                             Problem solved
Transactional Outbox                Reliable persistence of outgoing messages with business changes
Inbox / Idempotent Consumer         Duplicate message processing
Saga                                Coordinating a business transaction across multiple services
Example: Order, Inventory and Payment
Order Service
    |
    | OrderCreated
    v
Inventory Service
    |
    | InventoryReserved
    v
Payment Service
    |
    | PaymentCompleted
    v
Order Service
Each service can use its own Outbox to reliably publish events.
If payment fails after inventory has been reserved, a Saga can trigger a compensating action such as releasing the inventory reservation.
A Saga is not one large ACID transaction across all services. Each service performs its own local transaction and communicates through messages.
16. When should we use Transactional Outbox?
Use it when:
A service updates its database and publishes an event as part of the same business operation.
Losing an event would leave downstream services inconsistent.
You need reliable event publication despite temporary broker outages.
You want to avoid distributed transactions between the database and broker.
Your architecture uses asynchronous event-driven communication.
It may not be necessary for every message. For example, a non-critical telemetry message may not justify the additional database writes and dispatcher complexity.
17. Interview questions and answers
Q1. What problem does Transactional Outbox solve?
It solves the dual-write problem. It ensures the business data and the outgoing event record are committed together in one database transaction.
Q2. Why not publish directly to RabbitMQ after saving an order?
Because the database operation can succeed while RabbitMQ publication fails. This can leave the database and downstream services inconsistent.
Q3. Why do we need an Outbox table?
It durably stores outgoing events until the dispatcher can publish them successfully.
Q4. Why use a BackgroundService?
It continuously polls or processes pending Outbox records without blocking the customer-facing order request.
Q5. What happens if RabbitMQ is down?
The event remains stored in the Outbox table. The dispatcher retries publication when the broker becomes available.
Q6. Does the Outbox Pattern guarantee exactly-once delivery?
No. It generally provides at-least-once delivery. A crash after broker confirmation but before the database status update can cause the event to be published again.
Q7. How do you prevent duplicate processing?
Use an idempotent consumer, a stable MessageId, and a unique constraint in a ProcessedMessages table. Perform the business update and processed-message insert in the same local database transaction.
Q8. What is the purpose of CorrelationId?
It links related messages and operations belonging to the same business flow. It is useful for distributed tracing.
Q9. What are Publisher Confirms?
They are broker acknowledgements that tell the producer whether RabbitMQ accepted a publication. They are separate from consumer acknowledgements.
Q10. What if multiple dispatcher instances fetch the same record?
Use atomic claiming with database locking or another concurrency-control strategy, plus leases and recovery of abandoned claims.
Q11. Can Polly be used with the Outbox Pattern?
Yes. Polly can help with transient retries and resilience around operations. However, Polly alone does not provide durable event storage. The Outbox table is what preserves the event across process restarts and broker outages.
Q12. Does Published mean the Inventory Service processed the event?
No. Published means the broker confirmed publication. Consumer processing is a separate step and requires consumer acknowledgements or business-level responses if the producer needs to know the outcome.
18. Final summary
Remember the complete flow:
Customer places an order.
Order Service creates the Order entity.
Order Service creates an Outbox record containing the integration event.
Both records are saved in the same database transaction.
Transaction commits.
Background worker claims pending Outbox records.
Worker publishes events to RabbitMQ.
Worker waits for publisher confirmation and handles unroutable messages.
Worker marks successful records as Published.
Failed records are retried according to the retry policy.
Inventory Service receives the event.
Inventory Service checks whether the message was already processed.
Inventory Service updates inventory and records the MessageId in one database transaction.
Inventory Service ACKs the RabbitMQ delivery after the transaction commits.
The most important takeaway
Transactional Outbox does not guarantee that RabbitMQ will always be available. It ensures that the application does not lose the intention to publish an event just because RabbitMQ is unavailable.
In simple Hinglish:
Pehle Order aur uska event apne database mein ek hi transaction mein safely save karo. RabbitMQ available ho ya unavailable, event database mein rahega. Background worker us event ko publish karne ki responsibility lega. Agar duplicate message aa gaya, toh consumer idempotency se duplicate business processing prevent karega.
That is the Transactional Outbox Pattern.