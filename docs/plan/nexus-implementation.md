# Nexus implementation plan

## Goal and scope

Build Nexus as a Rust workspace with one crate for each of the 16 components. First, an operator can write data with `nexus kv` and read it after a restart. The next milestones add durable workflows, remote workers, and a coordinator that can continue with two of three Raft nodes. [Nexus architecture](../ARCHITECTURE.md)

- The repository contains architecture and design documents. The Rust workspace and its crates are planned work.
- Use stable Rust, edition 2024, and a Cargo workspace. Add each crate with its first verified behavior. [Rust guidelines](../../RUST.md)
- Use the current template for each technical design document. Before the related code task, record significant decisions and link them from the design. [Technical design template](../../SPEC.md) · [Architecture decision record template](../../ADR.md)
- Task execution permits repeated attempts. Use a stable task ID for handlers that must prevent duplicate changes to external systems.
- The initial replicated deployment has three fixed voting nodes. Replicated read guarantees and clock behavior during failover require decisions in Phase 6.
- Broker history, workflow history, and the Raft log use the first-version retention rules in their designs. Resource-aware placement, autoscaling, and external integrations follow the initial delivery. [Broker design](../specs/nexus-broker.md#design) · [Workflow design](../specs/nexus-workflow.md#design) · [Consensus design](../specs/nexus-consensus.md#design)

## How it works

The example workflow has two tasks. Task B depends on task A. The operator checks that the coordinator can finish the run after it stops during task B.

| Step | What happens | Build with |
| --- | --- | --- |
| Submit the run | The coordinator saves the graph and its request to enqueue task A. | [Tasks 14 and 15](#phase-4--durable-workflows) |
| Execute task A | A worker receives a lease. The queue saves the result. The workflow records it and makes task B eligible. | [Tasks 10 to 13](#phase-3--local-task-execution) · [Task 15](#phase-4--durable-workflows) |
| Stop during task B | The coordinator restarts and recovers the run. The old lease expires, so it can give task B a new lease. | [Task 18](#phase-4--durable-workflows) |
| Run on separate processes | A client submits the same graph to a coordinator. Two remote workers claim tasks and return results. | [Tasks 24 to 27](#phase-5--remote-workers-and-clients) |
| Recover after leader loss | In the three-node deployment, the new leader continues from the committed workflow and queue state. | [Tasks 32 and 33](#phase-6--replicated-coordinator) |

## Implementation phases

### Phase 1 — Project setup and recoverable storage

**Done when** A separate `nexus kv` process can read an earlier write. The store recovers interrupted writes and compaction.

- [ ] **Task 1** Set up the Nexus project. Add a root `Cargo.toml` with Rust edition 2024 and resolver 3. Create `nexus-storage` as a library and `nexus-cli` with the `nexus` binary target. Select stable Rust with `rustfmt` and Clippy in `rust-toolchain.toml`. Generate `Cargo.lock` and add `/target/` to `.gitignore`.
  - **Depends on** None.
  - **Verify** Run `cargo metadata --no-deps` and confirm the two crates and the `nexus` binary target. Run `cargo build --workspace --locked` and confirm that Cargo builds both crates.
- [ ] **Task 2** Record the storage and broker decisions that fix the file format, atomic write boundary, and offset semantics. [Storage design](../specs/nexus-storage.md) · [Broker design](../specs/nexus-broker.md)
  - **Depends on** None.
  - **Verify** Check that the records state the choices and consequences. Check their links from the two designs.
- [ ] **Task 3** Implement the exclusive writer, version 1 write-ahead log (WAL), index, atomic batches, and ordered prefix scans in `nexus-storage`.
  - **Depends on** Tasks 1 and 2.
  - **Verify** Confirm exclusive open, byte-order paging, and all-or-none visibility of a batch. Check a version 1 record fixture.
- [ ] **Task 4** Recover complete WAL records on open and truncate an incomplete final record. Report an error for a complete corrupt record.
  - **Depends on** Task 3.
  - **Verify** Reopen stores with partial headers, partial payloads, and checksum errors. Check the result for each case.
- [ ] **Task 5** Implement compaction with a synchronized replacement WAL and atomic file replacement under the writer lock.
  - **Depends on** Task 4.
  - **Verify** Interrupt compaction before and after file replacement. Compare the entries after each reopen.
- [ ] **Task 6** Add `nexus kv --db <dir>` with `set`, `get`, and `delete`. [CLI design](../specs/nexus-cli.md)
  - **Depends on** Task 4.
  - **Verify** Run each command in a new process. Confirm exact value bytes and separate exit codes for invalid input, absent keys, and operation errors.

### Phase 2 — Persistent broker

**Done when** Consumers can replay partition records and two consumer groups can resume from different committed offsets.

- [ ] **Task 7** Add `nexus-broker` with append and bounded replay. Start with one partition, then add multiple partitions with independent offsets. [Broker design](../specs/nexus-broker.md)
  - **Depends on** Task 4.
  - **Verify** Interrupt an append and reopen the store. Confirm that the record and its partition head recover together. Check ordering across paged reads.
- [ ] **Task 8** Add durable group offsets and partition assignments. Check the current assignment when a member commits an offset.
  - **Depends on** Task 7.
  - **Verify** Restart two groups at different offsets. Change an assignment and confirm that a commit with the old assignment ID returns an error.

### Phase 3 — Local task execution

**Done when** A local coordinator gives ready tasks to workers within their capacity. The queue recovers expired leases and retry deadlines.

- [ ] **Task 9** Record the local execution and workflow decisions for lease ownership, stable task IDs, and durable delivery of intents and results.
  - **Depends on** None.
  - **Verify** Check that the decisions state the retry and duplicate-delivery rules. Link them from the queue, workflow, and server designs. [Queue design](../specs/nexus-queue.md) · [Workflow design](../specs/nexus-workflow.md) · [Server design](../specs/nexus-server.md)
- [ ] **Task 10** Implement `nexus-queue` state transitions for task submission, lease grant and renewal, result acknowledgment, expiry, and retry.
  - **Depends on** Tasks 4 and 9.
  - **Verify** Check duplicate submission, exact expiry boundaries, late results after reassignment, repeated acknowledgment, and recovery of a pending terminal result.
- [ ] **Task 11** Implement `nexus-scheduler` selection by eligibility, priority, and task ID order. [Scheduler design](../specs/nexus-scheduler.md)
  - **Depends on** Task 10.
  - **Verify** Check a full worker, equal priorities, and the case where the only eligible task is on a later scan page.
- [ ] **Task 12** Implement the `nexus-worker` handler registry and slot lifecycle. [Worker design](../specs/nexus-worker.md)
  - **Depends on** Tasks 1 and 9.
  - **Verify** Limit a worker to one slot. Confirm that the slot stays reserved while its result is pending and becomes available after the host releases it.
- [ ] **Task 13** Add `nexus-server` and connect a local worker host. Serialize capacity checks and writes. Run blocking storage work outside asynchronous executor threads.
  - **Depends on** Tasks 11 and 12.
  - **Verify** Run the coordinator with concurrent claims for one slot. Confirm one lease and verify recovery when the claim response is lost.

### Phase 4 — Durable workflows

**Done when** A two-task workflow resumes after the coordinator stops during the second task. It also recovers due timers and replays from a checkpoint.

- [ ] **Task 14** Add `nexus-workflow` graph validation and the event reducer. Save the versioned definition and replay run state from its events.
  - **Depends on** Tasks 4 and 9.
  - **Verify** Reject cycles and unknown dependencies. Confirm that replay gives the same state after a task result, including blocked dependent tasks.
- [ ] **Task 15** Connect workflow enqueue intents and terminal queue results through the coordinator. Save each workflow event and its intents in one batch.
  - **Depends on** Tasks 13 and 14.
  - **Verify** Stop after queue submission and before intent acknowledgment. Then stop after a queue result and before workflow application. Verify one task and one applied result after restart.
- [ ] **Task 16** Add durable timers and submit due timer events through the coordinator.
  - **Depends on** Task 15.
  - **Verify** Advance the test clock while the coordinator is stopped. Restart and confirm one timer event and one request to enqueue the task.
- [ ] **Task 17** Add checkpoints at known event positions and replay the events that follow each checkpoint.
  - **Depends on** Task 14.
  - **Verify** Compare full replay and checkpoint replay for the same run. Confirm that each gives the same state and event position.
- [ ] **Task 18** Run the A-to-B recovery scenario through the coordinator's local interface in a process test.
  - **Depends on** Tasks 15, 16, and 17.
  - **Verify** Stop the process after A completes and B receives a lease. Reopen the same data directory. Confirm that A stays complete and B finishes with a new lease.

### Phase 5 — Remote workers and clients

**Done when** The CLI and Rust client can use a remote coordinator. Two worker processes can run tasks and recover from a lost worker.

- [ ] **Task 19** Record the initial wire format, connection limits, protocol compatibility, and peer authentication decisions.
  - **Depends on** None.
  - **Verify** Link the records from the protocol and transport designs. Confirm that each record defines behavior at its trust boundary. [Protocol design](../specs/nexus-protocol.md) · [Transport design](../specs/nexus-transport.md)
- [ ] **Task 20** Implement the version 1 JSON codec and typed requests, responses, and errors in `nexus-protocol`.
  - **Depends on** Tasks 1 and 19.
  - **Verify** Run fixtures for all message families. Reject an unknown version, missing fields, and a response with both a result and an error.
- [ ] **Task 21** Add `nexus-transport` with length-prefixed TCP, bounded frames, exchange deadlines, and Transport Layer Security (TLS) for remote connections.
  - **Depends on** Task 20.
  - **Verify** Test split frames, excessive lengths, late replies, cancellation, and an untrusted peer. Confirm that a timed-out exchange closes its connection.
- [ ] **Task 22** Add `nexus-cluster` registration, worker sessions, heartbeat expiry, and peer status. [Cluster design](../specs/nexus-cluster.md)
  - **Depends on** Tasks 1 and 19.
  - **Verify** Advance a test clock through session expiry. Confirm that a new session restores availability and that the old session returns an error.
- [ ] **Task 23** Connect authorized workflow, broker, and worker operations to the coordinator's remote listener.
  - **Depends on** Tasks 8, 15, 21, and 22.
  - **Verify** Connect clients and workers with the applicable roles. Confirm that a caller with the wrong role leaves the requested state unchanged.
- [ ] **Task 24** Add `nexus-sdk` with workflow and broker operations, response correlation, and typed connection and write outcomes. [SDK design](../specs/nexus-sdk.md)
  - **Depends on** Task 21.
  - **Verify** Check a response with the wrong request ID. Drop a write response after a possible send and confirm that the client reports an unknown result.
- [ ] **Task 25** Add the CLI service modes and workflow commands. Connect the worker mode to registration, claims, renewal, handler execution, and result reporting.
  - **Depends on** Tasks 23 and 24.
  - **Verify** Submit and inspect a workflow with the CLI. Drop an acknowledgment response and confirm that a repeated report uses the saved handler result.
- [ ] **Task 26** Add `nexus-observability` and connect trace and metric initialization to the coordinator and worker processes. [Observability design](../specs/nexus-observability.md)
  - **Depends on** Task 25.
  - **Verify** Inspect correlated request and task events. Check retry and expiry counters and confirm that task payloads stay outside diagnostic output.
- [ ] **Task 27** Verify one remote coordinator with two worker processes and a broker client.
  - **Depends on** Tasks 18, 25, and 26.
  - **Verify** Disconnect one worker during a task. Confirm reassignment and rejection of the old token. Read broker records and resume from a committed group offset.

### Phase 6 — Replicated coordinator

**Done when** Three coordinator nodes recover from leader loss. The majority continues to write, and reads and deadlines follow their recorded policies.

- [ ] **Task 28** Record the fixed Raft membership, durable consensus state, and atomic application rules. [Consensus design](../specs/nexus-consensus.md)
  - **Depends on** None.
  - **Verify** Check that the decision records define consensus state ownership, application state ownership, and the independent rules for commit and application.
- [ ] **Task 29** Add `nexus-consensus` elections with persistent term and vote. Check candidate log freshness and step down on a higher term.
  - **Depends on** Tasks 4, 20, and 28.
  - **Verify** Use three nodes with controlled timers. Confirm one leader per term, durable votes across restart, and rejection of a stale candidate log.
- [ ] **Task 30** Add Raft append, conflict repair, majority commit, and ordered delivery of committed entries.
  - **Depends on** Task 29.
  - **Verify** Isolate a leader in a three-node simulation. Confirm that a new write stays uncommitted. Elect a new leader and verify convergence after reconnect.
- [ ] **Task 31** Select and record the replicated read consistency and deadline clock policies. State the permitted behavior during leader loss, clock skew, and backward clock changes.
  - **Depends on** Task 28.
  - **Verify** Link both decisions from the server design. Check that each decision includes an observable failover scenario and expected result.
- [ ] **Task 32** Connect Raft to the coordinator mutation path. Apply committed commands in order and save the applied index with each application change. Start each node through `nexus serve` with fixed membership and a separate data directory.
  - **Depends on** Tasks 27 and 30.
  - **Verify** Kill the leader after commit and before reply. Confirm that the new leader recovers the change. Restart a follower during application and check its saved index and state.
- [ ] **Task 33** Apply the recorded read and clock policies to replicated status, leases, and timers. Verify the full workflow during coordinator failover.
  - **Depends on** Tasks 31 and 32.
  - **Verify** Run the recorded partition and clock scenarios. Confirm that results match both policies and that the surviving majority completes a workflow.

### Phase 7 — Extensions and performance checks

**Done when** The standalone cache and sandbox meet their design checks. Benchmarks record a reproducible baseline for the core system.

- [ ] **Task 34** Add `nexus-cache` with time to live (TTL), bounded entries, and oldest-first eviction. [Cache design](../specs/nexus-cache.md)
  - **Depends on** Task 1.
  - **Verify** Use a monotonic test clock. Check exact expiry, replacement at capacity, and removal of expired entries before eviction of live entries.
- [ ] **Task 35** Add the basic process profile in `nexus-sandbox` and connect it to the worker host. Record its trust boundary first. [Sandbox design](../specs/nexus-sandbox.md)
  - **Depends on** Task 12.
  - **Verify** Confirm that the approved environment reaches the child. Check termination and cleanup on timeout, cancellation, and output overflow.
- [ ] **Task 36** Add the Linux namespace and control group profile. Record its required controls and setup failure behavior before implementation.
  - **Depends on** Task 35.
  - **Verify** On Linux, check the configured limits and cleanup. Cause profile setup to fail and confirm that the handler does not start.
- [ ] **Task 37** Measure storage writes and recovery, broker append and replay, and workflow completion time in the owning crates.
  - **Depends on** Tasks 5, 8, and 18.
  - **Verify** Run the benchmarks with documented workload, data size, and disk synchronization settings. Record the commands and baseline results.

## Acceptance checks

| ID | Acceptance criterion | Verified by | Status |
| --- | --- | --- | --- |
| AC-001 | A new CLI process reads a saved value and reports absence after deletion. | Task 6 process checks | Pending |
| AC-002 | The store recovers an incomplete write and an interrupted compaction. A complete corrupt record returns an error. | Tasks 4 and 5 recovery checks | Pending |
| AC-003 | Consumer groups resume from their own offsets and an old assignment ID returns an error. | Task 8 broker checks | Pending |
| AC-004 | Workers stay within capacity and the queue enforces lease and retry deadlines. | Tasks 10 to 13 task runtime checks | Pending |
| AC-005 | A two-task workflow recovers after restart. Repeated handoffs create one outcome and timers fire once. | Tasks 15 to 18 workflow checks | Pending |
| AC-006 | Remote calls enforce peer identity, role permissions, and message bounds. | Tasks 20, 21, and 23 boundary checks | Pending |
| AC-007 | A lost worker's task can complete on another worker. Diagnostics show the relevant attempts without exposing the payload. | Tasks 26 and 27 process checks | Pending |
| AC-008 | An isolated Raft minority cannot commit. The majority can elect a leader and complete work. Nodes converge after reconnect. | Tasks 30, 32, and 33 failover checks | Pending |
| AC-009 | Replicated reads, lease expiry, and timers follow the recorded policies during failover. | Task 33 policy checks | Pending |
| AC-010 | The cache enforces expiry and capacity. The sandbox cleans up children and enforces the selected profile. | Tasks 34 to 36 extension checks | Pending |
| AC-011 | Core benchmark baselines and their repeatable commands are available. | Task 37 benchmark run | Pending |

## Definition of done

All task checks and acceptance checks pass. Mark each task complete after its check passes. Record the result of each acceptance check. Update the affected technical designs, decision records, and operator instructions.

Run the full workspace checks before each phase is complete. Use the component design to select its tests. Use controlled clocks and process stops for recovery checks. Run the Linux sandbox checks on a Linux host with the required controls.

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo check --workspace --all-targets
cargo test --workspace
```
