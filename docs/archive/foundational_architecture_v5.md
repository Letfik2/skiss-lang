# Foundational Architecture

This document contains the foundational, guiding architecture and architectural goals for the language. All syntax is example only.

---

## North stars

1. Help the compiler help you.
2. Genuinely separate concepts should be simple, powerful, and reusable.
3. Express meaning; lower representation.

### Help the compiler help you

The language should encourage programmers to express useful semantic information explicitly so the compiler can improve correctness, testing, optimization, and understanding.

### Genuinely separate concepts should be simple, powerful, and reusable

Prefer a small number of orthogonal semantic mechanisms that combine broadly, over many specialized constructs solving variations of the same problem.

### Express meaning; lower representation

Semantic source code should primarily specify semantic requirements and guarantees, while physical representation and implementation are left to lowering. When physical representation is itself part of the required contract, that work belongs explicitly in the representation dialect rather than being mixed into ordinary semantic source.

---

## Core principles

1. Semantic guarantees are part of types.
2. Guarantees must be established, and established guarantees may be exploited.
3. Stronger guarantees satisfy weaker requirements.
4. Representation is separate from semantic meaning unless explicitly selected through the representation dialect.
5. State, ownership, and resource dependencies are explicit.
6. The same semantic rules apply uniformly to values.
7. Preserve and reuse semantic information rather than hiding or duplicating it.

### Semantic guarantees are part of types

Types describe established semantic facts about values and computations, including domains, callable behavior, ownership, lifetime, and other meaningful constraints. Value domains constrain what a value may be, while callable kinds constrain what a computation may observe or affect.

### Guarantees must be established, and established guarantees may be exploited

A stronger guarantee cannot be assumed without proof, checking, or explicit assertion; once established, it may be relied upon by the programmer, type system, compiler, and tooling.

### Stronger guarantees satisfy weaker requirements

Narrower domains, stronger callable kinds, stronger ownership guarantees, and similar semantic promises may substitute for weaker requirements where doing so is sound.

### Representation is separate from semantic meaning unless explicitly selected through the representation dialect

Within the semantic dialect, storage location, allocator, physical representation, address, packing, and similar implementation choices are not source-level semantic properties. If exact physical representation is itself part of the required contract, the code belongs in the representation dialect and crosses into semantic code only through the explicit bridge between the dialects.

### State, ownership, and resource dependencies are explicit

Ownership, access, sharing, lifetime, and cleanup are semantic properties where the program owns a value or resource. Owned resources have deterministic lifetime and cleanup. Ambient external resources such as a filesystem, clock, or network are not implied to be owned by the program; instead their dependencies are made explicit through `EXTERNAL` resource refinement. Observable mutation depends upon the authorities and external dependencies that can observe or affect the state.

### The same semantic rules apply uniformly to values

Executable values, aggregates, and other semantic values obey the same domain, ownership, lifetime, and state rules as ordinary data rather than introducing privileged exceptions.

### Preserve and reuse semantic information rather than hiding or duplicating it

When an existing semantic mechanism can express something cleanly, reuse it; avoid wrappers, erasure, and parallel mechanisms that discard information.

---

## Three Foundational Pillars

The language is built around three closely integrated semantic systems. Each makes programmer intent explicit in a form the compiler can understand, verify where possible, and rely upon for optimization, testing, and static reasoning. They are not intended as independent annotation systems, but as dimensions of a common semantic type model.

1. Typed callables
2. First-class value domains
3. Deterministic ownership, memory, and lifetimes

### Typed Callables

Callables have distinct semantic kinds that describe what information and state their execution may depend upon or affect. These kinds are part of the callable's type rather than annotations applied to a generic function type.

The initial kinds are:
- VALUE: A total, deterministic transformation of explicit input values into output values. It has no externally observable effects or ambient dependencies and always produces a valid result for inputs within its declared domains. Internal allocation and mutation are permitted when they cannot be observed outside the computation.
- LOCAL: May observe or modify state explicitly provided to the computation, while remaining independent of ambient or otherwise hidden state. Ownership and access properties of its inputs define what state may be read, mutated, consumed, or retained.
- EXTERNAL: May observe or affect state or resources beyond its explicit inputs. External dependencies should be refinable where useful—for example filesystem, clock, randomness, network, or other global resources—to improve optimization, testing, and understanding.

These are genuinely different callable types. A stronger callable may satisfy a requirement for a weaker one where substitution is sound, but the distinction remains part of its type.

Callable kind answers what state and effects an invocation may depend upon or affect. Additional established properties such as invertibility, monotonicity, or algebraic laws are orthogonal guarantees rather than additional callable kinds. A `VALUE` may therefore carry many guarantees stronger or more specific than the baseline `VALUE` contract without creating a fourth rung in the `VALUE` / `LOCAL` / `EXTERNAL` hierarchy.

The callable system is intended to give the compiler meaningful freedom. In particular, VALUE is deliberately stronger than conventional notions of a pure function: its guarantees permit aggressive elimination, reuse, movement, speculation, constant evaluation, and related optimizations.

Physical storage identity is not part of a semantic-dialect value's meaning. Two semantically identical values may differ in:
- address;
- allocator;
- stack versus heap placement;
- packed representation;
- temporary storage;
- physical object arrangement.
An allocator used to construct a returned value can potentially be regarded as placement context, rather than a hidden semantic input. Exact representation/storage identity is not exposed by semantic-dialect types; when representation itself must become part of the source-level contract, that code belongs in the representation dialect.

### First-Class Value Domains

A value's type may include a compiler-understood domain describing which values it is permitted to contain.

Examples might include:
- percentage: real<6> \[0, 1\]
- distance: real<8> \[>= 0\]
- divisor: real<8> \[!= 0\]
- index: int \[0, N)

Domains are part of the semantic type of a value rather than documentation or detached preconditions. They may apply to variables, parameters, fields, return values, symbolic structural values, and other typed values.

The initial domain system should remain deliberately restricted to relationships the compiler can understand and reason about reliably. This can include simple ranges and exclusions as well as useful symbolic relationships between values. Arbitrary user-defined predicates need not be supported.

A stronger, narrower domain may satisfy a requirement for a weaker, wider domain where sound. Transitioning in the opposite direction—from an unknown or wider domain into a narrower one—requires the guarantee to be established explicitly through static proof, a runtime check, or an explicit programmer assertion. It is a compile-time error to rely on a domain that has not been established.

Once established, domain information is trusted and propagated by the compiler. This enables range analysis, branch and bounds-check elimination, validation of total VALUE functions, better test generation and boundary testing, and clearer expression of programmer intent.

Domains may also provide the constraint machinery for later structural types, such as symbolic array lengths and related dimensions, without requiring a separate general-purpose theorem system.

Domains use standard mathematical open and closed interval notation.

### Deterministic Ownership, Memory, and Lifetimes

Ownership, sharing, mutation, storage lifetime, and resource cleanup are explicit semantic properties of values rather than primarily runtime conventions.

Values are uniquely owned by default, ownership is represented in the type system, sharing is explicit, and resources are cleaned up deterministically when their owning lifetime ends. Static ownership and lifetime reasoning is preferred, while more dynamic mechanisms may be used where static tracking is insufficient.

Memory semantics interact directly with callable semantics rather than being imposed identically on every callable kind.

A VALUE computation may internally allocate, mutate, move, and reuse storage so long as those implementation choices are not observably part of the value's semantics. In particular, uniquely owned input may be consumed and destructively transformed while still presenting a pure value transformation to the caller.

A LOCAL computation may operate directly on caller-visible state when that state is explicitly represented through its inputs and their ownership/access contracts.

An EXTERNAL computation may additionally interact with ambient resources or state, subject to whatever external-resource contracts are declared.

Storage identity and semantic identity are separate in the semantic dialect. The allocator, address, region, or physical storage used for a semantic value does not alter its meaning. When physical storage or representation must itself be contractual, that code is expressed in the representation dialect. This permits different callable kinds to interact differently with allocator contexts while preserving a common underlying ownership and lifetime system across both dialects.

Deterministic lifetime information also gives the compiler strong knowledge about aliasing, object validity, escape, reusable storage, stack or arena promotion, allocation coalescing, and destruction. Together with callable kinds and value domains, this allows implementations to use destructive and low-level optimizations without weakening the higher-level semantic guarantees seen by the programmer.

---

## Types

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

Semantic code therefore uses `int [0, 200000]` and `real<8> [0, 1]` rather than `u32` and `f64`. Exact representation types are not available in the semantic dialect. If an exact width, floating-point format, address, layout, ABI, or other physical representation is part of the required source-level contract, that code belongs in the representation dialect.

Domains and the rest of the common semantic type machinery apply in both dialects. For example, `real<6> [0, 1]` and `real<6> [-1e30, 1e30]` may use very different compiler-chosen representations in semantic code, while a representation type such as `u16 [0,1000]` simultaneously establishes an exact representation and a value domain in representation code.

### Type families

**Shared fundamental semantic values**
- bool
- error
- none

**Semantic-dialect values**
- int
- real<P> *(P -> precision)*
- string

**Representation-dialect values and representation concepts**
- i8/i16/...
- u8/u16/...
- f16/f32/f64/...
- raw bytes and explicit encodings
- raw pointers and addresses
- explicit alignment/layout/packing
- ABI and calling-convention types

**Shared aggregate types**
- struct
- tuple *anonymous struct*
- sum
- T[N]
- enum

**Shared behavioral/expression contracts**
- interface
- semantic operations

The representation dialect and bridge are described in detail in the Low-Level / Representation Layer section.

