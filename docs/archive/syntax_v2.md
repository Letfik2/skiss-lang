# Syntax

This document describes the syntax of the language. This document imposes no architectural decisions, refer to 'foundational architecture' for actual architectural decisions.

---

## Naming conventions

Naming conventions are as follows:
- Keywords and fundamental types are lowercase: `public`, `mut`, `int`.
- Variable and resource names are snake_case: `current_file`, `network`, `new_position`.
- Structs, interfaces, state members, and enum members are PascalCase: `File`, `Shape`, `Entity`, `ParticleSimulation`, `North`, `Open`.
- Callable names are camelCase: `openFile`, `rotateAndMove`, `updateParticles`.
- Callable types and operations are UPPERCASE: `MAPPING`, `WITHIN`, `BEYOND`, `OPERATION`.
- Generics are single-letter UPPERCASE: `T`, `N`, `U`.

These are checked by the compiler. Incorrect casing is a compile error by default: `struct particleSimulator {` and `struct Particle_Simulator {` would claim `incorrect struct name`. Tooling could provide automatic fixes.

---

## Foundational keywords

Fundamental semantic types:
- boolean: `bool`
- error: `error`
- none: `none`
- integer: `int`
- real value: `real`
- string: `str`

Core type/declaration forms include `struct`, `enum`, `interface`, and `variant`.

Representation-dialect numeric types are kept separate from ordinary semantic code:
- sized signed integers: `i8, i16, i32, i64`
- sized unsigned integers: `u8, u16, u32, u64`
- sized floats: `f16, f32, f64`

Further representation-dialect vocabulary remains deferred:
- raw bytes and explicit encodings: `TODO`
- raw pointers and addresses: `TODO`
- explicit alignment/layout/packing: `TODO`
- ABI and calling-convention types: `TODO`

---

## Comments

Single-line comments use `--`. Block comments use `/* ... */`.

```text
-- single-line comment

/*
    block comment
*/
```

`//` is not a comment marker; it is the Euclidean integer-division operator.

Exact lexical details not yet settled include numeric-literal grammar, string escaping, statement/newline termination rules, and whether block comments nest.

---

## Operators

See table of operators; higher precedence binds more tightly.

| Prec. | Operator | Description | Associativity / notes |
| ----: | --- | --- | --- |
| 15 | `()` `.` | Invocation and member/method access | Left; `value.method()` |
| 14 | `?!` | Convert recoverable error to `crash` | Postfix |
| 13 | `^` | Exponentiation | **Right-associative** |
| 12 | unary `+` `-` | Numeric unary operators | `-2 ^ 2 == -(2 ^ 2)` |
| 11 | `*` `/` `//` `%` | Multiply, real division, Euclidean integer quotient, Euclidean remainder | Left |
| 10 | `+` `-` | Addition/subtraction | Left |
| 9 | `to` | Explicit compiler-understood conversion | e.g. `distance to u[m]` |
| 8 | `<` `<=` `>` `>=` `==` `!=` | Ordering comparisons, equality/inequality | Non-chaining initially |
| 6 | `not` | Boolean negation | Prefix |
| 5 | `and` | Short-circuit conjunction | Left |
| 4 | `or` | Short-circuit disjunction | Left |
| 2 | `=` | Assignment / initialization with declared type | Right |
| 2 | `:=` | Declare + initialize when RHS manifestly exposes its complete type | Right |

Structural/type-level symbols do not participate in the ordinary expression-precedence table:

| Symbol | Meaning |
| --- | --- |
| `|` | Sum alternatives / domain union |
| `&` | Simultaneous requirements / domain intersection |
| `<-` | Incorporation / interface requirement |
| `?` | Bind previously-unbound generic components |

Boolean logic uses `not`, `and`, and `or`; `|` and `&` are not boolean operators.

For semantic integers, `/` is real division while `//` and `%` form the Euclidean integer division pair:

```text
1 / 2   == 0.5
-1 // 2 == -1
-1 % 2  == 1

a == b * (a // b) + (a % b)
0 <= a % b < abs(b)    -- for b != 0
```

