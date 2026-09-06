# Types and Static Semantics

> Status: Draft<br>
> Authority: Normative<br>
> Applies to: Common, Semantic dialect, Representation dialect<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — phase 4 reconciliation complete; see source map<br>
> Open items: `OPEN-SCOPE-001`, `OPEN-TYPE-001`, `OPEN-TYPE-002`, `OPEN-CONVERSION-001`, `OPEN-GENERIC-001`, `OPEN-OWNERSHIP-003`, `OPEN-STATE-001`, `OPEN-EXEC-001`, `OPEN-LEX-002`, `OPEN-LEX-005`, `OPEN-NUMERIC-001`, `OPEN-STRING-001`, `OPEN-ENUM-001`, `OPEN-REPRESENTATION-007`

Phase 4 reconciled and normalized all authoritative material assigned to this chapter. Open items remain unavailable or unresolved until later phases.

## Purpose

Define language type families, semantic guarantees, aggregate types, compatibility, checking, and inference boundaries.

## Scope

This chapter defines type-level meaning and validity. Execution, ownership transitions, generic algorithms, and physical representation remain in their owning chapters.

## Dependencies and owning references

- [Lexical Structure](02-lexical-structure.md) owns literal tokens and identifiers.
- [Syntactic Grammar](03-syntactic-grammar.md) owns type syntax.
- [Ownership, Lifetimes, and State](08-ownership-lifetimes-and-state.md) owns flow-sensitive state and invalidation.
- [Generics, Operations, and Units](09-generics-operations-and-units.md) owns generic binding and guarantee mechanisms.
- [Representation Dialect and Bridge](11-representation-dialect-and-bridge.md) owns physical type families and cross-dialect mappings.

## Reconciled specification

Rules below reconcile established syntax and semantics from current authoritative sources. Source anchors preserve traceability through the [source map](appendices/source-map.md). Unless labeled otherwise, rule statements are normative; examples are illustrative, and implementation freedom permits only behavior-preserving choices.

<a id="migrated-src-syn-domains-001"></a>
### Domain syntax and bounds

Domains describe compiler-understood sets of valid numeric values. Simple numeric domains use mathematical interval notation:

```text
d[0, 1]
d(0, 1]
d[0, 1)
d(0, 1)
```

A small domain algebra composes interval domains without introducing a general predicate language:

```text
d[lo, hi)                     -- simple interval
d[value]                      -- singleton
d{domain_expr | domain_expr}  -- union / composite domain
d{domain_expr & domain_expr}  -- intersection
```

Examples:

```text
d[0, 1)                   -- greater than or equal to 0, less than 1
d(0,)                     -- positive
d[0,)                     -- non-negative
d{(, 0) | (0,)}           -- non-zero
d{[lo, 0) | (0, hi]}      -- between lo and hi, excluding 0
```

Empty interval endpoints are the idiomatic shorthand for negative or positive unboundedness. Explicit `-inf` / `inf` bounds may also be written where useful, but infinity is a bound sentinel rather than a semantic numeric value. An infinite endpoint is therefore always open:

```text
d(-inf, 0)
d[0, inf)
```

A singleton may be written as `d[a, a]`, with `d[a]` as the preferred shorthand.

Semantic `real` values never equal `-inf` or `inf`. See the [bounds-only infinity decision](../design/decisions/bounds-only-infinity.md).

---

<a id="migrated-src-syn-variables-001"></a>
### Variables

General type association uses `:`:

```text
[visibility] [ownership] [access] [rebindability] name: BaseType<parameters> d[domain] u[unit] | Alternative
```

Examples:

```text
private shared mut final x: real<4> d[0,) u[m]
private length: real<4> d(0,) u[m] | error<BadValue, NoValue>
shared mut current_file: File s<lifecycle: Open, access: Write> | none
energy: real<6>[M, N] d[0,) u[J]
reading: real<5> d(0,) u[K] | none | error<SensorFailure, OutOfRange>
convert: MAPPING(real<8> d[0,) u[m]) -> real<6> d[0, 1e6) u[cm] | error<OutOfRange>
```

