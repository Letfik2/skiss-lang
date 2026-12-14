# Specification worklist

The [chapter review](../blockers.md#chapter-readiness-review) completes the 31 blocker subsections. Each subsection names its parent ticket, points to the owning rules, and gives a case to check on paper. The [open-item registry](../../specification/appendices/open-items.md) owns ticket status. The [blocker registry](../blockers.md) records decisions and their history.

## Reviewed blockers

| Blocker | Canonical item | Subsections | Work covered |
| --- | --- | --- | --- |
| `BLOCK-BRIDGE-002` | [OPEN-BRIDGE-002](../../specification/appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer) | [Cross-bridge lifetime, cleanup, failure, and resource transfer](blockers/bridge-002/README.md) (6) | Check lifecycle conformance, construction, copy, teardown, and transfer across a call. |
| `BLOCK-BRIDGE-001` | [OPEN-BRIDGE-001](../../specification/appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment) | [Bridge value mapping and guarantee establishment](blockers/bridge-001/README.md) (5) | Match declarations, then work through numeric, text, and aggregate conversions. |
| `BLOCK-REPRESENTATION-001` | [OPEN-REPRESENTATION-002](../../specification/appendices/open-items.md#open-representation-002--raw-pointers-and-addresses) | [Raw pointers and addresses](blockers/representation-002/README.md) (7) | Follow C values and storage through conversion, access, adoption, and release. |
| `BLOCK-REPRESENTATION-002` | [OPEN-REPRESENTATION-003](../../specification/appendices/open-items.md#open-representation-003--alignment-layout-and-packing) | [Alignment, layout, and packing](blockers/representation-003/README.md) (4) | Derive physical layout, validate memory metadata, and check the three instance queries. |
| `BLOCK-PARSER-001` | [OPEN-PARSER-001](../../specification/appendices/open-items.md#open-parser-001--complete-concrete-grammar) | [Complete concrete grammar](blockers/parser-001/README.md) (9) | Assemble productions, integrate dialect-specific forms, and review chapter readiness. |

The [deferred review](deferred/README.md) follows the blocker review.

## After the blockers

The [deferred review index](deferred/README.md) covers all 25 recorded non-blockers, grouped by topic. Their disposition comes after blocker closure under [DEC-SCOPE-001](../../design/decisions/first-compiler-scope.md).
