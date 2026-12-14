# Standard allocator inventory

Deferred · [OPEN-ALLOCATOR-002](../../../../specification/appendices/open-items.md#open-allocator-002--standard-allocator-inventory) · [Grouped review](../README.md)

Allocator registration, construction, provider access, and fallibility already have contracts. This item concerns portable predefined allocators.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `ALLOCATOR-002-01` | Policy | Require a host-supplied root option on one profile | An entry can already receive an allocator through its environment. No implicit root exists. | Give hosted programs a predictable way to start allocating. |
| `ALLOCATOR-002-02` | Library | Provide one named allocator strategy | An entry can construct a registered allocator. An example such as `Arena` does not guarantee a shipped implementation. | Make a particular strategy reusable without a project implementation. |
| `ALLOCATOR-002-03` | Policy | Guarantee one allocator name on one profile | Projects can supply their own registrations. Availability does not follow from the protocol. | Let examples rely on a named registration in that environment. |

Decide each strategy and fallibility mode separately. Check a root that receives an allocator, one that constructs it, and allocation before either. None of these choices implies an implicit default.

[SPEC-08 · allocator contexts](../../../../specification/08-ownership-lifetimes-and-state.md#allocator-contexts) · [Predefined entities](../../../../specification/appendices/predefined-entities.md)
