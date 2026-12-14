# PROP-BRIDGE-001 — Explicit lifecycle contracts for bridged types

- **Status:** Lifecycle policy and hook signatures resolved by DEC-BRIDGE-007; category and bridge grammar integration remains open
- **Normative:** No
- **Related items:** `OPEN-BRIDGE-001`, `OPEN-BRIDGE-002`, `OPEN-PARSER-001`
- **Date:** 2026-10-07

## Source basis

The user selected preliminary `bridge struct` semantic declarations paired with `implements bridge struct` representation definitions under [DEC-BRIDGE-006](../decisions/opaque-bridged-types-and-cleanup.md). The semantic type remains opaque and construction occurs on the representation side. [DEC-BRIDGE-007](../decisions/bridge-lifecycle-interfaces.md) subsequently selects two compiler-owned lifecycle interfaces: required `copy` and `cleanup`, or inherited `uncopyable` and required `cleanup`. Cleanup has no result and may be implemented with an empty body. These confirmed choices supersede the optional-hook baseline. Hook signatures and invocation policy are now accepted; complete category and bridge grammar integration remains open.

## User proposal

Every representation bridge type could be required to supply an explicit copy contract or declare `uncopyable`. A cleanup contract might also be required. A compiler-owned protocol might formalize these obligations so compiler-initiated copying and destruction have an inspectable typed contract.

The motivation is that structurally copyable backing, such as a numeric foreign handle, does not prove independent resource duplication. The accepted direction is now the two compiler-owned interfaces in `DEC-BRIDGE-007`, with required copy policy and cleanup. No new registered protocol or change to registration rules is selected.

The user selected compiler-owned interfaces because protocols currently require registration. The existing `ForeignMemoryHandle` interface is the direct precedent for compiler-invoked lifetime cleanup without a registry of implementation instances. The preliminary source modifier `compiler interface` is selected for both bridge lifecycle contracts. On 2026-10-08 the user finalized `Bridge` and `CopyableBridge` as current names, permitting later revision. Required copy produces a fresh equivalent result and permits failure according to the selected allocator. The user clarified that `compiler interface` also applies to `ForeignMemoryHandle`; `ForeignMemoryProvider` retains its registered protocol category.

## Existing constraints

- Ordinary aggregate copyability derives from constituents and explicit or inherited `uncopyable`. Semantic copy creates an independent equivalent value; resource duplication with distinct effects or failure behavior remains an ordinary operation.
- `protocol` is an inspectable compiler-owned nominal contract with compiler-specific static checks and authority rules. Only compiler/toolchain code may declare one; program code implements it nominally. Current protocols require registered implementations before operations, with compiler-owned registration lifetime and pinning semantics.
- `ForeignMemoryHandle` is a compiler-owned interface with an automatic lifetime cleanup contract, rather than a registered protocol. This established special case means automatic cleanup alone does not already imply a protocol in the current specification.
- The compiler checks locally enforceable obligations; it does not prove arbitrary foreign cleanup or duplication correct.
- The noncopyable and copyable lifecycle interfaces are parallel alternatives. Incorporating the noncopyable contract would inherit `uncopyable`, so it cannot be the parent of the copyable contract.

## Open design questions

1. What are the complete productions for the selected preliminary `compiler interface` modifier? Current interface names are settled.
2. How are the accepted declarations and ordinary nominal incorporation forms integrated into the complete bridge grammar? Hook signatures and callable kinds are settled; grammar assembly does not reopen them.

## Resolved continuation questions

On 2026-10-11 the user confirmed exactly one of `Bridge` or `CopyableBridge`, including inherited conformance; missing or contradictory copy policies are invalid. The user selected `mut this: Self` for lifecycle cleanup, giving the hook temporary mutable access while the compiler retains teardown authority and completes remaining field/storage destruction. Partial and complete objects retain the same hook and initialized-field checks. This does not alter `ForeignMemoryHandle`'s consuming cleanup. These are accepted answers under [DEC-BRIDGE-007](../decisions/bridge-lifecycle-interfaces.md), not remaining proposal alternatives.

The user subsequently selected compiler-only bridge lifecycle cleanup. Explicit program invocation or extraction as a callable value is invalid. Ordinary release continues to trigger compiler teardown; early resource-close operations and ForeignMemoryHandle's consuming cleanup retain their separate established contracts.

The user selected an explicit `Self | error<Allocation>` copy result contract in every allocator context, with ordinary error propagation inside the hook. The `copy` operation follows the selected allocator's existing failure contract and established proofs. Context-dependent hook result-signature alternatives are not selected. The user then selected compiler-only copy-hook invocation through ordinary `copy` syntax; explicit calls and callable-value extraction are invalid.

The copy receiver is now selected as temporary const access through `this: Self`. Both lifecycle interfaces declare bare `BEYOND` methods, and every compiler hook invocation retains that universal contract. The user rejected concrete-hook effect narrowing because interface declarations need one fixed kind. Source preservation, independent equivalence, allocator-governed failure, and ordinary conformance requirements remain in force. Complete category and bridge grammar integration remains open.

## Evidence

- User proposals during Phase 5 specification iteration on 2026-10-07.
- User naming, copy, and unified partial/complete cleanup decisions on 2026-10-08.
- User exclusive-conformance clarification and temporary mutable cleanup receiver selection on 2026-10-11.
- User compiler-only bridge lifecycle cleanup selection on 2026-10-11.
- User explicit copy result-contract selection on 2026-10-11.
- User compiler-only copy-hook invocation through ordinary copy syntax on 2026-10-11.
- User temporary const copy receiver and universal BEYOND lifecycle-interface/invocation selections on 2026-10-11.
- [DEC-PROTOCOL-001](../decisions/protocol-registration.md)
- [DEC-PROTOCOL-002](../decisions/foreign-memory-provider.md)
- [SPEC-08 copy](../../specification/08-ownership-lifetimes-and-state.md#copy)
