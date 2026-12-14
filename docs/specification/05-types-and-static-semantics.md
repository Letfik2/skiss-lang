# Types and Static Semantics

> Status: Implementable<br>
> Authority: Normative<br>
> Applies to: Common, Semantic dialect, Representation dialect<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — Phase 5 review<br>
> Open items: `OPEN-STATE-001`, `OPEN-STRING-001`, `OPEN-ENUM-001`, `OPEN-REPRESENTATION-007`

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

Within a composite domain, intersection binds more tightly than union. In `d{[0, 5] | [10, 20] & [15, 25]}`, intersect the last two intervals first. The resulting domain is `d{[0, 5] | [15, 20]}`.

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

Interfaces declare behavior, not storage. Interface fields are not part of the initial language; associated types or values remain a separate deferred extension.

An interface may declare `uncopyable` as an ownership requirement. Every type incorporating that interface is uncopyable by conformance and does not repeat the declaration. This is a semantic requirement rather than inherited storage.

An interface method may explicitly permit an unsupported implementation by appending `allows unsupported` to its signature:

```text
MAPPING resize(...) -> ResizeOutcome | error<Allocation> allows unsupported
```

An implementing method must still be present and must choose exactly one of two forms: a normal method body, or a body whose sole content is `unsupported`:

```text
MAPPING resize(...) -> ResizeOutcome | error<Allocation> {
    unsupported
}
```

Combining `unsupported` with declarations, statements, expressions, or other code in the same body is a compile error. A method that has not been granted this permission by its interface cannot use the unsupported body.

---

<a id="migrated-src-syn-tuple-001"></a>
### Temporary-tuple syntax

Temporary multi-result transport allows a callable to return several values without declaring an explicit struct:
```
MAPPING sumDiff(a: int, b: int) -> int, int {
    return a + b, a - b
}

sum: int, difference: int = sumDiff(a, b)
```
Comma-separated forms are allowed only in callable result signatures, `return` value lists, direct forwarding returns, and matching multi-binding or multi-assignment targets. They are not general expressions or types. Arguments, nested tuples, arrays of tuples, named tuple declarations, tuple storage, and other ambiguous or persistent uses are invalid; an explicit struct is required instead.

A destination list may mix new typed bindings, existing assignable targets, and the discard target `_` in any positions. `_` receives no binding or storage and may occur repeatedly. Destination arity must exactly match result arity.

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

#### Type identity and compatibility

Named structs, enums, variants, and other named semantic types have nominal identity. Separate declarations are distinct even when their structures match. Interface satisfaction is likewise established nominally rather than inferred from matching members.

