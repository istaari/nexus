# nexus-transport technical design

## Purpose

`nexus-transport` sends and receives Nexus messages over Transmission Control Protocol (TCP). It manages connections, frame lengths, and request deadlines. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart TD
    accTitle: Transport connection components
    accDescr: A connector or listener creates a connection. The framer bounds and moves bytes. The protocol codec handles message contents.
    A[SDK, worker host, or coordinator] --> C[Connection or listener]
    subgraph Transport[nexus-transport]
        C --> F[Frame reader and writer]
        F --> T[TCP or TLS stream]
    end
    F <-->|Message bytes| P[Protocol codec]
    T <-->|Network| N[Remote peer]
```

## Interface

- A caller can connect to an address or accept a connection from a listener.
- Each connection accepts one request at a time. A request returns a response or an error.
- The transport uses the protocol crate to encode and decode messages. [nexus-protocol](nexus-protocol.md)

| Boundary | Inputs and results |
| --- | --- |
| `connect` | Endpoint, connection deadline, and peer identity requirements in. An authenticated connection or a setup error out. |
| `accept` | Listener configuration in. A connection with peer identity out after any required TLS checks. |
| `request` | Typed request and deadline in. A matching exchange result or a transport error out. |
| Server exchange | One complete typed request and peer identity go to the coordinator. The coordinator returns one typed response. |

## Design

Each frame starts with a four-byte unsigned length in big-endian order. The length gives the number of bytes after the header. The length must be greater than zero and at or below the configured limit. The receiver checks the length before it allocates a buffer for the message.

The request deadline covers both the send and the response. If the exchange times out or the frame is invalid, the transport closes that connection. Connections across a trust boundary use Transport Layer Security (TLS) and peer authentication. The coordinator authorizes each operation. [nexus-server](nexus-server.md)

### Frame exchange

```mermaid
sequenceDiagram
    accTitle: Framed request and response
    accDescr: The receiver reads the length before the payload. A complete frame is decoded and handled. Invalid or partial frames close the connection.
    participant C as Caller
    participant T as Transport peer
    participant P as Protocol and coordinator
    C->>T: Send four-byte length
    T->>T: Check length against frame limit
    C->>T: Send payload bytes
    alt Complete frame before deadline
        T->>P: Decode and handle message
        P-->>T: Return typed response
        T-->>C: Send response length and payload
    else Invalid length or incomplete frame
        T-->>C: Close connection
    end
```

TCP can split a header or payload across multiple reads. The framer reads exactly four header bytes and then exactly the specified payload length. It uses the same exchange deadline for all partial reads and writes. End of stream between requests is a normal close. End of stream inside a frame is a truncated-frame error.

The transport bounds accepted connections and frame sizes. Each connection has one exchange in progress. A timeout or cancellation after a request starts closes the connection before the caller can use it again. This prevents a late response from reaching a later request. A failed exchange can leave its request applied at the remote coordinator. [nexus-sdk](nexus-sdk.md)

The listener allows plaintext only on loopback development endpoints. Other endpoints require TLS and configured peer authentication. The transport supplies that peer identity to the application layer. During shutdown, the listener stops accepting and lets active exchanges finish within the shutdown deadline.

## Verification

- Send a header and payload in separate TCP writes. Confirm that the receiver reads one complete message.
- Send an oversized or incomplete frame. Confirm that the transport returns the applicable error and closes the connection.
- Delay the response past the deadline. Confirm that the caller receives a timeout error.
- Send two complete frames in one TCP write. Confirm that the receiver keeps the frame boundaries.
- Cancel a request and send its response late. Confirm that another request uses a new connection.
- Reject an untrusted peer during connection setup. Confirm that no request reaches the coordinator.
