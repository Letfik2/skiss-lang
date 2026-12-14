# Ownership, Lifetimes, and State

> Status: Implementable<br>
> Authority: Normative<br>
> Applies to: Common, Bridge<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — Phase 5 review<br>
> Open items: `OPEN-STATE-001`, `OPEN-ALLOCATOR-002`

## Purpose

Define binding and value state, ownership authority, access, lifetimes, allocator regions, refinement, and deterministic cleanup.

## Scope

This chapter defines static and dynamic ownership behavior shared across values. Task-specific transfer and cross-dialect transfer remain detailed in their owning chapters.

## Dependencies and owning references

- [Syntactic Grammar](03-syntactic-grammar.md) owns ownership and allocator syntax.
- [Types and Static Semantics](05-types-and-static-semantics.md) owns declared types and states.
- [Expressions and Execution](06-expressions-and-execution.md) owns sequencing and exit paths.
- [Callables, Effects, and Errors](07-callables-effects-and-errors.md) owns callable effect and failure boundaries.
- [Concurrency](10-concurrency.md) owns task transfer and task-scope completion.
- [Representation Dialect and Bridge](11-representation-dialect-and-bridge.md) owns cross-dialect storage and authority transfer.

## Reconciled specification

Rules below reconcile established syntax and semantics from current authoritative sources. Source anchors preserve traceability through the [source map](appendices/source-map.md). Unless labeled otherwise, rule statements are normative; examples are illustrative, and implementation freedom permits only behavior-preserving choices.

<a id="migrated-src-syn-ownership-001"></a>
### Ownership, access, and rebindability syntax

Ownership/access/rebindability keywords:

```text
shared: shared
mut: mut
non-rebindable: final
```

Ordinary local bindings default to unique ownership, const access, and rebindability, so those defaults need no keyword.

Callable parameters are different because an unqualified parameter means temporary access rather than transfer of ownership:

```text
MAPPING inspect(x: T)             -- temporary const access
WITHIN edit(mut x: T)             -- temporary mut access
WITHIN consume(unique x: T)       -- persistent unique ownership
WITHIN consumeMut(unique mut x: T) -- persistent unique ownership + mut access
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

<a id="migrated-src-syn-allocator-001"></a>
### Allocator-context syntax

Allocators are always explicit at the execution root. Nested code inherits the active allocator unless it establishes another allocator context. Allocator contexts/blocks use `@allocator`, and a suffix on an expression selects the allocator for its intermediate and final results.

An allocator is named through the general protocol-registration declaration rather than through an ordinary value binding:

```text
register scratch: Allocator<infallible> = Arena(...)
register reserved: Allocator<infallible> = try Arena<infallible>(...)
register resilient: Allocator<fallible> = Arena(...) fallback [reserve, system]
```

`register` is the single protocol-registration keyword. The declared type must be the compiler-owned `Allocator<mode>` protocol; the concrete implementation type is supplied by the initializer and must conform to that protocol. A concrete allocator type after `:` is invalid. The fallibility mode is a protocol type parameter, not a runtime constructor argument.

Allocator construction is an ordinary callable operation whose declared errors are independent of allocator mode. `Allocator<infallible>` promises infallible allocation only after successful registration; constructing such an allocator may still return an ordinary error. Non-top-level construction must handle, propagate, or convert that error normally. A top-level allocator registration is a package-initialization boundary: any constructor error implicitly becomes `crash`, previously initialized top-level state is cleaned, and no entry begins. Top-level registrations do not require postfix `?!`.

`Allocator<mode>` is an inspectable compiler-owned protocol. User-defined allocator implementations are structs implementing that protocol, subject to allocator-specific restrictions. Registered allocator instances and allocator-implementation structs are not ordinary values: in particular, they cannot be stored in ordinary structs or consumed by generic algorithms over ordinary values. Allocator selection cannot flow through runtime values. None of these restrictions limits ordinary ownership transfer of values whose storage is backed by an allocator.

Allocator implementations do not take other registered allocators as mandatory backing objects. Representation implementations instead obtain root regions through registered `MemoryProvider` objects, receive already-claimed regions during construction, or operate entirely over fixed storage. They may use ordinary private implementation helpers for heap, arena, pool, free-list, or similar strategy logic; those helpers are not nested allocator registrations. A shared region pool is exposed through a `MemoryProvider`, not by making an allocator registration into a runtime value.

Fallback is allocator-protocol registration policy rather than a field or operation of `Allocator<mode>`. A registration targeting `Allocator<mode>` may append `fallback [name, ...]`, giving an ordered list of statically resolvable allocator registrations. This bracketed form is compiler-owned static registry metadata, not an ordinary array value; it cannot be stored, returned, computed at runtime, or exposed through an `OPERATION`. Omitting the clause means no fallback. Separate registrations of the same allocator implementation may declare different fallback lists.

An allocation request first uses the registered allocator itself, then advances through its fallback registrations in source order after `error<Allocation>`. If every candidate fails, the final result follows the registering allocator's fallibility mode. Cleanup and deallocation route directly to the allocator recorded in the resulting region's provenance rather than searching the fallback sequence. Registration cycles, fallback lifetimes shorter than the registration that depends on them, and concurrency contracts incompatible with possible use are compile errors.

`ResizeOutcome` is a compiler-owned enum:

```text
enum ResizeOutcome {
    Satisfied
    Unchanged
}
```

`Satisfied` means the resulting region satisfies the request. It includes both an actual in-place change and a no-op when the region already satisfied the request. `Unchanged` means the request was not satisfied and the original region remains identical. An `error<Allocation>` likewise leaves the original region unchanged. An unsupported resize is treated as `Unchanged` by the compiler.

In the declaration below, `M` is the mode parameter. The notation `Allocator<mode>` in prose stands for either `Allocator<fallible>` or `Allocator<infallible>`. The inspectable compiler-owned protocol has five required methods.

```text
protocol Allocator<M> {
    WITHIN allocate(mut this: Self, request: MemoryRequest) ->
        MemoryRegion | error<Allocation>

