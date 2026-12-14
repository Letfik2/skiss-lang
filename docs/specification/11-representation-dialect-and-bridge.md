# Representation Dialect and Bridge

> Status: Implementable<br>
> Authority: Normative<br>
> Applies to: Common, Semantic dialect, Representation dialect, Bridge, Toolchain<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — Phase 5 review<br>
> Open items: `OPEN-REPRESENTATION-005`, `OPEN-REPRESENTATION-006`, `OPEN-REPRESENTATION-007`, `OPEN-REPRESENTATION-008`, `OPEN-REPRESENTATION-009`, `OPEN-MODULE-003`

## Purpose

Define relationship between common core and representation dialect plus explicit semantic/representation bridge.

## Scope

This chapter covers representation-visible types and storage, low-level facilities, host boundaries, and both bridge directions. Common language rules remain owned by earlier chapters.

## Dependencies and owning references

- [Conformance and Notation](01-conformance-and-notation.md) owns dialect applicability and conformance.
- [Names, Modules, and Programs](04-names-modules-and-programs.md) owns source-level module and entry identity.
- [Types and Static Semantics](05-types-and-static-semantics.md) owns common and semantic type rules.
- [Expressions and Execution](06-expressions-and-execution.md) owns common evaluation and materialization behavior.
- [Callables, Effects, and Errors](07-callables-effects-and-errors.md) owns callable, resource, and failure contracts.
- [Ownership, Lifetimes, and State](08-ownership-lifetimes-and-state.md) owns common ownership and cleanup rules.
- [Generics, Operations, and Units](09-generics-operations-and-units.md) owns guarantees.
- [Concurrency](10-concurrency.md) owns structured concurrency.

## Reconciled specification

Rules below reconcile established syntax and semantics from current authoritative sources. Source anchors preserve traceability through the [source map](appendices/source-map.md). Unless labeled otherwise, rule statements are normative; examples are illustrative, and implementation freedom permits only behavior-preserving choices.

<a id="migrated-src-arch-representation-layer-001"></a>
### Representation layer and dialect boundary

The language family is divided into two source dialects with different responsibilities:

- a **semantic dialect**, intended for ordinary application and library programming;
- a **representation dialect**, intended for cases where physical representation is itself part of the required contract.

The two dialects share the same compiler, tooling, module/package ecosystem, build system, and output artifacts. They are separate source dialects rather than unrelated languages and use distinguishable source-file extensions.

Semantic-dialect source files use the `.skiss` extension. Representation-dialect source files use `.rskiss`. The extension is the sole source-level dialect selector; there is no in-source override.

Common syntax is accepted in either file type. Use of dialect-exclusive syntax or types in the wrong file type requires a diagnostic. A file with an unknown extension is not treated as skiss source unless a tool invocation explicitly assigns its dialect. An explicit tool assignment classifies otherwise-unrecognized input; it does not override the dialect of a recognized `.skiss` or `.rskiss` source file.

