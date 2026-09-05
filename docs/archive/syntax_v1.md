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

Build-in type and type declaration keywords *(mixed semantic and representation)*:
- boolean: `bool`
- error: `error`
- none: `none`
- integer: `int`
- real value: `real`
- string: `str`
- sized signed integers: `i8, i16, i32, i64`
- sized unsigned integers: `u8, u16, u32, u64`
- sized floats: `f16, f32, f64`
- struct: `struct`
- enum: `enum`



### TODO maybe keywords maybe not

TODO representation-dialect
- raw bytes and explicit encodings: `TODO`
- raw pointers and addresses: `TODO`
- explicit alignment/layout/packing: `TODO`
- ABI and calling-convention types: `TODO`

## Operators

See table of operators; higher precedence binds more tightly.

| Prec. | Operator                    | Description                                                            | Associativity / notes         |
| ----: | --------------------------- | ---------------------------------------------------------------------- | ----------------------------- |
|    15 | `()` `.`                    | Invocation and member/method access                                    | Left; `value.method()`        |
|    14 | `?!`                        | Convert recoverable error to `crash`                                   | Postfix                       |
|    13 | `^`                         | Exponentiation                                                         | **Right-associative**         |
|    12 | unary `+` `-`               | Numeric unary operators                                                | `-2 ^ 2 == -(2 ^ 2)`          |
|    11 | `*` `/` `//` `%`            | Multiply, real divide, Euclidean quotient, Euclidean remainder         | Left                          |
|    10 | `+` `-`                     | Addition/subtraction                                                   | Left                          |
|     9 | `to`                        | Explicit conversion                                                    | e.g. `distance to u[m]`       |
|     8 | `<` `<=` `>` `>=` `==` `!=` | Ordering comparisons, Equality/inequality                              | Prefer non-chaining initially |
|     6 | `not`                       | Boolean negation                                                       | Prefix                        |
|     5 | `and`                       | Short-circuit conjunction                                              | Left                          |
|     4 | `or`                        | Short-circuit disjunction                                              | Left                          |
|     2 | `=`                         | Assignment / initialization with declared type                         | Right                         |
|     2 | `:=`                        | Declare + initialize when RHS **manifestly exposes its complete type** | Right                         |

Structural/type-level symbols:
| Operator | Meaning                                         |                                 |
| -------- | ----------------------------------------------- | ------------------------------- |
| `        | `                                               | Sum alternatives / domain union |
| `&`      | Simultaneous requirements / domain intersection |                                 |
| `<-`     | Incorporation / interface requirement           |                                 |
| `?`      | Bind previously-unbound generic components      |                                 |


Note on division, value of result depends on divisors established domain:
```
proven nonzero → plain value
possibly zero → value | error<DivisionByZero>
proven zero → compile error
```

---

## Domains

Domains use mathematical interval notation to describe semantic constraints of numbers: `[0, 1]`, `(0, 1]`, `[0, 1)`, `(0, 1)`.

Domains use the prefix `d` followed by an allowed bracket to denote the start of the domain specific syntax, and allows for a small algebra to compose and intersect domains:
```
d[lo, hi)                     // simple interval
d[value]                      // singleton
d{domain_expr | domain_expr}  // composite domain
d{domain_expr & domain_expr}  // if intersection proves useful
```

Examples:
```
d[0, 1)                 // greater or equal to 0, less than 1
d[0, inf]               // positive
d{(-inf, 0) | (0, inf)} // non-zero
d{[lo, 0) | (0, hi]}    // between 'lo' and 'hi', but not 0
```

An empty part is shorthand for `inf` or `-inf`, and should be considered idiomatic:
```
d[0,)            // positive value
d{(, 0) | (0, )} // non-zero
```

A domain consisting of only one value is written as `d[a, a]`, but the shorthand `d[a]` can also be used.

---

## Variables

Generally:
```
visibility ownership access rebindability name: BaseType<parameters> d<domain-notation> u[unit] | AltType<parameters>

<domain-notation> = math interval notation [0, 1], (0, 1], [0, 1), (0, 1)
```

Variable examples:
```
private final shared mut x: real<4> d[0, inf) u[m]
private length: real<4> d(0, inf) u<m> | error<BadValue, NoValue>
shared mut current_file: File s<lifecycle: Open, access: Write> | none
energy: real<6>[M, N] d[0, inf) u<J>
reading: real<5> d(0, inf) u<K> | none | error<SensorFailure, OutOfRange>
convert: VALUE(real<8> d[0, inf) u<m>) -> real<6> d[0, 1e6) u<cm> | error<OutOfRange>
```

