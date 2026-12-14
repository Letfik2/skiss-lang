# DEC-COMPILER-001 — Explicit compiler-owned bodyless declarations

- **Status:** Accepted
- **Date:** 2026-10-12

## Context

Bridge lifecycle contracts and ForeignMemoryHandle already use `compiler interface`. Compiler-owned numeric operations have inspectable typed declarations but no Skiss source implementation. The checked MemoryRequest factory's signature was accepted before its body model was selected.

## Decision

Compiler-owned callables without a Skiss implementation body use the explicit `compiler` declaration modifier. Their typed contracts, effects, errors, preconditions, and specified behavior remain inspectable; there is no Skiss implementation body to inspect. Only compiler/toolchain-owned declarations may introduce such implementations. Ordinary program code cannot acquire compiler implementation authority by adding the modifier.

Ordinary callable declarations use `compiler KIND name(...) -> ...`, retaining MAPPING, WITHIN, or BEYOND as the callable kind. Named or symbolic semantic-operation declarations use `compiler OPERATION ...`, retaining their existing expression-level operation semantics. The modifier does not change invocation, callable compatibility, effects, errors, ownership, or materialization rules.

makeMemoryRequest is a bodyless compiler intrinsic:

```text
compiler MAPPING makeMemoryRequest(extent: u64, alignment: u64)
    -> MemoryRequest | error<BadConversion>
```

Its accepted validation and ordinary invocation contracts remain unchanged.

The existing bodyless numeric operations floor, ceil, truncate, and round are likewise marked `compiler OPERATION` in their declaration inventories. They remain semantic operations, not ordinary materializing functions. This retrospective marking changes no numeric behavior or type contract.

## Consistency with interfaces and protocols

The same modifier identifies compiler ownership on `compiler interface` declarations. It does not make program-authored lifecycle implementation bodies invisible or intrinsically compiler-implemented. An interface method with a source-written implementation is not a bodyless compiler intrinsic merely because its contract is compiler-owned or its invocation compiler-managed.

The user explicitly retains plain `protocol`: protocol already denotes a compiler-owned declaration category. No `compiler protocol` syntax is added. Protocol implementation methods retain ordinary inspectable bodies, and registration is unchanged.

This decision does not invent new declaration categories for fundamental types, errors, resources, or compiler registry values. A future compiler-owned callable declared without a source body must follow the selected modifier convention; remaining raw-memory and layout declaration inventories still require their own API contracts.

## Integration and audit

SPEC-07 owns bodyless callable declaration behavior; SPEC-09 owns the corresponding OPERATION distinction. SPEC-03 and its appendices index the syntax. The retrospective audit at this decision found makeMemoryRequest plus floor, ceil, truncate, and round. Subsequent P5-MEMORY-04 adds four compiler MAPPING metadata methods: extent and alignment on each of MemoryRequest and MemoryRegion, following this convention. Inspectable protocol and lifecycle implementation bodies were reviewed and are not reclassified. Archived sources remain unchanged.

Complete concrete grammar and remaining representation APIs still block Phase 5 completion. No canonical blocker or chapter readiness status is closed by this decision alone.

## Evidence

- P5-COMPILER-01, user on 2026-10-12 selected A and requested retrospective marking of other compiler-owned bodyless functions.
- The user asked whether using the existing compiler-interface modifier also makes sense for other compiler-owned declarations.
- P5-COMPILER-02, user on 2026-10-12: "B — Keep plain protocol".
- [DEC-BRIDGE-007 compiler-owned lifecycle interfaces](bridge-lifecycle-interfaces.md)
- [DEC-PROTOCOL-001 protocol category and registration](protocol-registration.md)
- [DEC-LAYOUT-002 checked request factory](checked-memory-requests-and-layout-inspection.md)
- [SPEC-06 existing compiler-owned numeric operations](../../specification/06-expressions-and-execution.md#type-conversions)
- [Phase 5 answer log](../../implementation/blockers.md#compiler-owned-function-declaration-discussion)
