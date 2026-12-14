# Check callbacks and indirect calls at the C boundary

[Subsections](README.md) · [OPEN-REPRESENTATION-002](../../../../specification/appendices/open-items.md#open-representation-002--raw-pointers-and-addresses)

Trace the two call directions already present in the foreign case matrix. An adapter-local noncapturing callback converts to an explicit full C function-pointer target for one same-thread call. A C function-pointer carrier converts to a compatible local `BEYOND` callable before invocation.

## Check on paper

Use the existing rules to classify a null inbound function pointer, a directly invoked carrier, and attempted callback retention. Show where the callback handles a recoverable failure and where a crash terminates at the ABI boundary.

[Foreign closure audit · concrete case matrix](../../../foreign-closure-audit.md#concrete-case-matrix) · [C ABI foreign bindings](../../../../design/decisions/c-abi-foreign-bindings.md) · [SPEC-03 · representation and bridge forms](../../../../specification/03-syntactic-grammar.md#representation-and-bridge-forms)
