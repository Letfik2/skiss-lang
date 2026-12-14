# Bitwise operator inventory

Deferred · [OPEN-REPRESENTATION-006](../../../../specification/appendices/open-items.md#open-representation-006--bitwise-operator-inventory) · [Grouped review](../README.md)

`^` is reserved for exponentiation. Representation-level bitwise operations have no selected operator inventory.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `REPRESENTATION-006-01` | Library | Bitwise AND | For unsigned values, extract digits with integer quotient and remainder and retain shared set bits. | Apply a mask directly. |
| `REPRESENTATION-006-02` | Library | Bitwise OR | Combine digits set in either unsigned input. | Combine flags without double-counting a shared flag. |
| `REPRESENTATION-006-03` | Library | Bitwise XOR | Combine differing digits. | Toggle selected bits. Keep `^` for exponentiation. |
| `REPRESENTATION-006-04` | Library | Complement | Subtract an unsigned value from its width-specific maximum. | Invert a pattern without spelling a width-dependent constant. |
| `REPRESENTATION-006-05` | Library | Left shift | For an in-range count, discard high digits before multiplying by a power of two to avoid overflow. | Define discarded bits and count handling once. |
| `REPRESENTATION-006-06` | Library | Logical right shift | Divide an unsigned value by a representable power of two using `//`. | Express zero-fill directly. |
| `REPRESENTATION-006-07` | Library | Arithmetic right shift | Euclidean quotient by a positive power of two gives the rounded-down result. Repeat division by two when the divisor would not fit. | Specify sign propagation and count handling directly. |
| `REPRESENTATION-006-08` | Library | Support one operation directly on `byte` | Convert explicitly to `u8`, compute and convert back. | Keep raw-storage values distinct from arithmetic values. |
| `REPRESENTATION-006-09` | Syntax | Give one operation an operator spelling | A named helper can express an algorithm without grammar changes. | Shorten common expressions. Set token, precedence and associativity together. |

Decide per operation and operand family. A spelling can specify its own semantics without a separate named API. Include result width, signed interpretation and invalid counts where applicable. Test a high bit, equal flags and a count equal to the width. [SPEC-11](../../../../specification/11-representation-dialect-and-bridge.md) mentions bitwise operations on `byte` but supplies no operator inventory. Sealed C carriers require conversion first.

[SPEC-06 · operators](../../../../specification/06-expressions-and-execution.md#operators) · [SPEC-11 · type system distinction](../../../../specification/11-representation-dialect-and-bridge.md#type-system-distinction)
