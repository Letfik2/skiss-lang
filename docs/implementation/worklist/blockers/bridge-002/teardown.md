# Trace partial and complete teardown

[Subsections](README.md) · [OPEN-BRIDGE-002](../../../../specification/appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer)

Trace failed construction and final release through the same cleanup hook. The compiler retains teardown authority while the hook uses `mut this: Self`. Only initialized fields may be accessed. After the hook, remaining initialized fields are cleaned in reverse initialization order.

## Check on paper

Walk through a failure after one field initializes, final release of a complete object, and non-final shared release. Apply the existing crash-unwinding and universal `BEYOND` rules. Check that source cannot invoke or extract the cleanup hook.

[SPEC-11 · opaque bridged types and cleanup](../../../../specification/11-representation-dialect-and-bridge.md#opaque-bridged-types-and-cleanup) · [SPEC-06 · completion and cleanup order](../../../../specification/06-expressions-and-execution.md#completion-and-cleanup-order)
