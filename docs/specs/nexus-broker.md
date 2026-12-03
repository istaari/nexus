# nexus-broker technical design

## Purpose

`nexus-broker` saves records in topic partitions. A client can read a partition again from a specified record position. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart LR
    accTitle: Broker components and storage
    accDescr: The coordinator calls partition and group operations. Both use broker key spaces in the same embedded store.
    C[Coordinator] --> P[Partition operations]
    C --> G[Group operations]
    subgraph Broker[nexus-broker]
        P
        G
    end
    P --> R[(Partition records and offsets)]
    G --> O[(Assignments and group offsets)]
```

## Interface

- `append` adds a record to a topic partition and returns its offset.
- `read` returns a limited number of records from a specified offset, in partition order.
- A consumer can join a group, read its partition assignment, and commit its next read offset.

| Operation | Inputs and results |
| --- | --- |
| `append` | Topic, partition, and payload in. Assigned offset out. |
| `read` | Topic, partition, start offset, and limit in. Ordered records and the next read offset out. |
| `join_group` | Group and member IDs in. Current assignments with assignment IDs out. |
| `leave_group` | Group and member IDs in. Removes that member through an authorized request. |
| `commit_offset` | Group, member, partition, assignment ID, and next read offset in. Acceptance or a typed error out. |

An empty read at the end returns the same next read offset. An unknown partition or an offset beyond its end returns an error. A caller can replay records with an explicit start offset. Group commits track progress independently of reads.

## Design

The broker starts with one topic and one partition. It assigns offsets in increasing order within each partition. It saves the record and the next offset in one atomic batch. [nexus-storage](nexus-storage.md)

Each group saves one committed offset per partition. The committed offset identifies the next record to read. When a group has multiple members, the broker gives each partition one active assignment. Each commit must use the current assignment ID. A change of assignment makes the previous ID invalid.

### Keys and write ordering

| Record | Key identity | Value |
| --- | --- | --- |
| Partition head | Topic and partition | Next append offset, initially zero. |
| Record | Topic, partition, and offset | Payload bytes. |
| Group progress | Group, topic, and partition | Next read offset, initially zero. |
| Assignment | Group, topic, and partition | Member ID and assignment ID. |

Partition record keys use big-endian offsets so a prefix scan preserves order. The coordinator serializes the read of the head and the append batch. A bounded read stops at its record or response size limit.

The initial group design uses explicit join and leave operations. An authorized leave can remove a failed member. The coordinator orders members by ID and assigns partitions by partition number in round-robin order. It replaces affected assignments in one batch and gives each changed assignment a new ID. An empty group retains its committed offsets for the next member.

Offset commits check the current assignment and the partition head in the same serialized operation. A commit can advance to the current head or repeat the stored offset. A lower offset returns a conflict. Partition assignment and offset changes enter the Raft log in replicated mode. [nexus-server](nexus-server.md)

### Append and replay sequence

```mermaid
sequenceDiagram
    accTitle: Broker append and replay
    accDescr: The broker saves a record and advances the partition head atomically. A consumer reads and commits its next offset separately.
    participant P as Producer
    participant B as Broker
    participant S as Store
    participant C as Consumer
    P->>B: Append payload
    B->>S: Save record at offset n and head n plus 1
    S-->>B: Batch saved
    B-->>P: Return offset n
    C->>B: Read from offset n
    B-->>C: Return record and next offset
    C->>B: Commit next offset with assignment ID
    B->>S: Save group progress
```

A lost append response can leave a saved record. A producer that sends a new append can create a second record. A consumer commits after it processes records. If it stops before the commit, it can read those records again. The retention policy is open. The first broker keeps all records.

## Verification

- Append two records and reopen the store. Read both records in order from the first offset.
- Commit different offsets for two groups. After restart, confirm that each group starts at its own offset.
- Change a partition assignment. Confirm that the old member receives an error when it tries to commit an offset.
- Stop the coordinator during an append. Confirm that restart sees both the record and head change, or neither change.
- Read at the partition end and beyond it. Confirm the two documented results.
- Measure append and replay throughput separately. Record the payload size and disk synchronization settings.
