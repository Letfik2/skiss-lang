# Deferred-item review

[Worklist](../README.md)

The [registry](../../../specification/appendices/open-items.md) tracks 25 deferred parent items. The tables below those parents give 105 separately addressable decisions. All remain proposals under [first-compiler scope](../../../design/decisions/first-compiler-scope.md). Review order carries no acceptance or dependency.

## How to decide one item

Use the row ID and, for repeatable rows, name the exact subject. For example, accepting `OPERATOR-001-01` for `+=` leaves `-=` undecided. Accepting `RESOURCE-002-01` for network says nothing about clock or mandatory profiles. Record the scope, outcome, reason and owning rule for each decision. Keep the parent deferred while questions remain.

| Kind | What acceptance adds |
| --- | --- |
| Inventory | A checked description of an existing rule. |
| Policy | A guarantee about identity, availability or exposure. |
| Library | A standard way to obtain a result that source or an adapter can already produce, sometimes at extra cost. |
| Syntax | A spelling for a behavior. State its meaning even if no corresponding named API is selected. |
| Capability | New language, checking, storage or execution behavior. A partial workaround may still exist. |
| Tooling | A host, build or implementation convention. |

Each row includes the minimum semantics needed to make its own case usable. For example, a packed field needs a physical bit order even if standalone bit values never ship. A bit literal could target existing storage. Do not assume sibling proposals, an implicit prelude or an available C helper. Where a helper is mentioned, the project must supply or import it and account for its effects.

## Suggested review order

1. Check [existing names](values-and-libraries/predefined-library.md), [resource identities](concurrency-and-resources/fundamental-resources.md) and [allocator availability](values-and-libraries/predefined-allocators.md) against portable examples.
2. Try [bit manipulation](representation/bitwise-operators.md), [text processing](values-and-libraries/string-access.md) and [aggregate state](values-and-libraries/aggregate-state.md) with the current rules.
3. During [Phase 6](../../../migration_guide.md#phase-6--validate-the-specification), prioritize remaining rows when an example exposes a gap. Leave target-specific choices for a concrete host or runtime.

For each trial write the smallest valid case and a nearby invalid case. Check grammar, terminology, expected diagnostics and observable behavior, including both bridge directions where relevant. Turn cases into tests when practical. If current rules suffice, record the solution. If rules disagree, repair the owning rule. If a valid use case remains impossible or costly, identify the smallest decision that changes the outcome.

## Modules, packages, and tooling

- [OPEN-MODULE-003 — Implementation authority beyond modules](modules-and-tooling/module-authority.md)
- [OPEN-PACKAGE-001 — Publication and version management](modules-and-tooling/package-publication.md)
- [OPEN-TOOLING-001 — External entry API and CLI spelling](modules-and-tooling/external-entry.md)

## Generics, proofs, and metaprogramming

- [OPEN-GENERIC-002 — Associated types and values](generics-and-proofs/associated-types-and-values.md)
- [OPEN-GENERIC-003 — Arbitrary compile-time predicates](generics-and-proofs/compile-time-predicates.md)
- [OPEN-GENERIC-004 — Specialization hierarchies](generics-and-proofs/specialization.md)
- [OPEN-GENERIC-005 — Variadic generic parameter packs](generics-and-proofs/parameter-packs.md)
- [OPEN-GUARANTEE-001 — Mechanically checked proof syntax](generics-and-proofs/restricted-proofs.md)
- [OPEN-META-001 — Reflection and structural compile-time iteration](generics-and-proofs/reflection-and-iteration.md)
- [OPEN-META-002 — Source and AST macros](generics-and-proofs/macros.md)

## Values, state, and library inventories

- [OPEN-STRING-001 — String access and counting operations](values-and-libraries/string-access.md)
- [OPEN-ENUM-001 — Enum metadata operations](values-and-libraries/enum-metadata.md)
- [OPEN-OPERATOR-001 — Compound and in-place operators](values-and-libraries/compound-operators.md)
- [OPEN-PREDEFINED-001 — Predefined library inventories](values-and-libraries/predefined-library.md)
- [OPEN-STATE-001 — Aggregate state guarantees over fields](values-and-libraries/aggregate-state.md)
- [OPEN-ALLOCATOR-002 — Standard allocator inventory](values-and-libraries/predefined-allocators.md)

## Representation and foreign calls

- [OPEN-FOREIGN-001 — Narrower foreign callable contracts](representation/narrower-foreign-callables.md)
- [OPEN-REPRESENTATION-005 — Low-level concurrency primitives](representation/low-level-concurrency.md)
- [OPEN-REPRESENTATION-006 — Bitwise operator inventory](representation/bitwise-operators.md)
- [OPEN-REPRESENTATION-007 — Additional numeric widths](representation/numeric-widths.md)
- [OPEN-REPRESENTATION-008 — Volatile access](representation/volatile-access.md)
- [OPEN-REPRESENTATION-009 — Native sub-byte bit-sequence storage](representation/sub-byte-storage.md)

## Concurrency and resources

- [OPEN-CONCURRENCY-005 — Unstructured concurrency features](concurrency-and-resources/unstructured-concurrency.md)
- [OPEN-RESOURCE-001 — Resource instances and access modes](concurrency-and-resources/instance-and-access-modes.md)
- [OPEN-RESOURCE-002 — Canonical fundamental resource inventory](concurrency-and-resources/fundamental-resources.md)
