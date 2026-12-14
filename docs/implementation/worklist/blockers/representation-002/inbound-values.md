# Convert a pointer into a Skiss value

[Subsections](README.md) · [OPEN-REPRESENTATION-002](../../../../specification/appendices/open-items.md#open-representation-002--raw-pointers-and-addresses)

Write the target-shaped cases for copying an array, mapping optional absence, and establishing shape or framing before converting foreign text. Show where element validity, extent, ownership, and materialization costs or errors enter the conversion. Identify a supplemental operand only if source, target, or the existing helper leaves a concrete required fact missing.

## Check on paper

For a nonoptional copied array, cover null and non-null with zero elements, plus null with positive length. For an optional target, show absence. For NUL-terminated data, use explicit length/framing and keep encoding a separate conversion.

[Foreign closure audit · concrete case matrix](../../../foreign-closure-audit.md#concrete-case-matrix) · [SPEC-11 · operations on foreign owned storage](../../../../specification/11-representation-dialect-and-bridge.md#operations-on-foreign-owned-storage) · [C ABI foreign bindings](../../../../design/decisions/c-abi-foreign-bindings.md)