### Integers

Domain information allows the compiler to choose appropriate representation.

```
int [-255,255]
int [0,200000]
int [0,8]
```

These contain radically different amounts of information and need not share a physical representation. The compiler may nevertheless calculate them in convenient machine registers while storing them more compactly.

### Reals

Inspired particularly by Ada's precision-oriented numeric types. Conceptually:
```
real<7>
real<15>

real<7> [0,1]
real<7> [-1e30,1e30]
```
In `real<P>`, `P` describes required **semantic precision**, while the domain describes the permitted value range. Neither determines the physical representation.

A `real<P>` represents a semantic real value at a declared precision, together with the guarantee that program-visible behavior may rely on that precision but not on finer distinctions that happen to exist in an underlying representation.

For example, using round-to-nearest with ties away from zero:
```
x: real<3>

x = 1.234
// x == 1.23

x = 1.235
// x == 1.24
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
x: real [!=0]
```
may allow transformations that rely on x being non-zero, while:
```
x: real [>=0]
```
may establish preconditions for transformations involving square roots or absolute values.

Higher precision is a stronger semantic guarantee than lower precision. A value with stronger established precision may satisfy a weaker precision requirement, while weaker precision cannot be silently strengthened:
```
real<8> -> real<3>    // valid weakening, with rounding
real<3> -> real<8>    // cannot invent additional precision
```

Comparisons and other observable operations must respect the semantic precision of their operands rather than exposing distinctions available only through hidden internal precision.

The compiler is responsible for choosing sufficient internal precision to guarantee the required semantic result. Machine overflow, underflow, signed zero, or other artifacts of a particular physical representation must not affect semantic `real` behavior merely because that representation was selected.

Semantic reals have one zero and no `NaN` value. `+inf` and `-inf` are valid extended-real values where the corresponding mathematical result is defined. Indeterminate or otherwise invalid real operations, such as `0 / 0`, `inf - inf`, or `sqrt(-1)`, produce ordinary errors rather than `NaN`.

Overflow and underflow are defined at the semantic `real` level rather than by an underlying machine format. If one candidate representation cannot represent a required value, the compiler must use another valid representation where possible. Only exceeding the language's eventual semantic real range constitutes true overflow.

Numeric literals begin as exact mathematical values as far as possible:
```
0.1        // exact decimal one tenth
1 / 3      // exact mathematical expression until materialized
```
They are rounded only when required to become a particular semantic numerical type.

The standard semantic forms of mathematical functions such as `sqrt`, `sin`, `cos`, `exp`, and `log` are semantic operations rather than ordinary callable-result boundaries. They denote the corresponding mathematical transformations and must calculate with enough internal precision to satisfy the semantic precision required at the next materialization boundary.

`real<P>` does not guarantee the overall mathematical accuracy of an algorithm. It specifies the precision of semantic values and the numerical distinctions the program may rely upon. Algorithmic error, numerical stability, approximation methods, and physical measurement uncertainty are separate concerns.

When IEEE representation and operation semantics themselves are part of the programmer's required contract, that code uses exact representation types such as `f32` and `f64` in the representation dialect rather than exposing those types in semantic source.

### Booleans

Booleans represent standard, two-valued logic, `true` and `false`. How they are represented is up to the compiler.

### Strings

`string` is a fundamental semantic value type with canonical Unicode semantics. It has value semantics.

Physical representation remains compiler-controlled and may exploit:
- static literal storage;
- small-string optimization;
- unique-buffer reuse;
- allocation elision;
- concatenation fusion;
- other unobservable representation choices.

Plain indexing is deliberately avoided because it hides ambiguous semantics. Instead there should eventually be explicit operations corresponding to different concepts:
```
get_byte(...)
get_char(...)
get_grapheme(...)

byte_count(...)
char_count(...)
grapheme_count(...)
```

None of byte/code-point/grapheme semantics is privileged as the hidden meaning of `s[i]` or `s.length`.

### Structs

Structs are the fundamental named aggregate/data-composition mechanism.

```
struct Particle {
    position: Vec3
    velocity: Vec3
    mass: real<8> [>0]
}
```

Fields carry full semantic types, including domain and memory properties. Struct validity therefore naturally incorporates field validity. Structs have value semantics; object identity is not introduced because something is a struct. Identity, sharing etc. come from memory types. Named structs and other named semantic types are nominal by default: matching structure does not make separately declared types interchangeable.

Structs can have methods, which are ordinary typed callables associated with the struct. `this` is explicit and has no special semantic privileges.
```
VALUE speed(this: const Particle) -> real

LOCAL accelerate(
    this: mutable Particle,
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

For example: `VALUE normalized(this: unique Vector) -> Vector` takes ownership of the receiver and may reuse its storage while preserving value semantics.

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
    promote transform: Transform
}
```
Explicitly promoted fields may allow `entity.position` as shorthand, but promotion changes name lookup only, not semantic composition. `Transform` still exists as a distinct semantic sub-value with its own lifetime, ownership, invariants, and methods. Ambiguous promoted names produce compile errors.

Physical flattening is a separate representation decision.

### Tuples

Tuples are essentially anonymous structs with positional rather than names fields: `(int, string, vec3)`.

### Interfaces

Interfaces are nominal compile-time contracts, not runtime values.

```
interface Shape {
    VALUE area(this: const Self) -> real
}

struct Circle : Shape {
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

Generic code retains concrete type information: `VALUE area[T: Shape](x: T) -> real`. This avoids losing semantic and optimization information.

There is no runtime-erased dynamic interface concept.

### Sums

Sum types represent a closed runtime set of concrete value types: `Shape = Circle | Rectangle | Triangle`.

A sum is not an interface.
- Interfaces say: Which contract does a concrete type satisfy?
- Sums say: Which concrete types can this runtime value actually be?

Because interfaces are not runtime value types, sums of interfaces are not currently part of the model.
```
int | string
AST | error
```

`T | T` has no meaningful distinction from `T`, and therefore normalizes to `T`.

Variants in the sum are not named. Flow-sensitive refinement identifies the active member.

### Arrays

Arrays are fundamental structural types.
```
T[N]
T[M,N]
T[X,Y,Z]
```

`N`, `M`, etc. are compiler-tracked immutable symbolic values, not ordinary mutable variables. They can themselves participate in domains:
```
M: int [> 0]
N: int [> M]

data: T[M,N]
```
Allowing e.g.:
```
VALUE transpose(a: T[M,N]) -> T[N,M]
i: int [0,N)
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
    task(i in [0,N)): update(data[i])
}
```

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

Helpful operations such as `direction.name()` can use compiler-generated metadata without requiring every runtime enum value to carry its textual name.

When an enum requires an exact ABI/binary representation, that representation contract is defined in the representation dialect rather than attached directly in semantic source.

### Errors

`error` is a fundamental semantic value type, not an exception hierarchy. Registered errors have semantic identities, e.g. `FileNotFound` or `AccessDenied`, with compiler-known metadata such as code, name, and message.

Actual runtime representation can remain compact.

Error domains can restrict possible errors: `error [FileNotFound, AccessDenied]`. Thus a fallible function can simply return a sum:
```
VALUE parse(source: string)
    -> AST | error [InvalidSyntax, UnexpectedEnd]
```
This remains a total `VALUE` function: an error is a valid declared result.

If rich application-specific information is needed, create ordinary structured data containing an error:
```
struct ParseFailure {
    error: error
    position: int
}
```

---

## Generics

Generics parameterize existing semantic concepts rather than introducing a separate compile-time metaprogramming system.

The initial generic system supports:

- generic type parameters;
- generic semantic value parameters;
- interface constraints on generic types;
- domain constraints on generic values;
- relationships between generic values where those relationships are already expressible through the domain system.

Exact syntax remains provisional.

### Generic type parameters

A declaration may introduce one or more generic types:

```text
struct Vector[T] {
    ...
}
```

or:

```text
VALUE first[T, N: int [>0]](
    items: T[N]
) -> T
```

`T` stands for a concrete semantic type. When instantiated, the concrete type retains its full semantic information, including domains, ownership properties, callable contracts, typestate, and other established guarantees.

Generic types are not runtime-erased by default.

### Interface constraints

A generic type may be constrained by one or more interfaces:

```text
VALUE area[T: Shape](value: T) -> real
```

Inside the generic declaration, the compiler may rely only on guarantees established by the declared constraint.

For example:

```text
VALUE larger[T](a: T, b: T) -> T
```

is invalid if comparison has not been established for arbitrary `T`.

Instead:

```text
VALUE larger[T: Ordered](a: T, b: T) -> T
```

is valid if `Ordered` provides the required comparison contract.

Generic declarations are therefore checked against their declared semantic guarantees rather than against the particular types that happen to instantiate them.

This follows the general rule that guarantees must be established before they may be exploited.

### Generic semantic values

Generic parameters are not limited to types.

A declaration may also introduce semantic values:

```text
[N: int]
```

or values constrained by domains:

```text
[N: int [>0]]
```

These parameters may participate in ordinary semantic type relationships:

```text
struct Matrix[
    T: Numeric,
    M: int [>0],
    N: int [>0]
] {
    data: T[M,N]
}
```

Relational constraints may reuse the normal domain system:

```text
[M: int [>0], N: int [>= M]]
```

This avoids introducing a separate "const generic" system. Generic values are ordinary compiler-tracked semantic values used parametrically.

They need not always be compile-time constants. A symbolic value may be known only at runtime while still being tracked consistently by the type system.

For example, a runtime-known array length `N` may still participate in:

```text
VALUE transform[T, U, N](
    input: T[N]
) -> U[N]
```

without requiring a separately generated implementation for every possible value of `N`.

### Generic inference

Generic parameters are inferred from established semantic information at the use site.

For example:

```text
items: int[10]

