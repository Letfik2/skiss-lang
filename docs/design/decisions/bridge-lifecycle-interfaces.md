# DEC-BRIDGE-007 — Compiler-owned bridge lifecycle interfaces

- **Status:** Accepted lifecycle policy, hook signatures, and compiler-only invocation; complete category and bridge grammar integration remain open
- **Date:** 2026-10-07
- **Last updated:** 2026-10-11

## Context

Ordinary aggregate copyability can derive from structurally copyable backing even when that backing denotes an independently owned external resource. Bridged objects also need compiler-initiated cleanup. `ForeignMemoryHandle` already provides a compiler-owned interface with lifetime interactions without registered implementation instances.

## Decision

Add two compiler-owned lifecycle interfaces for bridged objects:

- `Bridge`, a noncopyable contract requiring inherited `uncopyable` and a `cleanup` method;
- `CopyableBridge`, a copyable contract requiring `copy` and `cleanup` methods.

`cleanup` is an explicitly implemented no-result method. A valid implementation may have an empty body when ordinary backing/field cleanup suffices. Absence of extra work does not permit omission of the required method. The accepted cleanup method name is `cleanup`, superseding the unresolved `released`/`destroyed` hook naming in `DEC-BRIDGE-006`.

The compiler uses these specific contracts for lifecycle operations. They require no registration or pinning of implementation instances. Program code cannot create compiler interaction semantics merely by declaring an ordinary interface or a method with the same spelling. The preliminary declaration modifier is `compiler interface` for both bridge lifecycle contracts and for the existing `ForeignMemoryHandle` interface. Only compiler/toolchain declarations may introduce these privileged contracts; program code implements them through ordinary nominal conformance. Complete declaration productions and lexical reservation remain open.

Every `implements bridge struct` representation implementation must conform to exactly one of `Bridge` or `CopyableBridge`, including conformance inherited through other interfaces. Neither contract, both contracts, or `CopyableBridge` combined with explicit or inherited `uncopyable` is a compile error. This explicitly declares copy policy rather than relying solely on constituent-derived copyability. The requirement applies to bridged types only, not callable bridges. The 2026-10-11 answer confirms this exclusive interpretation of the existing parallel alternatives.

The required `copy` produces a fresh, independently owned, semantically equivalent result of the same bridged type. Its receiver is `this: Self`, providing temporary const access to the initialized source without transferring ownership or requiring mutable access. Copy preserves the source under the existing ordinary copy rules. Its explicitly written result contract is `Self | error<Allocation>` in every allocator context. The hook uses ordinary error handling and may propagate allocation failure through this declared sum; no compiler-supplied context-dependent hook result signature is selected. The `copy` operation exposes or excludes allocation failure according to the selected allocator's existing fallibility contract and established proofs. An infallible-only copy restriction is not selected. Resource duplication with distinct effects or failures remains an ordinary operation rather than semantic copy. The cleanup receiver and no-result contract are defined below. The previously accepted final-authority cleanup behavior remains a constraint.

The lifecycle `copy` hook is compiler-only. Source requests copying through ordinary `copy` syntax; the compiler invokes the selected hook and applies the established allocator-governed result handling. Explicit method calls to the hook and extraction as a callable value for indirect invocation are compile errors in either dialect, including inside a lifecycle implementation. Copying eligible components through ordinary `copy` syntax remains permitted under the existing rules.

## Hook signatures and callable kind

The compiler-owned interface declarations use one fixed callable kind, bare `BEYOND`, for every lifecycle method:

```text
compiler interface Bridge {
    uncopyable
    BEYOND cleanup(mut this: Self)
}

compiler interface CopyableBridge {
    BEYOND copy(this: Self) -> Self | error<Allocation>
    BEYOND cleanup(mut this: Self)
}
```

Every compiler invocation of either hook uses that universal external contract. The compiler does not narrow the invocation to a concrete implementation's callable kind or resource set, even when the body is empty or performs only internal work. Ordinary callable compatibility still governs implementation conformance; a stronger implementation contract does not narrow compiler-mediated invocation effects. The proposal to use concrete hook effects for lifecycle invocation is not selected.

