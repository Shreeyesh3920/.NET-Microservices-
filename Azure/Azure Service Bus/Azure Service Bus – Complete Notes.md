# Azure Service Bus -- Complete Notes (.NET)

> Definitions and technical concepts are in simple English. Hinglish
> explanations and examples are included to make the concepts easier to
> understand.

## Table of Contents

1.  What is Azure Service Bus?
2.  Why use a message broker?
3.  Core terminology
4.  Queues
5.  Topics and subscriptions
6.  Queue vs Topic
7.  .NET SDK and important classes
8.  Sending messages
9.  Receiving messages
10. Message settlement
11. PeekLock vs ReceiveAndDelete
12. Receiver vs Processor
13. Message properties
14. Serialization and deserialization
15. Subscription filters
16. Dead-Letter Queue
17. Cross-entity transactions
18. Saga pattern
19. Reliability concepts
20. E-commerce example
21. Interview questions and quick revision

------------------------------------------------------------------------

## 1. What is Azure Service Bus?

**Definition:** Azure Service Bus is a fully managed cloud message
broker provided by Microsoft Azure. It allows applications and services
to communicate by sending and receiving messages without needing to
communicate directly with each other.

It supports asynchronous communication through queues and
publish/subscribe communication through topics and subscriptions.

### Hinglish explanation

Maan lo hamare application mein 3 microservices hain: Order Service,
Payment Service, and Inventory Service.

Normally, Order Service ko Payment Service aur Inventory Service ko
directly call karna padega. Agar Payment Service temporarily down hai,
toh Order Service ka request fail ho sakta hai.

Azure Service Bus beech mein message broker ki tarah kaam karta hai.
Order Service message send karegi. Service Bus message ko hold kar sakta
hai, aur Payment Service available hone par usse receive karke process
kar sakti hai.

**Simple idea:** Services ko ek doosre ke online hone ka wait karke
directly communicate karna zaroori nahi hota.

``` text
Order Service
     |
     | Send message
     v
Azure Service Bus
     |
     | Receive message
     v
Payment Service
```

### Benefits

-   **Loose coupling:** Services do not need direct knowledge of each
    other's implementation.
-   **Asynchronous communication:** The sender does not have to wait for
    the receiver to finish processing.
-   **Reliability:** Messages can remain in the broker until consumers
    receive and settle them.
-   **Load leveling:** A queue can absorb bursts of messages while
    consumers process them at their own pace.
-   **Scalability:** Consumers can be scaled independently.
-   **Durability:** Messages can be stored by the broker, subject to
    entity configuration, message expiration, and service limits.

------------------------------------------------------------------------

## 2. Why use a Message Broker?

**Definition:** A message broker is an intermediary that accepts
messages from producers and makes them available to consumers.

-   **Producer:** Application or service that sends a message.
-   **Consumer:** Application or service that receives and processes a
    message.
-   **Broker:** Middleware that stores and routes messages.

### Without a message broker

``` text
Order Service ---> Payment Service
       |
       +----------> Inventory Service
       |
       +----------> Notification Service
```

The Order Service needs to know about and communicate directly with
multiple services.

### With a message broker

``` text
                    +--> Payment Service
                    |
Order Service --> Service Bus
                    |
                    +--> Inventory Service
                    |
                    +--> Notification Service
```

### Hinglish example

Agar 10,000 orders ek saath place hote hain, toh Order Service ko har
downstream service ka response synchronously wait karna zaroori nahi.
Woh messages Service Bus mein bhej sakti hai. Consumer services apni
processing capacity ke according messages process karengi.

**Important:** Message broker use karne se business workflow
automatically successful nahi ho jaata. Consumer failures, retries,
duplicate messages, and business consistency ko bhi handle karna hota
hai.

------------------------------------------------------------------------

## 3. Core Terminology

  -----------------------------------------------------------------------
  Term                                Definition
  ----------------------------------- -----------------------------------
  Namespace                           A management container that holds
                                      Service Bus entities such as queues
                                      and topics.

  Queue                               A messaging entity where messages
                                      are generally processed by
                                      competing consumers.

  Topic                               A publish/subscribe messaging
                                      entity to which publishers send
                                      messages.

  Subscription                        A virtual queue associated with a
                                      topic. It receives copies of
                                      messages that match its rules.

  Message                             The data or event sent through
                                      Service Bus.

  Producer                            The service that sends messages.

  Consumer                            The service that receives and
                                      processes messages.

  Broker                              The intermediary that accepts and
                                      routes messages.

  Message lock                        A temporary exclusive processing
                                      lock used in PeekLock mode.

  Dead-Letter Queue                   A special subqueue for messages
                                      that cannot or should not be
                                      processed normally.

  Filter                              A rule that determines whether a
                                      topic message is copied to a
                                      subscription.
  -----------------------------------------------------------------------

### Namespace vs Queue

A namespace is not the same thing as a queue.

``` text
Namespace: ecom-demo-service-bus
    |
    +-- Queue: demoqueue
    |
    +-- Queue: paymentqueue
    |
    +-- Topic: OrderTopic
             |
             +-- Subscription: PaymentSubscription
             |
             +-- Subscription: InventorySubscription
```

Hinglish: Namespace ko ek container ya building samjho. Uske andar
multiple queues aur topics ho sakte hain.

------------------------------------------------------------------------

## 4. Queues

**Definition:** A queue is a Service Bus entity that stores messages
until a consumer receives and processes them.

