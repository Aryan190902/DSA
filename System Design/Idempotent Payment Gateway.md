# HLD: Idempotent Payment & Checkout Gateway

> Diagrams are written in Mermaid. They render as graphical diagrams on GitHub, Obsidian, VS Code (with a Mermaid extension) and most markdown viewers.

## 1. Problem

A user pays for an order. Clients retry (timeouts, double clicks, flaky networks) and the PSP (Razorpay, Stripe, etc.) can time out, fail halfway, or deliver webhooks late, duplicated or out of order.

**Goal:** the user is charged **exactly once**, always sees the true status, and is refunded if they paid but the order could not be fulfilled.

---

## 2. Requirements

### Functional (what the system does)
- Checkout: user pays by card, UPI or netbanking
- User can see the status of their payment
- If paid but not fulfilled, the payment is refunded
- Refund and status lookup APIs

### Non-functional (how well it does it)
- **Correctness:** no double charge, even on retries or concurrent requests
- **Consistency and durability:** a confirmed payment is never lost
- **Latency:** low, but secondary to correctness
- **Availability:** high, but not at the cost of a wrong charge
- **Security:** no raw card data on our servers, TLS everywhere, signed webhooks

### CAP framing
CAP is about behavior **during a network partition**. Partitions cannot be avoided, so the real choice is C or A while partitioned.
We choose **CP**: during a partition we would rather delay or reject a payment than risk a duplicate or wrong charge. Favoring consistency costs some latency (PACELC trade-off). Latency and durability are separate goals, not part of CAP.

---

## 3. Architecture

```mermaid
flowchart LR
    C["Client"] -->|"POST /payments + Idempotency-Key"| G["API Gateway"]
    G --> P["Payment Service"]
    P <--> R[("Redis: lock and fast path")]
    P <--> D[("Postgres: payments, idempotency_keys, webhook_events, outbox")]
    P -->|"charge with idempotency key"| A["PSP Adapter"]
    A <--> X["PSP: Razorpay"]
    X -->|"webhook"| W["Webhook Handler"]
    W --> D
    D -->|"outbox relay"| Q[["Message Queue"]]
    W --> Q
    Q --> N["Notification Worker"]
    Q --> O["Order / Fulfillment Service"]
    S["Reconciliation Worker"] --> D
    S --> A
```

| Component | Responsibility |
|---|---|
| API Gateway | TLS, auth, rate limiting, routing |
| Payment Service | Idempotency pipeline, state machine, calls PSP |
| Redis | Short-lived lock and fast duplicate detection |
| Postgres | Source of truth: payments, idempotency keys, webhook events, outbox |
| PSP Adapter | Wraps the PSP API, always forwards an idempotency key |
| Webhook Handler | Verifies signature, dedupes, updates state, enqueues side effects |
| Message Queue | Async side effects (notifications, fulfillment), DLQ for failures |
| Reconciliation Worker | Resolves payments stuck in `PENDING` by polling the PSP |

---

## 4. API design

```
POST /payments
Headers:
  Idempotency-Key: <client-generated UUID, one per checkout attempt>
Body:
  { "orderId": "...", "amount": 49900, "currency": "INR", "paymentRef": "<token from PSP hosted checkout / SDK>" }

GET /payments/{paymentId}      -> status
POST /payments/{paymentId}/refund
POST /webhooks/razorpay        -> called by the PSP
```

**Important design decisions**
- **Do not accept raw card details on our server.** The PSP's hosted checkout or SDK collects them and gives the frontend a token or reference. This keeps us out of heavy PCI-DSS scope, and RBI rules restrict storing card data. We store only the PSP payment ID, method type and masked last 4 digits.
- **The idempotency key is client-generated, per attempt.** A server-generated `paymentId` would differ on every retry and could not deduplicate anything.
- Amounts are integers in the smallest unit (paise), never floats.

---

## 5. Data model