The universal effect propagates through explicit copy syntax, implicit teardown, containing aggregates, and the ordinary call graph. Any reachable hook invocation therefore requires a compatible `BEYOND` caller contract and conservatively overlaps every external resource for concurrency checking. `MAPPING` and `WITHIN` cannot execute these hooks. Merely naming or temporarily observing a bridged type does not itself invoke a hook or introduce an external effect. Allocator fallibility, semantic copy equivalence, foreign-call restrictions, and all declared API limits remain in force.

These are the accepted hook signatures under the selected `compiler interface` wording. Complete category productions and lexical integration remain tracked under `OPEN-PARSER-001`; this record does not claim the whole bridge grammar is complete.

## Naming and preliminary category wording

On 2026-10-08 the user finalized `Bridge` and `CopyableBridge` for the current baseline, explicitly allowing later revision rather than treating the names as permanent. `Bridgable` was previously considered and is not selected. The user selected `compiler interface` as preliminary wording for both contracts, retaining `interface` rather than replacing it. On 2026-10-11 the user confirmed exactly-one conformance, clarifying the intended exclusive policy rather than selecting a new alternative.

The user clarified that the additional interface is `ForeignMemoryHandle`, not `ForeignMemoryProvider`. Its declaration uses `compiler interface` wording while preserving its accepted methods and lifetime contract. `ForeignMemoryProvider` remains a registered protocol under `DEC-PROTOCOL-002`.

## Cleanup role and ordering

The lifecycle cleanup receiver is `mut this: Self`, providing temporary mutable access rather than consuming object authority. The compiler retains teardown authority, invokes the hook, then completes remaining field destruction and storage reclamation. The hook receives no persistent ownership authority to move, share, return, or retain the receiver. Its access is bounded by that invocation. This receiver choice does not change `ForeignMemoryHandle`'s separately accepted consuming cleanup contract. Its fixed `BEYOND` callable kind is defined above.

Bridge lifecycle `cleanup` is invoked only by compiler-managed teardown. Program source cannot explicitly invoke the hook, including from another lifecycle body, or obtain it as a callable value for indirect invocation. Such uses are compile errors in either dialect. The implementation remains an explicitly written required method, but conformance does not grant program invocation authority. Ordinary `release` and automatic final-authority cleanup still trigger compiler invocation. Explicit early resource closure may use a separately declared ordinary operation with its own validity, state, error, and effect contract, as already permitted by DEC-BRIDGE-006. This restriction does not change `ForeignMemoryHandle`'s separately accepted consuming cleanup method or ordinary methods merely sharing the name `cleanup`.

Partial and complete objects use the same `cleanup` method and contract. Cleanup does not require whole-object initialization and is not skipped merely because construction failed before the object was complete. The method observes the object's current initialization state and may use ordinary initialization checks to determine which obligations exist. Access to a field still requires that field to be proven initialized; the hook does not make uninitialized fields valid values or permit assumptions that require a complete object.

`cleanup` supplements ordinary compiler-managed destruction. It executes before field destruction, with all currently initialized fields still alive, and provides the opportunity to clean external resources, references, or other representation-specific obligations that ordinary field cleanup does not cover. It does not replace field destruction or require the implementation to manually dispose of normal field values. There is no separate partial-object hook, overload, or cleanup mode.

After the hook completes, the compiler cleans the remaining initialized fields under the existing deterministic rules, then reclaims backing storage when the allocator permits. For incomplete construction this means only successfully initialized components, in reverse initialization order. Cleanup failure follows the existing SPEC-06 crash-unwinding rules, including continued cleanup and primary/secondary crash diagnostics; unified cleanup does not add a new failure mechanism.

## Supersession and consequences

For bridged objects, this decision supersedes the optional-hook and wholly constituent-derived copy-policy baseline in `DEC-BRIDGE-006`: cleanup is required through the lifecycle contract and copy policy is explicit. Ordinary non-bridged structs retain their existing rules. `ForeignMemoryHandle` and registered protocols retain their accepted contracts.

The 2026-10-08 clarification extends the earlier established-object description to partial objects through the same cleanup contract. It supersedes any interpretation that the hook requires a fully initialized object or that partial cleanup needs a distinct hook. Ordinary initialized-field cleanup and hook-before-field ordering remain unchanged.

