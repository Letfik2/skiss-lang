# DEC-CALLABLE-001 — Distinct method and function call forms

- **Status:** Accepted
- **Date:** 2026-10-08

## Context

Architecture v5 described member-call syntax as ergonomic syntax around an explicit `this` parameter. That wording was migrated to SPEC-05 and used to propose that a semantic bridge callable could be invoked both as `file.read()` and `read(file)`. The user rejected that interpretation explicitly.

## Decision

A method is called as a method through its receiver, such as `file.read()`. A function is called as a function, such as `read(file)`, with ordinary module qualification where applicable. These are distinct declaration and invocation forms, not interchangeable spellings for one declaration.

A function does not become callable as a method merely because it accepts a value of that type. A method does not become callable as a function by writing its receiver as the first ordinary argument. A separately declared function may invoke a method, but that is a separate declaration with its own contract.

Methods retain explicitly typed `this` receivers and the established ownership, access, mutability, domain, consumption, and state-transition rules. This decision changes the source-level invocation interpretation, not the compiler's freedom to lower methods internally.

For a bridged type, an exposed representation-defined method must be called as a method. A separately declared bridge function must be called as a function. The user correction does not yet select where the semantic-facing signatures of exposed methods are declared or how they are paired and mapped.

## Supersession

This decision supersedes the ergonomic-syntax interpretation in [architecture v5: Structs](../../archive/foundational_architecture_v5.md#structs) and its migrated SPEC-05 wording. Archived source remains unchanged. The proposal to enable member-call sugar for an ordinary semantic bridge function is withdrawn.

## Evidence

- User clarification on 2026-10-08: “There's no method-call sugar, it's either a method and called like a method, or a function and called like a function.”
- [SPEC-05 structs and methods](../../specification/05-types-and-static-semantics.md#migrated-src-arch-structs-001)
- [SPEC-04 explicit receiver lookup](../../specification/04-names-modules-and-programs.md#scope-lookup-and-overloads)
- [DEC-BRIDGE-006 opaque semantic types and method-exposure gap](opaque-bridged-types-and-cleanup.md)