```sql
CREATE TABLE idempotency_keys (
    key            TEXT PRIMARY KEY,
    request_hash   TEXT NOT NULL,          -- fingerprint of request body
    status         TEXT NOT NULL,          -- IN_PROGRESS | COMPLETED
    response_code  INT,
    response_body  JSONB,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at     TIMESTAMPTZ NOT NULL
);

CREATE TABLE payments (
    payment_id      UUID PRIMARY KEY,
    idempotency_key TEXT NOT NULL UNIQUE REFERENCES idempotency_keys(key),
    order_id        UUID NOT NULL,
    amount          BIGINT NOT NULL,       -- paise
    currency        CHAR(3) NOT NULL DEFAULT 'INR',
    status          TEXT NOT NULL,         -- CREATED | PENDING | SUCCESS | FAILED | REFUND_PENDING | REFUNDED
    psp_payment_id  TEXT UNIQUE,
    payment_method  TEXT,
    masked_details  TEXT,                  -- last 4 digits only
    version         INT NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Defense in depth: at most one successful payment per order
CREATE UNIQUE INDEX one_success_per_order
    ON payments(order_id) WHERE status = 'SUCCESS';

CREATE TABLE webhook_events (
    event_id     TEXT PRIMARY KEY,         -- PSP event id, used for dedupe
    payload      JSONB NOT NULL,
    received_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE outbox (
    id          BIGSERIAL PRIMARY KEY,
    event_type  TEXT NOT NULL,
    payload     JSONB NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    sent_at     TIMESTAMPTZ
);
```

---

## 6. Idempotency-Key pipeline

For every `POST /payments`:

| Situation | Response |
|---|---|
| Key not seen | Claim it atomically, process normally |
| Same key, same body, `COMPLETED` | Replay the stored response (no new charge) |
| Same key, same body, `IN_PROGRESS` | `409 Conflict` (or wait briefly and re-check) |
| Same key, **different** body | `422 Unprocessable` (client bug or misuse) |
| Key past TTL (about 24h) | Treated as new, old rows cleaned up |

**Claiming the key must be atomic.** A "check cache, then set" sequence has a race where two simultaneous requests both see "not present". Use either:
- `INSERT ... ON CONFLICT DO NOTHING` on the unique key in Postgres (source of truth), or
- `SET key NX` in Redis as a fast path.

**Stuck `IN_PROGRESS` rows:** if the server crashes after claiming, the row would stay in progress forever. Give claims a TTL and let a background worker resolve old `IN_PROGRESS` rows by checking the PSP.

---

## 7. Checkout request flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant P as Payment Service
    participant R as Redis
    participant D as Postgres
    participant X as PSP

    C->>P: POST /payments (Idempotency-Key, body)
    P->>D: INSERT idempotency key, ON CONFLICT DO NOTHING
    alt key already exists
        P->>D: read stored record
        alt same body and COMPLETED
            P-->>C: replay stored response
        else same body and IN_PROGRESS
            P-->>C: 409 in progress
        else different body
            P-->>C: 422 key reused with different request
        end
    else new key
        P->>R: SET lock NX PX ttl
        P->>D: create payment row, status CREATED
        P->>X: create/charge payment (with idempotency key)
        P->>D: UPDATE status CREATED to PENDING
        alt PSP responds
            X-->>P: result
            P->>D: UPDATE status to SUCCESS or FAILED, store response, mark key COMPLETED
            P-->>C: final status
        else PSP times out
            P-->>C: 202 processing, poll or wait for webhook
            Note over P,X: Reconciliation worker will resolve it
        end
        P->>R: release lock
    end
```

### Distributed lock: what it is and is not
- `SET key token NX PX ttl` stops two concurrent requests with the same key from both proceeding.
- A lease can expire mid-operation (long GC pause, slow PSP call), so **the lock is an optimization, not the correctness guarantee.**
- Real correctness comes from the **DB unique constraint** and **conditional state updates**. For stricter guarantees, use fencing tokens or `SELECT ... FOR UPDATE`.
- Retry with exponential backoff and jitter to avoid a thundering herd.

---

## 8. Payment state machine

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PENDING : sent to PSP
    PENDING --> SUCCESS : captured
    PENDING --> FAILED : declined or not found at PSP
    SUCCESS --> REFUND_PENDING : fulfillment failed or user refund
    REFUND_PENDING --> REFUNDED : PSP confirms refund
    FAILED --> [*]
    REFUNDED --> [*]
```

