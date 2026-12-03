# nexus-sdk technical design

## Purpose

`nexus-sdk` gives Rust applications access to workflow and broker operations. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart TD
    accTitle: Rust SDK client components
    accDescr: Typed client operations form requests. The protocol and transport carry the exchange to the coordinator.
    A[Rust application or CLI] --> C[SDK client operations]
    subgraph SDK[nexus-sdk]
        C --> M[Request mapping and error handling]
    end
    M --> P[Protocol types]
    M --> T[Transport exchange]
    T <-->|Framed TCP| N[Coordinator]
```

## Interface

- A client connects to a coordinator with a connection configuration and request deadline.
- A caller can submit a workflow and retrieve its status by run ID.
- A broker consumer can read records from an offset. It can also join a group, read its assignment, and commit the group's next offset. [nexus-broker](nexus-broker.md)

| Operation | Inputs and results |
| --- | --- |
| `connect` | Configured endpoint, peer trust settings, protocol version, and timeout. Returns a client or setup error. |
| `submit_workflow` | Versioned definition. Returns a run ID after the coordinator accepts it. |
| `workflow_status` | Run ID. Returns state and event position or a missing run result. |
| `read_records` | Topic, partition, start offset, and read limit. Returns records and the next offset. |
| `join_group`, `leave_group`, and `commit_offset` | Group and member identity. Commit also includes the assignment ID, partition, and next offset. |

## Design

The SDK converts each operation into a typed protocol request. It returns typed results and errors. It verifies that the response has the request ID that it sent. The transport handles the connection and the deadline. [nexus-protocol](nexus-protocol.md) · [nexus-transport](nexus-transport.md)

If a request to change state can reach the server but the response is lost, the SDK reports an unknown result. This result tells the caller that the server can have applied the change. The replicated read consistency contract remains an open design decision.

### Request and failure handling

```mermaid
sequenceDiagram
    accTitle: SDK operation with a possible unknown result
    accDescr: The SDK sends a typed request and matches its response. If a write could reach the server and the response is lost, it reports an unknown result.
    participant A as Application
    participant S as SDK
    participant T as Transport
    participant C as Coordinator
    A->>S: Submit workflow
    S->>T: Send request with ID and deadline
    T->>C: Send framed request
    alt Valid matching response
        C-->>T: Return run ID or typed error
        T-->>S: Return response
        S-->>A: Return typed result
    else Response lost
        T-->>S: Report exchange failure
        S-->>A: Return unknown result
    end
```

The SDK maps transport errors to a failure before send or an uncertain exchange when the transport can make that distinction. It checks the response version and request ID. A mismatch invalidates the connection. The first SDK sends each mutation once per caller invocation. It returns a not-leader response so the caller can choose another configured endpoint. The request ID serves only to match responses.

A consumer reads records before it processes them. It commits progress only after processing succeeds. When group assignment changes, the caller obtains the current assignment before it tries another commit. A repeat read can return earlier records after a lost commit response. The consumer can use offsets to track its own processing.

## Verification

- Submit a workflow and read its status with the returned run ID. Confirm that an unknown run ID returns a different result.
- Read broker records and commit the next offset. Confirm that a new client in the same group can resume at that offset.
- Disconnect the client before it receives a write response. Confirm that it returns an unknown result for that request.
- Refuse the connection before a request is sent. Confirm that the SDK reports a connection failure.
- Return a response with an incorrect request ID. Confirm that the SDK closes the connection and rejects the response.
- Return a not-leader error. Confirm that the SDK reports it without sending a second mutation.
