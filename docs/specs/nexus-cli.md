# nexus-cli technical design

## Purpose

`nexus-cli` supplies the `nexus` executable. It gives the operator access to local storage, coordinator and worker modes, and workflow commands. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart TD
    accTitle: Nexus command routing
    accDescr: The CLI validates arguments and routes local storage, process startup, and remote workflow commands to the appropriate crate.
    O[Operator] --> P[CLI parser and validation]
    P -->|kv| D[Embedded store]
    P -->|serve| C[Coordinator process]
    P -->|worker| W[Worker host]
    P -->|workflow| S[Rust SDK]
    S --> C
    W <-->|Leases and results| C
```

## Interface

- `nexus kv --db <dir> set <key> <value>` writes a value. Under `kv --db <dir>`, `get <key>` reads a value and `delete <key>` deletes it.
- `nexus serve` starts a coordinator. `nexus worker` starts a remote worker.
- `nexus workflow submit` and `nexus workflow status` use the Rust client to communicate with the coordinator.

| Command | Required arguments | Result on success |
| --- | --- | --- |
| `kv set`, `kv get`, `kv delete` | `--db`, key, and a value for `set`. | `get` writes the value bytes. The other operations return success. |
| `serve` | `--db`. A remote deployment also gives `--listen`. | Starts the coordinator. `--local-worker` starts a worker in the same process. |
| `worker` | `--server`, `--id`, and `--slots`. | Connects to the server and starts the registered handlers. |
| `workflow submit` | `--server` and the definition file path. | Prints the run ID followed by a newline. |
| `workflow status` | `--server` and the run ID. | Prints the run status as one JSON object. |

The CLI uses exit code 0 for success, 1 for an operation error, 2 for invalid usage, and 3 for an absent key. An operation that reads a failed workflow can still return success. Its output reports the run failure. Service modes use the same error channel for startup and runtime diagnostics.

## Design

The CLI checks arguments before it opens the store or starts a connection. It writes command results to standard output. It writes diagnostics to standard error and uses distinct exit statuses for an absent key and an operation failure. [nexus-storage](nexus-storage.md) · [nexus-sdk](nexus-sdk.md)

The coordinator mode opens its data directory through the server. In local mode it can start a worker runtime in the same process. The remote worker mode registers, receives leases, runs handlers, and reports results. [nexus-server](nexus-server.md) · [nexus-worker](nexus-worker.md)

### Operator workflow

```mermaid
sequenceDiagram
    accTitle: Start and inspect a remote workflow
    accDescr: The operator starts a coordinator and worker. The CLI submits a workflow, then queries its run ID while the worker claims and completes tasks.
    actor O as Operator
    participant C as Coordinator
    participant W as Worker host
    O->>C: Start serve with data directory and listener
    O->>W: Start worker with ID and capacity
    W->>C: Connect and register
    O->>C: Submit workflow through SDK
    C-->>O: Return run ID
    W->>C: Claim task and report result
    O->>C: Request status for run ID
    C-->>O: Return current state
```

The CLI validates the selected mode before it opens a directory or network connection. The server and worker report startup success only after storage or registration is ready. The worker advertises the task types in its registry. A definition can run on a worker that has the applicable handlers.

When the operator stops a service, it stops new work before it closes active resources. The worker stops claims first and handles active attempts within the shutdown deadline. The coordinator stops new requests and closes the data directory after its write path stops. A client command reports an unknown write result when the SDK cannot confirm the outcome.

## Verification

- Start a new process for each key-value command. Confirm that `get` reads the saved value and reports an absent key after `delete`.
- Use an invalid option. Confirm that the command returns an error before it creates a data directory.
- Start a coordinator and a worker. Submit a test workflow and confirm that the status command shows completion.
- Read a value containing a newline. Confirm that the CLI writes the stored bytes to standard output.
- Run a command with an absent key, bad arguments, and a storage error. Confirm the separate exit codes.
- Stop a worker with an active lease. Confirm that coordinator recovery follows the queue's lease rules.
