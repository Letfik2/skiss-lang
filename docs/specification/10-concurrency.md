# Concurrency

> Status: Draft<br>
> Authority: Normative<br>
> Applies to: Common, Toolchain<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — phase 4 reconciliation complete; see source map<br>
> Open items: `OPEN-SCOPE-001`, `OPEN-REPRESENTATION-005`, `OPEN-CONCURRENCY-001`, `OPEN-CONCURRENCY-002`, `OPEN-CONCURRENCY-003`, `OPEN-CONCURRENCY-004`, `OPEN-CONCURRENCY-005`, `OPEN-PARSER-002`, `OPEN-OWNERSHIP-002`, `OPEN-OWNERSHIP-001`

Phase 4 reconciled and normalized all authoritative material assigned to this chapter. Open items remain unavailable or unresolved until later phases.

## Purpose

Define bounded structured concurrency, task domains, ownership transfer, conflict checking, synchronization, and scope completion.

## Scope

This chapter covers common structured-concurrency semantics and compiler lowering freedom. Representation-level primitives and unstructured concurrency remain separate or deferred.

## Dependencies and owning references

- [Syntactic Grammar](03-syntactic-grammar.md) owns concurrency syntax.
- [Types and Static Semantics](05-types-and-static-semantics.md) owns task result and domain types.
- [Expressions and Execution](06-expressions-and-execution.md) owns general evaluation and completion.
- [Callables, Effects, and Errors](07-callables-effects-and-errors.md) owns failures and resource effects.
- [Ownership, Lifetimes, and State](08-ownership-lifetimes-and-state.md) owns authority, access, aliases, and cleanup.
- [Representation Dialect and Bridge](11-representation-dialect-and-bridge.md) owns low-level concurrency primitives.

## Reconciled specification

Rules below reconcile established syntax and semantics from current authoritative sources. Source anchors preserve traceability through the [source map](appendices/source-map.md). Unless labeled otherwise, rule statements are normative; examples are illustrative, and implementation freedom permits only behavior-preserving choices.

<a id="migrated-src-syn-concurrency-001"></a>
### Concurrency syntax

Concurrency is handled through `concurrent` blocks, with defined `task`s:
```
concurrent {
    task a()
    task b()
}
```

Assigning values in/from tasks:
```
concurrent {
    task x: int = a()
    task y: str = b()
}
```

Several tasks can be invoked over one callable using domain syntax or shorthand:
```
concurrent {
    task(i in [0, N)) f(i)
}

concurrent {
    task(N) process()
}
```
The parenthesized task-domain form is established. Other task-domain spellings are not available.

Results from tasks can be bound using normal array syntax:
```
results: T[N]

concurrent {
    task(i in [0, N)) results[i] = f(i)
}
```

The `lock` keyword is used to establish access exclusivity in a block:
```
lock x {
	-- only one thread can access x
}
```

One `lock` acts on one variable. `lock` regions may nest syntactically:
```
lock x {
    lock y {
        ...
    }
}
```

Ordering, reentrancy, safety, and deadlock semantics for nested locks remain open.


---