first(items)
```

allows the compiler to infer:

```text
T = int
N = 10
```

The caller does not repeat those parameters explicitly.

If the available semantic information does not determine one valid generic instantiation, the use is invalid.

Generic arguments are therefore primarily part of declarations rather than ordinary call syntax.

### Generic relationships

Generic parameters may depend on one another where that relationship can be expressed using existing semantic mechanisms.

For example:

```text
VALUE combine[
    T,
    M: int [>0],
    N: int [>= M]
](
    a: T[M],
    b: T[N]
) -> ...
```

The initial system should prefer relationships expressible through:

- interface constraints;
- value types;
- value domains;
- compiler-understood relational constraints.

Arbitrary user-defined compile-time predicates are not initially required.

### Representation and specialization

Generic source semantics do not prescribe a particular lowering strategy.

The compiler may choose to:

- monomorphize a generic declaration for particular types;
- share one implementation between compatible representations;
- specialize selected cases;
- preserve symbolic runtime parameters;
- erase generic information that no longer affects lowering.

A generic instantiation describes semantic relationships, not a requirement to duplicate machine code.

This follows the broader rule: express meaning; lower representation.

### Initial scope

The initial generic system should remain deliberately small.

It includes conceptually:

```text
[T]
[T: Interface]

[N: int]
[N: int [>0]]

[M: int [>0], N: int [>= M]]
```

and combinations of those forms.

This is intended to be sufficient for generic collections, numerical structures, algorithms, structural arrays, and other standard-library abstractions.

More advanced mechanisms such as associated types or values, arbitrary compile-time predicates, specialization hierarchies, variadic parameter packs, reflection-driven generation, or general template metaprogramming are deferred until a concrete need is established.

Associated types in particular may later be useful when one type is always uniquely determined by another generic or interface implementation, but they are not part of the initial model.

---

## Initialization

Initialization is a storage state, not a universal `null` value. `uninitialized` is not another possible value of ever `T`, instead, storage can exist without currently containing a live `T`. Conceptually:
```
storage for T
    ↓ initialize
live T
    ↓ move/destroy
storage for T
```

This unifies initialization and move semantics. Ordinary definite-initialization analysis can usually make this zero-cost:
```
x: int

if condition {
    x = 1
} else {
    x = 2
}

use(x)     // valid
```
but:
```
x: int

if condition {
    x = 1
}

use(x)     // compile error
```

Uninitialized is a distinct separate concept from `none`, which is a valid value signifying absence.

---

## State refinement

When control flow establishes a semantic fact about a value, the compiler uses a stronger version of that value's type within the region where the fact is known to hold. Types represent the strongest semantic facts currently established about a value; control flow may refine those facts, while mutation or escape may invalidate refinements that can no longer be guaranteed.

### Sum refinement

For a sum, explicit checks will narrow to the checked type.

```
shape: Circle | Rectangle | Triangle

if shape is Circle {
    // shape: Circle
}
```

### Domain refinement

If an explicit check for a domain is made, the compiler will narrow the type within that context. If that explicit check can no longer be guaranteed, the type widens back to what was originally declared.

```
x: real

if x in [0,1] {
    // x: real [0,1]

    x = unknown_value()

    // x: real again
}
```

### Initialization refinement

```
x: uninitialized T

x = value

// x: initialized T
```

### Ownership refinement

```
x: unique T

y = move x

// y: unique T
// x: uninitialized
```

### Typestates

Typestates are struct-declared, compiler-tracked semantic states that describe guarantees which may change over the lifetime of a value.

A struct may declare one or more named state dimensions:

```text
struct File {
    states {
        lifecycle {
            default Closed
            Open
        }

        access {
            default Read
            Write
        }
    }
}
```

Each dimension may define a default state established by ordinary construction. Independent dimensions are expected to be orthogonal; where states strongly constrain one another, they should generally form a single state dimension instead.

Methods and other operations may require particular states and establish state transitions:

```text
open(this: mutable File<lifecycle: Closed>)
    -> File<lifecycle: Open>
```

Exact transition syntax remains provisional. The important semantic rule is that the compiler knows which state guarantees are required before an operation and which guarantees hold afterward.

Typestate belongs to the semantic value rather than to an individual access path. Shared aliases therefore observe the same state transition:

```text
a: unique File<Closed>
b = share a

a.open()

// a: shared File<Open>
// b: shared File<Open>
```

Uniqueness is required only when the operation itself requires unique ownership; typestate transitions do not inherently require it.

Typestate uses the ordinary refinement system. Control flow may narrow or widen known states, and any mutation, escape, or effect capable of invalidating an established state guarantee also invalidates or widens that typestate information.

Struct composition preserves the typestates of composed values. Promotion affects name lookup only and does not merge the state namespaces of composed structs. An outer struct may later be allowed to define states that establish guarantees about the states or other compiler-understood properties of its fields.

Typestate representation is compiler-controlled. When the active state is statically known, it may require no runtime representation at all.

---

## Iteration ranges

Iteration ranges are provided by the same syntax as ranges; no separate syntax or type for ranges. This range also becomes a semantic constraint:
```
for i in [0,N) {
	// i: int [0,N)
}
```

Not every domain is iterable. `real [0, 1]` is not inherently a finite range, and therefore not iterable.

---

## Error handling and propagation

Because errors are ordinary values, ordinary refinement handles them:
```
result = parse(text)

if result is error {
    ...
} else {
    // result refined to AST
}
```

Errors cannot silently leak or disappear. Possible errors must be either:
- handled;
- propagated through a compatible declared return type;
- deliberately converted into unrecoverable failure.

A Zig-like `value = try f()` is shorthand for:
```
tmp = f()
if tmp is error
    return tmp
value = tmp
```

`try` adds convenience rather than introducing a second error semantic model.

The compiler checks that every propagated error belongs to the enclosing callable's declared result domain.

---

## Panic and assertions

Recoverable errors and unrecoverable program failure are intentionally separate.

`error`: Expected/runtime-recoverable failure represented as a value.

`panic`: Abort normal execution because an invariant/program assumption has failed. It should surface diagnostic information and, where appropriate, a stack trace.

`assert`: Convenient invariant checking whose failure leads to panic. Conceptually, `assert(condition)` is shorthand for
```
if !condition
    panic(...)
```

A reachable panic is incompatible with `VALUE`, because `VALUE` guarantees normal completion for every valid input.

So this is invalid as a genuine VALUE contract:
```
VALUE divide(a: real, b: real) -> real {
    assert(b != 0)
    ...
}
```
Instead:
```
VALUE divide(a: real, b: real [!=0]) -> real
```
or:
```
VALUE divide(a: real, b: real)
    -> real | error [DivideByZero]
```
preserves the contract.

---

## Ownership, Access, and Allocator Semantics

Memory and resource management are expressed through three related concepts:

1. **Lifetime** — how long the backing storage or resource may remain valid.
2. **Ownership** — how many persistent authorities exist over that value or resource.
3. **Access** — whether a particular authority may modify the semantic value.

These concepts are explicit semantic properties rather than pointer or reference representations. Physical pointers, addresses, reference-count fields, or other representation details are left to lowering where possible.

The language does not require a general source-level pointer/reference distinction such as `T`, `&T`, and `*T`. Ordinary use of a value provides temporary compiler-managed access, while persistent changes to ownership relationships are expressed explicitly.

The memory system can be understood through a small set of semantic concepts (elaborated below):

**Ownership state**

```text
unique      // default
shared
```

**Access state**

```text
const       // default
mutable
```

**Explicit actions**

```text
move
copy
share
release
```

**Compiler-managed behavior**

```text
temporary access
implicit release at scope end
static refinement of shared -> unique where provable
definite initialization tracking
```

**Lifetime**

```text
temporary access
    <= ownership/binding
    <= allocator/storage
```

Allocators bound how long storage may exist; ownership determines which persistent authorities control that state within the bound; access determines what those authorities may do at a particular time.

The system deliberately expresses these semantic relationships directly while leaving pointers, references, relocation strategy, reference counting, physical addresses, and other representation choices to the compiler wherever possible.

### Ownership state

Persistent ownership has two primary states:

- **`unique`** — there is one persistent ownership authority for the semantic state.
- **`shared`** — multiple persistent ownership authorities may refer to the same semantic state.

`unique` is the default.

A unique value may still be temporarily accessed by called functions without becoming shared. Persistent sharing is introduced only through an explicit sharing operation.

For example, conceptually:

```text
a: unique T

inspect(a)     // temporary access; a remains unique

b = share a

// a: shared T
// b: shared T
```

Uniqueness is a semantic guarantee rather than a statement that no machine pointer to the storage can temporarily exist. It means that no competing persistent ownership authority exists.

When all competing shares have been released, a remaining shared authority may be refined back to `unique` where the compiler can establish that it is once again the sole persistent authority.

### Access state

Access has two primary states:

- **`const`** — this access path may observe but not semantically modify the value.
- **`mutable`** — this access path may modify the semantic value where otherwise permitted.

`const` is the default.

Ownership and access are orthogonal, producing four conceptual combinations:

```text
unique const T
unique mutable T
shared const T
shared mutable T
```

These describe semantic permissions rather than physical representation.

For example, `const` does not necessarily mean that no underlying bytes can ever be changed. Internal implementation changes that do not alter the observable semantic value may still be permitted by the callable and ownership rules.

Likewise, `shared mutable` simply means that multiple persistent authorities refer to the same semantic state and this authority is allowed to modify it. Mutations through one authority are therefore observable through the others.

The compiler must not assume exclusive access to `shared mutable` state.

### Ownership actions

Persistent ownership relationships are changed through a small number of explicit actions.

#### `move`

`move` transfers an existing value or ownership authority without duplicating the semantic value.

```text
b = move a
```

Conceptually:

```text
before:
    a: unique T

