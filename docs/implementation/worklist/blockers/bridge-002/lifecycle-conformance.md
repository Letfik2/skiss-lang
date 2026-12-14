# Check lifecycle conformance for a bridged type

[Subsections](README.md) · [OPEN-BRIDGE-002](../../../../specification/appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer)

Write the conformance checks for a representation `implements bridge struct`. `Bridge` requires inherited `uncopyable` and cleanup. `CopyableBridge` requires copy and cleanup. Apply ordinary interface inheritance when counting the selected contracts.

## Check on paper

Show a valid type for each contract. Show the rejection when a type implements neither contract, implements both through inheritance, or combines `CopyableBridge` with `uncopyable`. Standalone bridge callables have no lifecycle conformance requirement.

[SPEC-11 · opaque bridged types and cleanup](../../../../specification/11-representation-dialect-and-bridge.md#opaque-bridged-types-and-cleanup) · [Bridge lifecycle interfaces](../../../../design/decisions/bridge-lifecycle-interfaces.md)
