# Convert C scalars and projected constituents

[Subsections](README.md) · [OPEN-REPRESENTATION-002](../../../../specification/appendices/open-items.md#open-representation-002--raw-pointers-and-addresses)

Enumerate the selected C profile’s scalar/status mappings. Distinguish exact conversions, defined value-dependent conversions, and unsupported mappings. Follow struct members, fixed-array elements, and the chosen union member through sealed projections to explicit constituent conversion.

## Check on paper

Use an exact C `bool` conversion, a fallible numeric conversion, and a projected field. Show where `BadConversion` is possible, where a mapping is a compile error, and where the adapter relies on the selected union member being valid.

[Foreign closure audit · concrete case matrix](../../../foreign-closure-audit.md#concrete-case-matrix) · [SPEC-11 · sealed abi carriers and semantic memory access](../../../../specification/11-representation-dialect-and-bridge.md#sealed-abi-carriers-and-semantic-memory-access) · [C ABI foreign bindings](../../../../design/decisions/c-abi-foreign-bindings.md)
