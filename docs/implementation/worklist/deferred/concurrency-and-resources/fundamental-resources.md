# Canonical fundamental resource inventory

Deferred · [OPEN-RESOURCE-002](../../../../specification/appendices/open-items.md#open-resource-002--canonical-fundamental-resource-inventory) · [Grouped review](../README.md)

Fundamental resource identities are compiler-known. The registry leaves the portable vocabulary and availability profiles open for later review.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `RESOURCE-002-01` | Policy | Recognize one shared resource identity | Two libraries can compose the same declared resource. Independent lookalike names alone cannot establish shared identity. | Allow independent declarations to meet at a known common component. |
| `RESOURCE-002-02` | Policy | Require one identity on one profile | No listed example is guaranteed portable. Bare `BEYOND` conservatively covers unknown external effects. | Let portable code rely on that identity on the selected profile. |

Review filesystem, network, clock, process, environment, terminal and randomness separately. A profile can require an existing shared declaration. Neither decision promises access to a service. Check whether two independently authored adapters for the same service still overlap.

[SPEC-07 · trusted boundary and fundamental resources](../../../../specification/07-callables-effects-and-errors.md#trusted-boundary-and-fundamental-resources) · [Predefined entities](../../../../specification/appendices/predefined-entities.md)