    WITHIN deallocate(mut this: Self, unique region: MemoryRegion)

    WITHIN resize(mut this: Self, mut region: MemoryRegion, request: MemoryRequest) ->
        ResizeOutcome | error<Allocation> allows unsupported

    WITHIN reallocate(mut this: Self, mut region: MemoryRegion, request: MemoryRequest) ->
        none | error<Allocation> allows unsupported

    WITHIN teardown(unique mut this: Self)
}
```

Every method must be present. `deallocate` and `teardown` may use explicit normal no-op implementations but cannot return recoverable errors; an internal failure crashes. `resize` is in-place and never changes the region's base location. `reallocate` may move the region and preserves the common byte prefix. Its implementation may be unsupported, in which case the compiler may perform allocate-copy-deallocate. An unsupported resize behaves as an unavailable in-place attempt rather than as a program-visible error.

The `mut region` parameters are transactional in/out places. A successful operation may update the caller's region capability. `ResizeOutcome.Unchanged`, `error<Allocation>`, or unsupported handling leaves the original region valid and unchanged. The implementation may temporarily move from the place only when definite initialization proves that every completing path restores a valid region; the protocol contract additionally requires the original region on a non-success path.

Top-level `register` declarations targeting `Allocator<mode>` are permanent registrations. A non-top-level declaration owns its registration for the declaration's lexical scope: the name is visible within that scope, and scope completion deterministically deregisters it after all dependent values and joined tasks have completed cleanup. No ordinary `release` is required or permitted for this scope-owned registration.

General:

```text
@allocator { ... }     -- allocator context for scope
expression @allocator  -- intermediate and final results of this expression
@Arena<infallible>(...) { ... } -- construct a scoped allocator context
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

Allocators implement the built-in `Allocator<mode>` protocol and are referenced through registered names. Creating the root allocator is a special bootstrap context: execution begins with no implicit allocator, and allocation before a root allocator has been established is a compile error.

An entrypoint may construct its root allocator or receive one from its entry environment:

```text
entry BEYOND main() @Arena<infallible>(...) {
    ...
}

entry<allocator: Allocator<infallible>> BEYOND main() @allocator {
    ...
}
```

---

<a id="migrated-src-syn-initialization-001"></a>
### Initialization-refinement syntax

