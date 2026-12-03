# nexus-consensus technical design

## Purpose

`nexus-consensus` uses Raft to elect a leader and commit commands in a fixed cluster of three nodes. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart TD
    accTitle: Raft node and application boundary
    accDescr: The node exchanges vote and append messages with fixed peers. It persists Raft state and gives committed entries to the coordinator.
    P[Two configured peer nodes] <-->|Raft messages| R[Raft node]
    C[Local coordinator] <-->|Proposals and commits| R
    R --> S[(Local Raft store)]
    C --> A[(Local application store)]
```

## Interface

- The coordinator supplies timer events, peer messages, and commands for the leader to propose.
- The crate supplies outgoing Raft messages, leadership changes, and committed entries in log order. [nexus-protocol](nexus-protocol.md)

| Operation | Input and output |
| --- | --- |
| Receive a message | Takes an authenticated peer ID and a vote or append message. Returns responses and changes in role or commit position. |
| Advance a timer | Takes a timer event from the host. Can start an election or send a leader heartbeat. |
| Propose a command | Takes opaque command data at the leader. Returns a log position or a not-leader result. |
| Deliver committed entries | Supplies entries in index order above the application's last applied index. |

## Design

Each node saves its term, vote, and log entries on disk. The node votes for at most one candidate per term. It grants a vote only to a candidate whose log is at least as current as its own. It synchronizes changes to disk before it sends a response that depends on those changes. [nexus-storage](nexus-storage.md)

A follower checks the previous entry's index and term before it accepts new entries. It replaces a conflicting suffix of uncommitted entries when the prefix matches. The leader advances the commit index by counting replicas for an entry from its current term. Two nodes form a majority. This also commits the earlier entries in the log. The server saves the last applied index with application state. [nexus-server](nexus-server.md)

### State, election, and log repair

| State | Storage |
| --- | --- |
| Current term and vote | Persistent. A term change clears the previous vote before the node can vote in the new term. |
| Log entry | Persistent. Contains index, term, and command bytes. Index zero is the empty-log position. |
| Role and leader hint | In memory. A node restarts as a follower. A higher term makes a leader or candidate return to follower. |
| Commit position and peer progress | In memory. The leader keeps the matched and next index for each follower. |
| Applied index | Persistent in the application store. The application saves it in the same batch as the resulting state. |

A follower starts an election after a randomized timeout. The minimum election timeout exceeds the leader heartbeat interval. The candidate increases its term, votes for itself, and synchronizes both values before it sends vote requests. Voters compare the last log term first and the last index second. The candidate becomes leader with two votes for its current term. A current-term append from a leader returns a candidate to the follower role.

The leader sends append requests with the previous index and term. A prefix mismatch returns a failure. The leader moves the next index back and retries. A follower rejects requests from an older term. It saves compatible entries and any necessary suffix replacement before it acknowledges success. The follower limits commit to the smaller of the leader commit index and the last index matched by that request. It advances only if that limit exceeds its current commit index. A leader uses replication acknowledgments only for its current term.

### Commit and restart

```mermaid
sequenceDiagram
    accTitle: Raft majority commit
    accDescr: The leader and one follower save a current-term entry. The leader advances commit and tells peers the committed position.
    participant C as Coordinator
    participant L as Raft leader
    participant F as One follower
    C->>L: Propose command in current term
    L->>L: Append and synchronize local entry
    L->>F: Send append with previous index and term
    F->>F: Check prefix and synchronize entry
    F-->>L: Acknowledge matching index
    L->>L: Advance commit with two saved replicas
    L-->>C: Deliver committed entry
    L->>F: Send new commit position
```

A new leader commits an entry in its current term before it starts normal command admission. It can use an empty command for this purpose. A restarted node uses its saved applied index as the known committed lower bound. It learns a higher commit position from the leader or establishes one after it becomes leader. It delivers only the committed entries that follow the applied position.

During a partition, a minority cannot advance commit. On reconnect, the current leader repairs any conflicting suffix. The first design uses a fixed voter set and keeps the Raft log. The policy for log snapshots and truncation is open. [Raft paper](https://raft.github.io/raft.pdf)

## Verification

- Isolate the leader from the other two nodes. Give the isolated node a command. Confirm that the command stays uncommitted.
- Elect a leader in the majority and commit a different command. Restore the connection. Confirm that all three nodes agree on the committed log.
- Restart a node after it grants a vote. Confirm that it cannot grant a different vote in that term.
- Give a candidate an older log. Confirm that a voter with a newer log rejects the request.
- Replicate only prior-term entries to a majority. Confirm that commit advances after a current-term entry reaches the majority.
- Restart after application of a committed entry. Confirm that the node resumes after its saved applied position.