<a id="migrated-src-syn-struct-001"></a>
### Struct and typestate syntax

Example:
```
struct File {
    private final path: Path

    states {
        lifecycle: =Closed | Open
        access: =Read | Write
    }

	public BEYOND<filesystem> open(mut this: <lifecycle: Closed>) -> <lifecycle: Open> {
		...
	}
}
```

Typestates are declared in a `states { ... }` scope. `=` marks the explicit default state and `|` separates alternatives.

The general type qualifier for requiring or establishing typestate is `s<...>`:

```text
file: File s<lifecycle: Open, access: Write>

MAPPING read(file: File s<lifecycle: Open, access: Read>) -> Data
MAPPING create(...) -> File s<lifecycle: Closed>
```

Receiver declarations use the contextual shorthand `<...>` because the enclosing receiver type is already known:

```text
mut this: <lifecycle: Closed>
```

A receiver result such as `-> <lifecycle: Open>` establishes the receiver post-state.

Generally:
```
struct Name {
    parameter: Type

	states {
		state_name: =Option | Option | Option
	}

	[visibility] KIND<optional-kind-parameters> name(arguments) -> results
}
```

Promoted struct fields using `<-`
```
struct Entity {
    <- public final transform: Transform
    private final id: EntityId
    private shared mut cache: Cache
}
```
This would allow a call of `entity.position` instead of `entity.transform.position`.

Struct literals are constructed as:
```
point: Point = Point {
    x = 10
    y = 20
}

Particle {
    position = Point {
        x = 10
        y = 20
    }
    velocity = zero_velocity
    mass = 4.2
}
```

Structs can also include opt-outs of semantic properties, currently `uncopyable` and `unconstructable`:
```
struct File {
    unconstructable
    uncopyable

    private final path: Path

    states {
        lifecycle: =Closed | Open
    }
}
```

---

<a id="migrated-src-syn-interface-001"></a>
### Interface syntax

Example:
```
interface Shape {
    MAPPING area(this: Self) -> real
}

struct Circle <- Shape {
    public MAPPING area(this: Circle) -> real {
        ...
    }
}
```

Generally no visibility in interface. `Self` only in interface to mean "type of implementer". `A <- B` to mean "A incorporates B".

Interface names are capitalized.

---

<a id="migrated-src-syn-tuple-001"></a>
### Temporary-tuple syntax

Tuples allowed as temporary internal structs for transferring values:
```
MAPPING sumDiff(a: int, b: int) -> int, int {
    return a + b, a - b
}

sum: int, diff: int = sumDiff(a, b)
```
Only `,` separated, no other syntax. No naming tuple values or types.

---

<a id="migrated-src-syn-sum-001"></a>
### Sum and variant syntax

Anonymous sums use `|` directly at a use site:

```text
Response | error<Timeout>
Circle | Rectangle
```

Named closed sums use the nominal `variant` declaration:

```text
variant Shape = Circle | Rectangle | Triangle
```

A named `variant` is not an alias. Its permitted runtime alternatives are exactly the concrete types listed in the declaration, repeated alternatives are invalid, and exhaustiveness can be checked from that closed set. Construction does not require a wrapper:

```text
shape: Shape = Circle {
    radius = 2
}
```

Refinement identifies the active alternative:

```text
if shape is Circle {
    ...
}
```

Nested named variants remain nominal alternatives rather than automatically flattening into the enclosing variant.

Repeated alternatives are invalid in anonymous sums too. `T | T` requires a diagnostic rather than normalization to `T`; see the [repeated-sum decision](../design/decisions/repeated-sum-alternatives.md).

---

<a id="migrated-src-syn-array-001"></a>
### Array syntax

Multidimensional, `,` separated in `[]`.
```
T[N]
T[M, N]
T[X, Y, Z]

array[i]
matrix[i, j]
volume[x, y, z]
```

