# Map shared values and aggregate components

[Subsections](README.md) · [OPEN-BRIDGE-001](../../../../specification/appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment)

Work the existing `Vector3` example from a semantic value into three native scalars and back to a declared semantic result. Use ordinary code to express explicit N:M correspondence. Direct converted arguments and named converted components are both supported.

## Check on paper

Show a shared `bool`, error, or `none` passing unchanged. Then trace a constituent that requires `to`. Check guarantee establishment on publication, rejection of direct forwarding of semantic-only fields to helpers, and rejection of implicit conversion between look-alike nominal aggregates.

[SPEC-11 · bridge local semantic parameters and component bindings](../../../../specification/11-representation-dialect-and-bridge.md#bridge-local-semantic-parameters-and-component-bindings) · [SPEC-11 · guarantee establishment at the bridge](../../../../specification/11-representation-dialect-and-bridge.md#guarantee-establishment-at-the-bridge) · [Dialect-difference conversion coverage](../../../../design/decisions/dialect-difference-conversion-coverage.md)
