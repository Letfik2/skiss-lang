# Copy an initialized bridged object

[Subsections](README.md) · [OPEN-BRIDGE-002](../../../../specification/appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer)

Trace ordinary `copy` through the compiler-only `CopyableBridge` hook. It borrows `this: Self` temporarily, preserves the source, and returns a fresh independent equivalent value. The hook declares `Self | error<Allocation>` in every allocator context.

## Check on paper

Show where the caller handles allocation failure and where the allocator contract excludes it. Check the universal `BEYOND` effect, rejection of an explicit hook call or callable extraction, and rejection of `copy` on an uncopyable object.

[SPEC-11 · bridge lifecycle interface signatures](../../../../specification/11-representation-dialect-and-bridge.md#bridge-lifecycle-interface-signatures) · [SPEC-08 · allocator fallibility](../../../../specification/08-ownership-lifetimes-and-state.md#allocator-fallibility)
