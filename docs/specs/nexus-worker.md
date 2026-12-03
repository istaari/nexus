# nexus-worker technical design

## Purpose

`nexus-worker` runs registered task handlers. It limits the number of tasks that can run at the same time. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart TD
    accTitle: Worker runtime components
    accDescr: The worker host owns lease traffic. The runtime owns slots and handler execution. A host may use the sandbox for a handler.
    C[Coordinator] <-->|Claims and results| H[Worker host]
    H --> R[Slot and attempt runtime]
    subgraph Worker[nexus-worker]
        R --> G[Handler registry]
    end
    G --> U[Handler]
    H -.-> P[Optional process sandbox]
```

## Interface

- The host registers one handler for each task type. A handler receives a task ID and its input.
- The host supplies assigned tasks and reads the free slot count. The worker returns success, a retryable failure, or a permanent failure for each attempt.

| Operation | Contract |
| --- | --- |
| Register a handler | Takes a task type and handler. A duplicate type is a configuration error. Registration ends before the worker starts. |
| Reserve a slot | Returns a reservation if the worker accepts more work. The host uses one reservation for one claim. |
| Run a task | Takes a reservation, a task ID, and input. The handler can also receive a cancellation signal. |
| Release a slot | Ends the reservation after the host handles the result, loses the lease, or receives no work. |

The host supplies the lease token for network requests. The handler receives the same task ID on each attempt. Blocking handlers use a blocking executor. The runtime counts each active reservation against capacity, including a task whose result is still pending.

## Design

The worker reserves a slot before the host claims a task. If the worker cannot accept a task, it returns a capacity error. If the assigned task type has no registered handler, the host reports a permanent failure. The runtime reports handler failures through the attempt result.

A handler can use the task ID as the idempotency key for changes to an external system. The task ID stays the same on each attempt. The host renews the lease and reports the result with the current attempt token. [nexus-queue](nexus-queue.md) · [nexus-cli](nexus-cli.md)

### One attempt from claim to result

```mermaid
sequenceDiagram
    accTitle: Worker lease and execution sequence
    accDescr: The host reserves a slot, claims a lease, runs the handler, and reports one attempt result before it releases the slot.
    participant H as Worker host
    participant R as Worker runtime
    participant C as Coordinator
    H->>R: Reserve one slot
    H->>C: Claim with active worker session
    C-->>H: Return task and lease token
    H->>R: Start handler with stable task ID
    opt Handler still active before renewal deadline
        H->>C: Renew with current token
        C-->>H: Return new deadline
    end
    R-->>H: Return attempt result
    H->>C: Acknowledge with current token
    C-->>H: Return saved disposition
    H->>R: Release slot
```

If a claim returns no work or fails before the worker receives a lease, the host releases the reservation. A lease with a lost response can still expire at the coordinator. If a result response is lost, the host can send the same result with the same token. It keeps the reservation while it waits for resolution. One attempt runs its handler once in that host process.

On lease loss, the host signals cancellation and stops lease renewal. A handler in the same process must cooperate with cancellation. The worker counts its active handler until it exits. A separate process can be terminated through the sandbox. During shutdown, the host stops new claims and gives current handlers a deadline to finish. [nexus-sandbox](nexus-sandbox.md)

## Verification

- Give the worker one slot. Confirm that it refuses another task while the first result is pending.
- Run a handler that reports a retryable failure. Confirm that the host receives that result and that the slot becomes free.
- Run two attempts for one task. Confirm that the handler receives the same task ID on both attempts.
- Lose an acknowledgment response. Confirm that the host repeats the result without starting the handler again.
- Revoke a lease during execution. Confirm that the host signals cancellation and counts the slot until the handler exits.
