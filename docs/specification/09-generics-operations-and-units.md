# Generics, Operations, and Units

> Status: Implementable<br>
> Authority: Normative<br>
> Applies to: Common, Toolchain<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — Phase 5 review<br>
> Open items: `OPEN-GENERIC-002`, `OPEN-GENERIC-003`, `OPEN-GENERIC-004`, `OPEN-GENERIC-005`, `OPEN-GUARANTEE-001`, `OPEN-META-001`, `OPEN-META-002`, `OPEN-OPERATOR-001`

## Purpose

Define generic binding and inference, semantic operations, guarantees, compile-time evaluation, and units of measure.

## Scope

This chapter covers established generic and semantic mechanisms plus explicit exclusions. General reflection, macros, and proof facilities remain unavailable where registered.

## Dependencies and owning references

- [Syntactic Grammar](03-syntactic-grammar.md) owns generic, operation, guarantee, and unit syntax.
- [Types and Static Semantics](05-types-and-static-semantics.md) owns type identity, compatibility, domains, and interfaces.
- [Expressions and Execution](06-expressions-and-execution.md) owns expression evaluation and conversions.
- [Callables, Effects, and Errors](07-callables-effects-and-errors.md) owns callable contracts used by operations and conversions.

## Reconciled specification

Rules below reconcile established syntax and semantics from current authoritative sources. Source anchors preserve traceability through the [source map](appendices/source-map.md). Unless labeled otherwise, rule statements are normative; examples are illustrative, and implementation freedom permits only behavior-preserving choices.

<a id="migrated-src-syn-generic-001"></a>
### Generic binding syntax

Explicit parameter lists on structs, interfaces and compiler-owned protocols use angle brackets. Type applications use the same delimiters for arguments. For example, `List<int>[8]` is an array of eight lists, while `List<int[8]>` is a list whose elements are arrays of eight integers. Callable patterns retain inline `?` binding.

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
struct List<E> {
    ...
}