after:
    a: no live T
    b: unique T
```

The source binding returns to an uninitialized state after its live value has been moved.

Moving does not inherently require copying or relocating physical storage. The compiler may transfer ownership of the same backing representation where valid.

#### `copy`

`copy` creates a semantically independent value.

```text
b = copy a
```

Afterward, both values may be independently owned:

```text
a: unique T
b: unique T
```

Copying is distinct from sharing: `copy` creates another value, while `share` creates another authority over the same semantic state.

All fundamental semantic values are copyable by default. Aggregate values derive copyability recursively when all of their constituent values are copyable. A type for which semantic duplication is not valid may explicitly declare itself `uncopyable`, which also makes aggregates containing it uncopyable.

`copy` guarantees an independent, semantically equivalent value; it does not require a literal memory copy. The compiler may duplicate storage, use copy-on-write or another representation strategy, or lower trivial cases to a direct memory copy. Resource duplication that has distinct effects or failure semantics is an ordinary operation rather than semantic `copy`. Allocator fallibility rules apply when implementing a copy requires allocation.

#### `share`

`share` creates another persistent ownership authority over the same semantic state.

```text
b = share a
```

Conceptually:

```text
before:
    a: unique T

after:
    a: shared T
    b: shared T
```

The semantic value itself is not duplicated.

Additional shares may be created from already shared state where permitted.

#### `release`

`release` ends the current binding's ownership or access relationship before its natural lifetime would otherwise end.

```text
release x
```

After release, that binding no longer contains a live relationship to the value or resource and cannot be used as though it still did.

For a uniquely owned resource, release may immediately cause deterministic cleanup.

For a shared resource, release ends one share. If no other shares remain, the final release performs the appropriate cleanup. If exactly one authority remains, that authority may be refined back to `unique` where this can be established.

`release` is not limited to ordinary values. The same semantic operation may apply to other owned resources where the concept of explicitly relinquishing ownership is meaningful.

### Temporary access

Ordinary use does not implicitly copy, move, or share a value.

For example:

```text
f(x)
```

provides temporary access to `x` according to the callable's parameter contract.

A parameter requiring const access may temporarily observe the value:

```text
VALUE length(data: const Buffer) -> int
```

A parameter requiring mutable access may temporarily modify caller-visible state where the callable kind permits it:

```text
LOCAL normalize(data: mutable Buffer)
```

These temporary accesses:

- do not create persistent ownership;
- do not permanently change `unique` into `shared`;
- are bounded by compiler-managed lifetime analysis;
- end once they are no longer needed.

This temporary-access model provides the semantic role commonly handled by explicit reference or borrow types without requiring a separate source-level pointer/reference vocabulary.

A parameter without an ownership qualifier receives temporary access. `T` therefore means temporary const access by default, while `mutable T` means temporary mutable access. A parameter declared `unique T` or `shared T` instead receives persistent ownership authority of that kind. The caller must explicitly establish that relationship, for example with `move` or `copy` for a unique parameter and `share` for a shared parameter. Ownership and access remain orthogonal, so a callable may for example take `unique const T` ownership without receiving semantic mutation permission.

### Lifetime hierarchy

Three related lifetime scales are distinguished:

```text
temporary access lifetime
        <=
binding / ownership lifetime
        <=
allocator / storage lifetime
```

A temporary access cannot remain valid beyond the ownership authority from which it was derived.

A value or ownership authority cannot remain live beyond the allocator or storage region backing it.

These relationships are compile-time constraints wherever they can be established statically.

---

## Allocator Contexts

Allocators define the outer lifetime and placement context for owning storage.

Every scope has a current allocator. The program establishes an initial allocator explicitly at its root; no allocator is assumed implicitly at the top level. Nested scopes and called functions inherit the active allocator unless another allocator context is explicitly selected.

An allocator context is introduced conceptually using `@name`:

```text
@temporary {
    tree = parse(source)
    analyze(tree)
}
```

Nested scopes inherit the allocator automatically:

```text
@temporary {
    tree = parse(source)

    {
        result = analyze(tree)
    }
}
```

A nested scope may override it:

```text
@temporary {
    tree = parse(source)

    @persistent {
        result = compile(tree)
    }
}
```

A single allocation or expression may also explicitly select an allocator:

```text
tree = parse(source) @persistent
node = new Node() @persistent
```

The exact syntax and precedence of allocator selection remain provisional. The current design uses `@name` as the conceptual allocator-context notation.

### Default allocator behavior

Ordinary functions require no allocator annotation.

They inherit the caller's current allocator, including its fallibility contract, for internal owning allocations and returned owning values unless they explicitly introduce another allocator context.

For example:

```text
VALUE parse(source: string) -> Tree {
    ...
}
```

may construct its returned `Tree` using storage appropriate to the caller's active allocator.

A callable needing temporary storage may introduce an internal allocator:

```text
VALUE parse(source: string) -> Tree {
    scratch = Arena(infallible)

    @scratch {
        // temporary internal work
    }

    return build_tree()
}
```

The temporary allocator is internal implementation state and does not become semantically observable merely because it exists.

### Allocator fallibility

Fallibility is part of an allocator's explicit semantic contract and is chosen when the allocator is created. The exact creation syntax remains provisional, but the distinction is conceptually between an allocator whose allocation operations are guaranteed to succeed and one whose allocation operations may return an ordinary allocation error.

An **infallible allocator** promises successful allocation within its semantic contract. Failure of the execution environment to honor that contract is outside normal recoverable program semantics rather than an `AllocationError` silently introduced into every allocating expression.

A **fallible allocator** makes allocation failure program-visible. Allocation may then produce an ordinary `error [Allocation]`, which is handled and propagated using the normal error system.

Standard allocator strategies should be provided in both modes where useful, with ordinary default allocators expected to be primarily infallible. The fallibility choice is explicit at allocator creation and inherited with that allocator context.

A callable may use a fallible allocator without exposing its failure when it can prove the required allocation succeeds or recover internally while preserving the same declared semantic result. If observable success or failure depends on mutable allocator availability, that dependency must be reflected in the callable's semantic boundary and cannot remain a `VALUE` implementation detail.

### Allocators as lifetime regions

An allocator places a hard upper bound on the lifetime of values whose storage depends upon it.

A value may not remain live beyond the lifetime of its backing allocator.

However, the **binding** holding that value may remain in scope.

For example:

```text
x: T               // uninitialized

@temporary {
    x = make_T()
    // x: live T @temporary
}

// @temporary ends
// x: uninitialized again
```

The value is destroyed when `@temporary` ends because its storage cannot survive that allocator. The binding `x` itself remains valid storage capable of holding another future `T`.

Attempting to use `x` as a live value afterward is a compile error:

```text
x: T

@temporary {
    x = make_T()
}

use(x)      // error: x is uninitialized
```

This follows the general initialization model:

```text
uninitialized
    ↓ initialize
live T @allocator
    ↓ release / destruction / allocator end
