# Expressions and Execution

> Status: Implementable<br>
> Authority: Normative<br>
> Applies to: Common, Semantic dialect<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — Phase 5 review<br>
> Open items: `OPEN-STRING-001`, `OPEN-OPERATOR-001`, `OPEN-REPRESENTATION-006`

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
| 15 | `()` `.` `[]` | Invocation, member/method access and indexing | Left, as in `items[i].read()` |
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

Structural/type-level symbols do not participate in the ordinary expression-precedence table:

| Symbol | Meaning |
| --- | --- |
| `|` | Sum alternatives / domain union |
| `&` | Simultaneous requirements / domain intersection |
| `<-` | Incorporation / interface requirement |
| `?` | Bind previously-unbound generic components |

Boolean logic uses `not`, `and`, and `or`; `|` and `&` are not boolean operators.

`=` and `:=` are statement delimiters, not expression operators. They have no precedence or associativity, produce no value, cannot nest in expressions, and cannot chain.

The discard target `_` explicitly evaluates and discards a result without declaring a binding. `_ = invocation()` is therefore the explicit form for ignoring one returned value; an invocation with a declared result cannot be written as a standalone statement. In multi-result assignment, `_` may discard any result component and may occur more than once.

A multi-result destination may mix declarations and assignments, for example `new_value: T, existing_value, _ = invocation()`. Name resolution and target validity are checked for every destination before execution. Runtime evaluation and commit follow the order defined below.

An initializing declaration does not place its new binding in scope for its own right-hand side, so `a: int = f(a)` cannot read the newly declared `a`. Assignment resolves its target as an existing binding before evaluating the right-hand side; `a = f(a)` may read the existing initialized value before replacing it.

### Evaluation order and assignment commit

Statements execute in source order. Within an expression, operands evaluate left-to-right. Invocation evaluates its receiver or callee first and then its arguments left-to-right. Aggregate fields, array elements, index expressions, interpolation components, and other source-ordered expression lists likewise evaluate left-to-right. `and` and `or` evaluate their left operand first and evaluate the right operand only when required by short-circuit semantics. Only the selected control-flow path executes.

For assignment, every destination-place expression evaluates left-to-right before the right-hand side. The right-hand side then evaluates exactly once and completely before any destination is changed. Results commit to destinations left-to-right. A new binding becomes visible only after the entire assignment statement commits. Potentially overlapping destinations in one multi-assignment are invalid unless the compiler proves them disjoint.

If evaluation fails before commit, no destination changes. If execution leaves during ordered commit, already committed destinations retain their new values and later destinations remain unchanged. The compiler may reorder or combine evaluation only when effects, ordinary errors, crashes, moves, access conflicts, cleanup timing, and all resulting values remain observationally unchanged.

### Temporary lifetimes

A compiler-managed temporary access remains valid through the operation requiring it and ends at its last semantic use. It creates no persistent ownership. An owned expression temporary instead remains live through its containing full expression and cleans up at that boundary unless its value or ownership is moved, returned, or otherwise transferred.

A statement, condition, return expression, loop condition, iterator step, and each loop-body statement forms its own full-expression boundary. Condition temporaries clean up before the selected branch body begins. Owned temporaries clean up in reverse creation order. Temporary accesses may end earlier at their last semantic use, but required access validity may never be shortened.

Semantic value lifetime and backing-storage lifetime are distinct. The compiler may shorten a value lifetime only when doing so is unobservable. It may reclaim or reuse backing storage only when that is also permitted by the active allocator contract. Arena-backed storage therefore remains allocated until arena teardown even when a contained value or access ends earlier. Separate semantic cleanup still occurs at the value's required lifetime boundary unless the allocator contract explicitly owns that cleanup.

### Completion and cleanup order

Normal fallthrough, `break`, `continue`, `return`, and recoverable-error propagation clean every scope they exit. Live owned values clean from the innermost scope outward, in reverse successful-initialization order. A partially initialized aggregate cleans only successfully initialized components, in reverse initialization order. For a bridged object, the same lifecycle `cleanup` hook applies to partial and complete objects before compiler-managed field cleanup; the hook may inspect initialization state and must prove each field initialized before accessing it. SPEC-11 owns this lifecycle contract.

