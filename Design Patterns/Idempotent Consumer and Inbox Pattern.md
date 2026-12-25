# Idempotency, Idempotent Consumer and Inbox Pattern

## 1. What is Idempotency?

**Definition:** Idempotency means that performing the same operation multiple times has the same final effect as performing it once.

**Simple example:**

Suppose an API request sets an order's status to `CONFIRMED`.

- First request: status changes to `CONFIRMED`.
- Second identical request: status remains `CONFIRMED`.

The final result is the same, even though the request was sent twice.

**Important:** Idempotency does not mean the operation runs only once. It means repeated executions do not create an unintended additional effect.

## 2. What is an Idempotent Consumer?

**Definition:** An Idempotent Consumer is a message consumer designed to safely process the same message more than once without repeating its business effect.

Message brokers such as RabbitMQ can deliver a message again. For example, a consumer may process a message and update its database, but crash before sending the acknowledgement. RabbitMQ may then redeliver that message.

Without duplicate protection, the consumer might apply the same business change twice.

### Example: Inventory Service

Suppose RabbitMQ delivers this message:

```json
{
  "messageId": "M101",
  "orderId": "O101",
  "productId": "P1",
  "quantity": 2,
  "eventType": "ReserveStock"
}
```

The Inventory Service receives it and reserves 2 units.

If the same message is delivered again, the service must not reserve another 2 units.

It should recognise that `M101` has already been processed and avoid repeating the stock update.

## 3. What is the Inbox Pattern?

**Definition:** The Inbox Pattern is a message-processing reliability pattern in which a consumer stores the IDs of incoming messages in its own database. It uses those IDs to detect duplicate deliveries and prevent the same message from applying its business effect more than once.

In simple terms:

- **Inbox** stores incoming messages that the service has processed (or is tracking for processing).
- **Outbox** stores outgoing messages that the service needs to publish.

### Example: Inventory Service

The Inventory Service has these tables:

**Products**

| ProductId | AvailableStock |
|---|---:|
| P1 | 50 |

**InboxMessages**

| MessageId | ProcessedAt |
|---|---|
| M101 | 2026-12-26 02:00 |

The Inbox table should have a unique constraint on `MessageId`.

### Processing flow

Assume the Inventory Service receives message `M101` to reserve 2 units.

1. The consumer starts a database transaction.
2. It checks whether `M101` already exists in `InboxMessages`.
3. If it exists, the message was already processed. Do not apply the stock update again.
4. If it does not exist:
   - Insert `M101` into `InboxMessages`.
   - Reduce available stock from 50 to 48.
   - Save the reservation record, if the application uses one.
5. Commit the database transaction.
6. Acknowledge the RabbitMQ message.

The Inbox insert and the business database changes must happen in the **same local database transaction**.

### What happens if the same message arrives again?

RabbitMQ redelivers `M101`.

- The consumer checks `InboxMessages`.
- `M101` already exists.
- The consumer skips the business operation.
- It acknowledges the duplicate message.

Stock stays at **48**, not 46.

## 4. Why must Inbox and business changes use the same transaction?

Consider this unsafe sequence:

1. Insert `M101` into Inbox.
2. Commit the Inbox insert.
3. Application crashes before updating stock.

When RabbitMQ redelivers `M101`, the consumer sees it in Inbox and skips it. But stock was never reserved.

The reverse order is also unsafe:

1. Update stock from 50 to 48.
2. Commit the stock update.
3. Application crashes before inserting `M101` into Inbox.

When RabbitMQ redelivers `M101`, the consumer may reserve another 2 units.

**Correct approach:** Insert the Inbox record and perform the business update in one database transaction. Either both commit, or neither commits.

## 5. Inbox vs Outbox

| Inbox Pattern | Outbox Pattern |
|---|---|
| Handles incoming messages | Handles outgoing messages |
| Records processed message IDs | Stores messages waiting to be published |
| Helps detect duplicate deliveries | Helps prevent losing events after a DB commit |
| Used by the consumer | Used by the producer/publishing side |

A service can use both patterns.

**Example:**

When Inventory Service receives `ReserveStock`:
- It records the incoming message in its Inbox.
- It updates its inventory in the same transaction.
- It stores `StockReserved` in its Outbox in that same transaction.
- A background worker later publishes `StockReserved` to RabbitMQ.

## 6. Important points

- RabbitMQ message delivery is not an exactly-once processing guarantee.
- A message can be delivered more than once, so consumers should be idempotent.
- Use a stable, unique `MessageId` to identify each message.
- Add a unique database constraint on the Inbox `MessageId` to protect against concurrent duplicate deliveries.
- Commit the Inbox record and business changes together.
- Acknowledge the RabbitMQ message only after the database transaction commits.
- Keep Inbox records long enough to cover the period in which duplicate messages may be redelivered or replayed.
- Idempotency can also be implemented through business rules or unique business keys; an Inbox table is one common technique, not the only technique.


## 7. Interview-ready summary

**What is Idempotency?**

Idempotency means repeated execution of the same operation produces the same final effect as executing it once.

**What is an Idempotent Consumer?**

An Idempotent Consumer can receive the same message multiple times without applying its business operation more than once.

**What is the Inbox Pattern?**

The Inbox Pattern stores incoming message IDs in the consumer's database to identify duplicate messages and prevent repeated processing. The Inbox record and business changes are committed in one local database transaction.

**Why do we need Inbox if RabbitMQ has acknowledgements?**

Acknowledgements help RabbitMQ know whether a message can be removed from the queue. But a consumer can commit its database changes and crash before sending the acknowledgement. RabbitMQ may redeliver the message. The Inbox Pattern helps the consumer recognise that duplicate and avoid repeating the business operation.
