# DEC-BRIDGE-003 — Declarative bridge endpoint mapping

- **Status:** Historical body model superseded by DEC-BRIDGE-011; declaration vocabulary and explicit correspondence retained
- **Date:** 2026-09-18

## Context

Current reading: [DEC-BRIDGE-011](ordinary-bridge-function-bodies.md) confirms ordinary function implementation bodies. The restricted body, symbolic-endpoint-only expression model, special scheduling, and mapping-clause discussion below are historical. They must not be used to restrict ordinary control flow or reopen body-grammar questions. Explicit linkage, declaration vocabulary, dialect boundaries, and whole-boundary checks remain in force.

Whole-boundary N:M mapping needs user-authored correspondence without making semantic values and types ordinary representation-dialect values. A mixed imperative bridge body would weaken the selected dialect boundary, while compiler-only signature matching could not express custom encodings, framing, resources, status translation, ownership, or cleanup.

## Historical decision

A representation bridge implementation describes its whole-boundary correspondence through declarative endpoint mappings. Semantic parameters and results are available there only as symbolic bridge endpoints. They are not ordinary `.rskiss` values and cannot participate in ordinary representation expressions. Representation bindings and the underlying representation callable remain ordinary `.rskiss` values and code.

The later [DEC-BRIDGE-009](bridge-local-semantic-parameters.md) refines source access: semantic-facing parameters are explicitly typed on the `implements bridge` declaration and available only within its privileged mapping context. Direct conversion at a native invocation and named converted-component bindings are both allowed. Semantic-only parameters or projections cannot be forwarded directly to other callables or used outside that bridge. The body remains restricted declarative wiring, with ordinary representation values supplied to its native calls.

DEC-BRIDGE-009 also requires the explicit semantic result contract and permits bridge-local construction of that declared result. Construction and publication do not grant ordinary representation code semantic-value access; all required guarantees and ownership/lifetime contracts remain in force.

The compiler owns mapping dependency analysis, scheduling, proof and validation checks, failure propagation, cleanup, and verification that the complete semantic contract is established. Correspondence is explicit; the compiler does not infer it from names, position, aggregate shape, or physical representation.

The preliminary source vocabulary is:

- `bridge` marks the authoritative semantic contract in `.skiss`;
- `implements bridge` marks the `.rskiss` declaration that explicitly names and implements that semantic contract.

These words and their roles are accepted as discussion and grammar-design anchors. Their exact placement and productions are not final. Clause names and shapes such as `input`, `result`, `call`, or `failure`; clause ordering; mapping-expression grammar; and representation-call binding syntax remain unresolved.

The later [DEC-BRIDGE-008](nested-bridge-callable-declarations.md) selects `bridge KIND name(...) -> ...` and `implements bridge KIND contract(...) -> ...` as the declaration layout, with methods nested in their paired types and local representation member names. Parameter/result handling, full productions, and mapping clauses remain open. In particular, shared-type examples do not require identical dialect signatures or implicit mapping.

This record concerns callable mapping. The later type-specific [DEC-BRIDGE-006](opaque-bridged-types-and-cleanup.md), as corrected by the user, extends `bridge` and `implements bridge` vocabulary to semantic `bridge struct` declarations and representation `implements bridge struct` definitions. The opaque semantic surface remains; callable pairing is unchanged.

## Historical consequences

Dialect isolation remains intact while custom whole-boundary mappings remain expressible and inspectable. Bridge implementations form a restricted declarative contract rather than a third mixed-dialect imperative language.

Parser work may reserve and integrate `bridge` and the sequence `implements bridge` only after their complete productions are selected. Examples using additional clause vocabulary remain illustrative rather than normative.

## Evidence

- User clarification on 2026-10-11 supersedes this body model under DEC-BRIDGE-011.
- User decision recorded during Phase 5 specification iteration on 2026-09-18.
- [`DEC-BRIDGE-001` paired bridge declarations](bridge-declaration-pairing.md)
- [`DEC-BRIDGE-002` whole-boundary bridge mapping](whole-boundary-bridge-mapping.md)
- [Semantic/representation bridge](../../specification/11-representation-dialect-and-bridge.md#semanticrepresentation-bridge)