Division-like operations are domain-sensitive with respect to zero divisors:

```text
proven nonzero -> plain value
possibly zero  -> value | error<DivisionByZero>
proven zero    -> compile error
```

`^` is exponentiation, is right-associative, and binds more tightly than unary negation. Bitwise operators are deferred to the representation dialect; representation-level XOR therefore does not claim `^` merely by convention.

---

## Domains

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

Empty interval endpoints are the idiomatic shorthand for negative or positive infinity. Explicit `-inf` / `inf` bounds may also be written where useful, but infinity is a bound rather than an included semantic numeric value, so an infinite endpoint is open:

```text
d(-inf, 0)
d[0, inf)
```

A singleton may be written as `d[a, a]`, with `d[a]` as the preferred shorthand.

---

## Variables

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

### Manifest declaration with `:=`

`:=` declares a new binding and initializes it when the RHS syntax itself manifestly exposes one complete type. It is type-and-value assignment, not general return-type inference.

Valid examples include intrinsically typed literals and explicitly typed literal/declaration forms:

```text
enabled := false
name := "text"

direction := Direction.North

point := Point {
    x = 10
    y = 20
}

double := MAPPING(x: int) -> int {
    return x * 2
}
```

It is not allowed when determining the type requires looking through another value or callable declaration:

```text
result := calculate()     -- invalid: return type is hidden behind the callable
copy := existing_value   -- invalid: type is hidden behind another binding
```

Contextual numeric literals do not choose their own semantic numeric type, so these are also invalid:

```text
x := 5
x := 5.0
```

Instead, the destination establishes the intended numeric type:

```text
x: int = 5
x: real = 5
```

---

## Callables

General form:

```text
[visibility] KIND<optional-kind-parameters> name(arguments) -> result-type
```

Callable kinds are:
- `MAPPING`: mathematical mapping over explicit inputs; deterministic and without observable ambient/external effects.
- `WITHIN`: may affect or be affected by explicit caller state while remaining within the explicit semantic boundary.
- `BEYOND<resources>`: may affect or be affected by resources outside the explicit input/state boundary.

Examples:

```text
private MAPPING distance(a: Point, b: Point) -> real<6> d[0,) u[m]

public WITHIN update(mut particle: Particle, dt: real<6> d(0,) u[s]) -> none

public BEYOND<network, clock> request(
    url: Url,
    timeout: real<3> d(0,) u[s]
) -> Response | error<Timeout, NetworkFailure>
```

No `->` means the callable returns no value. `-> none` is different: `none` is an ordinary value and is explicitly returned as the callable result.

Higher-order callable syntax follows the same declaration shape:

```text
MAPPING name(x: int) -> int { ... }     -- named callable
MAPPING(x: int) -> int { ... }          -- anonymous callable value
MAPPING(int) -> int                     -- callable type

double := MAPPING(x: int) -> int {
    return x * 2
}
```

Callable values are ordinary semantic values and can be passed, returned, or stored where their callable type permits it. Anonymous callable syntax does not imply hidden lexical capture.

---

## Ownership, access, rebindability

Ownership/access/rebindability keywords:

```text
shared: shared
mutable: mut
non-rebindable: final
```

Ordinary local bindings default to unique ownership, const access, and rebindability, so those defaults need no keyword.

Callable parameters are different because an unqualified parameter means temporary access rather than transfer of ownership:

```text
MAPPING inspect(x: T)             -- temporary const access
WITHIN edit(mut x: T)             -- temporary mutable access
WITHIN consume(unique x: T)       -- persistent unique ownership
WITHIN consumeMut(unique mut x: T) -- persistent unique ownership + mutable access
WITHIN retain(shared x: T)        -- persistent shared ownership
```

`unique` is therefore meaningful in parameter contracts even though unique ownership is the default for ordinary local bindings. The caller establishes persistent ownership transfer explicitly with normal ownership actions.

Ownership-related actions:

```text
x: int = move y
x: int = copy y
x: int = share y
release x
```

`move` and `share` change ownership/lifetime relationships, not mutability.

