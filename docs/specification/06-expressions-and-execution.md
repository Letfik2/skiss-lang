# Expressions and Execution

> Status: Draft<br>
> Authority: Normative<br>
> Applies to: Common, Semantic dialect<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — phase 4 reconciliation complete; see source map<br>
> Open items: `OPEN-SCOPE-001`, `OPEN-CONVERSION-001`, `OPEN-EXEC-001`, `OPEN-EXEC-002`, `OPEN-EXEC-003`, `OPEN-EXEC-004`, `OPEN-NUMERIC-001`, `OPEN-STRING-001`, `OPEN-OPERATOR-001`, `OPEN-REPRESENTATION-006`, `OPEN-TYPE-002`, `OPEN-LEX-003`, `OPEN-PARSER-001`, `OPEN-PARSER-002`

Phase 4 reconciled and normalized all authoritative material assigned to this chapter. Open items remain unavailable or unresolved until later phases.

## Purpose

Define expression meaning, execution order, binding and assignment behavior, control flow, conversion, completion, and cleanup.

## Scope

This chapter defines observable execution semantics. Callable contracts, ownership authority, and representation-boundary behavior remain in their owning chapters.

## Dependencies and owning references

- [Lexical Structure](02-lexical-structure.md) owns operator tokens and literals.
- [Syntactic Grammar](03-syntactic-grammar.md) owns expression and statement forms.
- [Types and Static Semantics](05-types-and-static-semantics.md) owns expression typing.
- [Callables, Effects, and Errors](07-callables-effects-and-errors.md) owns invocation contracts and failure categories.
- [Ownership, Lifetimes, and State](08-ownership-lifetimes-and-state.md) owns authority, lifetime, and cleanup obligations.

## Reconciled specification

Rules below reconcile established syntax and semantics from current authoritative sources. Source anchors preserve traceability through the [source map](appendices/source-map.md). Unless labeled otherwise, rule statements are normative; examples are illustrative, and implementation freedom permits only behavior-preserving choices.

<a id="migrated-src-syn-operators-001"></a>
### Operators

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

Related open item: [`OPEN-REPRESENTATION-006`](appendices/open-items.md#open-representation-006--bitwise-operator-inventory).

---

<a id="migrated-src-syn-manifest-001"></a>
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

Related open items: [`OPEN-TYPE-002`](appendices/open-items.md#open-type-002--type-checking-and-inference-boundaries).

<a id="migrated-src-syn-statement-001"></a>
### Statements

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

Related open items: [`OPEN-LEX-003`](appendices/open-items.md#open-lex-003--statement-and-newline-termination), [`OPEN-PARSER-001`](appendices/open-items.md#open-parser-001--complete-concrete-grammar), [`OPEN-PARSER-002`](appendices/open-items.md#open-parser-002--parsing-ambiguities).

<a id="migrated-src-syn-conversion-001"></a>
### Type conversions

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

Related open items: [`OPEN-CONVERSION-001`](appendices/open-items.md#open-conversion-001--lossy-semantic-numeric-conversion).

<a id="migrated-src-arch-iteration-001"></a>
### Iteration ranges

Iteration ranges are provided by the same syntax as ranges; no separate syntax or type for ranges. This range also becomes a semantic constraint:
```
for i in [0,N) {
	-- i: int d[0,N)
}
```

Not every domain is iterable. `real d[0, 1]` is not inherently a finite range, and therefore not iterable.

---

## Migration state

All authoritative source-map rows owned by this chapter are reconciled. Chapter remains **Draft** until later implementation blockers close.