Literals:
```
-- 1D
[1, 2, 3, 4]

-- 2D
[
    1, 2, 3;
    4, 5, 6
]

-- 3D
cube: int[2, 2, 2] = [
    1, 2;
    3, 4
	|
    5, 6;
    7, 8
]
cube: int[2, 2, 2] = [1, 2; 3, 4 | 5, 6; 7, 8]
```

```
,     dimension 1
;     dimension 2
|     dimension 3
||    dimension 4
|||   dimension 5...
```

---

<a id="migrated-src-syn-enum-001"></a>
### Enum syntax

General:
```
enum Direction {
    North
    East
    South
    West
}

direction: Direction = Direction.North

if direction is North {
    ...
}

switch direction {
    case North {
        ...
    }
    case East {
        ...
    }
    otherwise {
        ...
    }
}
```

---

<a id="migrated-src-arch-types-001"></a>
### Types

The common type system carries semantic information such as:
- what kind of value it is;
- what values are valid for it;
- what ownership/access/lifetime relationships apply;
- what structural information is known;
- for callables and semantic operations, what behavior and guarantees are established;
- what state the compiler currently knows the value/storage to be in.

The two source dialects differ primarily in whether physical representation may itself be part of the source-level type contract.

In the semantic dialect, the philosophy is **semantic types first**. Types describe what the programmer means and what the compiler may rely upon, while the compiler chooses physical representation during lowering. Semantic representation and storage representation need not be identical.

For aggregates in semantic code, the compiler can likewise choose layout and packing when doing so preserves the required semantics.

Semantic code therefore uses `int d[0, 200000]` and `real<8> d[0, 1]` rather than `u32` and `f64`. Exact representation types are not available in the semantic dialect. If an exact width, floating-point format, address, layout, ABI, or other physical representation is part of the required source-level contract, that code belongs in the representation dialect.

Domains and the rest of the common semantic type machinery apply in both dialects. For example, `real<6> d[0, 1]` and `real<6> d[-1e30, 1e30]` may use very different compiler-chosen representations in semantic code, while a representation type such as `u16 d[0, 1000]` simultaneously establishes an exact representation and a value domain in representation code.