---

## Callables

General:
```
[visibility] KIND<optional-kind-parameters> name(arguments) -> result-type
```

Names for callable kinds:
```
VALUE -> MAPPING
LOCAL -> WITHIN
EXTERNAL -> BEYOND
```
Other currently weaker options:
```
VALUE -> VALUE
LOCAL -> LOCAL, TOPICAL, CONFINED, ENDO
EXTERNAL -> EXTERNAL, AMBIENT, PERMEABLE, EXO
```

Examples:
```
private MAPPING distance(a: Point, b: Point) -> real<6> d[0, inf) u[m]

public WITHIN update(mut particle: Particle, dt: real<6> d(0, inf) u[s]) -> none

public BEYOND<network, clock> request(
    url: Url,
    timeout: real<3> d(0, inf) u[s]
) -> Response | error<Timeout, NetworkFailure>
```

Higher-order callable syntax follows closely, for example:
```
MAPPING name(x: int) -> int { ... }     // named callable
MAPPING(x: int) -> int { ... }          // anonymous callable value
MAPPING(int) -> int                     // callable type

double: MAPPING(int) -> int = MAPPING(x: int) -> int {
    return x * 2
}
```

---

## Ownership, access, rebindability

Ownership/access/rebindability keywords:
```
shared: shared
mutable: mut
non-rebindable: final
```
Defaults have no keywords:
```
unique: N/A
const: N/A
rebindable: N/A
```

Ownership related actions
```
x: int = move y
x: int = copy y
x: int = share y
release x
```

### Visibility limited access

Mutability can be limited by visibility using a `<visibility>` parameter:
```
public mut position: Point           // public mutable
public mut<module> position: Point   // public const, module-internal mutable
public mut<private> position: Point  // public const, private mutable
```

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

Typestates declared in `{}` scope. Default by `=`, options `|`.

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

Sums uses `|`.
```
Shape = Circle | Rectangle | Triangle
```

Sums can be used anonymously for use-sites such as return types: `Response | error<Timeout>`, but they can also be named to allow for references down the line using the `variant` keyword:
```
variant Shape = Circle | Rectangle | Triangle
```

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
// 1D
[1, 2, 3, 4]

// 2D
[
    1, 2, 3;
    4, 5, 6
]

// 3D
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
    // T, N, and U are available here.
    ...
}
```

Generics may be inferred from both sides of an invocation.
```
input: int[8]

result: real[8] = convert(input)

// From input: T = int, N = 8
// From destination: U = real, N = 8
```
All constraints agree, so invocation is valid.

Ambiguous generics are compile errors:
```
input: int[8]
result = convert(input)

// T = int, N = 8, U = unknown
```
Compile error: U cannot be uniquely determined.


Conflicting generics are compile errors.
```
input: int[7]
result: real[8] = convert(input)