`OPEN-BRIDGE-001`, `OPEN-BRIDGE-002`, and `OPEN-PARSER-001` remain open for complete category grammar, bridge pairing and discovery, construction/handoff checks, and remaining method-signature agreement. Lifecycle interface names, exclusive conformance, hook receiver/result signatures, fixed universal `BEYOND` invocation, and compiler-only access are resolved.

## Continuation answers

- **P5-LIFECYCLE-01, confirmed:** “Finalize those names for now. Doesn't need to be a hard absolute, but we're going with it for now.” Current names are `Bridge` and `CopyableBridge`; later revision remains possible.
- **P5-LIFECYCLE-02, confirmed:** “Yes, fresh equivalent result, allow failure according to allocator.” Copy semantics and allocation failure follow the contract above; exact source signature and callable-kind spelling still require definition.
- **P5-LIFECYCLE-03, confirmed:** After suggesting initialization checks in the same hook, the user clarified: “I literally don't think partial-object cleanup should be different from 'full-object' cleanup.” One cleanup contract covers both states; initialization checks govern access to the state that actually exists.
- **P5-LIFECYCLE-04, confirmed clarification (2026-10-11):** “Yes, exactly one of `Bridge` or `CopyableBridge`. I thought that was decided...” Exactly-one conformance and rejection of missing or contradictory policies are recorded above. This resolves the earlier registry's exclusivity-diagnostics gap without changing the intended parallel-alternative policy.
- **P5-LIFECYCLE-05, confirmed (2026-10-11):** “Sure, go with A.” Option A is temporary mutable access through `mut this: Self`, with compiler-retained teardown authority and subsequent compiler cleanup of remaining initialized fields.
- **P5-LIFECYCLE-06, confirmed (2026-10-11):** “Compiler only”. Bridge lifecycle cleanup is reserved to compiler teardown; explicit source invocation is invalid. This does not restrict ordinary `release`, independently declared resource-close operations, or `ForeignMemoryHandle`'s separate consuming cleanup contract.
- **P5-LIFECYCLE-07, confirmed (2026-10-11):** “A”. The copy hook explicitly declares `Self | error<Allocation>`, with ordinary hook error propagation and existing allocator-governed failure handling at the `copy` operation. This answer did not select the receiver or callable kind; P5-LIFECYCLE-08 subsequently settles hook invocation authority.
- **P5-LIFECYCLE-08, confirmed (2026-10-11):** “Yes, compiler only through `copy` syntax.” The lifecycle copy hook is compiler-only; source uses ordinary `copy` syntax. Explicit hook calls and callable-value extraction are invalid. P5-LIFECYCLE-09 and P5-LIFECYCLE-10 subsequently settle the copy receiver and lifecycle callable kinds.
- **P5-LIFECYCLE-09, confirmed (2026-10-11):** “1. A.” The copy receiver is `this: Self`, providing temporary const access while preserving the initialized source and its ownership.
- **P5-LIFECYCLE-10, confirmed (2026-10-11):** User selected B and explained that an interface declaration must settle on one callable kind. Both interfaces declare bare `BEYOND` lifecycle methods, and every hook invocation retains that universal contract. Concrete-effect narrowing from option A is not selected.

## Evidence

- User decisions during Phase 5 specification iteration on 2026-10-07.
- User naming, copy, and unified partial/complete cleanup decisions recorded on 2026-10-08.
- User exclusive-conformance clarification and cleanup receiver selection recorded on 2026-10-11.
- User compiler-only bridge lifecycle cleanup selection recorded on 2026-10-11.
- User explicit copy result-contract selection recorded on 2026-10-11.
- User compiler-only copy-hook invocation through ordinary copy syntax recorded on 2026-10-11.
- User temporary const copy receiver and fixed universal BEYOND lifecycle-contract selections recorded on 2026-10-11.
- [`DEC-BRIDGE-006` opaque bridged types](opaque-bridged-types-and-cleanup.md)
- [`DEC-PROTOCOL-002` compiler-owned foreign handle interface](foreign-memory-provider.md)
- [`DEC-PROTOCOL-001` registered protocols](protocol-registration.md)
- [SPEC-08 ordinary copy semantics](../../specification/08-ownership-lifetimes-and-state.md#copy)
- [SPEC-06 completion and cleanup order](../../specification/06-expressions-and-execution.md#completion-and-cleanup-order)
