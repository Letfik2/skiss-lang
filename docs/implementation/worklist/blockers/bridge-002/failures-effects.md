# Account for failures and effects at publication

[Subsections](README.md) · [OPEN-BRIDGE-002](../../../../specification/appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer)

Follow one native status through a bridge body to an ordinary declared result alternative. At each allocating or resource-acquiring step, identify the permitted error, the live intermediate values, and the resource effect promised by the callable.

## Check on paper

Check successful publication and a materialization failure after partial construction. The caller receives one complete alternative. Cleanup follows ordinary ownership, previously performed external effects stand, and an undeclared error or effect cannot cross.

[SPEC-11 · failure semantics](../../../../specification/11-representation-dialect-and-bridge.md#failure-semantics) · [SPEC-07 · callable effect semantics](../../../../specification/07-callables-effects-and-errors.md#callable-effect-semantics) · [SPEC-06 · completion and cleanup order](../../../../specification/06-expressions-and-execution.md#completion-and-cleanup-order)