// Input establishes N = 7. Destination requires N = 8.
```
Compile error: incompatible generic constraints.

`?` may appear more than once. Each occurrence binds whatever is still unknown.
```
MAPPING combine(left: ?T[M], right: ?U[N]) -> ?V[M, N] {
    // T, U, V, M, N are all established generic symbols.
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

Allocators are always explicit. Allocator contexts/blocks are defined using `@allocator`, anything within uses that allocator. Specific value allocations can also be defined with similar `@allocator` syntax.

General:
```
@allocator { ... }     // allocator context for scope
expression @allocator  // allocator context for one expression/result
```

Examples:
```
@temporary {
    ...
}

@temporary {
    tree = parse(source)

    @persistent {
        result = compile(tree)
    }
}

tree = parse(source) @persistent
node = new Node() @persistent
```

Allocators are defined as implementations through a built-in `Allocator` interface. Entrypoint functions define their allocator in their definitions or use provided allocators, for example:
```
entry BEYOND main() @ArenaAllocator(...) {
    B()
    C()
}

entry BEYOND main() @allocator {
    B()
    C()
}
```

---

## Program entry

Program entrypoints are normal function definitions with an `entry` keyword:
```
entry BEYOND<network> server(...) @allocator {
    ...
}
```

`entry` callables are *only* top-level program entrypoints: it cannot be called from ordinary language code and is not a first-class value. Any shared logic should belong in ordinary callables. `entry`s can recieve values from the host environment *(definitions deferred)*, establishes root allocator context, and returns back out of the semantic execution environment. Returns don't necessarily terminate the process, but terminates that specific semantic execution path and exposes the result back to the host boundary. There can be multiple `entry`s in a `package` and all of them must be constructed into a valid host/representation boundary by the compiler/build system.

`entry` takes the place of visibility for these callables. Instead of defining an internal visibility, `entry` defines external visibility as an execution path and internal invisibility.

---

## Statements

`if`: conditionally establishes refinements
```
if x in d[0, 1] {
    // x: real d[0, 1]
} else {
    // x is known not to be in d[0, 1]
}

if shape is Circle {
    // shape: Circle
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
    // x: real d(0, 1]

    x = update(x)
} completed {
    // loop condition became false
    // compiler may retain the corresponding negated fact
} broken {
    // loop was terminated by break
}

while result is error {
    // result: error
    result = retry()
} completed {
    // result is known not to be error
}
```

`switch`: partitions/refines value or domain space
```
switch x {
    case d(-inf, 0) {
        // x: negative domain
    }

    case 0 {
        // x == 0
    }

    case d(0, inf) {
        // x: positive domain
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
        // shape: Circle
    }

    case Rectangle {
        // shape: Rectangle
    }
}
```

`for`: traverses an iterable domain and establishes iteration domains
```
for i in [0, M), j in [0, N) {
    // i: int d[0, M)
    // j: int d[0, N)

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
    // outermost iteration domain exhausted normally
} broken {
    // whole loop construct was broken
}


for element in array {
	...
}
```

`is` and `in` are not normal operators, but refinement conditions, only allowed where the language established semantic constraints, such as `if` and `while`. The following statements are fundamentally different:
```
if x is 0 {
    // x is exactly 0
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

`OPERATION` keyword is used, followed by allowed, well-defined unary/binary operator.

```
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

Interfaces can be constructed as usual, including `OPERATION`s:
```
interface Arithmetic[T] {
    OPERATION +(this: Self, rhs: T) -> Self
    OPERATION -(this: Self, rhs: T) -> Self
    OPERATION *(this: Self, rhs: T) -> Self
    OPERATION /(this: Self, rhs: T) -> Self
}
```

### Declared OPERATIONs

`OPERATION` can also be used to declare operations in the same way as callables:
```
OPERATION toBase(value: real u[km]) -> real u[m] {
    ...
}
```

The difference between a declared `OPERATION` and a callable, is that it's allowed to participate in expression-level reasoning while avoiding ordinary materialization boundaries where its guarantees allow. One important example would be affine unit conversions:
```
OPERATION toK(x: real u[°C]) -> real [K] { return x + 273.15 }
OPERATION toC(x: real u[K]) -> real u[°C] { return x - 273.15 }
```

Because declared `OPERATION`s are expression-level rather than an ordinary callable boundary, inverse conversions can compose without forced intermediate rounding. Here:
```text
toC(toK(x)) == x
```
may follow from that law so long as no explicit semantic materialization boundary intervenes.

An explicitly materialized intermediate remains semantically visible:
```text
k: real<3> u[K] = toK(x)
c: real<3> u[°C] = toC(k)
```
Here `k` is a genuine `real<3>` materialization boundary, so information may be weakened by its declared precision before conversion back.

---

## Type conversions

Type conversion uses the `to` keyword. `to` preforms and explicit value/type conversion, but does *not* establish guarantees.

These are valid:
```
distance = other_distance to u[m]
count = value to int
x = value to real<4>
```
This is not:
```
x = value to d(0,)
```
Semantic constraints/restrictions need to be constrained through e.g. control flow:
```
if value in d(0,) {
    // refined here
}
```

Any component that implies conversion is allowed following `to`:
```
to int
to real<6>
to u[m]
to SomeType
to real<6> u[m]
```

Total conversions need no error handling:
```
meters = kilometers to u[m]
```

But fallable conversions require explicit handling: `bigInt to i8` would return `i8 | error<...>` that would need to be handled: `smallInt: i8 = bigInt to i8` would be a compile error *unless* the compiler can ensure that the full domain of `bigInt` fits in `i8`.

How to handle possibly lossy `real to int` conversions remains deferred.

---

## Units and unit conversions

Units are a first-class object, defined by a `unit_dimension` and a set of `unit`s in said dimension. `unit`s declare a symbol used in the type-related syntax, `u[symbol]`, and also `OPERATION`s to transform from the `base` unit. The compiler will infer operations to the `base` unit as inverses wherever possible.
```
unit_dimension Length {
    base = Meter
}

unit Meter: Length {
    symbol = m
}

unit Kilometer: Length {
    symbol = km

    OPERATION fromBase(...) {
        ...
    }

    // fromBaseDiff only when required
}
```

Two types of semantically different units and conversions exist: point and difference. This is to get correct algebra naturally:
```
point - point       -> difference
point + difference  -> point
difference + difference -> difference
```
while rejecting nonsense like `point + point`. When `fromBaseDiff` can be inferred, it will be, otherwise it will be required (e.g. affine units).

Variable units are converted to other units using `to u[...]`:
```
distance = other_distance to u[m]
distance = other_distance to u[Length.m]
```
Where the `unit_dimension` name can serve as an ambiguity resolver.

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
	// only one thread can access x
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
    // value: initialized T; usable here
}

