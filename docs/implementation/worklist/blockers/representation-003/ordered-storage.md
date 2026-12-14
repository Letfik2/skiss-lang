# Derive ordered layout and check packed access

[Subsections](README.md) · [OPEN-REPRESENTATION-003](../../../../specification/appendices/open-items.md#open-representation-003--alignment-layout-and-packing)

Work an `ordered<N> struct` from its fixed-extent fields and explicit `_: byte[K]` padding to field offsets, total size, and aggregate alignment. Cover target-supported alignment, divisibility of the total size, and observable padding canonicalization. Default layout retains compiler control.

## Check on paper

Use one valid declaration and one invalid size or alignment. Follow a less-aligned field through ordinary safe access and an operation requiring stronger storage alignment. Keep sealed C aggregates on their explicit projection path.

[SPEC-11 · aggregate layout direction](../../../../specification/11-representation-dialect-and-bridge.md#aggregate-layout-direction) · [SPEC-11 · alignment domain](../../../../specification/11-representation-dialect-and-bridge.md#alignment-domain) · [Power-of-two alignment](../../../../design/decisions/power-of-two-alignment.md)
