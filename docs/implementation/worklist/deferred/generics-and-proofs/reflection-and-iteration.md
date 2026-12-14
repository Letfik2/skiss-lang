# Reflection and structural compile-time iteration

Deferred · [OPEN-META-001](../../../../specification/appendices/open-items.md#open-meta-001--reflection-and-structural-compile-time-iteration) · [Grouped review](../README.md)

Ordinary compile-time evaluation is already specified. The deferred item covers inspection of structure and heterogeneous structural iteration.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `META-001-01` | Capability | Inspect one class of declaration metadata | Instance queries give size, alignment and offsets of known visible fields. They cannot discover unknown members. | Let code discover a particular class of structure under visibility rules. |
| `META-001-02` | Capability | Iterate heterogeneous structure at compile time | Ordinary evaluation handles known expressions. Authors can write one operation per field or generate source externally. | Type-check one operation for each distinct member without a public metadata API. |

Decide separately for each inspected fact or traversed structure. Check a hidden field and an ambiguous promoted name. [Layout inspection](../../../../specification/appendices/predefined-entities.md#representation-layout-inspection) already handles fixed layout questions.

[SPEC-09 · compile time evaluation and metaprogramming](../../../../specification/09-generics-operations-and-units.md#compile-time-evaluation-and-metaprogramming)
