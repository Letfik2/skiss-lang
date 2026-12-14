# DEC-BRIDGE-001 — Paired bridge declarations

- **Status:** Accepted
- **Date:** 2026-09-18
- **Last updated:** 2026-11-18

## Context

The semantic/representation bridge requires both a semantic-facing contract and a representation-facing implementation. The source model already selects exactly one of two dialects by file extension: `.skiss` for semantic source and `.rskiss` for representation source. A single declaration containing both contracts would therefore expose one dialect's types inside the other dialect's source context.

## Decision

Each callable bridge uses a pair of explicitly linked declarations:

- an authoritative semantic-facing contract in `.skiss`, using only shared and semantic-dialect types;
- a representation implementation in `.rskiss`, using only shared and representation-dialect types, which explicitly names the semantic contract it implements.

[DEC-BRIDGE-010](bridged-object-identity-and-receivers.md) clarifies their identity: the declaration and implementation describe one callable across the dialect border, not two independent functions. Explicit linkage connects its contract to its body; it is not a conversion between callable identities. Later source-privilege refinements remain documented below.

The semantic contract does not name or otherwise depend on its representation implementation. Pairing therefore points from representation source to the semantic contract, not from semantic source to a representation contract. Every bridge declaration in the selected package's module closure must resolve to exactly one representation implementation for the compilation target, including unused declarations.

The bridge is not a third source dialect and introduces no third file extension. Pairing is explicit rather than inferred from coincident names or signatures. Later decisions select declaration prefixes, one bridged identity, and ordinary implementation bodies. Package/module-based implementation selection is defined below; complete grammar and boundary-validation integration remain under `OPEN-BRIDGE-001` and `OPEN-BRIDGE-002`.

The later type-specific decision [DEC-BRIDGE-006](opaque-bridged-types-and-cleanup.md), as corrected by the user, extends the explicit implementation direction to opaque semantic `bridge struct` declarations and representation `implements bridge struct` definitions. The earlier implicit same-name type-pairing proposal is superseded; callable pairing remains as recorded here.

[DEC-BRIDGE-008](nested-bridge-callable-declarations.md) subsequently selects signature-only semantic bridge methods inside the semantic bridge type and nested representation bridge implementations. The explicitly paired enclosing type supplies semantic ownership context, so the nested member uses a local name rather than repeating its qualified owner. Parameter/result handling and full grammar remain open; neither ordinary same-name pairing nor implicit value correspondence is introduced.

[DEC-BRIDGE-009](bridge-local-semantic-parameters.md) supersedes the representation-signature restriction above for bridge parameters: an `implements bridge` callable must explicitly declare its semantic-facing parameters, with semantic-value access privileged only inside that callable. Direct forwarding of semantic-only values into other calls and use outside the bridge are compile errors; native helper calls receive explicitly mapped representation values. General representation source and foreign adapters retain their dialect restrictions. Result-side details remain open.

The same decision subsequently confirms explicit repetition of semantic result contracts and bridge-local construction of the declared result. Result publication to semantic callers is permitted while ordinary representation/helper access to semantic-only values remains prohibited. Exact name lookup and conversion rules remain open.

### Package-based implementation selection and completeness

The selected package's roots and transitive module closure supply its bridge implementations. Each implementation explicitly names the semantic contract it implements. An implementation module may be a package root or ordinary dependency; availability in the project module table alone does not include or select it. Existing module bindings and package roots select the backend without a separate bridge-selection table, priority, or fallback rule. The semantic API remains independent of its implementation.

Every bridge declaration in that closure requires exactly one matching implementation, including unused callables, bridged types, and declared bridge methods. Missing or ambiguous implementations are compile errors. Selection and completeness do not depend on call reachability, callable-value use, or type instantiation. Ordinary lookup, overload, generic, and nested-method pairing rules remain applicable.

This policy keeps completeness at the existing module/package level and avoids a separate usage analysis for bridge declarations. SPEC-11 owns the canonical rules and representative valid/invalid cases.

## Consequences

Each half remains type-checked under its own dialect boundary. Representation details do not become nameable in semantic source, and semantic-only types do not become generally available in representation source. The compiler checks the linked pair as one bridge contract and owns the transition between them.

Semantic APIs remain independent of their backends. A representation implementation depends on and satisfies the semantic contract, so replacing an implementation does not require changing semantic source. Missing or ambiguous implementations are invalid even when the declaration is unused. Selection follows the existing package/module closure without a separate bridge configuration mechanism.

This adds an explicit pairing rule and two source declarations for each bridge, but preserves the established extension-selected two-dialect model and keeps both contracts inspectable.

## Evidence

- User decision recorded during Phase 5 specification iteration on 2026-09-18.
- [Representation layer and dialect boundary](../../specification/11-representation-dialect-and-bridge.md#representation-layer-and-dialect-boundary)
- [Semantic/representation bridge](../../specification/11-representation-dialect-and-bridge.md#semanticrepresentation-bridge)
- [`DEC-ABI-001` sealed ABI carriers](c-abi-foreign-bindings.md)

- P5-BRIDGE-SELECTION-01/02, user on 2026-11-18 selects the existing package/module structure and errors for ambiguous implementations, and requires implementations regardless of usage to avoid special tracking of bridge-function use.