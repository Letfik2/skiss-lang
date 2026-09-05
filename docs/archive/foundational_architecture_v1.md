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
In `real<P>`, `P` describes required semantic precision, while the domain expresses valid ranges.

The compiler can choose an IEEE floating-point representation or another suitable representation during lowering. This is not intended to abandon IEEE floats. It is intended not to unnecessarily expose f32/f64 in ordinary semantic code.

The distinction between representation precision and actual algorithmic error/accuracy remains a separate future numerical discussion.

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

None of byte/code-point/grapheme sematics is privileged as the hidden meaning of `s[i]` or `s.length`.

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
Explicitly promoted fields may allow `entity.position` as shorthand, but promotion changs name lookup only, not semantic composition. `Transform` still exists as a distinc semantic subvalue with its own lifetime, ownership, invariants, and methods. Ambiguous promoted names produce compile errors.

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

An array is borrowed like another value. Partial borrowing and sharing is forbidden. When working with partial updates, recieve the whole array plus bounded indices/domains and limit operation.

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

An optional runtime value *(DEFERRED)* is a different concept: it actually increases the semantic state space. Thus `optional bool` has `none`, `false`, and `true`, while uninitialized storage contains no `bool` at all. Domains may allow optional representations to reuse otherwise-invalid bit patterns.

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

### Typestate refinement

If explicit typestates (e.g `File<Closed>, File<Open>`) are added, the same refinement idea would function the same for them.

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