### Visibility-limited access

Mutability can be limited to an authority narrower than read visibility using a `<visibility>` parameter:

```text
public mut position: Point           -- public read/write
public mut<module> position: Point   -- public read, module-only write
public mut<private> position: Point  -- public read, private write
mut<private> state: State            -- module read, private write
```

Mutation authority must be equal to or narrower than visibility; for example, `private mut<module>` is invalid.

---

## Structs and typestates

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
		stateName: =Option | Option | Option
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

## Interfaces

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

## Tuples

Tuples allowed as temporary internal structs for transferring values:
```
MAPPING sumDiff(a: int, b: int) -> int, int { 
    return a + b, a - b
} 

sum: int, diff: int = sumDiff(a, b)
```
Only `,` separated, no other syntax. No naming tuple values or types.

---

## Sums

Anonymous sums use `|` directly at a use site:

```text
Response | error<Timeout>
Circle | Rectangle
```

Named closed sums use the nominal `variant` declaration:

```text
variant Shape = Circle | Rectangle | Triangle
```

A named `variant` is not an alias. Its permitted runtime alternatives are exactly the concrete types listed in the declaration, duplicates are invalid, and exhaustiveness can be checked from that closed set. Construction does not require a wrapper:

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

---

## Array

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

## Enums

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

## Errors

Errors; specific type `error`. Can be general or specify possible values through `<ErrorA, ErrorB, ErrorC, ...>`
```
error<SensorFailure, OutOfRange>
```

---

## Generics

Core idea:
- Struct-level generics are declared explicitly in the declaration header.
- Callable generics are usually bound inline with `?` at the point where
  their semantic/type pattern is first introduced.
- `?` binds every previously-unbound symbolic component in the following
  type pattern.
- Already-bound symbols inside a `?` pattern are reused as constraints,
  not rebound.
- Generic inference may use both argument types and the expected destination type.
- If all generic symbols cannot be determined uniquely, compilation fails.

Struct generics.
```
struct List[E] {
    ...
}

struct Map[K, V] {
    ...
}
```

Simple callable generic; `?T` introduces generic type T.
```
MAPPING identity(value: ?T) -> T {
    ...
}
```

Constrained generic type: `<-` means the bound type must satisfy the interface contract.
```
MAPPING area(shape: ?T <- Shape) -> real {
    ...
}
```

Multiple interface requirements
```
MAPPING render(value: ?T <- Shape & Drawable) {
    ...
}
```

Structural generic binding `?T[M, N]` introduces: T = element type, M = first valid array dimension, N = second valid array dimension. M and N are dimensions because of their structural position; they are not independent unconstrained integer generics.
```
MAPPING transpose(matrix: ?T[M, N]) -> T[N, M] {
    ...
}
```

Repeated symbols express relationships.
```
MAPPING diagonal(matrix: ?T[N, N]) -> T[N] {
    ...
}
```

Generics may also be introduced in the result. Input introduces T and N. Result introduces U. N is already known, so `?U[N]` reuses rather than rebinds N.
```
MAPPING convert(input: ?T[N]) -> ?U[N] {
    -- T, N, and U are available here.
    ...
}
```

Generics may be inferred from both sides of an invocation.
```
input: int[8]

result: real[8] = convert(input)

-- From input: T = int, N = 8
-- From destination: U = real, N = 8
```
All constraints agree, so invocation is valid.

Ambiguous generics are compile errors:
```text
input: int[8]
convert(input)

-- T = int, N = 8, U = unknown
```
Compile error: U cannot be uniquely determined.


Conflicting generics are compile errors.
```
input: int[7]
result: real[8] = convert(input)

-- Input establishes N = 7. Destination requires N = 8.
```
Compile error: incompatible generic constraints.

`?` may appear more than once. Each occurrence binds whatever is still unknown.
```
MAPPING combine(left: ?T[M], right: ?U[N]) -> ?V[M, N] {
    -- T, U, V, M, N are all established generic symbols.
    ...
}
```

