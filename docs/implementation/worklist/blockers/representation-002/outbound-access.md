# Pass Skiss storage to C

[Subsections](README.md) · [OPEN-REPRESENTATION-002](../../../../specification/appendices/open-items.md#open-representation-002--raw-pointers-and-addresses)

Specify how read-only temporary access ends and when direct writable access has sufficient representation, extent, alignment, and mutable authority. Where it does not, trace C-local output storage through a successful foreign result and explicit output translation.

## Check on paper

Trace a call-bounded source temporary and one longer retention. On each successful retaining path, identify the unique backing or owned copy in the handle. Reject retained shared borrowing and implicit write-back.

[SPEC-11 · sealed abi carriers and semantic memory access](../../../../specification/11-representation-dialect-and-bridge.md#sealed-abi-carriers-and-semantic-memory-access) · [Foreign closure audit · concrete case matrix](../../../foreign-closure-audit.md#concrete-case-matrix) · [C ABI foreign bindings](../../../../design/decisions/c-abi-foreign-bindings.md)
