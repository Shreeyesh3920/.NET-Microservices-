# Idempotency – Double Payment Scenario

## Scenario

A user places an order worth ₹1,000 and clicks the **Pay** button twice.

Both requests reach the Payment Service. Without idempotency, the customer might be charged twice.

## How to Handle It Using Idempotency

### 1. Frontend

When the user starts a payment attempt, generate a unique Idempotency Key.

Example:

`PAY-ABC123`

Send this key with the payment API request:

```http
POST /api/payments
Idempotency-Key: PAY-ABC123
```

Request body:

```json
{
  "orderId": "O101",
  "amount": 1000
}
```

**Important:** Both clicks must send the same Idempotency Key. Do not generate a new key for every click.

### 2. Payment Service

Create a `PaymentRequests` table:

| IdempotencyKey | OrderId | Amount | Status |
|---|---|---:|---|
| PAY-ABC123 | O101 | 1000 | SUCCESS |

Add a unique constraint on `IdempotencyKey`.

### 3. First Request

1. Payment Service receives `PAY-ABC123`.
2. Checks whether the key already exists.
3. Key does not exist, so it creates a payment request.
4. Processes the payment.
5. Saves the payment result with status `SUCCESS`.
6. Returns the payment result to the frontend.

### 4. Second Request

1. Payment Service receives `PAY-ABC123` again.
2. Finds the existing record in `PaymentRequests`.
3. Does not initiate another payment.
4. Returns the previously stored payment result.

### Result

The customer is charged only ₹1,000 instead of ₹2,000.

## What if both requests arrive simultaneously?

Both requests might check the database before either request inserts the record.

To prevent this:

- Add a unique constraint on `IdempotencyKey`.
- Atomically create or claim the payment request.
- Only the request that successfully claims the key can initiate payment.
- The second request returns the existing payment status/result.

If an external payment gateway is used, pass the same Idempotency Key to the gateway if it supports idempotency.

**Key takeaway:** The same payment attempt must always use the same Idempotency Key. This allows the Payment Service to recognise duplicate requests and prevents duplicate charges.