`return` first evaluates its outgoing result completely and transfers result ownership out of the callable. Remaining live locals then clean before the caller observes completion. `try` success yields its success value normally; its error path transfers the compatible error as the outgoing result and performs the same return cleanup sequence.

`crash`, including failure from `assert` or `?!`, is not catchable and unwinds active scopes using the same deterministic cleanup order before reaching the entry or host boundary. A crash raised during that unwinding is recorded as a secondary diagnostic, the original crash remains primary, and unwinding continues for remaining live values. Crash completion is reported only after unwinding finishes.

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
possibly zero  -> value | error<DivideByZero>
proven zero    -> error<DivideByZero> value
```

`^` is exponentiation, is right-associative, and binds more tightly than unary negation. Bitwise operators are deferred to the representation dialect; representation-level XOR therefore does not claim `^` merely by convention.

Related open item: [`OPEN-REPRESENTATION-006`](appendices/open-items.md#open-representation-006--bitwise-operator-inventory).

---

<a id="migrated-src-syn-manifest-001"></a>
### Manifest declaration with `:=`

`:=` is a statement that declares a new binding and initializes it when the RHS syntax itself manifestly exposes one complete type. It is type-and-value assignment, not general return-type inference.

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
duplicate := existing_value   -- invalid: type is hidden behind another binding
```

Contextual numeric literals do not choose their own semantic numeric type, so these are also invalid:

```text
x := 5
x := 5.0
```

Instead, the destination establishes the intended numeric type:

```text
x: int = 5
x: real<6> = 5
```

---

