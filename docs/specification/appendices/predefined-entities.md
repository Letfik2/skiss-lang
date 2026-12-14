# Predefined Entities

> Status: Draft<br>
> Authority: Non-normative derived reference<br>
> Canonical owners: [Names, Modules, and Programs](../04-names-modules-and-programs.md), [Types and Static Semantics](../05-types-and-static-semantics.md), [Callables, Effects, and Errors](../07-callables-effects-and-errors.md), [Generics, Operations, and Units](../09-generics-operations-and-units.md), [Representation Dialect and Bridge](../11-representation-dialect-and-bridge.md)<br>
> Last reconciled from: phase 4 reconciled specification

This appendix derives an index from owning chapters. It does not imply a complete prelude, standard library, or host environment and contains no independent normative rules.

## Fundamental semantic entities

- Types: `bool`, `int`, `real<P>`, `str`, `error`, and the singleton type `none`
- Sole `none` value: `none`
- Callable kinds: `MAPPING`, `WITHIN`, and `BEYOND`
- Aggregate declarations: `struct`, `interface`, `variant`, `enum`, and array types
- Compiler-owned nominal contracts and their registration form: `protocol` and `register`
- Compiler-owned bridge lifecycle interfaces: `Bridge` requires inherited `uncopyable` and `BEYOND cleanup(mut this: Self)`; `CopyableBridge` requires `BEYOND copy(this: Self) -> Self | error<Allocation>` and the same cleanup signature. Exactly one applies to each bridged struct. Both hooks are compiler-only and retain universal `BEYOND` invocation effects. [SPEC-11](../11-representation-dialect-and-bridge.md#bridge-lifecycle-interface-signatures) owns the contracts.
- Semantic declarations: domains, `OPERATION`s, guarantees, unit dimensions, and units

## Representation numeric entities

- Signed integers: `i8`, `i16`, `i32`, `i64`
- Unsigned integers: `u8`, `u16`, `u32`, `u64`
- Floating-point types: `f16`, `f32`, `f64`

These names expose representation contracts and are not interchangeable with semantic `int` or `real`.

## Representation raw-storage entities

- Raw-storage unit: `byte`, an exact eight-bit bit-pattern type distinct from `u8`
- Fixed raw-byte arrays: `byte[N]`, using ordinary array ownership
- Raw region capability: `MemoryRegion`
- Raw storage request and source protocol: `MemoryRequest` and `MemoryProvider`; the provider protocol requires `claim` and `release`
- Checked request factory: `compiler MAPPING makeMemoryRequest(extent: u64, alignment: u64) -> MemoryRequest | error<BadConversion>`; invocation and propagation are ordinary callable rules. The typed contract and specified validation are inspectable, but there is no Skiss implementation body. [SPEC-11](../11-representation-dialect-and-bridge.md#initialization-and-raw-storage) owns the contract.
- Request and region metadata: each exposes `compiler MAPPING extent(this: Type) -> u64` and `compiler MAPPING alignment(this: Type) -> u64`, where Type is MemoryRequest or MemoryRegion. Calls use extent()/alignment() with ordinary temporary const access and grant no storage authority. Request getters report validated requirements; region getters report current region metadata. [SPEC-11](../11-representation-dialect-and-bridge.md#initialization-and-raw-storage) owns the concrete signatures.
- Foreign raw-storage handle interface and adoption protocol: non-generic `ForeignMemoryHandle` declares inherited `uncopyable` plus extent, alignment, initialized-prefix, and consuming-cleanup methods; each concrete handle is its provider-specific storage authority and automatically cleans when final unadopted authority ends; `ForeignMemoryProvider<H>` has `BEYOND` operations `adopt` and `release`; `adopt` returns `MemoryRegion | error<BadConversion>`; successful adoption transfers handle lifetime into returned-region provenance; failed adoption cleans the consumed unique handle; final region cleanup dispatches matching provider `release`; and provider `release` has neither a separate cleanup-state parameter nor a recoverable error
- Allocator protocol and resize result: `Allocator<mode>` and `ResizeOutcome`

The initial model has no `ByteSpan` or other first-class byte-range view. Dynamic byte access uses bounded operations directly on `MemoryRegion`.

No public nominal `ByteExtent` or `Alignment` type is predefined. Memory-management contracts use ordinary representation-integer expressions under contextual compiler checks for extent, alignment, overflow, and target compatibility. This is a provisional baseline.

The shared alignment domain uses target-supported positive powers of two under [DEC-LAYOUT-001](../../design/decisions/power-of-two-alignment.md). Checked MemoryRequest construction returns `MemoryRequest | error<BadConversion>` on invalid extent/alignment, and request extents must be positive for now. Field-offset inspection accepts ordered and default-layout representation structs without guaranteeing default-layout stability. [DEC-LAYOUT-002](../../design/decisions/checked-memory-requests-and-layout-inspection.md) records these selections; SPEC-11 owns the [alignment](../11-representation-dialect-and-bridge.md#alignment-domain), [request](../11-representation-dialect-and-bridge.md#initialization-and-raw-storage), and [inspection](../11-representation-dialect-and-bridge.md#aggregate-layout-direction) contracts. [Stored field offsets](../11-representation-dialect-and-bridge.md#stored-field-offsets) use `byteOffset` with a compile-time field name and a `u64` result.

## Core-library encoded-text baseline

Explicit encoded text is represented by ordinary library-defined structs and codecs, not by a predefined compiler-owned `EncodedText` type. The required core-library baseline covers ASCII, UTF-8, UTF-16 little-endian, UTF-16 big-endian, UTF-32 little-endian, and UTF-32 big-endian. Validation and conversion report malformed or unrepresentable text explicitly; framing such as NUL termination, length prefixes, and byte-order marks is separate. A semantic `str` must cross the explicit bridge into one of these representation forms before a foreign adapter can establish compatible C access.

Bridge text conversion uses compiler-owned `TextEncoding<E, S, D>` under [DEC-PROTOCOL-003](../../design/decisions/registered-text-encoding-conversions.md). E is the ordinary encoded value type; S/D are encoding/decoding state-object types, all bound through existing generics. One registered library implementation supplies both directions, selected through E. Exactly one accessible live matching registration is required under ordinary function access/lookup and registration lifetime rules; ambiguity is a compile error. Selectable codec variants have distinct nominal encoded types. [SPEC-11](../11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution) owns the accepted API and execution contract; no predefined encoded-storage aggregate or literal wildcard is added.

The accepted hooks are beginEncode, encodeScalar, finishEncode, beginDecode, and decodeScalar, all WITHIN. Compiler-driven scalar traversal uses fresh private state per conversion and ordinary `u32 d{[0, 0xD7FF] | [0xE000, 0x10FFFF]}`. Receivers/input are temporary const, steps mutate temporary state, and encoding finalization consumes unique mutable S. Decoding validates complete input before none. Hook results explicitly declare Allocation and, except beginEncode, BadConversion; normal allocator/proof rules govern conversion-visible allocation failure. [PROP-TEXT-001](../../design/proposals/text-encoding-protocol.md) preserves the accepted signature discussion.

Additional `iN`, `uN`, and `fN` widths are not part of the portable baseline; see [`OPEN-REPRESENTATION-007`](open-items.md#open-representation-007--additional-numeric-widths).

## Registered, library, and host entities

Error identities and resource identities are declared by programs or trusted boundaries; reconciled sources define no closed predefined inventory. Units and guarantees may be library-defined once they establish required contracts. Entry environments are host-supplied through bridge mappings.

Compiler-understood partial conversions may define ordinary compiler-owned error identities. The current inventory includes `InexactConversion` for an unproved non-integral semantic-real-to-integer conversion and `BadConversion` for defined checked foreign mappings, foreign-memory adoption failure, and registered text conversion with malformed encoded input or unrepresentable target text. Registered text conversion reuses `BadConversion` under DEC-PROTOCOL-003; allocation retains its separate contract. A conversion whose established proofs exclude failure omits its corresponding error alternative.

## Representation-layout inspection

Field-offset inspection uses `value.byteOffset("fieldName")` with a compile-time string naming a visible stored field of the receiver. The compiler checks the name and ordinary field visibility; runtime name lookup, first-class field values, and a dedicated field-identity selector are not introduced. The string contains one field name resolved through ordinary visible member lookup, including unambiguous promoted stored fields declared with `<-`. Dotted paths are not supported. The selected field must lie within the receiver's direct representation; promotion does not establish physical flattening or access to separately allocated storage. Offsets are relative to the queried receiver, including any enclosing inline field offsets. Invalid, inaccessible, ambiguous, or physically inapplicable selections are compile errors. `byteOffset` is a bodyless `compiler MAPPING` method with a temporary const receiver and no recoverable errors. Its result type is `u64`, consistent with the other layout and memory-extent queries.

Public representation-layout queries use existing instances, including for fixed-size layouts. Tooling may obtain fixed layout facts from compiler/source data without a runtime instance. Size inspection counts direct representation bytes including inline fields/elements and padding, excluding separately allocated owned backing storage and recursive memory accounting. `value.byteSize()` and `value.byteAlignment()` are bodyless `compiler MAPPING` methods with temporary const receivers, `u64` results, no recoverable errors, and ordinary member-conflict/overload rules. Alignment reports required representation alignment when independently stored, not current storage alignment. Size and alignment queries apply to ordinary representation-side values, including scalars, structs, arrays, and sums, when their concrete representation is known. Field-offset queries remain restricted to visible stored struct fields under the existing selection rules. Semantic code and sealed C carriers do not gain access to these queries. See [DEC-LAYOUT-002](../../design/decisions/checked-memory-requests-and-layout-inspection.md#instance-based-public-layout-inspection); this does not introduce general reflection or public runtime type values.

## Compiler-owned semantic operations

The portable baseline includes `floor`, `ceil`, `truncate`, and `round` semantic operations for conversion from semantic reals to integers. Their declarations explicitly use `compiler OPERATION` under [DEC-COMPILER-001](../../design/decisions/compiler-owned-bodyless-callables.md). Their typed contracts are discoverable, but they have no source implementation body because semantic numeric representation is compiler-controlled. They retain their expression-level semantic-operation category rather than becoming ordinary materializing functions. `round` uses nearest rounding with ties away from zero. Other semantic-operation inventory remains unresolved or deferred.

## Incomplete inventory

Additional address-space profiles, concrete host entry environments, allocator names, fundamental resource names, the remaining semantic-operation inventory, and low-level concurrency primitives remain unresolved or deferred. Header-derived C ABI scalar, aggregate, pointer, and address types are confined to their lexical foreign environment rather than predefined for ordinary Skiss. See [`OPEN-PREDEFINED-001`](open-items.md#open-predefined-001--predefined-library-inventories), [`OPEN-ALLOCATOR-002`](open-items.md#open-allocator-002--standard-allocator-inventory), [`OPEN-RESOURCE-002`](open-items.md#open-resource-002--canonical-fundamental-resource-inventory), and the [open-item registry](open-items.md).

## Foreign-region construction

`makeMemoryRegion(pointer, byteLength)` is a bodyless compiler-provided function returning `MemoryRegion | error<BadConversion>`, available only within authorized foreign adoption. It connects foreign storage to the consumed handle and registered provider under [SPEC-11](../11-representation-dialect-and-bridge.md#initialization-and-raw-storage). Invocation and error propagation use ordinary syntax. The byte-length parameter is u64 and lifecycle follows ordinary ownership and established provider cleanup. The function is `compiler BEYOND` and accepts supported sealed C data pointers, including void* and object pointers, for writable exclusively owned storage. Function pointers and integers are ineligible; pointed-to const is not silently removed and deferred volatile/atomic access is not introduced. Ineligible argument types are compile errors; detected invalid conversion conditions produce BadConversion. Foreign storage validity, actual extent, exclusive ownership, and release provenance remain trusted provider obligations, not universally detectable pointer errors. Accordingly, general pointer-to-region conversion remains invalid.

A zero byteLength permits an empty adopted region from null or non-null eligible pointers, with no byte-access authority and normal provider cleanup. Null with positive byteLength produces BadConversion. MemoryRequest still requires a positive extent.
