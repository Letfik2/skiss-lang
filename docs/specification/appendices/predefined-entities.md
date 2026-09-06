# Predefined Entities

> Status: Draft<br>
> Authority: Non-normative derived reference<br>
> Canonical owners: [Names, Modules, and Programs](../04-names-modules-and-programs.md), [Types and Static Semantics](../05-types-and-static-semantics.md), [Callables, Effects, and Errors](../07-callables-effects-and-errors.md), [Generics, Operations, and Units](../09-generics-operations-and-units.md), [Representation Dialect and Bridge](../11-representation-dialect-and-bridge.md)<br>
> Last reconciled from: phase 4 reconciled specification

This appendix derives an index from owning chapters. It does not imply a complete prelude, standard library, or host environment and contains no independent normative rules.

## Fundamental semantic entities

- Types: `bool`, `int`, `real`, `str`, `error`, and the singleton type `none`
- Sole `none` value: `none`
- Callable kinds: `MAPPING`, `WITHIN`, and `BEYOND`
- Aggregate declarations: `struct`, `interface`, `variant`, `enum`, and array types
- Semantic declarations: domains, `OPERATION`s, guarantees, unit dimensions, and units

## Representation numeric entities

- Signed integers: `i8`, `i16`, `i32`, `i64`
- Unsigned integers: `u8`, `u16`, `u32`, `u64`
- Floating-point types: `f16`, `f32`, `f64`

These names expose representation contracts and are not interchangeable with semantic `int` or `real`.

Additional `iN`, `uN`, and `fN` widths are not part of the portable baseline; see [`OPEN-REPRESENTATION-007`](open-items.md#open-representation-007--additional-numeric-widths).

## Registered, library, and host entities

Error identities and resource identities are declared by programs or trusted boundaries; reconciled sources define no closed predefined inventory. Units and guarantees may be library-defined once they establish required contracts. Entry environments are host-supplied through bridge mappings that remain open.

## Incomplete inventory

Raw bytes, explicit encodings, pointers, addresses, alignment, layout, packing, ABI types, calling conventions, concrete host entry environments, allocator names, fundamental resource names, semantic operations, and low-level concurrency primitives remain unresolved or deferred. See [`OPEN-PREDEFINED-001`](open-items.md#open-predefined-001--predefined-library-inventories), [`OPEN-ALLOCATOR-002`](open-items.md#open-allocator-002--standard-allocator-inventory), [`OPEN-RESOURCE-002`](open-items.md#open-resource-002--canonical-fundamental-resource-inventory), and the [open-item registry](open-items.md).