A declaration without an initializer starts uninitialized. The reserved words `initialized` and `uninitialized` test storage state in a refinement condition.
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

The exact binding and initialization state model is defined below under [Ownership, Access, and Allocator Semantics](#ownership-access-and-allocator-semantics).

<a id="migrated-src-arch-initialization-001"></a>
### Initialization semantics

Initialization is a storage state, not a universal `null` value. `uninitialized` is not another possible value of `T`, instead, storage can exist without currently containing a live `T`. Conceptually:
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

inspect(x)     -- valid
```
but:
```
x: int

if condition {
    x = 1
}

inspect(x)     -- compile error
```

Uninitialized is a distinct separate concept from `none`, which is a valid value signifying absence.

---

Move, release, and rebinding transitions use the exact state model below.

<a id="migrated-src-arch-refinement-001"></a>
### State refinement

When control flow establishes a semantic fact about a value, the compiler uses a stronger version of that value's type within the region where the fact is known to hold. Refinements attach to the current semantic state/version rather than merely to a variable spelling.

Every mutation applies a refinement transfer function. Facts proved invariant under the mutation are preserved; facts derivable from the previous state and operation semantics are transformed; facts the mutation may falsify are removed; and declared postconditions or compiler-established result facts are added. Direct assignment replaces value-dependent facts with those established for the new value. An opaque mutation conservatively removes every affected fact not guaranteed by the declared type or postcondition.

Const access preserves refinements. A mutable call applies the transfer function to every potentially affected state after the call completes. Proven-disjoint fields or elements retain unrelated refinements. `copy` preserves source facts and establishes applicable facts on the independent copy. `move` transfers facts with the value and leaves its source binding uninitialized. `release` removes the source binding's live state. Known shared aliases track the same semantic state and therefore observe its typestate transitions.

After joined concurrent mutation, affected states apply the same conservative transfer before task postconditions are added. A control-flow merge retains only facts established on every incoming path. `final` restricts binding initialization/rebinding and does not imply that the contained semantic value is immutable.

<a id="migrated-src-arch-sum-refinement-001"></a>
### Sum refinement

For a sum, explicit checks will narrow to the checked type.

```
shape: Circle | Rectangle | Triangle

if shape is Circle {
    -- shape: Circle
}
```

<a id="migrated-src-arch-domain-refinement-001"></a>
### Domain refinement

If an explicit check for a domain is made, the compiler will narrow the type within that context. If that explicit check can no longer be guaranteed, the type widens back to what was originally declared.

```
x: real

if x in d[0,1] {
    -- x: real d[0,1]

    x = unknownValue()

    -- x: real again
}
```

<a id="migrated-src-arch-initialization-refinement-001"></a>
### Initialization refinement

```
x: uninitialized T

x = value

-- x: initialized T
```

<a id="migrated-src-arch-ownership-refinement-001"></a>
### Ownership refinement

```
unique x: T

y = move x

-- unique y: T
-- x: uninitialized
```

Ownership-action refinement follows the general transfer rules above.

<a id="migrated-src-arch-typestates-001"></a>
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
struct File {
    BEYOND<filesystem> open(mut this: <lifecycle: Closed>)
        -> <lifecycle: Open>
}
```

Syntax v2 establishes `s<axis: State>` for general typestate qualification and contextual `<axis: State>` receiver requirements/results. Compiler checking must establish required pre-states and resulting post-states; broader transition behavior remains subject to refinement rules.

Typestate belongs to the semantic value rather than to an individual access path. Shared aliases therefore observe the same state transition:

```text
unique a: File s<lifecycle: Closed>
b = share a

a.open()

-- shared a: File s<lifecycle: Open>
-- shared b: File s<lifecycle: Open>
```

Uniqueness is required only when the operation itself requires unique ownership; typestate transitions do not inherently require it.

Typestate uses the ordinary refinement system. Control flow may narrow or widen known states, and any mutation, escape, or effect capable of invalidating an established state guarantee also invalidates or widens that typestate information.

Struct composition preserves typestates of composed values. Promotion affects name lookup only and does not merge state namespaces. Outer states that establish guarantees about field states or other field properties are unavailable pending [`OPEN-STATE-001`](appendices/open-items.md#open-state-001--aggregate-state-guarantees-over-fields).

Typestate representation is compiler-controlled. When the active state is statically known, it may require no runtime representation at all.

---

Typestate mutation and alias updates follow the general refinement transfer rules above.

<a id="migrated-src-arch-ownership-001"></a>
### Ownership, Access, and Allocator Semantics

Memory and resource management are expressed through three related concepts:

1. **Lifetime** — how long the backing storage or resource may remain valid.
2. **Ownership** — how many persistent authorities exist over that value or resource.
3. **Access** — whether a particular authority may modify the semantic value.

These concepts are explicit semantic properties rather than pointer or reference representations. Physical pointers, addresses, reference-count fields, or other representation details are left to lowering where possible.

The language does not require a general source-level pointer/reference distinction such as `T`, `&T`, and `*T`. Ordinary use of a value provides temporary compiler-managed access, while persistent changes to ownership relationships are expressed explicitly.

The memory system can be understood through a small set of semantic concepts (elaborated below):

**Ownership state**

```text
unique      -- default
shared
```

**Access state**

```text
const access -- default
mut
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

#### Exact state model

A binding is a lexical name/place with a declared type, access and rebindability properties, and either an `uninitialized` state or one live authority to a semantic value. A semantic value and its mutable state are distinct from both the binding naming it and the physical storage backing it.

Access and rebindability properties exist independently of initialization state. A declaration such as `mut x: T` may therefore name an uninitialized mutable place; `mut` governs permitted access once a live value exists, while assignment initializes or rebinds the place. A const-access place may likewise begin uninitialized and later receive a value. `final`, not const access, restricts the place to one successful initialization.

A persistent authority is either the sole `unique` authority or one of one-or-more `shared` authorities over the same semantic state. Const or mutable access is an independent permission attached to a persistent authority or temporary access. Storage belongs to an allocator region and may be relocated or reused only when value semantics, active authorities, temporary accesses, and the allocator contract permit it. Representation identity is observable only where the representation dialect explicitly makes it contractual.

`move` transfers the same value and authority and leaves its source binding uninitialized. `copy` creates an independent semantic value, storage relationship, and unique authority. `share` replaces a unique authority with shared authorities over the same state, or adds another authority to already-shared state. `release` consumes the binding's authority; the final authority triggers semantic cleanup. Assigning over a live rebindable binding cleans its old value during ordered assignment commit before installing the new authority.

A `final` binding permits one successful initialization during its lexical lifetime. Moving or releasing its value leaves it permanently uninitialized; it cannot be initialized again. Persistent transfer from an existing binding into another binding or an ownership-taking argument requires explicit `move`, `copy`, or `share`. Fresh expression results transfer directly. `return x` is also a direct ownership transfer into the callable result and requires no `move` spelling; the returning binding is consumed as part of callable completion.

<a id="migrated-src-arch-ownership-state-001"></a>
### Ownership state

Persistent ownership has two primary states:

- **`unique`** — there is one persistent ownership authority for the semantic state.
- **`shared`** — multiple persistent ownership authorities may refer to the same semantic state.

`unique` is the default.

A unique value may still be temporarily accessed by called functions without becoming shared. Persistent sharing is introduced only through an explicit sharing operation.

For example, conceptually:

```text
unique a: T

inspect(a)     -- temporary access; a remains unique

b = share a

-- shared a: T
-- shared b: T
```

Uniqueness is a semantic guarantee rather than a statement that no machine pointer to the storage can temporarily exist. It means that no competing persistent ownership authority exists.

When all competing shares have been released, a remaining shared authority may be refined back to `unique` where the compiler can establish that it is once again the sole persistent authority.

<a id="migrated-src-arch-access-state-001"></a>
### Access state

Access has two primary states:

- **const access** — this access path may observe but not semantically modify the value.
- **`mut`** — this access path may modify the semantic value where otherwise permitted.

const access is the default.

Ownership and access are orthogonal, producing four conceptual combinations:

```text
unique T
unique mut T
shared T
shared mut T
```

These describe semantic permissions rather than physical representation.

For example, const access does not necessarily mean that no underlying bytes can ever be changed. Internal implementation changes that do not alter the observable semantic value may still be permitted by the callable and ownership rules.

Likewise, `shared mut` simply means that multiple persistent authorities refer to the same semantic state and this authority is allowed to modify it. Mutations through one authority are therefore observable through the others.

The compiler must not assume exclusive access to `shared mut` state.

<a id="migrated-src-arch-ownership-actions-001"></a>
### Ownership actions

Persistent ownership relationships are changed through a small number of explicit actions.

<a id="migrated-src-arch-move-001"></a>
### `move`

`move` transfers an existing value or ownership authority without duplicating the semantic value.

```text
b = move a
```

Conceptually:

```text
before:
    unique a: T

after:
    a: no live T
    unique b: T
```

The source binding returns to an uninitialized state after its live value has been moved.

Moving does not inherently require copying or relocating physical storage. The compiler may transfer ownership of the same backing representation where valid.

Move follows the exact state model above.

<a id="migrated-src-arch-copy-001"></a>
### `copy`

`copy` creates a semantically independent value.

```text
b = copy a
```

Afterward, both values may be independently owned:

```text
unique a: T
unique b: T
```

Copying is distinct from sharing: `copy` creates another value, while `share` creates another authority over the same semantic state.

All fundamental semantic values are copyable by default. Aggregate values derive copyability recursively when all of their constituent values are copyable. A type for which semantic duplication is not valid may explicitly declare itself `uncopyable`, which also makes aggregates containing it uncopyable. An interface may require `uncopyable`; every incorporating type then receives that property through conformance without repeating the declaration.

`copy` guarantees an independent, semantically equivalent value; it does not require a literal memory copy. The compiler may duplicate storage, use copy-on-write or another representation strategy, or lower trivial cases to a direct memory copy. Resource duplication that has distinct effects or failure semantics is an ordinary operation rather than semantic `copy`. Allocator fallibility rules apply when implementing a copy requires allocation.

Copy follows the exact state model above.

Opaque bridged objects have the additional explicit copy-policy requirement recorded by [DEC-BRIDGE-007](../design/decisions/bridge-lifecycle-interfaces.md): their representation implementation conforms to exactly one of `Bridge` or `CopyableBridge`, requiring inherited `uncopyable` or a `copy` method respectively, with cleanup required in both cases. Neither, both (including inherited conformance), or CopyableBridge combined with explicit or inherited uncopyable is a compile error. The current interface names are `Bridge` and `CopyableBridge`, subject to later revision. The required copy method creates a fresh independent equivalent result of the same bridged type; allocation failure follows the selected allocator mode. Cleanup receives temporary mutable access through `mut this: Self`, with compiler-retained teardown authority. Bridge lifecycle cleanup is compiler-only; explicit calls and extraction as a callable value are invalid. The copy hook explicitly declares `Self | error<Allocation>` in every allocator context, with ordinary hook error propagation and existing allocator-governed failure handling at the `copy` operation. The hook is compiler-only through ordinary `copy` syntax; explicit hook calls and callable-value extraction are invalid. The copy receiver is `this: Self`, providing temporary const access to the initialized source without ownership transfer. Both lifecycle interface declarations and every compiler hook invocation use the universal bare `BEYOND` contract, without concrete-effect narrowing. Copy and implicit teardown propagate those effects through containing aggregates and callers. The accepted signatures and remaining grammar integration are defined in [SPEC-11](11-representation-dialect-and-bridge.md#opaque-bridged-types-and-cleanup); other aggregate types retain the derivation rules above.

<a id="migrated-src-arch-share-001"></a>
### `share`

`share` creates another persistent ownership authority over the same semantic state.

```text
b = share a
```

Conceptually:

```text
before:
    unique a: T

after:
    shared a: T
    shared b: T
```

The semantic value itself is not duplicated.

Additional shares may be created from already shared state where permitted.

Persistent alias behavior is defined below with temporary access.

<a id="migrated-src-arch-release-001"></a>
### `release`

`release` ends the current binding's ownership or access relationship before its natural lifetime would otherwise end.

```text
release x
```

After release, that binding no longer contains a live relationship to the value or resource and cannot be used as though it still did.

For a uniquely owned resource, release may immediately cause deterministic cleanup.

For a shared resource, release ends one share. If no other shares remain, the final release performs the appropriate cleanup. If exactly one authority remains, that authority may be refined back to `unique` where this can be established.

`release` is not limited to ordinary values. The same semantic operation may apply to other owned resources where the concept of explicitly relinquishing ownership is meaningful.

Exact exit cleanup order is defined in SPEC-06.

<a id="migrated-src-arch-temporary-access-001"></a>
### Temporary access

Ordinary use does not implicitly copy, move, or share a value.

For example:

```text
f(x)
```

provides temporary access to `x` according to the callable's parameter contract.

A parameter requiring const access may temporarily observe the value:

```text
MAPPING length(data: Buffer) -> int
```

A parameter requiring mutable access may temporarily modify caller-visible state where the callable kind permits it:

```text
WITHIN normalize(mut data: Buffer)
```

These temporary accesses:

- do not create persistent ownership;
- do not permanently change `unique` into `shared`;
- are bounded by compiler-managed lifetime analysis;
- end once they are no longer needed.

This temporary-access model provides the semantic role commonly handled by explicit reference or borrow types without requiring a separate source-level pointer/reference vocabulary.

A parameter without an ownership qualifier receives temporary access. `T` therefore means temporary const access by default, while `mut T` means temporary mutable access. A parameter declared `unique T` or `shared T` instead receives persistent ownership authority of that kind. The caller must explicitly establish that relationship, for example with `move` or `copy` for a unique parameter and `share` for a shared parameter. Ownership and access remain orthogonal, so a callable may for example take `unique T` ownership without receiving semantic mutation permission.

Only `share` creates a persistent alias. Persistent aliases cover a whole semantic value; fields, array subranges, and other projections may receive temporary access but cannot become independent persistent aliases.

Any number of temporary const accesses may overlap. A temporary mutable access may not overlap any other live access to the same semantic state. Creating another share, moving, releasing, or rebinding an authority is invalid while a conflicting temporary access remains live. Multiple `shared mut` authorities may mutate sequentially, but each active mutation must satisfy these access rules; concurrent mutation additionally requires the synchronization rules of SPEC-10.

Fields or elements count as disjoint only where compiler reasoning proves their storage/state paths cannot overlap. Otherwise access checking treats them conservatively as overlapping. Physical pointer equality is not exposed by common ownership semantics; persistent alias identity is observable only through shared semantic state and permitted mutation.

Temporary boundaries are defined in SPEC-06.

<a id="migrated-src-arch-lifetime-001"></a>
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

A temporary access cannot escape its permitted operation/full-expression lifetime: it cannot be returned, stored, captured, placed into an aggregate, retained by a callee, or transferred to a longer-lived task. An owned value may escape a block or callable only through a destination whose ownership and lifetime contract accepts it. An unqualified temporary-access parameter cannot escape; a `unique` or `shared` ownership parameter may be retained according to its declared contract.

Storage cannot escape its backing allocator. A uniquely owned value may move into a longer-lived allocator, permitting representation relocation. Shared state must first become provably unique or be independently copied into compatible storage. Aggregate storage and ownership cannot outlive any required backing relationship. Task transfer additionally obeys SPEC-10 lifetime and join rules.

Cleanup order is defined in SPEC-06.

<a id="migrated-src-arch-allocator-001"></a>
### Allocator Contexts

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
node = Node { ... } @persistent
```

The prefix form `@name { ... }` changes the current allocator for the block. The [expression suffix](03-syntactic-grammar.md#expression-result-placement) `@name` sets result placement throughout the expression, including nested arguments and intermediate calls. An inner selection overrides the outer selection only for its own expression.

For example, in `transform(build(source)) @persistent`, both calls return their results into `persistent` when storage is required. Existing `source` storage stays in place. Each callee inherits the caller's current allocator for its internal work and may establish its own scratch context. Selecting result storage introduces no extra materialization and does not change evaluation order, short-circuiting or cleanup points.

Each required result allocation follows its selected registration's fallibility and fallback rules. An intermediate allocation can therefore fail before the final operation runs. Ordinary temporary cleanup still applies, even when an arena retains the backing bytes until teardown. An inner selection cannot waive lifetime or ownership checks on a result that escapes the expression.

An `@name` context selects an existing registered allocator; it does not construct, own, deregister, or tear down that allocator. Leaving the block performs ordinary lexical cleanup for bindings declared in the block. A value transferred to an outer destination may survive the block only when its ownership lifetime remains within the registered allocator's lifetime.

An inline constructor context such as `@Arena<infallible>(...) { ... }` creates an anonymous allocator registration, makes it current for the block, and deterministically deregisters it when the block ends. Values backed by that anonymous registration cannot escape the block.

Ordinary callables do not use allocator annotations on their declarations. They inherit the caller's current allocator and may establish normal allocator registrations or contexts within the body. Entries retain their separate root-allocator annotation because no semantic caller exists to supply their initial context.

The innermost applicable expression selection establishes the call's result allocator. Without a selection it defaults to the caller's current allocator. Internal allocator contexts do not replace it. Before internal allocator deregistration and callable cleanup, `return` constructs or transfers its result into result-allocator storage. A fresh or unique result may be placed there directly or relocated there; shared state that depends on a shorter internal allocator must be independently copied or is invalid.

Allocator selection is statically resolved. Runtime choice is expressed by choosing between callables whose allocator choices are independently known at compile time, not by carrying allocator values through runtime data flow.

Fallback selection is likewise static registry composition. It is configured independently for each registration using its ordered `fallback [...]` clause, not implemented by returning allocator values from the allocator protocol.

Tasks inherit the current allocator by default, so sibling tasks normally use the same registered allocator. A task may override that choice with postfix selection, for example `task f() @scratch`, or with an inline allocator constructor. The selected registration must outlive the task; structured task joining ensures a registration declared outside the concurrent scope cannot deregister while those tasks remain active.

Allocator concurrency uses ordinary ownership, access, call-graph, and concurrent-context checking rather than guarantee declarations. Potentially overlapping operations are accepted when they avoid mutable shared state, protect conflicting mutation with compiler-understood synchronization or atomic contracts, or delegate only to operations whose concurrent contracts permit the overlap. Unknown or external behavior prevents that validation unless its compiler-owned operation contract supplies the required concurrency semantics.

An allocator implementation may explicitly opt out by declaring the compiler-owned `nonconcurrent` property in its implementing struct:

```text
struct ScratchArena<M> <- Allocator<M> {
    nonconcurrent
    ...
}
```

Absence of `nonconcurrent` is not a programmer assertion of safety. The compiler must prove that the implementation and every transitive memory-provider or allocator dependency permit the potentially overlapping operations. If it cannot, the implementation is rejected unless declared `nonconcurrent`; `by axiom` cannot establish this property. The same opt-out and proof rule applies to custom `MemoryProvider` implementations.

A concurrent scope is a compile error when potentially overlapping work may perform an allocator operation through a nonconcurrent registration. Merely enclosing nonallocating work is permitted when the compiler proves that the registration is not used; tasks may also select distinct concurrent-safe allocators explicitly.

Allocator contexts apply the exact ownership and escape model above.

<a id="migrated-src-arch-default-allocator-001"></a>
### Default allocator behavior

Ordinary functions require no allocator annotation.

They inherit the caller's current allocator, including its fallibility contract, for internal owning allocations. An internal allocator context changes body placement only. Returned owning values use the result allocator selected by the caller, which defaults to that same inherited allocator.

For example:

```text
MAPPING parse(source: str) -> Tree {
    ...
}
```

may construct its returned `Tree` using storage appropriate to the caller's active allocator.

A callable needing temporary storage may introduce an internal registered allocator:

```text
MAPPING parse(source: str) -> Tree {
    register scratch: Allocator<infallible> = Arena(...)

    @scratch {
        -- temporary internal work
    }

    return buildTree()
}
```

The temporary allocator is internal implementation state and does not become semantically observable merely because it exists.

<a id="migrated-src-arch-allocator-fallibility-001"></a>
### Allocator fallibility

Fallibility is part of an allocator's explicit semantic contract and is fixed by the `Allocator<mode>` protocol type named by the registration. It is not inferred, strengthened, or weakened from the concrete implementation, memory-provider behavior, or the registration's fallback chain. A fallible registration remains fallible even when its last fallback is infallible. An infallible registration tries its complete fallback chain before converting final allocation failure into `crash`.

`MemoryProvider.claim` always exposes `error<Allocation>` to representation allocator implementation code. The allocator registration mode determines whether an exhausted request exposes that error to allocating program code or converts it to `crash`.

The mode governs allocation requests after successful registration, not construction. Constructors are ordinary callables and may declare independent recoverable errors. A top-level registration targeting `Allocator<mode>` implicitly converts such an error into package-initialization `crash`; other construction sites use ordinary error handling.

An **infallible allocator** promises successful allocation within its semantic contract. Failure of the execution environment to honor that contract is outside normal recoverable program semantics rather than an `AllocationError` silently introduced into every allocating expression.

A **fallible allocator** makes allocation failure program-visible. Allocation may then produce an ordinary `error<Allocation>`, which is handled and propagated using the normal error system.

Required standard allocator strategies and which support fallible or infallible construction remain open under [`OPEN-ALLOCATOR-002`](appendices/open-items.md#open-allocator-002--standard-allocator-inventory). Any established fallibility choice is inherited with that allocator context.

A callable may use a fallible allocator without exposing its failure when it can prove the required allocation succeeds or recover internally while preserving the same declared semantic result. If observable success or failure depends on mutable allocator availability, that dependency must be reflected in the callable's semantic boundary and cannot remain a `MAPPING` implementation detail.

Allocation errors and crashes follow the completion and cleanup order defined in SPEC-06.

<a id="migrated-src-arch-allocator-region-001"></a>
### Allocators as lifetime regions

An allocator places a hard upper bound on the lifetime of values whose storage depends upon it.

A value may not remain live beyond the lifetime of its backing allocator.

However, the **binding** holding that value may remain in scope.

For example:

```text
x: T               -- uninitialized

@temporary {
    x = makeT()
    -- x: live T @temporary
}

-- @temporary ends
-- x: uninitialized again
```

The value is destroyed when `@temporary` ends because its storage cannot survive that allocator. The binding `x` itself remains valid storage capable of holding another future `T`.

Attempting to use `x` as a live value afterward is a compile error:

```text
x: T

@temporary {
    x = makeT()
}

inspect(x)      -- error: x is uninitialized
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

This region behavior follows the exact binding/value/storage model above.

<a id="migrated-src-arch-allocator-cleanup-001"></a>
### Deterministic allocator cleanup

An allocator registration is a special compiler-tracked resource, not an ordinary owned value. The allocator registry holds its implementation instance and lifetime authority. Values may not outlive the registered allocator backing their storage.

Leaving an allocator context does not end the allocator registration. It ends ordinary lexical bindings introduced by that context, while values transferred to valid longer-lived destinations remain bounded by the allocator registration.

Conceptually:

```text
@temporary {
    a = ...
    b = ...
    c = ...
}
```

cleans `a`, `b`, and `c` because their bindings end with the block. It does not by itself unregister `temporary`; an arena implementation may retain and reuse their backing storage.

This gives the compiler freedom to implement allocator regions efficiently, including:

- bulk cleanup;
- arena or bump allocation;
- elimination of individual frees;
- allocation coalescing;
- reuse of temporary storage;
- removal of allocator metadata when allocator identity is statically known.

The existing allocator model explicitly permits the compiler to eliminate allocator metadata and perform arena-like optimization where safe.

When a non-top-level allocator registration's scope ends, every value and joined task still dependent on that registration is cleaned before deregistration and backing-storage teardown. Top-level registrations remain permanent. Allocator teardown participates in the deterministic cleanup order defined in SPEC-06. Ending a contained value earlier does not permit early arena-storage reclamation unless the allocator contract allows it.

<a id="migrated-src-arch-allocator-move-001"></a>
### Moving between allocators

`move` may also be used to establish a value under a different allocator lifetime. Moving between allocator contexts requires `unique` ownership, because relocation may change the value's backing storage. Shared values must first return to a provably unique ownership state before they can be moved between allocators.

Conceptually:

```text
@temporary {
    x = makeT()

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

Cross-allocator movement follows the escape and authority rules above.

## Migration state

All authoritative source-map rows owned by this chapter are reconciled.