Queues commonly use the **competing consumers** pattern. Multiple
consumers can listen to the same queue, but each successfully received
message is normally locked for one consumer at a time in PeekLock mode.

``` text
Order Service
     |
     | Send OrderCreated
     v
OrderQueue
     |
     +------> Consumer A
     |
     +------> Consumer B
```

Consumer A and Consumer B compete for available messages. This is useful
for distributing work.

### Hinglish explanation

Maan lo queue mein 100 messages hain aur 2 workers available hain.
Service Bus messages ko workers ke beech distribute kar sakta hai. Ek
particular message ko ek time par normally ek consumer lock karke
process karega.

### When should we use a queue?

-   Background jobs
-   Order processing
-   Email or notification processing
-   Image or document processing
-   Work distribution between multiple workers

------------------------------------------------------------------------

## 5. Topics and Subscriptions

**Definition:** A topic is a publish/subscribe messaging entity. A
publisher sends a message to a topic, and the topic can copy that
message into multiple subscriptions according to their rules.

A subscription behaves like a virtual queue.

``` text
                  Order Service
                        |
                        | Publish OrderCreated
                        v
                    OrderTopic
                   /     |      \
                  /      |       \
                 v       v        v
             Payment  Inventory  Notification
             Sub.     Sub.       Sub.
```

Each matching subscription receives its own copy of the message.

### Hinglish explanation

Ek order create hua. Ab Payment Service ko payment process karna hai,
Inventory Service ko stock reserve karna hai, aur Notification Service
ko customer ko email bhejna hai.

Order Service ek event Topic par publish karegi. Alag-alag subscriptions
ko us event ki copy mil sakti hai.

**Important:** Topic par publish karne ka matlab ye nahi ki har
subscription ka consumer successfully process bhi kar chuka hai. Har
subscription apne messages aur processing state ko independently manage
karti hai.

### When should we use topics?

Use topics when one event needs to be consumed independently by multiple
services.

Examples: `OrderCreated`, `PaymentCompleted`, `CustomerRegistered`,
`DocumentUploaded`.

------------------------------------------------------------------------

## 6. Queue vs Topic

  -----------------------------------------------------------------------
  Queue                               Topic
  ----------------------------------- -----------------------------------
  Point-to-point / competing          Publish/subscribe pattern
  consumers pattern                   

  Message is processed from the queue Message can be copied to multiple
  by a consumer                       subscriptions

  Useful for distributing work        Useful for broadcasting events

  No subscription is required         Consumers receive messages through
                                      subscriptions

  Multiple consumers compete for      Each subscription has its own
  messages                            message copy
  -----------------------------------------------------------------------

**Easy example:** Queue = ek task ko worker pool mein distribute karna.
Topic = ek announcement multiple departments ko bhejna.

------------------------------------------------------------------------

## 7. Azure Service Bus .NET SDK

Install the NuGet package:

``` bash
dotnet add package Azure.Messaging.ServiceBus
```

The `ServiceBusAdministrationClient` is also part of the Service Bus SDK
and is used to create and manage entities and rules.

### Important SDK classes

  -----------------------------------------------------------------------
  Class                               Responsibility
  ----------------------------------- -----------------------------------
  `ServiceBusClient`                  Main SDK entry point. Creates
                                      senders, receivers, and processors.

  `ServiceBusSender`                  Sends messages to a queue or topic.

  `ServiceBusReceiver`                Manually receives and settles
                                      messages.

  `ServiceBusProcessor`               Automatically receives messages and
                                      invokes event handlers.

  `ServiceBusAdministrationClient`    Creates and manages entities and
                                      subscription rules.

  `ServiceBusMessage`                 Represents a message being sent.

  `ServiceBusReceivedMessage`         Represents a received message.
  -----------------------------------------------------------------------

### Connection string

For learning, load the connection string from configuration or an
environment variable:

``` csharp
string connectionString =
    Environment.GetEnvironmentVariable("SERVICE_BUS_CONNECTION_STRING")
    ?? throw new InvalidOperationException("Service Bus connection string is missing.");
```

Do not hardcode connection strings or commit SAS keys to GitHub. If a
key is exposed, regenerate or revoke it in Azure. For production, prefer
Microsoft Entra ID authentication with managed identity where
applicable.

------------------------------------------------------------------------

## 8. Sending Messages

**Definition:** Sending means publishing a message to a queue or topic
using `ServiceBusSender`.

### Employee model

``` csharp
public class Employee
{
    public int EmployeeId { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Department { get; set; } = string.Empty;
    public decimal Salary { get; set; }
}
```

### Sender code

``` csharp
using Azure.Messaging.ServiceBus;
using System.Text.Json;

string connectionString =
    Environment.GetEnvironmentVariable("SERVICE_BUS_CONNECTION_STRING")
    ?? throw new InvalidOperationException("Missing connection string.");

string queueName = "demoqueue";

Employee employee = new Employee
{
    EmployeeId = 101,
    Name = "Shreeyesh",
    Department = "Software Development",
    Salary = 50000
};

string jsonMessage = JsonSerializer.Serialize(employee);

await using var client = new ServiceBusClient(connectionString);
await using ServiceBusSender sender = client.CreateSender(queueName);

var message = new ServiceBusMessage(jsonMessage)
{
    ContentType = "application/json"
};

await sender.SendMessageAsync(message);

Console.WriteLine("Message sent successfully.");
```

