# Check instance size and required alignment

[Subsections](README.md) · [OPEN-REPRESENTATION-003](../../../../specification/appendices/open-items.md#open-representation-003--alignment-layout-and-packing)

Integrate `value.byteSize()` and `value.byteAlignment()` as bodyless `compiler MAPPING` methods with temporary const receivers and `u64` results. Reuse SPEC-11’s applicability cases for ordinary representation scalars, structs, arrays, and sums of known concrete representation.

## Check on paper

Use an inline field with padding and a value with separate backing to check what counts toward direct size. Use a packed field to distinguish required alignment from proven storage alignment. Check the semantic-source and sealed-carrier exclusions.

[SPEC-11 · aggregate layout direction](../../../../specification/11-representation-dialect-and-bridge.md#aggregate-layout-direction) · [Checked requests and layout queries](../../../../design/decisions/checked-memory-requests-and-layout-inspection.md)