uninitialized
```

Allocator lifetime therefore constrains the value, not necessarily the lexical lifetime of the binding that once contained it.

### Deterministic allocator cleanup

Allocators are themselves owned resources and are cleaned up deterministically when their lifetime ends. Values may not outlive the allocator backing their storage.

Ending an allocator context is stronger than releasing an individual value.

Conceptually:

```text
@temporary {
    a = ...
    b = ...
    c = ...
}
```

ends the lifetime of all storage dependent upon `@temporary`.

This gives the compiler freedom to implement allocator regions efficiently, including:

- bulk cleanup;
- arena or bump allocation;
- elimination of individual frees;
- allocation coalescing;
- reuse of temporary storage;
- removal of allocator metadata when allocator identity is statically known.

The existing allocator model explicitly permits the compiler to eliminate allocator metadata and perform arena-like optimization where safe.

### Moving between allocators

`move` may also be used to establish a value under a different allocator lifetime. Moving between allocator contexts requires `unique` ownership, because relocation may change the value's backing storage. Shared values must first return to a provably unique ownership state before they can be moved between allocators.

Conceptually:

```text
@temporary {
    x = make_T()

    x = move x @persistent
}
```

This preserves the semantic value while establishing storage whose lifetime is compatible with `@persistent`.

An ownership-only move:

```text
y = move x
```

may simply transfer authority over existing storage.

A move targeting another allocator may require physical relocation, reconstruction of backing allocations, or no physical movement at all if the compiler can prove that the existing representation already satisfies the target lifetime.

The programmer specifies the semantic transition; physical relocation is a lowering concern.

This follows the broader rule that semantic identity is independent of storage identity unless representation itself is part of the contract.

---

## Interaction With Callable Kinds

Memory and ownership semantics are shared across all callable kinds, but what may be observed differs by callable type.

### `VALUE`

A `VALUE` callable may internally allocate, mutate, move, and reuse storage when those operations are not observable outside the computation.

For example:

```text
VALUE sort(data: unique mutable T[N]) -> T[N]
```

may consume uniquely owned storage, sort it destructively, and return the same physical storage while remaining semantically a value transformation.

Allocator choice may act as placement context rather than a hidden semantic input. A `VALUE` may use allocation only while allocation availability remains semantically unobservable. If it uses a fallible allocator, allocation failure must be proven impossible or handled internally without changing the declared semantic result; otherwise the callable cannot satisfy the `VALUE` contract.

### `LOCAL`

A `LOCAL` callable may access or mutate caller-visible state when that state is explicitly represented in its arguments or owned callable state.

```text
LOCAL sort(data: mutable T[N])
```

ordinary invocation temporarily provides mutable access to the caller's array.

If the callable instead requires persistent ownership, uniqueness, or sharing, the caller must explicitly establish that requirement.

### `EXTERNAL`

An `EXTERNAL` callable follows the same ownership and allocator rules but may additionally interact with ambient resources or state declared by its external contract.

---

## Absence - `none`

`none` is a fundamental singleton semantic value representing intentional absence. Optional values require no separate type mechanism; they are ordinary sum types containing `none`, such as `T | none`. `none` is a normal initialized value: `x = none; use(x)` is valid when `x` permits `none`. Uninitialized storage remains distinct and contains no semantic value at all. `none` is not an error and receives no special treatment from error propagation such as `try`.

---

## Concurrency

Concurrency is expressed semantically as bounded sets of work that are permitted to execute concurrently. The language describes which computations may overlap, while threads, scheduling, worker pools, event loops, and actual parallel execution are lowering/runtime concerns.

The concurrency model builds on the existing ownership, access, lifetime, callable, domain, and refinement systems rather than introducing a separate memory model.

### Concurrency safety

The core safety rules are:

- `shared const` state is always safe to access concurrently.
- `shared mutable` state is not automatically safe for overlapping concurrent access.
- Potentially conflicting concurrent access to shared mutable state requires an explicit synchronization mechanism that establishes safety.
- Unsafe concurrent access is a compile-time error rather than undefined behavior.

The existence of multiple mutable shares is not itself an error. The relevant question is whether conflicting access windows may overlap concurrently.
```
x: shared mutable T
```
is therefore valid state. Sequential mutation through different shares is valid, and concurrent reads may also be valid. Concurrent access becomes invalid only where overlapping operations conflict without an established synchronization guarantee.

### Concurrent scopes

A `concurrent` scope defines a lexically bounded region of concurrent work.

Conceptually:
```
concurrent {
    task: f(x)
    task: g(y)
    task: h(z)
}
```

Each `task` identifies work that may execute concurrently with the other tasks in the same scope.

All tasks must complete before the `concurrent` scope exits.

This gives the compiler a statically bounded concurrency lifetime:

```
enter concurrent scope
    ↓
task lifetimes and accesses
    ↓
all tasks complete
    ↓
leave concurrent scope
```

Task accesses, ownership relationships, and resources must remain valid for the duration required by the task, while no task may outlive the containing concurrency scope.

A concurrent scope initially contains only task declarations rather than ordinary sequential statements. This avoids introducing ambiguous ordering between concurrent and non-concurrent work inside the same region.

### Tasks

A task is a concurrent callable invocation rather than an arbitrary block of code.

Conceptually:
```
concurrent {
    task: f(x)
    task: g(y)
}
```

The callable invocation defines the task's semantic boundary. Existing callable and parameter rules therefore apply normally:

- callable kind;
- ownership transfer;
- temporary access;
- const and mutable;
- domains;
- errors;
- typestate;
- allocator lifetime.

The compiler checks whether every task invocation is valid when considered as potentially overlapping with every other task in the same concurrent scope.

A task does not imply an operating-system thread. It represents logical concurrent work.

### Ownership and tasks

Existing ownership actions govern how values enter concurrent work.

Unique ownership may be transferred into a task:
```
task: f(move x)
```

After transfer, the original binding no longer contains a live value.

An independent copy may instead be created:
```
task: f(copy x)
```

Shared state may be passed normally according to its access contract.

`shared const` can be concurrently observed without additional synchronization.

`shared mutable` may be used concurrently only where potentially conflicting access is explicitly made safe.

No separate concurrency-specific ownership mechanism is required.

### Synchronization regions

Shared mutable state may be given temporary exclusive concurrent access through an explicit synchronization region.

Conceptually:
```
lock x {
    mutate(x)
}
```

Exact syntax and naming remain provisional.

The semantic meaning is:
> During this region, the current task has exclusive conflicting access to the specified shared state.

Other unrelated concurrent work remains free to proceed.

The synchronization region temporarily establishes a stronger access guarantee for the protected value while preserving its underlying shared ownership:

```
shared mutable
    ↓ acquire synchronization
exclusive mutable concurrent access
    ↓ release synchronization
shared mutable
```

The physical implementation is unspecified. A synchronization region may lower to a mutex, spin lock, scheduler serialization, hardware synchronization primitive, or no runtime synchronization at all if the compiler proves exclusivity statically.

### Task results

Tasks may bind results that become available when the containing concurrent scope completes.

Conceptually:
```
concurrent {
    task x: int = f()
    task y: string = g()
}

// x: int
// y: string
```

Before their tasks complete, the result bindings are not ordinary usable values. Since ordinary sequential statements are not permitted directly inside the concurrent scope, task results cannot accidentally be consumed before they exist.

The result lifecycle can be understood through the normal initialization model:
```
before task:
    x: uninitialized T

task executes:
    x: pending result

after concurrent scope:
    x: initialized T
```

If a task returns an error value, that result remains an ordinary error-bearing value and follows the existing error-handling rules.

This provides a simple form of asynchronous execution without initially requiring general futures or `async`/`await`.

### Task domains

A task declaration may represent more than one logical invocation.

A fixed number of identical tasks may be declared conceptually as:
```
concurrent {
    task(4): f(x)
}
```

This represents four logical invocations of `f(x)`.

More generally, a task may be indexed over an iterable domain:

```
concurrent {
    task(i in [0,N)): f(i)
}
```

For every value `i` in the finite domain `[0,N)`, one logical invocation of `f(i)` belongs to the concurrent scope.

`N` need not be known at compile time. Runtime-known symbolic values may participate normally.

A counted task can therefore be treated as shorthand for a task domain where the index is unused:
```
task(N): f(x)
```
conceptually corresponds to:
```
task(i in [0,N)): f(x)
```

### Parallel iteration

Task domains provide the initial parallel-iteration mechanism without requiring a separate parallel-loop construct.

Sequential iteration:

```
for i in [0,N) {
    f(i)
}
```

Concurrent iteration:
```
concurrent {
    task(i in [0,N)): f(i)
}
```

The latter states that the individual invocations are semantically permitted to overlap.

This does not require one runtime thread or heavyweight task object per domain value. The task domain describes available logical parallel work; the compiler/runtime may lower it using chunking, work stealing, SIMD, worker pools, sequential execution, or other suitable strategies.

Task granularity is therefore an implementation decision.

### Domain-indexed results

Task domains may produce results associated with their task index.

Conceptually:
```
results: T[N]

concurrent {
    task(i in [0,N)): results[i] = f(i)
}
```
or through a dedicated result-binding form:
```
concurrent {
    task(i in [0,N)) result[i]: T = f(i)
}
```

Exact syntax remains provisional.

After the concurrent scope completes, each task-domain element has produced its corresponding result.

This allows the compiler to reason about initialization and disjoint task results using the existing domain system. For example, where every `i` in `[0,N)` writes exactly `result[i]`, the compiler may establish that the entire result array is initialized after the scope.

Task completion order does not affect result ordering.

### Task-domain safety

Declaring a task domain asserts that its invocations are permitted to overlap.

The compiler must therefore validate the entire family of task instances for concurrent safety.

For example:
```
concurrent {
    task(i in [0,N)): f(i)
}
```
is valid only if distinct task instances do not perform conflicting unsynchronized access.

If the compiler can establish that each task affects independent state, the task domain is safe.

If task instances may conflict through shared mutable state, explicit synchronization is required.

The task domain is therefore both a concurrency declaration and a static safety obligation.

### Lowering and parallel execution

Concurrency does not require actual parallel execution.

A concurrent scope specifies that its tasks are independent enough to overlap; the implementation decides how much available hardware parallelism to exploit.

The runtime may execute tasks:

- simultaneously on multiple workers;
- through a fixed worker pool;
- through work stealing;
- interleaved on one execution thread;
- sequentially when no useful parallel capacity exists.

The language does not require creating an operating-system thread for each task.

This keeps hardware availability and scheduling policy out of source semantics while still making potential parallelism explicit to the compiler and runtime.

### Initial scope

The foundational concurrency model initially consists of:
```
concurrent
task
task results
task domains
explicit synchronization regions
```
together with the existing ownership and access rules.

General message channels, detached tasks, futures, arbitrary `async`/`await`, cancellation, and more complex task-dependency graphs are deferred until a concrete need is established.

The initial model deliberately favors structured, statically bounded concurrency so that concurrent lifetime and access reasoning remains compatible with the rest of the semantic type system.

---

## Higher-order Callables

Callables are first-class semantic values. A callable value has a callable type containing its callable kind, parameter types and guarantees, result type, and other relevant semantic contracts.

Conceptually:
```
f: VALUE(int) -> int
x: VALUE(int) -> int = f
```

The callable value and its invocation are distinct:
```
f       // callable value
f(x)    // invocation
```

Callable values may therefore be passed to other callables, stored in aggregates, selected at runtime, returned, and otherwise used as ordinary values where their semantic type permits it.

For example:
```
VALUE apply(
    f: VALUE(int) -> int,
    x: int
) -> int {
    return f(x)
}
```

Higher-order callables allow generic algorithms to preserve callable guarantees instead of erasing behavior behind an untyped function pointer. For example:
```
VALUE map[T, U, N](
    f: VALUE(T) -> U,
    data: T[N]
) -> U[N]
```
knows that every invocation of `f` is total, deterministic, and free of observable ambient effects, and the compiler may exploit that information normally.

Callable definitions are initially named and explicit. Anonymous lambda syntax and implicit lexical capture are deliberately not part of the foundational model. Higher-order programming does not require either feature, and omitting them avoids hiding ownership, lifetime, allocation, mutability, callable-kind, and concurrency properties inside an implicit capture environment.

If a later need emerges for dynamically configured callable objects, an explicit aggregate that nominally satisfies a callable contract can be considered. Such state would remain ordinary explicit state rather than an implicit closure capture.

### Callable compatibility

Callable compatibility follows the general stronger-guarantees-satisfy-weaker-requirements rule.

A callable may substitute for another when it:
- requires no stronger guarantees from its inputs; and
- provides no weaker guarantees through its callable behavior or outputs.

For example, a callable that accepts `real [0,10]` can satisfy a requirement that only promises to call it with `real [0,5]`, while the reverse is not valid. A callable returning `real [0,5]` may satisfy a requirement for `real [0,10]` because its result guarantee is stronger.

The same rule applies to callable kind, domains, ownership/access requirements, typestate, error domains, and additional established semantic guarantees required by the target callable contract. Callable compatibility therefore does not require a separate ad-hoc overload-ranking or variance system beyond the semantic guarantees already present in the types.

---

## Compile-Time Evaluation and Metaprogramming

Compile-time evaluation is primarily an optimization rather than a separate source-language execution model.

A `VALUE` computation whose semantic inputs are known at compile time may be evaluated during compilation when the compiler considers doing so profitable. No special syntax is required for ordinary constant evaluation.

Conceptually:
```
VALUE factorial(n: int [>=0]) -> int