if value is uninitialized {
    ...
}
```

## Failure

### Recoverable Failure

Recoverable failure is handled through the `error` type, like any other variable.

`error` can be restricted through registered error types:
```
error<FileNotFound, AccessDenied>
```

Registered error types are added through:
```
error FileNotFound {
    description = "Couldn't find a file where expected."
}
error AccessDenied { description = "Could not access file. Check read/write accessibility."
```
in file top-level scope. Where the only current error domain metadata field is `description`. Description can be used for tracing/debugging or automatically through errors thrown with `?!`. No construction or inheritance for error domains.

`try` can be used as shorthand to test for recoverable error:
```
config = try loadConfig(path)
```

### Unrecoverable failure

Unrecoverable failure is caused by `crash`, with a shorthand to check conditional `crash` through `assert`:
```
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

Shorthand to turn recoverable error to crash is `?!`:
```
config = loadConfig(path)?!
```
Compare with `try`.

---

## Visibility

There are three states of visibility, modified through two keywords:
```
public     // externally visible
<nothing>  // module/internal visibility — default
private    // defining entity only
```

---

## Resources

Resources are declared (top-level) including structs or other resources:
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

They can then be used to restrict `EXTERNAL`s:
```
public BEYOND<network> send(...)
public BEYOND<dns> resolve(...)
```

---

## Projects, Packages, and Modules

A `module` is fundamental semantic language concept and defines:
- namespace / name resolution,
- internal visibility boundary,
- semantic dependencies on other modules.
```
// per file
module geometry
use math
```
Modules are defined per directory to avoid inter-project or hostile module injection.

A `package` is defines a build root over a semantic module graph:
```
// config file
package renderer {
    rendering
}
```

A package can represent:
- an executable,
- a library,
- an internal component,
- something used only locally,
- potentially something distributable.

A `project` established the environment in which modules and packages make sense:
```
// config file
project {
    ...
}
```
A project could establish:
- source locations;
- external/local dependency locations;
- module-name resolution where necessary;
- available packages;
- shared build configuration;
- perhaps toolchain/target defaults.

Generally:
```
Project                         // environment
├── Package A                   // build unit
│   └── semantic-module closure
├── Package B
│   └── semantic-module closure
└── semantic module graph       // language structure
```

For example:
```
project GameEngine

packages:
    engine
    editor
    tools

semantic modules:
    math
    geometry
    rendering
    scene
    editor_ui
```

---

## Testing

Tests can be added to a callable or type for unit tests. A `module` can declare internal integration tests, with internal visibility. `package` and `project` can declare their own integration test files to test the module functionality, without internal visibility.

Testing mainly uses the `test` keyword for declarations, and fail if they crash, through e.g. `assert`, and succeed otherwise. Tests use ordinary language constructs; no special test assertion language.

Example:
```
// Declaration-associated tests give the compiler precise dependency information.
test distance {
    assert distance(a, a) == 0
}
test Point {
    ...
}

// Module tests cover semantic-module behavior.
test module {
    ...
}

// Package tests cover the assembled package.
package engine {
    rendering

    tests {
        engine_tests
    }
}

// Project tests cover interactions/configuration across packages.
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

Guarantees can be established declaratively using `guarantee`. They can be established for a function definition or in an interface to require it of the implementation. Guarantees can be proven by the compiler, by declared proof, or unproven but explicitly trusted when declared `by axiom`. The compiler may independently infer guarantees without declarations as well. Guarantees take arguments for their "targets"; different arguments for different types of guarantees (e.g. `inverse`, `linear`, `associative`). Different types of `guarantee` declarations have different meaning:
```
// Interface: obligation
guarantee associative(+)

// Implementation/top-level: explicitly ask compiler to establish it
guarantee associative(+)

// Programmer assertion
guarantee associative(+) by axiom

// Explicit proof, syntax TBD
guarantee associative(+) {
    ...
}
```

---

## 