struct Map<K, V> {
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

Generic inference uses the deterministic solver defined under [Generic inference](#generic-inference).

<a id="migrated-src-syn-operator-overload-001"></a>
### Operator overloading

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
interface Arithmetic<T> {
    OPERATION +(this: Self, rhs: T) -> Self
    OPERATION -(this: Self, rhs: T) -> Self
    OPERATION *(this: Self, rhs: T) -> Self
    OPERATION /(this: Self, rhs: T) -> Self
}
```

<a id="migrated-src-syn-declared-operation-001"></a>
### Declared `OPERATION`s

`OPERATION` may also declare a named semantic operation using callable-like syntax:

```text
OPERATION normalize(value: Vector) -> Vector {
    ...
}
```

An `OPERATION` is an expression-level semantic transformation, not a fourth callable kind. It must satisfy `MAPPING`-level effect/totality requirements, but unlike an ordinary callable it does not inherently introduce an argument/result materialization boundary. The compiler may therefore reason through and compose operations where their established guarantees permit it.

Compiler-owned OPERATION declarations with no Skiss implementation body explicitly use `compiler OPERATION`, under [DEC-COMPILER-001](../design/decisions/compiler-owned-bodyless-callables.md). Their typed contracts and specified behavior remain inspectable even though no source body exists. The modifier preserves expression-level operation semantics, guarantees, effect/totality requirements, and composition/materialization rules. Program-defined operations retain ordinary source bodies; program code cannot declare a compiler intrinsic merely by adding the modifier. [Chapter 6](06-expressions-and-execution.md#type-conversions) owns the existing bodyless floor, ceil, truncate, and round behavior.

Unit conversions are an important named-`OPERATION` use case and are defined in the unit section below.

---

<a id="migrated-src-syn-unit-001"></a>
### Units and unit conversions

Declare each unit symbol as an [ASCII identifier](02-lexical-structure.md#source-encoding-and-identifiers). Use that same spelling in unit expressions and conversion signatures. For example, the Celsius declaration below uses `degC`.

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

    OPERATION toBase(value: real u[km]) -> real u[m] {
        ...
    }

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

In [unit and dimension powers](03-syntactic-grammar.md#domains-and-quantities), use a signed or unsigned integer literal or a parenthesized compile-time integer expression. For example, `u[s^-1]` means reciprocal seconds, and `Length^2 / Time` divides squared length by time. Given a compile-time integer `N = 2`, `u[m^(N+1)]` has the same dimension as `u[m^3]`. Reject `u[m^N]` without parentheses, `u[m^1.5]` for a fractional exponent and `u[m^(count)]` when `count` is known only at runtime.

The standard point-conversion hooks are `toBase` and `fromBase`. The compiler may derive an omitted inverse only when established guarantees prove that derivation valid; otherwise both hooks are required. Conversion relationships participate in the ordinary guarantee system.

Related open item: [`OPEN-GUARANTEE-001`](appendices/open-items.md#open-guarantee-001--mechanically-checked-proof-syntax).

<a id="migrated-src-syn-unit-quantity-001"></a>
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

Unit declarations use `toBase` and `fromBase` for ordinary/point conversion. Where difference conversion is distinct, they use `toBaseDiff` and `fromBaseDiff`. The compiler may omit and derive an inverse hook only when established guarantees permit it.

```text
unit Celsius: Temperature {
    symbol = degC

    OPERATION toBase(value: real u[degC]) -> real u[K] {
        ...
    }

    OPERATION fromBase(value: real u[K]) -> real u[degC] {
        ...
    }

    OPERATION toBaseDiff(value: real u[degC]<diff>) -> real u[K]<diff> {
        ...
    }

    OPERATION fromBaseDiff(value: real u[K]<diff>) -> real u[degC]<diff> {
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

<a id="migrated-src-syn-guarantee-001"></a>
### Guarantees and Laws

Guarantees are declared with `guarantee`. In an interface they are obligations; on an implementation/declaration they ask the compiler to establish the property; `by axiom` is an explicit trusted programmer assertion. The compiler may also infer guarantees without an explicit declaration.

Guarantee kinds form a closed, compiler-owned vocabulary. Programs may request, require, prove, or axiomatically establish supported guarantee kinds, but cannot define arbitrary new guarantee semantics or optimization permissions.

`by axiom` is rejected by default. Explicit project-level opt-in permits axioms and changes each accepted occurrence to a mandatory warning. Tool policy may promote that warning back to an error. Each axiom establishes only its exact declared guarantee; it cannot fabricate type identity, initialization, ownership authority, lifetime validity, or other structural program-validity facts.

Accepted axioms and all guarantees derived from them retain transitive axiom provenance through public contracts and bridge boundaries. Tooling must be able to report each accepted axiom and the derivation or dependency chain through which it is relied upon. Once accepted, the compiler may exploit the guarantee exactly like a proved one. If the assertion is false, the program or supplied environment is non-conforming; no runtime check or predictable fallback is required.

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
guarantee inverse(toK(real u[degC]), toC(real u[K]))
```

These target expressions identify semantic declarations; they are not runtime invocations.

Mechanically checked proof-block syntax is not part of the first language version. Initial guarantee establishment consists of automatic compiler reasoning and project-authorized `by axiom`. A restricted proof language, including structural induction, is preserved as a non-normative deferred proposal under [`OPEN-GUARANTEE-001`](appendices/open-items.md#open-guarantee-001--mechanically-checked-proof-syntax):

```text
guarantee associative(MyStruct + MyStruct) {
    ...
}
```

Tests may provide evidence for a guarantee but do not establish compiler-exploitable truth.

Related open item: [`OPEN-GUARANTEE-001`](appendices/open-items.md#open-guarantee-001--mechanically-checked-proof-syntax).

<a id="migrated-src-arch-generics-001"></a>
### Generic semantics and scope

Generics parameterize existing semantic concepts rather than introducing a separate compile-time metaprogramming system.

The initial generic system supports:

- generic type parameters;
- generic semantic value parameters;
- interface constraints on generic types;
- domain constraints on generic values;
- relationships between generic values where those relationships are already expressible through the domain system.

Syntax v2 establishes explicit generic headers for structs and inline `?` binding for callable generics. Advanced generic facilities remain deferred.

Related deferred items: [`OPEN-GENERIC-002`](appendices/open-items.md#open-generic-002--associated-types-and-values), [`OPEN-GENERIC-003`](appendices/open-items.md#open-generic-003--arbitrary-compile-time-predicates), [`OPEN-GENERIC-004`](appendices/open-items.md#open-generic-004--specialization-hierarchies), [`OPEN-GENERIC-005`](appendices/open-items.md#open-generic-005--variadic-generic-parameter-packs).

<a id="migrated-src-arch-generic-types-001"></a>
### Generic type parameters

A declaration may introduce one or more generic types:

```text
struct Vector<T> {
    ...
}
```

or:

```text
MAPPING first(items: ?T[N d(0,)]) -> T
```

`T` stands for a concrete semantic type. When instantiated, the concrete type retains its full semantic information, including domains, ownership properties, callable contracts, typestate, and other established guarantees.

Generic types are not runtime-erased by default.

Generic inference uses the deterministic solver defined below.

<a id="migrated-src-arch-interface-constraints-001"></a>
### Interface constraints

A generic type may be constrained by one or more interfaces:

```text
MAPPING area(value: ?T <- Shape) -> real
```

Inside the generic declaration, the compiler may rely only on guarantees established by the declared constraint.

For example:

```text
MAPPING larger(a: ?T, b: T) -> T
```

is invalid if comparison has not been established for arbitrary `T`.

Instead:

```text
MAPPING larger(a: ?T <- Ordered, b: T) -> T
```

is valid if `Ordered` provides the required comparison contract.

Generic declarations are therefore checked against their declared semantic guarantees rather than against the particular types that happen to instantiate them.

This follows the general rule that guarantees must be established before they may be exploited.

Generic constraints participate in the deterministic solver under [Generic inference](#generic-inference).

<a id="migrated-src-arch-generic-values-001"></a>
### Generic semantic values

Generic parameters are not limited to types.

A declaration may also introduce semantic values:

```text
<N: int>
```

or values constrained by domains:

```text
<N: int d(0,)>
```

These parameters may participate in ordinary semantic type relationships:

```text
struct Matrix<
    T <- Numeric,
    M: int d(0,),
    N: int d(0,)
> {
    data: T[M,N]
}
```

Relational constraints may reuse the normal domain system:

```text
<M: int d(0,), N: int d[M,)>
```

This avoids introducing a separate "const generic" system. Generic values are ordinary compiler-tracked semantic values used parametrically.

They need not always be compile-time constants. A symbolic value may be known only at runtime while still being tracked consistently by the type system.

For example, a runtime-known array length `N` may still participate in:

```text
MAPPING transform(input: ?T[N]) -> ?U[N]
```

without requiring a separately generated implementation for every possible value of `N`.

Generic value constraints participate in the deterministic solver below.

<a id="migrated-src-arch-generic-inference-001"></a>
### Generic inference

Generic parameters are inferred from established semantic information at the use site. The solver gathers constraints from every operand or argument and from the immediate expected result type. Expected types may propagate through the immediate assignment, argument, return, or nested-expression context, but never from later statements or unrelated uses.

Type-pattern matching preserves nominal identities while matching type constructors structurally. Each generic type or value symbol must resolve to one exact semantic type or symbolic value expression. Already-bound symbols are equality constraints and are never rebound by a later `?`. After solving those equalities, the compiler verifies every nominal interface constraint, domain constraint, and compiler-understood relational constraint.

The solver performs no defaulting, backtracking search, specialization ranking, or arbitrary theorem search. Zero solutions is a conflicting-constraints diagnostic. More than one solution, any unsolved symbol, or more than one valid overload candidate is an ambiguity diagnostic. Callers resolve ambiguity by supplying additional immediate type context; explicit generic arguments in ordinary call syntax are not available.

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

Advanced solver facilities remain deferred with the other advanced generic mechanisms.

<a id="migrated-src-arch-generic-relationships-001"></a>
### Generic relationships

Generic parameters may depend on one another where that relationship can be expressed using existing semantic mechanisms.

For example:

```text
MAPPING combine(
    a: ?T[M d(0,)],
    b: ?T[N d[M,)]
) -> ...
```

The initial system should prefer relationships expressible through:

- interface constraints;
- value types;
- value domains;
- compiler-understood relational constraints.

Arbitrary user-defined compile-time predicates are not initially required.

Related open items: [`OPEN-GENERIC-003`](appendices/open-items.md#open-generic-003--arbitrary-compile-time-predicates).

<a id="migrated-src-arch-generic-lowering-001"></a>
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

Related open items: [`OPEN-GENERIC-004`](appendices/open-items.md#open-generic-004--specialization-hierarchies).

<a id="migrated-src-arch-generic-scope-001"></a>
### Initial scope

The initial generic system should remain deliberately small. Struct declarations use explicit headers; callable declarations bind generics inline with `?`.

Struct headers include forms such as:

```text
<T>
<T <- Interface>

<N: int>
<N: int d(0,)>

<M: int d(0,), N: int d[M,)>
```

and combinations of those forms.

Callable declarations express the corresponding bindings inline, for example `value: ?T <- Interface` and `items: ?T[N d(0,)]`.

This is intended to be sufficient for generic collections, numerical structures, algorithms, structural arrays, and other standard-library abstractions.

More advanced mechanisms such as associated types or values, arbitrary compile-time predicates, specialization hierarchies, variadic parameter packs, reflection-driven generation, or general template metaprogramming are deferred until a concrete need is established.

Associated types in particular may later be useful when one type is always uniquely determined by another generic or interface implementation, but they are not part of the initial model.

---

Related open items: [`OPEN-GENERIC-002`](appendices/open-items.md#open-generic-002--associated-types-and-values), [`OPEN-GENERIC-003`](appendices/open-items.md#open-generic-003--arbitrary-compile-time-predicates), [`OPEN-GENERIC-004`](appendices/open-items.md#open-generic-004--specialization-hierarchies), [`OPEN-GENERIC-005`](appendices/open-items.md#open-generic-005--variadic-generic-parameter-packs).

<a id="migrated-src-arch-metaprogramming-001"></a>
### Compile-Time Evaluation and Metaprogramming

Compile-time evaluation is primarily an optimization rather than a separate source-language execution model.

A `MAPPING` computation whose semantic inputs are known at compile time may be evaluated during compilation when the compiler considers doing so profitable. No special syntax is required for ordinary constant evaluation.

Conceptually:
```
MAPPING factorial(n: int d[0,)) -> int

x: int = factorial(10)
```
may be lowered directly to the resulting constant.

Compile-time and runtime evaluation must preserve the same semantic result. Compile-time execution does not provide access to additional ambient state or weaken the callable contract.

Compile-time evaluation is subject to compiler budgets for time, memory, recursion/depth, generated constant size, artifact growth, and similar implementation costs. Merely being legal to evaluate at compile time does not require the compiler to do so. If evaluation is too expensive or would inflate the artifact excessively, the computation may remain a runtime computation.

Some language constructs may inherently require a compile-time-known value. In such a context, inability to establish the required value statically is a compile-time error. This is distinct from ordinary optional constant evaluation.

General source/AST macros, arbitrary syntax generation, and a separate template-metaprogramming language are not part of the initial architecture. They are deferred until concrete needs justify them.

A more restricted form of compiler-known structural iteration may later be useful for heterogeneous compile-time structures, such as iterating over fields or declarations without runtime allocation or dispatch. If introduced, it should preferably reuse typed semantic structure rather than unrestricted source rewriting.

---

Related open items: [`OPEN-META-001`](appendices/open-items.md#open-meta-001--reflection-and-structural-compile-time-iteration), [`OPEN-META-002`](appendices/open-items.md#open-meta-002--source-and-ast-macros).

<a id="migrated-src-arch-semantic-operations-001"></a>
### Semantic Operations, Operators, and General Guarantees

Some transformations participate directly in the construction of a semantic expression rather than behaving as ordinary callable invocations. These are **semantic operations**.

Semantic operations are callable-like contracts: they have typed operands and results, domains, nominal interface relationships, and compiler-understood guarantees. They require `MAPPING`-level totality, determinism, and freedom from ambient effects. However, they are not ordinary `MAPPING` callables and do not inherently introduce callable argument/result materialization boundaries.

This distinction must be explicit in source. Semantic operations therefore require their own declaration form/keyword rather than being silently inferred from an ordinary `MAPPING` declaration. Syntax v2 establishes `OPERATION` as the declaration spelling.

In this arithmetic interface, `R` is the right operand type and `T` is the result type.

```text
interface Add<R, T> {
    OPERATION add(this: Self, rhs: R) -> T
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

Semantic operations are a distinct declaration category, not a fourth callable kind. `MAPPING`, `WITHIN`, and `BEYOND` continue to answer what state and effects a callable invocation may depend upon or affect; semantic operations instead answer how a transformation participates in expression semantics and materialization.

<a id="migrated-src-arch-operators-001"></a>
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
Matrix<T, M, N> * Matrix<T, N, P>  -> Matrix<T, M, P>
```

Mixed-type arithmetic does not require an artificial conversion to a common representation when an explicit nominal operation between the semantic types is established.

Compound or in-place operator spellings such as `+=` are unavailable until their inventory and state semantics are specified.

Operator applicability must be unambiguous from established type information. The language should not introduce elaborate overload ranking to guess between multiple unrelated meanings.

Operator spelling, precedence, and parsing remain language-defined. Overloading changes the semantic operation associated with existing operators; it does not permit arbitrary new symbolic syntax or user-defined precedence.

Comparison capabilities follow the same general model. Equality and ordering are distinct semantic capabilities; a type may support meaningful equality without defining a total ordering.

Related open items: [`OPEN-OPERATOR-001`](appendices/open-items.md#open-operator-001--compound-and-in-place-operators).

<a id="migrated-src-arch-guarantees-001"></a>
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

Like all semantic guarantees, these properties must be established. Built-in entities may have compiler-specified guarantees; other guarantees may be established through compiler reasoning, derivation from known guarantees, exhaustive proof for finite domains, or the explicitly project-authorized trusted `by axiom` form. See the [trusted-axiom decision](../design/decisions/trusted-axioms.md).

Once established, guarantees may be exploited wherever sound. Algebraic properties may permit reassociation, reordering, vectorization, reduction, and parallelization; transformation properties such as invertibility or linearity may permit composition, elimination, simplification, or stronger generic reasoning.

Interfaces and generic contracts may require established guarantees in addition to ordinary callable or operation signatures. Conceptually, a parallel reduction might require an associative semantic operation, while another algorithm could additionally require commutativity.

Additional guarantees do not create new callable kinds. They are orthogonal semantic facts layered on the entity whose behavior they constrain.

Declaration syntax, automatic establishment, and the project-gated `by axiom` trust/audit policy form the first-version guarantee mechanism. Mechanically checked proof syntax remains a deferred proposal. Guarantees are explicit, compiler-understood, connected to the exact semantic entity they describe, and reusable across type checking, generic constraints, optimization, testing, and verification.

---

Related deferred proposal: [`OPEN-GUARANTEE-001`](appendices/open-items.md#open-guarantee-001--mechanically-checked-proof-syntax).

<a id="migrated-src-arch-units-001"></a>
### Units and Dimensional Analysis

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
distance: real<6> d[0,) u[m]
time:     real<6> d(0,)  u[s]
speed:    real<6> u[m/s]
```

Dimensional analysis is static. Addition and subtraction require compatible dimensions, while multiplication, division, and powers combine dimensions algebraically:
```
Length / Time                 -> Velocity
Mass * Length / Time^2        -> Force
Force * Length                -> Energy
```
Named derived units such as `N`, `J`, or `W` are semantic equivalents of their underlying dimensional expressions rather than unrelated numeric aliases.

Semantic operations such as `exp` and `log` require appropriate dimensionless arguments. Angle is retained as a distinct semantic dimension even where some mathematical treatments reduce radians to a dimensionless ratio, allowing the type system to preserve intended angular meaning and conversions.

<a id="migrated-src-arch-unit-conversion-001"></a>
### Unit relationships and conversion

Unit definitions should be library-extensible. A library-defined unit can receive the same compiler-supported dimensional checking and conversion behavior as a standard unit when it establishes the required contracts.

Unit transformations are semantic operations rather than ordinary callable invocations. They therefore use the same explicit semantic-operation category described for operators: typed inputs/results and `MAPPING`-level totality/determinism, but no inherent intermediate materialization boundary.

Using syntax v2's established `OPERATION` spelling:

```text
unit Kilometer : Length {
    OPERATION toBase(x: real u[km]) -> real u[m] = x * 1000
    OPERATION fromBase(x: real u[m]) -> real u[km] = x / 1000
}
```

The standardized hooks are `toBase`, `fromBase`, `toBaseDiff`, and `fromBaseDiff`. A unit may omit an inverse hook only when established inverse guarantees let the compiler derive it.

A more general relationship may be affine or otherwise non-linear:

```text
unit Celsius : Temperature {
    OPERATION toBase(x: real u[degC]) -> real u[K] = x + 273.15
    OPERATION fromBase(x: real u[K]) -> real u[degC] = x - 273.15
}
```

A usable unit relationship must establish appropriate inverse and domain guarantees through the general guarantee/law system. Stronger properties such as `affine` and `linear` are additional established guarantees on those operations, not stronger callable kinds.

For example, a conversion pair may establish:

```text
inverse(toBase(real u[km]), fromBase(real u[m]))
affine(toBase(real u[km]))
affine(fromBase(real u[m]))
```

while a purely multiplicative conversion may establish the stronger special-case property:

```text
linear(toBase(real u[km]))
linear(fromBase(real u[m]))
```

Invertibility and linearity/affinity are distinct guarantees: one does not follow merely from the other. Each established property permits the corresponding algebraic composition and optimization.

Because unit conversion is expression-level rather than an ordinary callable boundary, inverse conversions can compose without forced intermediate rounding. If `toK` and `toC` are established inverses, then:

```text
toC(toK(x)) == x
```

may follow from that law so long as no explicit semantic materialization boundary intervenes.

An explicitly materialized intermediate remains semantically visible:

```text
k: real<3> u[K] = toK(x)
c: real<3> u[degC] = toC(k)
```

Here `k` is a genuine `real<3>` materialization boundary, so information may be weakened by its declared precision before conversion back.

Linear multiplicative unit relationships compose naturally through derived dimensions, so conversions such as `km/h` to `m/s` can be derived automatically. More general conversion operations remain valid conversions but cannot automatically be assumed to distribute through arbitrary multiplication or division.

Affine quantities expose a distinction between points and differences where their conversion behavior differs. For example, absolute Celsius-to-Kelvin conversion contains an offset, while a temperature difference converts with no offset. The language should preserve this semantic distinction where required without treating the underlying physical dimensions as unrelated.

Ordinary compatible arithmetic should operate on semantic quantities rather than requiring the programmer to manually normalize both operands to a shared unit first. A declared unit determines the unit in which a semantic value is materialized or presented; it does not constrain the compiler's internal physical representation.

Exact storage representation remains separate. `real<6> u[m]` does not imply that machine storage is a floating-point number physically encoded in metres. Exact ABI representation belongs to the explicit representation dialect.

---

Related open items: [`OPEN-GUARANTEE-001`](appendices/open-items.md#open-guarantee-001--mechanically-checked-proof-syntax).

## Migration state

All authoritative source-map rows owned by this chapter are reconciled.
