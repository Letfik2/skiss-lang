# DEC-LAYOUT-001 — Shared power-of-two alignment domain

- **Status:** Accepted starting baseline
- **Date:** 2026-10-11

## Context

SPEC-11 requires explicit aggregate alignment for `ordered<N>` structs. DEC-PROTOCOL-002 requires one compiler-internal alignment meaning across memory requests, regions, providers, allocators, and foreign adoption, expressed with ordinary representation integers. Accepted alignment values were still unspecified.

## Decision

Valid alignments are positive powers of two supported by the selected compilation target: 1, 2, 4, 8, and so on, subject to target support. Zero, negative values, non-powers such as 3, and unsupported powers of two are invalid.

This domain applies consistently to `ordered<N>`, `MemoryRequest`, `MemoryRegion`, memory-provider and allocator contracts, and foreign-memory adoption. No public nominal alignment type is introduced.

The user accepts this as sufficient to start, rather than as an irrevocable restriction on future language versions.

## Preserved contracts and remaining work

Explicit padding, declaration-order layout, size divisibility, safe packed-field access, and separate C ABI identity remain unchanged. Provider and adoption error contracts remain unchanged. This decision selects valid values only; it does not select runtime operand validation, request-construction syntax, layout-inspection spelling, or zero-extent behavior.

Subsequent [DEC-LAYOUT-002](checked-memory-requests-and-layout-inspection.md) selects checked request construction, positive request extents, and offset-inspection applicability. This record preserves the earlier value-domain decision; API spelling and integration remain open.

OPEN-REPRESENTATION-003 remains Open for remaining contracts and integration. No chapter readiness status changes.

## Evidence

- P5-ALIGNMENT-01, user on 2026-10-11: "Let's do A. Good enough to start."
- [DEC-PROTOCOL-002 shared contextual evidence](foreign-memory-provider.md)
- [SPEC-11 alignment domain](../../specification/11-representation-dialect-and-bridge.md#alignment-domain)
- [Phase 5 answer log](../../implementation/blockers.md#next-unresolved-group-raw-memory-and-layout)
