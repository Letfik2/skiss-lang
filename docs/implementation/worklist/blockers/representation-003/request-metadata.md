# Check memory requests and region metadata

[Subsections](README.md) · [OPEN-REPRESENTATION-003](../../../../specification/appendices/open-items.md#open-representation-003--alignment-layout-and-packing)

Trace `makeMemoryRequest(extent, alignment)` from its two `u64` inputs to a validated request or `BadConversion`. Apply the positive, target-addressable extent and supported power-of-two alignment rules before provider allocation.

## Check on paper

Pair a valid minimum request with the resulting region. Show what `extent()` and `alignment()` report on each. Cover a zero request and invalid alignment. An empty adopted region follows the separate adoption rule.

[Checked requests and layout queries](../../../../design/decisions/checked-memory-requests-and-layout-inspection.md) · [SPEC-11 · alignment domain](../../../../specification/11-representation-dialect-and-bridge.md#alignment-domain) · [Bind region construction to the adopting provider](../representation-002/adoption.md)
