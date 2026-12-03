# nexus-queue technical design

## Purpose

`nexus-queue` saves tasks, leases, retry deadlines, and terminal results. It supplies ready tasks to the scheduler. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart TD
    accTitle: Task queue components
    accDescr: The coordinator passes workflow intents and worker results to the queue. The queue supplies ready tasks and retains terminal results.
    F[Workflow engine] -->|Enqueue intent| C[Coordinator]
    W[Worker host] -->|Claim, renew, or report| C
    C <-->|Commands and results| Q[Queue transitions]
    Q --> D[(Task state and deadlines)]
    Q -->|Ready tasks| S[Scheduler]
```

## Interface

- `enqueue` takes a stable task ID and a task definition. A repeat with the same ID and definition returns the original task. A different definition for that ID returns a conflict.
- `lease` records a worker ID, an attempt token, and an expiry time. `renew` extends the current lease for its owner.
- `acknowledge` takes the worker ID, the lease token, and an attempt result. The queue makes terminal results available to the coordinator.

| Operation | Acceptance rule |
| --- | --- |
| `list_ready(after, limit)` | Returns a bounded page of ready tasks after an optional cursor. The `lease` operation reserves a task. |
| `lease(task_id, worker_id, now, deadline)` | Accepts a ready task and a deadline after `now`. Returns the next attempt token. |
| `renew(task_id, worker_id, token, now, deadline)` | Checks the current unexpired lease. The new deadline must extend the current deadline. |
| `acknowledge(task_id, worker_id, token, now, result)` | Records the disposition of one attempt. An accepted repeat with the same result returns the saved disposition. |
| `advance_due(now, limit)` | Handles a bounded number of expired leases and due retry deadlines. |
| `mark_result_delivered(task_id)` | Clears the pending result marker after workflow application. The task ID remains reserved. |

The coordinator supplies `now` and any selected deadline. Replicas use the values in the committed command. Validation and changes run in one serialized operation. An old token gives a stale lease error after a new attempt starts. A repeat with a different result for an accepted attempt gives a conflict.

## Design

The queue saves each state change before it reports success. A lease uses a new token for each attempt. The queue checks the owner, token, and deadline in the same operation that records a renewal or result. When the current time reaches the deadline, the lease expires.

After a retryable failure or lease expiry, the queue sets a retry deadline if the policy permits another attempt. At that deadline, `advance_due` can make the task ready. A permanent failure or an exhausted retry policy gives a terminal failure. The queue also saves a terminal result when an attempt succeeds. It keeps terminal results until the workflow records them. [nexus-storage](nexus-storage.md) · [nexus-workflow](nexus-workflow.md)

### Stored state and transitions

One task record contains its immutable definition, current state, attempt number, and current state data. The state data holds the lease, retry deadline, or terminal result as applicable. The queue keeps the latest accepted attempt result for duplicate acknowledgment. It persists all fields and any index updates in the same batch. Ready and deadline views can be rebuilt from task records.

The attempt number increases each time the queue grants a lease. The pair of task ID and attempt number is the lease token. A lease expiry uses one attempt even if the worker never receives the lease. The retry policy has an attempt limit and a delay. The queue computes the next retry deadline from the time in the transition command.

```mermaid
stateDiagram-v2
    accTitle: Task queue state transitions
    accDescr: A ready task receives a lease. Results or expiry can lead to a retry or a terminal state.
    [*] --> Ready: Enqueue
    Ready --> Leased: Record owner, token, and deadline
    Leased --> Leased: Renew current lease
    Leased --> RetryWait: Retryable failure or expiry, with attempts left
    RetryWait --> Ready: Retry deadline is due
    Leased --> Succeeded: Accept success
    Leased --> Failed: Permanent failure or attempts exhausted
```

The coordinator acknowledges result delivery only after the workflow engine confirms a durable update. If the coordinator stops between these operations, it delivers the result again. The workflow engine applies it once. The retention rule for task IDs and results is open. The first version keeps task IDs for the life of the store.

## Verification

- Submit one task twice with the same ID. Confirm that the queue offers one task.
- Reopen the queue during a retry delay. Confirm that the task becomes ready at its saved deadline.
- Let a lease expire and assign the task to a new worker. Confirm that the old token gives an error and the new token can complete the task.
- Send the same valid acknowledgment twice. Confirm that it changes state once. Repeat with a different result and confirm a conflict.
- Test at one clock tick before expiry and at expiry. Confirm that the queue accepts a new result only before expiry.
- Stop after saving a terminal result. Confirm that restart offers that result until the workflow engine confirms delivery.
