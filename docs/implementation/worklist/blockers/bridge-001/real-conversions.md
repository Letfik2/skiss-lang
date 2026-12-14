# Write the real and floating-point crossing cases

[Subsections](README.md) · [OPEN-BRIDGE-001](../../../../specification/appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment)

Cover `real<P>` and `f16`, `f32`, and `f64` in both directions. For each direction state the source range and precision obligations, including which native values the semantic destination admits. Carry through the accepted nearest rounding with ties away from zero where the conversion is admitted.

## Check on paper

Show an admitted tie and a conversion whose source facts cannot establish the destination contract. Keep semantic result materialization and its declared failures visible.

[Bridge-local semantic parameters · native floating point conversion rounding](../../../../design/decisions/bridge-local-semantic-parameters.md#native-floating-point-conversion-rounding) · [SPEC-11 · cross dialect conversion coverage and shared types](../../../../specification/11-representation-dialect-and-bridge.md#cross-dialect-conversion-coverage-and-shared-types) · [Total logical mappings](../../../../design/decisions/proof-only-bridge-mapping.md)
