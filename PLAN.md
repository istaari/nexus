# Nexus Rust workspace initialization plan

Nexus is a first-principles distributed systems project that culminates in a durable workflow engine. Start with a single process and an embedded key-value store, build a persistent broker and task runtime on top, then distribute execution and replicate coordinator state. Each module is a separate Cargo crate and joins the workspace when its first usable feature lands.

The first working milestone is `nexus kv`. It can write a value to disk, read it from a fresh process, and recover after an interrupted write. The first end-to-end milestone is a two-task workflow that resumes after the coordinator exits midway through the run.

## Crate boundaries

| Crate | Responsibility | Direct Nexus dependencies |
| --- | --- | --- |
| `nexus-storage` | Embedded key-value store, write-ahead log (WAL), recovery, and compaction | — |
| `nexus-broker` | Retained records, topic partitions, replay, and consumer-group offsets | `storage` |
| `nexus-queue` | Runnable tasks, leases, acknowledgements, retry deadlines, and durable outcomes | `storage` |
| `nexus-scheduler` | Task priority, worker eligibility, capacity, and backpressure | `queue` |
| `nexus-worker` | Handler registry and bounded concurrent execution of assigned work | — |
| `nexus-workflow` | DAG validation, event application, replay, checkpoints, and durable timers | `storage` |
| `nexus-server` | Coordinator that connects storage, the task runtime, and workflows. Adds remote endpoints and replication as those phases land. | `storage`, `queue`, `scheduler`, `workflow`, then `broker`, `protocol`, `transport`, `cluster`, `consensus`, `observability` as integrated |
| `nexus-protocol` | Versioned request and response types for the wire | — |
| `nexus-transport` | Framed TCP connections, request timeouts, and connection handling | `protocol` |
| `nexus-cluster` | Node and worker membership, heartbeats, and liveness tracking | — |
| `nexus-consensus` | Raft elections, log replication, and commit decisions | `storage` for durable Raft state |
| `nexus-sdk` | Rust client for submitting workflows, reading status, and consuming broker records | `protocol`, `transport` |
| `nexus-cli` | The `nexus` binary for local commands and launching coordinator and worker processes | `storage` initially, then `server`, `worker`, `sdk`, `protocol`, `transport` |
| `nexus-observability` | Shared tracing and metrics setup for the binaries and coordinator | — |
| `nexus-sandbox` | Process isolation and, later, Linux namespaces and cgroups | — |
| `nexus-cache` | Standalone in-memory key-value store with TTL and bounded eviction | — |

Dependency names in the last column omit `nexus-`. The broker owns replayable streams and the queue owns the lifecycle of executable tasks. Both use the same storage primitives. Cluster membership tracks availability, while Raft decides which coordinator can commit replicated state. The CLI connects the worker runtime to the coordinator locally or over the wire. Keep storage internals such as the WAL codec and index as Rust modules within `nexus-storage`.

## Bootstrap the workspace

1. From the repository root, initialize Git if needed and create two crates.

   ```sh
   git init
   cargo new --lib --edition 2024 --vcs none crates/nexus-storage
   cargo new --bin --edition 2024 --vcs none crates/nexus-cli
   ```

2. Add a virtual `Cargo.toml` at the repository root.

   ```toml
   [workspace]
   members = ["crates/nexus-storage", "crates/nexus-cli"]
   resolver = "3"

   [workspace.package]
   edition = "2024"
   version = "0.1.0"

   [workspace.dependencies]
   nexus-storage = { path = "crates/nexus-storage" }
   ```

3. Use `edition.workspace = true` and `version.workspace = true` in each member manifest. Add `nexus-storage.workspace = true` under the CLI crate's `[dependencies]`. Add the following to `crates/nexus-cli/Cargo.toml` to name the executable `nexus`.

   ```toml
   [[bin]]
   name = "nexus"
   path = "src/main.rs"
   ```

