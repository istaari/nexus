# nexus-scheduler technical design

## Purpose

`nexus-scheduler` selects ready tasks for workers with free slots. It gives priority to higher-priority tasks that the worker can run. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart LR
    accTitle: Scheduler inputs and lease ownership
    accDescr: The coordinator supplies worker capacity and queue candidates. The scheduler selects a task. The queue grants the lease.
    M[Worker membership] --> C[Coordinator]
    Q[Queue ready view] --> S[Scheduler]
    C -->|Worker types and free slots| S
    S -->|Selected task ID| C
    C -->|Grant lease| Q
```

## Interface

- The coordinator supplies a worker ID, its free slot count, and the task types that it can run.
- The scheduler returns a task from the queue or indicates that there is no eligible task. [nexus-queue](nexus-queue.md)

| Input | Meaning |
| --- | --- |
| Worker status | Active session, task types, and effective free slots. |
| Ready task | Task ID, task type, and priority. The queue already applied the due-time rules. |
| Result | Selected task ID, no capacity, or no eligible task. |

The worker host reserves an execution slot before it asks for work. The coordinator subtracts outstanding leases from registered capacity. It grants one lease only when the worker claims with a reserved slot and coordinator capacity is available. Heartbeat availability supplies a status signal. Each durable lease keeps its own deadline. [nexus-worker](nexus-worker.md) · [nexus-cluster](nexus-cluster.md)

## Design

The scheduler considers only tasks that are due and that match the worker's task types. It uses the task ID order when priorities are equal. It stops dispatch when the worker has no free slots.

The queue confirms that the selected task is still ready when the coordinator records its lease. The coordinator confirms capacity when it grants the lease. These checks prevent concurrent requests from using the same task or slot twice.

### Selection and grant

The scheduler filters by task type before it compares priority. It chooses the highest priority. At equal priority it chooses the lowest task ID in byte order. The initial implementation scans ready candidates in bounded pages. It examines the full ready set before it returns no eligible task.

The coordinator serializes the capacity check, task selection, and lease grant. In replicated mode, the leader selects the task and puts its ID in the command. Each replica uses the recorded ID during application and replay. [nexus-server](nexus-server.md)

```mermaid
flowchart TD
    accTitle: Selection and lease grant
    accDescr: The coordinator checks capacity, ranks eligible ready tasks, and returns a lease only after the queue saves it.
    A[Worker claims one task] --> B{Active session and free slot?}
    B -->|No| X[Return capacity or session result]
    B -->|Yes| C[Filter ready tasks by type]
    C --> D{Eligible task exists?}
    D -->|No| Y[Return no work]
    D -->|Yes| E[Select highest priority and break tie by ID]
    E --> F[Recheck and save lease]
    F --> G[Return lease after durable success]
```

A failed lease write gives an operation error. If the client loses the response after a lease commits, the recorded lease still uses capacity until it ends. The first scheduler gives strict priority within the eligible set. Resource-aware placement and fairness policies are later designs.

## Verification

- Give a worker one free slot and two eligible tasks. Confirm that the worker receives the task with higher priority.
- Give the worker a high-priority task of an unsupported type and an eligible task. Confirm that the worker receives the eligible task.
- Send two concurrent claims for one slot. Confirm that only one claim gives a lease.
- Give two tasks equal priority. Confirm that the same task ID wins for different enumeration orders.
- Place the only eligible task after the first scan page. Confirm that the scheduler selects it.
- Lose a successful claim response. Confirm that the coordinator counts the saved lease against capacity.
