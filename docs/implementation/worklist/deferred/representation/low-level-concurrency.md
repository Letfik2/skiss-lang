# Low-level concurrency primitives

Deferred · [OPEN-REPRESENTATION-005](../../../../specification/appendices/open-items.md#open-representation-005--low-level-concurrency-primitives) · [Grouped review](../README.md)

The representation chapter records possible runtime and external synchronization primitives beneath the structured-concurrency model.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `REPRESENTATION-005-01` | Tooling | Choose an internal runtime mechanism | Structured tasks may run sequentially or on workers. Source cannot require an OS thread. | Implement a target backend without a public primitive. |
| `REPRESENTATION-005-02` | Capability | Expose a joined OS thread | A task scope guarantees completion but leaves thread choice open. | Require a distinct thread where a host needs one. |
| `REPRESENTATION-005-03` | Capability | Expose one scheduler control | The runtime chooses how to schedule allowed overlap. | Let source request one defined scheduling behavior. |
| `REPRESENTATION-005-04` | Capability | Expose a wait and notification protocol | Structured joins wait for all tasks. A foreign call can use external synchronization under its contract. | Wait on a particular event with defined progress and wakeup rules. |
| `REPRESENTATION-005-05` | Capability | Expose thread-local state | Explicit task arguments follow the invocation. They need not follow a worker thread. | Store per-thread state across invocations. |
| `REPRESENTATION-005-06` | Capability | Expose one atomic operation | Protect a shared update with a synchronization region when all participants obey it. | Interoperate with an atomic location using a specified width and ordering. |
| `REPRESENTATION-005-07` | Capability | Expose a memory fence | Synchronization regions already coordinate participating accesses. They supply no general fence API. | Order specified accesses across a defined external or runtime boundary. |

Specify ordering and allowed participants with each operation. Test an implementation with one worker before assuming a blocking operation can make progress. [Structured concurrency](../../../../specification/10-concurrency.md) still governs ordinary tasks.

[SPEC-11 · concurrency](../../../../specification/11-representation-dialect-and-bridge.md#concurrency) · [SPEC-10 · concurrency safety](../../../../specification/10-concurrency.md#concurrency-safety)
