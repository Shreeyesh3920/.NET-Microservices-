# Saga Pattern – Orchestration with Order and Inventory Services

> Practical notes for a two-service Saga using .NET-style background workers, RabbitMQ, Transactional Outbox, Inbox/Idempotent Consumers, and an Orchestrator.

## 1. Components

We have **two business services** and **one Saga Orchestrator**.

| Component | Own database? | Main responsibility |
|---|---:|---|
| Order Service | Yes – Order DB | Create, confirm, or cancel an order |
| Inventory Service | Yes – Inventory DB | Reserve or release stock |
| Saga Orchestrator | Yes – Saga DB | Coordinate the workflow and decide the next command |
| RabbitMQ | Broker, not a service DB | Deliver commands and events between components |

Each service and the Orchestrator has:
- A RabbitMQ consumer for messages addressed to it.
- An Outbox table for outgoing messages.
- An Inbox table for deduplicating incoming messages.
- A background worker that publishes pending Outbox messages.

The API and background worker can run in the same application/deployment. They are separate responsibilities, not necessarily separate deployments.

## 2. Database tables

### 2.1 Order DB

**Orders**

| OrderId | ProductId | Quantity | Status |
|---|---:|---:|---|
| O1 | P1 | 2 | PENDING |

**OrderInbox**

Stores commands/events received by Order Service.

| MessageId | MessageType | ProcessedAt |
|---|---|---|
| (empty initially) | | |

**OrderOutbox**

Stores events produced by Order Service.

| MessageId | MessageType | Payload summary | Status |
|---|---|---|---|
| | | | |

### 2.2 Inventory DB

**Products**

| ProductId | AvailableStock |
|---|---:|
| P1 | 50 |

**InventoryReservations**

| ReservationId | OrderId | ProductId | Quantity | Status |
|---|---|---|---:|---|
| | | | | |

**InventoryInbox**

| MessageId | MessageType | ProcessedAt |
|---|---|---|
| | | |

**InventoryOutbox**

| MessageId | MessageType | Payload summary | Status |
|---|---|---|---|
| | | | |

### 2.3 Saga Orchestrator DB

**SagaTransactions**

| SagaId | OrderId | CurrentStep | Status |
|---|---|---|---|
| | | | |

**SagaInbox**

| MessageId | MessageType | ProcessedAt |
|---|---|---|
| | | |

**SagaOutbox**

| MessageId | MessageType | Payload summary | Status |
|---|---|---|---|

> `SagaOutbox` stores commands/events the Orchestrator needs to publish. `SagaTransactions` stores the workflow's current state. They are different tables.

## 3. Message naming used in this example

| Message | Type | Meaning |
|---|---|---|
| `OrderCreated` | Event | Order Service created an order |
| `ReserveStock` | Command | Orchestrator asks Inventory to reserve stock |
| `StockReserved` | Event | Inventory successfully reserved stock |
| `StockReservationFailed` | Event | Inventory could not reserve stock for a business reason |
| `ConfirmOrder` | Command | Orchestrator asks Order Service to confirm the order |
| `OrderConfirmed` | Event | Order Service confirmed the order |
| `OrderConfirmationFailed` | Event | Order Service could not confirm the order for a business reason |
| `ReleaseStock` | Command | Orchestrator asks Inventory to release a reservation |
| `StockReleased` | Event | Inventory released the reservation |
| `CancelOrder` | Command | Orchestrator asks Order Service to cancel the order |
| `OrderCancelled` | Event | Order Service cancelled the order |

Every message should carry identifiers such as `MessageId`, `SagaId`, and `OrderId`. Include `CorrelationId`/`CausationId` where useful.

---

# 4. Happy Flow – Order and Inventory both succeed

## Step 1: UI → Order Service

The user clicks **Create Order**.

Order Service receives:

```http
POST /api/orders
```

```json
{
  "productId": "P1",
  "quantity": 2
}
```

Order Service performs one local DB transaction:

1. Insert the order with `PENDING` status.
2. Insert `OrderCreated` into OrderOutbox.
3. Commit the transaction.

**Orders**

| OrderId | ProductId | Quantity | Status |
|---|---|---:|---|
| O1 | P1 | 2 | PENDING |

