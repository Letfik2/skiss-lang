# DEC-BRIDGE-002 — Whole-boundary bridge mapping

- **Status:** Accepted provisional baseline
- **Date:** 2026-09-18

## Context

A semantic contract and its representation implementation often cannot have component-for-component signatures. One semantic value may require several representation values, such as encoded storage plus framing or extent. Conversely, several representation outputs, status values, or handles may establish one semantic value, resource, or error.

Requiring equal arity and positional correspondence would force artificial wrapper aggregates and extra call layers. Defining only global reusable type mappers would also be insufficient for callable-specific ownership, lifetime, resource, status, and guarantee contracts.

## Decision

Bridge mapping is checked over the complete callable boundary. A paired representation implementation may map any number of semantic inputs and result components to any number of representation inputs and result components. Correspondence is explicit and is not inferred from parameter position, matching names, aggregate shape, or physical representation.

The whole-boundary contract may establish value correspondence, semantic guarantees, ownership and lifetime transfer, cleanup, failure translation, and resource effects together. DEC-BRIDGE-011 confirms ordinary implementation bodies and execution rules. Explicit conversion families and remaining boundary contracts stay open under `OPEN-BRIDGE-001` and `OPEN-BRIDGE-002`; no separate mapping-clause language is required.

This is the current Phase 5 baseline and may be refined or superseded if later bridge examples expose an unsound or unimplementable interaction.

## Consequences

A semantic `str` may, for example, materialize representation-owned encoded storage plus explicit length or terminator state. A representation handle and status result may jointly establish one semantic resource or error. Binding authors do not need to distort public semantic contracts to match ABI-oriented shapes.

The user clarified on 2026-10-08 that a semantic aggregate does not need a corresponding representation aggregate declaration. A semantic `Vector3` parameter may map directly through its `x`, `y`, and `z` fields to three native scalar parameters, such as `f32`, when the declared domains and precision permit that representation. No representation `Vector3`, wrapper type, or universal per-type mapper is required. This is an example of the accepted whole-boundary N:M model, not implicit mapping by matching field names. Exact endpoint-binding syntax remains open, and DEC-BRIDGE-004's totality and guarantee requirements remain in force.

The compiler must validate mappings as a connected whole rather than as independent positional conversions. DEC-BRIDGE-011 applies ordinary source execution order. Remaining implementation work includes flow-sensitive guarantee and ownership checking, temporary lifetime, cleanup, declared failure, and diagnostics.

## Evidence

- User decision recorded provisionally during Phase 5 specification iteration on 2026-09-18.
- User aggregate-to-components clarification recorded on 2026-10-08; no counterpart representation aggregate is required.
- [`DEC-BRIDGE-001` paired bridge declarations](bridge-declaration-pairing.md)
- [Semantic/representation bridge](../../specification/11-representation-dialect-and-bridge.md#semanticrepresentation-bridge)
- [Guarantee establishment at the bridge](../../specification/11-representation-dialect-and-bridge.md#guarantee-establishment-at-the-bridge)
