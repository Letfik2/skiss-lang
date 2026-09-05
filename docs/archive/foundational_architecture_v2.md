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

Source code should primarily specify semantic requirements and guarantees, while physical representation and implementation are left to lowering unless the programmer explicitly needs control.

---

## Core principles

1. Semantic guarantees are part of types.
2. Guarantees must be established, and established guarantees may be exploited.
3. Stronger guarantees satisfy weaker requirements.
4. Semantic meaning is independent of implementation unless explicitly constrained.
5. State and resources are explicit, owned, and deterministic.
6. The same semantic rules apply uniformly to values
7. Preserve and reuse semantic information rather than hiding or duplicating it

### Semantic guarantees are part of types

Types describe established semantic facts about values and computations, including domains, callable behavior, ownership, lifetime, and other meaningful constraints. Value domains constrain what a value may be, while callable kinds constrain what a computation may observe or affect.

### Guarantees must be established, and established guarantees may be exploited

A stronger guarantee cannot be assumed without proof, checking, or explicit assertion; once established, it may be relied upon by the programmer, type system, compiler, and tooling.

### Stronger guarantees satisfy weaker requirements

Narrower domains, stronger callable kinds, stronger ownership guarantees, and similar semantic promises may substitute for weaker requirements where doing so is sound.

### Semantic meaning in independent of implementation unless explicitly constrained

Storage location, allocator, physical representation, address, packing, and similar implementation choices are not semantic properties unless the program explicitly makes them part of the contract.

### State and resources are explicit, owned, and deterministic

Ownership, access, sharing, lifetime, and cleanup are semantic properties. Resource lifetimes are deterministic, and observable mutation depends upon who owns or can observe the affected state.

### The same semantic rules apply uniformly to values

Executable values, aggregates, captured state, etc. obey the same domain, ownership, lifetime, and state rules as ordinary data rather than introducing privileged exceptions.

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

The callable system is intended to give the compiler meaningful freedom. In particular, VALUE is deliberately stronger than conventional notions of a pure function: its guarantees permit aggressive elimination, reuse, movement, speculation, constant evaluation, and related optimizations.

Physical storage identity is not (normally) a part of a values semantic meaning. Two semantically identical values may differ in:
- address;
- allocator;
- stack versus heap placement;
- packed representation;
- temporary storage;
- physical object arrangement.
An allocator used to construct a returned value can potentially be regarded as placement context, rather than a hidden semantic input. Representation becomes observable only when the type explicitly asks for representation/storage identity.

### First-Class Value Domains

A value's type may include a compiler-understood domain describing which values it is permitted to contain.

Examples might include:
- percentage: f64 \[0, 1\]
- distance: f64 \[>= 0\]
- divisor: f64 \[!= 0\]
- index: usize \[0, N)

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

Storage identity and semantic identity are separate by default. The allocator, address, region, or physical storage used for a value should not alter its semantic meaning unless storage identity is explicitly part of that value's contract. This permits different callable kinds to interact differently with allocator contexts while preserving a common underlying ownership and lifetime system.

Deterministic lifetime information also gives the compiler strong knowledge about aliasing, object validity, escape, reusable storage, stack or arena promotion, allocation coalescing, and destruction. Together with callable kinds and value domains, this allows implementations to use destructive and low-level optimizations without weakening the higher-level semantic guarantees seen by the programmer.

---

## Types

The philosophy of the type system is "semantic types first". Types should describe what the programmer means and what the compiler may rely upon, rather than fixing machine representation. 

Different kinds of semantic information are carried by the type:
- what kind of value it is;
- what values are valid for it;
- what ownership/access/lifetime relationships apply;
- what structural information is known;
- for callables, what observable behavior is permitted;
- what state the compiler currently knows the value/storage to be in.

Source-level scalar types therefore describe semantic requirements and the compiler chooses a physical representation that satisfies them during lowering. Semantic representation and storage representation need not be identical. 

Exact representation values remain available for specific low-level or advanced applications, but semantic values are recommended. This would be appropriate for applications such as: FFI, ABI, serialized formats, networking, GPU interfaces, SIMD, or memory-mapped hardware.

For aggregates, the compiler can decide how to represent them, allowing for e.g. aggressive packing if it keeps the required semantics.