**OrderOutbox**

| MessageId | MessageType | Status |
|---|---|---|
| M1 | OrderCreated | PENDING |

After the DB commit, the API can return `201 Created` with `OrderId = O1` and status `PENDING`.

## Step 2: Order Background Worker → RabbitMQ

The Order background worker:
1. Reads pending M1 from OrderOutbox.
2. Publishes `OrderCreated` to RabbitMQ.
3. Waits for publisher confirmation.
4. Marks M1 as `PUBLISHED`.

**OrderOutbox**

| MessageId | MessageType | Status |
|---|---|---|
| M1 | OrderCreated | PUBLISHED |

RabbitMQ routes the event to the Orchestrator's queue.

## Step 3: Orchestrator receives OrderCreated

The Orchestrator consumer receives M1.

In one Saga DB transaction:
1. Check whether M1 already exists in SagaInbox.
2. Insert M1 into SagaInbox.
3. Create Saga S1 in SagaTransactions.
4. Insert `ReserveStock` command M2 into SagaOutbox.
5. Commit, then ACK the RabbitMQ delivery.

**SagaInbox**

| MessageId | MessageType |
|---|---|
| M1 | OrderCreated |

**SagaTransactions**

| SagaId | OrderId | CurrentStep | Status |
|---|---|---|---|
| S1 | O1 | RESERVE_STOCK | RUNNING |

**SagaOutbox**

| MessageId | MessageType | Payload summary | Status |
|---|---|---|---|
| M2 | ReserveStock | Saga S1, Order O1, Product P1, Qty 2 | PENDING |

## Step 4: Orchestrator Background Worker → RabbitMQ → Inventory

The Orchestrator worker publishes M2 (`ReserveStock`) to RabbitMQ and, after publisher confirmation, marks M2 `PUBLISHED`.

Inventory Service consumes M2.

In one Inventory DB transaction:
1. Check InventoryInbox for M2.
2. Insert M2 into InventoryInbox.
3. Check available stock and reserve 2 units.
4. Insert a reservation record.
5. Insert `StockReserved` event M3 into InventoryOutbox.
6. Commit, then ACK the RabbitMQ delivery.

**InventoryInbox**

| MessageId | MessageType |
|---|---|
| M2 | ReserveStock |

**Products**

| ProductId | AvailableStock |
|---|---:|
| P1 | 48 |

**InventoryReservations**

| ReservationId | OrderId | ProductId | Quantity | Status |
|---|---|---|---:|---|
| R1 | O1 | P1 | 2 | RESERVED |

**InventoryOutbox**

| MessageId | MessageType | Payload summary | Status |
|---|---|---|---|
| M3 | StockReserved | Saga S1, Order O1, Reservation R1 | PENDING |

## Step 5: Inventory Background Worker → RabbitMQ → Orchestrator

Inventory worker publishes M3 (`StockReserved`) and marks it `PUBLISHED` after publisher confirmation.

Orchestrator receives M3.

In one Saga DB transaction:
1. Deduplicate M3 using SagaInbox.
2. Insert M3 into SagaInbox.
3. Update Saga step to confirm the order.
4. Insert `ConfirmOrder` command M4 into SagaOutbox.
5. Commit, then ACK.

**SagaInbox**

| MessageId | MessageType |
|---|---|
| M1 | OrderCreated |
| M3 | StockReserved |

**SagaTransactions**

| SagaId | OrderId | CurrentStep | Status |
|---|---|---|---|
| S1 | O1 | CONFIRM_ORDER | RUNNING |

**SagaOutbox**

| MessageId | MessageType | Status |
|---|---|---|
| M2 | ReserveStock | PUBLISHED |
| M4 | ConfirmOrder | PENDING |

## Step 6: Orchestrator → RabbitMQ → Order Service

Orchestrator publishes M4 (`ConfirmOrder`).

Order Service consumes M4.

In one Order DB transaction:
1. Deduplicate M4 using OrderInbox.
2. Insert M4 into OrderInbox.
3. Change O1 from `PENDING` to `CONFIRMED`.
4. Insert `OrderConfirmed` event M5 into OrderOutbox.
5. Commit, then ACK.

