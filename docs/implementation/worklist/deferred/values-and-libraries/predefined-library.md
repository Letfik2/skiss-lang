# Predefined library inventories

Deferred · [OPEN-PREDEFINED-001](../../../../specification/appendices/open-items.md#open-predefined-001--predefined-library-inventories) · [Grouped review](../README.md)

The predefined-entity appendix indexes established mechanisms. The portable library inventory and prelude exposure remain incomplete.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `PREDEFINED-001-01` | Inventory | Audit one existing name in one dialect | The appendix indexes established entities. The owning chapter controls each signature and use site. | Make a positive and negative lookup test possible without adding a name. |
| `PREDEFINED-001-02` | Library | Guarantee one ordinary function | Programs can declare or import helpers. A helper in an example carries no availability promise. | Remove a recurring local definition across projects. |
| `PREDEFINED-001-03` | Library | Guarantee one interface | Programs can define interfaces. Compiler protocols such as `Allocator` already have special roles. | Give independent libraries one shared nominal contract. |
| `PREDEFINED-001-04` | Capability | Add one compiler-owned semantic operation | `floor`, `ceil`, `truncate` and `round` already cover defined real-to-integer policies. | Expose one operation ordinary source cannot express over compiler-controlled values. |
| `PREDEFINED-001-05` | Policy | Expose one name by default | Existing lookup and explicit imports work for accessible declarations. | Save an import where the convenience warrants the risk of name conflicts. |

Start with lookup for `BadConversion` in a bridge and a layout method in semantic source. Record the owner and restrictions before proposing additions. Resource identities and allocator strategies have separate reviews.

[Predefined entities](../../../../specification/appendices/predefined-entities.md)
