# Unstructured concurrency features

Deferred · [OPEN-CONCURRENCY-005](../../../../specification/appendices/open-items.md#open-concurrency-005--unstructured-concurrency-features) · [Grouped review](../README.md)

The baseline already specifies structured tasks, joins, failure, and cleanup. The registry defers higher-level features until concrete need.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `CONCURRENCY-005-01` | Capability | Communicate through a channel inside a scope | Pass arguments in and collect results at join. Synchronized shared data needs its own coordination. | Transfer values while peers remain active under a progress contract. |
| `CONCURRENCY-005-02` | Capability | Detach a task | A scope waits for every invocation. | Let work outlive its creator with explicit lifetime, failure and cleanup ownership. |
| `CONCURRENCY-005-03` | Capability | Expose a future | Pending result slots belong to the scope and publish together. | Observe a specific completion through a handle without requiring detached work. |
| `CONCURRENCY-005-04` | Capability | Support suspension and resumption | Ordinary calls and structured joins provide completion points. The runtime may interleave work internally. | Suspend a computation at a source-visible point without requiring a public future type. |
| `CONCURRENCY-005-05` | Capability | Request cooperative cancellation | Pass an explicit stop condition and check it in the task. Recoverable errors do not cancel siblings. | Standardize a request and its cleanup and result rules. |
| `CONCURRENCY-005-06` | Capability | Express a task dependency edge | Split work into successive concurrent scopes with a join between phases. | Start a dependent task when its prerequisite completes while unrelated work continues. |

Try a single-worker schedule, a failed producer and a scope with an outstanding consumer. A communication decision need not permit escaping lifetimes. No proposal silently changes pending-result publication.

[SPEC-10 · initial scope](../../../../specification/10-concurrency.md#initial-scope)