**OrderInbox**

| MessageId | MessageType |
|---|---|
| M4 | ConfirmOrder |

**Orders**

| OrderId | Status |
|---|---|
| O1 | CONFIRMED |

**OrderOutbox**

| MessageId | MessageType | Status |
|---|---|---|
| M1 | OrderCreated | PUBLISHED |
| M5 | OrderConfirmed | PENDING |

## Step 7: OrderConfirmed → Orchestrator

Order worker publishes M5. Orchestrator consumes it.

In one Saga DB transaction:
1. Insert M5 into SagaInbox (after deduplication).
2. Update Saga S1 to `COMPLETED`.
3. Commit and ACK.

**SagaInbox**

| MessageId | MessageType |
|---|---|
| M1 | OrderCreated |
| M3 | StockReserved |
| M5 | OrderConfirmed |

**SagaTransactions**

| SagaId | OrderId | CurrentStep | Status |
|---|---|---|---|
| S1 | O1 | COMPLETED | COMPLETED |

**Happy flow finished.**

### Happy flow summary

```text
UI
  → Order Service: create PENDING order + OrderOutbox(OrderCreated)
  → RabbitMQ
  → Orchestrator: SagaInbox + SagaTransactions + SagaOutbox(ReserveStock)
  → RabbitMQ
  → Inventory: InventoryInbox + reserve stock + InventoryOutbox(StockReserved)
  → RabbitMQ
  → Orchestrator: SagaInbox + SagaOutbox(ConfirmOrder)
  → RabbitMQ
  → Order Service: OrderInbox + confirm order + OrderOutbox(OrderConfirmed)
  → RabbitMQ
  → Orchestrator: SagaInbox + SagaTransactions = COMPLETED
```

---

# 5. Unhappy Flow – Order confirmation fails after stock was reserved

For this example, stock reservation succeeds, but Order Service reports a **business failure** when asked to confirm the order. The Orchestrator must release the reserved stock and cancel the order.

This is deliberately a failure **after** inventory reservation, so we can see a real compensation.

## Step 1: The flow reaches ConfirmOrder

The following have already happened:
- Order O1 is `PENDING`.
- Inventory reserved 2 units.
- Inventory published `StockReserved` (M3).
- Orchestrator received M3 and sent `ConfirmOrder` (M4).

Current Inventory state:

**Products**

| ProductId | AvailableStock |
|---|---:|
| P1 | 48 |

**InventoryReservations**

| ReservationId | OrderId | Quantity | Status |
|---|---|---:|---|
| R1 | O1 | 2 | RESERVED |

## Step 2: Order Service cannot confirm the order

Order Service receives M4 (`ConfirmOrder`).

In one Order DB transaction:
1. Check and insert M4 in OrderInbox.
2. Record the order's business failure (the order remains unconfirmed).
3. Insert `OrderConfirmationFailed` event M6 into OrderOutbox.
4. Commit, then ACK.

**OrderInbox**

| MessageId | MessageType |
|---|---|
| M4 | ConfirmOrder |

**Orders**

| OrderId | Status |
|---|---|
| O1 | PENDING |

**OrderOutbox**

| MessageId | MessageType | Status |
|---|---|---|
| M1 | OrderCreated | PUBLISHED |
| M6 | OrderConfirmationFailed | PENDING |

Order worker publishes M6 to RabbitMQ and marks it `PUBLISHED`.

> If Order Service is merely unavailable or its DB is temporarily down, it should not invent a business-failure event. The command should be retried/recovered. `OrderConfirmationFailed` is for a known business outcome.

## Step 3: Orchestrator receives OrderConfirmationFailed

Orchestrator receives M6.

In one Saga DB transaction:
1. Deduplicate and insert M6 into SagaInbox.
2. Change Saga status to `COMPENSATING`.
3. Set current step to `RELEASE_STOCK`.
4. Insert `ReleaseStock` command M7 into SagaOutbox.
5. Commit, then ACK.

**SagaInbox**

| MessageId | MessageType |
|---|---|
| M1 | OrderCreated |
| M3 | StockReserved |
| M6 | OrderConfirmationFailed |

**SagaTransactions**

