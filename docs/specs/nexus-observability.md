# nexus-observability technical design

## Purpose

`nexus-observability` provides common trace and metric configuration for Nexus processes. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart LR
    accTitle: Trace and metric data paths
    accDescr: Server and worker events pass through field validation before they reach the trace output. Runtime measurements feed a metrics reader.
    C[Coordinator and worker events] --> A[Approved trace fields]
    A --> L[Structured trace output]
    S[Queue, worker, and Raft measurements] --> M[Metric instruments]
    M --> O[Metrics reader]
```

## Interface

- A process initializes diagnostics at startup and selects the log level.
- The server and worker report request and task events. The coordinator supplies queue, worker, and Raft measurements.

| Interface | Contract |
| --- | --- |
| Initialize | Takes log level and trace output configuration. The executable owns process-wide initialization. |
| Record a trace event | Takes an event name, approved identifiers, outcome code, and optional duration. |
| Record a metric | Takes an instrument, a value, and bounded labels. The reader takes a snapshot for diagnosis. |

The first trace implementation uses Rust's `tracing` library. The CLI configures its subscriber once at startup. Library crates emit events through the shared configuration. The metrics reader has no role in command execution.

## Design

Traces use request, run, and task IDs to link related events. Trace fields can include event names, durations, and error codes. Diagnostic events use a list of permitted fields to protect credentials and task payloads.

Metrics include queue depth, available worker slots, retry counts, expired lease counts, and the current Raft term. Metric labels use values from a fixed set, such as an operation name or an error code. Benchmarks stay in the crates that own the operations they measure.

### Measurements and event scope

| Measurement | Instrument | Source |
| --- | --- | --- |
| Ready queue depth | Gauge | Current queue state. |
| Available slots | Gauge | Worker runtime or coordinator view, identified by a fixed process role label. |
| Task retries and lease expiries | Counters | Accepted queue transitions. |
| Current Raft term | Gauge | Local consensus state. |
| Request duration | Histogram in seconds | Monotonic elapsed time from request admission to response or error. |

The coordinator records a successful transition after application. In replicated mode, leader-side transition counters measure commands that the leader applies. A follower can report local apply duration and its current term. Metrics describe a process instance and reset at restart. Durable result inspection uses the coordinator state. [nexus-server](nexus-server.md) · [nexus-consensus](nexus-consensus.md)

Request IDs identify exchanges within their connection. Trace records use run IDs, task IDs, and attempt numbers to link events across processes. High-cardinality identifiers stay in trace fields. Structured error codes replace raw error text from untrusted requests and handlers. The trace path uses bounded resources when the sink is slow.

### Trace a task result

```mermaid
sequenceDiagram
    accTitle: Trace and metric event order
    accDescr: The worker reports its outcome. The coordinator emits a success event and updates measures only after durable application.
    participant W as Worker host
    participant C as Coordinator
    participant D as Durable store
    participant O as Observability
    W->>O: Record attempt result with task ID
    W->>C: Report result with lease token
    C->>D: Save accepted transition
    D-->>C: Durable result
    C->>O: Record accepted outcome and request duration
    C-->>W: Return saved disposition
```

If trace output is unavailable, diagnostics can be incomplete. The durable command result comes from application state. The design keeps store, broker, and workflow benchmarks independent of the trace sink.

## Verification

- Run one workflow and confirm that its request and task events have related IDs in the trace.
- Cause one retry and one lease expiry. Confirm that the applicable counters increase.
- Put a test secret in a task payload and report a handler error. Confirm that the diagnostic output has only permitted fields.
- Repeat an accepted attempt report. Confirm that each counter increases once for its state transition.
- Make the trace sink slow. Confirm that the command path uses bounded resources and remains independent of trace delivery.
- Restart the process. Confirm that metrics reset and that the run status is still available from durable state.