### Hinglish explanation

1.  Employee object create kiya.
2.  `JsonSerializer.Serialize()` se object ko JSON string mein convert
    kiya.
3.  `ServiceBusClient` se Service Bus connection establish kiya.
4.  `CreateSender()` se queue ke liye sender banaya.
5.  `ServiceBusMessage` banaya.
6.  `SendMessageAsync()` se message send kiya.

**Why `async` and `await`?** Sending a message is an I/O operation.
`await` lets the application wait asynchronously for the send operation
to complete instead of blocking the thread.

------------------------------------------------------------------------

## 9. Receiving Messages

**Definition:** Receiving means fetching messages from a queue or
subscription using `ServiceBusReceiver` or `ServiceBusProcessor`.

### Manual receiver example

``` csharp
using Azure.Messaging.ServiceBus;
using System.Text.Json;

string connectionString =
    Environment.GetEnvironmentVariable("SERVICE_BUS_CONNECTION_STRING")
    ?? throw new InvalidOperationException("Missing connection string.");

string queueName = "demoqueue";

await using var client = new ServiceBusClient(connectionString);
await using ServiceBusReceiver receiver = client.CreateReceiver(queueName);

ServiceBusReceivedMessage? message =
    await receiver.ReceiveMessageAsync();

if (message is not null)
{
    Employee? employee =
        JsonSerializer.Deserialize<Employee>(message.Body.ToString());

    if (employee is not null)
    {
        Console.WriteLine($"ID: {employee.EmployeeId}");
        Console.WriteLine($"Name: {employee.Name}");
        Console.WriteLine($"Department: {employee.Department}");

        // Complete only after successful processing.
        await receiver.CompleteMessageAsync(message);
    }
    else
    {
        await receiver.DeadLetterMessageAsync(
            message,
            "InvalidEmployee",
            "Employee payload could not be deserialized.");
    }
}
else
{
    Console.WriteLine("No message available.");
}
```

In PeekLock mode, receiving a message does not automatically delete it.
The consumer must settle it after processing.

------------------------------------------------------------------------

## 10. Message Settlement

**Definition:** Message settlement is the action taken by a consumer to
tell Service Bus what should happen to a received message.

### 10.1 Complete

**Definition:** Marks the message as successfully processed and removes
it from the queue or subscription.

``` csharp
await receiver.CompleteMessageAsync(message);
```

Hinglish: Kaam successfully complete ho gaya, toh Service Bus ko bolo ki
message ab queue se remove kar sakta hai.

### 10.2 Abandon

**Definition:** Releases the message lock so that the message becomes
available for another receive attempt.

``` csharp
await receiver.AbandonMessageAsync(message);
```

Hinglish: Abhi process nahi kar paaye. Lock release kar do, taaki
message baad mein dobara receive ho sake.

### 10.3 DeadLetter

**Definition:** Moves the message to the entity's Dead-Letter Queue.

``` csharp
await receiver.DeadLetterMessageAsync(
    message,
    "InvalidData",
    "Required employee fields are missing.");
```

Hinglish: Message invalid lag raha hai ya normal processing possible
nahi hai. Isko DLQ mein bhej do taaki baad mein investigate kar sakein.

### 10.4 Defer

**Definition:** Defers a message so that it is not available through
normal receive operations. It can later be retrieved using its sequence
number.

``` csharp
long sequenceNumber = message.SequenceNumber;

await receiver.DeferMessageAsync(message);

// Later:
ServiceBusReceivedMessage? deferredMessage =
    await receiver.ReceiveDeferredMessageAsync(sequenceNumber);
```

Hinglish: Message ko abhi process nahi karna, lekin delete bhi nahi
karna. Baad mein sequence number se specifically retrieve karenge.

### 10.5 RenewMessageLock

**Definition:** Extends the lock duration of a message that is currently
locked by the receiver, if the lock is still valid.

``` csharp
await receiver.RenewMessageLockAsync(message);
```

Hinglish: Processing mein zyada time lag raha hai. Lock expire hone se
pehle usko renew kar sakte hain.

------------------------------------------------------------------------

## 11. PeekLock vs ReceiveAndDelete

These are the two receive modes available in Azure Service Bus.

### 11.1 PeekLock

**Definition:** In PeekLock mode, Service Bus locks the message
temporarily when a consumer receives it. The message is not deleted
immediately.

After processing, the consumer must settle it using Complete, Abandon,
DeadLetter, or Defer.

``` csharp
await using var receiver = client.CreateReceiver(
    queueName,
    new ServiceBusReceiverOptions
    {
        ReceiveMode = ServiceBusReceiveMode.PeekLock
    });
```

Flow:

``` text
Message in Queue
      |
      v
Consumer receives message
      |
      v
Message is locked
      |
      v
Consumer processes message
      |
      +---- Success ----> Complete (remove message)
      |
      +---- Failure ----> Abandon (make available again)
      |
      +---- Invalid ----> DeadLetter (move to DLQ)
```

If the consumer crashes before settling the message, the lock eventually
expires and the message can be delivered again.

**Hinglish example:** Payment process kar rahe ho. Message receive hua,
lock mil gaya. Payment successfully process hua toh Complete. Agar
application crash ho gayi aur Complete nahi hua, lock expire hone ke
baad message dobara deliver ho sakta hai.

### 11.2 ReceiveAndDelete

