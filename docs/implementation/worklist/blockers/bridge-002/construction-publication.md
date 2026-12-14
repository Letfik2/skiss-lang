# Construct and publish an opaque object

[Subsections](README.md) · [OPEN-BRIDGE-002](../../../../specification/appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer)

Follow one `File` from its opaque semantic declaration through representation-side field initialization to its first semantic use. An exposed method uses the receiver of that same object. Keep signature-only semantic methods and implementation-only fields visible on the appropriate side.

## Check on paper

Show a completely initialized result crossing to its caller and an attempted publication with a required field uninitialized. Trace a method call back to the same receiver without a conversion.

[SPEC-11 · opaque bridged types and cleanup](../../../../specification/11-representation-dialect-and-bridge.md#opaque-bridged-types-and-cleanup) · [Bridged object identity and receivers](../../../../design/decisions/bridged-object-identity-and-receivers.md) · [SPEC-08 · initialization semantics](../../../../specification/08-ownership-lifetimes-and-state.md#initialization-semantics)
