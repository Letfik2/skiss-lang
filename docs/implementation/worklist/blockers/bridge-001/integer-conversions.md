# Write the integer crossing cases

[Subsections](README.md) · [OPEN-BRIDGE-001](../../../../specification/appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment)

Cover semantic `int` and the portable signed and unsigned representation widths in both directions. State which source-domain facts establish representability and any destination guarantee. Keep explicit representation-side validation before a logical crossing.

## Check on paper

Trace a bounded value that fits, a signed value proposed for an unsigned target, and a return into a constrained semantic domain. For each, show what the compiler can prove and where it must reject an unproved mapping.

[SPEC-11 · type system distinction](../../../../specification/11-representation-dialect-and-bridge.md#type-system-distinction) · [SPEC-11 · cross dialect conversion coverage and shared types](../../../../specification/11-representation-dialect-and-bridge.md#cross-dialect-conversion-coverage-and-shared-types) · [Total logical mappings](../../../../design/decisions/proof-only-bridge-mapping.md)
