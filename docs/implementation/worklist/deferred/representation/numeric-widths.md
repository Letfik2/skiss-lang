# Additional numeric widths

Deferred · [OPEN-REPRESENTATION-007](../../../../specification/appendices/open-items.md#open-representation-007--additional-numeric-widths) · [Grouped review](../README.md)

Portable widths already cover signed and unsigned 8-, 16-, 32-, and 64-bit integers and 16-, 32-, and 64-bit floats.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `REPRESENTATION-007-01` | Capability | Add one signed width | Use a wider baseline signed integer with a checked range where it fits. Multiple words require library arithmetic. | Obtain native language range and arithmetic for the chosen width. |
| `REPRESENTATION-007-02` | Capability | Add one unsigned width | Use an existing unsigned container or several limbs. A constrained value does not change storage size. | Give one width its own representation and operations. |
| `REPRESENTATION-007-03` | Capability | Add one floating format | Use a supported float when its rounding suffices or transport encoded bytes through a library. | Require a particular precision, range and rounding behavior. |

Decide one concrete format at a time. Include overflow, conversion, storage and target support. A header-derived carrier can transport a foreign value without adding a portable arithmetic type.

[SPEC-11 · type system distinction](../../../../specification/11-representation-dialect-and-bridge.md#type-system-distinction)
