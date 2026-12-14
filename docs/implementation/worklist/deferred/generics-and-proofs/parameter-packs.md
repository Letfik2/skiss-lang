# Variadic generic parameter packs

Deferred · [OPEN-GENERIC-005](../../../../specification/appendices/open-items.md#open-generic-005--variadic-generic-parameter-packs) · [Grouped review](../README.md)

Variadic generic abstractions would extend the initial generic parameter forms.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `GENERIC-005-01` | Capability | Accept a type parameter pack | Write fixed-arity declarations or wrap a known combination in a struct. | Abstract over a heterogeneous number of types. |
| `GENERIC-005-02` | Capability | Accept a compile-time value pack | Use a fixed list of value parameters or a single extent for a uniform collection. | Describe a variable number of static values such as dimensions. |

Require one concrete declaration per pack kind. Include binding and use of the pack in that decision. Neither requires general reflection or runtime variadic calls.

[SPEC-09 · initial scope](../../../../specification/09-generics-operations-and-units.md#initial-scope)