| SagaId | OrderId | CurrentStep | Status |
|---|---|---|---|
| S1 | O1 | RELEASE_STOCK | COMPENSATING |

**SagaOutbox**

| MessageId | MessageType | Status |
|---|---|---|
| M2 | ReserveStock | PUBLISHED |
| M4 | ConfirmOrder | PUBLISHED |
| M7 | ReleaseStock | PENDING |

Orchestrator worker publishes M7 to RabbitMQ.

## Step 4: Inventory receives ReleaseStock and compensates

Inventory receives M7.

In one Inventory DB transaction:
1. Deduplicate and insert M7 into InventoryInbox.
2. Find reservation R1.
3. If R1 is still `RESERVED`, restore 2 units to available stock and change R1 to `RELEASED`.
4. Insert `StockReleased` event M8 into InventoryOutbox.
5. Commit, then ACK.

**InventoryInbox**

| MessageId | MessageType |
|---|---|
| M2 | ReserveStock |
| M7 | ReleaseStock |

**Products**

| ProductId | AvailableStock |
|---|---:|
| P1 | 50 |

**InventoryReservations**

| ReservationId | OrderId | Quantity | Status |
|---|---|---:|---|
| R1 | O1 | 2 | RELEASED |

**InventoryOutbox**

| MessageId | MessageType | Status |
|---|---|---|
| M3 | StockReserved | PUBLISHED |
| M8 | StockReleased | PENDING |

Inventory worker publishes M8 to RabbitMQ and marks it `PUBLISHED`.

## Step 5: Orchestrator receives StockReleased

Orchestrator receives M8.

In one Saga DB transaction:
1. Deduplicate and insert M8 into SagaInbox.
2. Update current step to `CANCEL_ORDER`.
3. Insert `CancelOrder` command M9 into SagaOutbox.
4. Commit, then ACK.

**SagaInbox**

| MessageId | MessageType |
|---|---|
| M1 | OrderCreated |
| M3 | StockReserved |
| M6 | OrderConfirmationFailed |
| M8 | StockReleased |

**SagaTransactions**

| SagaId | OrderId | CurrentStep | Status |
|---|---|---|---|
| S1 | O1 | CANCEL_ORDER | COMPENSATING |

**SagaOutbox**

| MessageId | MessageType | Status |
|---|---|---|
| M7 | ReleaseStock | PUBLISHED |
| M9 | CancelOrder | PENDING |

Orchestrator worker publishes M9.

## Step 6: Order Service receives CancelOrder

Order Service receives M9.

In one Order DB transaction:
1. Deduplicate and insert M9 into OrderInbox.
2. Change O1 to `CANCELLED`.
3. Insert `OrderCancelled` event M10 into OrderOutbox.
4. Commit, then ACK.

**OrderInbox**

| MessageId | MessageType |
|---|---|
| M4 | ConfirmOrder |
| M9 | CancelOrder |

**Orders**

| OrderId | Status |
|---|---|
| O1 | CANCELLED |

**OrderOutbox**

| MessageId | MessageType | Status |
|---|---|---|
| M1 | OrderCreated | PUBLISHED |
| M6 | OrderConfirmationFailed | PUBLISHED |
| M10 | OrderCancelled | PENDING |

Order worker publishes M10.

## Step 7: Orchestrator receives OrderCancelled

Orchestrator receives M10.

In one Saga DB transaction:
1. Deduplicate and insert M10 into SagaInbox.
2. Mark Saga S1 as `COMPENSATED`.
3. Commit, then ACK.

**SagaInbox**

| MessageId | MessageType |
|---|---|
| M1 | OrderCreated |
| M3 | StockReserved |
| M6 | OrderConfirmationFailed |
| M8 | StockReleased |
| M10 | OrderCancelled |

**SagaTransactions**

| SagaId | OrderId | CurrentStep | Status |
|---|---|---|---|
| S1 | O1 | COMPLETED | COMPENSATED |

**Unhappy flow finished: stock was released and the order was cancelled.**

### Unhappy flow summary

```text
OrderCreated
  → ReserveStock
  → StockReserved
  → ConfirmOrder
  → OrderConfirmationFailed
  → ReleaseStock
  → StockReleased
  → CancelOrder
  → OrderCancelled
  → Saga = COMPENSATED
```