Type-checking and inference boundaries are defined by [SPEC-05](05-types-and-static-semantics.md#type-checking-and-inference-boundaries).

<a id="migrated-src-syn-statement-001"></a>
### Statements

`if`: conditionally establishes refinements
```
if x in d[0, 1] {
    -- x: real<6> d[0, 1]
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
    -- x: real<6> d(0, 1]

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

#### Case coverage and disjointness

For both `switch` and `match`, use the subject's possible values or alternatives at the point of selection, including established refinements. The compiler must prove that the explicit cases are pairwise disjoint and that the branches together cover every possible input. Failure to establish either property is a compile error.

A final `otherwise` covers exactly the inputs left over after all explicit cases. It can complete coverage but cannot resolve overlap. Case order gives no priority. Execute only the selected block.

For `x: int d[0, 15]`, the following checks exercise the shared boundary at 10.

| Explicit switch cases | Without `otherwise` | With `otherwise` |
| --- | --- | --- |
| `d[0, 10)` and `d[10, 15]` | Valid. Only the second case includes 10. | Coverage is already complete. |
| `d[0, 10)` and `d(10, 15]` | Reject. Neither case includes 10. | Valid. The fallback covers 10. |
| `d[0, 10]` and `d[10, 15]` | Reject. Both cases include 10. | Reject for the same overlap. |

`switch` partitions values or domains.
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

`match` partitions type alternatives. Assume `shape` has the three alternatives `Circle`, `Rectangle` and `Triangle`.
```
match shape {
    case Circle {
        -- shape: Circle
    }

    case Rectangle {
        -- shape: Rectangle
    }

    otherwise {
        -- shape: Triangle
    }
}
```

Removing the fallback leaves `Triangle` uncovered. Replacing it with `case Triangle` is valid. Repeating `case Circle` is invalid even with a fallback.

#### Iteration

`for`: traverses an iterable domain and establishes iteration domains
```
for i in d[0, M), j in d[0, N) {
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

Related registry entries: [`OPEN-PARSER-001`](appendices/open-items.md#open-parser-001--complete-concrete-grammar), [`OPEN-PARSER-002`](appendices/open-items.md#open-parser-002--parsing-ambiguities).

<a id="migrated-src-syn-conversion-001"></a>
### Type conversions

`to` performs an explicit compiler-understood value/type conversion. It does **not** establish semantic guarantees such as domains or typestates.

Initially, `to` is restricted to compiler-understood conversion families, principally semantic numeric conversions and the unit-conversion system:

```text
count: int = value to int
x: real<4> = value to real<4>
distance: real<6> u[m] = other_distance to u[m]
converted: real<6> u[m] = source to real<6> u[m]
```

[SPEC-11](11-representation-dialect-and-bridge.md#cross-dialect-conversion-coverage-and-shared-types) additionally owns the cross-dialect families required for every documented semantic/representation type difference and the separately scoped foreign conversions. A genuinely shared type needs no explicit translation because of a dialect crossing. Aggregate transformations use ordinary code and construction, applying explicit conversions only where constituent types differ.

It is not a general user-defined nominal conversion dispatch mechanism. Arbitrary forms such as `foo to SomeType` do not become valid merely because a library declares a callable or operation between those types; nominal transformations should normally remain explicit named callables/operations or construction.

The registered bridge text-conversion family uses compiler-owned `TextEncoding<E, S, D>` implemented by libraries. One registration supplies both encoding and decoding, selected through encoded target/source type E using ordinary function access/lookup and registration lifetimes. Exactly one eligible registration is required, and selectable codec variants use distinct nominal encoded types. [SPEC-11](11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution) owns the accepted signatures, sequencing, and ownership/failure integration. This introduces neither arbitrary nominal conversion dispatch nor a literal `_` target.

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

A total conversion produces the converted value directly. A compiler-understood partial conversion produces the ordinary corresponding `Target | error<...>` unless established input guarantees prove the failure impossible.

Explicit registered text conversion inside a bridge performs checked validation under DEC-PROTOCOL-003. Malformed decoding input and unrepresentable encoding input share BadConversion; Allocation retains its separate allocator/proof-governed contract. The enclosing bridge handles errors or declares every propagated failure. [SPEC-11](11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution) owns the accepted typed hook/error contracts and this text-specific extension to proof-only bridge conversion. No silent replacement or undeclared failure is introduced.

An unparenthesized `try` applies to the postfix operand and its immediately following conversion, before arithmetic. Thus `try value to Target` means `try (value to Target)`, and `try load() + 1` means `(try load()) + 1`. To propagate an earlier fallible result before a later conversion, bind the successful intermediate value separately.

Successive conversions require explicit grouping. For example, given `x: real<4> = 1.999`, the direct conversion `x to int` reports `InexactConversion`. In `(x to real<3>) to int`, the inner conversion rounds to three significant digits, yielding 2.00. The exact integer conversion then succeeds with 2. Reject `x to real<3> to int`. Grouping preserves the intermediate precision boundary and does not handle any error produced there.

Conversion from semantic `real<P>` to `int` is exact-only. If established guarantees prove the value mathematically integral, `value to int` has result type `int`. Otherwise its result type is `int | error<InexactConversion>` and a non-integral runtime value produces `InexactConversion`. The conversion never silently rounds or truncates.

Deliberate lossy conversion uses four predefined compiler-owned semantic operations:

- `floor` returns the greatest integer not greater than its operand;
- `ceil` returns the least integer not less than its operand;
- `truncate` rounds toward zero;
- `round` rounds to nearest, with ties away from zero.

Their complete typed contracts are discoverable and inspectable like other semantic-operation declarations. Their implementations have no source body. Each declaration is explicitly marked `compiler OPERATION`: floor, ceil, truncate, and round retain their existing semantic-operation category and numeric behavior. Only compiler/toolchain-owned declarations may introduce these implementations; callers use ordinary operation syntax and gain no compiler implementation authority. This is the implementation boundary required for fundamental values whose physical representation is compiler-controlled. [DEC-COMPILER-001](../design/decisions/compiler-owned-bodyless-callables.md) records the retrospective marking; [chapter 9](09-generics-operations-and-units.md#declared-operations) owns its declaration semantics.

---

Representation numeric conversion remains governed by the exact sized-type rules of the representation dialect rather than these semantic conversion rules.

<a id="migrated-src-arch-iteration-001"></a>
### Iteration ranges

Write `d` before every iteration interval, including a half-open interval. `for i in d[1, 4]` visits 1, 2, 3 and 4. `for i in [1, 4]` traverses an array containing only 1 and 4. The same distinction applies to [indexed tasks](10-concurrency.md#parallel-iteration). An iteration interval constrains the binding without introducing a separate range type.
```
for i in d[0,N) {
	-- i: int d[0,N)
}
```

Not every domain is iterable. `real<6> d[0, 1]` is not inherently a finite range, and therefore not iterable.

---

## Migration state

All authoritative source-map rows owned by this chapter are reconciled.