**Definition:** In ReceiveAndDelete mode, the message is deleted by
Service Bus as soon as it is delivered to the consumer.

``` csharp
await using var receiver = client.CreateReceiver(
    queueName,
    new ServiceBusReceiverOptions
    {
        ReceiveMode = ServiceBusReceiveMode.ReceiveAndDelete
    });
```

There is no message lock and no need to call Complete or Abandon.

**Hinglish example:** Message receive hote hi delete ho gaya. Agar
application processing ke beech crash ho gayi, toh message lost ho sakta
hai. Isliye important business operations ke liye generally ye mode
suitable nahi hota.

### Comparison

  -----------------------------------------------------------------------
  PeekLock                            ReceiveAndDelete
  ----------------------------------- -----------------------------------
  Message is locked temporarily       Message is deleted when received

  Requires settlement                 No settlement required

  Can be redelivered if not completed Cannot be redelivered after
                                      successful delivery

  Safer for important business        Suitable only when message loss is
  processing                          acceptable

  Default receive mode                Must be explicitly selected
  -----------------------------------------------------------------------

**Recommendation:** For orders, payments, inventory, and other important
business operations, prefer PeekLock and design consumers to handle
duplicate deliveries safely.

------------------------------------------------------------------------

## 12. ServiceBusReceiver vs ServiceBusProcessor

Both can receive messages, but their programming models are different.

### ServiceBusReceiver

**Definition:** `ServiceBusReceiver` provides manual control over
receiving and settling messages.

``` csharp
ServiceBusReceivedMessage? message =
    await receiver.ReceiveMessageAsync();

if (message is not null)
{
    // Process message.
    await receiver.CompleteMessageAsync(message);
}
```

You decide when to receive the next message and how to handle each one.

### ServiceBusProcessor

**Definition:** `ServiceBusProcessor` provides an event-driven model
that automatically receives messages and invokes your message and error
handlers.

``` csharp
await using var client = new ServiceBusClient(connectionString);

ServiceBusProcessor processor =
    client.CreateProcessor(queueName);

processor.ProcessMessageAsync += async args =>
{
    string body = args.Message.Body.ToString();

    Console.WriteLine($"Received: {body}");

    await args.CompleteMessageAsync(args.Message);
};

processor.ProcessErrorAsync += args =>
{
    Console.WriteLine(args.Exception.Message);
    return Task.CompletedTask;
};

await processor.StartProcessingAsync();

Console.WriteLine("Processor started. Press Enter to stop.");
Console.ReadLine();

await processor.StopProcessingAsync();
```

### Comparison

  -----------------------------------------------------------------------
  ServiceBusReceiver                  ServiceBusProcessor
  ----------------------------------- -----------------------------------
  Manual receiving                    Automatic event-driven receiving

  You call receive methods            SDK invokes callbacks

  You control the receive loop        Processor manages receiving

  Useful for custom workflows and     Useful for continuous background
  one-off operations                  message processing
  -----------------------------------------------------------------------

Hinglish: `ServiceBusReceiver` mein tum khud message receive karte ho.
`ServiceBusProcessor` mein tum callback register karte ho. SDK
background mein messages receive karke tumhara `ProcessMessageAsync`
handler execute karta hai.

For a long-running application, a common approach is to host the
processor inside a .NET `BackgroundService`.

------------------------------------------------------------------------

## 13. Message Properties

A Service Bus message contains a body and metadata.

### Body

The actual payload, for example:

``` json
{
  "orderId": 101,
  "amount": 15000
}
```

### Common message properties

  -----------------------------------------------------------------------
  Property                            Meaning
  ----------------------------------- -----------------------------------
  `MessageId`                         Identifier of the message. Can help
                                      with duplicate detection and
                                      application-level idempotency.

  `CorrelationId`                     Identifier used to associate
                                      related messages or operations.

  `Subject`                           Application-defined message purpose
                                      or type.

  `ContentType`                       Describes the content format, such
                                      as `application/json`.

  `ReplyTo`                           Address or entity to which a reply
                                      should be sent, if using a
                                      request/reply pattern.

  `TimeToLive`                        How long the message can remain
                                      available before expiration.

  `ApplicationProperties`             Custom key-value properties added
                                      by the application.
  -----------------------------------------------------------------------

### Example

``` csharp
var message = new ServiceBusMessage(
    "{\"orderId\":101,\"amount\":15000}")
{
    MessageId = "ORDER-101",
    CorrelationId = "CHECKOUT-5001",
    Subject = "OrderCreated",
    ContentType = "application/json",
    TimeToLive = TimeSpan.FromHours(1)
};

message.ApplicationProperties["Region"] = "India";
message.ApplicationProperties["OrderType"] = "Premium";

await sender.SendMessageAsync(message);
```

Hinglish: Body mein actual JSON data hai. Properties mein metadata hai
jo message ke baare mein additional information deti hai. Example:
`Region = India` property ka use subscription filter mein kar sakte ho.

**Important:** Application properties are metadata. A filter evaluates
message properties, not arbitrary fields buried inside a JSON body.

------------------------------------------------------------------------

## 14. Serialization and Deserialization

**Serialization:** Converting an object into a format that can be
transmitted or stored, such as JSON.

**Deserialization:** Converting JSON data back into an object.

### Serialization

``` csharp
Employee employee = new Employee
{
    EmployeeId = 101,
    Name = "Shreeyesh",
    Department = "Software Development",
    Salary = 50000
};

string json = JsonSerializer.Serialize(employee);
```

