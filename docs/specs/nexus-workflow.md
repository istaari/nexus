# nexus-workflow technical design

## Purpose

`nexus-workflow` keeps the state of a workflow run. A workflow is a directed acyclic graph (DAG) of tasks and their dependencies. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart LR
    accTitle: Workflow definition and state components
    accDescr: The coordinator passes commands and task results to the workflow engine. The engine stores events and pending enqueue intents.
    C[Coordinator] --> E[Workflow event rules]
    subgraph Workflow[nexus-workflow]
        E --> V[Definition validation]
        E --> R[Run state and replay]
    end
    E --> D[(Events, checkpoint, timers, and intents)]
    D -->|Pending intents| C
    C <-->|Tasks and results| Q[Task queue]
```

## Interface

- `submit` checks the graph and creates a run with its own versioned definition.
- The coordinator can read the run status and pending enqueue requests. It can supply terminal task results and timer events.
- An enqueue request identifies a ready task. The run ID and the local task ID form the queue task ID.

| Operation | Input and result |
| --- | --- |
| `submit` | Takes a run ID and a versioned definition. Creates the run and its initial intents in one batch. |
| `apply_result` | Takes a task ID and terminal result. Returns whether the event is new or already present. |
| `fire_timer` | Takes a run ID, timer ID, and event time. Applies the timer only when its saved deadline is due. |
| `read_status` | Returns the run state and the latest applied event position. |
| `list_intents` and `mark_enqueued` | Return pending intents in bounded pages and acknowledge durable queue submission. |

## Design

The engine rejects cycles, duplicate local task IDs, and unknown dependencies. A task becomes ready when its dependencies succeed and the engine records any required timer events. A terminal failure blocks tasks that depend on it. The engine saves the event and any new enqueue requests in one batch. It records each terminal task result once. [nexus-storage](nexus-storage.md) · [nexus-queue](nexus-queue.md)

The engine saves timer deadlines and records when each timer fires. A repeat of the same timer event has no effect. On restart, the engine can load a checkpoint and apply events after its saved position. The event rules give the same state each time the engine applies the same events in order.

### Records and event rules

| Record | Data |
| --- | --- |
| Run definition | Definition version, task types, local IDs, dependencies, and timer rules. |
| Event | Run ID, increasing event position, type, and event data. Types include run submission, task result, and timer expiry. |
| Pending enqueue intent | Stable queue task ID, definition for that task, and an indication of pending delivery. |
| Timer | Run ID, timer ID, deadline, and whether an event records its expiry. |
| Checkpoint | Run state, event format version, and last event position. |

The engine checks the graph and its size limits before it writes any run records. A task with unsatisfied prerequisites stays pending. A ready task gets one enqueue intent. The task stays scheduled in the workflow view until the queue supplies its terminal result. Independent branches can continue after another branch fails. All dependent tasks of a failure become blocked. The run becomes terminal when all tasks succeed, fail, or become blocked. If any task failed, the terminal run is failed.

The engine derives transitions from the definition and recorded events. It uses only time values supplied in commands. It saves each new event, all new intents, and any timer state change together. A checkpoint records state at one event position. Replay uses a compatible checkpoint and applies the remaining events in order. The first design keeps the full event history.

### Recovery sequence

```mermaid
sequenceDiagram
    accTitle: Workflow intent and result recovery
    accDescr: The coordinator can repeat intent delivery and result delivery after a restart. Stable task and event identities make delivery safe.
    participant C as Coordinator
    participant F as Workflow engine
    participant Q as Task queue
    C->>F: Submit run A then B
    F-->>C: Save run and pending intent for A
    C->>Q: Enqueue A by stable task ID
    Q-->>C: A saved
    Note over C,Q: Crash before clearing intent for A
    C->>Q: Repeat enqueue for A after restart
    Q-->>C: Return original task A
    C->>F: Mark intent for A as delivered
    Q-->>C: A terminal result is ready
    C->>F: Apply A result and save intent for B
    F-->>C: Confirm durable application
    C->>Q: Acknowledge delivery of A result
```

## Verification

- Submit a graph with a cycle. Confirm that the engine returns an error.
- Finish task A, restart the coordinator, and read the run. Confirm that A is complete and its dependent task B is available for execution or recovery.
- Restart after a timer deadline. Confirm that the engine records one timer event. Compare full replay with replay from a checkpoint.
- Stop after enqueue and before intent acknowledgment. Confirm that restart creates no second task for that intent.
- Deliver a terminal result twice. Confirm that the engine records one result and one intent for its dependent task.
- Fail one branch in a graph. Confirm that independent work can finish and the failed branch's dependent tasks stay blocked.
