# DEC-BRIDGE-005 — Specific semantic operations and owned handoffs

- **Status:** Accepted
- **Date:** 2026-10-07

## Context

An owner-dependent representation view can require storage stability, invalidation restrictions, and cleanup ordering beyond merely keeping its owner alive. Introducing a semantic `MappedView` solely to carry that dependency would expose representation concerns without an established semantic need. The prior proposed owner-retaining wrapper was not accepted.

## Decision

Complex representation ownership and owner-dependent storage are encapsulated behind specific semantic bridge operations. The semantic API expresses the useful operation and its semantic results, errors, and effects. Mapping, borrowed foreign storage, internal views, and their access and cleanup relationships remain representation implementation responsibilities.

Representation-to-semantic object handoff is reserved for objects whose complete ownership, lifetime, validity, and cleanup contract can be transferred and satisfied under ordinary semantic rules. An escaping semantic object must not depend on a temporary borrow or require callers to manage representation-specific invalidation. A nominal wrapper or retained owner share alone does not establish those obligations.

Representation implementations may use internal optimizations, including memory mapping or bounded views, when they preserve the declared semantic behavior and all established ownership, access, lifetime, error, and concurrency rules. Operations reaching the foreign C boundary remain `BEYOND` under `DEC-ABI-001`; that callable kind does not relax the other contracts. Bridges without external operations retain the ordinary callable-kind rules.

This decision introduces no semantic `MappedView`, shared-result syntax, borrowed-result lifetime syntax, or general owner-retaining wrapper mechanism. It does not prohibit owned semantic resources such as `File` when their complete handoff contract is established. Exact object backing, transfer, and cleanup declarations remain open under `OPEN-BRIDGE-002`.

## Consequences

Semantic APIs follow their semantic purpose rather than the shape of an optimized representation implementation. A specific operation may return an independent semantic result while keeping its mapped storage internal. Persistent semantic objects require an actual semantic role and a complete transferable contract.

The owner-dependent-view question is resolved by keeping that representation relationship internal. General object handoff and lifecycle specification remains required before the bridge blocker closes.

## Evidence

- User decision recorded during Phase 5 specification iteration on 2026-10-07.
- [`DEC-BRIDGE-001` paired bridge declarations](bridge-declaration-pairing.md)
- [`DEC-BRIDGE-004` proof-only logical bridge mapping](proof-only-bridge-mapping.md)
- [`DEC-ABI-001` foreign boundary and effect rules](c-abi-foreign-bindings.md)
- [SPEC-08 temporary access and lifetime](../../specification/08-ownership-lifetimes-and-state.md#temporary-access)
- [SPEC-11 ownership across the bridge](../../specification/11-representation-dialect-and-bridge.md#ownership-across-the-bridge)
