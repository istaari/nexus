# Nexus software architecture

## 1 Introduction and goals

Nexus is a Rust system for durable workflows. A workflow defines tasks and their dependencies. Nexus keeps the workflow state on disk so it can continue a run after a restart. The project implements the storage engine, message broker, task runtime, and Raft consensus algorithm to show how they work. [Implementation plan](plan/nexus-implementation.md)

| Stakeholder | Goal |
| --- | --- |
| Application developer | Submit a workflow, supply task handlers, and read the run status. |
| Broker client | Publish records, read them in partition order, and resume from a saved offset. |
| Operator | Run and monitor Nexus on one host or across multiple hosts. |
| Nexus contributor | Test and measure each crate through its public interface. |

The primary quality goals are crash recovery, bounded task concurrency, and safe failover. The quality scenarios in section 10 give the expected results.

## 2 Constraints

- The project uses stable Rust, edition 2024, and a Cargo workspace. Each Nexus module has its own crate. [Rust guidelines](../RUST.md)
- Nexus implements its core algorithms. It uses existing libraries for file access, asynchronous I/O, serialization, checksums, and Transport Layer Security (TLS).
- The first deployment uses one host and a local data directory. The replicated deployment has three coordinator nodes with fixed membership.
- The process sandbox starts with process isolation. The extensions for namespaces and control groups (cgroups) require Linux.

## 3 Context and scope

The operator uses the `nexus` command-line interface (CLI). A client application uses the Rust software development kit (SDK) to submit workflows, read status, or read broker records. The worker processes are in the Nexus system boundary.

```mermaid
C4Context
    title Nexus system context
    Person(operator, "Operator", "Starts processes and checks run status.")
    System_Ext(application, "Client application", "Submits work or reads broker records.")
    System(nexus, "Nexus", "Stores state and runs durable workflows.")
    Rel(operator, nexus, "Operates and inspects", "Nexus CLI")
    Rel(application, nexus, "Submits workflows and reads results", "Rust SDK")
    UpdateLayoutConfig($c4ShapeInRow="2")
```

The local interface gives access to the embedded key-value store through `nexus kv`. The remote interface uses versioned messages over framed Transmission Control Protocol (TCP). Pilot and RepoLens are possible client applications after the replicated deployment.

## 4 Solution strategy

The embedded store keeps byte keys and values. A single writer per data directory puts changes in order. The writer saves each atomic batch as one record in a versioned write-ahead log (WAL). It synchronizes the record to disk before it reports success. On open, it checks complete records and rebuilds the index in memory. It truncates an incomplete final record. A checksum error in a complete record stops recovery and returns an error.

The broker keeps records in topic partitions. It saves each new record and the next partition offset in the same batch. A reader can start at a specified offset. Each consumer group stores its own committed offset for each partition. Group assignment determines which members read the partitions. The first broker deployment uses one topic and one partition.

The queue stores tasks, attempt states, and results. The scheduler selects tasks by priority, worker eligibility, and available capacity. The worker runs registered handlers. The workflow crate saves the workflow definition and events that record changes to a run. The coordinator moves tasks and results between the queue and the workflow engine.

The same coordinator roles apply in the local and remote modes. The remote mode adds worker registration, heartbeats, and lease renewal. Tokio supplies the asynchronous runtime. Serde supplies message serialization. The replicated mode uses Raft to order changes to the broker, queue, and workflows.

## 5 Building block view

This view shows the remote mode with one coordinator. The coordinator and workers use different modes of the `nexus` executable. The coordinator opens the embedded store in its data directory. The SDK runs in the client application.

```mermaid
C4Container
    title Nexus containers in remote worker mode
    Person(operator, "Operator")
    System_Ext(application, "Client application", "Uses the Rust SDK.")
    System_Boundary(nexus, "Nexus") {
        Container(cli, "Nexus CLI", "Rust process", "Starts services and reads run status.")
        Container(coordinator, "Coordinator", "Rust process", "Runs the broker, queue and workflow engine.")
        Container(worker, "Worker", "Rust process", "Runs registered task handlers.")
        ContainerDb(store, "Embedded store", "Local disk", "Keeps the WAL and durable state.")
    }
    Rel(operator, cli, "Uses", "Terminal")
    Rel(application, coordinator, "Submits workflows and reads records", "Framed TCP")
    Rel(cli, coordinator, "Reads run status", "Framed TCP")
    Rel(worker, coordinator, "Claims tasks and returns results", "Framed TCP")
    Rel(coordinator, store, "Reads and saves state", "File I/O")
    UpdateLayoutConfig($c4ShapeInRow="2")
```

### Rust crates

