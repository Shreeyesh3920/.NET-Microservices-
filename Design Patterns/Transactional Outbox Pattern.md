
# Transactional Outbox Pattern

## 1. What is the Transactional Outbox Pattern?

**Simple definition (English):**

The Transactional Outbox Pattern ensures that a database change and its related message are saved together in a single database transaction. A background worker then publishes that message to a message broker such as RabbitMQ.

A background worker later reads the Outbox table and publishes those messages to a message broker such as RabbitMQ.

**Hinglish:**

Maan le Order Service order create karti hai aur uske baad RabbitMQ mein `OrderCreated` event bhejna hai.

Problem ye hai ki DB update successful ho sakta hai, lekin RabbitMQ publish fail ho sakta hai.

Transactional Outbox mein hum order ka data aur outgoing message dono ek hi DB transaction mein save karte hain. Baad mein Background Worker Outbox se message RabbitMQ mein publish karta hai.

**One-line purpose:** DB update aur message publish ke beech mein message lose hone ka risk kam karna.

---

## 2. Why do we need it?

Without Outbox, two common problems can happen:

| Scenario | What can go wrong? |
|---|---|
| Save DB first, then publish message | DB save succeeds, but broker is unavailable. The business data is saved, but the event is not published. |
| Publish message first, then save DB | Message is published, but DB transaction fails. Other services may act on data that was never committed. |

**Hinglish:**

Dono operations alag-alag karoge toh ek successful aur doosra failed ho sakta hai. Isse system inconsistent ho sakta hai.

Outbox dono ko ek local DB transaction mein save karta hai.

---

## 3. What tables do we need?

Example: Order Service.

### Orders table

| OrderId | CustomerId | Amount | Status |
|---|---:|---:|---|
| O101 | 10 | 1500 | PENDING |

### Outbox table

| Id | MessageId | AggregateId | EventType | Payload | Status |
|---:|---|---|---|---|---|
| 1 | M101 | O101 | OrderCreated | Order details | PENDING |

Typical Outbox columns:

| Column | Purpose |
|---|---|
| Id | Primary key of the Outbox row |
| MessageId | Unique message identifier |
| AggregateId | Business entity ID, e.g. OrderId |
| EventType | Event name, e.g. OrderCreated |
| Payload | Message data, commonly stored as JSON |
| Status | PENDING / PUBLISHED / FAILED, depending on design |
| CreatedAt | When the Outbox record was created |
| PublishedAt | When it was successfully published |
| RetryCount | Number of publish attempts |
| Error | Last publishing error, if needed |

The exact columns and status model can vary by application.

---

## 4. What steps do we follow?

### Step 1: Receive the request

UI calls Order Service:

```http
POST /api/orders
```

### Step 2: Start one DB transaction

Order Service performs these two inserts in the **same local database transaction**:

**Orders**

| OrderId | Status |
|---|---|
| O101 | PENDING |

**Outbox**

| MessageId | EventType | Status |
|---|---|---|
| M101 | OrderCreated | PENDING |

If either insert fails, the transaction rolls back. So we do not end up with an order saved but its Outbox message missing, or an Outbox message saved without the order.

### Step 3: Commit the transaction

Both records are committed together.

The API can now return a successful response to the UI. The event may not have been published yet; the Outbox worker handles that asynchronously.

### Step 4: Background Worker reads the Outbox

A Background Worker / hosted service periodically reads pending Outbox records.

For example:

```text
SELECT pending Outbox messages
```

It takes M101 and prepares the `OrderCreated` message.

### Step 5: Publish to RabbitMQ

The worker publishes M101 to RabbitMQ.

Example message:

```json
{
  "messageId": "M101",
  "eventType": "OrderCreated",
  "orderId": "O101",
  "customerId": 10,
  "amount": 1500
}
```

### Step 6: Wait for Publisher Confirm

The worker waits for RabbitMQ's publisher confirmation.

- If RabbitMQ confirms the publish, mark the Outbox record as `PUBLISHED`.
- If publishing fails or confirmation is not received, leave it pending or schedule another attempt according to the retry policy.

**Important:** Publisher Confirm means RabbitMQ accepted the publication. It does not mean the consumer has processed the message.

### Step 7: Consumer processes the message

The receiving service consumes `OrderCreated`, performs its own local DB transaction, and ACKs the RabbitMQ delivery after that transaction commits.

The receiving service should use an Inbox / idempotency mechanism because duplicate messages are possible.

---

## 5. What happens if something fails?

