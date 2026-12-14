# Resource instances and access modes

Deferred · [OPEN-RESOURCE-001](../../../../specification/appendices/open-items.md#open-resource-001--resource-instances-and-access-modes) · [Grouped review](../README.md)

Current resource identities conservatively describe effect domains. This item concerns precision in external-effect overlap analysis.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `RESOURCE-001-01` | Capability | Distinguish resource instances | Separate declared domains can describe known independent effects. Two handles within one domain still overlap conservatively. | Permit overlap when identity and non-aliasing are established. |
| `RESOURCE-001-02` | Capability | Classify observations as nonconflicting reads | The shared domain conservatively conflicts even for two apparent reads. | Permit simultaneous observations when a trusted contract excludes hidden writes. |

Test two handles to one file separately from two distinct files. A read that updates an access timestamp, cache or audit log still needs its actual effects declared. Either decision can retain conservative behavior on the other axis.

[SPEC-07 · resource inference and declared limits](../../../../specification/07-callables-effects-and-errors.md#resource-inference-and-declared-limits)