| Crate | Responsibility |
| --- | --- |
| `nexus-storage` | Owns the data directory, the WAL, the index in memory, atomic batches, ordered prefix scans, and compaction. |
| `nexus-broker` | Owns topics, partitions, record replay, group assignment, and committed offsets. |
| `nexus-queue` | Owns runnable tasks, leases, acknowledgments, retry deadlines, and results. |
| `nexus-scheduler` | Selects eligible tasks and limits dispatch to available worker capacity. |
| `nexus-worker` | Maps task types to handlers and limits the number of concurrent tasks. |
| `nexus-workflow` | Validates workflow graphs and owns events, replay, checkpoints, and durable timers. |
| `nexus-server` | Runs the coordinator and connects the storage, broker, task, and workflow crates. |
| `nexus-protocol` | Defines the versioned request and response types. |
| `nexus-transport` | Manages TCP connections, message frames, and request timeouts. |
| `nexus-cluster` | Tracks coordinator and worker membership and monitors heartbeats. |
| `nexus-consensus` | Implements Raft elections, log replication, and commit rules. |
| `nexus-sdk` | Gives Rust clients access to workflow and broker operations. |
| `nexus-cli` | Provides the `nexus` executable, local commands, and process entry points. |
| `nexus-observability` | Configures traces and metrics for the Nexus processes. |
| `nexus-sandbox` | Provides optional process isolation for handlers. |
| `nexus-cache` | Provides a standalone store in memory with time to live (TTL) and a capacity limit. |

The server calls the domain crates through their public interfaces. The broker, queue, workflow, and consensus crates use the storage crate. The scheduler uses the queue. The CLI connects the worker runtime to the coordinator. The SDK uses the protocol and transport crates. The cache is a separate library for data that can expire.

## 6 Runtime view

### Workflow recovery after a restart

Task B depends on task A. The coordinator records the result of task A before it gives a lease for task B. The coordinator exits while the first lease for task B is active.

```mermaid
sequenceDiagram
    participant U as Client
    participant C as Coordinator
    participant S as Embedded store
    participant W as Worker
    U->>C: Submit A then B
    C->>S: Save run and enqueue intent for A
    C-->>U: Return run ID
    C->>S: Enqueue A by task ID
    W->>C: Claim a task
    C->>S: Save lease for A
    C-->>W: Return task A and lease token
    W->>C: Report success for A
    C->>S: Save result for A
    C->>S: Save workflow event and enqueue intent for B
    C->>S: Enqueue B by task ID
    W->>C: Claim a task
    C->>S: Save first lease for B
    C-->>W: Return task B and lease token
    Note over C,S: Coordinator exits and restarts
    C->>S: Recover state and replay workflow events
    Note over C,S: First lease for B expires
    W->>C: Claim a task
    C->>S: Save new lease for B
    C-->>W: Return task B and new lease token
    W->>C: Report success for B
    C->>S: Save result for B
    C->>S: Save completion event for the run
```

The workflow engine saves each event and its enqueue intent in one atomic batch. The coordinator can send an intent more than once. The queue uses the same task ID to identify duplicate submissions. It keeps each result until the workflow engine records that result. The workflow engine applies each result once.

The queue saves the owner, token, and expiry time for each lease. After expiry, the queue can give the task a new lease. The queue verifies the lease and records the attempt result as one operation. It rejects a late result with an obsolete token. The attempt result determines whether the queue records a terminal result or a retry deadline. One task can have multiple attempts. A handler uses the stable task ID as an idempotency key for external changes.

### Workflow replay and timers

The coordinator checks the graph for cycles and invalid dependencies before it accepts the run. Each run keeps its own versioned workflow definition. A task can run when all its dependencies succeed. Independent tasks can run in parallel. The workflow engine applies events in order to recover the run state. A checkpoint saves this state and the last event position. The engine can load the checkpoint and apply the later events.

The workflow engine stores each timer deadline on disk. After a restart, the coordinator finds timers that are due. It records a timer event before it releases any task that waits for that timer.

## 7 Deployment view

| Mode | Process and storage layout |
| --- | --- |
| Local | The CLI starts the coordinator and local worker runtime on one host. The coordinator uses one data directory. |
| Remote workers | One coordinator owns the data directory. Independent worker processes connect to the coordinator over TCP. |
| Replicated coordinator | Three hosts each run one coordinator with a separate data directory. Workers and clients use the current leader. |

The diagram shows one valid state of the three-node deployment. Node A is the leader in this example.

```mermaid
C4Deployment
    title Nexus replicated coordinator deployment
    Deployment_Node(hostA, "Host A", "Coordinator host") {
        Container(nodeA, "Coordinator A", "Leader", "Has its own local data directory.")
    }
    Deployment_Node(hostB, "Host B", "Coordinator host") {
        Container(nodeB, "Coordinator B", "Follower", "Has its own local data directory.")
    }
    Deployment_Node(hostC, "Host C", "Coordinator host") {
        Container(nodeC, "Coordinator C", "Follower", "Has its own local data directory.")
    }
    Rel(nodeA, nodeB, "Replicates log entries", "Raft over TCP")
    Rel(nodeA, nodeC, "Replicates log entries", "Raft over TCP")
    UpdateLayoutConfig($c4BoundaryInRow="2")
```