Normal code therefore prefers `int [0, 200000]` and `real<8> [0, 1]` over `u32` and `f64`.

As domains are a part of the type and statically known by the compiler, the compiler can use that information to affect how it represents values. For example, `real<6> [0, 1]` and `real<6> [-1e30, 1e30]` could have very different representations, even though they are both reals with six digit precision.

### List of types

**Fundamental semantic values**
- bool
- int
- real<P> *(P -> precision)*
- string
- error

**Exact representation values**
- i8/i16/...
- u8/u16/...
- f32/f64/...

**Aggregate types**
- struct
- tuple *anonymous struct*
- sum
- T[N]
- enum

**Behavioral contracts**
- interface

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

Arithmetic expressions follow mathematical real-number semantics rather than being defined as a sequence of machine floating-point operations. Intermediate operations do not inherently round to a physical format. Instead, rounding occurs when an expression crosses a semantic precision boundary, such as assignment to a `real<P>`, storage into a `real<P>` field or array element, conversion to `real<P>`, or a callable argument or result requiring `real<P>`.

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

Mathematical functions such as `sqrt`, `sin`, `cos`, `exp`, and `log` similarly denote their mathematical operations. Their implementations must calculate with enough internal precision to satisfy the semantic precision required at the next materialization boundary.

`real<P>` does not guarantee the overall mathematical accuracy of an algorithm. It specifies the precision of semantic values and the numerical distinctions the program may rely upon. Algorithmic error, numerical stability, approximation methods, and physical measurement uncertainty are separate concerns.

Exact representation types such as `f32` and `f64` remain available when IEEE representation and operation semantics themselves are part of the programmer's required contract.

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

Fields carry full semantic types, including domain and memory properties. Struct validity therefore naturally incorporates field validity. Structs have value semantics; object identity is not introduced because something is a struct. Identity, sharing etc. come from memory types.

Structs can have methods, acting as protected ordinary typed callables. `this` is explicit and has no special semantic privileges.
```
VALUE speed(this: const Particle) -> real

LOCAL accelerate(
    this: mut &Particle,
    acceleration: Vec3
)
```

Method-call syntax such as `particle.speed()`, is ergonomic syntax around the explicitly typed `this` parameter. `this` can therefore participate normally in:
- ownership;
- borrowing;
- mutability;
- domains;
- consumption;
- state transitions.

For example: `VALUE normalized(this: own unique Vector) -> Vector` can reuse the consumer receiver's storage.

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
- argument/result domains;
- ownership behavior;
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

An array is borrowed like another value. Partial borrowing and sharing is forbidden. When working with partial updates, receive the whole array plus bounded indices/domains and limit operation.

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

Exact representation can be requested when necessary for ABI/binary work.

### Errors

`error` is a fundamental semantic value type, not an exception hierarchy. Registered errors have semantic identities, e.g. `FileNotFound` or `AccessDenied`, with compiler-known metadata such as code, name, and message.

Actual runtime representation can remain compact.

Error domains can restrict possible errors: `error [FileNotFound, AccessDenied]`. Thus a fallible function can simply return a sum:
```
VALUE open(file: File)
    -> File | error [FileNotFound, AccessDenied]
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
x: owned T

y = move x

// y: owned T
// x: no live T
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

Not every type is necessarily copyable. Resource-bearing values may forbid copying where no meaningful independent duplicate exists.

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

If a callable requires persistent ownership or a stronger ownership state, ordinary access is insufficient. The caller must explicitly establish the required relationship using operations such as `move` or `share`.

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

Every scope has a current allocator. Nested scopes and called functions inherit the active allocator unless another allocator context is explicitly selected.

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

They inherit the caller's current allocator for internal owning allocations and returned owning values unless they explicitly introduce another allocator context.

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
    scratch = Arena()

    @scratch {
        // temporary internal work
    }

    return build_tree()
}
```

The temporary allocator is internal implementation state and does not become semantically observable merely because it exists.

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

`move` may also be used to establish a value under a different allocator lifetime.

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

Allocator choice may act as placement context rather than a hidden semantic input.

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

`none` is a fundamental singleton semantic value representing intentional absence. Optional values require no separate type mechanism; they are ordinary sum types containing none. Uninitialized storage remains distinct and contains no semantic value at all.