Example output:

``` json
{
  "EmployeeId": 101,
  "Name": "Shreeyesh",
  "Department": "Software Development",
  "Salary": 50000
}
```

### Deserialization

``` csharp
Employee? employee =
    JsonSerializer.Deserialize<Employee>(json);
```

Hinglish: C# object directly network ke through as a normal object send
nahi hota. Isliye object ko JSON string mein convert karte hain.
Receiver JSON ko wapas C# object mein convert karta hai.

------------------------------------------------------------------------

## 15. Subscription Filters

**Definition:** A subscription filter is a rule that determines whether
a message published to a topic should be copied into a particular
subscription.

Filters are primarily used with **topics and subscriptions**, not as a
general filtering mechanism for queues.

### Example scenario

An e-commerce application publishes orders to `OrderTopic`.

  Order   Region     Amount
  ------- -------- --------
  101     India        5000
  102     USA          8000
  103     India       15000

Subscriptions:

-   `IndiaOrders`: only Indian orders.
-   `USAOrders`: only USA orders.
-   `HighValueOrders`: orders above 10,000.

### 15.1 SQL Filter

**Definition:** A SQL filter uses a SQL-like expression to evaluate
message system properties and application properties.

Example:

``` sql
Region = 'India' AND Amount > 10000
```

This matches a message only when both conditions are true.

#### Create a SQL rule using C

``` csharp
using Azure.Messaging.ServiceBus.Administration;

var adminClient =
    new ServiceBusAdministrationClient(connectionString);

string topicName = "OrderTopic";
string subscriptionName = "HighValueIndiaOrders";

// The subscription must already exist.
// Remove the default rule if you want only your custom rule.
await adminClient.DeleteRuleAsync(
    topicName,
    subscriptionName,
    "$Default");

var rule = new CreateRuleOptions(
    "IndiaHighValueRule",
    new SqlRuleFilter(
        "Region = 'India' AND Amount > 10000"));

await adminClient.CreateRuleAsync(
    topicName,
    subscriptionName,
    rule);
```

#### Send a message with application properties

``` csharp
var message = new ServiceBusMessage("New order received")
{
    ContentType = "text/plain"
};

message.ApplicationProperties["Region"] = "India";
message.ApplicationProperties["Amount"] = 15000;

await sender.SendMessageAsync(message);
```

This message matches the filter.

Hinglish: SQL filter mein hum conditions laga sakte hain. Jaise
`Region India hona chahiye AND Amount 10000 se zyada hona chahiye`. Dono
conditions true hongi tabhi message subscription mein jayega.

### 15.2 Correlation Filter

**Definition:** A correlation filter matches messages based on exact
values of selected message properties. It is useful when you need exact
matching rather than complex expressions.

#### Create a correlation rule

``` csharp
var filter = new CorrelationRuleFilter
{
    Subject = "PaymentFailed",
    CorrelationId = "ORDER-101"
};

var rule = new CreateRuleOptions(
    "PaymentFailedRule",
    filter);

await adminClient.CreateRuleAsync(
    topicName,
    subscriptionName,
    rule);
```

#### Send a matching message

``` csharp
var message = new ServiceBusMessage(
    "Payment failed for Order 101")
{
    Subject = "PaymentFailed",
    CorrelationId = "ORDER-101"
};

await sender.SendMessageAsync(message);
```

Both specified values must match.

Hinglish: Correlation filter tab use karo jab exact property match karna
ho. Example: `Subject` exactly `PaymentFailed` aur `CorrelationId`
exactly `ORDER-101` hona chahiye.

### 15.3 True Filter

**Definition:** A True filter matches every message.

``` csharp
var rule = new CreateRuleOptions(
    "AllMessagesRule",
    new TrueRuleFilter());
```

Equivalent SQL expression:

``` sql
1 = 1
```

Use case: A subscription should receive all messages.

### 15.4 False Filter

**Definition:** A False filter matches no messages.

``` csharp
var rule = new CreateRuleOptions(
    "NoMessagesRule",
    new FalseRuleFilter());
```

Equivalent SQL expression:

``` sql
1 = 0
```

Use case: A subscription should not receive messages through this rule.

### 15.5 How multiple rules work

Suppose one subscription has these two rules:

``` sql
Region = 'India'
```

``` sql
Amount > 10000
```

A message matching either rule can be copied to the subscription. Rules
are effectively combined as OR for message matching.

If both conditions must be true, create one rule:

``` sql
Region = 'India' AND Amount > 10000
```

**Important default-rule behavior:** A newly created subscription
normally has a `$Default` rule that matches all messages. If you add a
restrictive rule but leave `$Default` in place, the default rule can
still allow every message into the subscription. Remove `$Default` when
you want only your custom rules.

### SQL vs Correlation Filter

  -----------------------------------------------------------------------
  SQL Filter                          Correlation Filter
  ----------------------------------- -----------------------------------
  Supports expressions and operators  Matches exact property values

  Supports AND, OR, comparisons, and  Multiple specified properties are
  other supported SQL-filter syntax   matched together

  Useful for complex conditions       Useful for simple exact matching

  Generally more flexible             Generally more efficient for exact
                                      matching
  -----------------------------------------------------------------------

### Important filter limitation

Filters evaluate message properties, not fields inside the serialized
JSON body.

For example, if the body contains:

``` json
{
  "employee": {
    "department": "IT"
  }
}
```