**Transitions are enforced in the SQL itself** by stating the expected current status:

```sql
UPDATE payments
SET status = 'SUCCESS', version = version + 1, updated_at = now()
WHERE payment_id = $1 AND status = 'PENDING';
```

If 0 rows are affected, the transition was already applied or is illegal. This makes duplicate, stale and concurrent events harmless: the state of the payment decides what may happen, not the order messages arrive in.

PSP calls also carry the **same idempotency key**, so our own retries cannot create a second charge at the PSP.

---

## 9. Webhook handling

PSPs guarantee **at-least-once** delivery. Duplicates come from the PSP retrying when it did not receive a 2xx (our crash, slow response, lost response). Dedupe protects **side effects** such as notifications, shipping and ledger entries.

```mermaid
flowchart TD
    A["Webhook received"] --> B{"Signature valid? HMAC-SHA256 on raw body"}
    B -- "No" --> B1["Return 400, stop"]
    B -- "Yes" --> C{"Timestamp within tolerance?"}
    C -- "No" --> C1["Reject, possible replay"]
    C -- "Yes" --> D["BEGIN transaction"]
    D --> E{"INSERT event_id into webhook_events. Inserted?"}
    E -- "No, already seen" --> E1["Return 200, nothing to do"]
    E -- "Yes" --> F{"Payment found by psp_payment_id?"}
    F -- "No" --> F1["Rollback, return 5xx so PSP retries later"]
    F -- "Yes" --> G["Conditional UPDATE status WHERE status = expected"]
    G --> H{"Rows affected?"}
    H -- "0, stale or duplicate" --> H1["Commit, skip side effects, return 200"]
    H -- "1" --> I["Write outbox event"]
    I --> J["COMMIT, return 200 fast"]
    J --> K["Outbox relay sends to queue: notify user, fulfill order"]
```

### Signature verification
- PSP computes **HMAC-SHA256 over the raw request body** with a shared secret and sends it in a header (for Razorpay, `X-Razorpay-Signature`).
- We recompute and compare in **constant time**.
- Hash the **raw bytes**, not re-serialized JSON, or the signature will not match.
- Without it, anyone can POST a fake "payment captured" to a public URL and get goods shipped for free.

### Out-of-order events
| Case | Handling |
|---|---|
| Stale `failed` arrives after `SUCCESS` | Conditional update matches 0 rows, no change |
| Webhook arrives before our API call saved `psp_payment_id` | Payment not found, roll back (including the dedupe insert) and return 5xx so the PSP retries |
| Same event three times | Dedupe table makes the 2nd and 3rd no-ops |

Do the dedupe insert and the state update in **one transaction**, otherwise a crash between them marks the event as seen while the payment never changed.

---

## 10. Saga and reconciliation

### Reconciliation worker (PSP timeout or missing webhook)

```mermaid
flowchart TD
    A["Worker runs every minute"] --> B["Find payments PENDING and updated_at older than 2 min"]
    B --> C["Ask PSP for real status"]
    C --> D{"PSP says"}
    D -- "Captured" --> E["UPDATE to SUCCESS where status = PENDING"]
    D -- "Failed" --> F["UPDATE to FAILED where status = PENDING"]
    D -- "No record" --> G["Mark FAILED, or retry with same idempotency key"]
    D -- "Still pending" --> H["Leave it, back off, check later"]
    E --> I["Enqueue side effects via outbox"]
    H --> J{"Older than limit, e.g. 24h?"}
    J -- "Yes" --> K["Alert and send to manual review"]
```