x: int = factorial(10)
```
may be lowered directly to the resulting constant.

Compile-time and runtime evaluation must preserve the same semantic result. Compile-time execution does not provide access to additional ambient state or weaken the callable contract.

Compile-time evaluation is subject to compiler budgets for time, memory, recursion/depth, generated constant size, artifact growth, and similar implementation costs. Merely being legal to evaluate at compile time does not require the compiler to do so. If evaluation is too expensive or would inflate the artifact excessively, the computation may remain a runtime computation.

Some language constructs may inherently require a compile-time-known value. In such a context, inability to establish the required value statically is a compile-time error. This is distinct from ordinary optional constant evaluation.

General source/AST macros, arbitrary syntax generation, and a separate template-metaprogramming language are not part of the initial architecture. They are deferred until concrete needs justify them.

A more restricted form of compiler-known structural iteration may later be useful for heterogeneous compile-time structures, such as iterating over fields or declarations without runtime allocation or dispatch. If introduced, it should preferably reuse typed semantic structure rather than unrestricted source rewriting.

---

## Semantic Operations, Operators, and General Guarantees

Some transformations participate directly in the construction of a semantic expression rather than behaving as ordinary callable invocations. These are **semantic operations**.

Semantic operations are callable-like contracts: they have typed operands and results, domains, nominal interface relationships, and compiler-understood guarantees. They require `VALUE`-level totality, determinism, and freedom from ambient effects. However, they are not ordinary `VALUE` callables and do not inherently introduce callable argument/result materialization boundaries.

This distinction must be explicit in source. Semantic operations therefore require their own declaration form/keyword rather than being silently inferred from an ordinary `VALUE` declaration. The exact keyword and syntax are deferred; examples below use `OPERATION` only as a conceptual spelling.

For example, an arithmetic interface might conceptually declare:

```text
interface Add[Rhs, Result] {
    OPERATION add(this: const Self, rhs: const Rhs) -> Result
}
```

An expression such as:

```text
a + b
```

uses the applicable nominal semantic-operation contract for the operand types. It is not semantically identical in every respect to an ordinary invocation such as `add(a, b)`.

In particular, semantic operations may remain part of a larger unmaterialized expression. For semantic reals:

```text
x: real<3> = a + b + c
```

the additions do not themselves force intermediate `real<3>` rounding merely because the operation is described through an interface. The explicit assignment to `x` is the materialization boundary.

By contrast, an ordinary callable declared to return `real<3>` establishes an ordinary callable-result boundary according to the real-number rules.

Semantic operations are a distinct declaration category, not a fourth callable kind. `VALUE`, `LOCAL`, and `EXTERNAL` continue to answer what state and effects a callable invocation may depend upon or affect; semantic operations instead answer how a transformation participates in expression semantics and materialization.

### Operators

Language-defined operators may be overloaded through nominal semantic-operation interfaces rather than through a separate dispatch system.

Arithmetic capabilities are independent contracts:

```text
Add
Subtract
Multiply
Divide
```

rather than one mandatory all-or-nothing arithmetic interface. Larger convenience interfaces such as `Arithmetic` or `Numeric` may compose these smaller capabilities where useful.

Mathematical operator notation must not hide caller-visible mutation or ambient effects. Operand and result types need not be identical. The language should naturally support relationships such as:

```text
Point + Vector             -> Point
Point - Point              -> Vector
Matrix[M,N] * Matrix[N,P]  -> Matrix[M,P]
```

Mixed-type arithmetic does not require an artificial conversion to a common representation when an explicit nominal operation between the semantic types is established.

In-place spellings such as `+=` may mutate their destination, but should preserve the corresponding value-operation semantics and may be lowered destructively where permitted.

Operator applicability must be unambiguous from established type information. The language should not introduce elaborate overload ranking to guess between multiple unrelated meanings.

Operator spelling, precedence, and parsing remain language-defined. Overloading changes the semantic operation associated with existing operators; it does not permit arbitrary new symbolic syntax or user-defined precedence.

Comparison capabilities follow the same general model. Equality and ordering are distinct semantic capabilities; a type may support meaningful equality without defining a total ordering.

### General semantic guarantees and laws

The existence of a callable, semantic operation, interface implementation, or other semantic entity does not automatically establish additional mathematical or transformational properties about it.

Compiler-understood guarantees may describe such properties directly. Examples include:

```text
associative(Operation)
commutative(Operation)
identity(Operation, value)
inverse(OperationA, OperationB)
idempotent(Operation)
distributive(OperationA, OperationB)

invertible(Operation)
injective(Operation)
monotonic(Operation)
affine(Operation)
linear(Operation)
```

The exact vocabulary should remain small and driven by concrete semantic needs rather than becoming an unrestricted annotation system.

A **law** is a semantic guarantee expressing a relationship between values, invocations, or operations. Algebraic laws are therefore one important family within a more general guarantee system rather than a separate mechanism.

Guarantees attach directly to the specific semantics they describe. They may be domain-constrained where the property holds only for established input domains, and they do not imply unrelated guarantees. For example, an operation may be invertible without being linear, or associative without being commutative.

Like all semantic guarantees, these properties must be established rather than trusted as unchecked assertions. Built-in entities may have compiler-specified guarantees; others may later be established through compiler reasoning, derivation from known guarantees, exhaustive proof for finite domains, or a more explicit verification mechanism.

Once established, guarantees may be exploited wherever sound. Algebraic properties may permit reassociation, reordering, vectorization, reduction, and parallelization; transformation properties such as invertibility or linearity may permit composition, elimination, simplification, or stronger generic reasoning.

Interfaces and generic contracts may require established guarantees in addition to ordinary callable or operation signatures. Conceptually, a parallel reduction might require an associative semantic operation, while another algorithm could additionally require commutativity.

Additional guarantees do not create new callable kinds. They are orthogonal semantic facts layered on the entity whose behavior they constrain.

The exact user-facing syntax and the concrete proof mechanism for non-trivial user-established guarantees remain deferred. The architectural requirement is that guarantees are explicit, compiler-understood, connected to the exact semantic entity they describe, and reusable across type checking, generic constraints, optimization, testing, and verification.

---

## Units and Dimensional Analysis

Numeric values in either dialect may carry a physical dimension and declared unit in addition to their numeric kind, precision or representation contract, and value domain.

The fundamental dimensions are the seven SI base quantities plus angle:
- time;
- length;
- mass;
- electric current;
- thermodynamic temperature;
- amount of substance;
- luminous intensity;
- angle.

Dimensionless quantities are also represented explicitly as the dimensionless dimension rather than by absence of dimensional information.

A unit says how a value of a dimension is expressed; the dimension says what physical quantity is represented. Unit and dimension information may apply wherever numeric types apply, including variables, parameters, results, fields, array elements, and generic relationships.

Conceptually:
```
distance: real<6> [>=0] unit m
time:     real<6> [>0]  unit s
speed:    real<6>        unit m/s
```

Dimensional analysis is static. Addition and subtraction require compatible dimensions, while multiplication, division, and powers combine dimensions algebraically:
```
Length / Time                 -> Velocity
Mass * Length / Time^2        -> Force
Force * Length                -> Energy
```
Named derived units such as `N`, `J`, or `W` are semantic equivalents of their underlying dimensional expressions rather than unrelated numeric aliases.

Semantic operations such as `exp` and `log` require appropriate dimensionless arguments. Angle is retained as a distinct semantic dimension even where some mathematical treatments reduce radians to a dimensionless ratio, allowing the type system to preserve intended angular meaning and conversions.

### Unit relationships and conversion

Unit definitions should be library-extensible. A library-defined unit can receive the same compiler-supported dimensional checking and conversion behavior as a standard unit when it establishes the required contracts.

Unit transformations are semantic operations rather than ordinary callable invocations. They therefore use the same explicit semantic-operation category described for operators: typed inputs/results and `VALUE`-level totality/determinism, but no inherent intermediate materialization boundary.

Conceptually, using `OPERATION` only as a provisional spelling:

```text
unit Kilometer : Length {
    OPERATION to_base(x: real unit km) -> real unit m = x * 1000
    OPERATION from_base(x: real unit m) -> real unit km = x / 1000
}
```

and a more general relationship may be affine or otherwise non-linear:

```text
unit Celsius : Temperature {
    OPERATION to_base(x: real unit °C) -> real unit K = x + 273.15
    OPERATION from_base(x: real unit K) -> real unit °C = x - 273.15
}
```

A usable unit relationship must establish appropriate inverse and domain guarantees through the general guarantee/law system. Stronger properties such as `affine` and `linear` are additional established guarantees on those operations, not stronger callable kinds.

For example, a conversion pair may establish:

```text
inverse(to_base, from_base)
affine(to_base)
affine(from_base)
```

while a purely multiplicative conversion may establish the stronger special-case property:

```text
linear(to_base)
linear(from_base)
```

Invertibility and linearity/affinity are distinct guarantees: one does not follow merely from the other. Each established property permits the corresponding algebraic composition and optimization.

Because unit conversion is expression-level rather than an ordinary callable boundary, inverse conversions can compose without forced intermediate rounding. If `toK` and `toC` are established inverses, then:

```text
toC(toK(x)) == x
```

may follow from that law so long as no explicit semantic materialization boundary intervenes.

An explicitly materialized intermediate remains semantically visible:

```text
k: real<3> unit K = toK(x)
c: real<3> unit °C = toC(k)
```

Here `k` is a genuine `real<3>` materialization boundary, so information may be weakened by its declared precision before conversion back.

Linear multiplicative unit relationships compose naturally through derived dimensions, so conversions such as `km/h` to `m/s` can be derived automatically. More general conversion operations remain valid conversions but cannot automatically be assumed to distribute through arbitrary multiplication or division.

Affine quantities expose a distinction between points and differences where their conversion behavior differs. For example, absolute Celsius-to-Kelvin conversion contains an offset, while a temperature difference converts with no offset. The language should preserve this semantic distinction where required without treating the underlying physical dimensions as unrelated.

Ordinary compatible arithmetic should operate on semantic quantities rather than requiring the programmer to manually normalize both operands to a shared unit first. A declared unit determines the unit in which a semantic value is materialized or presented; it does not constrain the compiler's internal physical representation.

Exact storage representation remains separate. `real<6> unit m` does not imply that machine storage is a floating-point number physically encoded in metres. Exact ABI representation belongs to the explicit representation dialect.

---

## External Resource Refinement

`EXTERNAL` callables may refine which external resource domains they can observe or affect. The purpose of resource refinement is not to fully model the external world, which is generally impossible, but to give the compiler a conservative static description of potential overlap between external effects.

A resource is therefore a nominal abstract name together with a positive description of its known external footprint.

Conceptually:
```
resource network {
    Socket
    Url
}

