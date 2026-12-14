# DEC-PROTOCOL-001 — Compiler-owned protocols and registration

- **Status:** Accepted
- **Date:** 2026-09-08

## Context

`Allocator<mode>` and `MemoryProvider` had evolved into inspectable compiler-owned contracts with implementation restrictions, additional static verification, compiler-owned registries, and distinct ad hoc registration declarations. Calling them ordinary interfaces obscured their privileged semantics, while separate `allocator` and `memory_provider` declaration keywords duplicated the same registry mechanism.

## Decision

Introduce `protocol` as the source-visible category for inspectable compiler-owned nominal contracts. Only the compiler or toolchain may declare protocols. Program code may implement them using ordinary nominal incorporation syntax, subject to the protocol's dialect and verification rules.

Protocol implementations must be registered before protocol operations are used. All named registrations use one declaration form:

```text
register name: ProtocolType = implementation-expression
```

The declared type must be the protocol, not the concrete implementation type. The initializer must produce a conforming implementation, which the compiler-owned registry owns and pins for the registration lifetime. Protocol-specific clauses and anonymous scoped forms remain possible where the owning protocol defines them.

`Allocator<mode>` and `MemoryProvider` are protocols. Their previous `allocator` and `memory_provider` declaration forms are superseded by `register`. Allocator fallback remains protocol-specific registration metadata, and allocator `@name` or inline-constructor contexts retain their established meaning.

The initial `MemoryProvider` protocol is closed to mandatory `claim` and `release` methods. Neither permits `unsupported`. Split and merge remain `MemoryRegion` operations; provider-specific resize, remap, commit, or decommit behavior is not added to the universal protocol without a later concrete registered use case.

A separate later decision, [`DEC-PROTOCOL-002`](foreign-memory-provider.md), introduces `ForeignMemoryProvider` with `adopt` and `release` for foreign ownership transfer. It does not add adoption to `MemoryProvider` or weaken that protocol's mandatory `claim`/`release` contract.

## Consequences

Ordinary `interface` remains the user-declarable compile-time contract mechanism and gains no privileged compiler semantics. Registration names expose their declared protocol contract, avoiding ambiguity when a concrete type implements multiple protocols. Top-level registrations are permanent and convert initializer errors into package-initialization `crash`; local registrations use ordinary error handling and end after dependent cleanup. Top-level declaration order does not control visibility or initialization, and cyclic registration dependencies are rejected.

Protocol-specific checking enforces mechanically verifiable structural, authority, lifetime, state-transition, concurrency, and registration obligations. It does not imply theorem-proving arbitrary implementation correctness.

## Evidence

- User decision recorded during Phase 5 specification iteration on 2026-09-08.
- [Types and Static Semantics: compiler-owned protocols](../../specification/05-types-and-static-semantics.md#compiler-owned-protocols)
- [Ownership, Lifetimes, and State: allocator-context syntax](../../specification/08-ownership-lifetimes-and-state.md#allocator-context-syntax)
- [Representation Dialect and Bridge: initialization and raw storage](../../specification/11-representation-dialect-and-bridge.md#initialization-and-raw-storage)