- Because updates are conditional, it is safe if the webhook and the worker report the same result at once.
- A **daily settlement check** compares our `SUCCESS` payments with the PSP settlement report to catch anything both paths missed.

### Saga: paid but not fulfilled

Checkout is a sequence of steps, each with a compensating action.

| Step | Compensation if a later step fails |
|---|---|
| Reserve inventory | Release reservation |
| Charge payment | Refund |
| Confirm order | none (last step) |

```mermaid
sequenceDiagram
    autonumber
    participant O as Order Service
    participant P as Payment Service
    participant D as Postgres
    participant X as PSP

    O->>O: reserve inventory
    O->>P: charge payment
    P-->>O: SUCCESS
    O->>O: fulfill order
    Note over O: fulfillment fails
    O->>P: fulfillment_failed event
    P->>D: UPDATE SUCCESS to REFUND_PENDING
    P->>X: refund (with its own idempotency key)
    X-->>P: refund webhook or poll result
    P->>D: UPDATE REFUND_PENDING to REFUNDED
    P->>O: release inventory, notify user
```

- Refunds are asynchronous and can fail, which is why `REFUND_PENDING` is a separate state.
- The refund call has its own idempotency key so a retry cannot refund twice.
- Failed refunds go to a **DLQ with alerting**, never silently dropped.

---

## 11. Failure scenarios

| Scenario | What protects us |
|---|---|
| User double clicks Pay | Same idempotency key, atomic claim, second request gets 409 or replay |
| Client retries after server crashed post-charge, before responding | Idempotency record plus PSP check, replay stored or resolved result |
| PSP call times out, unknown if charged | Payment stays `PENDING`, reconciliation worker asks the PSP |
| Our retry to the PSP | PSP idempotency key prevents a second charge |
| Webhook arrives before our write finishes | Not found, roll back, 5xx, PSP retries |
| Same webhook delivered 3 times | `webhook_events` dedupe |
| Stale `failed` after `captured` | Conditional update matches 0 rows |
| Fake webhook from an attacker | HMAC signature check |
| Redis goes down mid-request | DB unique constraint and conditional updates still guarantee correctness (lock was only an optimization) |
| Paid but order cannot be fulfilled | Saga compensation: `REFUND_PENDING` then `REFUNDED` |
| Two successes for one order somehow | Partial unique index `one_success_per_order` rejects it |

---

## 12. Trade-offs and notes

- **CP over AP:** we may return "processing" or reject during partitions rather than risk a duplicate charge.
- **Postgres as source of truth, Redis as accelerator:** durability and correctness live in the DB.
- **Async side effects via outbox:** keeps webhook responses fast and avoids dual-write problems.
- **Polling plus webhooks:** webhooks are the fast path, polling is the safety net.
- **Scaling:** shard or partition payments by `order_id` or user, keep the idempotency table TTL-cleaned, rate limit per user.

---

## 13. 5-minute interview story

1. Clarify requirements: correctness over latency, CP, no raw card data on our servers.
2. Client sends a per-attempt `Idempotency-Key`. We claim it atomically in Postgres, store a request hash, and replay the stored response for duplicates.
3. A short Redis lock reduces contention, but the DB constraint is the real guarantee.
4. The payment moves through a state machine with conditional updates, and every PSP call carries the idempotency key.
5. The PSP result arrives by webhook: verify the HMAC on the raw body, dedupe by event ID, apply a conditional transition, and enqueue side effects through the outbox, all in one transaction.
6. A reconciliation worker polls the PSP for stuck `PENDING` payments, with a daily settlement check.
7. If fulfillment fails after a charge, the saga runs a compensating refund through `REFUND_PENDING` to `REFUNDED`.
8. Walk through the failure table to show every duplicate, race and crash is covered.

---

## 14. Things to revisit
- Practice delivering the story in section 13 without notes.
- Be able to state the CAP wording precisely (CP during partitions, latency is a separate goal).
- Remember the PCI point: never accept or store raw card data, use the PSP's hosted checkout or tokens.