Related open items: [`OPEN-TYPE-001`](appendices/open-items.md#open-type-001--type-identity-and-compatibility-rules), [`OPEN-TYPE-002`](appendices/open-items.md#open-type-002--type-checking-and-inference-boundaries).

<a id="migrated-src-arch-type-families-001"></a>
### Type families

**Shared fundamental semantic values**
- bool
- error
- none

**Semantic-dialect values**
- int
- real<P> *(P -> precision)*
- str

**Representation-dialect values and representation concepts**
- `i8`, `i16`, `i32`, and `i64`
- `u8`, `u16`, `u32`, and `u64`
- `f16`, `f32`, and `f64`
- raw bytes and explicit encodings
- raw pointers and addresses
- explicit alignment/layout/packing
- ABI and calling-convention types

**Shared aggregate types**
- struct
- temporary tuple *unnamed comma-separated temporary aggregate*
- sum
- T[N]
- enum

**Shared behavioral/expression contracts**
- interface
- semantic operations

These numeric widths are portable and required. Additional `iN`, `uN`, and `fN` widths remain unresolved under [`OPEN-REPRESENTATION-007`](appendices/open-items.md#open-representation-007--additional-numeric-widths). Representation dialect and bridge details belong to chapter 11.

<a id="migrated-src-arch-integers-001"></a>
### Integers

Domain information allows the compiler to choose appropriate representation.

```
int d[-255, 255]
int d[0, 200000]
int d[0, 8]
```

These contain radically different amounts of information and need not share a physical representation. The compiler may nevertheless calculate them in convenient machine registers while storing them more compactly.

<a id="migrated-src-arch-reals-001"></a>
### Reals

Inspired particularly by Ada's precision-oriented numeric types. Conceptually:
```
real<7>
real<15>

real<7> d[0, 1]
real<7> d[-1e30, 1e30]
```
In `real<P>`, `P` describes required **semantic precision**, while the domain describes the permitted value range. Neither determines the physical representation.

A `real<P>` represents a semantic real value at a declared precision, together with the guarantee that program-visible behavior may rely on that precision but not on finer distinctions that happen to exist in an underlying representation.

For example, using round-to-nearest with ties away from zero:
```
x: real<3>

x = 1.234
-- x == 1.23

x = 1.235
-- x == 1.24
```

The compiler may internally use greater precision than the semantic type requires, but hidden extra precision must not become observable or change behavior at the declared semantic precision.

Arithmetic expressions follow mathematical real-number semantics rather than being defined as a sequence of machine floating-point operations. Intermediate operations do not inherently round to a physical format. Instead, rounding occurs when an expression crosses a semantic precision boundary, such as assignment to a `real<P>`, storage into a `real<P>` field or array element, conversion to `real<P>`, or an ordinary callable argument or result requiring `real<P>`. Expression-level semantic operations, described later, are not ordinary callable invocation boundaries and do not inherently force intermediate materialization.

This distinction is semantically visible:
```
t: real<3> = a + b
x: real<3> = t + c
```
may differ from:
```
x: real<3> = a + b + c
```
because the first form explicitly establishes `t` as a three-digit semantic value before the second operation.

The compiler may choose any physical representation and evaluation strategy that preserves the required semantic result. This may include IEEE floating point, wider intermediate values, fixed-point or rational techniques, SIMD representations, re-association, fused operations, or other transformations. Algebraic transformations are permitted whenever their mathematical preconditions are established by domains or other semantic guarantees.

For example
```
x: real d{(, 0) | (0,)}
```
may allow transformations that rely on x being non-zero, while:
```
x: real d[0,)
```
may establish preconditions for transformations involving square roots or absolute values.

Higher precision is a stronger semantic guarantee than lower precision. A value with stronger established precision may satisfy a weaker precision requirement, while weaker precision cannot be silently strengthened:
```
real<8> -> real<3>    -- valid weakening, with rounding
real<3> -> real<8>    -- cannot invent additional precision
```

Comparisons and other observable operations must respect the semantic precision of their operands rather than exposing distinctions available only through hidden internal precision.

The compiler is responsible for choosing sufficient internal precision to guarantee the required semantic result. Machine overflow, underflow, signed zero, or other artifacts of a particular physical representation must not affect semantic `real` behavior merely because that representation was selected.

Semantic reals have one zero, no `NaN`, and no positive or negative infinity value. `-inf` and `inf` exist only as open domain-bound sentinels. An indeterminate, invalid, or divergent operation cannot yield `NaN` or infinity; its exact result or ordinary-error behavior remains open.

Overflow and underflow are defined at the semantic `real` level rather than by an underlying machine format. If one candidate representation cannot represent a required value, the compiler must use another valid representation where possible. Exact semantic range and overflow/underflow results remain open under [`OPEN-NUMERIC-001`](appendices/open-items.md#open-numeric-001--semantic-real-range-and-exceptional-results).

Numeric literals begin as exact mathematical values as far as possible:
```
0.1        -- exact decimal one tenth
1 / 3      -- exact mathematical expression until materialized
```
They are rounded only when required to become a particular semantic numerical type.

The standard semantic forms of mathematical functions such as `sqrt`, `sin`, `cos`, `exp`, and `log` are semantic operations rather than ordinary callable-result boundaries. They denote the corresponding mathematical transformations and must calculate with enough internal precision to satisfy the semantic precision required at the next materialization boundary.

`real<P>` does not guarantee the overall mathematical accuracy of an algorithm. It specifies the precision of semantic values and the numerical distinctions the program may rely upon. Algorithmic error, numerical stability, approximation methods, and physical measurement uncertainty are separate concerns.

When IEEE representation and operation semantics themselves are part of the programmer's required contract, that code uses exact representation types such as `f32` and `f64` in the representation dialect rather than exposing those types in semantic source.

Related open items: [`OPEN-EXEC-001`](appendices/open-items.md#open-exec-001--evaluation-order), [`OPEN-CONVERSION-001`](appendices/open-items.md#open-conversion-001--lossy-semantic-numeric-conversion), [`OPEN-NUMERIC-001`](appendices/open-items.md#open-numeric-001--semantic-real-range-and-exceptional-results).

<a id="migrated-src-arch-booleans-001"></a>
### Booleans

Booleans represent standard, two-valued logic, `true` and `false`. How they are represented is up to the compiler.

<a id="migrated-src-arch-strings-001"></a>
### Strings

`str` is a fundamental semantic value type with canonical Unicode semantics. It has value semantics.

Physical representation remains compiler-controlled and may exploit:
- static literal storage;
- small-string optimization;
- unique-buffer reuse;
- allocation elision;
- concatenation fusion;
- other unobservable representation choices.

Plain indexing is unavailable because it would hide ambiguous byte, code-point, and grapheme semantics. The following names are schematic candidates only; the operations remain deferred:
```
getByte(...)
getChar(...)
getGrapheme(...)

byteCount(...)
charCount(...)
graphemeCount(...)
```

None of byte/code-point/grapheme semantics is privileged as the hidden meaning of `s[i]` or `s.length`.

Related open items: [`OPEN-LEX-002`](appendices/open-items.md#open-lex-002--string-escaping-and-literal-grammar), [`OPEN-LEX-005`](appendices/open-items.md#open-lex-005--source-encoding-and-unicode-policy), [`OPEN-STRING-001`](appendices/open-items.md#open-string-001--string-access-and-counting-operations).

<a id="migrated-src-arch-structs-001"></a>
### Struct semantics

Structs are the fundamental named aggregate/data-composition mechanism.

```
struct Particle {
    position: Vec3
    velocity: Vec3
    mass: real<8> d(0,)
}
```

Fields carry full semantic types, including domain and memory properties. Struct validity therefore naturally incorporates field validity. Structs have value semantics; object identity is not introduced because something is a struct. Identity, sharing etc. come from memory types. Named structs and other named semantic types are nominal by default: matching structure does not make separately declared types interchangeable.

Structs can have methods, which are ordinary typed callables associated with the struct. `this` is explicit and has no special semantic privileges.
```
MAPPING speed(this: Particle) -> real

WITHIN accelerate(
    mut this: Particle,
    acceleration: Vec3
)
```

Method-call syntax such as `particle.speed()`, is ergonomic syntax around the explicitly typed `this` parameter. `this` can therefore participate normally in:
- ownership;
- access;
- mutability;
- domains;
- consumption;
- state transitions.

For example: `MAPPING normalized(unique this: Vector) -> Vector` takes ownership of the receiver and may reuse its storage while preserving value semantics.

Struct inheritance is forbidden. Instead, composition is used.
```
struct Transform {
    position: Vector
	rotation: Rotation
}
struct Entity {
    transform: Transform
}
```
Normally, position would be accessed as `entity.transform.position`.
```
struct Entity {
    <- transform: Transform
}
```
Explicitly promoted fields may allow `entity.position` as shorthand, but promotion changes name lookup only, not semantic composition. `Transform` still exists as a distinct semantic sub-value with its own lifetime, ownership, invariants, and methods. Ambiguous promoted names produce compile errors.

Physical flattening is a separate representation decision.

<a id="migrated-src-arch-tuples-001"></a>
### Temporary-tuple semantics

Temporary tuples are unnamed comma-separated temporary aggregates used to transfer multiple values. They have no named declaration form. Parentheses may group a tuple expression but are not part of tuple syntax.

```skiss
int, str, Vec3
```

<a id="migrated-src-arch-interfaces-001"></a>
### Interface semantics

Interfaces are nominal compile-time contracts, not runtime values.

```
interface Shape {
    MAPPING area(this: Self) -> real
}

struct Circle <- Shape {
    ...
}
```

Interface inheritance means contract inheritance only. There is no implicit state inheritance.

Interfaces can contain:
- callable kinds;
- semantic-operation contracts;
- argument/result domains;
- ownership behavior;
- established semantic guarantees or laws required by the contract;
- method signatures;
- potentially associated semantic types/values later.

Generic code retains concrete type information: `MAPPING area(value: ?T <- Shape) -> real`. This avoids losing semantic and optimization information.

There is no runtime-erased dynamic interface concept.

<a id="migrated-src-arch-sums-001"></a>
### Sum semantics

Sum types represent a closed runtime set of concrete value types: `Shape = Circle | Rectangle | Triangle`.

A sum is not an interface.
- Interfaces say: Which contract does a concrete type satisfy?
- Sums say: Which concrete types can this runtime value actually be?

Because interfaces are not runtime value types, sums of interfaces are not currently part of the model.
```
int | str
AST | error
```

The distinct-alternative validity rule is owned by [Sum and variant syntax](#sum-and-variant-syntax); it applies unchanged to these semantics.

Variants in the sum are not named. Flow-sensitive refinement identifies the active member.

<a id="migrated-src-arch-arrays-001"></a>
### Arrays

Arrays are fundamental structural types.
```
T[N]
T[M,N]
T[X,Y,Z]
```

`N`, `M`, etc. are compiler-tracked immutable symbolic values, not ordinary mutable variables. They can themselves participate in domains:
```
M: int d(0,)
N: int d(M,)

data: T[M,N]
```
Allowing e.g.:
```
MAPPING transpose(a: ?T[M,N]) -> T[N,M]
i: int d[0,N)
```
The same domain machinery should underlie both scalar constraints and structural/cardinality reasoning.

An array is temporarily accessed like another value. Persistent partial ownership/sharing and first-class aliases to array subranges are not part of the model.

An individual array element is a distinct semantic value of type `T`, not a partial array. It may therefore be accessed or passed normally using the ordinary temporary-access rules:

```text
update(data[i])
```

This distinction is useful for concurrency as well. Where the domain proves distinct indices, task-domain invocations may temporarily access distinct elements without creating subarray ownership:

```text
concurrent {
    task(i in [0,N)) update(data[i])
}
```

<a id="migrated-src-arch-enums-001"></a>
### Enums

An enum is a nominal finite set of named value *(distinct from sum types)*:
```
enum Direction {
    North
    East
    South
    West
}
```

These are not implicitly integers. The compiler may encode them compactly, but source semantics remain nominal.

Possible metadata operations such as `direction.name()` remain unavailable pending [`OPEN-ENUM-001`](appendices/open-items.md#open-enum-001--enum-metadata-operations). Any later API may use compiler-generated metadata without requiring every runtime enum value to carry its textual name.

When an enum requires an exact ABI/binary representation, that representation contract is defined in the representation dialect rather than attached directly in semantic source.

<a id="migrated-src-arch-errors-001"></a>
### Errors

`error` is a fundamental semantic value type, not an exception hierarchy. Registered errors have semantic identities, e.g. `FileNotFound` or `AccessDenied`, with compiler-known metadata such as code, name, and message.

Actual runtime representation can remain compact.

Error domains can restrict possible errors: `error<FileNotFound, AccessDenied>`. Thus a fallible function can simply return a sum:
```
MAPPING parse(source: str)
    -> AST | error<InvalidSyntax, UnexpectedEnd>
```
This remains a total `MAPPING` function: an error is a valid declared result.

If rich application-specific information is needed, create ordinary structured data containing an error:
```
struct ParseFailure {
    error: error
    position: int
}
```

---

<a id="migrated-src-arch-none-001"></a>
### Absence - `none`

`none` is both a fundamental singleton type and the spelling of its sole value. Optional values require no separate type mechanism; they are ordinary sum types containing the `none` type, such as `T | none`. `x = none` constructs its ordinary initialized singleton value when the destination permits it. Uninitialized storage remains distinct and contains no semantic value at all. `none` is not an error and receives no special treatment from error propagation such as `try`.

---

## Migration state

All authoritative source-map rows owned by this chapter are reconciled. Chapter remains **Draft** until later implementation blockers close.
