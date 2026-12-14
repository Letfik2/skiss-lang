# Specialization hierarchies

Deferred · [OPEN-GENERIC-004](../../../../specification/appendices/open-items.md#open-generic-004--specialization-hierarchies) · [Grouped review](../README.md)

The deferred feature is a source-level specialization hierarchy. The compiler already has freedom to specialize a generic implementation.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `GENERIC-004-01` | Capability | Select an explicit concrete implementation | Authors can call a separately named routine. The compiler may specialize for performance. | Select distinct source behavior for a particular case through a common declaration. |
| `GENERIC-004-02` | Capability | Rank overlapping generic implementations | The solver rejects ambiguous candidates. Authors can disambiguate by design or use separate names. | Choose between overlapping constraints by a specified priority rule. |

Require a behavior difference that survives optimization. For ranking, test two incomparable matches and a newly imported candidate.

[SPEC-09 · representation and specialization](../../../../specification/09-generics-operations-and-units.md#representation-and-specialization)