An explicit `implements bridge struct` supplies the implementation of its linked semantic `bridge struct`; these are one bridged type identity, not independently declared counterpart types. [SPEC-11](11-representation-dialect-and-bridge.md#opaque-bridged-types-and-cleanup) owns this bridge relationship.

A source value is assignable to a destination without an explicit conversion only when all applicable rules below hold:

- their nominal type identities and type constructors match;
- array element types are compatible, ranks are equal, and corresponding dimensions are provably equal;
- for anonymous sums, treated as order-independent sets of distinct alternatives, every source alternative is accepted by the destination sum;
- every destination guarantee is implied by established source guarantees, including domain containment, sufficient semantic precision, and required typestate;
- ownership and access requirements are satisfied under chapter 8.

A concrete alternative is assignable to an anonymous sum containing that alternative. A narrower anonymous sum is assignable to a wider anonymous sum; the reverse requires flow refinement proving the active alternative. Compatibility does not invoke user-defined conversion logic. Compiler-understood numeric and unit conversions are governed separately by their conversion rules.

#### Type-checking and inference boundaries

Module bindings, fields, callable parameters, and callable results require explicit declared types. Callable bodies never infer or alter their declared signatures, and later statements never provide type information to earlier declarations.

`:=` remains restricted to right-hand syntax that manifestly exposes one complete type. Otherwise, expected type information propagates only through the immediate containing assignment, argument, return, or nested expression context. It may type contextual literals, filter overload candidates, and determine result-only generic symbols.

Overload and generic inference succeeds only when exactly one valid candidate and one complete instantiation remain after checking the immediate context. The compiler performs no ranking or guessing between otherwise valid candidates.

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
- block-local foreign ABI types and calling-convention metadata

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

A semantic `int` is an exact integer of arbitrary magnitude. Domain information allows the compiler to choose an appropriate physical representation.

```
int d[-255, 255]
int d[0, 200000]
int d[0, 8]
```

These contain radically different amounts of information and need not share a physical representation. The compiler may nevertheless calculate them in convenient machine registers while storing them more compactly. Resource exhaustion while representing or operating on a valid integer is a `crash`, not semantic integer overflow.

<a id="migrated-src-arch-reals-001"></a>
### Reals

Inspired particularly by Ada's precision-oriented numeric types. Conceptually:
```
real<7>
real<15>

real<7> d[0, 1]
real<7> d[-1e30, 1e30]
```
In `real<P>`, `P` is a positive compile-time integer describing required **decimal significant-digit precision**, while the domain describes the permitted value range. Neither determines the physical representation. Concrete source declarations and signatures must specify `P`; bare `real` is only documentation shorthand for the semantic-real type family.

A `real<P>` represents a semantic real value at a declared precision, together with the guarantee that program-visible behavior may rely on that precision but not on finer distinctions that happen to exist in an underlying representation.

Every semantic-real materialization uses round-to-nearest with ties away from zero:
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
x: real<8> d{(, 0) | (0,)}
```
may allow transformations that rely on x being non-zero, while:
```
x: real<8> d[0,)
```
may establish preconditions for transformations involving square roots or absolute values.

Higher precision is a stronger semantic guarantee than lower precision. A value with stronger established precision may satisfy a weaker precision requirement, while weaker precision cannot be silently strengthened:
```
real<8> -> real<3>    -- valid weakening, with rounding
real<3> -> real<8>    -- cannot invent additional precision
```

Comparisons and other observable operations must respect the semantic precision of their operands rather than exposing distinctions available only through hidden internal precision.

The compiler is responsible for choosing sufficient internal precision to guarantee the required semantic result. Machine overflow, underflow, signed zero, or other artifacts of a particular physical representation must not affect semantic `real<P>` behavior merely because that representation was selected.

Semantic reals have one zero, no `NaN`, and no positive or negative infinity value. `-inf` and `inf` exist only as open domain-bound sentinels. A `real<P>` stores finite values with an arbitrary decimal exponent. Semantic overflow and underflow therefore do not exist. Resource exhaustion while representing or operating on a valid value is a `crash`, not a numeric result.

Division or remainder by zero produces the ordinary error `DivideByZero`. Other mathematically undefined numeric operations produce `NumericDomain`. When established operand guarantees prove the operation valid, its result excludes that error alternative; otherwise the applicable error is part of the ordinary result type. Compile-time evaluation preserves the same error value and requires a diagnostic only when the surrounding type or control flow cannot accept or handle it.

Numeric literals begin as exact mathematical values as far as possible:
```
0.1        -- exact decimal one tenth
1 / 3      -- exact mathematical expression until materialized
```
They are rounded only when required to become a particular semantic numerical type.

The standard semantic forms of mathematical functions such as `sqrt`, `sin`, `cos`, `exp`, and `log` are semantic operations rather than ordinary callable-result boundaries. They denote the corresponding mathematical transformations and must calculate with enough internal precision to satisfy the semantic precision required at the next materialization boundary.

`real<P>` does not guarantee the overall mathematical accuracy of an algorithm. It specifies the precision of semantic values and the numerical distinctions the program may rely upon. Algorithmic error, numerical stability, approximation methods, and physical measurement uncertainty are separate concerns.

When IEEE representation and operation semantics themselves are part of the programmer's required contract, that code uses exact representation types such as `f32` and `f64` in the representation dialect rather than exposing those types in semantic source.

Observable evaluation follows [SPEC-06 execution order](06-expressions-and-execution.md#evaluation-order-and-assignment-commit).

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

Related open item: [`OPEN-STRING-001`](appendices/open-items.md#open-string-001--string-access-and-counting-operations).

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

Methods use receiver-based method calls, such as `particle.speed()`. Functions use function calls, with ordinary module qualification where applicable. These forms are not interchangeable: a method cannot be invoked as a function by supplying its receiver as the first ordinary argument, and a function does not become callable through member syntax merely because it accepts that type. This supersedes the earlier ergonomic-syntax description under [DEC-CALLABLE-001](../design/decisions/method-and-function-call-forms.md). The explicitly typed `this` receiver still participates normally in:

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

Temporary tuples are unnamed compiler-managed transport for moving multiple callable results directly into matching destinations. They are not first-class values, cannot be stored or passed as one argument, and cannot be nested. Parentheses do not enable additional tuple forms.

```skiss
MAPPING inspect(value: T) -> int, str, Vec3
```

Arity must match exactly between callable result signature, each return form, and receiving multi-binding or multi-assignment target. `return invocation()` may directly forward matching multi-results without exposing a first-class tuple. Cases requiring other composition or persistence use an explicit nominal struct.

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

Interfaces do not declare instance fields. State required by an implementation belongs to the implementing struct. Associated semantic types or values may later provide compile-time metadata, but are not initial interface storage.

An interface-level `uncopyable` declaration makes every incorporating type uncopyable. The property composes through ordinary conformance and aggregate copyability; each implementation need not redeclare it.

Interfaces can contain:
- callable kinds;
- semantic-operation contracts;
- argument/result domains;
- ownership behavior;
- established semantic guarantees or laws required by the contract;
- method signatures;
- potentially associated semantic types/values later.

An explicitly permitted `{ unsupported }` implementation is a compile-time capability declaration, not a runtime result value and not an omitted method. The interface or compiler-owned protocol using that capability must define what happens when the operation is unavailable; permission alone does not invent fallback behavior for an ordinary interface call.

#### Compiler-owned lifecycle interfaces

The compiler-owned `ForeignMemoryHandle` interface uses preliminary `compiler interface` declaration wording and carries an explicitly specified compiler interaction: final authority loss invokes its consuming cleanup method. Ordinary user-declared interfaces do not acquire such behavior from method names or nominal conformance alone. The interface contract and compiler jointly define the interaction; it requires no registered implementation instance. SPEC-11 owns that foreign handle contract.

The accepted bridge direction adds two compiler-owned lifecycle interfaces for bridged objects: `Bridge` requires inherited `uncopyable` and `cleanup`; `CopyableBridge` requires `copy` and `cleanup`. Exactly one is required, including inherited conformance; neither, both, or CopyableBridge combined with explicit or inherited uncopyable is a compile error. Lifecycle cleanup receives temporary mutable access through `mut this: Self`, with teardown authority retained by the compiler. Both use `compiler interface`. Only compiler/toolchain code may declare these contracts; program code implements them through ordinary nominal conformance. Bridge lifecycle cleanup is compiler-only; explicit calls and extraction as a callable value are compile errors. The copy hook explicitly declares `Self | error<Allocation>` in every allocator context, while the `copy` operation retains existing allocator-governed failure handling. The hook is compiler-only through ordinary `copy` syntax; explicit hook calls and callable-value extraction are compile errors. The copy receiver is `this: Self`, providing temporary const access without ownership transfer. Both compiler-owned lifecycle interfaces declare bare `BEYOND` methods, and every compiler hook invocation retains that universal effect regardless of a narrower concrete implementation. The lifecycle requirement applies only to bridged types, not callable bridge declarations. [SPEC-11](11-representation-dialect-and-bridge.md#opaque-bridged-types-and-cleanup) owns these contracts. See [DEC-BRIDGE-007](../design/decisions/bridge-lifecycle-interfaces.md).

#### Compiler-owned protocols

A `protocol` is an inspectable compiler-owned nominal contract. It is distinct from an ordinary `interface`: user code may declare interfaces, but only the compiler or toolchain may declare protocols. The `protocol` keyword is reserved so tooling can display the same source-shaped contract that implementations are checked against.

```text
protocol Allocator<M> {
    ...
}

struct Arena<M> <- Allocator<M> {
    ...
}
```

A protocol may define method signatures, permitted `unsupported` implementations, compiler-recognized properties, authority or state transitions, registration metadata, and protocol-specific static checks. These additions can grant compiler-controlled behavior that an ordinary user-declared interface cannot create.

Protocol conformance includes normal nominal and type checking plus every mechanically enforceable obligation named by that protocol. The compiler does not thereby prove arbitrary implementation algorithms correct. For example, it can enforce `MemoryRegion` authority transitions and reject unverified concurrent use while still treating the provider or allocator implementation as responsible for the behavior promised by its method bodies.

Protocol implementations must be registered before protocol operations are used. A registration has the general form:

```text
register name: ProtocolType = implementation-expression
```

The declared type after `:` must be the protocol being registered, never merely the concrete implementation type. The initializer must produce an implementation of that protocol. This keeps the selected compiler contract explicit and remains unambiguous when one concrete type implements more than one protocol.

The compiler-owned registry owns and pins the implementation instance for the registration lifetime. A registration name is statically resolved and exposes the protocol contract rather than becoming an ordinary movable runtime value. Top-level registrations are permanent. If a top-level registration initializer produces a recoverable error, package initialization converts it to `crash`, cleans previously initialized top-level state, and starts no entry; no postfix `?!` is required. A local registration handles initializer errors normally and ends at its lexical scope only after every dependent value, capability, and joined task has completed cleanup. Declaration order does not govern top-level visibility; the compiler establishes a valid initialization dependency order and rejects cycles. Individual protocols define their permitted operations, additional registration clauses, anonymous scoped forms, and any stronger lifetime or failure rules.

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
    task(i in d[0,N)) update(data[i])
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
MAPPING parse(source: str) ->
    AST | error<InvalidSyntax, UnexpectedEnd>
```
This remains a total `MAPPING` function: an error is a valid declared result.

If rich application-specific information is needed, create ordinary structured data containing an error:
```
struct ParseFailure {
    cause: error
    position: int
}
```

---

<a id="migrated-src-arch-none-001"></a>
### Absence - `none`

`none` is both a fundamental singleton type and the spelling of its sole value. Optional values require no separate type mechanism; they are ordinary sum types containing the `none` type, such as `T | none`. `x = none` constructs its ordinary initialized singleton value when the destination permits it. Uninitialized storage remains distinct and contains no semantic value at all. `none` is not an error and receives no special treatment from error propagation such as `try`.

---

## Migration state

All authoritative source-map rows owned by this chapter are reconciled.