---

# 6. What if Inventory cannot reserve stock?

This is a different failure case: Inventory fails **before** reserving anything, for example because available stock is insufficient.

1. Inventory records the failed reservation result.
2. Inventory inserts `StockReservationFailed` into InventoryOutbox.
3. Orchestrator receives it and records it in SagaInbox.
4. Orchestrator sends `CancelOrder`.
5. Order Service changes the order to `CANCELLED` and publishes `OrderCancelled`.
6. Orchestrator records the result and marks the Saga `FAILED` or `REJECTED` (depending on the business status model).

**No `ReleaseStock` compensation is needed**, because stock was never reserved.

---

# 7. What each Inbox and Outbox contains

| Component | Inbox stores (incoming) | Outbox stores (outgoing) |
|---|---|---|
| Order Service | `ConfirmOrder`, `CancelOrder` | `OrderCreated`, `OrderConfirmed`, `OrderConfirmationFailed`, `OrderCancelled` |
| Inventory Service | `ReserveStock`, `ReleaseStock` | `StockReserved`, `StockReservationFailed`, `StockReleased` |
| Saga Orchestrator | `OrderCreated`, `StockReserved`, `StockReservationFailed`, `OrderConfirmed`, `OrderConfirmationFailed`, `StockReleased`, `OrderCancelled` | `ReserveStock`, `ConfirmOrder`, `ReleaseStock`, `CancelOrder` |

Remember:
- **Inbox = messages received by that component.**
- **Outbox = messages that component needs to publish.**
- A message is not inserted into a component's Inbox merely because it exists in RabbitMQ. It is inserted when that component consumes and processes the message.
- A message should be inserted into Inbox and its business changes/outgoing Outbox message committed in the same local DB transaction.

---

# 8. RabbitMQ, ACK, Outbox and duplicate handling

1. A producer writes business data and an Outbox message in one local DB transaction.
2. A background worker publishes the Outbox message to RabbitMQ.
3. After a publisher confirmation, the worker marks the Outbox record as `PUBLISHED`.
4. A consumer receives a message and starts a local DB transaction.
5. It checks Inbox for the `MessageId`.
6. If already processed, it does not repeat the business operation; it ACKs the duplicate.
7. If new, it inserts the Inbox record, performs the business change, and inserts any outgoing event into Outbox in the same transaction.
8. After DB commit, it ACKs the RabbitMQ message.

**Why can duplicates still happen?** A publisher may receive broker confirmation and crash before marking the Outbox record as published. It may publish the same message again after restart. This is why consumers need idempotency.

**Important:** Configure durable queues, persistent messages, publisher confirms, manual consumer acknowledgements, retry handling, and DLQs as appropriate. RabbitMQ does not automatically implement the entire Saga or compensation logic.

---

# 9. Quick interview revision

| Question | Short answer |
|---|---|
| Who receives the UI's Create Order request? | Order Service, not the Orchestrator. |
| Why does the Orchestrator have its own DB? | To persist Saga state, Inbox records, and outgoing commands. |
| Why does each service have an Outbox? | To reliably publish messages created alongside local DB changes. |
| Why does each consumer have an Inbox? | To deduplicate redelivered messages. |
| When do we ACK a consumed message? | After its local DB transaction commits. |
| Does publisher confirm mean the consumer processed the message? | No. It means the broker accepted the publication. |
| What if stock reservation fails? | Send failure result; cancel the order if required. No stock release is needed. |
| What if order confirmation fails after stock was reserved? | Release stock, then cancel the order. |
| What if compensation fails? | Keep Saga in `COMPENSATING`, retry/recover, and do not mark it compensated until confirmed. |
| Is `SagaOutbox` the same as `SagaTransactions`? | No. One stores outgoing messages; the other stores workflow state. |

## Final points to remember

- Order Service owns Order DB.
- Inventory Service owns Inventory DB.
- Orchestrator owns Saga DB.
- No service directly updates another service's database.
- Commands ask a service to do something; events report what happened.
- Compensation is a new business operation, not a SQL rollback.
- Saga is complete only when the required success results are received.
- Saga is compensated only when the required compensation results are received.
