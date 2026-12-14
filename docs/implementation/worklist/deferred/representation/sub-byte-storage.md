# Native sub-byte bit-sequence storage

Deferred · [OPEN-REPRESENTATION-009](../../../../specification/appendices/open-items.md#open-representation-009--native-sub-byte-bit-sequence-storage) · [Grouped review](../README.md)

The deferred bit-sequence proposal keeps a detailed record. Start with its inclusion criterion. Named sub-byte fields must address a demonstrated shortcoming of backing integers or byte arrays plus operations.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `REPRESENTATION-009-01` | Capability | Pack named fields in an ordered aggregate | Use integer or byte backing with explicit accessors. Byte layout cannot independently name three bits. | Check field boundaries and preserve adjacent bits on update. |
| `REPRESENTATION-009-02` | Capability | Provide a standalone fixed-length bit value | Wrap a byte array and enforce unused-bit invariants in library code. | Give bit length, equality and materialized size a compiler contract. |
| `REPRESENTATION-009-03` | Capability | Pack consecutive array elements | Manually map each logical index to backing bytes. | Check compact array stride and indexing across byte boundaries. |
| `REPRESENTATION-009-04` | Capability | Embed a nested aggregate at a bit offset | Manually compose offsets in a backing buffer. | Preserve nested structure without rounding each component to a byte. |
| `REPRESENTATION-009-05` | Syntax | Reserve anonymous bit padding | An accessor can leave selected backing bits unused. | Mark inaccessible gaps directly in a layout. |
| `REPRESENTATION-009-06` | Library | Select a bit by logical index | Extract a digit from an unsigned value with quotient and remainder. | Standardize index significance without requiring a packed struct. |
| `REPRESENTATION-009-07` | Library | Convert a bit range to an unsigned value | Accumulate extracted digits into a sufficiently wide integer. | Define significance and width checks once. |
| `REPRESENTATION-009-08` | Library | Write an unsigned value into a bit range | Split digits and rebuild affected bytes while preserving neighbors. | Standardize fit checks and avoid accidental truncation. |
| `REPRESENTATION-009-09` | Syntax | Spell a bit-pattern literal | Use an explicit byte sequence with documented significant bits. | Preserve leading zeroes and logical length at the use site. |
| `REPRESENTATION-009-10` | Capability | Query logical bit extent | A wrapper can retain a declared length. Byte size includes padding. | Distinguish meaningful bits from materialized storage. |
| `REPRESENTATION-009-11` | Capability | Query a field’s bit offset | Generated accessors can retain offsets. Byte offsets alone lose intra-byte position. | Check a layout against a protocol description. |
| `REPRESENTATION-009-12` | Capability | Prove independent concurrent bit updates | Synchronize accesses to a shared backing unit. | Allow overlap only with proof that physical updates cannot interfere. |
| `REPRESENTATION-009-13` | Capability | Map a particular C bit-field profile | Typed C helpers already read or write C bit-fields. Direct projection is excluded. | Use a verified profile mapping without handwritten accessors. |
| `REPRESENTATION-009-14` | Tooling | Generate backing-storage adapters | An author can write accessors or supply a C shim. | Automate a fixed protocol layout without a new storage type. |

Try the proposal’s 3/1/12-bit header. Include bit order, byte rounding, initialization and access safety in each storage decision. No addressable sub-byte pointer follows. Review device loads and stores under [volatile access](volatile-access.md) and atomic updates under [low-level concurrency](low-level-concurrency.md), each for the actual backing unit.

[Bit-sequence storage proposal · questions deferred with the proposal](../../../../design/proposals/bit-sequence-storage.md#questions-deferred-with-the-proposal) · [Bit-sequence storage proposal · reconsideration criteria](../../../../design/proposals/bit-sequence-storage.md#reconsideration-criteria) · [SPEC-11 · aggregate layout direction](../../../../specification/11-representation-dialect-and-bridge.md#aggregate-layout-direction)