A subscription filter cannot directly inspect `employee.department`
inside this JSON body.

Instead, add a property:

``` csharp
message.ApplicationProperties["Department"] = "IT";
```

Then filter using:

``` sql
Department = 'IT'
```

------------------------------------------------------------------------

## 16. Dead-Letter Queue (DLQ)

**Definition:** A Dead-Letter Queue is a special subqueue that stores
messages that cannot be delivered or processed successfully through the
normal message flow.

Every queue and every topic subscription has its own DLQ.

### Common reasons a message can go to the DLQ

-   The consumer explicitly dead-letters the message.
-   The message exceeds the entity's maximum delivery count.
-   The message expires and the entity is configured to send expired
    messages to the dead-letter subqueue.
-   Certain broker-side delivery or forwarding conditions cause
    dead-lettering.

### Hinglish explanation

Maan lo queue mein ek employee message aaya, lekin JSON invalid hai ya
required fields missing hain. Consumer us message ko repeatedly process
karne ki jagah DLQ mein move kar sakta hai. Baad mein developer DLQ
inspect karke issue fix kar sakta hai.

### Manually dead-letter a message

``` csharp
await receiver.DeadLetterMessageAsync(
    message,
    "InvalidEmployee",
    "Employee ID is missing.");
```

### Receive messages from DLQ

``` csharp
await using var dlqReceiver = client.CreateReceiver(
    "demoqueue",
    new ServiceBusReceiverOptions
    {
        SubQueue = SubQueue.DeadLetter
    });

ServiceBusReceivedMessage? deadLetterMessage =
    await dlqReceiver.ReceiveMessageAsync();

if (deadLetterMessage is not null)
{
    Console.WriteLine(
        $"Reason: {deadLetterMessage.DeadLetterReason}");

    Console.WriteLine(
        $"Description: {deadLetterMessage.DeadLetterErrorDescription}");

    Console.WriteLine(
        $"Body: {deadLetterMessage.Body}");

    // Complete after investigation or successful handling.
    await dlqReceiver.CompleteMessageAsync(deadLetterMessage);
}
```

### MaxDeliveryCount

A message that is repeatedly abandoned or whose lock repeatedly expires
can exceed the configured maximum delivery count and be moved to the
DLQ.

The default maximum delivery count is commonly 10, but it is
configurable.

### Important DLQ points

-   DLQ is not a separate namespace or normal queue that you need to
    create.
-   Each queue and topic subscription has its own DLQ.
-   Messages remain there until explicitly handled or removed, subject
    to retention and entity behavior.
-   Inspect the dead-letter reason and description before deciding
    whether to repair and resubmit a message.

------------------------------------------------------------------------

## 17. Cross-Entity Transactions

**Definition:** A cross-entity transaction allows supported Service Bus
operations across multiple entities in the same Service Bus namespace to
participate in one atomic transaction.

Atomic means all participating operations commit together, or the
transaction is rolled back.

### Example

A message is received from `OrderQueue`. The application needs to:

1.  Complete the incoming message from `OrderQueue`.
2.  Send a message to `PaymentQueue`.
3.  Send another message to `InventoryQueue`.

Without an atomic transaction, partial success can happen:

-   Payment message sent successfully.
-   Inventory send fails.
-   Original order message is not completed.
-   Order message is redelivered.
-   Payment message might be sent again during retry.

This can create duplicate downstream messages.

### Enable cross-entity transactions

``` csharp
var client = new ServiceBusClient(
    connectionString,
    new ServiceBusClientOptions
    {
        EnableCrossEntityTransactions = true
    });
```

### Example using TransactionScope

``` csharp
using System.Transactions;
using Azure.Messaging.ServiceBus;

await using var client = new ServiceBusClient(
    connectionString,
    new ServiceBusClientOptions
    {
        EnableCrossEntityTransactions = true
    });

await using var receiver = client.CreateReceiver("OrderQueue");
await using var paymentSender = client.CreateSender("PaymentQueue");
await using var inventorySender = client.CreateSender("InventoryQueue");

ServiceBusReceivedMessage? incoming =
    await receiver.ReceiveMessageAsync();

if (incoming is not null)
{
    using var transaction = new TransactionScope(
        TransactionScopeAsyncFlowOption.Enabled);

    var paymentMessage = new ServiceBusMessage(
        $"Process payment for {incoming.MessageId}");

    var inventoryMessage = new ServiceBusMessage(
        $"Reserve inventory for {incoming.MessageId}");

    await paymentSender.SendMessageAsync(paymentMessage);
    await inventorySender.SendMessageAsync(inventoryMessage);

    await receiver.CompleteMessageAsync(incoming);

    transaction.Complete();
}
```

`transaction.Complete()` indicates that the transaction scope should
commit. The transaction is completed when the scope is disposed.

This is an illustrative pattern. Ensure the SDK version, namespace
configuration, entity setup, and transaction support meet the current
Azure Service Bus requirements.

### Hinglish explanation

Maan lo OrderQueue se order message receive hua. Ab hume PaymentQueue
aur InventoryQueue mein messages bhejne hain aur original order message
complete karna hai.

Hum chahte hain ki teeno operations ek transaction ka part hon:

-   Teeno successful: commit.
-   Kisi operation mein failure: rollback.

Isse Service Bus ke supported operations mein partial commit avoid hota
hai.

### Important limitations

