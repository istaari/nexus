# nexus-cluster technical design

## Purpose

`nexus-cluster` tracks coordinator nodes and active worker sessions. The coordinator uses worker status to decide where it can send work. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart TD
    accTitle: Worker and coordinator membership
    accDescr: Worker registration and heartbeats update session state. Session status informs the coordinator. Durable leases stay in the queue.
    W[Worker host] -->|Register and heartbeat| M[Worker session registry]
    M -->|Availability| C[Coordinator]
    C -->|Claim and renew| Q[(Durable queue leases)]
    P[Raft peer status] --> V[Peer status view]
    V -->|Diagnostics| C
```

## Interface

- A worker registers its ID, supported task types, and capacity. The coordinator returns a session ID.
- A heartbeat supplies the worker ID and session ID. The coordinator can read which workers are available.
- The coordinator can read peer status for diagnosis.

| Operation | Inputs and results |
| --- | --- |
| `register` | Authenticated worker ID, supported task types, and slot capacity. Returns a new session ID. |
| `heartbeat` | Worker ID, session ID, and current availability. Returns acceptance or a session error. |
| `worker_status` | Worker ID and current local time. Returns identity, supported types, capacity, and availability if active. |
| `peer_status` | Reads the most recent status for a configured peer. Consensus supplies this information. |

## Design

The crate keeps worker sessions in memory. It records the last valid heartbeat for each session. When the heartbeat deadline passes, the worker becomes unavailable for new leases. Registration starts a new session for that worker ID. A heartbeat for an old session returns an error.

After a coordinator restart or leader change, each worker registers again. The queue retains task leases and their deadlines on disk. Raft obtains its three voting members from fixed configuration. The crate uses peer heartbeats only for status. [nexus-queue](nexus-queue.md) · [nexus-consensus](nexus-consensus.md)

### Session state and time

| Field | Rule |
| --- | --- |
| Worker ID | Must match the authenticated caller. It identifies durable queue leases across sessions. |
| Session ID | New on each registration and unique across coordinator restarts. A previous session cannot become current again. |
| Capacity and task types | Come from registration. A heartbeat can report fewer free slots than the registered capacity. |
| Last accepted heartbeat | Uses the coordinator's monotonic clock. Heartbeats also serve as the initial availability signal after registration. |

The coordinator records its current local time at registration. A heartbeat updates the current session only before the session deadline. When that deadline passes, the worker must register again. The registry checks expiry when it reads status. A cleanup pass can remove expired entries.

```mermaid
stateDiagram-v2
    accTitle: Worker session state
    accDescr: Registration creates a current session. Heartbeats keep it active until its deadline. A new registration replaces it.
    [*] --> Active: Register
    Active --> Active: Valid heartbeat or new registration
    Active --> Expired: Session deadline reached
    Expired --> Active: Register new session
    Active --> [*]: Coordinator loses leadership or stops
```

An expired session stops new lease grants. A local session change does not end an existing task lease. After new registration, the queue still checks the worker ID, token, and lease deadline before it accepts a result. Heartbeat expiry and lease expiry therefore can occur at different times. [nexus-scheduler](nexus-scheduler.md) · [nexus-server](nexus-server.md)

## Verification

- Stop sending heartbeats for one worker. Confirm that it becomes unavailable after the deadline.
- Register the same worker again. Confirm that the old session cannot renew its worker status.
- Restart the coordinator. Confirm that new registrations restore worker status and that saved task leases keep their original deadlines.
- Test a heartbeat at the exact session deadline. Confirm that the worker must register again.
- Report availability above registered capacity. Confirm that the registry rejects the report.
- Stop a peer heartbeat. Confirm that the peer view changes and the Raft voter set stays fixed.