| Scenario | What happens? |
|---|---|
| Order DB transaction fails | Order and Outbox inserts both roll back. |
| Order DB transaction succeeds, RabbitMQ is down | Outbox row remains pending. Worker retries later. |
| Publish succeeds, publisher confirm received | Mark Outbox row PUBLISHED. |
| Publish fails | Keep it pending / retry according to policy. |
| RabbitMQ accepted message, but worker crashes before marking PUBLISHED | Worker may publish the same message again after restart. |
| Consumer receives the same message twice | Consumer Inbox / idempotency check prevents repeating the business operation. |

### The most important failure scenario: Duplicate publishing

Suppose:

1. Worker publishes M101 to RabbitMQ.
2. RabbitMQ accepts it and sends Publisher Confirm.
3. Worker crashes before updating Outbox status to `PUBLISHED`.
4. After restart, M101 still looks `PENDING`.
5. Worker publishes M101 again.

Now RabbitMQ may deliver the same logical message twice.

**Solution:** Use a unique MessageId and an idempotent consumer / Inbox table.

Transactional Outbox helps prevent lost messages, but it does **not** guarantee exactly-once delivery.

---

## 6. Outbox vs Inbox

| Transactional Outbox | Inbox / Idempotent Consumer |
|---|---|
| Handles outgoing messages. | Handles incoming messages. |
| Stores messages before publishing. | Stores processed message IDs. |
| Helps avoid losing an event after a DB commit. | Helps avoid processing a duplicate message twice. |
| Used by a message producer. | Used by a message consumer. |

**Remember:**

- Outbox = What do I need to publish?
- Inbox = Have I already processed this message?

---

## 7. Important implementation points

1. **Same database transaction:** Business data and Outbox record must be committed atomically in the same local DB.
2. **Publisher confirms:** Mark a message published only after receiving broker confirmation.
3. **At-least-once publishing:** Design consumers to safely handle duplicates.
4. **Unique MessageId:** Use a stable unique ID for each logical message.
5. **Retry:** Retry transient broker/network failures with a controlled strategy and delay.
6. **Multiple workers:** If multiple workers publish from the same Outbox, use safe claiming/locking so they do not unnecessarily process the same row concurrently.
7. **Ordering:** If event order matters for one aggregate, preserve the required order (for example, using aggregate sequence numbers and ordered processing).
8. **Cleanup:** Archive or delete old published rows according to retention and audit requirements.
9. **Monitoring:** Monitor pending message count, oldest pending age, publish failures, and retry counts.
10. **Payload:** Store enough event data for the consumer. Avoid depending on a later read of mutable producer data unless that is an intentional contract.

---

# 8. Scenario-Based Interview Questions

These questions focus on practical situations rather than asking for definitions.

### Q1. Your Order Service saves an order successfully, but RabbitMQ is down. What will happen?

**Answer:**

The Order and Outbox records are already committed in the same DB transaction. The Outbox row remains pending. The Background Worker retries publishing when RabbitMQ becomes available. The order event is not lost just because RabbitMQ was temporarily unavailable.

### Q2. RabbitMQ accepted the message, but your Background Worker crashed before updating the Outbox row to PUBLISHED. What happens after restart?

**Answer:**

The Outbox row may still appear pending, so the worker can publish it again. This creates a duplicate message. The consumer must use the MessageId and Inbox / idempotency check to avoid repeating the business operation.

### Q3. How do you prevent duplicate processing when the same Outbox message is published twice?

**Answer:**

Give every logical message a unique MessageId. The consumer checks its Inbox table in the same local transaction as the business operation. If the MessageId already exists, skip the operation and ACK the duplicate.

### Q4. Should you mark an Outbox row as PUBLISHED before sending it to RabbitMQ?

**Answer:**

No. If the worker marks it PUBLISHED first and then crashes before publishing, the message can be lost. Publish first, wait for Publisher Confirm, and then mark it PUBLISHED. The possible duplicate window is handled by idempotent consumers.

### Q5. RabbitMQ publish call returned successfully. Is that enough to mark the Outbox row PUBLISHED?

**Answer:**

Use RabbitMQ Publisher Confirms. A successful client call alone is not the same as a broker confirmation. Mark the row PUBLISHED after the broker confirms acceptance.

### Q6. Does Publisher Confirm mean the consumer has processed the message?

**Answer:**

No. Publisher Confirm only confirms that RabbitMQ accepted the publication. Consumer processing is a separate step and is acknowledged by the consumer.