Invalid: using unbound generic symbols without `?`
```
MAPPING transposeBad(
    matrix: T[M, N]
) -> T[N, M] {
    ...
}
```
Compile error: T, M, and N have not been defined/bound.

Domains can be defined for generics:
```
MAPPING first(array: ?T[N d[1,)]) -> T {
    ...
}

MAPPING doSomething(matrix: ?T[M, N d[M,)]) -> T[N, M] {
    ...
}
```
Since matching generics have matching definitions, they only need one domain even if they appear several times. Mismatching domains for the same generic is a compile error.

---

## Allocator

Allocators are always explicit at the execution root. Nested code inherits the active allocator unless it establishes another allocator context. Allocator contexts/blocks use `@allocator`, and a single expression/result can select an allocator with the same syntax.

General:

```text
@allocator { ... }     -- allocator context for scope
expression @allocator  -- allocator context for one expression/result
```

Examples:

```text
@temporary {
    tree: Tree = parse(source)

    @persistent {
        result: Result = compile(tree)
    }
}

tree: Tree = parse(source) @persistent
node: Node = Node { value = value } @persistent
```

Allocators are implementations of a built-in `Allocator` interface. Creating the root allocator is a special bootstrap context: execution begins with no implicit allocator, and allocation before a root allocator has been established is a compile error.

An entrypoint may construct its root allocator or receive one from its entry environment:

```text
entry BEYOND main() @ArenaAllocator(...) {
    ...
}

entry<allocator: Allocator> BEYOND main() @allocator {
    ...
}
```

---

## Program entry

`entry` modifies an ordinary callable kind to mark a valid root of semantic execution:

```text
entry<allocator: Allocator> BEYOND<network> server() @allocator {
    ...
}
```

The `<...>` block after `entry` declares the semantic environment supplied by the host boundary. These values are not ordinary invocation arguments; the representation/host bridge is responsible for establishing them. Exact CLI, OS, ABI, and other host mappings are deferred to the representation boundary.

`entry` callables are top-level only. They cannot be called, passed, or referenced by ordinary semantic code; shared logic belongs in ordinary callables. Multiple entries may exist in one package.

Returning from an `entry` exits that semantic execution path back to the host boundary; it does not inherently terminate a process.

`entry` takes the place of ordinary visibility for the declaration: it is exposed externally as an execution path while remaining unavailable as an internal callable.

---

## Statements

`if`: conditionally establishes refinements
```
if x in d[0, 1] {
    -- x: real d[0, 1]
} else {
    -- x is known not to be in d[0, 1]
}

if shape is Circle {
    -- shape: Circle
}
```
or evaluates boolean values:
```
if flag {
    ...
}

if not flag {
    ...
}
```

`while`: repeatedly re-establishes refinements
```
while x in d(0, 1] {
    -- x: real d(0, 1]

    x = update(x)
} completed {
    -- loop condition became false
    -- compiler may retain the corresponding negated fact
} broken {
    -- loop was terminated by break
}

while result is error {
    -- result: error
    result = retry()
} completed {
    -- result is known not to be error
}
```

`switch`: partitions/refines value or domain space
```
switch x {
    case d(-inf, 0) {
        -- x: negative domain
    }

    case 0 {
        -- x == 0
    }

    case d(0, inf) {
        -- x: positive domain
    }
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

`match`: partitions/refines sum/type space
```
match shape {
    case Circle {
        -- shape: Circle
    }

    case Rectangle {
        -- shape: Rectangle
    }
}
```

`for`: traverses an iterable domain and establishes iteration domains
```
for i in [0, M), j in [0, N) {
    -- i: int d[0, M)
    -- j: int d[0, N)

    if skip_rest_of_i {
        continue i
    }

    if stop_j_for_current_i {
        break j
    }

    if stop_entire_loop {
        break i
    }
} completed {
    -- outermost iteration domain exhausted normally
} broken {
    -- whole loop construct was broken
}