-   Participating Service Bus entities must be in the same namespace.
-   Only supported Service Bus operations participate.
-   A SQL database update, external payment gateway call, or another
    service's business operation does not automatically become part of
    this transaction.
-   A successful send means Service Bus accepted the message; it does
    not mean the receiving service has processed it.

------------------------------------------------------------------------

## 18. Saga Pattern

**Definition:** The Saga pattern is a distributed transaction pattern
used to manage a business workflow across multiple services. Each
service performs its own local transaction. If a later step fails,
compensating actions are executed to reverse or offset earlier business
actions.

### Example: E-commerce order

``` text
Create Order
    |
    v
Charge Payment
    |
    v
Reserve Inventory
    |
    +---- Success ----> Confirm Order
    |
    +---- Failure ----> Refund Payment
                         |
                         v
                      Cancel Order
```

### Hinglish explanation

Maan lo:

1.  Order create hua.
2.  Payment successfully deduct ho gaya.
3.  Inventory reserve nahi ho paaya.

Ab payment ko reverse/refund karna padega aur order cancel karna padega.
Ye compensation hai.

### Saga vs Cross-Entity Transaction

  -----------------------------------------------------------------------
  Cross-Entity Transaction            Saga Pattern
  ----------------------------------- -----------------------------------
  Atomic transaction for supported    Coordinates a business workflow
  Service Bus operations              across services

  Limited to participating operations Can span databases, services, and
  in one Service Bus namespace        external systems

  Commit or rollback                  Uses local transactions and
                                      compensating actions

  Does not automatically reverse      Designed to handle business-level
  external business actions           recovery
  -----------------------------------------------------------------------

### Saga implementation styles

-   **Choreography:** Services react to events and publish their own
    events. There is no central coordinator.
-   **Orchestration:** A central orchestrator tells each service which
    action to perform and decides what to do next.

------------------------------------------------------------------------

## 19. Important Reliability Concepts

### 19.1 At-least-once delivery

In PeekLock mode, if a message is not completed, it can be delivered
again after abandonment or lock expiration. Therefore, a consumer may
process the same message more than once.

Hinglish: Same order ka message dobara aa sakta hai. Isliye consumer ko
duplicate processing safely handle karni chahiye.

### 19.2 Idempotency

**Definition:** An operation is idempotent when executing it multiple
times has the same business effect as executing it once.

Example: If `ORDER-101` payment has already been processed, receiving
the same event again should not charge the customer again.

Possible approach:

-   Use a stable business identifier or event ID.
-   Store processed message IDs or business operation IDs.
-   Check whether the operation has already been completed before
    applying it again.
-   Enforce uniqueness in the database where appropriate.

### 19.3 Lock expiration

A PeekLock message has a lock duration. If processing takes longer than
the lock duration, the lock may expire and the message may be delivered
again.

Use lock renewal when appropriate, and configure processor auto-renewal
for longer-running processing.

### 19.4 Message expiration / Time to Live (TTL)

TTL determines how long a message can remain available before it
expires.

``` csharp
var message = new ServiceBusMessage("Temporary task")
{
    TimeToLive = TimeSpan.FromMinutes(30)
};
```

### 19.5 Duplicate detection

Azure Service Bus supports duplicate detection on supported entities. It
uses message IDs within a configured history window to identify
duplicate sends.

This helps reduce duplicate message acceptance, but it does not replace
idempotent consumer logic.

### 19.6 Message ordering

Service Bus sessions can be used when related messages need ordered
processing within a session. Ordering and concurrency should be designed
deliberately; ordinary queues do not automatically guarantee
business-level ordering across all consumers.

------------------------------------------------------------------------

## 20. End-to-End E-commerce Example

Consider these microservices:

-   Order Service
-   Payment Service
-   Inventory Service
-   Notification Service

### Architecture using a topic

``` text
                  Customer places order
                           |
                           v
                     Order Service
                           |
                           | Publish OrderCreated
                           v
                       OrderTopic
                      /    |     \
                     /     |      \
                    v      v       v
              Payment   Inventory  Notification
              Sub.      Sub.       Sub.
                |         |          |
                v         v          v
            Payment    Inventory   Email/SMS
            Service    Service     Service
```

### Step-by-step workflow

1.  Customer places an order.
2.  Order Service saves the order in its database.
3.  Order Service publishes an `OrderCreated` event to `OrderTopic`.
4.  Payment Subscription receives a copy and Payment Service processes
    payment.
5.  Inventory Subscription receives a copy and Inventory Service
    reserves stock.
6.  Notification Subscription receives a copy and Notification Service
    sends an email.
7.  Each consumer settles its own message after processing.

### Example event payload

``` json
{
  "eventId": "EVT-1001",
  "orderId": "ORDER-101",
  "customerId": "CUSTOMER-10",
  "amount": 15000,
  "region": "India"
}
```

### Example application properties

``` csharp
message.ApplicationProperties["EventType"] = "OrderCreated";
message.ApplicationProperties["Region"] = "India";
message.ApplicationProperties["Amount"] = 15000;
```

A subscription can use these properties to decide which messages it
should receive.

### What if Payment fails?

-   The Payment Service can retry transient failures.
-   Invalid or repeatedly failing messages can be moved to the DLQ.
-   The service should avoid charging twice if the same message is
    delivered again.
-   The order workflow may use a Saga to coordinate compensation if a
    later business step fails.

------------------------------------------------------------------------

## 21. Interview Questions and Quick Revision

