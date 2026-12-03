# nexus-server technical design

## Purpose

`nexus-server` runs the coordinator. It connects the broker, queue, scheduler, and workflow engine in local, remote, and replicated modes. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart TD
    accTitle: Coordinator components and write path
    accDescr: Ingress authenticates remote callers. The coordinator serializes domain commands. Replicated writes go through Raft before application.
    C[CLI, SDK, or worker host] --> I[Ingress and authorization]
    subgraph Server[nexus-server]
        I --> D[Command admission]
        D -->|Local write| A[Command application]
        D -->|Replicated write| R[Raft adapter]
        R -->|Committed command| A
        A --> F[Broker, queue, and workflow]
    end
    F --> S[(Application store)]
```

## Interface

- Local callers and network handlers use coordinator operations to submit workflows, read status, and use the broker.
- Workers register, claim tasks, renew leases, and report attempt results. The coordinator checks the caller's permission before it changes state. [nexus-cluster](nexus-cluster.md) · [nexus-transport](nexus-transport.md)

| Request source | Server responsibility |
| --- | --- |
| Client or operator | Validate and authorize the workflow or broker operation. Return its result after the applicable commit rule. |
| Worker host | Verify the authenticated worker identity and current session. Pass durable lease checks to the queue. |
| Internal timer or delivery loop | Submit bounded batches of due transitions or pending deliveries through the same write path. |
| Raft peer | Verify peer identity against fixed membership before it reaches the consensus crate. |

## Design

The coordinator sends pending enqueue requests to the queue. It uses the same task ID on each delivery. It sends terminal results to the workflow engine until the engine records them. The queue and the workflow engine handle repeat deliveries. [nexus-broker](nexus-broker.md) · [nexus-queue](nexus-queue.md) · [nexus-scheduler](nexus-scheduler.md) · [nexus-workflow](nexus-workflow.md)

In replicated mode, the leader puts each state change in the Raft log. It includes the IDs and timestamps that the change needs. Every node applies committed changes in log order. It saves each change and the applied log index in one atomic batch. The leader reports success after local application of the committed change. [nexus-consensus](nexus-consensus.md) · [nexus-storage](nexus-storage.md)

### Startup, command admission, and shutdown

The coordinator validates configuration and opens the exclusive application store. It recovers durable queue records, workflow state, and pending deliveries before it starts local writes. Replicated mode also opens Raft storage. It waits for a leader before it accepts state changes. New leaders follow the Raft recovery rules before they start admitting commands. [nexus-consensus](nexus-consensus.md)

The first implementation admits one mutation at a time. It holds admission until that command has a definite result. Reads use a stable applied view. The leader checks local worker status and selects task IDs before it proposes commands. Replicas apply commands with durable preconditions and recorded values. A leadership change stops old-leader admission. The next leader resumes from committed state.

The coordinator puts storage work on a blocking executor. It bounds pending commands and returns an overload error when capacity is exhausted. Shutdown closes admission before it drains accepted work. A failed or uncertain store write stops the apply path until recovery. A request can time out after its command commits. The client must handle that uncertainty. [nexus-sdk](nexus-sdk.md)

### Replicated write sequence

```mermaid
sequenceDiagram
    accTitle: Coordinator replicated write sequence
    accDescr: The leader admits a command, waits for majority commit, and saves application state and the applied index before it replies.
    participant C as Client
    participant L as Leader coordinator
    participant R as Raft
    participant D as Application store
    C->>L: Send mutation
    L->>L: Authorize and prepare command
    L->>R: Propose command
    alt Majority commits
        R-->>L: Deliver committed command and index
        L->>D: Save state and index atomically
        D-->>L: Durable application
        L-->>C: Return result
    else No result before deadline
        L-->>C: Return timeout or lose response
    end
```

Only the active leader starts new enqueue deliveries, result deliveries, and timer transitions in replicated mode. It clears a pending delivery marker after the receiver commits the corresponding change. A restart can repeat any delivery whose marker is still present. A replica applies the same marker transitions from committed commands.

The read consistency contract and deadline clock policy for replicated mode are open design decisions.

## Verification

- Stop the coordinator after the queue saves a result and before the workflow records it. Confirm that the run advances once after restart.
- Send a worker request without permission to change the lease. Confirm that the lease stays active for its owner.
- Stop a node during application of a committed change. Confirm that restart recovers both the change and its applied index.
- Fill command admission. Confirm that overload returns an error and that accepted commands still complete.
- Stop the leader after commit but before reply. Confirm that the new leader recovers the change and never applies the same log index twice.
- Restart with a pending timer and an expired lease. Confirm that the leader alone submits their due transitions.