Each node saves its Raft term, vote, and log entries. A node synchronizes changes to disk before it sends a response that depends on those changes. Raft uses two of the three nodes for a majority. When the leader becomes unavailable, the other nodes can elect a new leader if they can form a majority. [Raft paper](https://raft.github.io/raft.pdf)

Each node applies committed commands in log order. The leader puts IDs and timestamps in each command so all nodes apply the same values. Each node saves the new application state and its last applied log index in one atomic batch. On restart, it applies committed entries that follow that index. The leader reports success for a write after the command commits and the local node applies it.

## 8 Crosscutting concepts

### Data integrity

The store checks record lengths and checksums before it applies a WAL record. Compaction writes the live state to a replacement file. The store synchronizes the replacement file before it replaces the active file. It then synchronizes the parent directory. The store uses one writer during this operation. The deployment requires a local file system with the required file replacement and disk synchronization behavior.

### Trust boundaries

The CLI checks input before it opens a data directory. The transport checks the message version and frame length before it processes the payload. The coordinator checks permissions for each remote operation. In particular, a worker can change only the lease that it owns. Connections across a trust boundary require TLS and peer authentication. Logs use identifiers and error codes in place of credentials and task payloads.

### Capacity and diagnostics

The scheduler stops dispatch when a worker has no free slots. The worker reports its availability. The queue uses the expiry time of a lease to determine when a lost worker's task can run again. Blocking disk operations run outside asynchronous executor threads. The Nexus processes report traces for requests and tasks. Metrics include queue depth, retry counts, expired leases, worker capacity, and the current Raft term.

## 9 Architecture decisions

These decisions describe the proposed design before implementation.

| Decision | Reason |
| --- | --- |
| Use an embedded WAL and an index in memory. | The same store provides atomic writes and ordered scans to the broker, queue, and workflow engine. |
| Give the broker and queue separate interfaces. | Broker records can be read again by multiple groups. Queue tasks have attempts, lease owners, and terminal results. |
| Use an atomic batch for each workflow event and its enqueue intent. | The coordinator can repeat delivery after a crash. The stable task ID makes repeated delivery safe. |
| Use a fixed Raft cluster only in the replicated mode. | The local mode verifies storage and execution recovery before the system adds a network and a majority. |

## 10 Quality requirements

| Scenario | Expected result |
| --- | --- |
| A process sets a key and exits. A new `nexus kv` process opens the same directory. | `get` returns the saved value. After `delete`, a new process reports that the key is absent. |
| The final WAL batch is incomplete. | A new process recovers earlier changes. It applies none of the incomplete batch. |
| A complete WAL record fails its checksum check. | The store returns an error and leaves the file available for diagnosis. |
| The store stops during compaction. | A new process opens a complete copy of the live data. |
| Two consumer groups read one partition. One group saves a different offset from the other. | Both groups read in partition order. Each group resumes at its own saved position. |
| All worker slots are in use. A task fails and has a retry deadline. | The scheduler waits for a free slot. It gives the task a new lease only when the retry deadline has passed. |
| The coordinator stops after task A succeeds and while task B has a lease. | The run keeps A's result. The coordinator can issue a new lease for B after the old lease expires. |
| A timer becomes due while the coordinator is offline. | After restart, the coordinator records the timer event and releases eligible work once. |
| A remote worker disconnects. Its old result arrives after reassignment. | The new worker can finish the task. The coordinator rejects the old lease token. |
| One node of the Raft cluster is isolated from the other two. | Writes to the isolated node time out or return an error. The majority can commit new writes. The nodes agree after the link returns. |

Benchmarks measure storage write throughput and recovery time, broker throughput, and workflow completion time.

## 11 Risks and technical debt

| Item | Design consequence |
| --- | --- |
| A task attempt can change an external system before it saves a result. | A handler needs an idempotency key for an external change that it can repeat. |
| Each host supplies a clock used for timer and lease deadlines. | The replicated implementation needs a clock policy and tests for clock changes during failover. |
| WAL records, broker records, and workflow events accumulate. | The store has a compaction design. Broker and workflow history retention need separate limits. |
| A link failure can leave a coordinator with old state. | The remote read interface needs a consistency contract for the replicated mode. |

Resource-aware placement and autoscaling follow the replicated coordinator. The cache and sandbox can be delivered independently of workflow recovery.

## 12 Glossary

| Term | Meaning |
| --- | --- |
| Directed acyclic graph (DAG) | A graph of tasks and their dependencies with no cycle. |
| Enqueue intent | A saved request to add a task to the queue. |
| Idempotency key | An ID that allows a receiver to recognize a repeat of the same operation. |
| Lease | Permission for one worker to run one task attempt until a deadline. |
| Offset | A record position in one broker partition. |
| Raft log | The ordered list of commands that coordinator nodes replicate. |
| WAL | The local file that the storage engine writes before it reports a saved change. |

The document structure follows arc42. The context, container, and deployment diagrams use the C4 model and Mermaid. [arc42 overview](https://arc42.org/overview/) · [C4 diagram guide](https://c4model.com/diagrams) · [Mermaid C4 syntax](https://mermaid.js.org/syntax/c4.html)