for element in array {
	...
}
```

`is` and `in` are not normal operators, but refinement conditions, only allowed where the language established semantic constraints, such as `if` and `while`. The following statements are fundamentally different:
```
if x is 0 {
    -- x is exactly 0
}
if x == 0 {
    ...
}
```
One establishes a constrained `x` within the `if`, whereas one just evaluates a boolean and checks whether it's `true`.

These statements are invalid
```
result = shape is Circle
shape is Circle or fallback
shape is Circle and condition
not shape is Circle
if flag is true { ... }
```
because refinement syntax is not a boolean expression.

---

## Operator overloading

`OPERATION` is used with language-defined unary/binary operator symbols. Users may overload the existing operator inventory but may not invent arbitrary symbolic operators, precedence, or associativity.

```text
struct Point {
    OPERATION +(this: Point, rhs: Vector) -> Point {
        ...
    }

    OPERATION -(this: Point, rhs: Point) -> Vector {
        ...
    }

    OPERATION *(this: Point, rhs: real) -> Point {
        ...
    }
}
```

Interfaces may require operations normally:

```text
interface Arithmetic[T] {
    OPERATION +(this: Self, rhs: T) -> Self
    OPERATION -(this: Self, rhs: T) -> Self
    OPERATION *(this: Self, rhs: T) -> Self
    OPERATION /(this: Self, rhs: T) -> Self
}
```

### Declared `OPERATION`s

`OPERATION` may also declare a named semantic operation using callable-like syntax:

```text
OPERATION normalize(value: Vector) -> Vector {
    ...
}
```

An `OPERATION` is an expression-level semantic transformation, not a fourth callable kind. It must satisfy `MAPPING`-level effect/totality requirements, but unlike an ordinary callable it does not inherently introduce an argument/result materialization boundary. The compiler may therefore reason through and compose operations where their established guarantees permit it.

Unit conversions are an important named-`OPERATION` use case and are defined in the unit section below.

---

## Type conversions

`to` performs an explicit compiler-understood value/type conversion. It does **not** establish semantic guarantees such as domains or typestates.

Initially, `to` is restricted to compiler-understood conversion families, principally semantic numeric conversions and the unit-conversion system:

```text
count: int = value to int
x: real<4> = value to real<4>
distance: real u[m] = other_distance to u[m]
converted: real<6> u[m] = source to real<6> u[m]
```

It is not a general user-defined nominal conversion dispatch mechanism. Arbitrary forms such as `foo to SomeType` do not become valid merely because a library declares a callable or operation between those types; nominal transformations should normally remain explicit named callables/operations or construction.

`to` cannot establish a stronger semantic constraint:

```text
x = value to d(0,)   -- invalid
```

Use refinement or another guarantee-establishing mechanism instead:

```text
if value in d(0,) {
    -- value is refined here
}
```

A total conversion produces the converted value directly. A compiler-understood partial conversion produces the ordinary corresponding `Target | error<...>` unless established input guarantees prove the failure impossible. Exact policy for lossy semantic numeric conversions such as `real` to `int` remains deferred.

---

## Units and unit conversions

Units are first-class semantic declarations. A `unit_dimension` declares a canonical base unit and, where applicable, its relationship to other dimensions. A `unit` declares a symbol used by `u[...]` and semantic conversion `OPERATION`s relative to the base unit.

```text
unit_dimension Length {
    base = Meter
}

unit Meter: Length {
    symbol = m
}

unit Kilometer: Length {
    symbol = km

    OPERATION fromBase(value: real u[m]) -> real u[km] {
        ...
    }
}
```

Derived dimensions state their dimensional identity explicitly:

```text
unit_dimension Force {
    base = Newton
    derived = Mass * Length / Time^2
}

