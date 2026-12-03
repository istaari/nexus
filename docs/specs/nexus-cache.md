# nexus-cache technical design

## Purpose

`nexus-cache` keeps keys and values in memory. It uses a time to live (TTL) and a limit on the number of entries. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart LR
    accTitle: In-memory cache components
    accDescr: The caller uses cache operations. The entry map stores values and insertion order. The monotonic clock supplies expiry checks.
    C[Application] --> O[Cache operations]
    subgraph Cache[nexus-cache]
        O --> M[(Entry map in memory)]
        O --> E[Expiry and eviction rules]
        E --> M
    end
    T[Monotonic clock] --> E
```

## Interface

- `set` takes a key, a value, and a TTL. It replaces the value and expiry time for an existing key.
- `get` returns a value before its expiry time. At or after expiry, it returns an absent result.
- `delete` removes a key.

| Operation | Inputs and result |
| --- | --- |
| Create cache | Takes a positive entry limit and key and value size limits. Returns an empty cache. |
| `set` | Takes a byte key, byte value, and TTL duration. Returns success or an input error. |
| `get` | Takes a byte key. Returns the current value or an absent result. |
| `delete` | Takes a byte key. Returns whether a live entry was present. |

The caller can run the cache inside one process. The entry limit counts keys. The per-entry limits bound key and value sizes. Invalid inputs leave cache contents unchanged.

## Design

The cache calculates the expiry time from a monotonic clock. A TTL of zero expires at once. Each write gives the entry a new insertion position. When the cache needs space, it removes expired entries first. If it still needs space, it removes the oldest live entry by insertion order.

The cache starts empty when the process starts. The coordinator keeps durable workflow and queue state in the embedded store. [nexus-storage](nexus-storage.md)

### Entry state and eviction order

Each entry stores its key and value, an expiry instant, and an insertion number. The insertion number comes from the most recent write. The cache calculates expiry by adding the TTL to the current monotonic time. It returns an error if the time cannot be represented.

The cache serializes `set`, `get`, and `delete` under one lock. It reads the clock within the operation so a replacement and an expiry check have a definite order. A read removes an expired entry when it finds one. A write with a TTL of zero removes only the same key. An ordinary replacement uses the slot of the previous value.

```mermaid
flowchart TD
    accTitle: Cache write and eviction order
    accDescr: A valid write with a positive TTL replaces its key or makes room by removing expired entries before the oldest live entry.
    A[Validate key, value, and TTL] --> B{TTL is zero?}
    B -->|Yes| C[Remove the same key]
    B -->|No| D{Existing key or free slot?}
    D -->|Yes| G[Save value and new insertion number]
    D -->|No| E[Remove expired entries]
    E --> F[If still full, remove oldest live entry]
    F --> G
```

The initial implementation can scan the entry map for expiry and eviction. It has no scheduled eviction task. This keeps eviction part of the write that needs space. A cache read can still remove an expired value even if no write occurs. Cache contents and timestamps have process lifetime only.

## Verification

- Advance a test clock to the expiry time. Confirm that the key becomes absent at that time.
- Fill the cache and add a key after one entry expires. Confirm that the live entries stay in the cache.
- Fill the cache with live entries and add one more. Confirm that the oldest entry is removed and the capacity limit holds.
- Replace a key in a full cache. Confirm that the new value and TTL apply and that the other keys remain.
- Write a zero TTL for one key in a full cache. Confirm that only that key is removed.
- Restart the process. Confirm that the cache starts empty and the embedded store still supplies durable state.
