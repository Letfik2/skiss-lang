# Callables, Effects, and Errors

> Status: Implementable<br>
> Authority: Normative<br>
> Applies to: Common, Bridge<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — Phase 5 review<br>
> Open items: `OPEN-RESOURCE-001`, `OPEN-RESOURCE-002`

## Purpose

Define callable contracts, callable values, effect/resource boundaries, recoverable errors, and unrecoverable failure.

## Scope

This chapter covers `MAPPING`, `WITHIN`, and `BEYOND`; higher-order callable values; declared resources; error domains; `try`; `?!`; and `crash`. General closure syntax and implicit lexical capture remain outside established scope.

## Dependencies and owning references

- [Syntactic Grammar](03-syntactic-grammar.md) owns callable and failure syntax.
- [Types and Static Semantics](05-types-and-static-semantics.md) owns callable and error type relationships.
- [Expressions and Execution](06-expressions-and-execution.md) owns evaluation and completion order.
- [Ownership, Lifetimes, and State](08-ownership-lifetimes-and-state.md) owns state and access passed through calls.
- [Representation Dialect and Bridge](11-representation-dialect-and-bridge.md) owns boundary transfer and trusted host behavior.

## Reconciled specification

Rules below reconcile established syntax and semantics from current authoritative sources. Source anchors preserve traceability through the [source map](appendices/source-map.md). Unless labeled otherwise, rule statements are normative; examples are illustrative, and implementation freedom permits only behavior-preserving choices.

### Compiler-owned bodyless callables

A compiler-owned callable without a Skiss implementation body is explicitly declared with the `compiler` modifier:

```text
compiler KIND name(arguments) -> result-type
```

KIND remains MAPPING, WITHIN, or BEYOND. Only compiler/toolchain-owned declarations may introduce these implementations; program code cannot obtain compiler implementation authority by adding the modifier. The declaration has no Skiss body. Its complete typed contract and specified behavior, including effects, errors, guarantees, and ownership/lifetime obligations, remain inspectable.