An explicit exception permits semantic-facing signature types, parameters, and declared result construction only within representation `implements bridge` callables, as defined under [bridge-local semantic parameters](#bridge-local-semantic-parameters-and-component-bindings). It does not extend semantic-only availability to ordinary representation declarations or foreign adapters.

The central distinction is:

> In the semantic dialect, physical representation is primarily controlled by the compiler. In the representation dialect, representation may itself be part of the programmer's contract.

The split exists to prevent representation concerns from leaking casually into semantic code. The semantic dialect deliberately abstracts concepts such as physical width, pointers, addresses, ABI layout, alignment, and calling convention. Allowing those concepts to be intermixed freely with semantic programming would weaken the guarantees and optimization freedom gained from that abstraction.

The representation dialect exists only where such information is genuinely required: foreign interfaces, operating-system APIs, hardware and GPU interaction, DLL/shared-library boundaries, exact serialization formats, runtime implementation, low-level concurrency primitives, and similar integration work.

Representation-level code should be kept as narrow as practical. Once physical representation ceases to be part of the problem, implementation should return to the semantic dialect.

Related registry entries: [`OPEN-REPRESENTATION-002`](appendices/open-items.md#open-representation-002--raw-pointers-and-addresses), [`OPEN-REPRESENTATION-003`](appendices/open-items.md#open-representation-003--alignment-layout-and-packing), [`OPEN-REPRESENTATION-005`](appendices/open-items.md#open-representation-005--low-level-concurrency-primitives).

<a id="migrated-src-arch-shared-core-001"></a>
### Shared language core

This subsection is a non-normative summary. The owning chapters linked under [Dependencies and owning references](#dependencies-and-owning-references) define these concepts. The dialects share most of the language's semantic architecture.

The following concepts retain the same meaning in both:

- callable kinds: `MAPPING`, `WITHIN`, and `BEYOND`;
- value domains;
- ownership and access: `unique`, `shared`, const access, and `mut`;
- ownership actions: `move`, `copy`, `share`, and `release`;
- lifetimes;
- allocator contexts;
- initialization tracking;
- state refinement and typestate;
- errors, propagation, crash, and assertions;
- resources and BEYOND-resource refinement;
- structs, tuples, sums, enums, interfaces, and generics;
- higher-order callable values;
- semantic operations and established guarantees/laws;
- units and dimensional analysis;
- modules and visibility;
- structured concurrency;
- native testing;
- automatic budgeted compile-time evaluation.

This shared core is important: the representation dialect is not intended to discard semantic safety merely because representation is visible.

For example:

```text
MAPPING swapEndian(x: u32) -> u32
```

can still be a genuine `MAPPING`, and:

```text
length: u32 d[0, 4096]
```

still benefits from ordinary domain reasoning.

Likewise, a low-level resource such as an OS handle may still obey the same ownership and lifetime rules as any other owned value.

<a id="migrated-src-arch-type-distinction-001"></a>
### Type-system distinction

The largest deliberate difference between the dialects is the numeric and representation type system.

Shared semantic types such as:

```text
bool
error
none
```

remain available in both dialects.

`none` is the same singleton type and sole value in both dialects.

The semantic dialect additionally provides representation-abstracted values such as:

```text
int
real<P>
str
```

and does not expose exact representation types.

The representation dialect instead provides representation-specific values such as:

```text
i8 / i16 / i32 / i64
u8 / u16 / u32 / u64
f16 / f32 / f64
byte
```

together with additional representation concepts such as:

```text
raw bytes
explicit character encodings
raw pointers
addresses
alignment
layout
packing
calling conventions
ABI definitions
```

The listed integer and floating-point widths are the required portable baseline. Additional `iN`, `uN`, and `fN` widths are unavailable until specified. Volatile access is likewise unavailable until its operations and guarantees are specified.

Portable integer types have the following inclusive value ranges. For width N, signed values range from −2^(N−1) through 2^(N−1) − 1 and unsigned values from zero through 2^N − 1.

| Signed type | Minimum | Maximum | Unsigned type | Minimum | Maximum |
| --- | ---: | ---: | --- | ---: | ---: |
| `i8` | -128 | 127 | `u8` | 0 | 255 |
| `i16` | -32768 | 32767 | `u16` | 0 | 65535 |
| `i32` | -2147483648 | 2147483647 | `u32` | 0 | 4294967295 |
| `i64` | -9223372036854775808 | 9223372036854775807 | `u64` | 0 | 18446744073709551615 |

`byte` is the exact eight-bit raw-storage unit. Its 256 values denote bit patterns rather than unsigned arithmetic values, so it is distinct from `u8`. Conversion between `byte` and `u8` is explicit, exact, and representation-preserving. Context may type an exactly representable integer literal as `byte`; ordinary numeric arithmetic is not defined directly on bytes. Equality and the representation bitwise operations apply according to their owning contracts.

`byte` is not a character or Unicode scalar. UTF-8 uses bytes as code units, but one character may require several bytes; UTF-16 uses `u16` code units. Semantic `str` remains independent of every encoded storage form.

`byte[N]` is an ordinary fixed-size array with whole-value ownership. The initial raw-storage model defines no `ByteSpan` or other first-class range view and does not introduce partial array ownership.

Exact representation values therefore belong to the representation dialect. If exact physical representation is semantically relevant to a piece of code, that code belongs on the representation side of the language boundary.

#### Initial C ABI profile and foreign-binding context

The rules in this subsection record an accepted provisional architecture rather than a complete ABI contract. They constrain ongoing work but may be refined by the remaining layout, bridge, and ABI decisions. See [PROP-ABI-001](../design/proposals/abi-interop-architecture.md).

The first compiler supports exactly the C ABI profile. A foreign declaration explicitly names the logical C profile, while the compiler selects its concrete target-specific variant from the compilation target. Source code cannot select a target C variant independently of that target. Native system-call, WebAssembly, GPU-kernel, and other ABI profiles are unavailable until separately specified; none is treated as an alias for C behavior.

Representation source groups C foreign declarations in a repeatable module-level context:

```text
foreign C {
    ...
}
```

`C` selects the compiler-owned ABI profile; it is not an ordinary module or exported pseudo-namespace. The profile identifier after `foreign` is also the block-local foreign qualifier. `C::name` identifies a named header entity or simple named C type, and `C::(type-name)` delimits a composed C type-name; the parentheses admit C type-name grammar only. This rule is profile-generic, so a future `foreign X` profile would derive `X::name` and `X::(...)` rather than hardcoding `C` into the outer language. Every Skiss declaration defined by a `foreign C` block enters the enclosing ordinary module namespace and follows normal module lookup, visibility, duplicate-name, and overload rules. Multiple `foreign C` blocks in one module contribute to that same namespace. A module containing foreign bindings has no special naming requirement. Call sites use ordinary module qualification when needed; `C::name` is not access to the exported binding. A repeatable `include "header.h"` declaration creates a distinct lexical C environment inside its block and makes the header's typed C entities and compiler-evaluable object-like constant macros available there without separate imports. Included headers are the sole source of C declarations: no C function, object, typedef, struct, union, enum, or other C entity can be declared manually in Skiss. An API without a suitable header requires a binding or shim header. An object-like macro is available through its qualified name only when its fully preprocessed replacement is accepted as one C constant expression by the selected C frontend; the resulting value remains a sealed C carrier and requires explicit `to` to become a Skiss representation value. Function-like macros and arbitrary macro expansion are unavailable in adapter source, while macros may still control preprocessing of the header itself. These choices are recorded by [`DEC-ABI-001`](../design/decisions/c-abi-foreign-bindings.md).

An include uses the selected target's C preprocessing semantics. Resolution checks the directory containing the `.rskiss` source first, then project/build-configured include roots in declared order, then target-system include roots. The project/build environment also supplies user-defined preprocessing macros and related preprocessing configuration; target predefined macros come from the selected C profile. None of this configuration adds Skiss source syntax. Directly and transitively included headers and the effective preprocessing inputs are compilation dependencies and must invalidate stale analysis or generated artifacts when changed. Exact command-line or external configuration spelling is toolchain-defined.

Any typed C function definition available from the header environment is callable regardless of whether it is spelled `static`, `static inline`, or another supported definition form; `inline` adds no foreign-specific distinction. Entity-level symbol identity, linkage, calling convention, and supported target attributes come exclusively from the included header as interpreted by the selected C profile; Skiss cannot override or supplement them. An unsupported convention or attribute on a referenced entity is a compile error. Referencing an external declaration creates a link requirement, while inclusion alone does not. Libraries, library search paths, and link order are project/build inputs. A header-local declaration without its required definition cannot be called validly.

A header-declared object is available as a sealed block-local storage place. Reading it yields its sealed carrier; writing it requires a non-`const` declaration and a compatible carrier. Any representation computation requires explicit `to`. Address access uses the existing conversions `C::object to C::(const T*)` and `mut C::object to C::(T*)`, with header qualifiers and mutable authority checked normally; no C address-of expression is introduced. `volatile`, atomic, and thread-local objects are unavailable until separate contracts define their semantics. Referencing an external object creates its normal link requirement. This is the default initial detail and may be expanded in response to concrete implementation needs.

`C::(...)` accepts the complete type-name grammar defined by the selected C profile. This includes supported qualifiers, pointers, arrays, function-pointer abstract declarators, struct/union/enum specifiers, and target-specific convention or type attributes. Any typedef, tag, or other named entity used in that grammar must be supplied by an included header. The form accepts type grammar only and cannot contain a C expression, declaration, statement, initializer, or macro invocation.

Control may cross this boundary only by ordinary call and return or by a synchronous, non-retained callback invoked on the same execution thread that entered C. Every callback invocation must finish before the receiving C call returns. The callback authority and generated C function pointer are call-bounded and cannot escape. Retaining the callback, invoking it after that call returns, or invoking it from another thread makes the supplied foreign environment non-conforming; retained, asynchronous, and arbitrary foreign-thread callbacks are outside the initial ABI. `longjmp`, a C++ exception, a platform structured exception, or any equivalent nonlocal transfer across a live Skiss frame is likewise non-conforming. The compiler need not preserve Skiss cleanup or make the transfer safe when it cannot diagnose the violation statically.

The callback is an adapter-local, noncapturing ordinary callable whose declared parameters and result use sealed C carriers. Its conversion appears at the receiving call site and names the complete C function-pointer type explicitly, as in `invert to C::(_Bool (*)(_Bool))`. The compiler checks the carrier signature and calling convention and generates the call-bounded C ABI trampoline. The receiving parameter does not cause implicit conversion. Bare `invert to C` shorthand is invalid, and there is no callback-specific declaration keyword.

A callable whose declared result includes a recoverable error cannot be converted to a C function pointer. Recoverable failures arising within a callback must be handled there and explicitly translated into a result permitted by the C function-pointer type or an API-specific context channel. The compiler supplies no implicit sentinel or out-of-band failure state. Callback `crash` cleans active Skiss scopes entered by the callback and then terminates execution at the ABI boundary; it neither returns into C nor unwinds through C.

A sealed C function-pointer carrier obtained from a header entity, call result, object, or aggregate projection is not directly invocable. Explicit conversion to an adapter-local `BEYOND` callable type repeats compatible sealed C carrier parameters and result, as in `try raw to BEYOND(C::(int)) -> C::(int)`. The compiler checks and preserves the header-derived calling convention. Null produces `BadConversion` unless established evidence proves the pointer non-null. The resulting callable cannot escape the foreign environment or outlive source-pointer authority. Whether a non-null pointer still names a live executable target remains a trusted foreign-contract fact. Direct `raw(...)`, `*raw`, and contextual conversion are invalid.

A header-declared C variadic function may be called through its block-local qualified name. The enclosing Skiss adapter remains an ordinary non-variadic callable and may coexist with other fixed-signature adapters over the same C function. Every generated C call has a statically known number of explicitly written arguments. Each variadic argument must be explicitly converted to the carrier required after C default argument promotion; the compiler validates that carrier and lowers it according to the selected target profile. Format strings, sentinels, and other sequence contracts not expressed by the header remain trusted adapter assertions. Explicit fixed-array indexing may provide arguments, and ordinary control flow may select among separately written fixed-arity calls. A runtime-sized Skiss array cannot be spread into C ellipsis arguments, and the language provides neither portable `va_list` construction from an array nor a variadic Skiss callable form.

Every callable declared directly inside `foreign C` must explicitly use `BEYOND`. A direct foreign declaration using `MAPPING` or `WITHIN` is invalid. No callable-kind inference occurs because the foreign implementation body is unavailable to the compiler. Consequently, an ordinary wrapper that invokes a foreign callable remains transitively `BEYOND` under SPEC-07. Possible explicitly trusted narrower foreign contracts are unavailable and deferred under `OPEN-FOREIGN-001`.

A bare foreign `BEYOND` declaration has the universal conservative external effect and overlaps every external resource. A foreign callable may instead declare `BEYOND<resource, ...>` as a narrower upper bound. The compiler trusts that resource declaration exactly as it trusts any other primitive external boundary under SPEC-07; `foreign C` introduces no separate opt-in or trust category. An inaccurate resource declaration makes the supplied foreign environment non-conforming.

#### Sealed ABI carriers and semantic memory access

The language defines no universal general-purpose dereferenceable pointer or universal address type. CPU virtual addresses, physical addresses, foreign ABI pointers, device addresses, and offsets into non-native memory spaces are not interchangeable merely because a target may represent several of them with identical bits.

C ABI scalar, aggregate, pointer and address carriers are sealed from ordinary Skiss code. Only implementation code in the originating `foreign C` environment may name its header entities and manipulate its carriers. A carrier cannot appear in an exported signature, ordinary module storage or an ordinary Skiss field, even a private one. A [resource with private backing](#private-resource-backing) may cross the boundary under its Skiss contract. Its carrier remains accessible only within the originating implementation. The profile qualifier grants lexical access there and exposes no namespace to callers.

Every foreign callable exposes an ordinary representation-dialect signature using only shared or representation types available in `.rskiss`. `foreign` is invalid in semantic source and does not make semantic-only `int`, `real<P>`, or `str` available to the adapter. No name or signature matching automatically associates it with a C entity. Its adapter body explicitly references included C functions and inspectably translates inputs, outputs, writable parameters, status values, and aggregates into representation-facing values. The compiler checks referenced operations against the header and selected target C profile and generates boundary conversion or marshalling. Exact representation matches may be zero-cost. Unreferenced header entities impose no emitted reference or linkage requirement. Headers establish C machine shape, but not text encoding, initialization behavior, ownership, retention, status meaning, or higher-level guarantees; the adapter remains responsible for those representation-facing contracts. A separate explicit semantic/representation bridge establishes any semantic-facing API.

Status and conversion failures use the existing recoverable-error model unchanged. An adapter declares an error-domain type such as `error<IoError, BadConversion>` in its result and returns a registered error value with ordinary syntax such as `return IoError`. `return error<IoError>` is invalid because `error<IoError>` is a type, not a value or constructor.

A foreign callable uses the ordinary callable-result arrow unchanged: `-> Result` declares its result, absence of `->` means no result, and `-> none` declares an ordinary `none` result. Foreign-boundary conversion uses `to`; the ABI context assigns no additional meaning to `->`.

Foreign adapters have no `out` keyword or argument form. C-local bindings use ordinary declaration-site access and initialization state, and calls use ordinary invocation syntax. An initialized mutable C-local may serve as in/out storage. Passing an uninitialized declaration such as `mut result: C::(struct record)` to a compatible writable C parameter is permitted only within the sealed adapter. Normal return establishes that storage in the distinct compiler-tracked foreign-established state: a trusted assertion that the documented operation established every C object or subobject later projected, passed, or converted, not ordinary proved Skiss initialization. Adapter control flow may limit use to a documented success path, but the compiler does not infer initialization from a status carrier. Checked conversion may reject an invalid mapped value but cannot reliably detect every uninitialized byte or invalid C representation. A violation makes the supplied foreign environment non-conforming. This foreign permission does not make uninitialized ordinary Skiss values valid for ordinary `mut` parameters. `move` continues to mean ownership transfer, not output direction.

Foreign-boundary mappings are compiler-understood `to` conversions available only while the applicable foreign environment is in scope. Every conversion between a sealed C carrier and a Skiss representation value requires an explicit `to`; assignment, invocation, return, and contextual typing never assume that their types are identical. A mapping is accepted only when defined by the ABI/bridge contract. A defined value-dependent mapping failure produces the compiler-owned ordinary error `BadConversion` and may be propagated with `try`; a mapping proved exact excludes that alternative and may lower to no machine operation. Independent failures such as allocation retain their existing contracts. A mapping whose compatibility is unknown or undefined is a compile error. `try value to C::(...)` groups as `try (value to C::(...))`; an earlier propagation boundary uses a separate intermediate binding.

For scalar mappings, the selected profile compares complete source and destination value semantics and ranges. A representation-and-value-identical mapping is exact and may be zero-cost. A representation-changing mapping is total and excludes `BadConversion` when every source value has one valid destination. A defined value-dependent mapping is partial and includes `BadConversion`; an undefined mapping is a compile error. C character and enum carriers gain no text, Unicode, Boolean, or Skiss-enum interpretation and may instead convert explicitly to compatible representation numeric types. C `_Bool` has an explicit total mapping to and from the shared Skiss `bool` type.

Sealed C values are opaque transport carriers. They may be held in local storage or authorized private backing, received from and passed to compatible C entities, initialized or assigned within compatible C storage, and used as the source or target of explicit `to`. They cannot directly participate in arithmetic, comparison, Boolean, bitwise, cast, or other value computation. An adapter converts a status carrier to a representation numeric value before comparing or interpreting it.

Aggregate member selection and fixed-array element selection are the sole direct carrier projections. The selected member or element remains an opaque C carrier or storage place and may only feed a compatible C operation, explicit `to`, or permitted initialization/assignment. A fixed-array index is checked against the header-established extent. No C pointer supports direct dereference or indexing. `to` must first establish a Skiss representation value, ordinary absence, or lifetime-bearing resource before pointee state can be observed. Selective aggregate and fixed-array projection therefore avoids mandatory whole-value conversion without adding general C computation.

Direct member projection excludes C bit-fields. Their profile-specific widths, containers, and write narrowing require typed header getters or setters. Flexible-array members also have no direct projection: fixed header members remain available, while tail storage requires explicit bounded pointer conversion or an adopted `MemoryRegion`. An incomplete aggregate cannot be materialized or projected; its pointer carrier may still flow through compatible calls or a defined resource contract.

No whole C struct, union, or array maps automatically to a Skiss type because names, members, apparent structure, or layout happen to correspond. An adapter translates required members and fixed-array elements explicitly through projections and `to`; the compiler may optimize equivalent conversions. Selecting a C union member is a trusted assertion that the documented foreign contract permits that member to be observed or established. No active-member relation to a Skiss variant is inferred.

The foreign adapter-body surface is closed. Besides ordinary representation-language declarations, expressions, control flow, and error handling, it contains only the foreign operations specified in this section. C casts, `sizeof`, `_Alignof`, `offsetof`, address-of, dereference, pointer arithmetic, compound literals, C initializers, and other C expression forms are unavailable. A typed header-defined helper or separately compiled C shim is the extension path for an unsupported C operation.

Converting representation storage to `C::(const T*)` gives the receiving C operation read-only pointee access over the source extent established by the conversion. The compiler may materialize converted temporary storage, with ordinary conversion and allocation failures, and keeps that storage live through its last adapter use. Every receiving call is trusted not to retain the pointer after returning by default. Longer-lived retention requires either transfer of unique ownership over the backing storage into a concrete `ForeignMemoryHandle` or a representation-owned copy held by that handle. Ordinary ownership flow fully declares this arrangement; there is no `retained` keyword, call-argument annotation, or external header metadata. The compiler verifies that every successful adapter path transfers the unique backing storage or owned copy into the returned handle. Actual C retention and compliance with the declared bounds remain trusted adapter facts. The handle keeps storage stable while C retains access. Successful provider adoption is the trusted assertion that foreign ownership and access have ended; it transfers exclusive storage ownership into the returned `MemoryRegion`, while provider-private state retains only inaccessible cleanup provenance. Returning success while foreign access remains makes the implementation non-conforming. No universal readiness method or protocol state is required. Ending final handle authority instead invokes automatic cleanup. Retained shared borrowing is not supported, including read-only shared retention. Cast-away mutation, reading outside the supplied extent, or retention without this handle arrangement makes the foreign environment non-conforming.

Direct conversion of mutable representation storage to `C::(T*)` requires the compiler to prove exact compatible element representation, alignment, extent, and mutable authority. It grants writable access for the declared call boundary only. Without those facts, the adapter must use mutable C-local storage and explicitly translate the resulting foreign-established carrier or projections after the call. The compiler does not generate hidden copy-back marshalling.

Inbound pointer conversion follows the destination contract for Skiss values, ordinary absence and nominal resources. `pointer to Target` uses the source and target types, the foreign operation's contract and any shape established by the adapter. A copied fixed or runtime-shaped array obtains its extent from its target dimensions. The [inbound array cases](#inbound-array-and-text-cases) require no supplemental operand. Direct pointer conversion cannot construct `MemoryRegion`. Transferred foreign ownership uses `ForeignMemoryProvider.adopt`, whose typed protocol contract owns the required region evidence.

A foreign-to-Skiss value conversion establishes the complete target Skiss value contract. Materialization, copying, or reuse of existing storage is permitted only when it preserves that contract, including ownership, lifetime, mutation behavior, validity, and cleanup. An ordinary owned array result does not silently become an escaping borrowed view of foreign storage. The initial surface provides no separate incoming borrowed-memory facility; direct operations on foreign-owned pointee storage use compatible C calls.

For an explicitly requested copied, nonoptional array target with zero elements, either a null or non-null C pointer produces an empty array without dereferencing or reading source storage. This conversion transfers no ownership and does not free foreign storage. Null for a positive-element, nonoptional array target produces BadConversion. This rule does not change optional-target absence mapping, borrowed-access contracts, foreign adoption, or positive MemoryRequest extents.

Null converts to `none` when the target sum permits absence. Null for a required nonempty, nonnullable target produces `BadConversion`; zero-extent cases follow the selected mapping's explicit contract rather than granting dereference authority. The compiler rejects a conversion missing required facts and enforces all established bounds, access, ownership, lifetime, and cleanup constraints afterward. It may dynamically validate nullness, alignment, and other mechanically observable conditions. Claims available only from foreign documentation—including true allocation extent, eventual sentinel presence, owner validity, and correct release provenance—are trusted adapter assertions whose violation makes the supplied environment non-conforming.

The C profile does not automatically interpret a C integer as a Skiss `bool`, enum, text value, or other higher-level type. Adapter control flow and explicit conversion must state the intended representation-level meaning. Semantic-only meaning is established separately by the bridge. In particular, no direct `str to C::(const char*)` mapping exists inside `foreign C`: the bridge must first materialize an explicit representation encoding and framing, after which the adapter may establish compatible call-bounded C access.


##### C scalar and projection cases

Use the target profile to resolve typedefs, signedness, ranges and value semantics before classifying each direction. For these cases assume identical representations and values for C `_Bool` and `bool`, signed C `int` and `i32`, C `unsigned char` and `u8`, and C `float` and `f32`. Assume the profile defines integer conversions by preservation of the mathematical value. These assumptions describe one test profile. Other targets must use their own mappings.

| Adapter operation | Required result under these assumptions |
| --- | --- |
| `flag to bool` from C `_Bool` and `enabled to C::(_Bool)` from Skiss `bool` | Both exact. False and true survive either round trip. Even where representations differ, both Boolean directions remain total. |
| `rawStatus to i32` from C `int` | Exact, including −1. Compare the resulting integer with zero according to the function contract. A documented failure may yield `IoError` even though conversion succeeded. |
| `rawStatus to i64` | Total widening. Both endpoints fit. Neither this conversion nor the exact cases include `BadConversion`. |
| `try rawStatus to u8` or `try count to C::(unsigned char)` for an `i32` count | Partial. Values 0 and 255 succeed unchanged. Both −1 and 256 produce `BadConversion` without wrapping. |
| `sample to f32` from C `float` and the reverse `value to C::(float)` | Exact given the assumed complete match. Equal storage width alone cannot establish this result. |
| Plain C `char` or an enum status to a representation integer | Use the profile's character signedness or enum value range and a defined numeric mapping. For example, an unsigned eight-bit character widens to `i32` without failure. Interpret an enum code only after conversion. |
| `rawStatus to bool`, direct comparison of the carrier with zero, or any numeric pair lacking a defined mapping | Compile error, even under `try`. |

Suppose a header returns a complete `struct record` by value with an `int status`, an `unsigned char samples[2]` and a union field `payload` containing an `int count`. The contract establishes the status on every return and guarantees the samples and count only on status zero.

1. Convert `record.status to i32`. On nonzero status return the declared `IoError` before reading either remaining field. The compiler cannot infer the success guarantee from the status.
2. On success, `record.samples[1]` is still sealed. Convert it with `record.samples[1] to u8`. Index 2 lies outside the header extent. For an initialized writable C-local of the same type, `local.samples[1] = octet to C::(unsigned char)` writes a compatible carrier from a Skiss `u8`.
3. Use `try record.payload.count to u8` only because the contract permits observing that member here. A valid count of 256 fails conversion. Reading an invalid member violates the trusted contract and need not produce a detectable error.
4. Construct the ordinary result from the converted values. Reject implicit field conversion and whole-record conversion based on matching layout.

##### Inbound array and text cases

Let `p` be a sealed `C::(const unsigned char*)` with the exact element mapping above. For `p to u8[3]` the target requests three elements. For `p to u8[N]` the adapter first establishes an immutable [array dimension](05-types-and-static-semantics.md#arrays) from the foreign count, explicitly converting the count and checking its domain. The count measures source elements. The target shape specifies how many to read but cannot prove how many the foreign allocation contains.

| Target | Pointer and extent | Result assuming successful materialization |
| --- | --- | --- |
| `u8[N]` | Null or non-null, N = 0 | Empty array, no source read or release. |
| `u8[N]` | Null, N > 0 | `BadConversion` before any read. |
| `u8[N] \| none` | Null, including N = 0 | `none`. Test absence before constructing the array. |
| `u8[N] \| none` | Non-null, N = 0 | Present empty array. |
| Either target | Non-null, N = 3, readable bytes `41 00 42` | Present array containing all three bytes. Zero has no framing role here. |

For a nonempty copy, the foreign contract must keep the requested source elements live, readable, aligned and initialized throughout conversion. Reject a missing shape or undefined element mapping at compile time. A false foreign guarantee of readable extent can make the environment non-conforming even if the pointer passes a null check.

Apply the defined carrier conversion to each element. For example, with the integer mapping above, copying three C `int` values 1, 256, 3 into `u8[3]` fails with `BadConversion` on 256. Clean up any partial result without publishing it. Materialization may require storage for the entire result. Allocation failure follows the selected allocator's contract, including `Allocation` where recoverable. The copy leaves source ownership and release duties unchanged. A successful result remains usable after the foreign owner releases its buffer, and mutating the result cannot change that buffer.

For NUL-terminated input, first handle any permitted null case. On a live non-null source, use a compatible header function whose contract supplies the length before the first NUL. The source must remain valid and stable through measurement and copying. A sentinel search requires a trusted terminator within readable storage or a bounded helper that reports failure if none is found. Handle helper failure before using its count.

For bytes `C3 A9 00`, the length is two. Copy the two payload bytes into `u8[N]`, excluding the terminator. An initial NUL gives a present empty payload. If the API specifies UTF-8, the bridge can decode the framed payload through the [registered encoding](#registered-text-conversion-cases) to U+00E9. For `C3 00`, copying the single payload byte succeeds and UTF-8 decoding reports `BadConversion`. A pointer alone supplies neither a length nor an encoding.

##### Passing Skiss storage to C

Use the [scalar profile above](#c-scalar-and-projection-cases). Assume the read-only and direct-write operations each require three elements.

**Read-only temporary.** Suppose `C::inspect` accepts `const unsigned char*` and the adapter supplies `try samples to C::(const unsigned char*)` from an `i32[3]`. For 1, 2, 255 the compiler may materialize three converted bytes. For 1, 2, 256 the conversion reports `BadConversion`. An allocation failure follows the allocator contract. On either failure clean up partial storage and skip the call.

If two successive calls use the same converted pointer, keep the temporary live through the second call. Each call's permission to read ends when that call returns. Neither call may save the pointer for later use. After the last adapter use, ordinary cleanup can reclaim the temporary. An early return after the first call also cleans it up.

**Direct writes.** For initialized mutable `u8[3]` storage, `mut buffer to C::(unsigned char*)` can supply a writer when the compiler proves the exact element match, compatible alignment, three contiguous elements and mutable authority for the call. The writes affect the original buffer directly. Writable access ends on return. Reject this route if any proof is missing, including a two-element buffer, shared read-only access or an `i32[3]` requiring narrowing. A converted read-only temporary cannot supply writable access.

**C-local output.** Suppose `int read_count(int *result)` establishes one C integer only on status zero and the adapter needs a Skiss `u8`.

1. Declare `mut result: C::(int)` and call `C::read_count(result)`. Normal return leaves the C-local foreign-established. Convert the returned status to `i32` before testing it.
2. On nonzero status return the declared `IoError` without inspecting `result`. On zero, the documented guarantee permits `try result to u8`. A count of 255 succeeds and 256 produces `BadConversion`.
3. Assign the converted value to the Skiss destination only on success. Neither failure path changes it. This follows from the explicit assignment order. A direct writer has no such rollback guarantee.

**Retention beyond return.** Suppose a C operation queues a read and retains its pointer on success. Establish stable backing before passing the pointer. Check every successful path through the adapter.

| Source | Backing owned by the returned concrete `ForeignMemoryHandle` |
| --- | --- |
| Unique compatible storage | Transfer that storage into the handle. Moving ownership must preserve the address supplied to C. |
| Shared source or source requiring conversion | Prepare a compatible owned copy, pass the address of that copy and transfer the copy into the handle. The original source remains independent. |

Reject a success path that returns only a token, keeps a shared borrow even for a const pointer, or copies the bytes after C has retained the original address. The compiler checks ownership flow. The foreign contract must guarantee actual access stays within bounds and ends before backing is released. If the adapter exits with an error after queuing, cleanup must end retention before freeing storage. Dropping the handle does the same. Provider adoption can succeed only after all foreign ownership and access have ended.

##### Private resource backing

Lexical confinement governs where the carrier can be used. The lifetime of private backing follows the resource that owns it. A nominal resource, a concrete `ForeignMemoryHandle` or a registered foreign provider may retain sealed state under its existing ownership and cleanup contract. Moving a resource transfers its cleanup obligation without making the carrier available to the recipient. Including the same header in another block grants no access to that state. Temporary access and call-bounded callbacks still expire at their original boundaries.

Consider the [opaque File](#construction-and-publication-of-an-opaque-object) with an owned handle and an `open` flag. Assume the header defines a pointer typedef `file_token` for an opaque file and the following operations. All uses of the token occur in the originating foreign implementation.

1. **Acquire.** Pass a C-local `mut token: C::file_token` to `C::open_file(token)`. Convert its C integer status to `i32`. By contract, nonzero means no token was acquired. Return the declared open error without reading the output. Zero establishes one owned token. Initialize the private handle with it, then establish the remaining fields before publishing `unique File`.
2. **Use.** Suppose the wrapper also exposes a Boolean query `isReadable()`. Its implementation passes the hidden token to `C::file_readable` for the duration of the call and converts the returned C `_Bool` with `to bool`. The caller receives the Boolean and keeps ownership of the file.
3. **Reject escape.** Reject a public `token: C::file_token` field, an adapter returning `C::file_token`, or a caller projecting the token through the handle. Wrapping the carrier in an ordinary aggregate does not make it exportable.
4. **Release.** If construction fails after handle initialization, partial cleanup closes the acquired token through `C::close_file`. After publication, the same obligation follows the file until final authority ends. The compiler invokes the cleanup hook with initialized fields live. The implementation closes the token exactly once.

The pointer-shaped file token authorizes file operations. It supplies no independent contiguous storage for `adopt` and grants no byte access. If an API separately exposes an address, preserve its nominal type or address space. A device address, for example, cannot serve as a host data pointer merely because their widths match.

##### Callbacks and indirect C calls

**C calls Skiss.** Assume a header function accepts a predicate of type `_Bool (*)(int)` and treats false as rejection. Define an adapter-local noncapturing `fitsByte` taking `C::(int)` and returning `C::(_Bool)`. Pass it as `C::visit(fitsByte to C::(_Bool (*)(int)))`. Check the full signature and calling convention at conversion.

1. C invokes the predicate synchronously on the entering thread. Under the [example profile](#c-scalar-and-projection-cases), the predicate evaluates `input to u8` and handles both alternatives locally. For 255 return `true to C::(_Bool)`. For 256 handle `BadConversion` by returning `false to C::(_Bool)`. The predicate supplies this failure mapping explicitly.
2. Reject a capturing callback, a callback result admitting recoverable errors or an implicit conversion at the call site. A callback that crashes cleans the active Skiss scopes it entered and terminates at the ABI boundary. It cannot return false on that path or unwind through C.
3. Every invocation must finish before `C::visit` returns. Reject use with an API requiring retention. If C secretly retains the pointer or invokes it from another thread, the foreign environment violates the contract.

**Skiss calls C.** Suppose a header function returns a sealed `int (*)(int)` carrier `raw`. Inside the adapter bind the result of `try raw to BEYOND(C::(int)) -> C::(int)` to `invoke`. A null pointer propagates `BadConversion` before invocation. Established non-null evidence excludes that failure but cannot prove the target remains live.

While the source authority remains live, call `invoke(value to C::(int))` for an `i32` value under the same profile. Convert the sealed result explicitly to `i32`. The call preserves the header convention and requires `BEYOND`. Reject `raw(arg)` even for a compatible carrier argument, mismatched signatures and returning `invoke` from the adapter. If the target belongs to a dynamically loaded library, its lifetime must cover the call.

#### Operations on foreign-owned storage

The initial foreign surface uses compatible header-declared C functions for operations on pointee storage that remains foreign-owned. Existing library functions may suffice; a typed helper or shim may be supplied where needed. A separate native incoming borrowed-memory facility, foreign-pointer indexing, and half-owned Skiss values are not part of this surface. Explicit conversion to a Skiss value must establish its complete target contract; copying or storage reuse remains an implementation choice only where all observable value, ownership, lifetime, mutation, and cleanup requirements are preserved.

This policy does not change accepted C-local carrier initialization, member/fixed-array projections and assignments, outbound call-bounded access to Skiss storage, retained outbound handles, or transferred-storage adoption. It does not expand callback lifetimes or grant foreign pointers access outside their lexical environment. A helper is not necessarily new C source: existing header-declared functions may perform the required operation. Some integrations can still require a supplied helper, and complete coverage of every framework feature is not promised.

The following cases illustrate the boundary:

| Case | Required behavior |
| --- | --- |
| A foreign adapter passes a sealed destination pointer, an explicitly converted Skiss source pointer, and a compatible count to a header-declared memory-copy function | Permitted C call under the established bounds, validity, lifetime, and foreign-effect contracts; no native borrowed-memory value is created. |
| A C-owned buffer must be modified without ownership transfer | Use compatible C functions or helpers/shims; it is not eligible for adoption merely to obtain native write access. |
| An ordinary Skiss array is established through a defined foreign conversion | Its complete target-value contract applies. Storage reuse must preserve that contract; conversion does not silently promise writes back to the source allocation. |
| Source attempts to index or dereference a sealed foreign pointer directly | Invalid; the helper-based policy introduces no pointer operations. |
| Source projects or assigns a permitted member of C-local carrier storage | Existing carrier operations remain valid; the policy does not prohibit ordinary adapter preparation or inspection of C-local structs. |
| A foreign API retains a pointer to a Skiss callback beyond the receiving call | Still outside the initial callback contract; a helper cannot extend a Skiss callback's lifetime merely by retaining it. |

Useful memory semantics replace source-visible pointer carriers:

- passing Skiss storage to a foreign call creates compiler-bounded temporary access for the declared call; longer retention requires unique transfer into a concrete `ForeignMemoryHandle` or a representation-owned copy held by that handle;
- storage that remains foreign-owned is accessed through compatible header-declared C operations, including existing library functions or helpers/shims; no native incoming borrowed-memory value or direct foreign-pointer indexing is introduced;
- transferred foreign memory becomes a unique `MemoryRegion` through `ForeignMemoryProvider.adopt`, with hidden provider and release provenance;
- memory tied to another object's state, a mapping, pin, or asynchronous completion is represented by an ordinary nominal resource such as `MappedMemory`, whose compiler-managed representation may include the sealed carrier and whose ownership and cleanup express the real lifetime.

Nullable foreign pointers map through ordinary absence such as `none` where the Skiss-facing contract permits it. No mapped result grants ownership, persistent aliasing, pointer arithmetic, dereference, retention, or pointee mutation beyond the authority established by its temporary-access, `MemoryRegion`, or nominal-resource contract. Address values required outside C interoperation are likewise nominal or address-space-specific rather than instances of one universal `Address` type.

##### Vulkan creation, enumeration and mapped upload

This [worked example](../implementation/vulkan-interop-audit.md#representative-paths) assumes compatible Vulkan and C library headers. It uses illustrative typed helpers where the adapter would otherwise need C expressions. Convert each `VkResult` and the relevant header status constants explicitly to a compatible representation integer before comparing them. Check the status before using any output that depends on success.

1. **Create an instance.** Start with a C-local [VkInstanceCreateInfo](https://docs.vulkan.org/refpages/latest/refpages/source/VkInstanceCreateInfo.html) returned by a header helper with the correct structure tag, valid defaults and null `pNext`. For an empty extension list, assign a Skiss `u32` zero to the count through `to C::uint32_t` and keep the names pointer null. For a nonempty chain, prepare a fully initialized, permitted extension node with a null tail and enable its required extension. A typed creation helper can take the info and node by value, link the local copies through `pNext` inside C, call `vkCreateInstance` and return its status. Keep all referenced inputs alive through the call. Only the successful instance handle enters private resource backing. No pointer to a helper local may survive the call.
2. **Enumerate physical devices.** For [vkEnumeratePhysicalDevices](https://docs.vulkan.org/refpages/latest/refpages/source/vkEnumeratePhysicalDevices.html), first pass a mutable C-local `uint32_t` output and a compatible typed null device-array pointer supplied by the header helper. Convert the successful count to `u32`. Zero yields an empty result. For a count of three, use a C-local output struct with a header-declared `VkPhysicalDevice devices[4]` field. Set the in/out count to capacity four through `to C::uint32_t`. A typed helper passes the field to Vulkan and returns the status and written count through the usual result and output storage.
3. **Check the written prefix.** On success with three written, only `batch.devices[0]` through `batch.devices[2]` supply established sealed handles. Index 3 is within capacity but unwritten. Index 4 exceeds the fixed extent. Keep device handles tied to the instance. If the first count exceeds four or the fill returns `VK_INCOMPLETE`, use a helper with sufficient capacity or report an incomplete enumeration. Never publish a truncated list as complete. This example assumes no runtime-sized C-array syntax.
4. **Upload at the mapped base.** Assume an idle, host-visible allocation and 64 initialized Skiss-owned bytes. Request a valid 64-byte range through [vkMapMemory](https://docs.vulkan.org/refpages/latest/refpages/source/vkMapMemory.html) with a C-local `mut mapped: C::(void*)` as output. On failure skip the copy and unmap. On success the mapping resource owns the unmap obligation. Check the destination range, source extent and absence of overlap. Explicitly convert the source to `C::(const void*)` under a compatible byte mapping and the count to `C::size_t`. Call `C::memcpy(mapped, source, count)` with those carriers. The source access ends on return. The mapping remains Vulkan-managed and cannot be adopted as an independently owned `MemoryRegion`.
5. **Handle offsets and visibility.** For a 16-byte copy at offset 48 in that mapping, check the offset against 64 and the length against the remaining 16 bytes. Reject offset 49 for the same length. Use a typed offset-copy helper that computes the destination inside C. Neither `mapped[48]` nor `mapped + 48` is valid Skiss. For noncoherent memory, [flush](https://docs.vulkan.org/refpages/latest/refpages/source/vkFlushMappedMemoryRanges.html) the required aligned range while mapped, choosing a mapping large enough for it. Synchronize before device use.
6. **Tear down.** After a successful map, unmap once when host access ends, including on a later conversion or flush error. Finish outstanding device use before destroying dependent buffers and freeing their memory. Destroy the logical device before its instance. Error paths release only acquired resources. A debug messenger that retains a Skiss callback for later calls is invalid even if the wrapper owns the messenger. Omit it or use a native implementation that retains no Skiss callback.

#### Value domains and units

Representation types still participate in the normal semantic type system. For example:

```text
x: u16 d[0, 1000]
```

states both a representation guarantee and a value-domain guarantee.

Similarly, units remain meaningful:

```text
duration: f32 u[ms]
```

may be physically identical to another `f32` while still carrying a different semantic unit contract.

Related registry entries: [`OPEN-REPRESENTATION-002`](appendices/open-items.md#open-representation-002--raw-pointers-and-addresses), [`OPEN-REPRESENTATION-003`](appendices/open-items.md#open-representation-003--alignment-layout-and-packing), [`OPEN-REPRESENTATION-007`](appendices/open-items.md#open-representation-007--additional-numeric-widths), [`OPEN-REPRESENTATION-008`](appendices/open-items.md#open-representation-008--volatile-access).

#### Alignment domain

The shared alignment domain consists of positive powers of two supported by the selected compilation target: 1, 2, 4, 8, and so on, subject to target support. Zero, negative values, non-powers such as 3, and unsupported powers of two are invalid. The same domain applies to `ordered<N>`, `MemoryRequest`, `MemoryRegion`, memory-provider and allocator contracts, and foreign-memory adoption. Source continues to use ordinary representation integers rather than a public nominal `Alignment` type.

This domain follows [DEC-LAYOUT-001](../design/decisions/power-of-two-alignment.md). Each operation defines how it checks alignment. [Checked request construction](#memory-request-and-region-metadata-cases) uses `makeMemoryRequest` under DEC-LAYOUT-002. Provider and adoption error contracts remain in force.

#### Aggregate layout direction

A representation-dialect struct uses the same compiler-controlled layout as a semantic struct unless its declaration explicitly requests a physical layout contract. Merely declaring a struct in an `.rskiss` file does not guarantee field order, offsets, aggregate size, alignment, padding, or stability across targets and compiler versions. Semantic-dialect structs cannot request physical layout.

Representation code may opt into declaration-order physical layout with `ordered<N> struct Name`, where `N` states the aggregate alignment. This remains the ordinary nominal struct family with an added layout contract, not a separate aggregate kind. Stored fields then occur physically in declaration order and no padding is inserted implicitly. An anonymous `_: byte[K]` declaration contributes exactly `K` padding bytes at its declaration position but creates no accessible member, semantic value, initialization obligation, or cleanup obligation. Anonymous padding declarations may repeat and may appear before, between, or after named fields. Field offsets and total size derive from the representation sizes of named fields and anonymous padding segments.

Every declaration-order layout must state its aggregate alignment through `ordered<N>`. N must belong to the [shared alignment domain](#alignment-domain). Thus `ordered<0>` and `ordered<3>` are invalid; `ordered<8>` has a valid alignment operand on a target supporting alignment 8, but must still satisfy every other layout constraint. The derived total size must be an exact multiple of that alignment; otherwise the declaration is invalid. Aggregate alignment constrains every instance's starting address and therefore cannot be expressed by internal padding alone. See the [ordered declaration production](03-syntactic-grammar.md#dialect-roots-and-ordered-layout).

Each named field has a compiler-known proven storage alignment derived from the aggregate alignment, its offset, and its representation type. A named field may be less aligned than its representation type's natural alignment. Ordinary reads, writes, and language-level temporary access to such a field remain safe: the compiler must use target-valid unaligned operations, bytewise reconstruction, or a semantically valid aligned temporary. The field cannot directly satisfy an operation requiring stronger storage alignment than the compiler can establish. Where no semantics-preserving adaptation exists, such as for some atomic, device, volatile, or foreign-storage contracts, use is a compile error rather than a possible hardware fault. Ordinary native field access is never rejected merely because the chosen layout is packed.

General overlapping-field or untagged-union semantics are not added to native structs. Native mutually exclusive values use sum types, whose active alternative remains compiler-known even when their physical payload storage overlaps. C structs and unions used at a foreign boundary are sealed carriers mapped to ordinary Skiss values; they are not source-visible aggregate types. An `ordered<N>` struct does not implicitly acquire C ABI identity merely because its layout could match one target. Translate sealed C aggregates through [explicit constituent conversions](#c-scalar-and-projection-cases).

Every named field and anonymous segment in an `ordered<N>` struct must have a fixed representation extent for each concrete instantiation. A compile-time-known array extent is valid, including one supplied as a concrete compile-time parameter; a runtime-only trailing extent is not. Ordinary structs may own runtime-sized arrays using compiler-chosen representation. Foreign flexible-tail records are modeled as a fixed-layout header plus separately bounded storage access, such as a `MemoryRegion`-backed view, rather than as an unsized inline trailing member. Native sub-byte field storage is not part of the current layout contract; its possible future direction is deferred under `OPEN-REPRESENTATION-009`.

Compiler-owned representation operations expose value size, required representation alignment, and stored struct field offsets. Tests may assert their values using ordinary `test` and `assert`; redundant inline size and offset assertions are not part of the accepted declaration model. Size and alignment use `value.byteSize()` and `value.byteAlignment()`; field-offset selection uses a compile-time string name.

Field-offset inspection applies to both `ordered<N>` and default-layout representation structs, subject to ordinary field visibility. It reports the actual byte offset from the start of the concrete struct representation for the selected compiler and target. Querying default layout does not guarantee stable offsets across targets or compiler versions and does not control field placement. Ordered placement continues to derive from declaration order and explicit padding. Semantic source gains no layout inspection, sealed C carriers retain their separate foreign contract, and general reflection remains deferred. [DEC-LAYOUT-002](../design/decisions/checked-memory-requests-and-layout-inspection.md) records this applicability decision; field-offset selection uses a compile-time string name.

Field-offset inspection uses `value.byteOffset("fieldName")` with a compile-time string naming a visible stored field of the receiver. The compiler checks the name and ordinary field visibility; runtime name lookup, first-class field values, and a dedicated field-identity selector are not introduced. The string contains one field name resolved through ordinary visible member lookup, including unambiguous promoted stored fields declared with `<-`. Dotted paths are not supported. The selected field must lie within the receiver's direct representation; promotion does not establish physical flattening or access to separately allocated storage. Offsets are relative to the queried receiver, including any enclosing inline field offsets. Invalid, inaccessible, ambiguous, or physically inapplicable selections are compile errors. `byteOffset` is a bodyless `compiler MAPPING` method with a temporary const receiver and no recoverable errors. Its result type is `u64`, consistent with the other layout and memory-extent queries.

Public layout inspection uses an existing instance for size, alignment, and field-offset queries, including fixed-size representation types. Required instance access follows ordinary temporary-access and lifetime rules. The public API does not additionally accept type/member designators without an instance. Fixed-size layout facts may still be obtained by tooling from source/compiler data. Runtime-dependent physical extent requires relevant shape or instance information; alignment and offsets are not thereby assumed to vary. This records the accepted instance-based direction without introducing general reflection or runtime type values.

The `byteSize()` and `byteAlignment()` methods are bodyless `compiler MAPPING` methods with temporary const receivers, `u64` results, and no recoverable errors. They obey ordinary member-conflict and overload rules: conflicting fields or identical method signatures are invalid; different overload signatures follow the established rules. `byteAlignment()` reports the alignment required by the value's representation when independently stored, not the guaranteed alignment of its current storage location. A packed field whose representation requires four-byte alignment therefore reports 4 even when its current storage alignment is only 1. Current storage alignment remains a separate compiler-proven fact; this query grants no stronger storage-access authority and does not change safe packed-field access.

The `byteSize()` result counts the queried instance's direct representation bytes, including inline fields/elements and padding, and excludes separately allocated owned backing storage and recursively owned objects. Allocator bookkeeping outside that direct representation is not counted. A descriptor-plus-buffer array representation therefore counts the descriptor's direct bytes; an inline runtime-sized representation counts its inline elements and may vary with the instance's shape. These conditional examples do not select an array representation strategy. Backing-region extent remains a separate MemoryRegion.extent() metadata query. This layout query introduces no recursive memory-accounting or shared-allocation traversal rule. Size and alignment queries apply to ordinary representation-side values, including scalars, structs, arrays, and sums, when their concrete representation is known. Field-offset queries remain restricted to visible stored struct fields under the existing selection rules. Semantic code and sealed C carriers do not gain access to these queries.

The following cases illustrate query applicability:

| Case | Required behavior |
| --- | --- |
| `value.byteSize()` on an ordinary `u32` value in representation code | Valid; reports direct representation size without requiring a struct wrapper. |
| `value.byteAlignment()` on an ordinary scalar, struct, array, or sum with known concrete representation | Valid; reports required alignment when independently stored. |
| `value.byteSize()` on an array or sum with known concrete representation | Valid; counts the instance's direct representation under the existing size rules, excluding separately allocated backing storage. |
| `value.byteOffset("field")` on a representation struct | Valid only for a visible stored field within the receiver's direct representation, including permitted promoted fields. |
| `value.byteOffset("field")` on a scalar, array, or sum | Invalid; field-offset inspection requires a struct receiver. |
| A layout query in semantic code or on a sealed C carrier | Invalid; these queries do not expose semantic layout or bypass carrier restrictions. |

Padding is not a field value and does not participate in ordinary field equality, hashing, or semantic copying. Language code cannot inspect anonymous padding as raw bytes. When a complete object representation becomes readable raw storage or crosses an outbound trust boundary, every padding byte is canonicalized to zero. Inbound padding establishes no semantic information and is ignored. Any reserved byte that must preserve or carry information must be declared as a named `byte` or `byte[N]` field rather than as anonymous padding. Canonicalization may be delayed until the observable boundary rather than performed on every aggregate initialization.

##### Ordered layout and packed access

Assume a target supporting aggregate alignment 4 where `u8`, `u16` and `u32` occupy 1, 2 and 4 bytes respectively and require those same alignments when independently stored.

```text
ordered<4> struct Header {
    tag: u8
    count: u32
    _: byte[1]
    code: u16
}
```

Start at byte zero and advance by each declared extent without rounding between fields.

| Declaration | Byte range | Placement |
| --- | --- | --- |
| `tag` | `[0, 1)` | Starts at the aggregate base. |
| `count` | `[1, 5)` | One byte past a four-byte-aligned base, so only byte alignment is available. |
| `_: byte[1]` | `[5, 6)` | Occupies one byte without creating a member. |
| `code` | `[6, 8)` | Offset 6 preserves two-byte alignment. |

The total is 8 bytes, divisible by 4. Each instance starts at a multiple of 4. Removing the padding moves `code` to offset 5 and leaves a size of 7. Reject that declaration without inserting a final byte. Also reject `ordered<3>`, an unsupported power of two, or a trailing field whose extent is known only at runtime. Omitting `ordered<N>` and the padding declaration leaves placement to the compiler.

For a mutable initialized `header`, ordinary reads, writes and temporary mutable access to `header.count` must preserve the field value and neighboring fields. A compiler using an aligned temporary for a mutation must make the update visible through the original field. If a foreign writer requires the actual field address aligned to 4, reject direct writable access at offset 1. An aligned copy cannot satisfy that address requirement.

If a permitted inbound representation has `FF` at offset 5, ignore that byte. When the complete representation next becomes readable raw storage or crosses an outbound trust boundary, the byte at offset 5 must be `00`. Ordinary field updates need no immediate padding write. To preserve the byte, declare a named field instead. A sealed C record with identical offsets still requires explicit member projections and conversions.

##### Instance size and required alignment

For the [ordered Header](#ordered-layout-and-packed-access), the compiler supplies these bodyless methods. Each eligible receiver type has the corresponding signatures with its own type in place of `Header`.

```text
compiler MAPPING byteSize(this: Header) -> u64
compiler MAPPING byteAlignment(this: Header) -> u64
```

Both calls take temporary const access to a live instance, leave ownership unchanged and have no recoverable error. Use the same target as the `Header` example. The last two rows assume illustrative concrete layouts for an array and a sum.

| Receiver | `byteSize()` | `byteAlignment()` | Reason |
| --- | ---: | ---: | --- |
| `header` | 8 | 4 | Seven bytes of inline fields plus the anonymous byte at offset 5. |
| `header.count` | 4 | 4 | The scalar requires alignment 4 when stored independently. Its placement at offset 1 still guarantees only byte alignment. |
| Array with a 16-byte descriptor aligned to 8 and 64 bytes of separately allocated elements | 16 | 8 | The element buffer and external allocator metadata are outside the instance. |
| Sum with a one-byte tag, three padding bytes and a four-byte inline payload slot, aligned to 4 | 8 | 4 | The complete inline representation counts even when the active alternative uses only one payload byte. |

If the array instead stores 64 one-byte elements inline with no other direct storage, its size is 64. Neither example prescribes an array layout. Reject `Header.byteSize()` with the type as receiver, either query in semantic source, and either query on a sealed C carrier. A successful alignment query supplies no new proof for a direct foreign write to `header.count`.

##### Stored field offsets

Use the [ordered Header](#ordered-layout-and-packed-access) as an inline field of a second representation struct. Assume both the enclosing field and the selected members are visible at the query site.

```text
ordered<4> struct Packet {
    sequence: u32
    <- header: Header
}
```

For a live `packet`, the bodyless `compiler MAPPING` method `byteOffset` takes temporary const access to its receiver and resolves one compile-time string by ordinary member lookup. Successful calls return a `u64` byte count without recoverable errors. Promotion makes the nested name visible while preserving the inline `Header` at offset 4.

| Query | Result | Origin of the offset |
| --- | ---: | --- |
| `packet.byteOffset("sequence")` | 0 | First stored field of the packet. |
| `packet.byteOffset("header")` | 4 | Four bytes follow from the preceding `u32`. |
| `packet.header.byteOffset("code")` | 6 | Measured from the header, including its anonymous padding byte. |
| `packet.byteOffset("code")` | 10 | Measured from the packet. Add the enclosing offset 4 and the inner offset 6. |

For a default-layout representation struct with the same declarations, use the actual placement chosen by the compiler. If it places the inline header first, the promoted `code` offset is 6. Observing that result guarantees no placement on another target or compiler version.

Reject each of the following at compile time.

- `packet.byteOffset("header.code")` supplies a path. To change the origin, select the receiver before the call as in the third row.
- A runtime name, an unknown name or `"_"` cannot select a stored field. Anonymous padding has no member name.
- A field hidden at the query site is inaccessible. Two promoted fields exposing the same name without a unique resolution make the selection ambiguous.
- A promoted name resolving into separately allocated backing has no byte offset within the receiver. An inline descriptor's own offset cannot substitute for its payload's offset.
- `packet.sequence.byteOffset("code")` has a scalar receiver. Only representation structs support field offsets.

<a id="migrated-src-arch-representation-values-001"></a>
### Semantic values in the representation dialect

Semantic values whose abstraction depends directly on compiler-controlled representation need not be fundamental representation-dialect types.

In particular, the representation dialect should not treat the semantic `str` as an interchangeable low-level representation. External interfaces may instead require explicit forms such as:

```text
UTF-8 bytes
UTF-16 code units
NUL-terminated byte sequence
length-prefixed data
```

A semantic `str` is established or materialized through the dialect boundary rather than silently equated with one of these representations.

`str` is the only compiler-known semantic text type. Its storage representation remains hidden, and neither dialect exposes a compiler-defined character type or a compiler-defined `EncodedText` aggregate. The compiler understands source files as UTF-8 and validates string-literal escapes, but it does not make a particular runtime encoding part of the `str` contract.

Explicit encoded storage is ordinary library-defined representation code over `byte`, fixed arrays, `MemoryRegion`, and other representation facilities. A library may define nominal storage types such as `Utf8Text`, keep their storage private, and provide validation, decoding, and encoding algorithms. Those storage types remain ordinary structs; they do not become compiler-owned contracts. Under [DEC-PROTOCOL-003](../design/decisions/registered-text-encoding-conversions.md), conversion between semantic `str` and encoded storage inside a bridge uses regular explicit `to` syntax, mediated by the compiler through a compiler-owned encoding protocol that libraries may implement and register. One registered implementation supplies both encoding and decoding under P5-TEXT-04. This extends the earlier library-only conversion mechanism without introducing a compiler-defined encoded-text aggregate or arbitrary nominal conversion dispatch. The compiler checks the protocol's specified obligations and ordinary type, visibility, ownership, initialization, range, error, and bridge contracts; conformance alone does not prove an arbitrary encoding algorithm correct.

The encoding `to` target names the ordinary encoded result type E; decoding `encodedValue to str` selects through the encoded source type E. Each conversion requires exactly one eligible live `TextEncoding<E, S, D>` registration. Accessibility uses ordinary function lookup, qualification, lexical/module visibility, direct imports, and normal name shadowing from SPEC-04. Compilation-closure membership alone grants no access, and no additional encoded-type proximity or registration-order priority is introduced. Selectable variants such as FastUtf8 and CompactUtf8 have distinct nominal encoded types. Neither registration names nor state types are conversion selectors. The accepted API and execution contract appear below. The original `str to _` discussion does not establish a literal wildcard target or grant semantic-value access to arbitrary representation helpers.

Under P5-TEXT-05, the compiler owns semantic `str` traversal and construction and invokes representation-level Unicode scalar codec hooks. Codec bodies receive no semantic `str` or privileged general string traversal/construction operations. The hook model exposes no raw `str` storage and adds no public character type. P5-TEXT-13's accepted contract below defines incremental input/output access and publication.

Under P5-TEXT-06, the registered implementation creates fresh private incremental state for every conversion. Partial decode sequences and other progress are independent between conversions rather than shared mutable registration state. Concrete S/D object types are implementation-specific generic arguments; state access, lifetime, failure, cleanup, and other implementation dependencies obey ordinary rules.

Under P5-TEXT-09, encoding protocol hooks declare and are invoked with fixed WITHIN contracts. They may manipulate explicitly supplied per-conversion state, but ambient effects and foreign C calls are unavailable. Ordinary allocator, MAPPING, lifetime, and concurrency rules apply; a stronger concrete implementation does not narrow compiler-mediated hook invocation. The bare BEYOND alternative is not selected, and the separate universal BEYOND bridge lifecycle contracts are unchanged.

Under P5-TEXT-10/13, the five hooks are `beginEncode`, `encodeScalar`, `finishEncode`, `beginDecode`, and `decodeScalar`. Decoding returns none only after complete input and final-state validation; truncated or invalid input reports BadConversion. No partial successful string or separate decoding finish hook is introduced. The accepted typed inventory and ordinary cleanup integration appear below.

Under P5-TEXT-11, hook scalar inputs and successful decoded scalar outputs have type `u32 d{[0, 0xD7FF] | [0xE000, 0x10FFFF]}`. Ordinary integers/domains exclude surrogates and values above U+10FFFF without a character type or alias. Compiler traversal supplies valid scalars; decoder code establishes that domain through ordinary type/refinement checks before returning. A return outside the required domain is invalid rather than implicitly accepted for a later raw-u32 guard. Malformed input uses the declared BadConversion alternative.

The required core-library encoding baseline is ASCII, UTF-8, UTF-16 little-endian, UTF-16 big-endian, UTF-32 little-endian, and UTF-32 big-endian. Implementations may share one codec per encoding family and parameterize endianness internally; the public contract must still make byte order explicit where it matters. Libraries may add further encodings without extending the language.

Decoding must validate the declared encoding and report invalid input explicitly. It must not silently replace malformed input. Encoding from `str` must report when the target encoding cannot represent a semantic value. NUL termination, length prefixes, byte-order marks, and other framing are separate representation or bridge contracts rather than properties implicitly attached to an encoding.

Under P5-TEXT-07/08, explicitly written registered text `to` performs checked codec validation with ordinary `error<BadConversion>` for malformed or unrepresentable input. This is the text-specific extension to DEC-BRIDGE-004's proof-only conversion policy, not implicit validation or undeclared failure. The bridge handles conversion errors or declares every propagated alternative. Allocation retains its existing contract, partial results clean normally, and numeric/other logical mappings retain their proof-only policy. P5-TEXT-13 defines the fixed hook/result signatures below; ordinary partial-conversion proofs govern exclusion of impossible errors.

The same principle applies generally: representation-level code deals with the representation that is actually required, while the semantic dialect deals with the semantic value established from it.

#### TextEncoding protocol signatures and execution

The compiler-owned protocol `TextEncoding<E, S, D>` has three ordinary [single-letter generic parameters](02-lexical-structure.md#naming-conventions). `E` is the encoded value type, `S` is the encoding-state object type, and `D` is the decoding-state object type. Runtime `state` arguments are instances of those types created for each conversion. They are not runtime generic arguments or typestate declarations. The two state roles may use different concrete types or the same type; ordinary generic inference, nominal conformance, and type compatibility apply. No associated-type mechanism is introduced.

For example, a library may supply `TextEncoding<Utf8Text, Utf8EncodeState, Utf8DecodeState>` using three ordinary representation types. These example names are library declarations, not additional predefined types. `E` determines conversion selection; state parameters come from the eligible registered protocol specialization. Different state types do not disambiguate two eligible registrations for the same encoded conversion type.

The accepted method signatures, with `E`, `S`, and `D` bound by that protocol, are:

```text
WITHIN beginEncode(this: Self) -> S | error<Allocation>

WITHIN encodeScalar(
    this: Self,
    mut state: S,
    scalar: u32 d{[0, 0xD7FF] | [0xE000, 0x10FFFF]}
) -> none | error<BadConversion, Allocation>

WITHIN finishEncode(this: Self, unique mut state: S) ->
    E | error<BadConversion, Allocation>

WITHIN beginDecode(this: Self, input: E) ->
    D | error<BadConversion, Allocation>

WITHIN decodeScalar(this: Self, mut state: D, input: E) ->
    u32 d{[0, 0xD7FF] | [0xE000, 0x10FFFF]} |
       none | error<BadConversion, Allocation>
```

`this` supplies temporary const access to the registered implementation. `input` supplies temporary const access to the encoded source. Scalar steps temporarily mutate fresh state. `finishEncode` receives unique mutable ownership of the encoding state through ordinary ownership transfer; it may move owned output into the returned complete `E` and cleans remaining live state under ordinary rules. The signatures explicitly declare their Allocation alternatives in every allocator context. The conversion operation exposes or excludes allocation failure according to the selected allocator and established proofs; no context-dependent hook signature or new allocator mode is added.

The general `register` declaration names the complete protocol specialization and supplies a conforming implementation. For instance, given accessible library types and a factory returning a conforming implementation:

```text
register utf8: TextEncoding<Utf8Text, Utf8EncodeState, Utf8DecodeState> =
    makeUtf8Codec()
```

The registration exposes its declared protocol contract under the existing registry rules. Function-style accessibility and ordinary lifetime checking determine which registrations are eligible at a conversion. Matching uses ordinary generic/type contracts with `E` as the encoded target/source role; a missing or ambiguous eligible registration is a compile error. Neither a registration name nor an S/D type is an additional conversion selector.

For encoding, the compiler evaluates the semantic source under ordinary expression rules, invokes `beginEncode`, then invokes `encodeScalar` for its Unicode scalars in source sequence, then `finishEncode`. Successful steps return the ordinary value `none`. The compiler does not invoke later stages after a reported error. Encoding state owns partial output until finalization transfers a complete encoded value. Empty input still uses begin and finish, with no scalar steps; framing is never inferred from the encoding name.

For decoding, the compiler evaluates the encoded source and invokes `beginDecode`. Each `decodeScalar` receives temporary mutable state and temporary const access to that same encoded source. A successful scalar contributes to compiler-managed semantic text construction; `none` means the complete source and terminal state have validated. `BadConversion` reports malformed input, including a truncated final sequence. No separate finish-decoding hook exists. The source remains available and readable under ordinary const temporary-access rules through its last decoder use; decoding neither consumes it nor permits its borrow to escape through state or result.

The compiler publishes only a complete successful result. Any hook error or materialization failure follows ordinary handling/propagation, reverse initialization cleanup, and crash unwinding. A begin-hook failure creates no successfully initialized S/D binding; partially constructed hook locals still clean normally. A step failure cleans remaining state and partial output. Finalization consumes S exactly once, so neither the caller nor a second finalization may reuse its moved authority. D cleans normally after end-of-input or failure. Result materialization and allocator-region escape use SPEC-07/08 rules. Generated hook calls and all state/result cleanup participate in ordinary effect and concurrency checks; compiler-managed state creates no effect or lifetime exemption.

Codec algorithms remain responsible for value correspondence and complete validation. Nominal conformance and scalar-domain checking do not prove an arbitrary encoding/decoding algorithm correct. Exact physical construction of ordinary encoded/state types is ordinary representation implementation work.

An illustrative paired bridge fragment, assuming `api` exposes the semantic declaration and `utf8codec` exposes its ordinary encoded type plus one eligible live registration, is:

```text
-- semantic contract
public bridge WITHIN roundTrip(text: str) ->
    str | error<BadConversion, Allocation>

-- representation implementation
implements bridge WITHIN api::roundTrip(text: str) ->
    str | error<BadConversion, Allocation> {
    encoded: utf8codec::Utf8Text = try text to utf8codec::Utf8Text
    return encoded to str
}
```

The semantic parameter stays within its bridge body. Compiler-driven encoding hooks receive scalars, not `str`; decoding publishes the declared semantic result. Propagated failures are admitted by the paired contract. Normal callable/allocation checking still governs whether a selected context can satisfy that declaration.

Representative conformance cases are:

| Case | Required outcome |
| --- | --- |
| One accessible live matching registration and valid input | Complete encoded or semantic result, unless ordinary operational failure occurs. |
| No eligible registration, or multiple eligible registrations matching the encoded conversion type | Compile error. Different S/D types do not remove ambiguity. |
| Different nominal encoded variants such as FastUtf8 and CompactUtf8 | Ordinary distinct type identities; no implicit interchangeability. |
| Decoder returns a value outside the scalar domain without establishing the required type | Type-checking error; no raw-u32 publication path. |
| Decoder input is mutated through its temporary const parameter, retained as a temporary borrow, or used after its lifetime ends | Ordinary access/lifetime error. |
| Encoding state is reused after consuming finalization | Ordinary initialization/ownership error. |
| Empty input | Begin/finish encoding or begin/end-of-input decoding; no scalar is invented. |
| Hook detects malformed, truncated, or unrepresentable input | Declared BadConversion; partial output does not publish. |
| Allocation fails where the selected allocator exposes failure | Ordinary Allocation handling and cleanup, not BadConversion. |
| Hook reaches ambient effects or a foreign C call | Incompatible with its WITHIN contract. |
| State or result teardown requires stronger effects | Ordinary generated-call/cleanup checking accounts for those effects. |

##### Registered text conversion cases

For each row, use the library's encoded type `E` for the stated encoding and byte order. With one accessible live registration and successful allocation, `text to E` must produce the listed hexadecimal bytes and `encodedValue to str` must recover the original scalar sequence. These examples use unframed payloads without a byte-order mark, length prefix or NUL terminator. The last column gives a separate complete input that must fail decoding with `error<BadConversion>`.

| Encoding | Unicode scalars | Bytes in both directions | Invalid bytes |
| --- | --- | --- | --- |
| ASCII | U+0041 | `41` | `80` |
| UTF-8 | U+0041 U+1F600 | `41 F0 9F 98 80` | `41 F0 9F 98` |
| UTF-16LE | U+0041 U+1F600 | `41 00 3D D8 00 DE` | `3D D8` |
| UTF-16BE | U+0041 U+1F600 | `00 41 D8 3D DE 00` | `D8 3D` |
| UTF-32LE | U+0041 U+1F600 | `41 00 00 00 00 F6 01 00` | `00 00 11 00` |
| UTF-32BE | U+0041 U+1F600 | `00 00 00 41 00 01 F6 00` | `00 11 00 00` |

Apply the [protocol execution rules](#textencoding-protocol-signatures-and-execution) to these cases:

- **Selection.** Resolve `E` from the target on encode and the source on decode. With no accessible live registration or two eligible registrations for that `E`, reject either expression at compile time. Different state types cannot break the tie.
- **Unrepresentable text.** Encoding U+0041 followed by U+1F600 as ASCII reports `error<BadConversion>` on the second scalar. Clean the private encoding state and partial output without calling `finishEncode` or publishing `41`.
- **Malformed input.** The truncated UTF-8 sequence invalidates the entire result, even if the decoder already emitted U+0041. Discard partial text and clean initialized state. The UTF-16 examples end with an unpaired high surrogate. The UTF-32 examples exceed U+10FFFF.
- **Allocation failure.** If a fallible allocation fails while building otherwise valid output, clean live state and partial output and handle or propagate `error<Allocation>`. Every new conversion starts with fresh state. All five hooks retain their fixed `WITHIN` contracts.

These cases are specification expectations, not executed compiler tests.

Related registry entries: [`OPEN-BRIDGE-001`](appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment), [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer), and [`OPEN-PARSER-001`](appendices/open-items.md#open-parser-001--complete-concrete-grammar).

<a id="migrated-src-arch-raw-storage-001"></a>
### Initialization and raw storage

The existing initialization model remains useful in the representation dialect and may become more explicit there.

Semantic code distinguishes:

```text
storage for T
    ↓ initialize
live T
```

Representation code may additionally manipulate raw storage for which no live typed value has yet been established.

Conceptually:

```text
raw storage
    ↓ establish valid representation of T
initialized T
```

The representation dialect may therefore need lower-level primitives for size, alignment, raw storage, placement, and construction, while still participating in the same definite-initialization and lifetime system.

The allocator foundation is organized bottom-up as:

```text
MemoryProvider.claim -> MemoryRegion -> Allocator<mode>
ForeignMemoryProvider.adopt -> MemoryRegion
```

`MemoryRequest` is a representation-dialect request for raw storage. Its contract includes at least required extent and alignment. The initial model introduces no public nominal `ByteExtent` or `Alignment` types: relevant memory-management contracts expose ordinary representation-integer expressions, while the compiler checks them contextually against canonical internal domains for target-addressable byte extent, valid alignment, overflow, and target compatibility. This is a provisional baseline subject to revision after implementation experience. Validating a request establishes no initialized bytes. A provider may return a compatible region larger than the requested minimum.

Alignment in these contracts uses the [shared target-supported power-of-two domain](#alignment-domain), including alignment supplied or inferred during foreign adoption.

MemoryRequest construction performs checked validation of supplied extent/alignment operands. Its validation result is `MemoryRequest | error<BadConversion>`; successful construction establishes a positive target-addressable byte extent, target-supported positive power-of-two alignment, and the existing contextual overflow/target-compatibility requirements. Zero extent is invalid for requests in the accepted starting baseline and cannot produce a successful request. Invalid request operands produce BadConversion at construction rather than requiring the caller to prove validity beforehand. Creating the request does not allocate its requested storage. `claim` and allocator allocation retain their existing Allocation contracts, and `adopt` retains its separate BadConversion contract.

The accepted checked-construction API is the ordinary compiler-provided factory:

```text
compiler MAPPING makeMemoryRequest(extent: u64, alignment: u64) ->
    MemoryRequest | error<BadConversion>
```

It uses ordinary invocation and error propagation, for example `request: MemoryRequest = try makeMemoryRequest(size, alignment)`. The factory is a bodyless compiler intrinsic: its complete typed contract and documented validation behavior remain inspectable, but it has no Skiss implementation body. The compiler modifier follows [SPEC-07](07-callables-effects-and-errors.md#compiler-owned-bodyless-callables) and [DEC-COMPILER-001](../design/decisions/compiler-owned-bodyless-callables.md), preserving ordinary MAPPING and error semantics. Request and region metadata methods are defined below. No request-construction interface or additional MemoryProvider method is selected. MemoryProvider consumes an already-valid request through its existing claim contract. This request-only positive-extent rule does not change array dimensions or independently settle zero-extent region operations or foreign null-pointer mapping. See [DEC-LAYOUT-002](../design/decisions/checked-memory-requests-and-layout-inspection.md).

`MemoryRegion` is a representation-dialect, unique, linear, unforgeable capability over raw memory. It carries compiler-tracked provenance, extent, alignment, provider identity, and lifetime. It cannot be forged from an integer address. Its core operations claim or receive a region, split one unique region into disjoint regions, merge compatible adjacent regions, and release a unique region to its provider. Split, merge, and release consume the supplied region authority so stale region capabilities cannot remain usable.

MemoryRequest and MemoryRegion expose read-only metadata through bodyless compiler MAPPING methods:

```text
-- MemoryRequest methods
compiler MAPPING extent(this: MemoryRequest) -> u64
compiler MAPPING alignment(this: MemoryRequest) -> u64

-- MemoryRegion methods
compiler MAPPING extent(this: MemoryRegion) -> u64
compiler MAPPING alignment(this: MemoryRegion) -> u64
```

The receivers provide ordinary temporary const access without ownership transfer. Request getters report validated minimum extent and required alignment; region getters report current region extent and established alignment. Calls use ordinary method syntax, for example `request.extent()` and `region.alignment()`. They expose metadata only, with no mutation, storage-access authority, or raw address. Read-only public metadata fields are not selected. [DEC-LAYOUT-002](../design/decisions/checked-memory-requests-and-layout-inspection.md#read-only-request-and-region-metadata) records the accepted signatures; region provenance and lifetime obligations remain unchanged.

#### Memory request and region metadata cases

Assume a target that supports alignments 1, 2, 4 and 8, rejects alignment 16 and limits addressable extents to 4,294,967,295 bytes. Both factory arguments are `u64`. The target limits in this example are illustrative.

1. Construct `request` with `try makeMemoryRequest(1, 1)`. The smallest positive request succeeds. Before any provider call, `request.extent()` and `request.alignment()` each return 1.
2. Call `system_memory.claim(request)` on a registered provider. Suppose it returns a region covering 16 bytes with established alignment 8. Then `region.extent()` returns 16 and `region.alignment()` returns 8. The request still reports 1 and 1. The provider may also satisfy this request exactly.
3. Reading metadata leaves the region live and proves no bytes initialized. Release the region once through its provider when finished. If the provider cannot satisfy the valid request, `claim` returns `error<Allocation>` and there is no region to release.

| Factory inputs (extent, alignment) | Result before any provider call |
| --- | --- |
| `(13, 4)` | Valid. The extent is a minimum byte count. The divisibility rule for an ordered struct's size does not apply. |
| `(0, 1)` | `BadConversion` because the extent is zero. |
| `(4294967296, 1)` | `BadConversion` because the extent fits `u64` but exceeds the example target's limit. |
| `(1, 0)` or `(1, 3)` | `BadConversion` because the alignment must be a positive power of two. |
| `(1, 16)` | `BadConversion` because this target does not support alignment 16. |

An [empty adopted region](#region-construction-during-foreign-adoption) bypasses request construction. With valid evidence establishing alignment 8, its `extent()` returns 0 and its `alignment()` returns 8. It grants no byte access and retains its foreign provider's release obligation.

#### Raw byte access and providers

Dynamic raw-byte access operates directly on a `MemoryRegion` through bounded offset/count operations rather than by producing a range-owning or range-borrowing span. The required operations are `readByte(offset)`, `writeByte(offset, value)`, `fillBytes(offset, count, value)`, and `copyBytes(source, sourceOffset, destinationOffset, count)`. Initialization is tracked for byte ranges: writes and fills establish initialization, copying requires initialized source bytes and initializes the destination, and reading an uninitialized byte is invalid.

Every raw-byte operation requires its complete range to be proven within the region. A statically out-of-bounds range is a compile error. An unresolved dynamic range must first be checked explicitly, for example with `region.contains(offset, count)`; the true branch refines that range as in bounds. The primitive operation does not silently crash or add `error<Bounds>`. Reading or copying also requires the source range to be proven initialized. These preconditions use ordinary compiler refinement, and successful writes, fills, and copies establish initialization of their destination ranges.

`destination.copyBytes(source, sourceOffset, destinationOffset, count)` is one compiler-owned combined-access transaction. Source and destination may be the same region. The operation behaves as though all source bytes were captured before any destination byte changed, so overlap has deterministic snapshot/`memmove` semantics in every case. The access checker treats the source read and destination write as one declared primitive access footprint rather than as two independently created temporary accesses. Proven disjointness may change lowering but not observable behavior. This primitive permission does not relax the general rule that ordinary mutable temporary access is exclusive, and it creates no partial ownership or persistent range access. There is no separate `copyBytesFrom` or `copyBytesWithin` operation.

Allocator implementation code may inspect region metadata and manipulate raw bytes while it owns the region. While storage is leased to a live value, allocator code cannot independently access that value's payload through retained authority. The compiler owns this lease transition and returns region authority only after the live value has completed cleanup. This permits strategies such as zeroing, poisoning released storage, and red zones without allowing concurrent hidden access to live values.

`MemoryProvider` is the inspectable compiler-owned protocol for a representation or bridge-level source of regions:

```text
protocol MemoryProvider {
    WITHIN claim(mut this: Self, request: MemoryRequest) ->
        MemoryRegion | error<Allocation>

    WITHIN release(mut this: Self, unique region: MemoryRegion)
}
```

Both methods are mandatory and neither permits `unsupported`. `claim` returns a region satisfying the request or `error<Allocation>`. `release` consumes the unique region authority and returns no recoverable error; an internal release failure crashes. Region subdivision and recombination belong to `MemoryRegion`, not to the provider protocol. Resize, remap, commit, decommit, and other specialized facilities are not universal provider operations; a later compiler-owned specialized protocol may expose one only when a concrete registered use case requires it.

`ForeignMemoryProvider` is a separate inspectable compiler-owned protocol for transferred foreign storage. Its mandatory operations are `adopt` and `release`. One registered implementation may serve multiple simultaneously live adopted regions; it is not instantiated or registered once per handle. Correlating regions with handles or cleanup data is private implementation responsibility rather than protocol surface. Private implementation fields may contain carriers from the implementation's lexical foreign environment, but remain confined to it. No new associated-type or `sealed` declaration form is introduced.

`ForeignMemoryHandle` is the compiler-owned interface constraining the handle type parameter of `ForeignMemoryProvider`. It uses no separate `Storage` type or interface. Its fixed contract is:

```text
compiler interface ForeignMemoryHandle {
    uncopyable

    MAPPING extent(this: Self) -> u64 | none
    MAPPING alignment(this: Self) -> u64 | none
    MAPPING initialization(this: Self) -> u64 | none

    BEYOND cleanup(unique this: Self)
}
```

Each concrete handle is its provider-specific storage authority and may privately contain a C pointer, opaque token, cleanup context, or other carriers from its lexical foreign environment. `extent() -> none` requires provider-specific adoption to derive a valid extent from that concrete storage; `alignment() -> none` requires valid alignment to be inferred. `initialization() -> none` proves no bytes initially initialized, while `initialization() -> N` establishes the initialized prefix `[0, N)` and requires `N` not to exceed the adopted extent. `cleanup` consumes the handle, returns no recoverable error, and crashes if required foreign cleanup cannot complete. `ForeignMemoryHandle` is itself compiler-managed and lifetime-bearing: when final authority over an unadopted live handle ends through explicit release, scope cleanup, return unwinding, propagation, or crash unwinding, the compiler invokes `cleanup`. This special contract adds no general `Cleanup` interface and requires no manual close.

`adopt` mirrors the shape of `MemoryProvider.claim`: it receives mutable provider access and returns `MemoryRegion | error<BadConversion>`. Instead of a `MemoryRequest`, it receives a `unique Handle` carrying the foreign adoption evidence. `BadConversion` is the sole recoverable failure and means the consumed handle could not establish the required region contract. Provider-specific foreign-operation failures occur before handle construction; `Allocation` and provider-defined error parameters are not part of the adoption surface. The compiler-owned handle interface declares `uncopyable`, and implementations inherit that property through conformance. `move` appears only in the call expression that transfers that handle. Calling `adopt` consumes the supplied handle authority immediately. Success transfers its lifetime into provider-managed provenance attached to the returned region. If adoption fails, the provider must invoke the handle's mandatory consuming cleanup operation before returning `BadConversion` and leave no live implementation state for it. The handle is never implicitly recovered by the caller.

`release` has the same receiver, `unique region: MemoryRegion` parameter, and no-result shape as `MemoryProvider.release`. It receives no separate handle or cleanup-state parameter. Final cleanup of an adopted region automatically dispatches to the matching registered provider's `release`. Finding and removing the corresponding handle is provider responsibility; the recovered handle performs cleanup through its mandatory consuming method. Both foreign-provider operations are `BEYOND`; the shared receiver/parameter/result shape does not inherit `MemoryProvider`'s `WITHIN` callable kind. Handle cleanup has no recoverable result, and failure to complete it is `crash`, consistent with automatic `MemoryProvider.release` cleanup.

An implementation is specific to one lexical `foreign X` environment. Its `adopt` and `release` bodies may use that environment's sealed carriers, but no carrier or retained cleanup state becomes an ordinary Skiss value. `ForeignMemoryProvider` has one constrained type parameter, conventionally named `H`, whose argument implements `ForeignMemoryHandle`; there is no `Storage` parameter. Provider-specific `adopt` converts concrete `H` storage authority into the region. A successful adoption must establish bounded storage, consistent extent and alignment, initialization, unique ownership transfer, matching release provenance, and absence of any remaining foreign ownership or access. Success is the trusted assertion that these obligations hold; returning a region while foreign access remains makes the implementation non-conforming. Concrete implementations may establish readiness through private state or ordinary typestate, but the universal handle and provider contracts add no readiness method or retention-state parameter. Provider-private state after success is inaccessible cleanup provenance, not independent access authority. These are typed protocol obligations rather than public `MemoryRegion` fields. Extent and alignment evidence uses ordinary representation-integer expressions under the same contextual checks as other memory-management contracts; it does not introduce ABI-only or generally nameable extent/alignment types. Provider registration cardinality and implementation responsibility for multiple live associations are settled; internal lookup machinery is outside the language contract. Adoption exposes only `BadConversion` as a recoverable failure.

Direct `to MemoryRegion` from a foreign pointer is invalid. A `ForeignMemoryProvider` implementation is the privileged boundary that constructs the opaque region capability. Storage that remains foreign-owned is accessed through compatible C functions or helpers/shims rather than a native borrowed-memory value; handles that do not denote one independently owned contiguous raw-memory region remain nominal resources.

#### Region construction during foreign adoption

The compiler supplies the bodyless `makeMemoryRegion` function. Its signature for a sealed C `void*` is

```text
compiler BEYOND makeMemoryRegion(pointer: C::(void*), byteLength: u64) ->
    MemoryRegion | error<BadConversion>
```

The same signature applies with the first parameter replaced by each supported sealed C object pointer type. For example, a `C::(unsigned char*)` argument needs no cast to `void*`. The pointer must permit writable, exclusively owned storage. Reject integers, function pointers and any use requiring removal of pointed-to `const` or deferred volatile or atomic access, even for zero bytes.

Use ordinary invocation and error propagation within the authorized `adopt` implementation.

```text
region: MemoryRegion = try makeMemoryRegion(pointer, byteLength)
```

The compiler binds the call to the handle consumed by this invocation of `adopt` and the provider registration receiving it. Neither is an extra source argument. Reject a call from an ordinary adapter or from `release`, even in the same foreign environment. The binding grants no authority over unrelated storage and cannot establish overlapping region authorities. It introduces no general positional type construction or writable region fields.

**Construction checks.** Compare the pointer and byte range with the handle's extent, alignment and initialized prefix, including any required provider derivations. The following cases assume eligible argument types and otherwise consistent evidence.

| Inputs and evidence | Required outcome |
| --- | --- |
| Live, exclusively transferred storage of 16 bytes, address aligned to 8, extent 16, alignment 8, initialized prefix 6, byte length 16 | Construct over the existing storage without allocating or copying the payload. Only bytes in `[0, 6)` are established as initialized. |
| Null or non-null pointer, byte length zero, empty extent | Construct an empty region without reading storage or granting byte access. Preserve the provider association and cleanup obligation. The positive extent rule for `MemoryRequest` is unchanged. |
| Null pointer, positive byte length | `BadConversion`. |
| Detectable misalignment, overflowing address range, 16 bytes requested from a known 8-byte extent, or 17 initialized bytes claimed for a 16-byte region | `BadConversion`. |
| Undetectably dangling pointer, false allocation extent, incorrect release provenance or continued foreign access after transfer | The provider violates the foreign contract. Mechanical validation cannot guarantee detection. |

**Cleanup paths.** Exactly one live authority is responsible for the consumed storage at each step.

1. If construction fails, propagation out of `adopt` consumes the still-live handle through its cleanup method before returning `BadConversion`. No region exists to release. The caller never recovers the handle.
2. On construction success the region carries release provenance. If the region stays local on scope exit or later error propagation, ordinary cleanup calls the matching provider's `release`. Do not also clean the handle independently.
3. Returning the region transfers ownership to the caller. No local release runs for that region. When final authority ends, even for an empty region, the matching provider's `release` removes the association and invokes the corresponding handle's consuming cleanup once.

For example, if one registration adopts two distinct buffers and the second region dies first, release must recover only the second handle. The first region remains live until its own release. Private bookkeeping confers no independent access to either buffer.

#### Provider registration

The compiler/runtime supplies at least one system provider so allocator construction has a bootstrap source. Representation code may implement providers in terms of other providers or regions. The two-operation protocol is sufficient for every allocator: allocator-specific resizing, pooling, reservation, or commitment policy is implemented above claimed regions.

Memory-provider implementations are ordinary representation objects before registration, but provider-protocol operations require a registration. The general `register` declaration names the protocol explicitly:

```text
register system_memory: MemoryProvider =
    SystemMemoryProvider(...)
```

Registration consumes and pins that specific implementation object under the compiler-known name for the registration lifetime. The registered name exposes the `MemoryProvider` protocol, whose methods use ordinary method-call syntax, for example `system_memory.claim(request)` and `system_memory.release(move region)`. The registered object cannot move, be released, or deregister while any derived region remains live. Top-level registrations are permanent; a local registration ends after all dependent regions, values, and joined tasks have completed cleanup.

Allocator implementations have no mandatory backing field and cannot depend on registered allocator instances. They may call any visible registered memory provider, receive already-claimed regions during construction, use fixed storage without later provider calls, and organize owned regions with any valid allocation strategy. The compiler infers provider dependencies from ordinary calls and checks dependency lifetimes, concurrency, provenance, and cycles. New root regions cannot be forged by allocator code; they originate from a memory provider or its explicit foreign/system bridge.

An allocator may contain ordinary representation-only helper state implementing a private heap, pool, free list, arena, or other region-management algorithm. Such a helper is not a nested registered `Allocator`. If several allocators must share one existing heap pool, that pool is exposed as a registered `MemoryProvider`; each allocator then claims and releases regions through that provider.

Within these rules an allocator may retain, split, and merge uniquely owned regions; lease them to compiler-created live values; reclaim them only after leases end; and release them through recorded provenance. It cannot copy or share region authority, forge a region from an address, access a leased payload, or release a region through an unrelated provider.

A provider backed by a foreign API is an explicit bridge trust boundary. The compiler validates the locally observable contract, including nullability, extent, alignment, overlap, provenance, and authority transitions, but cannot prove that foreign code never aliases or prematurely releases the underlying memory.

Custom providers and allocators may declare the compiler-owned `nonconcurrent` property. Without it, the compiler must establish concurrency safety from the implementation and its transitive dependencies; lack of proof is an error rather than an implicit trust assertion. A nonconcurrent registration remains usable in sequential code but cannot be reached by potentially overlapping operations.

Related registry entries: [`OPEN-REPRESENTATION-002`](appendices/open-items.md#open-representation-002--raw-pointers-and-addresses), [`OPEN-REPRESENTATION-003`](appendices/open-items.md#open-representation-003--alignment-layout-and-packing). Binding/value/storage relationships follow SPEC-08.

<a id="migrated-src-arch-rep-allocators-001"></a>
### Allocators

Allocator semantics remain shared between the dialects.

`Allocator<mode>` is a common, compiler-owned, inspectable protocol. Protocol declarations remain inspectable across dialect boundaries; representation implementation bodies are not hidden merely because semantic code cannot directly use their low-level entities.

Allocator registration declarations and `@allocator` context selection are common-language features available in either dialect. The registry itself is compiler-owned. Custom allocator implementation bodies and implementation-only objects are representation-dialect entities and are not ordinary runtime values. Semantic code may register and select an allocator implementation exposed across the dialect boundary; it does not otherwise instantiate, manipulate, or access the implementation object.

An ordered fallback chain is attached to an allocator registration as static registry metadata. It is not an allocator-protocol field, an `OPERATION`, or an array of runtime allocator values. Consequently, one implementation may be registered several times with different fallback policy while the compiler retains a complete dependency, lifetime, concurrency, and provenance graph.

Semantic code uses allocator contexts as lifetime and placement contracts:

```text
@arena {
    ...
}
```

As implementation freedom, representation code may implement allocator strategies from low-level mechanisms such as:

```text
memory mappings
raw regions
addresses
size/alignment
reserve/commit operations
foreign allocation APIs
GPU memory
```

The low-level dialect therefore receives the primitives needed to implement allocator behavior, while the allocator contract, registration syntax, and context use remain shared. `Allocator<mode>` is defined in terms of `MemoryRequest` and unique `MemoryRegion` authority; allocator implementations acquire regions from registered memory providers, constructor-supplied regions, or fixed storage rather than receiving unrestricted address authority. Exact raw byte, pointer, layout, and foreign-provider details are completed by the representation issues and do not redefine allocator-context use.

Related registry entries: [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer).

<a id="migrated-src-arch-rep-concurrency-001"></a>
### Concurrency

The structured concurrency model remains available unchanged in the representation dialect:

```text
concurrent {
    task f(x)
    task g(y)
}
```

Low-level code should use the same safe abstractions where possible.

The representation dialect additionally needs the primitives required to implement concurrency runtimes and external synchronization mechanisms, potentially including:

```text
OS threads
atomics
memory ordering
fences
blocking/wakeup primitives
thread-local state
scheduler primitives
```

These are implementation mechanisms beneath the structured concurrency model, not replacements for it.

The presence of low-level concurrency primitives does not make arbitrary concurrent access safe; the same ownership and concurrency guarantees remain applicable.

Related open items: [`OPEN-REPRESENTATION-005`](appendices/open-items.md#open-representation-005--low-level-concurrency-primitives).

<a id="migrated-src-arch-rep-modules-001"></a>
### Modules and visibility

This subsection is a non-normative summary of [Names, Modules, and Programs](04-names-modules-and-programs.md). Modules and visibility have the same semantics in both dialects.

In particular, representation code does not gain universal privileged access merely because it belongs to the low-level dialect. `internal` and other visibility boundaries continue to restrict access to representation details, external capabilities, and trusted implementation machinery.

This is particularly important for maintaining resource and bridge guarantees: raw handles, pointers, and foreign capabilities should remain hidden behind their intended implementation authority.

Related open item: [`OPEN-MODULE-003`](appendices/open-items.md#open-module-003--implementation-authority-beyond-modules).

<a id="migrated-src-arch-rep-resources-001"></a>
### Resources

This subsection is a non-normative summary of [Callables, Effects, and Errors](07-callables-effects-and-errors.md). Resources belong to the language family rather than to either dialect.

The same globally registered resource identities and compositions may therefore be referenced from both semantic and representation code.

A representation implementation may establish a fundamental external effect such as:

```text
BEYOND<network>
```

and that effect propagates normally through bridge and semantic call graphs.

Low-level libraries may also define composed resources using the same resource system as semantic libraries.

Resource refinement therefore does not reset or change meaning when crossing between dialects.

<a id="migrated-src-arch-rep-testing-001"></a>
### Testing and compile-time evaluation

This subsection is a non-normative summary of the owning testing and evaluation rules. The native testing system applies equally to both dialects.

Representation implementations, bridges, and semantic interfaces may all have directly associated tests and test suites. Dependency-aware testing should understand relationships across dialect boundaries so that changes in representation implementations can invalidate both their own tests and relevant semantic-interface tests.

Automatic compile-time evaluation also follows the same rule in both dialects:

> A `MAPPING` computation with compile-time-known inputs may be evaluated at compile time when the compiler considers doing so profitable within its compile-time resource budgets.

Representation code can therefore use ordinary `MAPPING` computation for layout calculations, constant tables, bit manipulation, and similar tasks without requiring a separate compile-time programming language.

<a id="migrated-src-arch-bridge-001"></a>
### Semantic/representation bridge

The two dialects interact only through an explicit compiler-understood bridge contract.

The bridge is conceptually neither purely semantic nor purely representational. It has a representation-facing contract and a semantic-facing contract, and the compiler owns the transition between them.

Under [DEC-BRIDGE-010](../design/decisions/bridged-object-identity-and-receivers.md), a bridge declaration and its explicitly linked implementation describe one type or callable across the dialect border. A function with an implementation is one function; a type with an implementation is one type. Their linked declaration/body forms do not introduce a second callable, counterpart type identity, or wrapper object. Every bridge declaration in the selected package's module closure requires exactly one representation implementation for the compilation target, whether or not the declaration is used.

Each callable bridge is expressed by paired declarations. An authoritative semantic-facing contract appears in `.skiss` and uses only shared and semantic-dialect types. A representation implementation appears in `.rskiss` and explicitly names the semantic contract it implements. Under DEC-BRIDGE-009, it writes explicit semantic-facing parameters with semantic access privileged only inside that `implements bridge` callable; ordinary representation code and native helper signatures continue to use shared and representation types. The semantic declaration does not name or depend on that implementation. Compilation selects implementations through the existing package roots and transitive module closure; no callable pair is inferred merely from coincident names or signatures. [SPEC-03](03-syntactic-grammar.md#bridge-contracts-and-implementations) defines `bridge` and `implements bridge`. Implementation selection adds no separate configuration syntax. Type pairing extends this explicit implementation direction as described below.

Implementation selection uses the existing package/module structure. The compiler collects explicitly linked `implements bridge` declarations from the selected package's root modules and transitive `use` closure. An implementation module may be included as a package root or ordinary dependency; merely exposing it in the project module table does not include or select it. The semantic API need not depend on its implementation module. Ordinary module bindings and package roots determine which backend participates in the build; no separate bridge-selection table, priority, or fallback mechanism is introduced.

Every included bridge declaration must have exactly one matching implementation, including unused callable declarations, bridged types, and their declared bridge methods. Missing or ambiguous implementations are compile errors independent of call reachability, callable-value references, or whether a bridged type is instantiated. Existing ordinary overload and generic rules identify the contract being implemented; this completeness rule adds no bridge-specific usage analysis. Nested method implementations retain their enclosing type's explicit pairing.

| Package composition | Required behavior |
| --- | --- |
| The package includes an API module and one implementation module, whose declarations explicitly implement that API | Valid selection when every included bridge declaration has exactly one matching implementation. |
| An implementation module is listed in the project module table but is absent from the package's module closure | It is not a candidate; any resulting missing implementation is an error. |
| Two included implementation declarations implement the same bridge contract | Compile error; neither declaration order nor usage selects a winner. |
| An included API declares an unused bridge callable without an implementation | Compile error; unused declarations do not waive completeness. |
| A bridged type or declared bridge method is unimplemented but never instantiated or called | Compile error under the same completeness rule. |

Mapping is defined over the complete paired callable boundary rather than by positional component conversion. The semantic contract and its explicitly selected ordinary native callable may have different numbers and shapes of inputs and results. The `implements bridge` parameter list states the semantic-facing contract, while explicit mapping supplies the native components. Their correspondence must be explicit and may jointly establish value mapping, guarantees, ownership, lifetime, cleanup, failures, and resource effects. A semantic aggregate such as `Vector3` may map its fields directly to multiple native scalar parameters without a counterpart representation aggregate, provided the declared domains and precision permit those scalar representations. DEC-BRIDGE-002 owns this N:M rule. Names, positions, aggregate shape, and physical representation never infer a correspondence. The representation implementation supplies this correspondence through ordinary function code and explicit conversions under DEC-BRIDGE-011. Semantic-facing parameters are explicitly declared and usable only in the privileged bridge mapping context; semantic-only values cannot be forwarded directly into other calls or escape into ordinary representation code. Declared semantic results may be explicitly constructed and published within the same bridge-local privilege; ordinary scope, evaluation order, failure propagation, and cleanup apply, while the compiler verifies the complete boundary contract. Every logical mapping must be statically proven total from its declared source type and guarantees to its destination. The bridge performs no implicit value-dependent validation and introduces no implicit `BadConversion`; validation occurs before crossing and appears through explicit ordinary error alternatives. Operational materialization may still produce only errors declared by the semantic contract. Ordinary callable rules and full dialect-difference conversion coverage are settled under DEC-BRIDGE-012.

The explicitly checked registered text-conversion exception is defined in [Semantic values in the representation dialect](#semantic-values-in-the-representation-dialect) under DEC-PROTOCOL-003. General proof-only conversion statements in this chapter must be read with that text-specific extension.

The bridge may establish:

1. **Value mapping** — how a representation-level value corresponds to a semantic value.
2. **Semantic guarantees** — domains, validity, encoding, typestate, or other guarantees that must be established before the value enters semantic code.
3. **Ownership and lifetime transfer** — how representation-level resource authority becomes semantic ownership and vice versa.
4. **Cleanup behavior** — how destruction or release of semantic resources maps to representation-level cleanup.
5. **Failure mapping** — how representation-specific error encodings become ordinary language errors.
6. **Resource effects** — which global resource effects are established by the underlying external operation.

#### Matching bridge declarations to implementations

Resolve the explicit implementation target using [ordinary scope, visibility and overload rules](04-names-modules-and-programs.md#scope-lookup-and-overloads). In another module, the implementation must directly use the API module and have access to the target. Package inclusion alone grants no visibility. Resolve type names in each declaration's own scope and compare the resulting identities. Bridge-local permission to mention semantic types does not bypass visibility.

Check the explicitly repeated semantic-facing signature against the visible bridge declarations of the named entity. Match the callable kind and resource contract, receiver, ordered parameters, results, errors and applicable ownership, access, domain and guarantee requirements. Each corresponding parameter and generic binding must have exactly the same name as in the semantic declaration. Renaming a binding is a compile error even if every use is updated consistently. This check applies to the paired declarations only. A native helper's signature plays no part in selection. An implementation must identify exactly one declaration. Apply the package completeness checks above to each declaration separately.

| Case | Expected result |
| --- | --- |
| The semantic declaration uses `negate(value: bool)`. | Accept `api::negate(value: bool)` with the same contract. Reject `api::negate(x: bool)`. |
| A generic declaration binds `T` and uses it for the input and result. | Reject an implementation that replaces `T` with `U` throughout, even with identical constraints. |
| The API declares public `isZero(v: Vector3) -> bool`. The implementation names `api::isZero` and uses `api::Vector3` for the same public type. | Accept when the remaining contract agrees. An unrelated local `Vector3` fails even if its fields match. |
| The backend can reach the API only through another module's import, or the target is internal to a different module. | Reject the reference. Qualification cannot grant access. |
| Two public bridge overloads of `check` take `bool` and `int` respectively. The implementation repeats the `bool` signature. | It implements only the `bool` overload. The `int` overload still needs its own implementation, even if unused. |
| A generic contract uses the same type parameter for two inputs and the result. | Preserve that equality and its constraints throughout the implementation. A body declared only for `bool` cannot implement the whole generic contract. |
| A nested `isOpen` implementation appears inside `implements bridge struct api::File`. | Resolve it against the exposed methods of that owner. A free function of the same name cannot satisfy it. Call the method as `file.isOpen()` and a separately declared function as `api::isOpen(file)`. |

At call sites, apply [ordinary generic inference](09-generics-operations-and-units.md#generic-inference) to the semantic declarations. An inconsistent binding fails. Multiple viable overloads remain ambiguous. The linked implementation contributes no extra overload or specialization preference.

#### Ordinary bridge implementation bodies

An `implements bridge` callable supplies an ordinary function or method body under [DEC-BRIDGE-011](../design/decisions/ordinary-bridge-function-bodies.md). It reuses the ordinary statement/expression grammar, lexical scopes and declaration order, and execution, return, error-propagation, and cleanup rules from chapters 3, 4, 6, and 7. Every existing body construct is available wherever the declared callable kind and applicable type/access/ownership contracts permit it. No separate bridge-body whitelist, mapping-clause language, or dependency-scheduling semantics applies. A separate representation helper is optional.

Explicit semantic-facing parameters are typed values within this bridge-local scope. Existing expressions follow their ordinary type rules; the parameters are not confined to a symbolic-endpoint expression model. The separately established dialect, forwarding, and escape constraints still apply.

Ordinary control flow may handle native status and sum-result alternatives and establish explicit representation-side refinement facts before a conversion. The compiler must still prove each actual logical conversion total and every published result compliant with the semantic contract. Type/dialect availability, bridge-local semantic-value escape and forwarding restrictions, explicit conversion requirements, and declared failure/effect boundaries remain required checks. Ordinary body constructs do not inject implicit validation or additional errors.

#### Cross-dialect conversion coverage and shared types

Under [DEC-BRIDGE-012](../design/decisions/dialect-difference-conversion-coverage.md), cross-dialect `to` must cover every documented semantic/representation type difference in both directions. Coverage is not an optional subset of the first-compiler baseline. Each use still requires the established source facts to satisfy the target's value, range, precision, encoding, validity, domain, and authority contract. Logical crossing conversions add no implicit runtime validation or undeclared error; operational materialization retains its declared ordinary failure contract.

[DEC-PROTOCOL-003](../design/decisions/registered-text-encoding-conversions.md) subsequently defines explicitly checked registered text conversions with ordinary declared error results. This text-specific extension does not change the proof-only policy for numeric and other logical mappings or permit implicit bridge validation.

| Case | Required handling |
| --- | --- |
| Semantic numeric values and representation-specific numeric forms | Explicit cross-dialect conversion using their corresponding value meanings, source facts, and existing conversion/materialization rules. All documented numeric forms require support; the accepted rounding policy is unchanged. |
| Semantic `str` and explicit encoded representation storage | Translation with the encoding, validity, and framing contract made explicit. All documented encoding/storage cases require support; raw bytes acquire no automatic text interpretation. |
| A type available unchanged in both dialects | Ordinary compatibility and use, with no explicit translation required solely because the callable crosses dialects. This includes shared bool/error/none and any other genuinely shared type. |
| Aggregate construction or transformation | Ordinary construction, field/element access, iteration, mutation, and functions. Apply `to` to differing constituents where needed; there is no special aggregate mapper or implicit recursive/nominal conversion. |
| One opaque bridged type with its selected representation implementation | Ordinary construction and ownership transfer of that same identity, with its accepted lifecycle and boundary validity checks. No conversion to a second counterpart type is needed. |

Shared-type use still checks ordinary domains, guarantees, access, ownership, and lifetimes. Distinct nominal types are not interchangeable merely because their fields or spellings match. Sealed foreign carriers retain their separate C ABI conversion context; this table does not grant ordinary bridge code direct access to that environment.

The bridge-only permissions concern crossing needs: semantic-facing signatures and local values inside representation implementations, cross-dialect translation, and construction/publication of semantic results. Normal declarations, visibility, qualification, overload/generic rules, typing, callable kinds, execution, and cleanup are reused. No independent bridge body, generic-matching system, or ordinary programming semantics is introduced. See the [registered text cases](#registered-text-conversion-cases) and [aggregate cases](#shared-values-and-aggregate-components) alongside the numeric cases below.

##### Integer crossings

Explicit `to` between [semantic integers](05-types-and-static-semantics.md#integers) and each of `i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32` and `u64` preserves the exact mathematical value. Check the established source domain at the conversion site, including any valid refinements. Every possible source value must fit the destination range and satisfy any additional destination constraints. A missing proof is a compile error. The conversion cannot truncate, wrap, clamp, reinterpret bits or introduce a recoverable error.

- **Downward.** For each [portable integer range](#type-system-distinction), accept a semantic `int` domain spanning exactly that range. Reject a domain extending even one integer below the minimum or above the maximum unless refinement excludes the out-of-range values. Unrestricted `int` alone proves no finite width sufficient.
- **Upward.** Every value of all eight widths fits unrestricted `int`, including the maximum `u64` value. No signed intermediate may limit this conversion. A constrained result requires proof that the converted value satisfies its domain. Resource exhaustion while representing a semantic integer follows the ordinary `crash` rule.

| Established source facts | Conversion and result |
| --- | --- |
| `offset: int d[-128, 127]` | Accept `offset to i8` at both endpoints. Reject it for `d[-129, 127]` or `d[-128, 128]` without further refinement. |
| `count: int d[0, 255]` | Accept `count to u8` including both endpoints. Reject it for `d[0, 256]` without further refinement. |
| `delta: int d[-1, 100]` | Accept `delta to i8`. Reject `delta to u8` because −1 is possible. On a branch proving `delta in d[0, 100]`, the unsigned conversion succeeds. |
| `raw: u32` with declared semantic success result `int d[0, 100]` | `raw to int` is exact, but returning it without a domain proof is invalid. If the representation body tests `raw in d[0, 100]`, it may return `raw to int` on that branch and a declared error otherwise. The test accepts 100 and excludes 101. |

##### Real and floating-point crossings

For `f16`, `f32` and `f64`, check the range and precision of every possible input at the conversion site. Both directions use nearest rounding with ties away from zero at the destination precision. Rounding applies only after the compiler proves the conversion admissible.

- **Downward.** For every possible `real<P>` source value, prove that it fits the target's finite range and that rounding to the target format satisfies its domain. Rounding that stored value back to P decimal significant digits must recover the original semantic value. This round trip is a proof obligation, with no runtime check. An unrestricted `real<P>` has an arbitrary decimal exponent, so precision alone cannot prove a finite range. A nonzero value that would round to zero fails the round trip.
- **Upward.** A [semantic real](05-types-and-static-semantics.md#reals) admits only finite values. Exclude NaN and both infinities before crossing. Both native zeros become the single semantic zero. Treat every other finite input, including a subnormal, as its exact stored binary value. Round it directly to P decimal significant digits, even when P exceeds the format's guaranteed decimal precision. This establishes the rounded value without asserting the accuracy of the computation that produced the input. Prove that the rounded result satisfies the destination domain. An unproved mapping is a compile error.

For example, given an established exact native value of 1.25, materialization at `real<2>` yields 1.3. The negative tie −1.25 yields −1.3. A positive result constrained to `d[0, 1.25]` cannot accept the rounded 1.3, even though the input lies in that interval.

Representation code may validate inputs before conversion and return a declared error on the rejected path. The numeric conversion introduces no implicit `BadConversion`. Recoverable failures while constructing an enclosing result must follow its declared error contract. Resource exhaustion while representing a valid semantic real follows the ordinary `crash` rule.

| Established input | Expected crossing |
| --- | --- |
| A `real<3>` known to equal 0.100 | Accept conversion to each of `f16`, `f32` and `f64`. Each binary approximation rounds back to 0.100 at three significant digits. |
| A `real<4>` known to equal 2049 | Reject conversion to `f16`. The value lies halfway between 2048 and 2050. Ties away from zero would select 2050, which fails to recover 2049 at four significant digits. |
| The `f32` nearest to 0.1 | Its exact stored value is 13421773/134217728. Conversion to `real<12>` yields 0.100000001490. |

#### Bridge-local semantic parameters and component bindings

Under [DEC-BRIDGE-009](../design/decisions/bridge-local-semantic-parameters.md), each representation `implements bridge` callable explicitly writes the semantic-facing parameters it implements, including their types and applicable qualifiers. Its parameter contract must agree with the linked semantic declaration; obtaining the parameters only from that declaration is not a valid source form. Parameter and generic names must match the [semantic declaration](#matching-bridge-declarations-to-implementations) exactly.

It also explicitly repeats the declared semantic result contract, with ordinary no-result syntax when the contract has no result. The bridge-local privilege permits construction of its declared semantic aggregate result through existing construction syntax, using explicit component conversions. The result may be published across that bridge to semantic code. This does not grant ordinary representation code access to semantic values or allow semantic-only results to be passed into another helper call or stored in ordinary representation storage outside the bridge. Every field and the whole result must satisfy the declared initialization, domain, precision, ownership, lifetime, and error contracts.

For example, for a declared semantic `Vector3` whose fields are `real<4>`, and a native success contract establishing all required component guarantees:

```text
implements bridge MAPPING api::makeVector() -> api::Vector3 {
    rx: f32, ry: f32, rz: f32 = nativeComponents()
    return api::Vector3 {
        x = rx to real<4>
        y = ry to real<4>
        z = rz to real<4>
    }
}
```

This requires no representation `Vector3`. It permits ordinary semantic aggregate construction in the bridge context, not construction or exposure of an opaque bridge object's hidden backing. Opaque objects retain the representation-side construction and handoff requirements below. Type names follow the [declaration matching rules](#matching-bridge-declarations-to-implementations).

Semantic-only parameters and their permitted field projections are available only within that callable's privileged mapping context. They cannot be forwarded directly to other callables or escape into ordinary representation code. A local binding does not remove a semantic value's dialect restriction. Shared types retain their ordinary common-language behavior.

The mapping may explicitly convert field projections directly in a native invocation or use typed bindings for converted components before invoking the native callable. Both forms reuse existing syntax, and the native callable receives representation values.

The [real and floating-point crossing rules](#real-and-floating-point-crossings) apply to each converted component. Native arithmetic and foreign C conversions retain their own contracts.

For example, assuming the declared scalar domains and precision permit the mapping:

```text
implements bridge MAPPING api::isZero(v: api::Vector3) -> bool {
    return isZeroNative(v.x to f32, v.y to f32, v.z to f32)
}
```

An equivalent named-binding form is:

```text
implements bridge MAPPING api::isZero(v: api::Vector3) -> bool {
    x: f32 = v.x to f32
    y: f32 = v.y to f32
    z: f32 = v.z to f32
    return isZeroNative(x, y, z)
}
```

The separately declared ordinary representation `isZeroNative` takes three `f32` values and returns shared `bool`. No representation `Vector3` is required. Calling it with semantic-only `v.x`, `v.y`, or `v.z` without the required mapping is a compile error, as is forwarding the whole semantic `v` to another callable. Declaring a semantic-only parameter on an ordinary representation helper outside `implements bridge` is invalid.

Inside a representation `implements bridge struct File` implementation, `this` is already that File. Its representation-defined fields and methods use ordinary receiver access under the existing visibility, const/mut, ownership, lifetime, and effect rules. It does not need `this to File`, a counterpart receiver object, or an automatic receiver conversion. The prior self-conversion example was based on an incorrect interpretation and is withdrawn under DEC-BRIDGE-010. Actual cross-type mappings such as semantic real components to `f32` still require explicit conversion; ordinary semantic aggregates still need no counterpart representation structs.

Under [DEC-BRIDGE-011](../design/decisions/ordinary-bridge-function-bodies.md), the bridge body is an ordinary function or method implementation. Every ordinary statement and expression form is available wherever its callable kind and type/access/ownership contracts permit it, including branches, loops, mutation, and error handling. Ordinary scope, declaration order, evaluation order, return, and cleanup rules apply; there is no special mapping-body whitelist or dependency-scheduling model. Bridge-local semantic-value privileges, explicit conversions, and direct-forwarding/escape restrictions remain required. The paired declaration must mirror the semantic result contract.

##### Shared values and aggregate components

Consider a semantic `Vector3` with public fields `x`, `y` and `z`, each of type `real<4> d[1, 9]`. A representation `MAPPING` helper `rotateNative` takes three `f32` values and a shared `bool`. It returns the three inputs unchanged when the flag is false and in second, third, first order when true. Its contract establishes that permutation without arithmetic.

```text
-- Semantic declaration
public bridge MAPPING rotate(v: Vector3, enabled: bool) -> Vector3

-- Representation implementation
implements bridge MAPPING api::rotate(v: api::Vector3, enabled: bool) -> api::Vector3 {
    rx: f32, ry: f32, rz: f32 = rotateNative(v.x to f32, v.y to f32, v.z to f32, enabled)
    return api::Vector3 {
        x = rx to real<4>
        y = ry to real<4>
        z = rz to real<4>
    }
}
```

The `bool` passes unchanged. The three explicit conversions can equivalently use the named bindings above. Each component in this domain survives the [four-digit round trip](#real-and-floating-point-crossings). The helper preserves those facts by permutation, so each returned component rounds back into its declared domain. For input (1.125, 2.250, 3.375) with `enabled` true, the caller receives (2.250, 3.375, 1.125). All three fields are initialized before publication.

Reject the following variants:

- Passing `v.x` directly to the helper, even through a local alias. The semantic field requires explicit conversion.
- Returning a separately declared representation struct with the same field names and layout as `api::Vector3`. Matching shape supplies neither nominal identity nor implicit component conversion.
- Substituting a helper whose only guarantee is three unrestricted `f32` results. Before publication the bridge must establish finiteness and the rounded field domains for every component. A single unproved field invalidates the return.

For example:

```text
representation:
    HANDLE
        ↓ bridge
semantic:
    unique File
```

does not expose the OS `HANDLE` to semantic code.

Instead, the bridge establishes a semantic `File` resource whose backing representation remains hidden.

Ownership may transfer across the bridge without representation identity crossing with it.

Related registry entries: [`OPEN-BRIDGE-001`](appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment), [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer).

<a id="migrated-src-arch-no-upward-representation-001"></a>
### Representation does not cross upward automatically

Crossing from representation code into semantic code establishes semantic identity and discards representation guarantees that are not part of the semantic contract.

For example:

```text
representation:
    u32
        ↓
semantic:
    int d[0, 1000]
```

does not mean that the semantic integer permanently remains physically represented as a `u32`.

The compiler may retain that representation when profitable, but it is free to choose another representation afterward.

Likewise, crossing downward:

```text
semantic:
    int d[0, 1000]
        ↓
representation:
    u32
```

means that the compiler materializes the exact representation required by the low-level contract.

The bridge is therefore asymmetric:

> Semantic-to-representation crossing materializes required representation.

> Representation-to-semantic crossing establishes semantic guarantees and releases unnecessary representation commitments.

<a id="migrated-src-arch-bridge-guarantee-001"></a>
### Guarantee establishment at the bridge

A representation-level value does not gain semantic guarantees merely because the bridge assigns it a semantic type.

For example, converting:

```text
u32
```

into:

```text
int d[0, 100]
```

requires the `d[0, 100]` guarantee to be established.

If the external source may produce values outside that domain, the bridge must check, prove, or otherwise handle the invalid case through the ordinary error system.

The bridge mapping itself accepts only the proved case. Its declared representation endpoint must already carry every guarantee required by the semantic endpoint, so the compiler can prove the logical mapping total. If a representation operation can produce a value outside those guarantees, representation code validates it first and returns either a refined success value or an explicit ordinary error alternative. The bridge neither performs an implicit runtime check nor adds `BadConversion`. The downward direction follows the same rule: semantic endpoint guarantees must prove representability before materialization begins.

Already-established guarantees retain their normal provenance. A bridge may rely on a guarantee whose chain includes a project-authorized `by axiom`, but cannot silently create the guarantee or use an axiom to establish structural validity forbidden by SPEC-09.

This follows the general language rule:

> Guarantees must be established before they may be relied upon.

Related registry entries: [`OPEN-BRIDGE-001`](appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment). Any trusted bridge assertion follows the project-gated axiom policy in SPEC-09.

<a id="migrated-src-arch-bridge-ownership-001"></a>
### Ownership across the bridge

Ownership and lifetime semantics are shared across both dialects and may transfer through a bridge.

A representation-level external resource may therefore establish:

```text
unique File
```

on the semantic side.

The semantic program owns the `File`, not its physical OS handle.

Operations such as:

```text
move
share
release
```

continue to operate on the semantic resource authority, while the compiler and bridge implementation determine how that authority is physically represented.

Low-level representation details remain encapsulated.

Complex owner-dependent storage is accessed through specific semantic bridge operations. Representation implementations keep mapping, internal views, foreign borrowing, invalidation, and associated cleanup within their implementation. Such operations return semantic results whose contracts are established without requiring callers to manage representation-specific lifetime relationships.

An object may be handed from representation to semantic code only when its complete ownership, lifetime, validity, and cleanup contract transfers and satisfies ordinary semantic rules. It cannot escape with a dependency on temporary access. A nominal wrapper or retained owner share alone is insufficient to prove storage stability or prevent invalidation. This adds no general semantic memory-view type or borrowed-result lifetime syntax. The [publication](#construction-and-publication-of-an-opaque-object) and [handoff cases](#temporary-access-and-owned-result-cases) illustrate the required checks. See [DEC-BRIDGE-005](../design/decisions/semantic-operations-and-owned-handoffs.md).

Internal representation optimizations must preserve the semantic contract and ordinary ownership, access, lifetime, failure, and concurrency rules. Foreign-backed operations remain transitively `BEYOND`; that effect classification does not weaken those requirements.

#### Opaque bridged types and cleanup

Semantic source declares opaque `bridge struct File`; representation source supplies `implements bridge struct File`, explicitly implementing that semantic type contract. Ordinary module identity, qualification, and generic rules apply. Package-closure selection and completeness checks follow the bridge rules above. See the [paired struct productions](03-syntactic-grammar.md#bridge-contracts-and-implementations). The semantic bridge type adds no semantic fields or newly defined semantic methods. Additional application state and behavior belong in an ordinary semantic struct containing the bridged value. Representation-defined methods are exposed through signature-only semantic `bridge` member declarations; corresponding `implements bridge` methods are nested inside the representation bridge type. A nested representation declaration uses the local member name, such as `isOpen`, because the enclosing `implements bridge struct api::File` already identifies its semantic owner. This follows DEC-BRIDGE-008 and adds no semantic method bodies. Exposed methods follow the same [signature matching rules](#matching-bridge-declarations-to-implementations) as free functions. Representation-only types are not exposed to semantic source.

Exposed methods retain method invocation; separately declared bridge functions retain function invocation. These are distinct forms under [SPEC-05](05-types-and-static-semantics.md#migrated-src-arch-structs-001) and [DEC-CALLABLE-001](../design/decisions/method-and-function-call-forms.md). Bridge exposure does not turn a function into a method through call-site sugar.

Construction occurs on the representation side under ordinary initialization rules. Representation implementations of bridged objects conform to exactly one of two compiler-owned lifecycle interfaces: a noncopyable contract requiring inherited `uncopyable` and `cleanup`, or a copyable contract requiring `copy` and `cleanup`. These contracts need no registered implementation instances and do not grant ordinary user interfaces compiler hooks. The lifecycle requirement applies to `implements bridge struct` only, not callable bridge declarations. Both use preliminary `compiler interface` wording, also selected for `ForeignMemoryHandle`. The current names are `Bridge` for the noncopyable contract and `CopyableBridge` for the copyable contract; these names may be revised later. Neither lifecycle interface, both interfaces (including inherited conformance), or CopyableBridge combined with explicit or inherited uncopyable is a compile error.

The required representation `cleanup` method returns no result and may be explicitly empty when no extra cleanup work is needed. The same cleanup contract runs for partial and complete objects on final authority loss or ordinary automatic cleanup, including failed construction. It runs before field destruction, with all currently initialized fields still alive. The body may use ordinary initialization checks; every field access still requires that field to be proven initialized. Its role is to clean external resources, references, or other representation-specific obligations, supplementing ordinary destruction. It does not replace or assume responsibility for compiler cleanup of normal fields. After the hook completes, the compiler cleans only the remaining initialized fields under existing deterministic rules and then reclaims backing storage when permitted. Incomplete construction therefore cleans successfully initialized components in reverse initialization order. No separate partial-object hook or cleanup mode is introduced. Non-final shared release does not destroy the object; moving transfers the cleanup obligation. The cleanup receiver is `mut this: Self`: temporary mutable access bounded by the hook invocation, with teardown authority retained by the compiler. The hook cannot move, share, return, or retain persistent authority over the receiver. This does not alter ForeignMemoryHandle's consuming cleanup contract. Bridge lifecycle cleanup is compiler-only. Explicit source calls and extraction as a callable value for indirect invocation are compile errors. Ordinary release still triggers compiler teardown; independently declared early-close operations retain their ordinary contracts. Cleanup crashes follow the existing SPEC-06 unwinding rules, including continued cleanup and primary/secondary diagnostics. Automatic cleanup follows ordinary effect propagation and has no recoverable error; required cleanup failure is `crash`. The required copy method returns a fresh, independently owned, semantically equivalent result of the same bridged type. Allocation failure follows the selected allocator mode under SPEC-08; distinct foreign resource-duplication effects or failures remain ordinary operations. The copy hook explicitly declares `Self | error<Allocation>` in every allocator context and uses ordinary error propagation. The hook is compiler-only through ordinary `copy` syntax; explicit hook calls and callable-value extraction are compile errors. The `copy` operation exposes or excludes allocation failure according to the selected allocator's existing contract and established proofs. The copy receiver is `this: Self`, providing temporary const access to the initialized source without ownership transfer. Both lifecycle interfaces declare bare `BEYOND` methods. Every compiler invocation retains that universal effect; a concrete body or stronger implementation contract never narrows it. These effects propagate through copy, implicit cleanup, containing aggregates, and the ordinary call graph. Reachable hook invocation is incompatible with MAPPING or WITHIN and conservatively overlaps every external resource. Merely naming or temporarily observing a bridged type does not invoke a hook. The compiler checks declared contracts without inferring promises about unseen foreign code. See [DEC-BRIDGE-007](../design/decisions/bridge-lifecycle-interfaces.md) and the remaining questions in [PROP-BRIDGE-001](../design/proposals/bridge-type-lifecycle.md).

##### Bridge lifecycle interface signatures

The accepted compiler-owned declarations are:

```text
compiler interface Bridge {
    uncopyable
    BEYOND cleanup(mut this: Self)
}

compiler interface CopyableBridge {
    BEYOND copy(this: Self) -> Self | error<Allocation>
    BEYOND cleanup(mut this: Self)
}
```

The compiler alone invokes these lifecycle methods. `copy value` invokes the copy hook when the type requires it; final-authority teardown invokes cleanup. Explicit calls to either hook and callable-value extraction are invalid. Every hook invocation uses the universal `BEYOND` interface contract, including an empty implementation. Ordinary conformance may provide a stronger implementation contract, but compiler invocation never narrows to its concrete effects.

##### Bridge lifecycle conformance cases

For each `implements bridge struct`, collect the distinct compiler-owned lifecycle interfaces reached by [nominal conformance and interface inheritance](05-types-and-static-semantics.md#interface-semantics). Exactly one must apply. Check its required methods against the signatures above and check the type's explicit and inherited `uncopyable` requirements. Matching method names alone cannot establish conformance.

Each case assumes an otherwise valid declaration. Supplied hooks satisfy their contracts unless the case says otherwise.

| Representation declaration | Expected lifecycle check |
| --- | --- |
| `File` implements `Bridge` and supplies `cleanup`. | Accept. `File` inherits `uncopyable` from `Bridge`. |
| `Buffer` implements an interface inheriting `CopyableBridge` and supplies `copy` and `cleanup`. | Accept. Inherited conformance supplies the copy policy. |
| `Token` supplies both methods but implements neither lifecycle interface. | Compile error. No lifecycle contract applies. |
| `Stream` implements two interfaces, one inheriting `Bridge` and the other inheriting `CopyableBridge`. | Compile error. Both lifecycle contracts apply. |
| `Snapshot` implements `CopyableBridge` and declares `uncopyable` or inherits it from another interface. | Compile error in either case. The ownership requirement conflicts with copying. |
| `Marker` implements `Bridge` and needs no extra cleanup. | Accept an explicit empty `cleanup` body. Omitting the method is a compile error. |
| `Image` implements `CopyableBridge` and supplies only `cleanup`. | Compile error. The required `copy` method is missing. |
| A standalone bridge callable returns `Buffer`. | Skip the lifecycle check for the callable. Check `Buffer` at its representation declaration. |

##### Construction and publication of an opaque object

Publication occurs when a bridge returns an established object to semantic code. On every path returning the object, the implementation must prove [initialization](08-ownership-lifetimes-and-state.md#initialization-semantics) of all required fields and satisfy the declared result's validity, ownership, lifetime and cleanup requirements. A path returning a declared error publishes no object. Any partial object left behind follows the cleanup rules above.

Consider a bridge operation whose success result is `unique File`.

1. The semantic `bridge struct File` declares only the signature `bridge BEYOND isOpen(this: File) -> bool`. Its selected `implements bridge struct api::File` implements `Bridge`, supplies cleanup and defines two required hidden fields, an owned handle and an `open` flag.
2. The representation implementation acquires and initializes the handle, then initializes `open` to `true`. With the result guarantees established and no dependency on temporary access, it transfers the complete object to the caller. The caller now owns the `File` and its eventual cleanup obligation. The implementation retains no authority over the moved value.
3. The caller binds the result as `file` and calls `file.isOpen()`. The nested `implements bridge BEYOND isOpen` method reads `this.open` and returns `true`. Its temporary const receiver denotes the same object. No copy or receiver conversion occurs. The caller retains ownership and cannot access `file.open` directly.

If a branch skips initialization of `open` and still reaches the success return, the return is a compile error. Initializing the handle alone cannot establish a complete `File`, even when cleanup can safely release that handle.

##### Copying an initialized bridged object

Let `source` be an initialized `Buffer` conforming to `CopyableBridge`. Assume this copy allocates storage. For `copy source`, the compiler invokes `BEYOND copy(this: Self) -> Self | error<Allocation>` with temporary const access to `source`. The hook signature stays fixed. [Allocator fallibility](08-ownership-lifetimes-and-state.md#allocator-fallibility) determines which outcomes the caller must handle.

| Allocation contract | Caller behavior |
| --- | --- |
| Fallible, with no proof of success | Handle `error<Allocation>` locally or propagate it. In a callable declaring that error, `duplicate = try (copy source)` binds the new buffer on success and propagates the error on failure. |
| Infallible, or allocation proven to succeed | `duplicate = copy source` yields the new buffer directly. No recoverable allocation error reaches the caller. |

On success, `duplicate` has unique authority over a fresh, semantically equivalent buffer. Changing its contents or releasing it leaves `source` unchanged. On allocation failure, no duplicate is published. In both cases the hook's temporary access ends and the source retains its initialization, contents and ownership.

The following are compile errors:

- Calling the lifecycle hook explicitly or extracting it as a callable value, even inside its implementation.
- Executing a reachable `copy source` in a `MAPPING` or `WITHIN` body. The hook retains universal `BEYOND` effects even when allocation cannot fail or the concrete implementation has narrower effects.
- Applying `copy` to the `File` above. Its `Bridge` conformance requires `uncopyable`.

##### Partial and complete teardown

The `File` above initializes its handle first and its `open` flag second. Assume the hook closes the external resource associated with an initialized handle and leaves the fields in place. The compiler retains teardown authority throughout `BEYOND cleanup(mut this: Self)`. The hook receives temporary mutable access and must prove each field initialized before reading it.

| Event | Expected behavior |
| --- | --- |
| Construction returns a declared error after initializing only the handle. | Before the caller observes the error, the compiler invokes cleanup. The hook can close the resource after checking the handle's initialization. Reading the value of `open` on this path is invalid. The compiler then destroys only the handle field. |
| The owner moves the complete file. | The destination assumes the cleanup obligation. No hook runs for the move or for the vacated source at scope exit. |
| One shared owner releases the file while another remains. | The resource stays open. Neither the hook nor field destruction runs. |
| The last owner releases the complete file. | The compiler invokes the same hook once with both fields alive, then destroys `open` followed by the handle. Backing storage can be reclaimed when the allocator permits. |

If required resource closure fails, the hook crashes. Under [completion and cleanup order](06-expressions-and-execution.md#completion-and-cleanup-order), this crash is primary unless a crash is already unwinding. In that case the earlier crash stays primary and the hook's crash is secondary. Unwinding continues through remaining live fields and values before reporting the crash.

Calling the lifecycle hook directly or extracting it as a callable value is a compile error in either dialect. A reachable hook invocation, including implicit teardown on an error path, has universal `BEYOND` effects and makes a `MAPPING` or `WITHIN` body invalid.

Related registry entries: [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer).

<a id="migrated-src-arch-bridge-temporary-001"></a>
### Temporary downward access

When representation-level access is derived temporarily from a semantic value, it may not outlive the semantic authority from which it was derived.

For example, a temporary pointer materialized from a semantic value cannot be retained by an external API beyond the allowed bridge lifetime.

Longer-lived external memory retention requires either unique ownership transfer of its backing storage into a concrete `ForeignMemoryHandle` or a representation-owned copy held by that handle. Retained shared borrowing is unavailable. Ordinary ownership flow declares the relationship: the compiler verifies transfer into the returned handle on every successful path, while actual foreign retention remains trusted. No retention-specific source syntax or external metadata is added. The handle keeps storage stable while C retains access. Successful provider adoption is the trusted assertion that foreign ownership and access have ended and transfers exclusive storage ownership into a `MemoryRegion`; returning success too early is non-conforming. No universal readiness method or protocol state is required. Ending final handle authority instead performs automatic handle cleanup.

#### Temporary access and owned result cases

1. **Inspect mapped storage.** For this example, assume `File` also declares a `BEYOND` method that tests whether its contents start with a fixed marker. The caller owns the file and the method receives temporary const access to the file. Its implementation establishes a mapping, keeps it valid and prevents invalidation while a [header-declared C function](#operations-on-foreign-owned-storage) checks the foreign-owned bytes. The function retains no access after the call. The implementation establishes an independent `bool`, releases the mapping and returns the result. [Temporary receiver access](06-expressions-and-execution.md#temporary-lifetimes) ends at its last semantic use. The caller retains the file and can release it without invalidating the answer.
2. **Reject an escaping view.** Returning a wrapper containing temporary access to those bytes is a compile error. Keeping a share of the file cannot extend that access or prevent the mapping from being invalidated.
3. **Transfer an owned file.** The [successful construction path](#construction-and-publication-of-an-opaque-object) transfers the initialized `unique File` and its cleanup obligation to the caller. The file remains valid after the bridge returns. Final authority loss triggers compiler-managed teardown.

For an outbound C operation that retains storage, check every successful return of the concrete `ForeignMemoryHandle` on the representation side:

| Backing supplied to C | Required ownership after return |
| --- | --- |
| Original storage transferred by its unique owner | The handle owns the backing. The former owner cannot use the moved value. |
| Independent representation-owned copy made from temporary input | The handle owns the copy that C received. Temporary input access ends at its last use and the caller retains the original. |
| Temporary pointer or shared borrow alone | Reject. Neither supplies the handle with the required backing ownership. |

In both valid cases the handle keeps the supplied storage stable for the entire retention period. Unless ownership transfers through successful adoption, final handle authority loss invokes handle cleanup. A handle owning a different copy cannot justify C retaining a pointer to the original.

Related registry entries: [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer). Temporary boundaries follow SPEC-06.

<a id="migrated-src-arch-bridge-failure-001"></a>
### Failure semantics

Errors and error handling remain common between dialects.

Representation-level APIs may use raw failure encodings such as numeric return codes, sentinel values, foreign error structures, or platform-specific mechanisms, but these may be mapped into ordinary:

```text
error<...>
T | error<...>
try
crash
```

semantics.

There is no separate low-level error model unless a representation contract genuinely requires one.

Logical bridge mappings are total and add no implicit failure. Runtime work needed to materialize a total mapping, including allocation, resource acquisition, encoding storage, or copying, may fail only through an error alternative explicitly declared by the semantic bridge contract. The compiler never augments that contract with an undeclared error. A bridge invocation publishes one complete declared result alternative; partial semantic results do not escape, and ordinary deterministic cleanup applies to intermediate values. External effects already performed by representation code are not rolled back.

#### Publication outcomes and effects

Consider a `BEYOND` bridge operation with result `unique BufferedFile | error<OpenFailed> | error<Allocation>`. Assume a foreign `BEYOND<filesystem>` adapter reports zero with an owned handle on success and a nonzero status with no handle on failure. The implementation uses a fallible allocator for a buffer after acquiring the handle. The `BufferedFile` cleanup hook closes any initialized handle.

| Step | Live state and observable outcome |
| --- | --- |
| Acquire the handle | The adapter may affect the filesystem. Every nonzero status maps to the declared `error<OpenFailed>`. No handle needs closing on that path. Zero initializes the handle field and construction continues. |
| Allocate the buffer | The handle is live. If allocation fails, the partial object's cleanup hook closes the handle before compiler-managed field destruction. Assuming cleanup succeeds, the caller receives only `error<Allocation>`. Any file already created remains on disk. |
| Publish the result | With both fields initialized and all result guarantees established, ownership transfers to the caller. Return cleanup leaves the transferred object intact. Its final owner bears the cleanup obligation. |

Reject an implementation that propagates `error<Allocation>` when its semantic contract omits that alternative. The native status mapping itself introduces no additional error. A cleanup crash follows [ordinary unwinding](06-expressions-and-execution.md#completion-and-cleanup-order) and prevents normal publication.

Apply [declared resource limits](07-callables-effects-and-errors.md#resource-inference-and-declared-limits) to every reachable path. The foreign call requires filesystem access. Even if buffer allocation adds no other external effect, implicit teardown on allocation failure invokes universal `BEYOND` cleanup. A `BEYOND<filesystem>` bound on this bridge would therefore be too narrow.

Related registry entries: [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer).

<a id="migrated-src-arch-bridge-responsibility-001"></a>
### Responsibility boundary

The semantic dialect is responsible for expressing program meaning while abstracting representation.

The representation dialect is responsible for describing and implementing behavior whose physical representation is part of the required contract.

The bridge is responsible for converting between those worlds while establishing semantic guarantees and preserving ownership, lifetime, failure, and resource information.

Neither dialect should become a superset of the other merely for convenience.

High-level semantic facilities do not need representation-dialect equivalents when they are irrelevant to representation work, and representation-level mechanisms should not be exposed in semantic source simply because they could occasionally be convenient.

The intended architecture is therefore:

```text
                     COMMON LANGUAGE CORE

      callables      domains          ownership
      lifetimes      allocators       initialization
      errors         resources        refinement
      aggregates     interfaces       generics
      modules        visibility       concurrency
      tests          units            operations/laws
      CTFE           callable values
                         │
              ┌──────────┴──────────┐
              │                     │
      SEMANTIC DIALECT      REPRESENTATION DIALECT

          int             i8/i16/i32/i64, u8/u16/u32/u64
          real<P>                 f16/f32/f64
          str                  explicit encodings
                              raw memory
                              pointers/addresses
                              layout/alignment
                              ABI
                              volatile (deferred)
                              atomics (deferred)
                              foreign primitives
              │                     │
              └──────── BRIDGE ─────┘
```

The dialect distinction is therefore narrow but fundamental:

> **The shared language describes values, guarantees, state, ownership, computation, and resources. The dialect determines whether physical representation remains a compiler concern or may itself become part of the source-level contract.**

---

Related registry entries: [`OPEN-BRIDGE-001`](appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment), [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer).

## Migration state

All authoritative source-map rows owned by this chapter are reconciled.