### Q7. What happens if the Outbox Background Worker is stopped for 30 minutes?

**Answer:**

Business requests can still commit their data and Outbox records, assuming the database is healthy. Pending messages accumulate. When the worker restarts, it processes the pending records. Monitor the backlog and oldest pending message age.

### Q8. What if the Background Worker keeps failing to publish one message? Can it block all later messages?

**Answer:**

It depends on the ordering requirements and worker design. Use controlled retries, backoff, error tracking, and an operational recovery policy. If strict per-aggregate ordering is required, do not simply skip an earlier message and publish later events for that same aggregate out of order.

### Q9. Two Background Worker instances read the same pending Outbox row. What can happen?

**Answer:**

Both may publish the same message. Use a safe claiming strategy, row locking, leases, or an atomic status update so workers coordinate which rows they own. Consumers should still be idempotent because duplicates can happen for other reasons too.

### Q10. Your service updates the Order table and then tries to insert into Outbox, but the Outbox insert fails. What should happen?

**Answer:**

Both operations must be inside the same local DB transaction. If the Outbox insert fails, roll back the transaction so the Order update is not committed without its corresponding event.

### Q11. Can we use a separate database for the Outbox table?

**Answer:**

The standard Transactional Outbox approach stores the Outbox in the same database transaction boundary as the business data. If it is in a separate database without a shared atomic transaction, the original consistency problem returns.

### Q12. Does Transactional Outbox guarantee exactly-once delivery?

**Answer:**

No. It generally supports reliable at-least-once publishing. Duplicate publishing is possible, so consumers need idempotency.

### Q13. How do you handle event ordering if an order is updated several times?

**Answer:**

Use an aggregate identifier and sequence/version number, and publish/process events in the required order for that aggregate. The design may use partitioning, ordered queues, or per-aggregate sequencing depending on the broker and architecture.

### Q14. Can we delete an Outbox row immediately after publishing?

**Answer:**

It is possible, but usually keep published records for a suitable retention period or archive them. This helps auditing and troubleshooting. Cleanup should not delete pending or unconfirmed messages.

### Q15. What if the consumer's database transaction succeeds but the consumer crashes before ACKing RabbitMQ?

**Answer:**

RabbitMQ may redeliver the message because it did not receive the ACK. The consumer's Inbox record shows that the message was already processed, so it skips repeating the business operation and ACKs the redelivery.

### Q16. Is Outbox enough to make the entire message workflow reliable?

**Answer:**

No. Outbox protects the producer's DB-to-broker publishing boundary. You also need durable broker configuration, publisher confirms, correct consumer ACK handling, idempotent consumers / Inbox, retry policies, monitoring, and recovery procedures.

### Q17. Your Outbox table has thousands of pending messages. What would you investigate?

**Answer:**

Check whether the worker is running, RabbitMQ availability, connection errors, publisher confirms, poison messages, retry behaviour, database query performance, worker concurrency, and whether messages are being claimed correctly. Alert on backlog size and message age.

### Q18. Can the Outbox pattern be used without RabbitMQ?

**Answer:**

Yes. The pattern is not tied to RabbitMQ. The Background Worker can publish to another broker or messaging system, such as Kafka or Azure Service Bus.

---

## 9. Quick Revision

| Question | Remember |
|---|---|
| What problem does Outbox solve? | DB update succeeds but message publishing fails. |
| Where is Outbox stored? | In the same database as the business data. |
| When is Outbox inserted? | In the same local DB transaction as the business change. |
| Who publishes Outbox messages? | Background Worker / publisher process. |
| When mark PUBLISHED? | After Publisher Confirm. |
| Can duplicates happen? | Yes. |
| How handle duplicates? | Unique MessageId + Inbox / idempotent consumer. |
| Does Publisher Confirm mean consumer processed it? | No. |
| Does Outbox guarantee exactly once? | No; design for at-least-once delivery. |

## One practical interview answer

**Question:** How would you make sure that when an order is saved, the `OrderCreated` event is not lost if RabbitMQ is unavailable?

**Answer:**

I would implement the Transactional Outbox Pattern. In the Order Service, I would save the Order record and an `OrderCreated` message in the Outbox table within the same database transaction. A Background Worker would read pending Outbox records and publish them to RabbitMQ using Publisher Confirms. After confirmation, it would mark the record as published. Since duplicate publishing is possible if the worker crashes after confirmation, the consumer would use a unique MessageId and Inbox / idempotency logic to prevent duplicate processing.