The modifier identifies implementation ownership; it does not alter ordinary invocation, callable compatibility, kind, effects, errors, or materialization. A signature-only interface or protocol method whose implementation is source-written is not thereby a compiler intrinsic. Existing `compiler interface` contracts retain inspectable implementation hooks, while plain `protocol` already identifies a compiler-owned category and gains no additional modifier. [DEC-COMPILER-001](../design/decisions/compiler-owned-bodyless-callables.md) records these decisions. Bodyless semantic OPERATION declarations follow the corresponding rule in [chapter 9](09-generics-operations-and-units.md#declared-operations) without becoming a fourth callable kind.

<a id="migrated-src-syn-callable-001"></a>
### Callable syntax and values

General form:

```text
[visibility] KIND<optional-kind-parameters> name(arguments) -> result-type
```

A callable inherits its caller's current allocator. It may establish ordinary internal allocator registrations and contexts inside its body:

```text
MAPPING build(source: str) -> Tree {
    register scratch: Allocator<infallible> = Arena(...)

    @scratch {
        -- internal work
    }

    return buildResult()
}
```

Ordinary callable declarations do not carry allocator-constructor annotations. Entries retain their distinct root-allocator syntax.

The call site uses the innermost enclosing [expression result selection](03-syntactic-grammar.md#expression-result-placement), defaulting to the caller's current allocator. The callee still inherits the caller's current allocator for internal work. This result-placement contract is available to lowering without becoming an ordinary runtime allocator value. `return` materializes or transfers the result into that allocator before internal allocators deregister and before local cleanup completes. A fresh or uniquely owned result may be constructed directly there or relocated there. Shared state backed only by an internal allocator cannot be relocated and therefore requires an independent copy into result storage or is rejected.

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

<a id="migrated-src-syn-error-001"></a>
### Error-type syntax

Errors; specific type `error`. Can be general or specify possible values through `<ErrorA, ErrorB, ErrorC, ...>`
```
error<SensorFailure, OutOfRange>
```

---

<a id="migrated-src-syn-failure-001"></a>
### Failure categories

Failure behavior separates recoverable error values from unrecoverable `crash`, as defined in the following sections.

Exit and failure cleanup order is defined by [SPEC-06](06-expressions-and-execution.md#completion-and-cleanup-order).

<a id="migrated-src-syn-recoverable-failure-001"></a>
### Recoverable-failure syntax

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

In `try load() + 1`, propagate an error from `load()` before addition. Parentheses select a larger operand when that expression itself can fail. For example, `try (total // count)` propagates `DivideByZero` when the divisor may be zero. In `try (load() + 1)`, the addition must type-check before propagation applies. An outer `try` cannot extract the successful integer from a fallible operand inside the addition.

When its operand is an explicit conversion, `try value to Target` means `try (value to Target)`. A separate intermediate binding expresses the less common case where an earlier fallible value must be propagated before a later conversion.

<a id="migrated-src-syn-unrecoverable-failure-001"></a>
### Unrecoverable-failure syntax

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

`crash`, `assert`, and `?!` use the deterministic unwinding contract in SPEC-06.

<a id="migrated-src-syn-resource-001"></a>
### Resource declaration syntax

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

Related open items: [`OPEN-RESOURCE-001`](appendices/open-items.md#open-resource-001--resource-instances-and-access-modes).

<a id="migrated-src-arch-error-handling-001"></a>
### Recoverable-failure semantics

Because errors are ordinary values, ordinary refinement handles them:
```
result = parse(text)

if result is error {
    ...
} else {
    -- result refined to AST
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

`try` propagation uses the return completion contract in SPEC-06.

<a id="migrated-src-arch-panic-001"></a>
### Crash and assertion semantics

Recoverable errors and unrecoverable program failure are intentionally separate.

`error`: Expected/runtime-recoverable failure represented as a value.

`crash`: Abort normal execution because an invariant/program assumption has failed. It should surface diagnostic information and, where appropriate, a stack trace.

`assert`: Convenient invariant checking whose failure leads to crash. Conceptually, `assert(condition)` is shorthand for
```
if !condition
    crash(...)
```

A reachable crash is incompatible with `MAPPING`, because `MAPPING` guarantees normal completion for every valid input.

So this is invalid as a genuine MAPPING contract:
```
MAPPING divide(a: real<6>, b: real<6>) -> real<6> {
    assert(b != 0)
    ...
}
```
Instead:
```
MAPPING divide(a: real<6>, b: real<6> d{(, 0) | (0,)}) -> real<6>
```
or:
```
MAPPING divide(a: real<6>, b: real<6>)
    -> real<6> | error<DivideByZero>
```
preserves the contract.

---

<a id="migrated-src-arch-callable-interaction-001"></a>
### Callable effect semantics

Memory and ownership semantics are shared across all callable kinds, but what may be observed differs by callable type.

<a id="migrated-src-arch-value-callable-001"></a>
### `MAPPING`

A `MAPPING` callable may internally allocate, mutate, move, and reuse storage when those operations are not observable outside the computation.

For example:

```text
MAPPING sort(unique mut data: ?T[N]) -> T[N]
```

may consume uniquely owned storage, sort it destructively, and return the same physical storage while remaining semantically a value transformation.

Allocator choice may act as placement context rather than a hidden semantic input. A `MAPPING` may use allocation only while allocation availability remains semantically unobservable. If it uses a fallible allocator, allocation failure must be proven impossible or handled internally without changing the declared semantic result; otherwise the callable cannot satisfy the `MAPPING` contract.

<a id="migrated-src-arch-local-callable-001"></a>
### `WITHIN`

A `WITHIN` callable may access or mutate caller-visible state when that state is explicitly represented in its arguments or owned callable state.

```text
WITHIN sort(mut data: T[N])
```

ordinary invocation temporarily provides mutable access to the caller's array.

If the callable instead requires persistent ownership, uniqueness, or sharing, the caller must explicitly establish that requirement.

<a id="migrated-src-arch-external-callable-001"></a>
### `BEYOND`

A `BEYOND` callable follows the same ownership and allocator rules but may additionally interact with ambient resources or state declared by its external contract.

---

<a id="migrated-src-arch-higher-order-001"></a>
### Higher-order Callables

A comma at the parameter list's own depth starts the next parameter. In `MAPPING(MAPPING(int) -> int, bool)`, the second parameter is `bool`. To accept one callable returning two results, write `MAPPING((MAPPING(int) -> int, bool))`. See [nested callable types](03-syntactic-grammar.md#nested-callable-types).

In a result list, the last ungrouped `->` at the current depth owns the following comma. A function declared with `-> MAPPING(int) -> int, bool` returns one callable. Invoking that callable supplies two results. With `-> (MAPPING(int) -> int), bool`, invoking the outer function supplies two results. Check return statements, direct forwarding and destination counts against the signature of the callable actually invoked.

Callables are first-class semantic values. A callable value has a callable type containing its callable kind, parameter types and guarantees, result type, and other relevant semantic contracts.

Conceptually:
```
f: MAPPING(int) -> int
x: MAPPING(int) -> int = f
```

The callable value and its invocation are distinct:
```
f       -- callable value
f(x)    -- invocation
```

Callable values may therefore be passed to other callables, stored in aggregates, selected at runtime, returned, and otherwise used as ordinary values where their semantic type permits it.

For example:
```
MAPPING apply(
    f: MAPPING(int) -> int,
    x: int
) -> int {
    return f(x)
}
```

Higher-order callables allow generic algorithms to preserve callable guarantees instead of erasing behavior behind an untyped function pointer. For example:
```
MAPPING map(
    f: MAPPING(?T) -> ?U,
    data: ?T[N]
) -> U[N]
```
knows that every invocation of `f` is total, deterministic, and free of observable ambient effects, and the compiler may exploit that information normally.

Callable definitions are explicit. Syntax v2 additionally establishes explicitly typed, noncapturing callable literals as callable values. General lambda syntax and implicit lexical capture remain outside the established model, avoiding hidden ownership, lifetime, allocation, mutability, callable-kind, and concurrency properties in an implicit capture environment.

If a later need emerges for dynamically configured callable objects, an explicit aggregate that nominally satisfies a callable contract can be considered. Such state would remain ordinary explicit state rather than an implicit closure capture.

<a id="migrated-src-arch-callable-compatibility-001"></a>
### Callable compatibility

Callable compatibility follows the general stronger-guarantees-satisfy-weaker-requirements rule.

A callable may substitute for another when it:
- requires no stronger guarantees from its inputs; and
- provides no weaker guarantees through its callable behavior or outputs.

For example, a callable that accepts `real d[0, 10]` can satisfy a requirement that only promises to call it with `real d[0, 5]`, while the reverse is not valid. A callable returning `real d[0, 5]` may satisfy a requirement for `real d[0, 10]` because its result guarantee is stronger.

The same rule applies to callable kind, domains, ownership/access requirements, typestate, error domains, and additional established semantic guarantees required by the target callable contract. Callable compatibility therefore does not require a separate ad-hoc overload-ranking or variance system beyond the semantic guarantees already present in the types.

---

This variance is the callable application of [SPEC-05 type compatibility](05-types-and-static-semantics.md#type-identity-and-compatibility).

<a id="migrated-src-arch-resource-refinement-001"></a>
### External Resource Refinement

`BEYOND` callables may refine which external resource domains they can observe or affect. The purpose of resource refinement is not to fully model the external world, which is generally impossible, but to give the compiler a conservative static description of potential overlap between external effects.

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

Related open items: [`OPEN-RESOURCE-001`](appendices/open-items.md#open-resource-001--resource-instances-and-access-modes).

<a id="migrated-src-arch-resource-inference-001"></a>
### Resource inference and declared limits

A `BEYOND` callable's inferred resource set is the transitive union of external resources reached through its implementation.

For example:
```
BEYOND log(url: Url) {
    terminal.print(url.path)
}
```
may infer only `terminal` if `url.path` is a `MAPPING` operation, while:
```
BEYOND log(url: Url) {
    terminal.print(url.fetch())
}
```
must also infer `network` if `fetch()` is an external network operation.

Merely accepting or manipulating a resource-associated semantic type does not itself make a callable external. The actual reachable external operations determine the inferred effects.

A declared resource set acts as an allowed upper-bound contract:
```
BEYOND<filesystem> loadConfig(...)
```
promises that the callable uses no external resource outside the declared set. If its implementation or transitive callees introduce `network`, compilation fails until the public contract is consciously widened.

This gives declarations value even when effects can be inferred automatically: inference describes what the implementation currently does, while an explicit declaration constrains what future implementations are permitted to do.

Related open items: [`OPEN-RESOURCE-001`](appendices/open-items.md#open-resource-001--resource-instances-and-access-modes).

<a id="migrated-src-arch-resource-trust-001"></a>
### Trusted boundary and fundamental resources

External resources cannot be completely represented or independently verified by the semantic language. At some trusted implementation/low-level boundary, primitive operations must accurately declare which external resource they interact with. The compiler can then propagate those effects rigorously through ordinary semantic code.

A conservative canonical vocabulary for fundamental resources such as filesystem, network, clock, process/environment, terminal, and randomness remains deferred under [`OPEN-RESOURCE-002`](appendices/open-items.md#open-resource-002--canonical-fundamental-resource-inventory). Until resolved, libraries must not assume an unlisted identity is predefined.

No read/write or const/mutable refinement of an external resource is assumed initially. An operation that appears to be a read may still mutate external state through access timestamps, logging, caches, transactions, auditing, or behavior outside the language's control. Stronger resource guarantees may be added only when the external contract genuinely establishes them.

Sound external-resource inference also requires encapsulation: normal semantic code must not be able to bypass compiler-known external operations by directly extracting or manipulating hidden implementation capabilities. This requirement motivates an enforced internal/implementation visibility boundary described below.

---

Trusted assertions made at this boundary follow the project-gated axiom policy in SPEC-09.

A callable declared directly in a representation-dialect `foreign C` block must explicitly be `BEYOND`; `MAPPING`, `WITHIN`, and callable-kind inference are unavailable for foreign declarations. This preserves a conservative effect boundary when the compiler cannot inspect the implementation. Any ordinary wrapper invoking that foreign callable therefore remains transitively `BEYOND`. A future trusted mechanism for narrower foreign contracts is deferred and does not weaken this rule.

Because a foreign callable has no inspectable body, bare `BEYOND` gives it the universal external effect, which conservatively overlaps every resource. `BEYOND<resource, ...>` may instead declare a narrower allowed resource set. That declaration is trusted like any other primitive external-resource boundary and requires no foreign-specific opt-in. If the implementation observes or affects an undeclared external resource, the supplied foreign environment is non-conforming.

## Migration state

All authoritative source-map rows owned by this chapter are reconciled.
