# nexus-storage technical design

## Purpose

`nexus-storage` keeps byte keys and values in a local data directory. It supplies atomic writes and ordered reads to other Nexus crates. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart TD
    accTitle: Embedded store components
    accDescr: Callers use one store. The store serializes writes to the log and serves reads from its in-memory index.
    C[CLI or coordinator crates] --> S[Store API]
    subgraph Storage[nexus-storage]
        S --> W[Single writer]
        S --> I[Ordered index]
        W --> I
    end
    W --> L[(WAL file)]
    L -->|Replay on open| I
```

## Interface

- `open` takes a data directory and obtains an exclusive writer lock.
- `get` returns the value for a key or indicates that the key is absent. `scan_prefix` returns a limited number of entries in byte order.
- `write_batch` applies a list of key updates and deletions as one change. `compact` replaces the current log with the live entries.

| Operation | Contract |
| --- | --- |
| `open(directory)` | Holds a lock in a separate file for the lifetime of the store. A second opener receives a busy error. |
| `scan_prefix(prefix, after, limit)` | Reads in byte order after an optional exclusive cursor. An empty prefix scans the full index. |
| `write_batch(changes)` | Applies changes in list order. A read sees the state before or after the complete batch. |
| `compact()` | Rewrites live entries while the writer lock remains held. It preserves all logical keys and values. |

The storage API is synchronous. The coordinator runs file work on a dedicated blocking worker. It puts any read, check, and write sequence in the same serialized command. An atomic batch gives all-or-none writes but has no conditional update operation. [nexus-server](nexus-server.md)

## Design

The store saves each batch as one record in the write-ahead log (WAL). The record header contains a version and a length. A header checksum protects these fields. A separate checksum protects the payload. The store synchronizes the record to disk before it updates the index in memory and reports success.

On open, the store checks and applies complete records in order. It truncates an incomplete final record. It reports corruption if a complete record fails its checksum check. It returns an error for an unsupported version. If a write error leaves the result uncertain, the store requires recovery before it accepts more writes.

Compaction synchronizes a replacement file before it replaces the active WAL. The store then synchronizes the parent directory. The writer lock stays in effect during replacement.

### WAL format and file replacement

The version 1 header uses big-endian integers. The checksum uses IEEE CRC-32. The record length counts only payload bytes.

| Part | Contents |
| --- | --- |
| Header | The four ASCII bytes `NXWL`, a 16-bit version, a 32-bit length, a 32-bit payload checksum, and a 32-bit header checksum. |
| Header checksum | Covers the preceding header fields, including the payload checksum. |
| Payload | A 32-bit operation count. Each operation has a one-byte tag and a length-prefixed key. A put also has a length-prefixed value. |

The operation tag is `0x01` for a put and `0x02` for a delete. The key and value lengths are 32-bit byte counts. The operation count and lengths describe the full payload. A length outside a bound, an unknown tag, or extra payload bytes returns a format error.

The reader checks header integrity before it trusts the length. It checks configured size limits before it allocates memory. Only a short final header or a short payload after a valid header counts as an incomplete tail. A complete invalid record stops recovery at its file offset. On creation, the store synchronizes the new WAL and its parent directory before it accepts writes.

Compaction writes a new log in the same directory. It divides live entries into batches within the WAL size limit. After it synchronizes the new file, it renames the file over the active WAL. It synchronizes the directory and uses the replacement file for subsequent writes. A temporary file left before replacement has no role in recovery.

### Write and recovery sequence

```mermaid
sequenceDiagram
    accTitle: Atomic write and recovery
    accDescr: The store synchronizes a full batch before it reports success. After restart it checks and replays complete records.
    participant C as Caller
    participant S as Store
    participant D as WAL and disk
    C->>S: Write batch
    S->>D: Append one record and synchronize
    D-->>S: Synchronization result
    alt Success
        S->>S: Apply complete batch to index
        S-->>C: Success
    else Uncertain write result
        S-->>C: Recovery required
    end
    C->>S: Reopen store
    S->>D: Read and check records
    S->>S: Rebuild index from complete records
```

## Verification

- Write and delete keys in one batch. After reopen, examine both changes and the order of the remaining keys.
- Interrupt a batch write. Confirm that recovery applies none of that batch. Change a byte in a complete record and confirm that recovery reports corruption.
- Interrupt compaction before and after file replacement. Confirm that reopen gives the same live entries.
- Open the same data directory twice. Confirm that only one opener can write.
- Lose the response after disk synchronization. Confirm that recovery includes the complete batch.
- Measure write throughput with disk synchronization enabled. Measure index recovery time against WAL size.
