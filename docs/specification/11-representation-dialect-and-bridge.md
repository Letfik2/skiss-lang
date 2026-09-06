# Representation Dialect and Bridge

> Status: Draft<br>
> Authority: Normative<br>
> Applies to: Common, Semantic dialect, Representation dialect, Bridge, Toolchain<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — phase 4 reconciliation complete; see source map<br>
> Open items: `OPEN-SCOPE-001`, `OPEN-ENTRY-001`, `OPEN-GUARANTEE-002`, `OPEN-REPRESENTATION-001`, `OPEN-REPRESENTATION-002`, `OPEN-REPRESENTATION-003`, `OPEN-REPRESENTATION-004`, `OPEN-REPRESENTATION-005`, `OPEN-REPRESENTATION-006`, `OPEN-REPRESENTATION-007`, `OPEN-REPRESENTATION-008`, `OPEN-BRIDGE-001`, `OPEN-BRIDGE-002`, `OPEN-OWNERSHIP-004`, `OPEN-ALLOCATOR-001`, `OPEN-MODULE-001`, `OPEN-MODULE-003`, `OPEN-EXEC-002`, `OPEN-DIALECT-001`

Phase 4 reconciled and normalized all authoritative material assigned to this chapter. Open items remain unavailable or unresolved until later phases.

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

The two dialects share the same compiler, tooling, module/package ecosystem, build system, and output artifacts. They are separate source dialects rather than unrelated languages. They require distinguishable source files, but exact file types and selection rules remain open.

The central distinction is:

> In the semantic dialect, physical representation is primarily controlled by the compiler. In the representation dialect, representation may itself be part of the programmer's contract.

The split exists to prevent representation concerns from leaking casually into semantic code. The semantic dialect deliberately abstracts concepts such as physical width, pointers, addresses, ABI layout, alignment, and calling convention. Allowing those concepts to be intermixed freely with semantic programming would weaken the guarantees and optimization freedom gained from that abstraction.

The representation dialect exists only where such information is genuinely required: foreign interfaces, operating-system APIs, hardware and GPU interaction, DLL/shared-library boundaries, exact serialization formats, runtime implementation, low-level concurrency primitives, and similar integration work.

Representation-level code should be kept as narrow as practical. Once physical representation ceases to be part of the problem, implementation should return to the semantic dialect.

Related open items: [`OPEN-DIALECT-001`](appendices/open-items.md#open-dialect-001--dialect-file-selection), [`OPEN-REPRESENTATION-001`](appendices/open-items.md#open-representation-001--raw-bytes-and-explicit-encodings), [`OPEN-REPRESENTATION-002`](appendices/open-items.md#open-representation-002--raw-pointers-and-addresses), [`OPEN-REPRESENTATION-003`](appendices/open-items.md#open-representation-003--alignment-layout-and-packing), [`OPEN-REPRESENTATION-004`](appendices/open-items.md#open-representation-004--abi-and-calling-conventions), [`OPEN-REPRESENTATION-005`](appendices/open-items.md#open-representation-005--low-level-concurrency-primitives).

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

Exact representation values therefore belong to the representation dialect. If exact physical representation is semantically relevant to a piece of code, that code belongs on the representation side of the language boundary.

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

Related open items: [`OPEN-REPRESENTATION-001`](appendices/open-items.md#open-representation-001--raw-bytes-and-explicit-encodings), [`OPEN-REPRESENTATION-002`](appendices/open-items.md#open-representation-002--raw-pointers-and-addresses), [`OPEN-REPRESENTATION-003`](appendices/open-items.md#open-representation-003--alignment-layout-and-packing), [`OPEN-REPRESENTATION-004`](appendices/open-items.md#open-representation-004--abi-and-calling-conventions), [`OPEN-REPRESENTATION-007`](appendices/open-items.md#open-representation-007--additional-numeric-widths), [`OPEN-REPRESENTATION-008`](appendices/open-items.md#open-representation-008--volatile-access).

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

The same principle applies generally: representation-level code deals with the representation that is actually required, while the semantic dialect deals with the semantic value established from it.

Related open items: [`OPEN-BRIDGE-001`](appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment).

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

Related open items: [`OPEN-REPRESENTATION-001`](appendices/open-items.md#open-representation-001--raw-bytes-and-explicit-encodings), [`OPEN-REPRESENTATION-002`](appendices/open-items.md#open-representation-002--raw-pointers-and-addresses), [`OPEN-REPRESENTATION-003`](appendices/open-items.md#open-representation-003--alignment-layout-and-packing), [`OPEN-OWNERSHIP-004`](appendices/open-items.md#open-ownership-004--binding-value-authority-and-storage-relationship).

<a id="migrated-src-arch-rep-allocators-001"></a>
### Allocators

Allocator semantics remain shared between the dialects.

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

The low-level dialect therefore receives the primitives needed to implement allocator behavior, while the semantic allocator contract itself remains shared.

Related open items: [`OPEN-ALLOCATOR-001`](appendices/open-items.md#open-allocator-001--allocator-construction-contract), [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer).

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

Related open items: [`OPEN-MODULE-001`](appendices/open-items.md#open-module-001--name-lookup-and-use-resolution), [`OPEN-MODULE-003`](appendices/open-items.md#open-module-003--implementation-authority-beyond-modules).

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

The bridge may establish:

1. **Value mapping** — how a representation-level value corresponds to a semantic value.
2. **Semantic guarantees** — domains, validity, encoding, typestate, or other guarantees that must be established before the value enters semantic code.
3. **Ownership and lifetime transfer** — how representation-level resource authority becomes semantic ownership and vice versa.
4. **Cleanup behavior** — how destruction or release of semantic resources maps to representation-level cleanup.
5. **Failure mapping** — how representation-specific error encodings become ordinary language errors.
6. **Resource effects** — which global resource effects are established by the underlying external operation.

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

Related open items: [`OPEN-BRIDGE-001`](appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment), [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer).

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

This follows the general language rule:

> Guarantees must be established before they may be relied upon.

Related open items: [`OPEN-BRIDGE-001`](appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment), [`OPEN-GUARANTEE-002`](appendices/open-items.md#open-guarantee-002--trusted-axiom-policy).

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

Related open items: [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer).

<a id="migrated-src-arch-bridge-temporary-001"></a>
### Temporary downward access

When representation-level access is derived temporarily from a semantic value, it may not outlive the semantic authority from which it was derived.

For example, a temporary pointer materialized from a semantic value cannot be retained by an external API beyond the allowed bridge lifetime unless an explicit stronger relationship is established.

Longer-lived external retention therefore requires an explicit mechanism such as ownership transfer, representation-owned copying, or another compiler-understood lifetime arrangement.

Related open items: [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer), [`OPEN-EXEC-002`](appendices/open-items.md#open-exec-002--temporary-lifetime).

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

Related open items: [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer).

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

Related open items: [`OPEN-BRIDGE-001`](appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment), [`OPEN-BRIDGE-002`](appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer).

## Migration state

All authoritative source-map rows owned by this chapter are reconciled. Chapter remains **Draft** until later implementation blockers close.
