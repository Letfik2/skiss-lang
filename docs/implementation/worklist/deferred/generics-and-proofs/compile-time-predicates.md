# Arbitrary compile-time predicates

Deferred · [OPEN-GENERIC-003](../../../../specification/appendices/open-items.md#open-generic-003--arbitrary-compile-time-predicates) · [Grouped review](../README.md)

Generic relationships currently rely on interfaces and compiler-understood domains.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `GENERIC-003-01` | Capability | Admit one additional decidable relationship | Interfaces and compiler-understood domains already express many constraints. | Check a recurring relationship outside those domains with bounded solver work. |
| `GENERIC-003-02` | Capability | Accept user-defined compile-time predicates | Ordinary computation can check particular values but does not add a predicate to generic solving. | Let a library specify a validity condition beyond compiler-known relations. |

Try a relation between two extents. Distinguish checking already bound arguments from searching for satisfying arguments. Keep inference unchanged unless separately justified.

[SPEC-09 · generic relationships](../../../../specification/09-generics-operations-and-units.md#generic-relationships)
