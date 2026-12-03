# nexus-sandbox technical design

## Purpose

`nexus-sandbox` runs a handler in a separate process when the worker host selects process isolation. [Nexus architecture](../ARCHITECTURE.md)

## Component view

```mermaid
flowchart TD
    accTitle: Sandbox process boundary
    accDescr: The worker host supplies an approved launch profile. The supervisor configures and runs a child, then reports its outcome.
    W[Worker host] --> S[Process supervisor]
    P[Configured launch profile] --> S
    S -->|Setup and start| C[Handler child process]
    C -->|Output and exit status| S
    S -->|Classified result| W
    S -.-> L[Linux namespace and cgroup controls]
```

## Interface

- The host supplies an executable, its arguments, a working directory, the permitted environment, and a deadline.
- The crate returns the process result, a timeout, or a setup error.

| Field | Source and meaning |
| --- | --- |
| Executable and arguments | The worker host selects the executable from its configuration. It passes argument values directly to the operating system. |
| Work directory and environment | The host supplies the directory and the allowed environment values. |
| Deadline and output limit | Limit elapsed execution time and captured output bytes. |
| Isolation profile | Selects basic process mode or the configured Linux profile. |
| Result | Gives an exit status, timeout, output limit, cancellation, or setup error. |

## Design

The crate passes the executable and argument array directly to the operating system. It starts a child process and collects its exit status. If the deadline passes, it terminates the child and collects the termination status. Basic process mode is for trusted handlers.

A Linux profile adds namespaces and control groups (cgroups). The crate applies the selected isolation and resource limits before the handler starts its work. It returns a setup error if the host cannot apply the profile. [nexus-worker](nexus-worker.md)

### Setup and cleanup

The supervisor validates the profile before it starts the executable. It sets the child environment from the allowed values and opens input and output channels. On supported hosts, it uses a separate process group for cleanup. The basic profile is for trusted handlers and covers the child and processes that stay in its group.

The Linux setup path creates the requested namespaces and places the child in its configured cgroup before it runs the handler. The profile can set process and memory limits. The supervisor returns a setup error when the host cannot establish required controls. It cleans up partially created resources. The selected profile remains in effect for the lifetime of the child.

```mermaid
flowchart TD
    accTitle: Sandbox launch and cleanup
    accDescr: The supervisor validates and applies the profile. It waits for exit or ends the process when a limit is reached. Both paths clean up the child.
    A[Validate launch profile] --> B{Setup succeeds?}
    B -->|No| X[Clean setup resources and report failure]
    B -->|Yes| C[Run child and drain output]
    C --> D{Child exits before a limit?}
    D -->|Yes| E[Collect exit status]
    D -->|No| F[Terminate child or process group]
    F --> E
    E --> G[Release resources and report outcome]
```

The supervisor drains standard output and standard error independently. It enforces the captured byte limit across both streams. At timeout, cancellation, or overflow, it terminates the child and collects the final status. For a Linux profile it cleans up the configured process group or cgroup as applicable. The worker host maps the classified result to its attempt outcome. Captured output is available to the host through the result and follows its payload rules.

## Verification

- Run a test program with a permitted environment value. Confirm that it receives that value and that its exit status reaches the host.
- Run a child past its deadline. Confirm that it terminates and that the caller receives a timeout.
- On Linux, confirm that the configured limits apply. If setup fails, confirm that the handler does not start its work.
- Give the parent an environment value outside the permitted list. Confirm that the child sees only its configured environment.
- Fill both output streams past the limit. Confirm that the supervisor terminates the process and returns a bounded result.
- Cancel a running child and verify cleanup. Check that a later task can start normally.