unit Newton: Force {
    symbol = N
}
```

The `base` declaration may therefore reference the unit declaration that follows it; exact broader declaration-order rules remain to be formalized.

Compound unit expressions follow the same dimensional algebra, for example `u[m/s]` and `u[m^2]`.

The compiler derives the inverse base conversion where it can establish it; otherwise an explicit reverse operation is required. Conversion relationships participate in the ordinary guarantee system.

### Point and difference quantities

Unit-qualified quantities distinguish points from differences where that distinction matters. Point quantity is the default; a difference is written as a parameter on the unit-qualified quantity:

```text
temperature: real u[K]
change: real u[K]<diff>
```

`<diff>` describes the unit-qualified **quantity**, not the unit itself: Kelvin can be used for both points and differences.

The distinction supports algebra such as:

```text
point - point             -> difference
point + difference        -> point
difference + difference   -> difference
```

while rejecting operations such as `point + point` when they are semantically invalid.

Unit declarations use `fromBase` for ordinary/point conversion. Where the corresponding difference conversion is not the same transform, they provide `fromBaseDiff`; otherwise the compiler may derive it from the established conversion guarantees.

```text
unit Celsius: Temperature {
    symbol = °C

    OPERATION fromBase(value: real u[K]) -> real u[°C] {
        ...
    }

    OPERATION fromBaseDiff(value: real u[K]<diff>) -> real u[°C]<diff> {
        ...
    }
}
```

Values convert units with `to u[...]`:

```text
distance: real u[m] = other_distance to u[m]
distance: real u[m] = other_distance to u[Length.m]
```

The `unit_dimension` name may qualify an otherwise ambiguous unit symbol.

---

## Concurrency

Concurrency is handled through `concurrent` blocks, with defined `task`s:
```
concurrent {
	task a()
	task b()
}
```

Assigning values in/from tasks:
```
concurrent {
    task x: int = a()
    task y: str = b()
}
```

Several tasks can be invoked over one callable using domain syntax or shorthand:
```
concurrent {
    task(i in [0, N)) f(i)
}

concurrent {
    task(N) process()
}
```
Actual `task(i in [0, N))` might need re-evaluation to see if a version without parenthesis is usable.

Results from tasks can be bound using normal array syntax:
```
results: T[N]

concurrent {
    task(i in [0, N)) results[i] = f(i)
}
```

The `lock` keyword is used to establish access exclusivity in a block:
```
lock x {
	-- only one thread can access x
}
```

One `lock` only acts on one variable, but nested are allowed.
```
lock x {
    lock y {
        ...
    }
}
```


---

## Initialization

No specific keyword to declare an uninitialized state, but it can be checked in control flow:
```
value: T

...

if value is initialized {
    -- value: initialized T; usable here
}

if value is uninitialized {
    ...
}
```

## Failure

### Recoverable failure

Recoverable failures are ordinary `error` values. Error domains can restrict which registered error identities are possible:

```text
error<FileNotFound, AccessDenied>
```

Registered error identities are declared at file top level:

```text
error FileNotFound {
    description = "Couldn't find a file where expected."
}

error AccessDenied {
    description = "Could not access file. Check read/write accessibility."
}
```

`description` is currently the only defined error metadata field. It may be used by tracing/debugging and by `?!`. Error identities do not form an inheritance/composition hierarchy.

`try` propagates a recoverable error through the current callable while yielding the success value otherwise:

```text
config: Config = try loadConfig(path)
```

### Unrecoverable failure

Unrecoverable failure uses `crash`. `assert` is shorthand for conditional crash:

```text
if bad {
    crash
}

if impossible {
    crash "invalid state"
}

assert condition
assert condition, "message"

crash
crash "message"
crash error_value
```

`?!` converts a recoverable error result into `crash` while yielding the success value otherwise:

```text
config: Config = loadConfig(path)?!
```

Compare with `try`.

---

## Visibility

There are three states of visibility, modified through two keywords:
```
public     -- externally visible
<nothing>  -- module/internal visibility — default
private    -- defining entity only
```

---

## Resources

Resources are declared at top level and may compose other resources or resource-associated semantic capabilities/types:

```text
resource network {
    Socket
    Url
}

