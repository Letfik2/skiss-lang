# Resolve one stored field to a byte offset

[Subsections](README.md) · [OPEN-REPRESENTATION-003](../../../../specification/appendices/open-items.md#open-representation-003--alignment-layout-and-packing)

Integrate `value.byteOffset("fieldName")` for ordered and default-layout representation structs. Resolve one compile-time field name by ordinary visibility and promotion. Measure from the receiver to a field in its direct representation. An observed default-layout offset carries no stability promise.

## Check on paper

Exercise a direct field and an unambiguous inline promoted field. Check a dotted name, an inaccessible or ambiguous field, a separately allocated target, and a non-struct receiver. Use the accepted bodyless `compiler MAPPING`, temporary const receiver, `u64`, and no-recoverable-error contract.

[SPEC-11 · aggregate layout direction](../../../../specification/11-representation-dialect-and-bridge.md#aggregate-layout-direction) · [Checked requests and layout queries](../../../../design/decisions/checked-memory-requests-and-layout-inspection.md)