4. Use stable Rust with `rustfmt` and Clippy. Commit the root `Cargo.lock`, ignore `/target/`, and keep local engine data in a directory supplied by the caller. Run the workspace checks locally and in CI.

   ```sh
   cargo fmt --all -- --check
   cargo clippy --workspace --all-targets -- -D warnings
   cargo test --workspace
   ```

## Implementation milestones

### 1. Recoverable storage

Build a single-writer byte-oriented store with `get`, `set`, and `delete`. Keep an in-memory index rebuilt from a versioned, checksummed append-only WAL. Write each atomic batch as one WAL record, sync it before reporting success, and replay complete records on open. Truncate an incomplete final record and report checksum failures in complete records. Add atomic batches and ordered prefix scans before the broker. Add compaction once recovery works, and verify reopening after interruption at each replacement step.

The first CLI commands are `nexus kv --db <dir> set <key> <value>`, `get <key>`, and `delete <key>`. A smoke test launches a fresh process for each command. Storage tests cover reopen, deletion, partial final records, checksum errors, and batch atomicity.

### 2. Persistent broker

Start with one topic and one partition. Assign monotonic offsets within a partition and persist each record and its next offset in one storage batch. Add reads from a given offset, committed offsets for consumer groups, multiple partitions, and group assignment incrementally. Verify ordering within a partition, replay after restart, and independent progress for two groups.

### 3. Local task execution

Add the queue, scheduler, worker, and server crates. Persist task state, retry deadlines, lease expiry, and terminal outcomes. A worker acknowledges an attempt with its lease token, which lets the queue reject a late acknowledgement after reassignment. The scheduler dispatches against bounded worker capacity. Tokio can provide the runtime and bounded channels, with synchronous disk work kept off the async executor. Test capacity, retries, duplicate submissions, and reclaiming an expired lease.

### 4. Durable workflows

Add the workflow crate. Store a versioned DAG with each run, validate it on submission, and derive state by applying recorded events. Begin with a two-task dependency and add parallel branches, durable timers, and checkpoints once replay works. Atomically record each workflow event with its pending enqueue intent. Have the coordinator retry delivery with a stable task ID, and retain task outcomes until workflow state has applied them idempotently.

Demonstrate recovery by completing task A, stopping the coordinator while task B is in flight, and restarting against the same data directory. Replay should preserve A's completion and recover B after its lease expires. Task execution has at-least-once semantics. Handlers that create external side effects use a stable idempotency key across attempts.

### 5. Remote workers and clients

Add protocol, transport, cluster, and SDK crates. Run one coordinator and two worker processes over length-prefixed TCP with serialized messages. Introduce worker registration, heartbeats, lease renewal, and request timeouts. Verify that disconnecting a worker leads to reassignment and that delayed results from its old lease are rejected. Add client commands to submit a workflow and inspect its status.

### 6. Replicated coordinator

Add Raft for a fixed three-node cluster. Persist terms, votes, and log entries. Implement election, log conflict repair, and majority commit. Route broker appends, task leases, and workflow transitions through the replicated log and apply committed commands in order. Put chosen IDs and timestamps in replicated commands so each node makes the same state changes. Persist the applied log index with those changes so restart can resume application safely. Verify failover with a majority, write timeouts in an isolated minority, and convergence after a partition heals.

### 7. Diagnostics and extensions

Instrument services as they land and give `nexus-observability` ownership of shared tracing and metrics initialization when multiple processes need it. Benchmark storage writes and recovery, broker throughput, and workflow completion using benches in the owning crates. Add the standalone TTL cache and process sandbox as later milestones. Start sandboxing with processes, then test namespace and cgroup support on Linux. Resource-aware placement, autoscaling, and Pilot or RepoLens integration follow the replicated coordinator.

## Build and reuse

Implement the WAL and recovery rules, broker offsets, task leasing, workflow replay, and Raft logic in Nexus. Reuse the Rust standard library for files and networking primitives, Tokio for async I/O, Serde for message serialization, and established libraries for checksums and TLS when those capabilities enter the project.