resource dns {
    network
    Domain
}
```

They refine the external-resource contract of `BEYOND` callables:

```text
public BEYOND<network> send(...)
public BEYOND<dns> resolve(...)
```

Resource composition is positive and transitive; the compiler uses overlapping components conservatively when reasoning about potentially overlapping external effects.

---

## Projects, Packages, and Modules

A `module` is a semantic language concept defining namespace/name resolution, the default module visibility boundary, and semantic dependencies:

```text
-- per file
module geometry
use math, advanced_math
```

A semantic module may span multiple files. Files with the same declared module name in the same source directory contribute to the same module; different module names may also exist in the same directory. Physical directory identity participates in module identity so unrelated projects cannot inject declarations merely by reusing a module name.

A module's `use` declarations resolve through the project environment, independently of which package later builds the module.

A `package` is a build root over the semantic-module dependency graph. Its selected roots automatically include their transitive `use` closure:

```text
package renderer {
    rendering
}
```

A package may be executable, library, internal component, local-only component, or potentially distributable; publication/version-management policy is not foundational language semantics.

A `project` establishes the development/build environment in which modules and packages resolve. Its module table binds a project-local module name to one exact declared semantic module at a source location:

```text
project GameEngine {
    packages {
        engine
        editor
        tools
    }

    modules {
        math = fundamental_math at "./dependencies/math"
        geometry = simple_geometry at "./geometry"
        rendering = gpu_rendering at "./rendering"
        scene = gpu_scenes at "./scene"
        editor_ui at "./editor"
    }
}
```

The binding shape is:

```text
project_local_name = declared_module_name at source_location
```

When the project-local and declared names match, the left-hand alias may be omitted:

```text
editor_ui at "./editor"
```

For example, `math = fundamental_math at "./dependencies/math"` expects the selected source directory to contain declarations belonging to `module fundamental_math`, while semantic source in this project refers to it through `use math`.

This keeps semantic source resolution stable across packages while allowing the project to resolve collisions and local/external module locations. Exact package publication, versioning, and broader package-manager behavior remain deferred.

Conceptually:

```text
Project
|- Package A -> semantic-module closure
|- Package B -> semantic-module closure
`- semantic module graph
```


---

## Testing

Tests can be added to a callable or type for unit tests. A `module` can declare internal integration tests, with internal visibility. `package` and `project` can declare their own integration test files to test the module functionality, without internal visibility.

Testing mainly uses the `test` keyword for declarations, and fail if they crash, through e.g. `assert`, and succeed otherwise. Tests use ordinary language constructs; no special test assertion language.

Example:
```
-- Declaration-associated tests give the compiler precise dependency information.
test distance {
    assert distance(a, a) == 0
}
test Point {
    ...
}

-- Module tests cover semantic-module behavior.
test module {
    ...
}

-- Package tests cover the assembled package.
package engine {
    rendering

    tests {
        engine_tests
    }
}

-- Project tests cover interactions/configuration across packages.
project game_engine {
    ...

    tests {
        integration_tests
    }
}
```

Tests are omitted from ordinary artifacts per default.

---

## Guarantees and Laws

Guarantees are declared with `guarantee`. In an interface they are obligations; on an implementation/declaration they ask the compiler to establish the property; `by axiom` is an explicit trusted programmer assertion. The compiler may also infer guarantees without an explicit declaration.

Different guarantee kinds have different target shapes, for example `associative`, `commutative`, `inverse`, `linear`, and `monotonic`. Overloaded operations are identified by operand signature rather than by a bare symbol:

```text
-- Interface obligation
guarantee associative(Self + Self)

-- Explicit implementation/top-level guarantee
guarantee associative(MyStruct + MyStruct)
guarantee commutative(Vector + Vector)

-- Programmer assertion
guarantee associative(MyStruct + MyStruct) by axiom
```

Built-in or otherwise nominal operations can be identified the same way:

```text
guarantee associative(int + int)
```

Named callables/operations are referenced by signature where overload resolution requires it:

```text
guarantee linear(scale(real))
guarantee inverse(toK(real u[°C]), toC(real u[K]))
```

These target expressions identify semantic declarations; they are not runtime invocations.

Explicit mechanically checked proof syntax remains TBD:

```text
guarantee associative(MyStruct + MyStruct) {
    ...
}
```

Tests may provide evidence for a guarantee but do not establish compiler-exploitable truth.
