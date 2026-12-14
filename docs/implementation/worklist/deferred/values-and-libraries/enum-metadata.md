# Enum metadata operations

Deferred · [OPEN-ENUM-001](../../../../specification/appendices/open-items.md#open-enum-001--enum-metadata-operations) · [Grouped review](../README.md)

Enum types and their declarations already have an owning chapter. This item covers metadata operations.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `ENUM-001-01` | Library | Return a declared name | Write an explicit conversion for the known members. | Keep labels synchronized with declarations. |
| `ENUM-001-02` | Library | Return an ordinal | Assign numbers in a library mapping. | Obtain declaration positions without maintaining a table. |
| `ENUM-001-03` | Library | Enumerate all members | Maintain an explicit array of values. | Avoid omitting newly declared members. |

Check an inserted or renamed member. A declaration position carries no ABI or serialization promise. Each operation can use generated metadata without exposing general reflection.

[SPEC-05 · enums](../../../../specification/05-types-and-static-semantics.md#enums)
