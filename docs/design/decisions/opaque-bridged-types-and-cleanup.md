# DEC-BRIDGE-006 — Opaque bridged types and representation cleanup

- **Status:** Accepted direction; detailed grammar and lifecycle integration remain open
- **Date:** 2026-10-07

## Context

Callable bridges have a semantic declaration and an explicitly linked representation implementation. The user initially selected an ordinary representation struct paired by name with an opaque semantic declaration, then corrected that choice to use `implements bridge struct` on the representation side, matching the callable model. The correction supersedes the earlier implicit type-pairing direction.

## Decision

Semantic source declares `bridge struct File`. Representation source supplies `implements bridge struct File`, explicitly implementing that semantic type contract. This is the preliminary type-level counterpart to the accepted callable bridge vocabulary. It does not infer a pair solely from coincident ordinary struct names. Exact module identity, qualification, discovery, collision, generic, and complete grammar rules for the implementation relationship remain open.

[DEC-BRIDGE-010](bridged-object-identity-and-receivers.md) clarifies that these are the contract and selected implementation of one bridged type/object, not two independent File types. Inside the representation struct's methods, `this` is already File and uses ordinary receiver access. No conversion to a separate File backing type is required.

The semantic bridge type adds no semantic fields or newly defined semantic methods. Semantic code may compose the bridged object into a separate ordinary semantic struct when additional fields or methods are needed. How semantic-facing declarations expose representation-defined methods and map their signatures remains open; it is not permission to expose representation-only types.

The later [DEC-BRIDGE-008](nested-bridge-callable-declarations.md) resolves declaration placement: representation-defined methods have signature-only semantic `bridge` declarations inside the opaque type, with nested `implements bridge` counterparts inside the representation type. The explicitly paired enclosing type supplies context for local member names. No semantic fields or method bodies are added; parameter/result mapping remains open.

Construction of a bridged type occurs on the representation side under ordinary struct initialization rules. Semantic code obtains established objects through bridge operations rather than constructing their hidden backing. Successful publication must satisfy the existing complete ownership, lifetime, validity, and cleanup handoff requirements.

The initial baseline preserved ordinary constituent-derived copyability and explicit or inherited `uncopyable`. The later [DEC-BRIDGE-007](bridge-lifecycle-interfaces.md) supersedes that policy for bridged objects with explicit conformance to one of two compiler-owned lifecycle interfaces: copyable with a required `copy` method, or noncopyable with inherited `uncopyable`. Ordinary semantic copy must still produce an independent equivalent value; resource duplication with distinct effects or failures remains an ordinary operation. DEC-BRIDGE-007 subsequently selects an explicit `Self | error<Allocation>` copy result contract, with allocator-governed failure handling at the `copy` operation. DEC-BRIDGE-007 also settles the temporary const copy receiver `this: Self` and universal bare `BEYOND` contracts for both interface declarations and every compiler hook invocation. Complete category and bridge grammar integration remains open.

A representation-only cleanup hook is invoked automatically when final authority over a successfully established object ends. This includes explicit final release and ordinary automatic cleanup paths such as scope exit, replacement, error propagation, and crash unwinding. Releasing a non-final share does not invoke object cleanup; moving the object transfers the cleanup obligation. The hook was initially optional; [DEC-BRIDGE-007](bridge-lifecycle-interfaces.md) makes `cleanup` a required no-result lifecycle method, permitting an explicitly empty implementation.

The hook executes with the established object and its normal fields fully alive. It supplies external-resource cleanup before ordinary compiler-managed field destruction and backing-storage reclamation, rather than manually disposing of normal field values. [DEC-BRIDGE-007](bridge-lifecycle-interfaces.md) selects `cleanup` as the method name and records this supplementary role. The 2026-10-08 clarification in DEC-BRIDGE-007 extends this baseline: partial and complete objects use the same cleanup contract, with currently initialized fields alive and ordinary initialization checks governing access. Compiler cleanup of the remaining initialized fields follows the hook, and ordinary crash-unwinding rules apply. The 2026-10-11 answer in DEC-BRIDGE-007 selects temporary mutable access through `mut this: Self`; the compiler retains teardown authority.

The hook follows the ordinary effect and cleanup failure contracts: external cleanup effects must be accounted for through the call graph, implicit cleanup, and containing aggregates. Automatic cleanup exposes no recoverable error; inability to complete required cleanup becomes `crash`. An explicit operation may report recoverable close failures before final cleanup.

The hook itself supplies additional representation cleanup behavior. This decision introduces no separate mandatory cleanup mechanism and does not claim the compiler can infer unseen foreign resource-release obligations. Binding implementations remain responsible for their foreign contracts, subject to established locally checkable ownership and effect rules.

## Consequences

The semantic type names and owns an opaque established object. Its hidden representation, construction, and cleanup are implemented together on the representation side. Ordinary semantic composition supplies richer application structures without adding a second set of fields or method bodies to the bridged type.

Type and callable bridges now use the same explicit implementation direction recorded in `DEC-BRIDGE-001` and preliminary `implements bridge` vocabulary recorded in `DEC-BRIDGE-003`. The earlier suggestion to change callable pairing to ordinary same-name definitions was withdrawn by the user's correction; no change to callable pairing is made.

`OPEN-BRIDGE-001`, `OPEN-BRIDGE-002`, and `OPEN-PARSER-001` remain open for method exposure, pairing identity, handoff mechanics, and exact cleanup and grammar rules.

## Change record

- 2026-10-07: Superseded ordinary representation `struct` plus implicit same-name pairing with explicit `implements bridge struct` wording. Kept opaque semantic surface, representation construction, and final cleanup behavior. Recorded explicit copy/uncopyable and lifecycle-protocol ideas as unresolved proposals.
- 2026-10-07: `DEC-BRIDGE-007` selects two compiler-owned lifecycle interfaces, explicit copy/uncopyable policy, and required no-result `cleanup` with an allowed empty body. Interface names, category marker, and signatures remain open. Lifecycle-interface conformance applies only to bridged types.

## Evidence

- User decisions and corrections recorded during Phase 5 specification iteration on 2026-10-07.
- [`DEC-BRIDGE-005` specific semantic operations and owned handoffs](semantic-operations-and-owned-handoffs.md)
- [`DEC-BRIDGE-001` callable pairing](bridge-declaration-pairing.md)
- [SPEC-08 copy](../../specification/08-ownership-lifetimes-and-state.md#copy)
- [SPEC-06 completion and cleanup order](../../specification/06-expressions-and-execution.md#completion-and-cleanup-order)
- [`DEC-PROTOCOL-002` automatic foreign handle cleanup](foreign-memory-provider.md)