resource dns {
    network
    Domain
}
```

Resource definitions are composition-based. A resource may include other resources and nominal resource-associated types/capabilities. Its effective footprint is the transitive composition of its own nominal identity and all declared components.

Two resources may be treated as orthogonal only when their transitive positive descriptions have no common component. Resources do not declare pairwise `disjoint` relationships. This avoids requiring libraries to know about every other library, avoids stale negative claims after updates, and permits future libraries to compose existing fundamental resources without modifying older declarations.

For example, if both `dns` and `http` include the canonical `network` resource, the compiler knows that their external effects may overlap even if the libraries were developed independently.

### Resource inference and declared limits

An `EXTERNAL` callable's inferred resource set is the transitive union of external resources reached through its implementation.

For example:
```
EXTERNAL log(url: Url) {
    terminal.print(url.path)
}
```
may infer only `terminal` if `url.path` is a `VALUE` operation, while:
```
EXTERNAL log(url: Url) {
    terminal.print(url.fetch())
}
```
must also infer `network` if `fetch()` is an external network operation.

Merely accepting or manipulating a resource-associated semantic type does not itself make a callable external. The actual reachable external operations determine the inferred effects.

A declared resource set acts as an allowed upper-bound contract:
```
EXTERNAL[filesystem] load_config(...)
```
promises that the callable uses no external resource outside the declared set. If its implementation or transitive callees introduce `network`, compilation fails until the public contract is consciously widened.

This gives declarations value even when effects can be inferred automatically: inference describes what the implementation currently does, while an explicit declaration constrains what future implementations are permitted to do.

### Trusted boundary and fundamental resources

External resources cannot be completely represented or independently verified by the semantic language. At some trusted implementation/low-level boundary, primitive operations must accurately declare which external resource they interact with. The compiler can then propagate those effects rigorously through ordinary semantic code.

The standard library should provide a conservative canonical vocabulary for fundamental resources such as filesystem, network, clock, process/environment, terminal, and randomness where appropriate. Third-party integrations should prefer composition of those common foundations rather than inventing unrelated parallel resource identities. The vocabulary may be expanded when real external systems cannot be represented conservatively by existing foundations.

No read/write or const/mutable refinement of an external resource is assumed initially. An operation that appears to be a read may still mutate external state through access timestamps, logging, caches, transactions, auditing, or behavior outside the language's control. Stronger resource guarantees may be added only when the external contract genuinely establishes them.

Sound external-resource inference also requires encapsulation: normal semantic code must not be able to bypass compiler-known external operations by directly extracting or manipulating hidden implementation capabilities. This requirement motivates an enforced internal/implementation visibility boundary described below.

---

## Visibility, Modules, and Implementation Authority

Visibility answers **who may establish access** to a declaration or member. It is separate from access state, which answers **what that authority may do**.

The useful conceptual visibility levels are:
- **public** — accessible to ordinary external clients;
- **internal** — accessible within a declared implementation-authority group but hidden from external clients;
- **private** — accessible only to the defining semantic entity.

`public` is effectively necessary for exposed APIs. `internal` has a demonstrated semantic need: it provides the compiler-enforced implementation authority boundary required to protect hidden representation and external-resource capabilities from being bypassed by ordinary client code.

`private` currently appears useful for tighter local encapsulation and reducing accidental coupling, but no foundational soundness requirement for it has yet been established. That distinction should remain explicit when the feature set is revisited.

Traditional inheritance-oriented meanings of `protected` are not relevant because the language does not use state/class inheritance. The required concept is implementation-group visibility, regardless of the eventual keyword chosen for it.

### Visibility and access are orthogonal

A member may expose broader const access than mutable access. Conceptually, a field may permit:
```
public:   const
internal: mutable
```
so clients can inspect the semantic value directly while only implementation code can mutate it.

Likewise:
```
internal: const
private:  mutable
```
would permit the wider implementation group to inspect a field while reserving mutation to the defining entity.

This avoids requiring trivial getter methods merely to express read-only public access, and preserves the existing `const`/`mutable` access model rather than encoding mutability into special visibility keywords.

### Modules and implementation groups

A module is primarily a semantic/organizational grouping and a likely initial implementation-authority boundary for `internal` visibility. Membership should be explicitly declared rather than inferred from physical source-file or directory layout.

The language should distinguish several concepts that many systems conflate:
```
semantic grouping / namespace
implementation authority
physical source organization
compilation / distribution / versioning unit
```

These may align by convention, but they are not semantically identical.

In particular, "this collection of declarations forms one idea or implementation subsystem" is distinct from "these sources are compiled, versioned, and published together". A package/artifact/build unit may contain several modules, and module boundaries should not be defined merely by which files happen to be packaged together.

Initially a module may also serve as the `internal` authority boundary for simplicity, while preserving the architectural distinction so a future explicit authority group could compose multiple modules if a concrete need appears.

Exact module/package syntax, linkage, separate compilation, and how resource definitions attach to modules versus types/operations remain implementation-design questions rather than settled foundational semantics.

---

## Native Testing and Compiler Verification

Testing is a native part of the language/toolchain rather than an unrelated external convention.

Tests and test suites should be able to associate explicitly with semantic declarations such as callables, types, and modules. Conceptually:
```
test f {
    assert f(0) == 0
    assert f(2) == 4
}
```
or a named test/suite may attach to the same callable or type.

The compiler/toolchain can track these associations and dependency relationships so relevant tests may be selected automatically when the declaration or something it depends upon changes. Full explicit test runs remain available when desired.

Tests should use ordinary language expressions and assertions wherever possible rather than introducing a separate test expression language. Test declarations are omitted from ordinary program artifacts unless explicitly requested.

### Tests versus guarantees

Passing tests do not establish universal semantic guarantees that the compiler may assume for correctness. A finite test of `f(5)` is evidence about that execution, not proof of a property for every valid input.

Compiler verification remains authoritative for guarantees used by compilation. Semantic guarantees must continue to be established through the language's static reasoning, checks, trusted contracts, or future proof mechanisms.

Testing instead complements verification by searching for regressions, mistakes, and counterexamples and by encoding programmer intent not already captured by the type system.

### Reuse of semantic information

The testing system should deliberately reuse the same compiler-known semantic information used for compilation and verification.

Useful sources include:
- value domains and their boundaries;
- callable kinds and explicit state/resource dependencies;
- possible error domains;
- typestates and legal state transitions;
- ownership/access requirements;
- established semantic guarantees and laws;
- unit/dimension relationships;
- other compiler-understood constraints.

This information can drive generated test cases, boundary testing, fuzzing, property tests, legal operation-sequence generation, and improved diagnostics.

A property test may use the same mathematical statement as a semantic law, but the roles remain distinct: testing samples or searches for counterexamples, while a compiler-trusted law must actually be established before optimization may rely on it.

The architecture should therefore invest in making semantic information reusable across compilation, verification, testing, fuzzing, diagnostics, and optimization rather than building each subsystem around independent duplicate descriptions.

---

## Low-Level / Representation Layer

The language family is divided into two source dialects with different responsibilities:

- a **semantic-first dialect**, intended for ordinary application and library programming;
- a **representation-first dialect**, intended for cases where physical representation is itself part of the required contract.

The two dialects share the same compiler, tooling, module/package ecosystem, build system, and output artifacts. They are separate source dialects rather than unrelated languages, and should use distinct file types so that representation-level code and trust boundaries are immediately visible in a codebase.

The central distinction is:

> In the semantic dialect, physical representation is primarily controlled by the compiler. In the representation dialect, representation may itself be part of the programmer's contract.

The split exists to prevent representation concerns from leaking casually into semantic code. The semantic dialect deliberately abstracts concepts such as physical width, pointers, addresses, ABI layout, alignment, and calling convention. Allowing those concepts to be intermixed freely with semantic programming would weaken the guarantees and optimization freedom gained from that abstraction.

The representation dialect exists only where such information is genuinely required: foreign interfaces, operating-system APIs, hardware and GPU interaction, DLL/shared-library boundaries, exact serialization formats, runtime implementation, low-level concurrency primitives, and similar integration work.

Representation-level code should be kept as narrow as practical. Once physical representation ceases to be part of the problem, implementation should return to the semantic dialect.

### Shared language core

The dialects share most of the language's semantic architecture.

The following concepts retain the same meaning in both:

- callable kinds: `VALUE`, `LOCAL`, and `EXTERNAL`;
- value domains;
- ownership and access: `unique`, `shared`, `const`, and `mutable`;
- ownership actions: `move`, `copy`, `share`, and `release`;
- lifetimes;
- allocator contexts;
- initialization tracking;
- state refinement and typestate;
- errors, propagation, panic, and assertions;
- resources and EXTERNAL-resource refinement;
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
VALUE swap_endian(x: u32) -> u32
```