Related open items: [`OPEN-PARSER-002`](appendices/open-items.md#open-parser-002--parsing-ambiguities), [`OPEN-CONCURRENCY-001`](appendices/open-items.md#open-concurrency-001--concurrent-failure-semantics), [`OPEN-CONCURRENCY-002`](appendices/open-items.md#open-concurrency-002--scope-exit-cancellation), [`OPEN-CONCURRENCY-003`](appendices/open-items.md#open-concurrency-003--task-cleanup-and-ordering), [`OPEN-CONCURRENCY-004`](appendices/open-items.md#open-concurrency-004--nested-synchronization-and-deadlock-rules).

<a id="migrated-src-arch-concurrency-001"></a>
### Concurrency model

Concurrency is expressed semantically as bounded sets of work that are permitted to execute concurrently. The language describes which computations may overlap, while threads, scheduling, worker pools, event loops, and actual parallel execution are lowering/runtime concerns.

The concurrency model builds on the existing ownership, access, lifetime, callable, domain, and refinement systems rather than introducing a separate memory model.

Related open items: [`OPEN-CONCURRENCY-001`](appendices/open-items.md#open-concurrency-001--concurrent-failure-semantics), [`OPEN-CONCURRENCY-002`](appendices/open-items.md#open-concurrency-002--scope-exit-cancellation), [`OPEN-CONCURRENCY-003`](appendices/open-items.md#open-concurrency-003--task-cleanup-and-ordering), [`OPEN-CONCURRENCY-004`](appendices/open-items.md#open-concurrency-004--nested-synchronization-and-deadlock-rules), [`OPEN-CONCURRENCY-005`](appendices/open-items.md#open-concurrency-005--unstructured-concurrency-features).

<a id="migrated-src-arch-concurrency-safety-001"></a>
### Concurrency safety

The core safety rules are:

- Shared state exposed only through const access is always safe to access concurrently.
- `shared mut` state is not automatically safe for overlapping concurrent access.
- Potentially conflicting concurrent access to shared mutable state requires an explicit synchronization mechanism that establishes safety.
- Unsafe concurrent access is a compile-time error rather than undefined behavior.

The existence of multiple mutable shares is not itself an error. The relevant question is whether conflicting access windows may overlap concurrently.
```
shared mut x: T
```
is therefore valid state. Sequential mutation through different shares is valid, and concurrent reads may also be valid. Concurrent access becomes invalid only where overlapping operations conflict without an established synchronization guarantee.

Related open items: [`OPEN-OWNERSHIP-002`](appendices/open-items.md#open-ownership-002--alias-behavior).

<a id="migrated-src-arch-concurrent-scopes-001"></a>
### Concurrent scopes

A `concurrent` scope defines a lexically bounded region of concurrent work.

Conceptually:
```
concurrent {
    task f(x)
    task g(y)
    task h(z)
}
```

Each `task` identifies work that may execute concurrently with the other tasks in the same scope.

All tasks must complete before the `concurrent` scope exits.

This gives the compiler a statically bounded concurrency lifetime:

```
enter concurrent scope
    ↓
task lifetimes and accesses
    ↓
all tasks complete
    ↓
leave concurrent scope
```

Task accesses, ownership relationships, and resources must remain valid for the duration required by the task, while no task may outlive the containing concurrency scope.

A concurrent scope initially contains only task declarations rather than ordinary sequential statements. This avoids introducing ambiguous ordering between concurrent and non-concurrent work inside the same region.

Related open items: [`OPEN-CONCURRENCY-001`](appendices/open-items.md#open-concurrency-001--concurrent-failure-semantics), [`OPEN-CONCURRENCY-002`](appendices/open-items.md#open-concurrency-002--scope-exit-cancellation), [`OPEN-CONCURRENCY-003`](appendices/open-items.md#open-concurrency-003--task-cleanup-and-ordering).

<a id="migrated-src-arch-tasks-001"></a>
### Tasks

A task is a concurrent callable invocation rather than an arbitrary block of code.

Conceptually:
```
concurrent {
    task f(x)
    task g(y)
}
```

The callable invocation defines the task's semantic boundary. Existing callable and parameter rules therefore apply normally:

- callable kind;
- ownership transfer;
- temporary access;
- const and mutable access;
- domains;
- errors;
- typestate;
- allocator lifetime.

The compiler checks whether every task invocation is valid when considered as potentially overlapping with every other task in the same concurrent scope.

A task does not imply an operating-system thread. It represents logical concurrent work.

Related open items: [`OPEN-CONCURRENCY-001`](appendices/open-items.md#open-concurrency-001--concurrent-failure-semantics), [`OPEN-CONCURRENCY-002`](appendices/open-items.md#open-concurrency-002--scope-exit-cancellation), [`OPEN-CONCURRENCY-003`](appendices/open-items.md#open-concurrency-003--task-cleanup-and-ordering).

<a id="migrated-src-arch-task-ownership-001"></a>
### Ownership and tasks

Existing ownership actions govern how values enter concurrent work.

Unique ownership may be transferred into a task:
```
task f(move x)
```

After transfer, the original binding no longer contains a live value.

An independent copy may instead be created:
```
task f(copy x)
```

Shared state may be passed normally according to its access contract.

Shared state exposed only through const access can be concurrently observed without additional synchronization.

`shared mut` may be used concurrently only where potentially conflicting access is explicitly made safe.

No separate concurrency-specific ownership mechanism is required.

Related open items: [`OPEN-OWNERSHIP-001`](appendices/open-items.md#open-ownership-001--ownership-escape-rules), [`OPEN-CONCURRENCY-003`](appendices/open-items.md#open-concurrency-003--task-cleanup-and-ordering).

<a id="migrated-src-arch-synchronization-001"></a>
### Synchronization regions

Shared mutable state may be given temporary exclusive concurrent access through an explicit synchronization region.

Conceptually:
```
lock x {
    mutate(x)
}
```

Syntax v2 establishes `lock value { ... }`. Ordering, reentrancy, safety, and deadlock semantics remain open.

The semantic meaning is:
> During this region, the current task has exclusive conflicting access to the specified shared state.

Other unrelated concurrent work remains free to proceed.

The synchronization region temporarily establishes a stronger access guarantee for the protected value while preserving its underlying shared ownership:

```
shared mut
    ↓ acquire synchronization
exclusive mut concurrent access
    ↓ release synchronization
shared mut
```

The physical implementation is unspecified. A synchronization region may lower to a mutex, spin lock, scheduler serialization, hardware synchronization primitive, or no runtime synchronization at all if the compiler proves exclusivity statically.

Related open items: [`OPEN-CONCURRENCY-004`](appendices/open-items.md#open-concurrency-004--nested-synchronization-and-deadlock-rules).

<a id="migrated-src-arch-task-results-001"></a>
### Task results

Tasks may bind results that become available when the containing concurrent scope completes.

Conceptually:
```
concurrent {
    task x: int = f()
    task y: str = g()
}

-- x: int
-- y: str
```

Before their tasks complete, the result bindings are not ordinary usable values. Since ordinary sequential statements are not permitted directly inside the concurrent scope, task results cannot accidentally be consumed before they exist.

The result lifecycle can be understood through the normal initialization model:
```
before task:
    x: uninitialized T

task executes:
    x: pending result

after concurrent scope:
    x: initialized T
```

If a task returns an error value, that result remains an ordinary error-bearing value and follows the existing error-handling rules.

This provides a simple form of asynchronous execution without initially requiring general futures or `async`/`await`.

Related open items: [`OPEN-CONCURRENCY-001`](appendices/open-items.md#open-concurrency-001--concurrent-failure-semantics), [`OPEN-CONCURRENCY-003`](appendices/open-items.md#open-concurrency-003--task-cleanup-and-ordering).

<a id="migrated-src-arch-task-domains-001"></a>
### Task domains

A task declaration may represent more than one logical invocation.

A fixed number of identical tasks may be declared conceptually as:
```
concurrent {
    task(4) f(x)
}
```

This represents four logical invocations of `f(x)`.

More generally, a task may be indexed over an iterable domain:

```
concurrent {
    task(i in [0,N)) f(i)
}
```

For every value `i` in the finite domain `[0,N)`, one logical invocation of `f(i)` belongs to the concurrent scope.

`N` need not be known at compile time. Runtime-known symbolic values may participate normally.

A counted task can therefore be treated as shorthand for a task domain where the index is unused:
```
task(N) f(x)
```
conceptually corresponds to:
```
task(i in [0,N)) f(x)
```

<a id="migrated-src-arch-parallel-iteration-001"></a>
### Parallel iteration

Task domains provide the initial parallel-iteration mechanism without requiring a separate parallel-loop construct.

Sequential iteration:

```
for i in [0,N) {
    f(i)
}
```

Concurrent iteration:
```
concurrent {
    task(i in [0,N)) f(i)
}
```

The latter states that the individual invocations are semantically permitted to overlap.

This does not require one runtime thread or heavyweight task object per domain value. The task domain describes available logical parallel work; the compiler/runtime may lower it using chunking, work stealing, SIMD, worker pools, sequential execution, or other suitable strategies.

Task granularity is therefore an implementation decision.

<a id="migrated-src-arch-domain-results-001"></a>
### Domain-indexed results

Task domains may produce results associated with their task index.

Conceptually:
```
results: T[N]

concurrent {
    task(i in [0,N)) results[i] = f(i)
}
```
Syntax v2 establishes ordinary indexed assignment as the result-binding form. No dedicated `result` declaration form is available.

After the concurrent scope completes, each task-domain element has produced its corresponding result.

This allows the compiler to reason about initialization and disjoint task results using the existing domain system. For example, where every `i` in `[0,N)` writes exactly `result[i]`, the compiler may establish that the entire result array is initialized after the scope.

Task completion order does not affect result ordering.

<a id="migrated-src-arch-task-domain-safety-001"></a>
### Task-domain safety

Declaring a task domain asserts that its invocations are permitted to overlap.

The compiler must therefore validate the entire family of task instances for concurrent safety.

For example:
```
concurrent {
    task(i in [0,N)) f(i)
}
```
is valid only if distinct task instances do not perform conflicting unsynchronized access.

If the compiler can establish that each task affects independent state, the task domain is safe.

If task instances may conflict through shared mutable state, explicit synchronization is required.

The task domain is therefore both a concurrency declaration and a static safety obligation.

Related open items: [`OPEN-OWNERSHIP-002`](appendices/open-items.md#open-ownership-002--alias-behavior), [`OPEN-CONCURRENCY-004`](appendices/open-items.md#open-concurrency-004--nested-synchronization-and-deadlock-rules).

<a id="migrated-src-arch-concurrency-lowering-001"></a>
### Lowering and parallel execution

Concurrency does not require actual parallel execution.

A concurrent scope specifies that its tasks are independent enough to overlap; the implementation decides how much available hardware parallelism to exploit.

The runtime may execute tasks:

- simultaneously on multiple workers;
- through a fixed worker pool;
- through work stealing;
- interleaved on one execution thread;
- sequentially when no useful parallel capacity exists.

The language does not require creating an operating-system thread for each task.

This keeps hardware availability and scheduling policy out of source semantics while still making potential parallelism explicit to the compiler and runtime.

<a id="migrated-src-arch-concurrency-scope-001"></a>
### Initial scope

The foundational concurrency model initially consists of:
```
concurrent
task
task results
task domains
explicit synchronization regions
```
together with the existing ownership and access rules.

General message channels, detached tasks, futures, arbitrary `async`/`await`, cancellation, and more complex task-dependency graphs are deferred until a concrete need is established.

The initial model deliberately favors structured, statically bounded concurrency so that concurrent lifetime and access reasoning remains compatible with the rest of the semantic type system.

---

Related open items: [`OPEN-CONCURRENCY-005`](appendices/open-items.md#open-concurrency-005--unstructured-concurrency-features).

## Migration state

All authoritative source-map rows owned by this chapter are reconciled. Chapter remains **Draft** until later implementation blockers close.
