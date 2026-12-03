# nexus-protocol technical design

## Purpose

`nexus-protocol` defines the messages that clients, workers, and coordinator nodes exchange. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart TD
    accTitle: Protocol boundaries and message roles
    accDescr: Client, worker, and Raft adapters share one protocol. The codec converts typed messages to bytes for transport.
    C[SDK operations] --> T[Typed message families]
    W[Worker operations] --> T
    R[Raft messages] --> T
    subgraph Protocol[nexus-protocol]
        T --> E[Versioned envelope codec]
    end
    E <-->|JSON bytes| F[Transport frame]
```

## Interface

- A request and its response contain the same protocol version and request ID.
- A request has a message type and a payload. A response has a result payload or a typed error.
- The message types cover workflow and broker operations, worker operations, and Raft requests and responses.

| Message family | Required identifiers and data |
| --- | --- |
| Workflow | Submit takes a versioned definition. Status takes the returned run ID. |
| Broker | Read takes topic, partition, offset, and limit. Group join and leave identify a group member. A group commit also gives the assignment ID. |
| Worker | Register supplies worker ID, supported types, and capacity. Claim uses an active session. Renewal and result also identify the task and lease token. |
| Raft | Vote and append messages identify the peer and term. Append carries the previous log position, entries, and leader commit index. |

Version 1 uses `version`, `request_id`, `type`, and `payload` for a request. A response has `version`, `request_id`, and exactly one of `result` or `error`. An error contains a stable code and can include permitted diagnostic fields. The version is an integer. The request ID is an unsigned 64-bit integer scoped to the exchange.

## Design

The first format uses JSON with Serde. The receiver checks the envelope and the protocol version before it interprets the payload. It checks the fields for the specified message type. An incompatible change needs a new protocol version.

The request ID links a response to a request. Task IDs and lease tokens have separate fields. They identify a task and a specific attempt. The coordinator uses typed errors for invalid input, incompatible versions, permission failures, and stale leases. [nexus-transport](nexus-transport.md) · [nexus-server](nexus-server.md)

### Decode and compatibility rules

```mermaid
flowchart TD
    accTitle: Protocol decode checks
    accDescr: The codec checks the envelope and version before it selects a typed payload decoder. The coordinator then checks permissions.
    A[Complete bytes from transport] --> B[Decode envelope]
    B --> C{Envelope and version valid?}
    C -->|No| X[Return protocol error]
    C -->|Yes| D[Select payload by message type]
    D --> E{Required fields and types valid?}
    E -->|No| X
    E -->|Yes| F[Return typed message]
    F --> G[Coordinator authorizes operation]
```

The codec checks field types, identifier lengths, and values within the allowed ranges. The transport already limits total message size. The codec rejects unknown operation types, missing required fields, and responses with both result and error. Optional fields can be added only when old readers can ignore them safely. A semantic change to an existing field requires a new version.

An intact request with an unsupported version can receive a protocol error if the request ID can be read safely. If the envelope cannot identify the request, transport closes the connection. Stable error codes include invalid request, unsupported version, permission denied, not leader, conflict, and stale lease. Request IDs correlate messages. Domain IDs control duplicate writes and task ownership.

## Verification

- Encode and decode one message of each type. Confirm that the operation, IDs, and values are the same.
- Send a message with an unsupported version or a missing required field. Confirm that decoding returns the applicable error.
- Decode a response with both result and error. Confirm that the codec rejects it.
- Verify version 1 fixtures for each message family. Check that new optional fields preserve old reader behavior.
- Send an operation for the wrong authenticated role. Confirm that valid decoding does not grant permission.