### Q1. What is Azure Service Bus?

Azure Service Bus is a fully managed message broker that enables
reliable asynchronous communication between applications and services
using queues, topics, and subscriptions.

### Q2. What is the difference between a queue and a topic?

A queue is generally used for point-to-point work distribution. A topic
is used for publish/subscribe messaging, where multiple subscriptions
can receive copies of a message.

### Q3. What is a subscription?

A subscription is a virtual queue associated with a topic. It stores
messages that match its subscription rules.

### Q4. What is PeekLock?

PeekLock locks a message temporarily when it is received. The consumer
must settle the message after processing. If the message is not
completed and its lock expires, it can be delivered again.

### Q5. What is ReceiveAndDelete?

ReceiveAndDelete removes the message as soon as it is delivered to the
consumer. There is no settlement step, but a failure during processing
can result in message loss.

### Q6. What is message settlement?

Settlement tells Service Bus what to do with a received message. Common
operations are Complete, Abandon, DeadLetter, and Defer.

### Q7. What is a Dead-Letter Queue?

A DLQ is a special subqueue that stores messages that cannot or should
not be processed normally. Developers can inspect and handle these
messages separately.

### Q8. What is the difference between ServiceBusReceiver and ServiceBusProcessor?

Receiver gives manual control over receiving messages. Processor
automatically receives messages and invokes registered callbacks.

### Q9. What is a SQL filter?

A SQL filter uses SQL-like expressions to evaluate message properties,
for example `Region = 'India' AND Amount > 10000`.

### Q10. What is a Correlation filter?

A Correlation filter matches exact values of selected message
properties, such as `Subject` or `CorrelationId`.

### Q11. Can a Service Bus filter inspect JSON body fields?

No. Subscription filters evaluate message system and application
properties, not arbitrary JSON fields inside the body. Copy filterable
values into application properties.

### Q12. What happens if a message is not completed in PeekLock mode?

The lock eventually expires, making the message available for
redelivery. Repeated unsuccessful deliveries can eventually lead to
dead-lettering when the maximum delivery count is exceeded.

### Q13. What is a cross-entity transaction?

It allows supported messaging operations across multiple Service Bus
entities in the same namespace to commit or roll back atomically.

### Q14. What is the Saga pattern?

Saga coordinates a distributed business workflow using local
transactions and compensating actions when a later step fails.

### Q15. Does Service Bus guarantee exactly-once business processing?

No. A message can be delivered more than once. Consumers should be
idempotent and handle duplicates safely.

### Q16. What is the purpose of CorrelationId?

It helps associate messages that belong to the same business operation
or workflow, making tracing and request/reply scenarios easier.

### Q17. What is the purpose of MessageId?

It identifies a message. It can be used for duplicate detection and
application-level deduplication.

### Q18. Does a successful send mean the consumer processed the message?

No. It means Service Bus accepted the message. The consumer may process
it later.

### Q19. When should we use a topic?

Use a topic when one event needs to be independently consumed by
multiple subscribers, such as an order-created event consumed by
payment, inventory, and notification services.

### Q20. Why is idempotency important?

Because a message can be delivered more than once. Idempotency prevents
duplicate deliveries from causing duplicate business effects, such as
charging a customer twice.

------------------------------------------------------------------------

## Quick Revision Cheat Sheet

  -----------------------------------------------------------------------
  Concept                             Remember
  ----------------------------------- -----------------------------------
  Namespace                           Container for queues and topics

  Queue                               Work distribution / competing
                                      consumers

  Topic                               Publish/subscribe

  Subscription                        Topic's virtual queue

  Producer                            Sends messages

  Consumer                            Processes messages

  Sender                              Sends through .NET SDK

  Receiver                            Manually receives messages

  Processor                           Automatically receives and invokes
                                      handlers

  Complete                            Successfully processed; remove
                                      message

  Abandon                             Release lock for redelivery

  DeadLetter                          Move message to DLQ

  Defer                               Hide from normal receive; retrieve
                                      by sequence number

  PeekLock                            Lock first, settle after processing

  ReceiveAndDelete                    Delete on delivery

  SQL Filter                          Flexible conditions on message
                                      properties

  Correlation Filter                  Exact property matching

  True Filter                         Match every message

  False Filter                        Match no messages

  DLQ                                 Store messages needing separate
                                      investigation

  Cross-Entity Transaction            Atomic supported Service Bus
                                      operations in one namespace

  Saga                                Distributed business workflow with
                                      compensations

  Idempotency                         Repeated processing has the same
                                      business effect as one execution
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Final Practical Advice

1.  Prefer PeekLock for important business messages.
2.  Complete a message only after the business operation succeeds.
3.  Design consumers to handle duplicate deliveries.
4.  Use DLQ for invalid or repeatedly failing messages and monitor it.
5.  Use queues for work distribution and topics for event broadcasting.
6.  Use application properties when subscription filters need to inspect
    message metadata.
7.  Use Correlation filters for exact matching and SQL filters for more
    complex conditions.
8.  Use a Saga when a workflow spans multiple services or external
    systems and needs compensating actions.
9.  Never commit Service Bus connection strings or SAS keys to source
    control.
10. For production applications, prefer secure authentication,
    configuration management, logging, monitoring, retries, and graceful
    shutdown.

> **Note:** Azure SDK APIs and Service Bus capabilities can evolve.
> Check current Microsoft documentation when implementing production
> workloads.
