# Bind region construction to the adopting provider

[Subsections](README.md) · [OPEN-REPRESENTATION-002](../../../../specification/appendices/open-items.md#open-representation-002--raw-pointers-and-addresses)

Integrate `makeMemoryRegion(pointer, byteLength)` with its `compiler BEYOND` signature, eligible sealed C data pointer, `u64` extent, authorized adoption scope, and consumed handle/provider association. Carry the existing conformance checklist into the specification.

## Check on paper

Trace zero-length and positive-length null inputs, ineligible arguments, inconsistent metadata, and undetectable foreign contract violations. Follow failure cleanup, local region cleanup, returned ownership, and final provider release. Each path has one cleanup authority.

[Foreign adoption checklist · reviewed cases](../../../foreign-adoption-conformance.md#reviewed-cases) · [Foreign adoption checklist · closure boundary](../../../foreign-adoption-conformance.md#closure-boundary) · [SPEC-11 · initialization and raw storage](../../../../specification/11-representation-dialect-and-bridge.md#initialization-and-raw-storage) · [Foreign memory provider](../../../../design/decisions/foreign-memory-provider.md)