can still be a genuine `VALUE`, and:

```text
length: u32 [0,4096]
```

still benefits from ordinary domain reasoning.

Likewise, a low-level resource such as an OS handle may still obey the same ownership and lifetime rules as any other owned value.

### Type-system distinction

The largest deliberate difference between the dialects is the numeric and representation type system.

Shared semantic values such as:

```text
bool
error
none
```

remain available in both dialects.

The semantic dialect additionally provides representation-abstracted values such as:

```text
int
real<P>
string
```

and does not expose exact representation types.

The representation dialect instead provides representation-specific values such as:

```text
i8 / i16 / i32 / ...
u8 / u16 / u32 / ...
f16 / f32 / f64 / ...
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
volatile access
ABI definitions
```

Exact representation values therefore belong to the representation dialect. If exact physical representation is semantically relevant to a piece of code, that code belongs on the representation side of the language boundary.

Representation types still participate in the normal semantic type system. For example:

```text
x: u16 [0,1000]
```

states both a representation guarantee and a value-domain guarantee.

Similarly, units remain meaningful:

```text
duration: f32 unit ms
```

may be physically identical to another `f32` while still carrying a different semantic unit contract.

### Semantic values in the representation dialect

Semantic values whose abstraction depends directly on compiler-controlled representation need not be fundamental representation-dialect types.

In particular, the representation dialect should not treat the semantic `string` as an interchangeable low-level representation. External interfaces may instead require explicit forms such as:

```text
UTF-8 bytes
UTF-16 code units
NUL-terminated byte sequence
length-prefixed data
```

A semantic `string` is established or materialized through the dialect boundary rather than silently equated with one of these representations.

The same principle applies generally: representation-level code deals with the representation that is actually required, while the semantic dialect deals with the semantic value established from it.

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

### Allocators

Allocator semantics remain shared between the dialects.

Semantic code uses allocator contexts as lifetime and placement contracts:

```text
@arena {
    ...
}
```

Representation code may additionally implement allocator strategies or construct allocator abstractions from low-level mechanisms such as:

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

### Concurrency

The structured concurrency model remains available unchanged in the representation dialect:

```text
concurrent {
    task: f(x)
    task: g(y)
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

### Modules and visibility

Modules and visibility have the same semantics in both dialects.

In particular, representation code does not gain universal privileged access merely because it belongs to the low-level dialect. `internal` and other visibility boundaries continue to restrict access to representation details, external capabilities, and trusted implementation machinery.

This is particularly important for maintaining resource and bridge guarantees: raw handles, pointers, and foreign capabilities should remain hidden behind their intended implementation authority.

### Resources

Resources belong to the language family rather than to either dialect.

The same globally registered resource identities and compositions may therefore be referenced from both semantic and representation code.

A representation implementation may establish a fundamental external effect such as:

```text
EXTERNAL[network]
```

and that effect propagates normally through bridge and semantic call graphs.

Low-level libraries may also define composed resources using the same resource system as semantic libraries.

Resource refinement therefore does not reset or change meaning when crossing between dialects.

### Testing and compile-time evaluation

The native testing system applies equally to both dialects.

Representation implementations, bridges, and semantic interfaces may all have directly associated tests and test suites. Dependency-aware testing should understand relationships across dialect boundaries so that changes in representation implementations can invalidate both their own tests and relevant semantic-interface tests.

Automatic compile-time evaluation also follows the same rule in both dialects:

> A `VALUE` computation with compile-time-known inputs may be evaluated at compile time when the compiler considers doing so profitable within its compile-time resource budgets.

Representation code can therefore use ordinary `VALUE` computation for layout calculations, constant tables, bit manipulation, and similar tasks without requiring a separate compile-time programming language.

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

### Representation does not cross upward automatically

Crossing from representation code into semantic code establishes semantic identity and discards representation guarantees that are not part of the semantic contract.

For example:

```text
representation:
    u32
        ↓
semantic:
    int [0,1000]
```

does not mean that the semantic integer permanently remains physically represented as a `u32`.

The compiler may retain that representation when profitable, but it is free to choose another representation afterward.

Likewise, crossing downward:

```text
semantic:
    int [0,1000]
        ↓
representation:
    u32
```

means that the compiler materializes the exact representation required by the low-level contract.

The bridge is therefore asymmetric:

> Semantic-to-representation crossing materializes required representation.

> Representation-to-semantic crossing establishes semantic guarantees and releases unnecessary representation commitments.

### Guarantee establishment at the bridge

A representation-level value does not gain semantic guarantees merely because the bridge assigns it a semantic type.

For example, converting:

```text
u32
```

into:

```text
int [0,100]
```

requires the `[0,100]` guarantee to be established.

If the external source may produce values outside that domain, the bridge must check, prove, or otherwise handle the invalid case through the ordinary error system.

This follows the general language rule:

> Guarantees must be established before they may be relied upon.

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

### Temporary downward access

When representation-level access is derived temporarily from a semantic value, it may not outlive the semantic authority from which it was derived.

For example, a temporary pointer materialized from a semantic value cannot be retained by an external API beyond the allowed bridge lifetime unless an explicit stronger relationship is established.

Longer-lived external retention therefore requires an explicit mechanism such as ownership transfer, representation-owned copying, or another compiler-understood lifetime arrangement.

### Failure semantics

Errors and error handling remain common between dialects.

Representation-level APIs may use raw failure encodings such as numeric return codes, sentinel values, foreign error structures, or platform-specific mechanisms, but these may be mapped into ordinary:

```text
error [...]
T | error [...]
try
panic
```

semantics.

There is no separate low-level error model unless a representation contract genuinely requires one.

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

          int                 i8/u8/...
          real<P>             f32/f64/...
          string              explicit encodings
                              raw memory
                              pointers/addresses
                              layout/alignment
                              ABI
                              volatile
                              atomics
                              foreign primitives
              │                     │
              └──────── BRIDGE ─────┘
```

The dialect distinction is therefore narrow but fundamental:

> **The shared language describes values, guarantees, state, ownership, computation, and resources. The dialect determines whether physical representation remains a compiler concern or may itself become part of the source-level contract.**

---

## Deferred Decision Areas

The foundational discussions above establish architectural direction without fully specifying every mechanism. Important deferred areas include:

1. General reflection, structural compile-time iteration, source/AST macros, and other metaprogramming facilities beyond automatic `VALUE` compile-time evaluation.
2. Exact module/package syntax, namespace mechanics, linkage, separate compilation, build artifacts, publication/versioning, and whether implementation authority later needs to be distinct from modules.
3. The concrete proof/verification mechanism for user-established semantic guarantees and laws, including algebraic properties, general unit-conversion guarantees, and other claims not trivially derivable by the compiler.
4. Lower-level concurrency primitives and higher-level features not required by the initial structured model, including channels/messages, detached tasks, arbitrary futures/`async`/`await`, cancellation, and richer task dependency graphs.
5. More refined external-resource reasoning such as particular resource instances or access modes, if real use cases can establish those guarantees safely.
6. Other advanced generic/metaprogramming features already deferred in the generic section, such as associated types/values, variadic packs, and specialization hierarchies.

These are not non-goals. They remain deliberately deferred so that new mechanisms are introduced only after a concrete semantic need demonstrates that the existing systems cannot express the requirement cleanly.

